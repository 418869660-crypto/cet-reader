# CET Reader — Status

| Field | Value |
|---|---|
| Status | deployed (v15, 2026-12-27) |
| Version | v15 |
| Updated | 2026-12-27 |
| Owner | user (project manager) |
| Deliverable | `D:\muse-work\cet-reader.html` (591,878 bytes, 5,971 lines; SHA-256 `99AD70AD25E513D917BEA30D9AA1ED6D0D9EA5A0ECA39F56BA5E7B1E0BFA4C64`) |
| Stale copy | `C:\Users\41886\Documents\Trae-CN\default\cet-reader.html` (152,323 bytes, v1-era, untouched since v1) |
| Pre-change backup | `D:\Temp\cet-pdf5\cet-reader.v4.html` (v4 snapshot); older: `D:\Temp\cet-pdf4\cet-reader.v3.html`, `D:\Temp\cet-pdf3\cet-reader.v2.html` |
| Git archive | none — `D:\muse-work` is not a Git repository |
| Deployed | no — v1–v5 never redeployed; hosted URL / temporary deployment folder untouched |
| Stack | single HTML file, inline CSS + vanilla JS, no React, no build step, no new runtime deps |
| Third-party deps | PDF.js 3.11.174 via CDN (Apache-2.0); Tesseract.js 5.1.1 via CDN (Apache-2.0) |
| UI language | Chinese |
| Source reports | `D:\muse-work\cet-pdf-result.md`, `cet-pdf-result2.md`, `cet-pdf-result3.md`, `cet-pdf-result4.md`, `cet-pdf-result5.md`, `cet-library-result.md`, `cet-year-result.md` |
| Related docs | `README.md`, `DECISIONS.md`, `STORAGE.md`, `TESTS.md` |

## Current features (v5)

### Home

- Two prominent entry cards acting as accessible tabs:
  - **PDF 打卡** (`01`, teal) — 读原文 · 做高亮 · 逐篇打卡; chips: PDF / Word 导入、每篇 5 次打卡、捏合缩放、高亮批注.
  - **阅读精读** (`02`, navy) — 拆最后两篇 · 笔标记 · 导出长图; chips: 最后两篇提取、荧光笔 / 红笔、生词本、长图导出.
- Each card shows a live count (`N 份原文` / `N 篇精读`), active state (`正在使用 ✓`, accent border, tinted background), inactive CTA (`点此进入 →`).
- Desktop: two equal-height cards side by side in the 860px wrap; mobile ≤640px: full-width stacked, no horizontal overflow.
- Click / keyboard ArrowLeft / ArrowRight switches tab (`aria-selected`, focus moves, old status cleared, library re-rendered).
- Active section persisted in `cet-reader-home-section-v1`; reload reopens it.
- Shared **保存与备份** card lives outside both panels and covers all documents.

### PDF 打卡 section

- **Per-document 5-slot check-in (v3, replaces global five-day check-in)**
  - One independent check-in per document in this library (PDF, Word `.doc`/`.docx`, TXT originals — all treated as `原文`).
  - 5 slots per doc, progress shown as `x/5`; each check-in fills the next slot.
  - Once per local calendar day per doc (`YYYY-MM-DD` local, not UTC): blocked in UI (disabled button) and in logic (`checkinDoc` early return). Different docs can each check in on the same day.
  - Check-in from two places:
    - Reader strip `#readerCheckin`: 5 slot tiles (第 1 次 … 第 5 次), `今` marker, `✓` done, button `今日打卡`, status `本篇进度 x/5 · 今日可打卡 / 今日已打卡 / 已完成`, helper message, completion badge.
    - Card widget `本篇打卡` on every card in `我的 PDF / Word 原文`: score `x/5`, 5 segments (done / dashed today / empty), `今日打卡` button; stops click + keyboard propagation so it never opens the reader.
  - 5 dates reached → green `已完成` pill on card, `已完成 5/5` reader strip, button `已完成 5/5 ✓` / `已完成 5 次 ✓` permanently disabled (no 6th slot, no reset).
  - Counts distinct calendar days (not required to be consecutive); completed doc ignores further clicks.
  - `sanitizeCheckinDates`: valid `YYYY-MM-DD` only, de-duplicated, sorted ascending, keeps latest 5 (`slice(-5)`).
  - 阅读精读 docs never show the widget, reader strip is hidden, no `checkin` field written.
