---
title: "How to Check and Fix Real 300 DPI Without Photoshop (macOS, Windows & CLI)"
slug: "check-real-300dpi-without-photoshop"
description: "A practical guide to checking both pixel dimensions and embedded DPI metadata on macOS, Windows, and the command line—and fixing 72/96 DPI headers losslessly without Photoshop."
keywords:
  - check 300 dpi without photoshop
  - fix 72 dpi to 300 dpi
  - macos sips check dpi
  - windows image dpi properties
  - lossless dpi metadata fix
updated: "2026"
---

English | [简体中文](./check-real-300dpi-without-photoshop.zh-CN.md)

# How to Check and Fix Real 300 DPI Without Photoshop (macOS, Windows & CLI)

A common frustration for printable wall art sellers and designers: you export a crisp `4800 × 7200 px` image, upload it to an Etsy listing or print lab, and a buyer messages you a screenshot saying **"Low resolution — 72 DPI."**

You do not need a Photoshop subscription to diagnose or fix this. In under a minute, you can check whether a file is *truly* 300 DPI on macOS, Windows, or the terminal—and patch a missing or wrong DPI header without re-compressing a single pixel.

---

## 1. Real 300 DPI Has Two Separate Checks

Before trusting any "300 DPI" badge, verify **both** of these:

1. **Pixel math (the real detail):** Divide pixel width and height by `300` to find the maximum sharp print size in inches.
   - Example: `4800 × 7200 px ÷ 300 = 16 × 24 in` at true 300 DPI.
   - Example: `1200 × 1800 px ÷ 300 = 4 × 6 in` at true 300 DPI. Writing `300` into its DPI metadata will **never** turn it into a sharp `16 × 24 in` poster.
2. **Embedded DPI header (what apps and print kiosks read):** JPEG stores physical density inside `JFIF APP0` (and sometimes conflicting values in `EXIF APP1` or `APP13`), while PNG stores pixels-per-meter inside a `pHYs` chunk (`11811 px/m ≈ 300 DPI`). Web canvas exports and many online tools strip these tags or default to `72` / `96 DPI`.

If Check #1 passes (`pixels ≥ inches × 300`) and only Check #2 fails (`72` or `96 DPI`), you only need a **lossless metadata header fix**—no re-exporting or quality loss required.

---

## 2. Check Real DPI on macOS (Zero Installs)

### Option A: macOS Preview (GUI)
1. Open the JPEG or PNG in **Preview**.
2. Press **`⌘I`** (or `Tools → Show Inspector`).
3. Under the **General Info** tab, verify both **Image Size** (pixels) and **Image DPI** (`300 pixels/inch`).
4. For JPEGs, click **More Info → JFIF** (and **EXIF** if present) to make sure two metadata blocks are not reporting conflicting DPI numbers (for example, `JFIF = 300` while `EXIF = 72`).

### Option B: Built-in `sips` Command (Terminal)
macOS ships with `sips`, so you can inspect an entire folder in one command:

```bash
sips -g pixelWidth -g pixelHeight -g dpiWidth -g dpiHeight poster.jpg
```

Sample output for a healthy `16 × 24 in` print file:

```text
  pixelWidth: 4800
  pixelHeight: 7200
  dpiWidth: 300.000
  dpiHeight: 300.000
```

> **Note on `sips -s dpiWidth 300`:** `sips` can rewrite DPI, but for JPEG files it may re-encode the image or leave stale EXIF density tags behind. For lossless byte-level header fixes, prefer a dedicated metadata patcher (Section 4).

---

## 3. Check Real DPI on Windows (Zero Installs)

### Option A: File Explorer Properties (GUI)
1. Right-click the image file and choose **Properties**.
2. Open the **Details** tab.
3. Scroll to the **Image** section and check:
   - **Dimensions** (e.g., `4800 × 7200`)
   - **Horizontal resolution** (`300 dpi`)
   - **Vertical resolution** (`300 dpi`)

If it displays `96 dpi` or `72 dpi` while your pixel dimensions are large enough (`4800 × 7200`), the file is missing a proper 300 DPI header.

### Option B: Built-in PowerShell One-Liner
Open PowerShell inside the folder containing your artwork and run:

```powershell
Add-Type -AssemblyName System.Drawing
$img = [System.Drawing.Image]::FromFile((Resolve-Path "poster.jpg"))
[PSCustomObject]@{
  WidthPx  = $img.Width
  HeightPx = $img.Height
  DpiX     = [Math]::Round($img.HorizontalResolution)
  DpiY     = [Math]::Round($img.VerticalResolution)
  MaxIn300 = "{0:N1} x {1:N1} in" -f ($img.Width / 300), ($img.Height / 300)
}
$img.Dispose()
```

---

## 4. Inspect & Fix 300 DPI Losslessly from the CLI (`kalokit/print-dpi`)

Re-opening a JPEG in an image editor just to change its DPI from `72` to `300` and clicking *Save* decodes and re-compresses the image—introducing generational JPEG artifacts and occasionally bloating the file size past Etsy's 20 MB limit.

Because DPI lives in a tiny binary header segment, the clean fix is patching **only** the metadata bytes while keeping the compressed image data bit-for-bit identical:

- **JPEG:** Write `300 × 300 DPI` into `JFIF APP0` and strip or synchronize conflicting `EXIF APP1` / `APP13` resolution fields so macOS Preview, Windows Explorer, Photoshop, and print-shop RIPs all agree on `300 DPI`.
- **PNG:** Insert or update the `pHYs` chunk to `11811 × 11811 pixels/meter` (unit = meter) with a valid CRC32 checksum.

We released **[kalokit/print-dpi](https://github.com/kalokit/print-dpi)** under the MIT license—a zero-dependency Node.js (≥ 20) CLI and ESM library built specifically for this job. It inspects JPEG and PNG DPI headers, flags conflicting metadata blocks, evaluates which standard frame sizes your pixel count supports at 300 DPI, and patches headers losslessly without re-encoding image pixels.

> **Sanity rule before fixing:** Only patch a file to `300 DPI` when its native pixel dimensions actually support your target print size (`inches × 300`). If an image is `1500 × 2100 px`, patching it to `300 DPI` accurately labels it as a sharp `5 × 7 in` print—not a `16 × 24 in` poster.

---

## 5. When You Need Full 5-Ratio Packaging Too

Inspecting or patching a single file's DPI header takes seconds with `sips`, PowerShell, or **[kalokit/print-dpi](https://github.com/kalokit/print-dpi)**.

When you also need to turn one master artwork into all **5 standard wall art ratios** (`2:3`, `3:4`, `4:5`, `ISO A`, `11×14`), keep every ZIP under Etsy's 20 MB cap, write clean 300 DPI headers automatically, and generate a matching buyer Print Size Guide PDF, check out **[KaloKit PrintPack](https://kalokit.com/printpack)**. Everything runs locally in your browser with zero file uploads.

---

*KaloKit is an independent software studio and is not affiliated with or endorsed by Etsy, Inc.*
