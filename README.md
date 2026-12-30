English | [简体中文](./README.zh-CN.md)

# KaloKit Engineering & Product Notes

Firsthand engineering write-ups, practical digital-print references, AI workflow notes, and independent software essays from [KaloKit](https://kalokit.com)—an independent software studio building quiet, practical tools across web apps, AI-assisted workflows, desktop utilities, and open-source micro-tools.

## Published Articles (7 Bilingual Guides)

- [Zero-Knowledge Encrypted Clipboard: Architecture of a One-Time Cross-Device Text Drop](./zero-knowledge-encrypted-clipboard.md) — End-to-end encrypted cross-machine text sharing without logging into chat apps: 32-character ambiguity-free pickup codes, domain-separated `SHA-256` lookup hashes, per-drop random `salt`/`iv` with 120k `PBKDF2-SHA256` + `AES-256-GCM` and optional extra passphrase, atomic SQLite `DELETE ... RETURNING` burn-after-reading, and streaming body limits.
- [Offline PDF Signing in the Browser: Coordinate Math, 2x HiDPI Auto-Trimming & Bounds Clamping](./offline-pdf-signing-coordinates.md) — Client-side PDF signature and stamp placement without uploading contracts: DOM top-left to PDF MediaBox bottom-left Y-axis conversion, 2x HiDPI transparent margin auto-trimming, aspect-locked boundary clamping (`0.08–0.75`), and extension notes for cropped or rotated PDFs.
- [Wall Art Print Size Cheat Sheet: 5 Standard Ratios, Pixels & Frame Mapping](./wall-art-print-size-cheat-sheet.md) — Fast desk reference mapping all 5 standard ratios (`2:3`, `3:4`, `4:5`, `ISO A`, `11×14`) to 300 DPI pixels, IKEA/US/EU retail frames, crop margins, and copy-ready buyer listing text.
- [How to Check and Fix Real 300 DPI Without Photoshop (macOS, Windows & CLI)](./check-real-300dpi-without-photoshop.md) — Verify both pixel dimensions and embedded DPI metadata using macOS Preview/`sips`, Windows Properties/PowerShell, or the lossless open-source CLI [`kalokit/print-dpi`](https://github.com/kalokit/print-dpi).
- [Why `canvas.toBlob()` Drops 300 DPI — and How to Write Clean JPEG & PNG Headers in the Browser](./browser-local-300dpi-jpeg-png-headers.md) — Exact byte layouts for JPEG `JFIF APP0` vs. `EXIF APP1` / `APP13` precedence, PNG `pHYs` chunks with CRC32, Web Worker memory ceilings, and zero-dependency TypeScript code.
- [Etsy Print Ratios & the 20 MB Limit: Complete Reference Guide (2026)](./etsy-print-ratios-and-20mb-guide.md) — Complete 300 DPI pixel tables across all five standard frame ratios, crop math, JPEG vs. PNG rules, and practical ways to stay under Etsy's 5-file / 20 MB ceiling.
- [Local vs. Cloud Software: Privacy Tradeoffs and Honest Pricing](./local-vs-cloud-pricing-principles.md) — Why zero-server local tools belong on one-time pricing, why AI and cloud compute fit transparent non-expiring credit packs, and how to judge when work should stay on your device.

## Questions, Corrections & Topic Requests

Have a question about print sizing, DPI headers, browser-local tooling, or independent software architecture? Open a thread in **[GitHub Discussions](https://github.com/kalokit/notes/discussions)**—we answer directly and fold useful answers back into these notes.

---

*KaloKit is an independent software studio and is not affiliated with or endorsed by Etsy, Inc.*