- **Import PDF / Word / TXT**
  - Home card button `导入 PDF / Word 原文 · 完整阅读`, input accepts `.pdf`, `.docx`, `.doc`, `.txt`, `.md`; selected file opens immediately.
  - Size guards: 80 MB PDF, 40 MB Word.
  - `.docx`: built-in ZIP reader (EOCD + central directory, `DecompressionStream("deflate-raw")`) + OOXML text extraction (`w:p`, `w:t`, `w:tab`, `w:br`; skips deletions/field instructions).
  - `.doc`: built-in Word 97–2003 extractor (OLE compound-file / CFB parser + FIB/Clx piece table; CP1252/GB18030 compressed and UTF-16LE pieces).
  - `.txt` / `.md`: existing paragraph splitter.
  - Image-only / empty / encrypted Word files show a clear Chinese error message.
  - Word/TXT open in the existing text reader (fluorescent pen, red pen, undo, font size, long-image export); PDF-only controls hidden.
- **PDF storage-failure resilience (v4 — iPhone local-file fix)**
  - Import no longer fails/blocks when the PDF binary cannot be persisted (IndexedDB unavailable or `open()` hanging, and localStorage fallback rejected for large base64). `savePdfBytes` always keeps bytes in `state.pdfCache` and returns `{ persisted, mode }` instead of throwing.
  - On failure, the doc is still added (metadata, check-in, highlights stored in `cet-reader-docs-v1` as usual), marked `pdfStored: false`, and opened immediately from memory; rendering, zoom, highlights and per-doc check-in all work for the session.
  - `openPdfDB` has a 2.5 s timeout + `pdfIdbBroken` session flag, so a hanging `indexedDB.open` cannot stall import or reopen (subsequent ops skip IndexedDB immediately).
  - Non-blocking notice: amber dismissible banner `#pdfNotice` above the PDF toolbar + reader status line state that the binary could not be saved, today's reading works, and next time the same PDF must be re-imported (check-in/highlights are kept). No modal dialogs. Close button hides the banner for the session; it reappears when a memory-only doc is reopened.
  - After reload the card remains with check-in and highlight count, meta appends `· 原文需重新导入`, and opening shows re-import guidance (with the check-in strip still at its saved progress) instead of an endless loader.
  - Re-importing the same file name (same `fileName`) on a `pdfStored: false` card reuses that doc id: check-in dates and highlights are preserved, no duplicate card; if storage has recovered the binary is persisted to IndexedDB and `pdfStored` is cleared, so later reloads open normally.
  - Backup restore uses the same marking: if writing restored PDF binaries to IndexedDB/localStorage fails, restored docs keep `pdfStored: false`, open from memory with the notice, and restore status reports how many PDFs are temporary.
- **PDF viewing (PDF.js 3.11.174 CDN)**
  - Every page rendered on `<canvas>` + selectable PDF.js text layer; multi-page, page indicator `1 / N`, lazy rendering of visible pages ±1.
  - High-DPI rendering: `devicePixelRatio` capped at **3** (was 2), max canvas dimension **6144** (was 4096), pixel budget **14 MP**; two-phase render — fast preview pass (`quick`, dpr ≤1.25) then full-quality HD re-render at rest; HD re-renders draw to an offscreen canvas and swap in one frame so zoom-settle does not flash white.
  - First-page thumbnail stored on the doc and shown on the home card; PDF cards searchable by title/file name; delete also removes stored binary.
  - Library: separate `#pdfDocGrid`, search `#pdfSearchInput`, count `#pdfDocsCount`, empty state `#pdfDocsEmpty`.
