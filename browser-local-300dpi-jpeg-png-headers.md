---
title: "Why canvas.toBlob() Drops 300 DPI — and How to Write Clean JPEG & PNG Headers in the Browser"
slug: "browser-local-300dpi-jpeg-png-headers"
description: "A practical binary-level guide to physical resolution metadata in browser-generated print files: JPEG JFIF APP0 vs. EXIF APP1 vs. Photoshop APP13 precedence, PNG pHYs chunks with CRC32, Web Worker memory safety, and zero-upload packaging."
keywords:
  - canvas.toBlob 300 dpi
  - jpeg jfif app0 dpi javascript
  - png phys chunk crc32
  - exif app1 app13 resolution priority
  - client-side image processing web worker
updated: "2026"
---

English | [简体中文](./browser-local-300dpi-jpeg-png-headers.zh-CN.md)

# Why `canvas.toBlob()` Drops 300 DPI — and How to Write Clean JPEG & PNG Headers in the Browser

If you build a browser-based print tool, you hit this surprise almost immediately: you carefully size a canvas to `4800 × 7200` pixels (16×24 inches at 300 DPI), call `canvas.toBlob(cb, "image/jpeg", 0.92)`, open the output in Photoshop or macOS Preview, and see:

> **Image Size:** `4800 × 7200 px` — **Resolution: 72 pixels/inch** (`66.7 × 100 in`)

The pixels are right. The metadata isn't. Worse, if you naively patch the JPEG's `JFIF APP0` header on a file exported from Photoshop, Canva, or a camera without checking the rest of the header segments, Photoshop can **still** show `72 ppi` because of competing metadata precedence.

This post walks through what browsers actually emit, the exact byte layouts for clean `300 DPI` JPEG and PNG headers, zero-dependency TypeScript implementations you can drop straight into a Web Worker, and the memory traps that break client-side print tools in Safari.

---

## 1. What Browsers Actually Emit

The HTML Canvas serialization API (`canvas.toBlob()` and `OffscreenCanvas.convertToBlob()`) has no parameter for physical print density (`DPI` or `PPI`). So implementations emit neutral defaults:

- **JPEG:** Typically writes a `JFIF APP0` segment with `units = 0` (aspect ratio only, no physical unit) and `Xdensity = 1, Ydensity = 1`—which desktop viewers fall back to displaying as `72 DPI` or `96 DPI`.
- **PNG:** Omits the optional `pHYs` chunk altogether, so viewers again assume `72` or `96 DPI`.

For screens, this makes zero difference. For professional print tools, Etsy buyers, and print-on-demand labs that validate embedded DPI headers, it triggers false low-resolution warnings.

The good news: fixing both formats in memory takes roughly 220 lines of dependency-free TypeScript on raw `Uint8Array` bytes—no server, no WASM, and no image re-encoding.

---

## 2. JPEG: `JFIF APP0`, `EXIF APP1`, and the `APP13` Precedence Trap

JPEG stores metadata inside marker segments between `SOI` (`0xFF 0xD8`, Start of Image) and `SOS` (`0xFF 0xDA`, Start of Scan). Physical resolution can live in **three different segments**:

1. **`JFIF APP0` (`0xFF 0xE0`)** — Baseline density fields (`units`, `Xdensity`, `Ydensity`).
2. **`EXIF APP1` (`0xFF 0xE1`)** — TIFF IFD0 tags `XResolution` (`0x011A`), `YResolution` (`0x011B`), and `ResolutionUnit` (`0x0128`, where `2` = inches). XMP inside `APP1` (`http://ns.adobe.com/xap/1.0/\0`) can also carry `tiff:XResolution` / `tiff:YResolution`.
3. **`Photoshop APP13` (`0xFF 0xED`)** — Adobe Image Resource Block `0x03ED` (`1005`, `ResolutionInfo`).

### The Real-World Precedence Trap

Desktop apps do not read those three segments equally. In practice, Adobe software and several print pipelines obey:

```text
Photoshop APP13 (highest)  >  EXIF APP1 / XMP  >  JFIF APP0 (lowest)
```

If a JPEG originally carried `72 ppi` inside `APP13` or `EXIF APP1` and your code only overwrites `JFIF APP0`, Photoshop and macOS Preview may silently ignore your `APP0` value and keep displaying `72 ppi`.

