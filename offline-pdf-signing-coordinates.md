---
title: "Offline PDF Signing in the Browser: Coordinate Math, 2x HiDPI Auto-Trimming & Bounds Clamping"
slug: "offline-pdf-signing-coordinates"
description: "Practical engineering details for stamping handwritten signatures and seals onto PDFs strictly inside the browser: DOM top-left to PDF MediaBox bottom-left Y-axis conversion, 2x HiDPI transparent margin auto-trimming, aspect-locked boundary clamping (0.08–0.75), edge-case notes for cropped/rotated PDFs, and honest privacy boundaries."
keywords:
  - offline pdf signing javascript
  - dom to pdf coordinate transform
  - pdf-lib drawImage y axis flip
  - html5 signature pad hidpi trim transparent
  - browser-local pdf contract signing
updated: "2026"
---

English | [简体中文](./offline-pdf-signing-coordinates.zh-CN.md)

# Offline PDF Signing in the Browser: Coordinate Math, 2x HiDPI Auto-Trimming & Bounds Clamping

Signing a two-page NDA, lease addendum, or contractor agreement shouldn't require uploading a confidential PDF to a third-party server or creating yet another SaaS account.

Modern browsers can render every PDF page locally and embed a handwritten signature, typed stamp, or date PNG directly into the PDF binary without a single byte leaving your machine. Yet anyone who builds a client-side PDF signer quickly hits four stubborn glitches:

1. The exported signature lands **shifted upward by its own height**, sitting right on top of the printed text line.
2. Freehand strokes look **fuzzy when zoomed or printed**, especially on Retina/HiDPI displays.
3. Invisible transparent padding around a small signature makes drag-and-drop alignment feel broken.
4. Resizing a tall stamp on a landscape page—or scaling near the right/bottom edge—pushes the graphic **outside the page bounds**.

This note walks through the exact coordinate math, HiDPI auto-trimming, and aspect-locked clamping helpers that solve all four problems, plus edge-case extensions for cropped or rotated PDFs.

---

## 1. DOM Top-Left vs. PDF Bottom-Left Coordinate Math

The core friction in browser-based PDF editing is that your preview overlay and the underlying PDF file disagree on where `(0, 0)` lives and which way `Y` points:

```text
Browser DOM Overlay (CSS px)              PDF Page Space (pt, 1 pt = 1/72 in)

(0,0) ───────────► +X                     +Y ▲
  │   ┌───────┐                              │   ┌───────┐
  │   │ sig   │  anchor = top-left           │   │ sig   │
  ▼   └───────┘                              │   └───────┘  anchor = bottom-left
 +Y                                       (0,0) ───────────► +X
```

### The Classic Off-By-Height Y-Axis Bug