- **v5 compact reading layout (PDF fullscreen app mode)**
  - `body.pdf-reading` turns the reader into a fixed full-viewport flex layout (`#readerView` fixed inset 0, `#reader` card flex column, `#pdfWrap`/`#pdfScroll` flex-fill), so the PDF viewport fills all remaining screen height: **89.8%** of a 390×844 phone, **87.1%** of 375×667, **82.4%** of 1280×950 desktop.
  - Per-document check-in strip compressed into a 34px (mobile) / 38px (desktop) floating pill row: `《name》 · x/5` + mini 5-slot dots + `今日打卡` button + `▾` toggle (`#rcToggle`). Default compact hides slot labels / stat / message; tapping `▾` expands to full details (`expanded`, ~188px), tapping again collapses. Same compact/expand behaviour in the text reader (`body.reader-open`, e.g. Word/TXT originals).
  - PDF highlighter toolbar (`#pdfToolbar`) compressed into a single-row, horizontally scrollable 36px (mobile) / 40px desktop floating strip (all existing buttons preserved, scrollbar hidden, touch pan-x).
  - On mobile in PDF mode, document title/sub are visually hidden (text still in DOM for status/tests) and the back button becomes a 34px circular `‹` chip beside the check-in pill; reader status is shown as a transient bottom toast (auto-hides after 6s) so it never consumes layout height.
  - Text-reader highlighter toolbar (`#toolbar`) restyled as a compact floating pill (`border-radius: 999px`, ~42px high) with a new `#toolbarToggle` (`▴` / `✎`): collapsing shrinks it to a 38px chip pinned top-right; `body.reader-open .wrap` top padding reduced 86px → 56px.
- **Zoom / scrolling (v5 smoothness)**
  - Two-finger pinch via Pointer Events + pointer capture + `requestAnimationFrame` coalescing; pinch midpoint is the focal anchor; two-finger pan while zooming; range 60%–500%.
  - During gesture only GPU `translate3d/scale3d` transform + sizer size are updated (`will-change: transform`, `backface-visibility: hidden`); no canvas redraw until settle; perf counters in `pdfState.perf`.
  - **Zoom inertia**: on pinch release the last zoom samples give a velocity; rAF loop continues zooming with exponential decay (τ = 90 ms), capped at ±14% extra zoom, then HD re-renders.
  - **Pan/scroll inertia**: single-finger drag is rAF-coalesced; on release with velocity, scroll continues with decay (τ = 190 ms) until speed < 0.02 px/ms; scroll-triggered renders use quick pass then HD re-render after 150 ms idle.
  - Ctrl/Meta + wheel accumulates a target zoom and eases toward it per frame (τ = 42 ms), then HD re-renders; toolbar `−`/`+` (190 ms cubic-eased) / `适应宽度` unchanged; Safari gesture events handled.
  - Resize rebuilds only when width changes (mobile address-bar height changes ignored).
- **PDF highlight annotations**
  - Text-selection highlight: `高亮：开` default, drag over PDF text auto-creates on mouseup; when off or touch selection, floating bar `高亮选中`.
  - Box highlight `框选`: drag rectangle over any part of a page (mouse or touch), for scanned/image areas and touch devices.
  - 3 colors: yellow `#ffe95c`, green `#a7f3a0`, pink `#ffb3d1`; overlays rendered at 0.45 opacity.
  - Rects normalized to 0–1 page percentages `{x, y, w, h}`, stored per page; same-line selection rects merged; overlays sit between canvas and text layer and scale with zoom.
  - Saved synchronously to `cet-reader-docs-v1` under each PDF doc's `pdfHighlights`; restored on reload/reopen.
  - Toolbar `撤销高亮`, `清空` (confirm), counter `N / pages · 高亮 M`; card meta `已高亮 M 处`.

### 阅读精读 section

