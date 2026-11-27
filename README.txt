# FileMaster starter website

## Run locally
1. Extract the ZIP.
2. Open `index.html` in a modern browser.
3. Internet is required for the PDF and QR libraries loaded from CDNs.

## Included working tools
- Image to PNG/JPG/WebP
- Image compression (JPEG output)
- Image resize
- Text to PDF (standard Latin font)
- Merge PDF
- Extract a PDF page range
- CSV to JSON (quoted cells supported)
- JSON to CSV
- Base64 encode/decode
- URL encode/decode
- Word/character/line counter
- QR code generator

## Important limitations
- Files are processed in the browser where possible; no upload server is included.
- Text-to-PDF uses a standard font and may not render complex scripts such as Hindi correctly.
- This is a starter release, not a complete replacement for commercial conversion suites.
- Audio/video conversion, PDF-to-Word, OCR, password-protected PDF handling, batch processing and advanced PDF compression are not included yet.
- Third-party libraries are loaded from CDNs. For production, review licenses, pin versions, self-host dependencies where appropriate, and test on target devices.
- Very large files may exceed available browser memory.

## Free publishing
Upload `index.html` to a public GitHub repository, then enable GitHub Pages from Settings -> Pages -> Deploy from a branch -> `main` -> `/ (root)`.