In DOM layout, an overlay placed at `(x, y)` with width `w` and height `h` is anchored at its **top-left** corner. In PDF (`pdf-lib`'s `page.drawImage()` and raw PDF `cm` transform matrices), `(x, y)` anchors the image's **bottom-left** corner.

If you naively write `pdfY = pageHeight - y * pageHeight`, your signature shifts **upward** by its entire height (`drawHeight`), landing right on top of the printed text above the signature line.

Always store interactive placements in **normalized `[0, 1]` ratios** relative to the page box (`x`, `y`, `width`, plus the trimmed PNG's `aspectRatio = imgW / imgH`). Because normalized ratios do not depend on CSS zoom or window size, switching from `100%` to `150%` preview scale introduces zero drift. At export time, convert against `page.getSize()` (PDF MediaBox points):

```text
drawWidth        = width * pageWidth
drawHeight       = drawWidth / aspectRatio
normalizedHeight = drawHeight / pageHeight

pdfX = x * pageWidth
pdfY = pageHeight - (y + normalizedHeight) * pageHeight
```

### Clean MediaBox Coordinate Helper (TypeScript)

```ts
export interface SignaturePlacement {
  x: number;           // [0, 1] from left edge of page
  y: number;           // [0, 1] from top edge of page
  width: number;       // [0.08, 0.75] fraction of page width
  aspectRatio: number; // trimmed PNG natural width / height
}

export interface PdfBoxRect {
  x: number;
  y: number;
  width: number;
  height: number;
  normalizedHeight: number;
}

/**
 * Converts a top-left normalized placement into PDF bottom-left coordinates (pt)
 * using page.getSize() (MediaBox): pdfY = pageHeight - (y + normalizedHeight) * pageHeight.
 */
export function computePdfPlacementRect(
  placement: SignaturePlacement,
  pageWidth: number,
  pageHeight: number,
): PdfBoxRect {
  const safeAspect = Math.max(0.1, placement.aspectRatio);
  const drawWidth = placement.width * pageWidth;
  const drawHeight = drawWidth / safeAspect;
  const normalizedHeight = drawHeight / pageHeight;

  const pdfX = placement.x * pageWidth;
  const pdfY = pageHeight - (placement.y + normalizedHeight) * pageHeight;

  return { x: pdfX, y: pdfY, width: drawWidth, height: drawHeight, normalizedHeight };
}
```

### Edge-Case Extension for Cropped & Rotated PDFs

For standard office-exported contracts, invoices, and forms, `CropBox` matches `MediaBox` starting at `(0, 0)` with `0°` rotation, so `page.getSize()` maps cleanly.

If you are extending a PDF signer to handle **prepress trims or sideways-scanned PDFs**, watch two optional PDF dictionary properties:
- **Non-zero `CropBox` (`page.getCropBox()`):** Some scanned or print-ready documents crop inside a larger `MediaBox` (for example, `CropBox = [36, 36, 576, 756]`). Because viewers render the visible `CropBox`, offsetting `pdfX = cropBox.x + x * cropBox.width` and `pdfY = cropBox.y + cropBox.height - (y + normalizedHeight) * cropBox.height` prevents half-inch drift on cropped files.
- **Page `/Rotate` (`page.getRotation().angle`):** When a page carries `90°`, `180°`, or `270°` rotation metadata, viewers display it upright while raw PDF coordinates stay unrotated. Extending the mapper to transform `(x, y)` into the rotated frame and pass `rotate: degrees(angle)` to `drawImage()` keeps ink upright on sideways scans.

---

## 2. 2x HiDPI Signature Pad & Auto-Trimming Transparent Margins

### Why 1x Canvases Produce Blurry Signatures

A typical signature modal displays a pad around `480 × 180` CSS pixels. If you keep the backing bitmap at `480 × 180` and embed that PNG into a 300 DPI print PDF, diagonal ink strokes show stair-stepped pixels immediately.

Back the drawing canvas with **at least 2x pixel density** regardless of whether the user is on a standard 1080p display or a Retina screen:

```ts
export function setupHiDpiPad(
  canvas: HTMLCanvasElement,
  cssWidth: number,
  cssHeight: number,
): CanvasRenderingContext2D {
  const dpr = Math.max(window.devicePixelRatio || 1, 2);
  canvas.style.width = `${cssWidth}px`;
  canvas.style.height = `${cssHeight}px`;
  canvas.width = Math.round(cssWidth * dpr);
  canvas.height = Math.round(cssHeight * dpr);

  const ctx = canvas.getContext("2d");
  if (!ctx) throw new Error("2D canvas context unavailable.");

  ctx.setTransform(dpr, 0, 0, dpr, 0, 0);
  ctx.lineCap = "round";
  ctx.lineJoin = "round";
  ctx.lineWidth = 2.4;
  return ctx;
}
```

Two small UX details matter just as much as pixel density:
- Set CSS `touch-action: none` on the pad so touchscreens and trackpads don't hijack vertical swipes into page scrolling mid-stroke.
- Connect pointer samples with quadratic midpoint curves (`ctx.quadraticCurveTo(prev.x, prev.y, midX, midY)`) instead of raw `lineTo` segments so fast strokes stay smooth instead of jagged polygons.

### Auto-Trimming Empty Transparent Margins

Users almost never sign across the entire pad—they draw a compact signature near the center, leaving 60–75% of the canvas empty transparent pixels.

If you embed the untrimmed canvas straight onto the PDF:
- Resize handles float centimeters away from the visible ink.
- You cannot drag the signature close to a page edge because the invisible transparent margin collides with the page boundary first.
- Aspect-ratio calculations reflect empty canvas space instead of the actual ink bounds.

Scanning the alpha channel once on export fixes this in a few milliseconds:

```ts
export interface RenderedSignAsset {
  pngDataUrl: string;
  width: number;
  height: number;
  aspectRatio: number;
}

export function cropCanvasToPng(
  source: HTMLCanvasElement,
  padding = 12,
  alphaThreshold = 8,
): RenderedSignAsset | null {
  const { width, height } = source;
  const ctx = width > 0 && height > 0 ? source.getContext("2d", { willReadFrequently: true }) : null;
  if (!ctx) return null;

  const { data } = ctx.getImageData(0, 0, width, height);
  let minX = width;
  let minY = height;
  let maxX = -1;
  let maxY = -1;

  for (let y = 0; y < height; y += 1) {
    const rowOffset = y * width * 4;
    for (let x = 0; x < width; x += 1) {
      if (data[rowOffset + x * 4 + 3]! > alphaThreshold) {
        if (x < minX) minX = x;
        if (x > maxX) maxX = x;
        if (y < minY) minY = y;
        if (y > maxY) maxY = y;
      }
    }
  }

  // Blank canvas (no visible ink).
  if (maxX < minX || maxY < minY) return null;

  const cropX = Math.max(0, minX - padding);
  const cropY = Math.max(0, minY - padding);
  const cropW = Math.min(width - cropX, maxX - minX + 1 + padding * 2);
  const cropH = Math.min(height - cropY, maxY - minY + 1 + padding * 2);

  const out = document.createElement("canvas");
  out.width = cropW;
  out.height = cropH;
  const outCtx = out.getContext("2d");
  if (!outCtx) return null;

  outCtx.drawImage(source, cropX, cropY, cropW, cropH, 0, 0, cropW, cropH);
  return {
    pngDataUrl: out.toDataURL("image/png"),
    width: cropW,
    height: cropH,
    aspectRatio: cropW / Math.max(1, cropH),
  };
}
```

The `alphaThreshold = 8` guard ignores faint anti-aliasing halos (`alpha = 1..3`) so they don't bloat the bounding box, while a `12px` padding (at 2x = `6` CSS px) keeps rounded stroke caps from getting clipped.

---

## 3. Aspect-Locked Scaling & Page Boundary Clamping

Once the trimmed signature, date stamp, or seal sits on the PDF preview, dragging and resizing need three invariants so placements never distort or spill off-page:

1. **Lock the natural aspect ratio.** Derive normalized height strictly from `width`, the trimmed PNG's `aspectRatio`, and the page's `pageAspectRatio = pageWidth / pageHeight`:
   ```text
   normH = (width / aspectRatio) * pageAspectRatio
   ```
2. **Prevent tall/narrow stamps from overflowing landscape pages.** Capping `width` to `[0.08, 0.75]` alone is not enough when a tall narrow seal (`aspectRatio = 0.4`) lands on a wide landscape page (`pageAspectRatio = 1.414`): even `width = 0.4` would produce `normH = (0.4 / 0.4) * 1.414 = 1.414 > 1.0`. Computing `maxWidth = Math.min(0.75, safeAspect / safePageAspect)` and `minWidth = Math.min(0.08, maxWidth)` guarantees `normH <= 1` for every possible stamp and page orientation.
3. **Re-clamp `(x, y)` into `[0, 1 - width]` × `[0, 1 - normH]`.** Running this single pure helper on drag, corner resize, and page switches guarantees zero clipping on export.

```ts
export const PLACEMENT_MIN_WIDTH = 0.08;
export const PLACEMENT_MAX_WIDTH = 0.75;
const DEFAULT_PAGE_ASPECT_RATIO = 595.28 / 841.89; // A4 portrait

const clamp = (val: number, min: number, max: number) => Math.max(min, Math.min(max, val));

export function clampPlacementBounds(
  item: Pick<SignaturePlacement, "x" | "y" | "aspectRatio">,
  nextWidthRatio: number,
  pageAspectRatio = DEFAULT_PAGE_ASPECT_RATIO,
): Pick<SignaturePlacement, "x" | "y" | "width"> {
  const safeAspect = Math.max(0.1, Number.isFinite(item.aspectRatio) ? item.aspectRatio : 1);
  const safePageAspect = Math.max(
    0.1,
    Number.isFinite(pageAspectRatio) ? pageAspectRatio : DEFAULT_PAGE_ASPECT_RATIO,
  );

  // Guarantee normH <= 1 even for tall narrow stamps on landscape pages.
  const maxWidth = Math.min(PLACEMENT_MAX_WIDTH, safeAspect / safePageAspect);
  const minWidth = Math.min(PLACEMENT_MIN_WIDTH, maxWidth);
  const width = clamp(
    Number.isFinite(nextWidthRatio) ? nextWidthRatio : minWidth,
    minWidth,
    maxWidth,
  );
  const normH = (width / safeAspect) * safePageAspect;

  return {
    x: clamp(Number.isFinite(item.x) ? item.x : 0, 0, Math.max(0, 1 - width)),
    y: clamp(Number.isFinite(item.y) ? item.y : 0, 0, Math.max(0, 1 - normH)),
    width,
  };
}
```

---

## 4. Contract Privacy Boundary — and an Honest Legal Distinction

Running PDF inspection, ink trimming, and PNG embedding 100% inside the browser gives a verifiable privacy guarantee: open your browser's DevTools Network tab (or turn off Wi-Fi after loading the page) and sign an employment agreement, tax form, or NDA knowing zero contract bytes ever touch a remote server.

At the same time, good engineering tools should be candid about what they produce:
- **Visual / electronic signatures (handwritten ink, typed signature, date, or stamp embedded into PDF):** Fast and widely accepted for everyday NDAs, freelance quotes, lease forms, and internal approvals.
- **Cryptographic digital signatures (CA-backed PKI / PAdES X.509 certificates):** Required when a counterparty or regulator explicitly asks for a certificate-backed tamper seal verifiable in Acrobat's signature panel.

Knowing the difference upfront avoids surprises—and saves you from uploading sensitive agreements to cloud SaaS tools when a clean local visual signature is all you need.

**KaloKit PDFSign** ([kalokit.com/pdf-sign](https://kalokit.com/pdf-sign)) implements this browser-local MediaBox Y-axis transform (`page.getSize()`), 2x HiDPI transparent margin auto-trimming, and normalized aspect-locked boundary clamping (`0.08–0.75` width) so contracts stay strictly on your device (cropped `CropBox` offsets and `/Rotate` mapping remain optional extensions for specialized scanned files). Hit a tricky PDF layout in the wild? Write to us at [hello@kalokit.com](mailto:hello@kalokit.com).

---

*KaloKit is an independent software studio and is not affiliated with or endorsed by Etsy, Inc.*