- **v14 embedded library (`真题文库`, `#cetLibCard`)** — 92 reading passages (46 papers × Passage One / Two, text only, no questions/options) extracted from the 46 CET PDFs in `D:\BaiduNetdiskDownload\01、真题PDF版（推荐打印）❤` that contain reading passages (5 of 51 PDFs are 1-page notes with no passages: 2022.06第3套, 2022.09第2/3套, 2023.03第2/3套). Embedded as `<script type="application/json" id="cetLibData">` and parsed into `CET_LIBRARY`. Two tabs: 内置真题 (grouped by paper, newest first, search over exam/title/body) and 我导入的 (`importedLibrary`, persisted in localStorage `cet-reader-library-v1`). Each row button 加入精读 creates a doc (`source: "真题文库"`, `libId`) in 我的精读文章 and opens the reader; already-added shows 已加入 · 打开 and opens the existing doc (marks kept).
- **v15 year-collapsible grouping** — built-in tab grouped by year (`2019`–`2025`, `lib-year` sections, newest first): each year header is a button with caret, `YYYY 年`, `N 套 · M 篇`, and `已加入 x/y` chip when any article added. Default only newest year (2025) expanded, older years collapsed (`libOpenYears` in-memory, not persisted; newest is default). Click header toggles `collapsed` class + `aria-expanded`; `#libToggleAll` button in meta row toggles 展开全部 / 收起全部 (hidden on imported tab and during search). Search auto-expands all matching year groups; clearing search restores collapse state. All 46 papers / 92 buttons remain in DOM inside year bodies. 我导入的 tab stays flat.
- **Imported saved to library**: `addDocs` registers every text import in section 02 (`PDF 提取`, `粘贴导入`, `照片导入`; excludes 示例 / PDF打卡 docs) into `importedLibrary`, deduped by exam+label+text; deleting the doc keeps the library entry so it can be re-added.
- **Finished library (已学完)** — third tab in section 02 (`#tabFinished`, `#finishedPane`, `#finishedGrid`): user moves learned articles manually via card button 学完了 or reader button 学完了 · 移入已学完 (`doc.finished = true`, `finishedAt`); 移回在学 moves them back. Search and counts cover both active and finished; persisted in `cet-reader-docs-v1`, preserved by backup normalize.
- **CET extraction**: existing `#pdfBtn` / `#pdfInput` extracts only `Passage One` (46–50) and `Passage Two` (51–55) into two `PDF 提取` cards.
- **Other imports** (collapsible `其他精读导入：拍照识别 / 粘贴英文段落`): photo crop/OCR (Tesseract.js 5.1.1 CDN), paste English paragraph, demo button; all kept.
- **Library**: `文章` / `生词本` tabs (stale `hidden` class on 生词本 fixed in v2), search `#searchInput`, count `#docsCount`, empty state `#docsEmpty`; 生词本 aggregates fluorescent-marked words with original sentence + RemNote copy actions + copy-all; search placeholder switches to `搜索生词或原句…`.
- **Reader tools**: fluorescent pen, red pen, eraser, undo, slide mode, font size, reading progress, copy text, paragraph translation, save, long-image export (tested 1080×1418 PNG), edit exam/title, delete flow (arm `确认删除这个文档？` → confirm).
- Word/TXT originals from the PDF 打卡 library still open in this text reader (not in CET library).

### Routing, backup, persistence

- `docSection(d)` routing: `d.kind === "pdf"` → `pdf`; `d.source` in {`Word 导入`, `TXT 导入`} → `pdf`; everything else (`PDF 提取`, `照片导入`, `粘贴导入`, `示例`, restored/other text docs) → `cet`. Derived, no migration needed for old saves/backups.
- Opening a doc sets the active section to that doc's section; 返回 returns to the correct tab (including via 生词本).
- Only the active section's library is rendered; switching clears the inactive grid.
- Import / paste / demo / OCR / CET extraction auto-switch to the owning section.
- Backup export/import JSON covers all docs, includes PDF binary base64 + highlights + per-doc check-in; restore selects section of first restored doc; `saveCounts()` counts all docs.
- Delete updates counts, grids, vocab book, storage, and removes stored PDF binary.

### Visual system (v3)

