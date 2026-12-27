# CET Reader — Decisions (ADR log)

Append-only. Never edit or delete an accepted entry; add a new entry and mark the old one `superseded by D-XXX`.

---

## D-001 — Single-file vanilla HTML deliverable, no React, no build step

- Date: 2026-12-26
- Status: accepted
- Context: CET Reader already existed as a single-file HTML study site deployed as one page. New requirements (PDF/Word import, check-in, pinch zoom, highlights) had to extend that baseline without breaking existing features.
- Decision: Keep one self-contained `.html` file with inline CSS and one inline vanilla-JS script. No React, no bundler, no build step, no new runtime dependencies. Extend the latest existing snapshot (deployed `ad800…` baseline at v1).
- Alternatives considered: React + Vite app (rejected: turns a single-file tool into a full engineering project, breaks easy static hosting / add-to-home-screen); separate JS modules (rejected: violates single-file form).
- Consequences: File grew from 152 KB (v1) to 166,903 bytes (v2) to 192,561 bytes / 3,732 lines (v3); all logic and state client-side; every change must preserve legacy features.
- Evidence: `cet-pdf-result.md`, `cet-pdf-result2.md`, `cet-pdf-result3.md`.

## D-002 — PDF rendering via PDF.js CDN; keep Tesseract CDN unchanged

- Date: 2026-12-26
- Status: accepted
- Context: PDFs must open normally with selectable text (for highlights) and zoom; the site already loaded PDF.js from a CDN.
- Decision: Use PDF.js 3.11.174 (Apache-2.0) from the same CDN for canvas + text layer rendering; keep Tesseract.js 5.1.1 (Apache-2.0) CDN script for the pre-existing OCR path.
- Alternatives considered: Self-hosting PDF.js (not needed yet; offline not requested); native browser PDF embed (no text layer/overlay control).
- Consequences: First load needs network. Tesseract CDN failed with `ERR_CONNECTION_RESET` in the v1 test environment; OCR path unchanged and untested in v2/v3.
- Evidence: reports v1–v3; v3 license table.

## D-003 — PDF binaries in IndexedDB, metadata and highlights in localStorage

- Date: 2026-12-26
- Status: accepted
- Context: localStorage has a ~5 MB quota; PDF binaries can be large, while highlights and metadata must be in localStorage as requested.
- Decision: Store PDF binary in IndexedDB `cet-reader-pdf-db` / store `files` keyed by doc id; fall back to localStorage key `cet-reader-pdf-file-<docId>` only for files ≤2 MB when IndexedDB is unavailable. Store doc records, marks, PDF metadata, `pdfHighlights` and per-doc `checkin` in localStorage `cet-reader-docs-v1`.
- Alternatives considered: All in localStorage (quota risk); all in IndexedDB (highlights requested in localStorage, and sync read for docs list).
- Consequences: Two stores must be cleared/backed up together; delete flow removes both; backups embed PDF as base64 (tested 54,896 chars for a 2-page sample PDF).
- Evidence: `cet-pdf-result.md` storage map; `STORAGE.md`.

## D-004 — Highlights as normalized page rects, 3 colors, box-select for scans/touch

- Date: 2026-12-26
- Status: accepted
- Context: Highlights must stay aligned under zoom/resize, work on scanned pages and touch devices, and be editable.
- Decision: Store rects normalized to 0–1 page percentages `{x, y, w, h}` per page; merge same-line selection rects; 3 colors (yellow `#ffe95c`, green `#a7f3a0`, pink `#ffb3d1`) rendered at 0.45 opacity; text truncated at 300 chars; overlays between canvas and text layer. Provide text-selection highlight (auto when `高亮` on, floating `高亮选中` bar otherwise) plus a `框选` rectangle tool for mouse/touch. Undo last / clear with confirm.
- Alternatives considered: Pixel coordinates (break on zoom/resize); burning highlights into canvas (not undoable/editable).
- Consequences: Sub-pixel alignment verified at 156% zoom; text selection only works with a text layer, so `框选` covers scanned PDFs.
- Evidence: `cet-pdf-result.md` highlight + test sections.

## D-005 — Zoom: CSS transform during gesture, debounced sharp canvas re-render

