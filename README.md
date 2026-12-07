# Folio

A browser-based writing prototype with a bottom formatting ribbon and custom on-screen keyboard.

## Run

Open `index.html` in a modern browser, or serve this directory over HTTP (for example `python3 -m http.server 5173`). The document autosaves in local storage in the current browser.

## Included

- Content-editable document with common text formatting, lists, alignment, links, tables, images, and a simple bar chart card.
- Bottom ribbon with icon-first controls using Material Symbols Rounded.
- Custom touch keyboard with nearest-key hit testing, long-press alternate characters, shift, punctuation, an accessory row, and clipboard actions.
- Local autosave, search, zoom, focus mode, dictation where supported, and a basic Word `.docx` import/export path.

## Scope

This is a browser editor prototype. The browser shapes text through its own font engine; a per-character glyph pointer model would mis-handle ligatures, combining marks, bidirectional text, and contextual scripts. The `.docx` path handles basic paragraphs and inline bold, italic, underline, and alignment. It does not implement Microsoft's full Word or Excel feature sets, collaborative editing, pagination fidelity, or HarfBuzz/GPU text rendering.