- Appended `v3` CSS layer (~340 lines) inside the same `<style>` overriding old tokens/components; dead `.checkin-*` CSS/JS removed (old global check-in IDs `#checkinCard`, `#checkinBtn`, `#checkinDays`, `#checkinBadge`, `#checkinStat`, `#checkinMsg` removed).
- Light tokens: bg `#f3f0e9` + soft teal/navy radial glows, paper `#fffdf9`, ink `#172033`, muted `#5d6a7d`, teal `#0c7a6a`, navy `#12325c`, 3-tier shadow, `--ease: cubic-bezier(.22,.8,.32,1)`, focus ring.
- Dark (`prefers-color-scheme: dark`): bg `#0a1018`, card `#131c2a`, border `#243247`, text `#e9eff7`, muted `#94a5ba`, teal `#16a08c` / light teal ink `#86ecdc`; no pure black/white blocks; legacy components re-tinted.
- Typography: Inter-first sans stack (`"Inter","SF Pro Text",-apple-system,...,"PingFang SC","HarmonyOS Sans SC","Noto Sans SC","Microsoft YaHei"`), serif (`Georgia, "Iowan Old Style", "Times New Roman", "Songti SC"`) for excerpts/passage, tabular numerals for stats, tightened headings, gradient hero text (`@supports` guarded).
- Layout: max-width 880px, cards radius 22px (entry 24px, doc 20px), 16–18px gaps; ≤640px and ≤400px responsive rules; verified no horizontal overflow at 1440 / 1280 / 390 px (light + dark).
- Motion (CSS only): `rise` staggered entrance, `panelIn`, `slotPop`, `checkinPop`, `badgePop`, hover/press micro-interactions; `prefers-reduced-motion: reduce` collapses durations and disables smooth scrolling.

## Storage keys (summary — full schemas in [STORAGE.md](STORAGE.md))

| Data | Location | Key / field |
|---|---|---|
| Documents (text docs, marks, PDF metadata, highlights, check-in) | localStorage | `cet-reader-docs-v1` |
| Per-doc check-in dates | localStorage, inside doc | `docs[].checkin.dates` (≤5 unique sorted `YYYY-MM-DD`) |
| v14 imported library (我导入的) | localStorage | `cet-reader-library-v1` (array of `{id, exam, label, title, source, text, createdAt}`) |
| v14 library link / finished state | localStorage, inside doc | `docs[].libId`, `docs[].finished` (bool), `docs[].finishedAt` |
| PDF highlights | localStorage, inside doc | `docs[].pdfHighlights[]` |
| PDF binary (normal) | IndexedDB `cet-reader-pdf-db`, store `files` | key = doc id |
| PDF binary fallback (≤2 MB, IndexedDB unavailable) | localStorage | `cet-reader-pdf-file-<docId>` |
| PDF binary memory-only (v4, both stores failed) | in-memory `state.pdfCache` for the session | doc field `pdfStored: false` marks "reimport next time" |
| Active home section | localStorage | `cet-reader-home-section-v1` (`"pdf"` \| `"cet"`) |
| Font size / last saved time (pre-existing) | localStorage | `cet-reader-fontsize-v1`, `cet-reader-saved-at-v1` |
| Legacy global five-day check-in | localStorage | `cet-reader-checkin-v1` — **deleted on startup in v3** |

## Tests (summary — full details in [TESTS.md](TESTS.md))