- Date: 2026-12-26
- Status: accepted
- Context: Pinch zoom must be smooth on touch devices while PDF text stays crisp; re-rendering canvas on every move is too slow.
- Decision: Use Pointer Events + pointer capture + `requestAnimationFrame` coalescing; pinch midpoint as focal anchor; range 60%–500%; during gesture apply only GPU `transform: scale()` plus sizer size changes; debounce canvas re-render 190 ms after gesture end at `fitScale × zoom × devicePixelRatio`; suppress scroll-triggered renders while zooming; rebuild layout only when width changes. Also support Ctrl/Meta + wheel, Safari gesture events, toolbar −/+ (190 ms ease) and `适应宽度`.
- Alternatives considered: Re-render every frame (too slow); pure CSS zoom with no re-render (blurry text).
- Consequences: Slight blur during gesture, crisp after settle; tested pinch labels 130→310%, canvas 588→1,823 px, settlement re-render; Ctrl+wheel 114→193%.
- Evidence: `cet-pdf-result.md`, `cet-pdf-result3.md` regression.

## D-006 — Dependency-free local Word / TXT extraction

- Date: 2026-12-26
- Status: accepted
- Context: Users need to open `.docx`, `.doc`, `.txt`, `.md`; uploading files to a server was not acceptable, and adding a large parser dependency conflicted with the single-file constraint.
- Decision: Implement in-page extractors: `.docx` via built-in ZIP reader (EOCD + central directory, `DecompressionStream("deflate-raw")`) + OOXML (`w:p`, `w:t`, `w:tab`, `w:br`, skip deletions/field instructions); `.doc` via OLE compound-file (CFB) parser + FIB/Clx piece table (CP1252/GB18030 compressed, UTF-16LE pieces); `.txt`/`.md` reuse the existing paragraph splitter. Size guards 80 MB PDF / 40 MB Word; clear Chinese error for image-only/empty/encrypted Word.
- Alternatives considered: mammoth.js from CDN (extra network dependency, no legacy `.doc`); server-side conversion (privacy and hosting cost); skipping `.doc` (explicitly requested).
- Consequences: Text-focused output only (no images, complex tables, tracked changes, encrypted docs); `.doc` limited to Word 97–2003; opens in existing text reader with pens/export.
- Evidence: `cet-pdf-result.md` Word path + fixtures `english.docx`, `real.docx`, `legacy.doc`.

## D-007 — Two-tab home with derived section routing and no data migration

- Date: 2026-12-26
- Status: accepted
- Context: v2 request: split the mixed single-column home into `PDF 打卡` and `阅读精读` entry cards, keep old saved data and backups working.
- Decision: Two theme-colored cards acting as accessible tabs; active section persisted in `cet-reader-home-section-v1`; doc section derived by `docSection(d)` (`kind === "pdf"` or `source` in {`Word 导入`, `TXT 导入`} → `pdf`, else `cet`) instead of storing a new field; render only the active section's library; open/import/restore switch to the owning section; shared save/backup card stays outside both panels.
- Alternatives considered: Adding and migrating an explicit `section` field on every doc (unnecessary migration risk for old backups); one mixed list (poor separation per request).
- Consequences: Old docs and backups route correctly with zero migration; Word/TXT originals live in the PDF 打卡 library; counts remain global via `saveCounts()`.
- Evidence: `cet-pdf-result2.md` routing + tests.

## D-008 — Word / TXT originals belong to PDF 打卡 but open in the text reader

