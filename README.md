# ReadMyText

**ReadMyText** is a standalone, zero-backend static web app for proofreading tables and documents aloud using your browser's built-in **Web Speech API** (`speechSynthesis`). All parsing, text normalization, editing, and speech playback run 100% locally in the browser with no API keys, no server, and no external CDN requests.

Repository: `https://github.com/ajayshelar751/ReadMyText/`

---

## Features

- **Table Mode (`.xlsx`, `.xls`, `.xlsm`, `.ods`, `.csv`, `.tsv`, pasted HTML/CSV/TSV):**
  - **Cell-by-Cell live spotlight** (amber active cell, blue active row, highlighted column header) or **Row-by-Row** continuous reading.
  - **Interactive table controls:** drag column borders to resize (double-click to auto-fit), drag `⋮⋮` header grips to reorder reading sequence, numeric & `DD/MM/YYYY` date-aware column sorting, live row filtering, `Pin Col 1`, text wrap, density, font sizing, inline double-click cell editing, `+ Row`, delete row, and `⬇ Edited CSV`.
  - **Per-column spoken rules:** toggle column inclusion, `Spell` (character-by-character reading for IDs/codes/PRNs), and `Dec` (explicit digit-by-digit decimal reading).
- **Document Mode (`.pdf`, `.docx`, `.txt`, `.md`, pasted prose):**
  - **Sentence-by-Sentence** or **Paragraph-by-Paragraph** reading with live active sentence & paragraph highlighting.
  - Automatic document outline for headings and PDF page markers, paragraph search filter, inline paragraph editing, reading width/spacing/font controls.
  - Seamless **`Table` / `Document`** switch in the header when data is loaded (including extracted tables from `.docx`).
- **Proofreading Helpers:**
  - Expandable **Abbreviation Dictionary** (`AB=Absent`, `P=Present`, `NA=Not Available`, `Sr. No.=Serial Number`, etc.).
  - Date normalization (`DD/MM` or `MM/DD` → spoken words).
  - Auto-switch to Marathi (`mr-IN`) / Hindi (`hi-IN`) browser voices for Devanagari text when available.
  - Export spoken proofreading script (`⬇ Script`).

---

## Quick Start

1. **Open directly:** Double-click `index.html` in Chrome, Microsoft Edge, Firefox, or Safari.
   - *Tip:* **Microsoft Edge** includes high-quality free Online Natural voices (including `en-IN` and `mr-IN`).
2. **Or serve locally:**
   ```sh
   python -m http.server 8000
   ```
   Then open `http://localhost:8000`.
3. Drag and drop a file (`.xlsx`, `.xls`, `.ods`, `.csv`, `.tsv`, `.pdf`, `.docx`, `.txt`) or paste text in the left panel to begin.

---

## Keyboard Shortcuts

- `Space` — Play / Pause / Resume
- `←` / `→` — Previous / Next cell (Table) or sentence (Document)
- `↑` / `↓` — Previous / Next row (Table) or paragraph (Document)
- `Esc` — Stop playback

---

## Limitations

- **Browser voices only:** Available voices and audio quality depend on your OS and browser (`window.speechSynthesis`). No WAV audio file export is provided.
- **No OCR:** Scanned or image-only `.pdf` files without selectable embedded text are not supported.
- **No legacy binary `.doc`:** Convert `.doc` files to `.docx` or `.pdf` before loading.
- **Local-only storage:** Only the light/dark theme preference (`readmytext_theme`) is saved in `localStorage`. Loaded files stay strictly in browser memory.

---

## Self-Hosted `vendor/` Libraries

All third-party parsers are bundled locally under `vendor/` (no CDN dependency):

| File | Library & Version | Purpose | Source URL |
| :--- | :--- | :--- | :--- |
| `vendor/xlsx.full.min.js` | SheetJS Community Edition `0.20.3` | `.xlsx`, `.xls`, `.xlsm`, `.ods` parsing | `https://cdn.sheetjs.com/xlsx-0.20.3/package/dist/xlsx.full.min.js` |
| `vendor/pdf.min.js` | `pdfjs-dist` `3.11.174` (UMD browser build) | `.pdf` text extraction | `https://cdn.jsdelivr.net/npm/pdfjs-dist@3.11.174/build/pdf.min.js` |
| `vendor/pdf.worker.min.js` | `pdfjs-dist` `3.11.174` (matching worker) | `.pdf` background worker | `https://cdn.jsdelivr.net/npm/pdfjs-dist@3.11.174/build/pdf.worker.min.js` |
| `vendor/mammoth.browser.min.js` | `mammoth` `1.13.1` | `.docx` parsing | `https://cdn.jsdelivr.net/npm/mammoth@1.13.1/mammoth.browser.min.js` |

---

## Deploying to GitHub Pages

1. Push this repository to GitHub (`ajayshelar751/ReadMyText`):
   ```sh
   git remote add origin https://github.com/ajayshelar751/ReadMyText.git
   git push -u origin main
   ```
2. On GitHub, open **Settings → Pages**.
3. Under **Build and deployment → Source**, choose **Deploy from a branch**.
4. Select branch **`main`** and folder **`/ (root)`**, then click **Save**.
5. Your app will be live at `https://ajayshelar751.github.io/ReadMyText/`.

---

## License

MIT License — Copyright (c) 2026 SVKM, Ajay Shelar. See [LICENSE](LICENSE).