| Suite | Version | Date | Result | Script | Evidence |
|---|---|---|---|---|---|
| Original E2E | v1 | 2026-12-26 | 19/19 passed, 0 page errors | `D:\muse-work\cet-pdf-test.js` | `D:\muse-work\cet-pdf-test-results.json`, `D:\muse-work\cet-pdf-shots\` (4 PNGs) |
| Restructure E2E | v2 | 2026-12-26 | 56/56 passed, 0 page errors | `D:\Temp\cet-restructure\restructure-test.js` | `D:\Temp\cet-restructure\results.json`, `shots\` |
| Regression (v1 suite on v2 file) | v2 | 2026-12-26 | 19/19 passed | `D:\muse-work\cet-pdf-test.js` | — |
| Per-PDF check-in + redesign | v3 | 2026-12-26 | 41/41 passed, 0 page errors | `D:\Temp\cet-pdf3\test.js` | `D:\Temp\cet-pdf3\results.json`, `shots\` (18 PNGs) |
| Storage-failure / iPhone local-file fix | v4 | 2026-12-26 | 21/21 passed, 0 page errors; v3 suite regression 41/41 on v4 file | `D:\Temp\cet-pdf4\test.js` | `D:\Temp\cet-pdf4\results.json` (rerun on v5: 21/21), `shots\` |
| Compact reader + HD PDF render + smooth zoom (current gate) | v5 | 2026-12-26 | 26/26 passed, 0 page errors; v4 suite 21/21 + v3 suite 41/41 regressions on v5 file | `D:\Temp\cet-pdf5\test.js` | `D:\Temp\cet-pdf5\results.json`, `shots\` (11 evidence PNGs), `cet-reader.v4.html` backup |
| Embedded library + finished library (regression) | v14 | 2026-12-27 | 23/23 passed on v15, 0 page errors | `D:\Temp\cet-library\test.mjs` | `D:\Temp\cet-library\results.json`, `shot-library-mobile.png`, `shot-finished.png`, `shot-lib-imported.png`, `shot-library-desktop-dark.png`, `shot-online.png`, `cet-reader.v13.html` backup |
| Year-collapsible library grouping (current gate) | v15 | 2026-12-27 | 15/15 passed, 0 page errors; live online check passed (hash match, 7 years, collapse/expand, search, add, finished persist) | `D:\Temp\cet-library\test-year.mjs`; `live-check-year.mjs` | `D:\Temp\cet-library\results-year.json`, `shot-year-collapsed.png`, `shot-year-expanded.png`, `shot-year-desktop-dark.png`, `shot-online-v15.png`; `cet-reader.v14.html` backup |

- Environment: Windows, Microsoft Edge headless, `playwright-core`, local HTTP from `D:\muse-work`, real file inputs, real mouse events, real CDP touch pinch/pan, `pageerror` collected in every context.
- Old regression suites (`cet-pdf-test.js`, `restructure-test.js`) assert the removed global check-in and are expected to fail by design; v5 suite is the current gate, and both v4 21-check and v3 41-check suites pass on v5 (run all three).

## Pending / Next steps

- [x] **Deploy v15** — deployed 2026-12-27 to site `37rnjrz3ujgz5la81i2` (https://37rnjrz3ujgz5la81i2.traesite.cn), deployment `dep_6b311f8bcefde8bd247657f9`, status 9 / progress 100%, online SHA-256 matches local `99AD70AD…BFA4C64` (591,878 B), live year-collapse flow verified.
- [ ] **Sync or retire stale workspace copy** — `C:\Users\41886\Documents\Trae-CN\default\cet-reader.html` is 152,323 bytes (v1-era). Copy v5 there or declare `D:\muse-work\cet-reader.html` the sole canonical deliverable.
- [ ] **Git archive** — `D:\muse-work` is not a Git repository; no commit history exists for v1–v5. Backups: `D:\Temp\cet-pdf3\cet-reader.v2.html`, `D:\Temp\cet-pdf4\cet-reader.v3.html`, `D:\Temp\cet-pdf5\cet-reader.v4.html`. Init Git and archive v5 per global rule 6.
- [ ] **Retire/update obsolete regression scripts** — `cet-pdf-test.js` and `restructure-test.js` target the removed global check-in (`#checkinCard`, `.checkin-day`, `#checkinBtn`); non-check-in coverage was re-verified in the v3 41-check suite.
- [ ] **Re-test external paths when touched** — OCR recognition (Tesseract CDN) and paragraph translation were not re-tested in v2–v5; Tesseract script hit `ERR_CONNECTION_RESET` in the v1 environment (pre-existing path).
- [ ] Optional: self-host PDF.js / Tesseract to remove first-load CDN network dependency.

## Known limitations