- Date: 2026-12-26
- Status: accepted
- Context: The `导入 PDF / Word` feature belongs to the `PDF 打卡` workflow, while Word/TXT extraction feeds the existing pen-marking text reader.
- Decision: Route Word/TXT docs into the `PDF 打卡` library as `原文` with the same per-doc check-in, but open them in the existing text reader; show PDF-specific zoom/highlight controls only for PDFs.
- Alternatives considered: Converting Word to PDF for uniform rendering (complex, lossy); routing to 阅读精读 (doesn't match the import entry point).
- Consequences: Per-doc check-in covers all `PDF 打卡` docs including Word/TXT; 阅读精读 stays untouched.
- Evidence: `cet-pdf-result2.md` Word/TXT + check-in tests; `cet-pdf-result3.md` Word original check-in test.

## D-009 — Per-document 5-slot check-in replaces the global five-day check-in

- Date: 2026-12-26
- Status: accepted (supersedes the v1 global five-day check-in design)
- Context: v1/v2 had one global 5-day check-in stored in `cet-reader-checkin-v1`. v3 requires each imported original PDF to have its own 5-slot check-in.
- Decision: One independent 5-slot check-in per doc in `PDF 打卡`, stored inside the doc record as `checkin.dates` in `cet-reader-docs-v1`. Count distinct local calendar days (`YYYY-MM-DD`), not required consecutive; once per day per doc blocked in UI and logic; 5 dates → completed badge and permanently disabled button, no reset/extension. `sanitizeCheckinDates` keeps only valid unique sorted dates, latest 5. Remove global check-in UI/IDs/CSS/JS and delete legacy key `cet-reader-checkin-v1` on startup. No check-in for `阅读精读` docs.
- Alternatives considered: Keep both global and per-doc (rejected: redundant, contradicting copy); consecutive-day streaks (rejected: slots count distinct days); reset after completion (rejected: 5 slots per doc).
- Consequences: Legacy global check-in history is intentionally discarded (no per-document mapping). v1/v2 regression scripts asserting global check-in fail by design. New PDF/Word/TXT docs start with `checkin: { dates: [] }`; backup export/normalize preserves `checkin`.
- Evidence: `cet-pdf-result3.md` section 2 + tests.

## D-010 — Visual redesign as an appended v3 CSS layer

- Date: 2026-12-26
- Status: accepted
- Context: Requested modern visual overhaul with dark mode, motion and mobile polish, without a build step or breaking legacy components.
- Decision: Append a `v3` stylesheet layer (~340 lines) inside the same `<style>` overriding old tokens/components; remove dead `.checkin-*` rules. Light warm-stone + teal/navy tokens (`#f3f0e9`, `#fffdf9`, `#172033`, `#0c7a6a`, `#12325c`); dark deep-navy tokens (`#0a1018`, `#131c2a`, `#243247`, `#e9eff7`, `#16a08c`); Inter-first stack with serif excerpts and tabular numerals; CSS-only animations (`rise`, `panelIn`, `slotPop`, `checkinPop`, `badgePop`) with `prefers-reduced-motion` support; responsive ≤640px / ≤400px.
- Alternatives considered: Rewriting all CSS from scratch (risky for legacy features); external stylesheet (breaks single-file form).
- Consequences: Some legacy rules remain and are overridden; CSS size grew inside the same file; verified no horizontal overflow at 1440/1280/390 in light and dark.
- Evidence: `cet-pdf-result3.md` section 3 + visual assertions.

## D-011 — Open-source research: design ideas only, no copyleft code copied

- Date: 2026-12-26
- Status: accepted
- Context: Rule 1 requires researching open-source projects; three of the four reviewed readers are copyleft.
- Decision: Reviewed KOReader (AGPL-3.0), Readest (AGPL-3.0), Foliate (GPL-3.0-or-later), and PDF.js viewer (Apache-2.0). Borrowed only UI/UX and interaction patterns (progress at a glance, calm neutral palette, light/sepia/dark moods, sticky translucent toolbar, pill tabs). No source code, CSS, assets or text copied. The only third-party code remains CDN PDF.js and Tesseract.js (both Apache-2.0). The app has no license of its own.
- Alternatives considered: Copying styles from GPL/AGPL projects (rejected: license contamination); skipping research (violates rule 1).
- Consequences: Future contributors must keep this boundary; record any new dependency license in `STATUS.md`.
- Evidence: `cet-pdf-result3.md` section 1.

## D-012 — Backup includes PDF binary, highlights and per-doc check-in

- Date: 2026-12-26
- Status: accepted
- Context: Backup/restore had to preserve the new data so a cleared browser can be fully restored.
- Decision: Extend export/import JSON: `exportBackup` copies docs including `pdfDataBase64`, `pdfHighlights`, `checkin.dates`; restore normalizes (`normalizeBackupDoc`, re-sanitizes check-in, restores highlights), writes PDF binary back into IndexedDB, reopens overlays, selects section of first restored doc, and clears leftover localStorage/IndexedDB before restore flow as tested.
- Alternatives considered: Backing up only metadata (would lose PDF content and highlights).
- Consequences: Backup files are larger and sensitive (tested 77 KB for 3 docs incl. 54,896-char base64 and 1 highlight); users should treat them as private.
- Evidence: `cet-pdf-result.md` backup supplemental test; `cet-pdf-result2.md` backup/delete tests; `cet-pdf-result3.md` backup test.

## D-013 — Real-browser E2E testing with CDP gestures and a zero-pageerror gate

- Date: 2026-12-26
- Status: accepted
- Context: Rule 5 demands real execution. Canvas rendering, PDF.js, touch pinch and file parsing cannot be trusted from jsdom/unit tests.
- Decision: Use Microsoft Edge headless via `playwright-core`, serve `D:\muse-work` over local HTTP from the test script, real fixture files, real mouse/keyboard/file-input events, real CDP `Input.dispatchTouchEvent` two-finger/one-finger sequences, `emulateMedia({ colorScheme: 'dark' })`, download capture for backup export, and `pageerror` collection in every context. Seed historical state through real localStorage dates, then click the real UI button. Keep scripts/results/screenshots outside the deliverable folder.
- Alternatives considered: Unit/jsdom tests only (rejected: not real); fake demo buttons in the app for testing (rejected explicitly).
- Consequences: High confidence in real UI behavior; some scripts live in temp folders; obsolete scripts must be maintained or retired.
- Evidence: reports v1–v3 test sections; `TESTS.md`.

## D-014 — v3 overwrites only `D:\muse-work\cet-reader.html`; deploy and workspace copy untouched

- Date: 2026-12-26
- Status: accepted (scoped per user request)
- Context: v2 and v3 were explicitly asked to overwrite only the `D:\muse-work` file; no deployment requested.
- Decision: Only `D:\muse-work\cet-reader.html` is updated; workspace copy `C:\Users\41886\Documents\Trae-CN\default\cet-reader.html` and the hosted site remain untouched. Keep pre-change backup `cet-reader.v2.html` in `D:\Temp\cet-pdf3\`.
- Alternatives considered: Deploying immediately (not requested; release is an explicit step per rule 7); syncing workspace copy (not requested).
- Consequences: Deployment is pending; workspace copy is stale (152,323 bytes, v1-era); `D:\muse-work` has no Git history, so version recovery relies on report-linked backups only.
- Evidence: `cet-pdf-result2.md`, `cet-pdf-result3.md` deliverables; current file sizes verified 2026-12-26.

## D-015 — PDF binary persistence failure never blocks reading; memory-only mode + reimport notice

- Date: 2026-12-26
- Status: accepted (refines D-003's fallback rule)
- Context: On iPhone opening the local `.html` file, IndexedDB is unavailable and the 600 KB-class PDF import failed because `savePdfBytes` threw when both IndexedDB and the ≤2 MB localStorage fallback could not store the base64 blob; the throw aborted `importRawPdf` before the doc was added or opened. A hanging `indexedDB.open()` (neither success nor error) could likewise stall import/open forever.
- Decision:
  - `savePdfBytes` never throws: bytes always go into `state.pdfCache` (memory) and it returns `{ persisted, mode }` (`idb` → `local` → `memory`). Import still registers the doc, saves metadata/check-in/highlights to `cet-reader-docs-v1`, and opens the PDF from memory when persistence fails.
  - `pdfStored: false` is written on the doc only when the binary was not persisted (field deleted/absent otherwise). In-session reopen renders from memory; after reload the card keeps check-in/highlight count, meta shows `· 原文需重新导入`, and opening shows re-import guidance while the check-in strip stays usable.
  - Re-importing the same `fileName` when an existing PDF doc has `pdfStored === false` reuses that doc id (no duplicate card): check-in dates and highlights carry over; if storage works again the binary is persisted and `pdfStored` is cleared.
  - Non-blocking notice: dismissible amber banner `#pdfNotice` inside `#pdfWrap` plus reader status text (no alerts/confirms). A one-shot `pdfOpenNote` carries "已重新导入，并接回之前的打卡与高亮记录" into the opened banner/status instead of the old transient status that `openDoc` immediately overwrote.
  - `openPdfDB` rejects after 2500 ms (`PDF_IDB_TIMEOUT`) and sets a session-level `pdfIdbBroken` flag on any failure, so subsequent save/get calls skip IndexedDB and fall back immediately.
  - Backup restore marks restored PDF docs `pdfStored: false` when neither store accepts the binary, still keeps bytes in memory, and the restore status reports how many PDFs are session-only.
- Alternatives considered: Hard-failing import with a "file too large" message (rejected: blocks core reading on iPhone); auto-saving metadata only without marking (rejected: card would silently claim missing file with no explanation/re-attach); storing only in memory without any flag (rejected: after reload user gets generic "file missing"); using localStorage as unlimited fallback (not possible: iOS rejects/limits large base64 and quota is small); awaiting `indexedDB.open` without timeout (rejected: hangs indefinitely on broken WebViews).
- Consequences: Memory-only docs are readable/highlightable/check-in-able only for that page session until re-imported; durability of check-in/highlights still depends on localStorage being writable. Existing ≤2 MB localStorage fallback path is unchanged when localStorage works. New field `pdfStored: false` appears in `cet-reader-docs-v1` records only for affected docs; backups still export binary from memory cache so a backup can rescue a memory-only session.
- Evidence: `cet-pdf-result4.md`; `D:\Temp\cet-pdf4\test.js` 21/21 (IndexedDB disabled, hanging open, localStorage large-write failure, reload, reimport reuse, storage recovery, backup restore) + v3 suite 41/41 regression on v4 file.

## D-016 — v5 compact floating reader chrome + HD/two-phase PDF rendering, GPU pinch with inertia

- Date: 2026-12-26
- Status: accepted (refines D-005 zoom mechanics; layout supersedes v3 reader check-in strip presentation)
- Context: Two user-reported issues: (1) the reader check-in strip and highlighter toolbar consumed too much screen, leaving the PDF too small on phones (target ≥85% of screen height); (2) PDF bitmap quality was capped (dpr ≤2, max canvas 4096) and pinch/scroll felt limited (no inertia, coarse wheel zoom, re-render flash).
- Decision:
  - Add `body.pdf-reading`: `#readerView` fixed inset 0 flex column, `#reader` flex card (max-width 960 desktop), `#pdfWrap`/`#pdfScroll` flex-fill, `#pdfHint`/`#saveReaderBtn`/`#readerSaveState` hidden, reader status becomes transient bottom toast (auto-hide 6s). Mobile hides title/sub visually, turns `#backBtn` into a 34px circular chip, and places the compact check-in pill to its right.
  - `#readerCheckin` gets `#rcToggle` + `.expanded`: default is a 34px (mobile) / 38px pill row with mini slots + `今日打卡`; expand shows full slot labels, stat, message. Same compact behaviour scoped to `body.reader-open` for Word/TXT originals. `#pdfToolbar` becomes a 36px single-row horizontal scroll strip in PDF mode.
  - Text-reader `#toolbar` becomes a compact floating pill with `#toolbarToggle` collapsing to a top-right `✎` chip; wrap top padding 86px → 56px.
  - Rendering: `pdfRenderDpr()` caps at 3; `pdfCanvasMetrics()` caps dimension 6144 and area 14,000,000 px; two-phase render — quick pass (dpr ≤1.25) then HD pass at settle; HD pass renders to an offscreen canvas and swaps via `drawImage` to avoid white flash; `renderedHq`/`renderedDpr` track quality. Build/scrolls do quick then `schedulePdfRerender()` HD after idle.
  - Interaction: `layoutPdfStage()` writes `translate3d(...) scale3d(...)`; CSS adds `will-change: transform; backface-visibility: hidden`; pinch uses rAF coalescing with samples recorded for release inertia (rAF decay τ=90ms, cap +14% zoom); single-finger pan is rAF-coalesced with scroll inertia (τ=190ms); Ctrl+wheel accumulates target zoom and eases per frame (τ=42ms); all zoom paths settle into HD re-render. `pdfState.perf` exposes counters for E2E verification.
- Alternatives considered: Keeping full-size check-in strip and only shrinking padding (rejected: cannot reach 85% on 375×667); two-row toolbar (rejected: taller, hurts 85%); rerendering HD on every pinch frame (rejected: jank); always dpr=4 (rejected: memory blow-up; 14MP/6144 budget chosen); layout rewrite with a separate PDF page (rejected: breaks single-file legacy features/tests).
- Consequences: PDF viewport = 89.8% (390×844), 87.1% (375×667), 82.4% desktop 1280×950; dpr=3 phones now get 3× canvas (e.g. 1068px wide page at 100%, 1335px at 125%) instead of 2×; high zoom caps by 14MP budget (3145×4451 at 352%); horizontal toolbar scroll on phones hides right-side undo/clear until swiped. Both earlier suites still pass unmodified (v4 21/21, v3 41/41).
- Evidence: `cet-pdf-result5.md`; `D:\Temp\cet-pdf5\test.js` 26/26 (mobile height %, compact/expand bars, toolbar collapse, dpr3 canvas, zoom settle HD, pinch inertia, pan inertia, wheel smoothing, scroll quick→HD, desktop, dark, real 13-page PDF), `results.json`, `shots\` (11 PNGs).
