# DocShrink v6 — What was fixed & added (1 Dec 2026)

Single file: `index.html` — just replace your old file with this one. No build step, no server. Everything still runs 100% locally in the browser.

## Hidden bugs fixed
1. **Slider drag was broken** — every tiny slider movement rebuilt the whole page grid and reset the slider mid-drag. Now only the value label updates while dragging; the UI syncs once on release. Page-grid scroll position is also preserved across re-renders.
2. **Status icon never changed** — Lucide replaces the `<i>` icon tag with an `<svg>`, so the saved reference pointed at a detached node; success/error icons silently never updated. Same bug meant the **file-type icon never changed** per format. Both fixed.
3. **Double file-dialog risk** — the hidden file inputs sit inside the drop zones, so their click bubbled back into the zone's click handler. Fixed with stop-propagation.
4. **Many real EPUBs showed no chapters** — chapter/spine parsing used CSS selectors (`spine > itemref`) that return nothing on EPUBs whose XML uses namespace prefixes. Replaced with namespace-safe parsing, plus a fallback that lists the book's XHTML files when the spine is broken/missing.
5. **Trimmed EPUBs had dead links** — removing a chapter left its entries in the book's navigation (`nav.xhtml`) and table of contents (`toc.ncx`), so readers showed broken links. Those are now cleaned too.
6. **Trimmed PPTX files triggered "repair" in PowerPoint** — removed slides stayed listed in `[Content_Types].xml`. Now removed there too.
7. **Wrong image handling inside books/docs** — images were typed only as PNG-or-JPEG by extension, so WebP/BMP/GIF/AVIF images inside EPUB/DOCX/PPTX were mis-decoded and silently skipped. Proper per-extension MIME now; animated GIFs are preserved untouched instead of being flattened.
8. **Range box double-counted** — marking an already-marked page counted it again in the confirmation message.
9. **Auto-Tuner silently forced Grayscale ON** when even the smallest settings didn't fit your target MB — it changed your setting without asking. It no longer does.
10. **Password-protected PDFs** gave a vague error. They now get a clear message explaining the password must be removed first.
11. **Batch image naming** — when the original image was kept (already smallest), it was still renamed to `-compressed.jpg` even if it was a PNG. Name is now honest.
12. **Batch cancel flag** — cancelling a batch didn't reliably stop embedded-image compression inside EPUB/DOCX files; both cancel flags are now checked.

## New features
- **✂️ Trim Book — Keep Only This Range** (the big one for eBooks): enter From–To (e.g. keep pages 10–80 of a 300-page book) and everything outside is removed. Works for PDF pages, EPUB chapters and PPTX slides.
- **Split PDF** — output options: one file, **one PDF per page**, or **chunks of N pages**, delivered as a .zip (lossless Fast-Trim engine, text stays selectable).
- **Merge PDFs** — in Batch Queue, "Merge PDFs in Queue into One" joins 2+ PDFs losslessly in queue order.
- **Remove Odd / Remove Even** buttons — one tap to mark all odd- or even-numbered pages/chapters (front-back scans, blank backs, etc.).
- **Rotate All 90°** for PDFs.
- **Page/chapter filter box** — type to find pages instantly in big books.
- **PDF Title field** — sets the title stored inside the output PDF; Fast Trim also preserves the original title/author.
- **Honesty note** — Deep Compress now clearly warns that it rebuilds pages as images (text no longer selectable, links/bookmarks dropped) and points you to Fast Trim when you only need to remove/trim/split pages.

## Verified (real Chromium, automated, 17/17 passed)
Sample PDF load (6 pages) · slider fix · Trim-to-Range keeps exactly 3/6 pages · trimmed PDF downloads with exactly 3 pages · Split produces a zip of 3 correct page PDFs · remove-range and Remove-Even counts · Rotate All · Deep Compress output is a valid 6-page PDF (1.48 MB → 233 KB on the sample) · Sample EPUB loads 5 chapters · EPUB trim keeps exactly chapters 2–3 and the removed chapter files are actually gone from the output · Batch merge of 2 PDFs → valid 2-page PDF · Batch compress-all downloads a valid zip.
