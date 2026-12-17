# Folio PDF Studio

A PDF editor that runs entirely in the browser. Files are processed on your device and never uploaded.

**Live site:** https://amit33-design.github.io/github-slideshow/

## Features

The site opens on an **All tools** page: pick a task (Edit, Fill & sign, Merge, Split, Organize, Compress, Watermark, Page numbers, Redact, Edit a scan, and the three converters), choose a file, and it opens ready for that task.

- **Stamps** — check marks, crosses, today's date, and boxed word stamps (Approved, Paid, Draft, Confidential), in any color.
- **Find text** — Ctrl+F (or More → Find text) highlights every match and steps through them.
- **Watermark** — diagonal or horizontal text at a chosen size, color and opacity, on all pages or a selection; removable.
- **Page numbers** — six positions, four formats ("Page 1 of 9", "1 / 9"…), any starting number; they stay editable.
- **Compress** — Light keeps text selectable; Balanced and Strong save pages as images. Shows the size before and after, and won't save a file that is no smaller.
- **Edit PDF** — edit existing text, add text, highlight, white-out, redact (content is permanently removed), shapes, freehand drawing, images and signatures (signatures can be saved on your device and reused in one tap); fill PDF forms; reorder, rotate, delete and insert pages; merge PDFs; extract or split pages; undo/redo.
- **Text recognition (OCR)** — scanned PDFs and PDFs whose text was saved as shapes have no editable text; Edit text offers to recognize it on the device (tesseract.js, English), after which each line or table cell can be tapped and edited.
- **Word to PDF** — `.docx` to PDF with selectable text (headings, bold/italic, lists, tables, images).
- **PDF to Word** — PDF to editable `.docx`; scanned pages are inserted as images.
- **Images to PDF** — combine JPG/PNG/WebP images into one PDF.

## Mobile

Works on phones and tablets: pinch with two fingers to zoom, swipe with one finger to scroll, tap a line in Edit text mode to retype it, and tap selected text again to edit it. On a computer, Ctrl (or Cmd) + scroll zooms.

On a phone the tools sit in a labelled dock at the bottom of the screen, within reach of your thumb. Font, size and color controls appear just above it only when the current tool or selected item uses them, with one-tap color swatches. The **Pages** button opens a panel to rotate, reorder, delete, add, merge, extract and split pages. A dot on **Save** marks unsaved edits, and the browser asks before you leave with unsaved work.

## How it works

A single static `index.html`. Libraries load from cdnjs: pdf.js 3.11.174 (rendering), pdf-lib 1.17.1 (writing PDFs), mammoth 1.6.0 (reading .docx) and JSZip 3.10.1 (writing .docx).

## Known limits

- Edited and added text uses the standard PDF fonts (Helvetica, Times, Courier); characters outside Western European alphabets become "?".
- PDF to Word rebuilds paragraphs, not exact layout; tables and columns become plain lines. PDF to Word does not run OCR; scanned pages are inserted as images.
- Legacy `.doc` files are not supported; save as `.docx` first.
- Encrypted PDFs are saved with pages as images.

## Run locally

Open `index.html` in a browser, or serve the folder: `python3 -m http.server`.
