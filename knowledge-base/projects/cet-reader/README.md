# CET Reader (`cet-reader`)

Single-file Chinese study app for CET reading practice. Two sections on one home page:

- **PDF 打卡** — import PDF / Word / TXT originals; PDF.js rendering, pinch zoom, highlight annotations, per-document 5-slot check-in.
- **阅读精读** — extract the last two CET passages, pen marking (fluorescent / red), vocabulary book, paragraph translation, long-image export.

| Field | Value |
|---|---|
| Slug | `cet-reader` |
| Status | Complete — pending deploy |
| Current version | v3 (2026-12-26), 192,561 bytes, 3,732 lines |
| Deliverable | `D:\muse-work\cet-reader.html` |
| Stale copy | `C:\Users\41886\Documents\Trae-CN\default\cet-reader.html` (152,323 bytes, v1-era, not synced) |
| Stack | Single HTML file, inline CSS + one inline vanilla-JS script, no React, no build step |
| Third-party (CDN) | PDF.js 3.11.174 (Apache-2.0), Tesseract.js 5.1.1 (Apache-2.0) |
| UI language | Chinese |
| Source reports | `D:\muse-work\cet-pdf-result.md` (v1), `D:\muse-work\cet-pdf-result2.md` (v2), `D:\muse-work\cet-pdf-result3.md` (v3) |

## Docs

| File | Contents |
|---|---|
| [STATUS.md](STATUS.md) | Current state: full feature list, storage key summary, test summary, pending deploy, limitations, next steps |
| [DECISIONS.md](DECISIONS.md) | Append-only decision log, D-001 … D-014 |
| [STORAGE.md](STORAGE.md) | localStorage / IndexedDB keys, field schemas, legacy key cleanup, backup format |
| [TESTS.md](TESTS.md) | Test suites, fixtures, environment, evidence per version, how to rerun, obsolete assertions |

## Version history

| Version | Date | Report | Summary | Test result |
|---|---|---|---|---|
| v1 | 2026-12-26 | `cet-pdf-result.md` | PDF/Word import, global five-day check-in, pinch zoom, PDF highlights | 19/19 |
| v2 | 2026-12-26 | `cet-pdf-result2.md` | Home split into `PDF 打卡` + `阅读精读` tabs, section persistence, vocab tab bug fix | 56/56; v1 suite regression 19/19 |
| v3 | 2026-12-26 | `cet-pdf-result3.md` | Per-document check-in replaces global check-in; visual redesign + dark mode; legacy key cleanup | 41/41 |