- PDF.js 3.11.174 and Tesseract.js 5.1.1 are CDN-loaded → opening PDFs / OCR needs network on first load.
- Word extraction is text-focused: paragraphs and line breaks only; images, complex table styling, tracked changes and encrypted documents are not rendered. `.doc` targets Word 97–2003 — resave as `.docx` if a legacy file fails.
- Scanned PDFs render normally in the PDF.js viewer but get no PDF OCR; image-only Word files show a clear error.
- Check-in counts 5 distinct calendar days (not required consecutive); completed doc stays 5/5 permanently, cannot reset or extend. `阅读精读` docs never get check-in.
- Legacy global five-day check-in history (`cet-reader-checkin-v1`) is intentionally discarded on first v3 load — no sensible per-document mapping existed.
- Full-page screenshots with `background-attachment: fixed` may show a faint gradient seam when stitched; real scrolling viewport has no seam.
- UI copy is Chinese only.
- On browsers where PDF binaries cannot be persisted (e.g. iPhone opening a local `.html` where IndexedDB is unavailable and localStorage rejects the base64 blob), a PDF is readable/highlightable/check-in-able only for the current page session and must be re-imported after a reload (same file name re-attaches to the same card via `pdfStored: false`). Check-in and highlight data still require localStorage to survive reload; if localStorage itself is unavailable they are session-only too.
- v5 canvas quality is bounded by a 14 MP pixel budget and 6144 px max dimension per page to protect phone memory: at very high zoom (>3× on dpr=3) the canvas is supersampled slightly below full device pixels, though still sharper than the old 2×/4096 cap.
- In PDF fullscreen mode on mobile, document title/subtitle are visually hidden (kept in DOM) and the back button is a circular chip beside the compact check-in pill; desktop keeps a one-line title/sub. Reader status toast auto-hides after 6 s in PDF mode (text remains in DOM).
- The PDF toolbar is horizontally scrollable on narrow phones; controls near the right end (`撤销高亮`, `清空`, page info) require a horizontal swipe. Text-reader toolbar does not persist its collapsed state across documents (resets to expanded on open).

## Change log (status-level)

- 2026-12-26 **v1** — PDF/Word import (PDF.js, local `.docx`/`.doc` parsers), global five-day check-in, pinch zoom, PDF highlights. 152 KB. 19/19 tests. `cet-pdf-result.md`.
- 2026-12-26 **v2** — home restructured into `PDF 打卡` / `阅读精读` tabs, derived routing, section persistence, 生词本 tab visible fix. 166,903 bytes. 56/56 + 19/19 regression. `cet-pdf-result2.md`.
- 2026-12-26 **v3** — per-document 5-slot check-in replaces global check-in (legacy key deleted), visual redesign + dark mode, v3 CSS layer. 192,561 bytes / 3,732 lines. 41/41. `cet-pdf-result3.md`.
- 2026-12-26 **v4** — storage-failure resilience: PDF opens from memory when binary persistence fails, non-blocking reimport notice, `pdfStored` flag + reimport-by-filename re-attach, IndexedDB open timeout / session skip, backup restore marking. 197,182 bytes / 3,808 lines. 21/21 new + 41/41 v3 regression. `cet-pdf-result4.md`.
- 2026-12-26 **v5** — compact reading UI + HD PDF rendering: `pdf-reading` fullscreen layout (PDF viewport 89.8% of 390×844, 87.1% of 375×667), collapsible 34px check-in pill, compact single-row PDF toolbar, compact collapsible text-reader pen toolbar; dpr cap 2→3, max canvas 4096→6144 with 14MP budget and two-phase quick→HD offscreen swap; pinch GPU `translate3d/scale3d` + zoom inertia + rAF frame coalescing + pan/scroll inertia + smoothed Ctrl+wheel. 223,093 bytes / 4,214 lines. 26/26 new + 21/21 v4 + 41/41 v3 regressions. `cet-pdf-result5.md`.
- 2026-12-27 **v15** — 真题文库按年份分组（2019–2025 七组）可折叠：默认只展开最新 2025 年，其余折叠；年标题显示套数/篇数/已加入 chip；点击年份头切换、`#libToggleAll` 展开全部/收起全部、搜索自动展开命中并隐藏切换按钮、清空搜索恢复折叠态；「我导入的」保持平铺。591,878 bytes / 5,971 lines。15/15 新测试 + 23/23 v14 回归 + 线上校验；部署 `dep_6b311f8bcefde8bd247657f9`。`cet-year-result.md`。
- 2026-12-27 **v14** — embedded 真题文库 (92 passages from 46 CET papers, JSON inline `#cetLibData`), select to add/open, 我导入的 persistent library (`cet-reader-library-v1`), 已学完 finished tab with manual move/back (card + reader buttons), backup preserves `libId/finished/finishedAt`; existing PDF/paste/photo import kept and auto-registers into library. 586,651 bytes / 5,868 lines. 23/23 new tests + live online check; deployed (`dep_6b31192d812a1018118235e3`). `cet-library-result.md`.
