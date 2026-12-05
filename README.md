# PathAdd Desk

**100% offline Windows 10/11 utility** for instant filename search, multi-core full-text search, offline RapidOCR (screenshots & scanned PDFs), video text/subtitle search, disk cleanup, EXIF/PDF metadata scrubbing, and an AES-256-GCM password vault.

![PathAdd Desk Instant Local File Search on Windows](https://pathadd.com/tools/desk/gallery/desk1-en.png)

- **Official Page**: [pathadd.com/en/tools/desk/](https://pathadd.com/en/tools/desk/) ([中文版](https://pathadd.com/zh/tools/desk/))
- **YouTube Walkthrough**: [English Demo](https://youtu.be/bJWKA-g-aTY) · [中文演示](https://youtu.be/FkEpyz9Pbok)
- **Microsoft Store (v1.0.74.0)**: [apps.microsoft.com/detail/9ngrhkndbmc9](https://apps.microsoft.com/detail/9ngrhkndbmc9)
- **Portable ZIP (Win x64)**: [pathadd-desk-1.0.74.0-win-x64-portable.zip](https://pathadd.com/shared/downloads/desk/pathadd-desk-1.0.74.0-win-x64-portable.zip)
- **Install via CLI**: `winget install 9NGRHKNDBMC9`
- **Store Deep Link**: `ms-windows-store://pdp/?productid=9NGRHKNDBMC9`

---

## Screenshots Gallery

| Indexed Locations (Multi-Drive NTFS Live Monitoring) | Offline RapidOCR (Screenshots & Scanned PDFs) |
| :---: | :---: |
| ![PathAdd Desk Indexed Locations](./indexdb.png) | ![PathAdd Desk Offline RapidOCR](https://pathadd.com/tools/desk/gallery/orc-en.png) |

| Video Text & Subtitle Search (Inline Playback) | Pre-Open File Inspector (Magic Bytes, Macros & SHA-256) |
| :---: | :---: |
| ![PathAdd Desk Video Search](https://pathadd.com/tools/desk/gallery/video1-search-en.png) | ![PathAdd Desk File Inspector](https://pathadd.com/tools/desk/gallery/file-inspector.png) |

| Lossless EXIF/GPS & PDF Metadata Scrubber | Evidence Timeline & Offline Privacy Vault |
| :---: | :---: |
| ![PathAdd Desk Metadata Scrubber](https://pathadd.com/tools/desk/gallery/metadata-scrubber.png) | ![PathAdd Desk Evidence Timeline](https://pathadd.com/tools/desk/gallery/evidence-en.png) |

---

## Who It's Built For

- **Legal e-Discovery, Audit, Finance, HR & Insurance Claims**: Run offline full-text and RapidOCR search across contracts, invoices, claim photos, and scanned PDFs, inspect suspicious attachments before opening, scrub EXIF/GPS and PDF metadata before sharing externally, and encrypt sensitive archives locally—with zero cloud uploads.
- **Air-Gapped Hardware, Embedded, PLC & Manufacturing Teams**: Search scanned component datasheets (RapidOCR), CAD/CNC files (`.dxf`, `.step`, `.nc`, `.gcode`), FPGA/HDL source (`.v`, `.sv`, `.vhd`, `.xdc`), and PLC code (`.st`, `.scl`, `.awl`, `.l5x`) in milliseconds with ~1.5s near-real-time folder monitoring.

---

## Key Capabilities (100% Local · Zero Cloud Uploads)

1. **Smart SSD/HDD Scheduling & Millisecond Filename Search**
   - Automatically detects SSD vs. HDD without admin elevation to pick the optimal scan strategy.
   - Combines NTFS volume metadata with USN journal catch-up for millisecond case-insensitive lookup across millions of files.
2. **Multi-Core Full-Text Content Search (SQLite FTS5 + ~1.5s Folder Watcher)**
   - Trigram + CJK bigram indexing with snippet highlights.
   - Covers plain text, PDFs, Office docs (`.docx`, `.xlsx`, `.pptx`, `.rtf`), source code, logs (≤50 MiB), PLC (`.st`, `.scl`, `.awl`, `.l5x`), FPGA/HDL (`.v`, `.sv`, `.vhd`, `.xdc`), and CNC/CAD text (`.nc`, `.gcode`, `.dxf`, `.step`), while skipping long Base64 blobs.
   - Silent background monitoring updates indexed content ~1.5s after file changes.
3. **Bundled Offline RapidOCR & Video Text Search**
   - Extract and index text locally from pasted screenshots, `.png`/`.jpg`/`.bmp` images, and scanned PDFs (≤32 MiB per file, up to 40 PDF pages) with CJK spacing normalization.
   - Index on-screen video text (RapidOCR), external subtitles (`.srt`/`.vtt`/`.ass`), and lyrics, and click any match to seek and play inline.
4. **Disk Space Cleanup & Local Privacy Tools**
   - Large-file discovery with safe Recycle Bin deletion.
   - Pre-open file inspector & batch EXIF/GPS/C2PA/PDF metadata scrubber.
   - 1 GiB local file encryption (`PAPFILE1`) and an offline **PBKDF2-SHA256 + AES-256-GCM password vault**.

---

## 7-Day Free Trial & Friendly Read-Only Grace Mode

- **7-Day Full-Featured Trial**: Install from Microsoft Store or run the portable ZIP and use full-disk indexing, content search, offline RapidOCR, and the local password vault right away.
- **Read-Only Grace Mode**: After the 7-day trial ends, your existing data is never locked out—indexed search, password viewing/copying/backup, and personal credential decryption remain permanently available.
- **Windows 10 Compatibility Note**: Supports Windows 10 (1809+) and Windows 11. On older Win10 builds (1809–21H2) where the web installer checks OS version, open the Microsoft Store app directly via `ms-windows-store://pdp/?productid=9NGRHKNDBMC9`, run `winget install 9NGRHKNDBMC9`, or download the portable ZIP.

---

## Feedback & Issues

- Found a bug or want to request support for a file format? Open an [Issue](https://github.com/pathadd/pathadd-desk/issues) or email `pathadd.com@gmail.com` (`pathadd@163.com` for Chinese support).
- More local-first web tools & browser extensions: **[pathadd.com/en/](https://pathadd.com/en/)** · **[github.com/pathadd/pathadd](https://github.com/pathadd/pathadd)**
