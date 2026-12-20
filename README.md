# PathAdd Desk

**A private, local-first productivity workspace for Windows.** Search your local AI chat history, find any file by name, search inside documents, scanned pages and videos, then inspect, clean, protect and export what you find — without uploading your content.

![PathAdd Desk local search workspace on Windows](https://pathadd.com/tools/desk/gallery/desk1-en.png)

- **Official website**: [English](https://pathadd.com/en/tools/desk/) · [简体中文](https://pathadd.com/zh/tools/desk/)
- **Microsoft Store**: [PathAdd Desk for Windows 10/11](https://apps.microsoft.com/detail/9ngrhkndbmc9)
- **Portable ZIP (Windows x64)**: [Download from the official site](https://pathadd.com/en/tools/desk/#download)
- **Install with WinGet**: `winget install 9NGRHKNDBMC9`
- **Store deep link**: `ms-windows-store://pdp/?productid=9NGRHKNDBMC9`
- **Demo videos**: [English walkthrough](https://youtu.be/bJWKA-g-aTY) · [中文演示](https://youtu.be/FkEpyz9Pbok)

---

## What You Can Do

| Capability | What it does for you |
| --- | --- |
| **Search local AI chat history** | Rediscover earlier answers, code snippets, architecture decisions, SQL fixes and test notes across locally stored sessions from 13+ IDE and CLI assistants. Browse complete multi-turn threads with code blocks, tables and diagrams. Original session files stay untouched and read-only. Export useful threads to Word or PDF, or turn one into a report after confirmation. |
| **Find any file by name** | Locate files across every drive at millisecond speed, with storage-aware scheduling for both SSDs and HDDs. Search millions of filenames without waiting for a full scan. |
| **Search inside your documents** | Find the document by what it says, not what it is called. Index PDFs, Office documents, source code, configuration files, logs and engineering text offline, with live updates as files change. |
| **Search scanned pages and images** | Extract and search text from screenshots, photos and scanned PDFs with bundled offline OCR — including Chinese and English — even when a file has no text layer. |
| **Search video dialogue, lyrics and on-screen text** | Find the exact line you remember from subtitles, lyrics or text visible in the video frames. Click a result to jump to that second and play it inline. |
| **Inspect and compare files before opening** | Verify what a file really is using its magic bytes, check macros and calculate SHA-256, then compare two files byte by byte or compare documents to catch even a one-character edit. |
| **Free up disk space** | Discover large files, review recent changes and safely move unneeded files to the Recycle Bin. |
| **Remove hidden metadata and redact documents** | Batch-clean EXIF, GPS location, camera details, C2PA and PDF metadata before sharing photos or files. Redact sensitive passages in Word documents before handing them over. |
| **Encrypt files and store passwords offline** | Protect files locally with AES-256-GCM, and keep credentials in a built-in offline password vault using AES-256-GCM with PBKDF2-SHA256 key derivation. |
| **Build an evidence timeline** | Turn chat screenshots, emails, event notes and supporting files into an organized, exportable timeline for claims, reviews and handovers. |
| **Turn Markdown into Word or PDF** | Export polished `.docx` or PDF documents locally with editable native equations, Mermaid diagrams, tables, code blocks and professional templates — no watermark. |

---

## Screenshots

| Organized search across drives | Offline OCR for screenshots and scanned PDFs |
| :---: | :---: |
| ![PathAdd Desk file search workspace](./indexdb.png) | ![PathAdd Desk offline OCR](https://pathadd.com/tools/desk/gallery/orc-en.png) |

| Video and subtitle search with inline playback | File inspector: type, macros and checksum |
| :---: | :---: |
| ![PathAdd Desk video text search](https://pathadd.com/tools/desk/gallery/video1-search-en.png) | ![PathAdd Desk file inspector](https://pathadd.com/tools/desk/gallery/file-inspector.png) |

| Metadata and location scrubber | Evidence timeline |
| :---: | :---: |
| ![PathAdd Desk metadata scrubber](https://pathadd.com/tools/desk/gallery/metadata-scrubber.png) | ![PathAdd Desk evidence timeline](https://pathadd.com/tools/desk/gallery/evidence-en.png) |

---

## Who It Is For

- **Developers and AI power users**: Recover important answers from past local AI coding sessions, search code and logs, compare files and turn useful sessions into shareable documents.
- **Legal, audit, finance, HR and insurance teams**: Run local e-discovery across contracts, invoices, claim photos and scanned PDFs, inspect attachments before opening them, redact sensitive content and keep evidence organized.
- **Hardware, embedded, industrial and manufacturing teams**: Search datasheets, PLC programs, FPGA/HDL source and CAD/CNC text in air-gapped or low-connectivity environments.
- **Privacy-conscious individuals and media collectors**: Find a remembered movie line or lyric, locate old photos by text, clean location metadata and keep passwords off the cloud.

---

## Built for Local Privacy

- **Local by default**: Search, OCR, indexing, inspection, redaction, encryption and document export run on your PC.
- **No account and no administrator rights required**: Install from Microsoft Store or use the portable ZIP.
- **No telemetry and no content uploads**: Your files, chats and passwords are not sent to PathAdd.
- **Read-only history search**: Local AI session files are indexed without changing the originals.
- **Optional network feature is explicit**: Everything works offline. The optional **Write a Report** feature can use a compatible model endpoint that you configure yourself, and only sends data after you explicitly confirm the network request.

---

## Supported Content and Honest Boundaries

- **AI chat sources**: Reads sessions already stored on disk by supported IDE and CLI tools. It does not fetch chats that exist only in the cloud or were never written locally.
- **Filename search**: Uses NTFS volume metadata and change-journal catch-up, with SSD/HDD-aware scheduling and background updates across multiple drives.
- **Document search**: Handles plain text, text-layer PDFs, Word/Excel/PowerPoint/RTF, source code, configuration and log files, plus engineering formats such as `.dxf`, `.step`, `.nc`, `.gcode`, `.st`, `.scl`, `.awl`, `.l5x`, `.v`, `.sv`, `.vhd` and `.xdc`. Log files are capped at 50 MiB per file, and long Base64 payloads are skipped during indexing.
- **Offline OCR**: Processes PNG, JPG and BMP images and scanned PDFs up to 32 MiB per file and up to 40 PDF pages. It is designed for text recognition, not handwriting or damaged-image recovery.
- **Video search**: Uses embedded or external subtitle tracks (`.srt`, `.vtt`, `.ass`), lyrics and OCR of on-screen text. Results depend on the quality of the subtitle or visible text.
- **Platform**: Available for Windows 10 (1809+) and Windows 11 on x64. A macOS version is not yet available.

---

## Free Trial and Read-Only Grace Mode

- **7-day full-featured trial**: Try full-disk indexing, AI chat search, content search, offline OCR and the local password vault.
- **Your data stays accessible**: After the trial ends, indexed search, password viewing/copying/backup and decryption of your own credentials remain available in read-only mode. Existing data is never deleted to enforce a trial limit.

---

## Feedback and Support

- **Email**: [support@pathadd.com](mailto:support@pathadd.com)
- **Bug reports and feature requests**: [Open an issue](https://github.com/pathadd/pathadd-desk/issues)
- **More local-first tools**: [pathadd.com/en](https://pathadd.com/en/) · [github.com/pathadd/pathadd](https://github.com/pathadd/pathadd)