For a canvas-re-encoded print export—where pixels are already decoded upright into an RGB/RGBA buffer—stripping `APP1` (EXIF/XMP) and `APP13` (Photoshop IRB) while writing one canonical `JFIF APP0` solves three problems at once:

- Zero conflicting DPI values across Photoshop, Preview, Windows Explorer, and print labs.
- No double-rotation bugs from stale EXIF `Orientation` (`0x0112`) tags.
- Accidental GPS, camera serial, and editing-history metadata is automatically removed (a practical privacy bonus).

> **Color profile caveat:** Do **not** blindly strip `APP2` (`0xFF 0xE2`). That is where embedded `ICC_PROFILE` color profiles live. Keep unknown or color-critical segments (`APP2`, `DQT`, `DHT`, `DRI`, `SOF*`) untouched unless you intentionally re-tag sRGB.

### Exact Byte Layout of a 300 DPI `JFIF APP0` Segment (18 Bytes)

| Offset | Hex Bytes | Meaning |
| --- | --- | --- |
| `0–1` | `FF E0` | Marker: `APP0` |
| `2–3` | `00 10` | Length: `16` bytes (includes these 2 length bytes) |
| `4–8` | `4A 46 49 46 00` | Identifier: ASCII `"JFIF\0"` |
| `9–10` | `01 01` | Version: `1.01` |
| `11` | `01` | Density units: `1` = dots per inch (`0` = no unit, `2` = dots/cm) |
| `12–13` | `01 2C` | `Xdensity`: `300` (big-endian `uint16`) |
| `14–15` | `01 2C` | `Ydensity`: `300` (big-endian `uint16`) |
| `16` | `00` | `Xthumbnail`: `0` |
| `17` | `00` | `Ythumbnail`: `0` |

### Safe JPEG Marker Parser & 300 DPI Writer (TypeScript)

A few parser edge cases matter in real files:
- Always stop scanning at **`SOS` (`0xFF 0xDA`)** or **`EOI` (`0xFF 0xD9`)**—never walk into entropy-coded scan data or you will mistake random image bytes for markers.
- Skip repeated `0xFF` fill bytes before a marker byte.
- Handle standalone markers with no 2-byte length field (`0x01` `TEM`, `0xD0–0xD7` `RST0–RST7`).
- Insert the canonical `JFIF APP0` immediately after `SOI` (even if the input had none).

