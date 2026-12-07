PDF Merger
A single-file, browser-based PDF merger. Drop in PDFs, drag pages to reorder, rename the output, and merge — all 100% client-side. No server, no build step, no uploads. Just save the file as .html and open it.

How to Use
Open pdf-merger.html in any modern browser (Chrome, Firefox, Edge, Safari).

Add PDFs — drag and drop them onto the drop zone, or click it to browse.

Reorder — drag any page card onto another to rearrange. Pages from different files can be interleaved freely.

Preview — hover a page and click 🔍 to open a full-screen zoomable preview.

Remove — hover a page and click ✕ to delete it.

Name it — edit the filename in the top-right box (default: merged.pdf).

Merge — click Merge (or press Enter in the filename box) to download the merged PDF.

Features
Page-level reordering — reorder across multiple PDFs, not just file order

Drag & drop — native HTML5 drag and drop, works on desktop and touch

Crisp thumbnails — rendered via pdf.js at retina resolution

Full-screen preview — zoom with scroll/buttons, drag to pan, keyboard shortcuts (Esc close, +/− zoom, 0 fit)

Per-page delete — remove individual pages before merging

Editable output filename — sanitizes illegal characters automatically

Encrypted PDF support — handles most password-less encrypted files via ignoreEncryption

Clear all — reset everything in one click

100% private — nothing ever leaves your device; no network requests after initial load

Tech
pdf-lib — PDF parsing and merging

pdf.js — page rendering for thumbnails and preview

Vanilla HTML/CSS/JS — no framework, no bundler

Notes
Requires an internet connection on first load to fetch the two CDN libraries (~1 MB total). For fully offline use, download both libraries locally and update the <script> tags.

Best in Chrome, Edge, or Firefox on desktop. Mobile works but dragging is cramped.
