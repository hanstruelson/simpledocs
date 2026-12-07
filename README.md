# Folio

A browser-based writing prototype with a bottom formatting ribbon and custom on-screen keyboard.

## Run

Open `index.html` in a modern browser, or serve this directory over HTTP (for example `python3 -m http.server 5173`). Documents autosave asynchronously to IndexedDB when available, with a localStorage fallback.

## Included

- Content-editable document with bold, italic, underline, strike-through, text/highlight color, headings, lists, alignment, links, tables, images, and a simple bar chart card.
- Bottom ribbon with icon-first controls using Material Symbols Rounded.
- Custom touch keyboard with nearest-key hit testing (including gaps), long-press alternate characters, shift, number/symbol layout, return/backspace/space, and an accessory row for keyboard visibility, tab, copy, rich paste, and paste-match-style.
- Autosave, word/character counts, search, zoom, focus mode, and dictation where the browser supports it.
- Basic `.docx` import/export. Import reads Word paragraphs and simple tables, heading styles, inline bold/italic/underline, alignment, and numbering. Export writes a minimal OOXML package with paragraphs, inline formatting, lists, alignment, and tables.

## Compatibility and architecture

This is a browser editor prototype, not a full Word or Excel replacement. Legacy binary `.doc` files, `.xlsx`, collaborative editing, full pagination fidelity, embedded image round-tripping, and editable chart data in Word exports are not supported. The chart card is a simple browser-side bar chart; its values are exported as descriptive text.

The current document is rich HTML in `contenteditable`, autosaved as an HTML snapshot in IndexedDB when available. Existing localStorage documents migrate on load; failed IndexedDB writes fall back to localStorage. The browser performs text shaping and layout. This keeps the current prototype compatible with browser input, selection, accessibility, and complex scripts, but it does not use a custom B-tree, worker-based layout, C++ HarfBuzz, or GPU glyph renderer. The localStorage fallback remains subject to browser quota limits, including for embedded images.

For a future custom renderer, store text and formatting in a run-aware document tree with leaves near 1024 code points, plus paragraph and line-box summaries. Treat HarfBuzz clusters and unsafe-to-break boundaries as the unit of shaping invalidation; a character cannot own a stable glyph pointer because ligatures, combining marks, bidi reordering, and contextual scripts map many-to-many between text and glyphs. Keep shaped run data separate from source text. A future GPU glyph atlas should use explicit resource lifetimes and a cache key containing the font resource, variation settings, features, glyph ID, and pixel size; GPU textures need explicit disposal, so a weak map alone is not sufficient. A browser C++ HarfBuzz integration would need a WebAssembly build and a custom rendering pipeline before worker/GPU layout can replace the browser engine safely.

## Verification

A headless Chromium pass checked keyboard gap selection, long-press accents, shift, accessory tab, IndexedDB save/restore, migration from localStorage, localStorage fallback, basic DOCX import/export, ZIP/XML validity, and a 390 px viewport. It does not establish compatibility with Microsoft Word versions or Excel.