```ts
function matchesAscii(bytes: Uint8Array, offset: number, sig: string): boolean {
  if (offset + sig.length > bytes.length) return false;
  for (let i = 0; i < sig.length; i++) {
    if (bytes[offset + i] !== sig.charCodeAt(i)) return false;
  }
  return true;
}

function assertValidDpi(dpi: number): void {
  if (!Number.isInteger(dpi) || dpi < 1 || dpi > 65535) {
    throw new RangeError(`DPI must be an integer between 1 and 65535 (got ${dpi}).`);
  }
}

function buildJfifApp0(dpi: number): Uint8Array {
  assertValidDpi(dpi);
  const seg = new Uint8Array(18);
  seg[0] = 0xff;
  seg[1] = 0xe0; // APP0
  seg[2] = 0x00;
  seg[3] = 0x10; // length = 16 bytes
  // "JFIF\0"
  seg[4] = 0x4a;
  seg[5] = 0x46;
  seg[6] = 0x49;
  seg[7] = 0x46;
  seg[8] = 0x00;
  seg[9] = 0x01; // major version 1
  seg[10] = 0x01; // minor version 01
  seg[11] = 0x01; // units = 1 (DPI)
  seg[12] = (dpi >>> 8) & 0xff;
  seg[13] = dpi & 0xff;
  seg[14] = (dpi >>> 8) & 0xff;
  seg[15] = dpi & 0xff;
  seg[16] = 0x00; // no thumbnail
  seg[17] = 0x00;
  return seg;
}

/**
 * Intended for canvas-re-encoded upright JPEGs: strips EXIF/XMP APP1
 * (including Orientation) and Photoshop APP13 so APP0 300 DPI wins everywhere.
 */
export function setJpegDpi(jpeg: Uint8Array, dpi = 300): Uint8Array {
  if (jpeg.length < 4 || jpeg[0] !== 0xff || jpeg[1] !== 0xd8) {
    throw new Error("Input is not a valid JPEG stream.");
  }

  const parts: Uint8Array[] = [jpeg.subarray(0, 2), buildJfifApp0(dpi)];
  let offset = 2;
  let sawScanOrEoi = false;

  while (offset < jpeg.length) {
    const markerStart = offset;
    if (jpeg[offset] !== 0xff) {
      throw new Error(`Invalid JPEG marker prefix at offset ${offset}.`);
    }
    while (offset < jpeg.length && jpeg[offset] === 0xff) offset++;
    if (offset >= jpeg.length) break;

    const marker = jpeg[offset++];

    // Stop at Start of Scan (SOS) or End of Image (EOI); copy tail verbatim.
    if (marker === 0xda || marker === 0xd9) {
      parts.push(jpeg.subarray(markerStart));
      sawScanOrEoi = true;
      break;
    }

    // Standalone markers carry no length field.
    if (marker === 0x01 || (marker >= 0xd0 && marker <= 0xd7)) {
      parts.push(jpeg.subarray(markerStart, offset));
      continue;
    }

    if (offset + 2 > jpeg.length) {
      throw new Error("Truncated JPEG segment length.");
    }
    const segLen = (jpeg[offset] << 8) | jpeg[offset + 1];
    const segEnd = offset + segLen;
    if (segLen < 2 || segEnd > jpeg.length) {
      throw new Error(`Corrupt JPEG segment length (${segLen}).`);
    }

    const payloadStart = offset + 2;
    const isOldJfif = marker === 0xe0 && matchesAscii(jpeg, payloadStart, "JFIF\0");
    const isExifApp1 = marker === 0xe1 && matchesAscii(jpeg, payloadStart, "Exif\0\0");
    const isXmpApp1 =
      marker === 0xe1 &&
      matchesAscii(jpeg, payloadStart, "http://ns.adobe.com/xap/1.0/\0");
    const isPhotoshopApp13 =
      marker === 0xed && matchesAscii(jpeg, payloadStart, "Photoshop 3.0\0");

    // Preserve APP2 (ICC_PROFILE), DQT, DHT, SOF, etc.
    if (!isOldJfif && !isExifApp1 && !isXmpApp1 && !isPhotoshopApp13) {
      parts.push(jpeg.subarray(markerStart, segEnd));
    }

    offset = segEnd;
  }

  if (!sawScanOrEoi) {
    throw new Error("Truncated JPEG stream: missing SOS or EOI marker.");
  }

  return concatBytes(parts);
}

function concatBytes(chunks: Uint8Array[]): Uint8Array {
  let total = 0;
  for (const chunk of chunks) total += chunk.length;
  const out = new Uint8Array(total);
  let pos = 0;
  for (const chunk of chunks) {
    out.set(chunk, pos);
    pos += chunk.length;
  }
  return out;
}
```

If you need to preserve EXIF camera metadata for a photography app instead of stripping it, you would parse the TIFF IFD0 directory inside `EXIF APP1` and patch tags `0x011A`, `0x011B`, and `0x0128` in place (handling both `II` little-endian and `MM` big-endian byte orders). For browser-rendered artwork exports, stripping `APP1` and `APP13` is smaller, cleaner, and removes every ambiguity.

---

## 3. PNG: The `pHYs` Chunk & Exact CRC32

PNG uses **pixels per meter**, not pixels per inch. Converting `300 DPI`:

```text
1 inch = 0.0254 meters
300 / 0.0254 = 11811.0236...  →  11811 pixels/meter (0x00002E23)
11811 × 0.0254 = 299.9994 DPI
```

### Exact Byte Layout of a 300 DPI `pHYs` Chunk (21 Bytes)

| Field | Size | Hex Bytes | Meaning |
| --- | --- | --- | --- |
| Length | 4 bytes | `00 00 00 09` | 9-byte payload |
| Type | 4 bytes | `70 48 59 73` | ASCII `"pHYs"` |
| `ppuX` | 4 bytes | `00 00 2E 23` | `11811` pixels per meter (X) |
| `ppuY` | 4 bytes | `00 00 2E 23` | `11811` pixels per meter (Y) |
| `unitSpecifier` | 1 byte | `01` | `1` = meter (`0` = unknown / aspect ratio only) |
| CRC32 | 4 bytes | `78 A5 3F 76` | IEEE CRC32 computed over `Type + Data` (13 bytes) |

