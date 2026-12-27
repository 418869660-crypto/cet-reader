# CET Reader — Storage Map

All data is local to the browser (no server). Current as of v3 (2026-12-26).

## Overview

| Data | Location | Key |
|---|---|---|
| Documents (text docs, marks, PDF metadata, highlights, check-in) | localStorage | `cet-reader-docs-v1` |
| PDF binary (normal path) | IndexedDB `cet-reader-pdf-db`, object store `files` | key = doc id |
| PDF binary fallback (≤2 MB, IndexedDB unavailable) | localStorage | `cet-reader-pdf-file-<docId>` |
| Active home section | localStorage | `cet-reader-home-section-v1` |
| Imported passage library (v14, 我导入的) | localStorage | `cet-reader-library-v1` — array of `{id, exam, label, title, source, text, createdAt}`; built-in 真题文库 is embedded in HTML (`#cetLibData`) |
| Library link / finished state (v14) | localStorage, inside doc | `docs[].libId` (links doc to built-in `bNNN` or imported `imp-…` entry), `docs[].finished` (bool), `docs[].finishedAt` (ms) |
| Font size (pre-existing) | localStorage | `cet-reader-fontsize-v1` |
| Last saved time (pre-existing) | localStorage | `cet-reader-saved-at-v1` |
| Legacy global five-day check-in | localStorage | `cet-reader-checkin-v1` — deleted on startup in v3 |

## `cet-reader-docs-v1`

Array of document records. Fields added/extended by this project (other pre-existing fields unchanged):

| Field | Type | Applies to | Notes |
|---|---|---|---|
| `kind` | string | PDF docs | `"pdf"` routes to the `PDF 打卡` section |
| `source` | string | Imported originals | `"Word 导入"` / `"TXT 导入"` route to `PDF 打卡`; `"PDF 提取"`, `"照片导入"`, `"粘贴导入"`, `"示例"` and other text docs route to `阅读精读` |
| `checkin` | object | Docs in `PDF 打卡` only | `{ dates: ["YYYY-MM-DD", …] }`; new docs start `{ dates: [] }`; absent on `阅读精读` docs |
| `pdfHighlights` | array | PDF docs | See schema below |
| PDF metadata | — | PDF docs | Pages, thumbnail, title/file name (pre-existing metadata shape unchanged) |

### `checkin.dates` rules (v3)

- Up to 5 entries, unique, sorted ascending, valid `YYYY-MM-DD` in local time (not UTC).
- `sanitizeCheckinDates` drops invalid values, de-duplicates, sorts, and keeps the latest 5 (`slice(-5)`) so a corrupted/overflowed array can never drop today's check-in.
- `loadDocs` normalizes every doc in the `PDF 打卡` section on load.
- Counts distinct calendar days; days need not be consecutive. 5 dates = completed, permanently disabled, no reset/extension.
- One check-in per doc per local day; same-day second attempt returns early.

### `pdfHighlights[]` schema (v1+, unchanged in v2/v3)

```text
{
  id:        string
  page:      page identifier as stored by the viewer
  rects:     [{ x, y, w, h }]   // normalized 0–1 page percentages
  color:     "#ffe95c" | "#a7f3a0" | "#ffb3d1"
  text:      string             // selected text, truncated at 300 chars
  createdAt: timestamp
}
```

- `rects`: normalized 0–1 page percentages; same-line selection rects merged; box-select (`框选`) stores one rect.
- `color`: `#ffe95c` (yellow), `#a7f3a0` (green), `#ffb3d1` (pink); overlays render at 0.45 opacity.
- `page`: page identifier as stored by the viewer (see `cet-reader.html`; report only says "stored per page").
- Restored automatically on reload/reopen; `撤销高亮` removes the last entry; `清空` clears after confirm.

## `cet-reader-home-section-v1` (new in v2)

- Values: `"pdf"` (PDF 打卡) or `"cet"` (阅读精读).
- Default on fresh load: `"pdf"`.
- Restored on reload; updated on tab click, keyboard switch, opening a doc (section of that doc), import, restore backup (section of first restored doc).

## PDF binary storage

- Normal: IndexedDB database `cet-reader-pdf-db`, object store `files`, key = doc id.
- Fallback: if IndexedDB is unavailable and the file is ≤2 MB, localStorage key `cet-reader-pdf-file-<docId>`.
- Import guards: 80 MB PDF, 40 MB Word.
- Deleting a PDF doc removes its IndexedDB / fallback copy as well as the doc record.

## Legacy key cleanup (v3)

- `cet-reader-checkin-v1` (`{"dates":[...],"updatedAt":...}`) was the global five-day check-in in v1/v2.
- On v3 startup it is deleted. History is intentionally discarded (no sensible per-document mapping); verified in v3 test: pre-seeded key becomes `null` after load.

## Backup export / import

- Export JSON includes all docs: text content, marks, vocab data, PDF metadata, `pdfHighlights`, `checkin.dates`, and PDF binaries as `pdfDataBase64`.
- Restore:
  - `normalizeBackupDoc` re-sanitizes restored docs, including check-in dates and highlights.
  - PDF binaries are written back into IndexedDB so restored PDFs open and show overlays.
  - Selects the section of the first restored document.
  - Restores counts, libraries, vocab book and save status.
- Evidence: v1 export 77 KB with 54,896-char PDF base64 + 1 highlight restored after clearing localStorage + IndexedDB; v2 3-doc mixed backup roundtrip; v3 backup with `docs[0].checkin.dates` restored to 4/5 locked and PDF reopens with reader strip 4/5.
- Backup files contain full user documents — treat them as sensitive; clearing localStorage + IndexedDB returns a clean home.

## Migration notes

| Version change | Migration |
|---|---|
| v1 → v2 | None required for docs: section is derived by `docSection(d)`; new key `cet-reader-home-section-v1` defaults to `"pdf"`. |
| v2 → v3 | Global `cet-reader-checkin-v1` deleted on startup; per-doc `checkin` added lazily (`loadDocs` normalizes, new docs start empty). No bulk conversion of old global history. |