Two spec rules prevent broken PNGs:
1. **`pHYs` must appear before the first `IDAT` chunk** (placing it immediately after `IHDR` works for every color type, including indexed PNGs).
2. **At most one `pHYs` chunk is allowed.** If the input already contains one, replace/drop it rather than appending a second.

### Safe PNG `pHYs` Writer (TypeScript)

```ts
const PNG_SIGNATURE = [0x89, 0x50, 0x4e, 0x47, 0x0d, 0x0a, 0x1a, 0x0a];

const CRC32_TABLE = (() => {
  const table = new Uint32Array(256);
  for (let n = 0; n < 256; n++) {
    let c = n;
    for (let k = 0; k < 8; k++) {
      c = c & 1 ? 0xedb88320 ^ (c >>> 1) : c >>> 1;
    }
    table[n] = c >>> 0;
  }
  return table;
})();

function crc32(bytes: Uint8Array): number {
  let c = 0xffffffff;
  for (let i = 0; i < bytes.length; i++) {
    c = CRC32_TABLE[(c ^ bytes[i]) & 0xff] ^ (c >>> 8);
  }
  return (c ^ 0xffffffff) >>> 0;
}

// Reuses assertValidDpi and concatBytes defined in the JPEG section above.
function buildPhysChunk(dpi: number): Uint8Array {
  assertValidDpi(dpi);
  const ppm = Math.round(dpi / 0.0254); // 300 DPI -> 11811
  const chunk = new Uint8Array(21);
  const view = new DataView(chunk.buffer);

  view.setUint32(0, 9, false); // data length = 9
  chunk[4] = 0x70; // 'p'
  chunk[5] = 0x48; // 'H'
  chunk[6] = 0x59; // 'Y'
  chunk[7] = 0x73; // 's'
  view.setUint32(8, ppm, false);
  view.setUint32(12, ppm, false);
  chunk[16] = 1; // unit = meter

  const checksum = crc32(chunk.subarray(4, 17)); // Type + Data
  view.setUint32(17, checksum, false);
  return chunk;
}

export function setPngDpi(png: Uint8Array, dpi = 300): Uint8Array {
  if (png.length < 33 || !PNG_SIGNATURE.every((b, i) => png[i] === b)) {
    throw new Error("Input is not a valid PNG stream.");
  }

  const view = new DataView(png.buffer, png.byteOffset, png.byteLength);
  const parts: Uint8Array[] = [png.subarray(0, 8)];
  const physChunk = buildPhysChunk(dpi);
  let inserted = false;
  let sawIhdr = false;
  let sawIend = false;
  let offset = 8;

  while (offset + 12 <= png.length) {
    const dataLen = view.getUint32(offset, false);
    const chunkEnd = offset + 12 + dataLen;
    if (chunkEnd > png.length) {
      throw new Error("Truncated PNG chunk.");
    }

    const type = String.fromCharCode(
      png[offset + 4],
      png[offset + 5],
      png[offset + 6],
      png[offset + 7],
    );

    if (type === "IHDR") sawIhdr = true;

    // Drop any existing pHYs chunk so we never emit duplicates.
    if (type !== "pHYs") {
      if (type === "IDAT" && !inserted) {
        parts.push(physChunk);
        inserted = true;
      }
      parts.push(png.subarray(offset, chunkEnd));
      if (type === "IHDR" && !inserted) {
        parts.push(physChunk);
        inserted = true;
      }
    }

    offset = chunkEnd;
    if (type === "IEND") {
      sawIend = true;
      break;
    }
  }

  if (!sawIhdr || !inserted || !sawIend) {
    throw new Error("Truncated or invalid PNG stream: missing IHDR or IEND chunk.");
  }

  return concatBytes(parts);
}
```

---

## 4. Staying Fast (and Alive) Inside a Browser

Writing the binary header is the easy part. Keeping a real print-export tool responsive on large 300 DPI images—especially on mobile Safari—comes down to three architectural decisions:

### 1) Watch the Raw RGBA Memory Footprint

An uncompressed 32-bit RGBA buffer is `width × height × 4` bytes. Compare the standard Etsy print masters:

| Target Master | Dimensions | Megapixels | Raw RGBA Buffer |
| --- | --- | --- | --- |
| `11×14 in` @ 300 DPI | `3300 × 4200 px` | `13.9 MP` | **52.9 MiB** |
| `ISO A3` @ 300 DPI | `3508 × 4961 px` | `17.4 MP` | **66.4 MiB** |
| `3:4 (15×20 in)` @ 300 DPI | `4500 × 6000 px` | `27.0 MP` | **103.0 MiB** |
| `4:5 (16×20 in)` @ 300 DPI | `4800 × 6000 px` | `28.8 MP` | **109.9 MiB** |
| `2:3 (16×24 in)` @ 300 DPI | `4800 × 7200 px` | `34.6 MP` | **131.8 MiB** |
| `ISO A2` @ 300 DPI | `4961 × 7016 px` | `34.8 MP` | **132.8 MiB** |
| `3:4 (18×24 in)` @ 300 DPI | `5400 × 7200 px` | `38.9 MP` | **148.3 MiB** |
| `2:3 (24×36 in)` @ 300 DPI | `7200 × 10800 px` | `77.8 MP` | **296.6 MiB** |

Notice that even `ISO A3` crosses iOS Safari's well-known **`~16.7 MP` (`4096 × 4096`) canvas area ceiling**. Calling `drawImage` onto multiple simultaneous offscreen `<canvas>` elements quickly causes silent blank renders or tab crashes.

Two habits prevent OOMs:
- **Process one ratio at a time inside a Web Worker**, append the encoded bytes straight into the ZIP builder, and drop references immediately (calling `imageBitmap.close()` explicitly when finished with decoded bitmaps). Never hold five decoded RGBA buffers in RAM simultaneously.
- **Offer a sane default tier (`Standard`, up to `16×24 in`)** and treat `Large` (`24×36 in`) as a desktop opt-in with graceful fallback warnings on constrained devices. For matte-border (`Fit`) layouts, compositing directly into a typed RGBA buffer avoids allocating extra intermediate canvas surfaces.

### 2) Fit Hard Upload Limits with Bounded Binary Search

For platforms with a 20 MB per-file / 5-file ceiling like Etsy, target **`19 MiB` (`19,922,944 bytes`)** per JPEG and per ZIP archive—that single threshold clears **both** decimal `20 MB` (`20,000,000 bytes`) and binary `20 MiB` (`20,971,520 bytes`). (By contrast, a `19.5 MiB` / `20,447,232-byte` guard only clears binary `20 MiB` and would still trip a strict decimal check.)
- Run a short binary search over JPEG quality in `[0.82, 0.95]` (~5 iterations max).
- Never drop blindly below `0.82` without warning—fine lines and typography degrade visibly.
- When combined archives still pass your target cap, pack files greedily into numbered volumes (`Part1_of_2.zip`, `Part2_of_2.zip`) so buyers keep full resolution.

### 3) Verify Outputs Against Real Tools, Not Just Canvas Dimensions

Unit tests should assert raw header bytes **and** you should spot-check generated files with standard CLI inspectors:

```bash
# macOS built-in metadata check
sips -g dpiWidth -g dpiHeight output.jpg

# Cross-platform (ExifTool)
exiftool -XResolution -YResolution -ResolutionUnit -PixelsPerUnitX -PixelsPerUnitY -PixelUnits output.jpg output.png

# ImageMagick
identify -format "%wx%h %x x %y %U\n" output.jpg output.png
```

Confirm that JPEG `XResolution` / `YResolution` report `300` with no stale `APP13` or `EXIF` density overrides remaining; for PNG, ExifTool should report `Pixels Per Unit X/Y: 11811` with `Pixel Units: meters`, while ImageMagick converts metric `pHYs` to `118.11 PixelsPerCentimeter` (`118.11 × 2.54 ≈ 300`).

---

## Why Keep Print Packaging Local

For high-resolution print files, keeping resizing, header injection, PDF guide generation, and ZIP packaging strictly on the client isn't just a privacy story. It also eliminates server bandwidth bills, temporary object storage cleanup, and CPU timeouts on serverless tiers. Users can open DevTools (or turn on airplane mode) and verify for themselves that zero image bytes leave their machine.

We use this exact pipeline in **KaloKit PrintPack** ([kalokit.com/printpack](https://kalokit.com/printpack)), a browser-local 300 DPI print packager for digital wall art creators. Run into weird JPEG segments from a real print lab? Send a note to [hello@kalokit.com](mailto:hello@kalokit.com).

---

*KaloKit is an independent software studio and is not affiliated with or endorsed by Etsy, Inc.*
