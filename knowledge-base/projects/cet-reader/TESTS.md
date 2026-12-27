# CET Reader — Tests & Evidence

All testing was real-browser E2E against the delivered `D:\muse-work\cet-reader.html`. No unit-test-only claims.

## Environment and method

- OS: Windows; browser: Microsoft Edge headless (`C:/Program Files (x86)/Microsoft/Edge/Application/msedge.exe`); driver: `playwright-core`.
- The test script starts a local HTTP server serving `D:\muse-work` (`ROOT = D:/muse-work`) and opens `/cet-reader.html`.
- Real events: real `<input type=file>` uploads, Playwright mouse/keyboard, real CDP `Input.dispatchTouchEvent` (two-finger pinch, one-finger pan/drag), `Input.dispatchMouseEvent` wheel with Ctrl, `page.emulateMedia({ colorScheme: 'dark' })`, download capture for backup export.
- `pageerror` collected in every browser context; pass requires 0 uncaught errors.
- State seeding: historical days written through real localStorage, then real UI buttons clicked. No fake/demo check-in controls.
- Test artifacts live outside the deliverable folder (`D:\muse-work` only holds v1 evidence; v2/v3 artifacts are under `D:\Temp\`).

## Fixtures

| Fixture | Description |
|---|---|
| `sample.pdf` | 2-page English PDF generated from HTML via Edge print-to-PDF (real embedded font, 41 KB); 19 text spans |
| `real-casebook.pdf` | Real 13-page Chinese PDF (940 KB); 177 text spans |
| `english.docx` | 3-paragraph / 68-word DOCX |
| `real.docx` | Real Chinese Word document, 54 paragraphs |
| `legacy.doc` | Real Word 97–2003 binary `.doc`, 9 paragraphs (cover text `《氢能及新型能源动力系统》…`) |
| `cet_passages.pdf` | CET-style PDF with `Passage One` / `Passage Two` and questions 46 / 51 |
| `fixture.txt` | 2-paragraph TXT (generated in v2 suite) |
| `home.png` | Image for photo crop UI check (v2) |
| `second.pdf`, `third.pdf` | Copies of `sample.pdf` used as independent PDFs in v3 |
| Shared fixture dir | `D:\Temp\cet-test` (v3 script reads fixtures from here and `playwright-core` from `D:/Temp/cet-test/node_modules/playwright-core`) |

## Suites

| Suite | Target version | Date | Result | Script | Evidence |
|---|---|---|---|---|---|
| Original E2E (`T-01…`) | v1 | 2026-12-26 | 19/19 passed, 0 page errors | `D:\muse-work\cet-pdf-test.js` | `D:\muse-work\cet-pdf-test-results.json`; `D:\muse-work\cet-pdf-shots\` (`pdf-open.png`, `pdf-highlights.png`, `mobile-pinch-310.png`, `five-day-checkin.png`) |
| Restructure E2E | v2 | 2026-12-26 | 56/56 passed, 0 page errors | `D:\Temp\cet-restructure\restructure-test.js` | `D:\Temp\cet-restructure\results.json`; `shots\`; `backup-roundtrip.json`, `fixture.txt`, `probe.js`, `visual.js` |
| v1 suite regression on v2 file | v2 | 2026-12-26 | 19/19 passed | `D:\muse-work\cet-pdf-test.js` | — |
| Per-PDF check-in + redesign E2E | v3 | 2026-12-26 | 41/41 passed, 0 page errors | `D:\Temp\cet-pdf3\test.js` | `D:\Temp\cet-pdf3\results.json`; `shots\` (18 PNGs); `backup.json`, `syntax-check.js`, `second.pdf`, `third.pdf` |
| Storage-failure / iPhone local-file fix E2E | v4 | 2026-12-26 | 21/21 passed, 0 page errors; v3 suite 41/41 on v4 file | `D:\Temp\cet-pdf4\test.js` | `D:\Temp\cet-pdf4\results.json`, `shots\` (3 PNGs), `backup.json`, `cet-reader.v3.html` |
| v3 suite regression on v4 file | v4 | 2026-12-26 | 41/41 passed, 0 page errors | `D:\Temp\cet-pdf3\test.js` | — |
| Compact reader + HD render + smooth zoom E2E (current gate) | v5 | 2026-12-26 | 26/26 passed, 0 page errors; v4 suite 21/21 + v3 suite 41/41 on v5 file | `D:\Temp\cet-pdf5\test.js` | `D:\Temp\cet-pdf5\results.json`; `shots\` (11 evidence PNGs + smoke/probe); `cet-reader.v4.html` backup |
| v2 pre-change backup | — | 2026-12-26 | — | — | `D:\Temp\cet-pdf3\cet-reader.v2.html` |
| Embedded library + finished library E2E (regression) | v14 | 2026-12-27 | 23/23 passed on v15, 0 page errors; online live check passed | `D:\Temp\cet-library\test.mjs`; `D:\Temp\cet-library\live-check.mjs` | `D:\Temp\cet-library\results.json`; `shot-library-mobile.png`, `shot-finished.png`, `shot-lib-imported.png`, `shot-library-desktop-dark.png`, `shot-online.png`; `cet-reader.v13.html` backup |
| Year-collapsible library grouping E2E (current gate) | v15 | 2026-12-27 | 15/15 passed, 0 page errors; online live check passed (hash match, 7 years, default collapse, expand/toggle-all/search auto-expand, add/open, finished persist) | `D:\Temp\cet-library\test-year.mjs`; `D:\Temp\cet-library\live-check-year.mjs` | `D:\Temp\cet-library\results-year.json`; `shot-year-collapsed.png`, `shot-year-expanded.png`, `shot-year-desktop-dark.png`, `shot-online-v15.png`; `cet-reader.v14.html` backup |

## Evidence highlights — v15 (15 checks, 2026-12-27)

- **Grouping**: 7 year sections descending `2025→2019`, summing 46 papers / 92 passages; header shows `N 套 · M 篇`; meta mentions `7 个年份`.
- **Default collapse**: only 2025 expanded (`aria-expanded=true`, body visible); 6 older years collapsed with hidden bodies; `#libToggleAll` label `展开全部`.
- **Toggle**: clicking year header expands/collapses without creating docs; 展开全部 opens all 7 (label → `收起全部`); 收起全部 closes all 7 (label → `展开全部`, list scrollHeight ≤ 420).
- **Search**: while all collapsed, searching `horror` auto-expands only matching year groups, hides toggle-all; clearing search restores collapse state with 92 buttons; search auto-expand also works online (`2024年12月六级第1套`).
- **Add from group**: expanding 2024 and adding first entry opens reader (`真题文库`, 447 words), back shows `已加入 1/18` chip in 2024 header and button `已加入 · 打开`; chip remains visible after reload even when 2024 collapsed; finished state persists; 我导入的 tab stays flat with no year groups / toggle-all; desktop dark mode renders 7 groups without overflow; zero page errors.

## Evidence highlights — v14 (23 checks, 2026-12-27)

- **Embedded library**: section 02 shows 92 passages / 46 papers; newest first (2025年12月六级第1套); search `horror` filters and clear restores 92; mobile 390×844 no horizontal overflow; desktop 1280×900 dark mode renders 92 entries with no overflow.
- **Select in reading section**: tapping 加入精读 creates doc (`source: 真题文库`, `libId`) and opens reader (448-word passage); back home shows 1 active card + library button `已加入 · 打开`; reload keeps both.
- **Finished library**: card 学完了 moves doc to `#finishedGrid` (`finished=true`, `finishedAt`, persisted); 已学完 tab shows count/search/`移回在学`; reader button toggles 学完了 · 移入已学完 / 移回在学 and persists; 移回在学 returns doc to active.
- **Import kept + saved to library**: paste import still creates doc and registers in `cet-reader-library-v1` (我导入的 shows 已加入 · 打开); deleting imported doc keeps library entry and re-adding recreates identical doc; real PDF upload (`2021.12六级真题第2套.pdf`) still extracts 2 passages and registers them (imported library 3 entries total). No uncaught page errors.

## Evidence highlights — v1 (19 checks)

- **Global check-in (since removed in v3)**: fresh 5 slots, day 1 `今`, button enabled; seeded `2026-12-22…2026-12-25` + reload showed 4 done + today; real click → 5 done, badge `已达成 1 轮`, stat `连续 5 天 · 累计 5 天 · 完成 1 轮（每轮 5 天）`, disabled, dates persisted; broken streak showed `连续 0 天 · 累计 2 天`.
- **PDF open**: `sample.pdf` → 2 pages, 19 selectable text spans, canvas 334×473 with 3,390 dark pixels, status `PDF 已打开：2 页…`; 13-page Chinese PDF → 13 pages, 177 spans, correct cover.
- **Highlights**: mouse text selection → 1 highlight with 2 normalized rects saved to `cet-reader-docs-v1`; blank-area drag → 2nd highlight; reload → home card `PDF 原文 · 2 页 · 已高亮 2 处`, reopen renders 3 overlay rects + `1 / 2 · 高亮 2`; highlighter off → floating `高亮选中` bar adds highlight; `撤销高亮` removes and persists; at 156% zoom overlays matched spans sub-pixel (overlay y=307.659 vs span 307.680; height 24.99 vs 25.04); touch `框选` via CDP created + saved a highlight.
- **Pinch zoom**: two-finger CDP gesture labels `130 → 160 → 190 → 220 → 250 → 280 → 310%` monotonic; canvas stayed old resolution during gesture then re-rendered 588 → 1,823 px with stage `scale(3.1)`; one-finger pan `scrollTop` 315 → 405; pinch-in 67% then `适应宽度` → 100%; Ctrl+wheel `114 → 130 → 149 → 170 → 193%`, final canvas 1,478 px.
- **Word / regression**: `english.docx` → `共 3 段`, 3 paragraphs, 68 words; `legacy.doc` → `共 9 段` with cover text extracted; `real.docx` → 54 paragraphs.
- **CET extraction**: `cet_passages.pdf` → `提取完成`, two `PDF 提取` cards; reader word click marks `.w.f`; save reports `1 处荧光/红笔勾画`.
- **Backup**: exported JSON 77 KB incl. 54,896-char PDF base64 + 1 highlight; after clearing localStorage + IndexedDB, restore recreated card, opened 2-page PDF with 1 overlay.
- **Resize**: viewport width change rebuilt 2 pages/overlays/spans keeping 156% zoom; Fit reset 100% with new canvas 604×855.

## Evidence highlights — v2 (56 checks)

- **Structure & switch**: exactly 2 mode cards `PDF 打卡` / `阅读精读`; desktop rects 407×236 at x=306 and x=727 side by side, no overflow; mobile stacked x=16, width 358, scrollWidth == clientWidth == 390; fresh default PDF (`aria-selected=true`, `正在使用 ✓`, `0 份原文` / `0 篇精读`); click/keyboard switch updates panels, labels, `cet-reader-home-section-v1`, focus; reload preserves both selections.
- **Panel ownership**: check-in, `docImportBtn`/`docInput`, `pdfDocGrid`, `pdfSearchInput` in PDF; CET import, `docGrid`, `searchInput`, photo/paste in CET; `saveCard` shared sibling.
- **PDF 打卡**: check-in flow; PDF open 2 pages / 19 spans / 3,390 dark pixels; back returns to PDF tab; card only in `#pdfDocGrid`; search `sample` → 1 card, `zzz-nomatch` → 0 + custom empty, clear restores; highlight 1 → 2 with counter; zoom + 125% canvas 334 → 417; reload/reopen → 3 overlay rects, `高亮 2`, card meta `已高亮 2 处`; mobile pinch 130→310%, canvas 588→1,823, pan 315→405; Word/TXT 4 cards land in PDF tab (`3 × Word 导入 + 1 × TXT 导入`), search `legacy` 1 of 4, switching tabs isolates libraries, shared save `4 个文档`.
- **阅读精读**: both tabs visible; `cet_passages.pdf` → 2 `PDF 提取` cards, counts `0 份原文` / `2 篇精读`, PDF grid empty; search `51—55` → 1 card; reader red pen/undo/redo, save reports `2 个文档、1 个生词、2 处荧光/红笔勾画`; long-image export modal natural size **1080×1418**, blob URL + `.png` download link; back → 生词本 1 entry (`Reading`), copy-all enabled; demo/paste cards only in CET; photo import opens crop UI with image and both OCR buttons.
- **Backup / delete / persistence**: mixed export 3 docs incl. 54,896-char PDF base64 + 1 highlight + CET marks; cleared state → clean home; restore status `已恢复备份并保存…3 个文档、1 个生词、2 处勾画`, switches to 精读, PDF tab card `已高亮 1 处`, restored PDF opens 2 pages + 2 overlay rects; delete arms `确认删除这个文档？` then removes only CET card and updates counts/storage; reload keeps section + counts.
- **Regression**: v1 suite 19/19 on v2 file.

## Evidence highlights — v3 (41 checks, current gate)

- **Global check-in removed**: no `#checkinCard`, `#checkinBtn`, `.checkin-day`, no `五天打卡` / `打卡一轮` copy; pre-seeded legacy `cet-reader-checkin-v1` cleaned to `null` on startup; fresh home still defaults to `PDF 打卡`, `0 份原文` / `0 篇精读`, no overflow.
- **Reader per-doc check-in**: strip 5 slots 0/5, first slot `今`, button enabled → click → 1/5, pop class, `今日已打卡 ✓` disabled, status `《sample》今日打卡成功：1/5，已保存到本机。`, `doc.checkin.dates = ["2026-12-26"]`; second same-day call stays 1; reload shows 1/5 locked; reopening PDF restores 1/5.
- **Independence**: PDF 1 at 1/5, importing `second.pdf` shows own 0/5; clicking card button stays on home, updates only card 2 to 1/5; both persist after reload.
- **4 → 5 completion (card)**: seeded 4 prior days → 4/5 + today marker; 5th click → 5/5, `已完成` badge, `已完成 5/5 ✓` disabled, dates `2026-12-22…2026-12-26`, status `《FourDays》已完成 5 次打卡！已保存到本机。`; completed doc ignores further clicks; fresh doc independently 1/5; all survive reload.
- **4 → 5 completion (reader)**: reader 4/5 → 5/5 all slots done, badge `已完成 5/5`, button `已完成 5 次 ✓` disabled, stat `已完成`; back home shows 5/5 + `已完成`.
- **Word original**: `.docx` in `PDF 打卡` opens in text reader with own check-in strip 0/5 → 1/5 while PDF doc stays 5/5; card shows 1/5.
- **Backup**: exported JSON contains `docs[0].checkin.dates` (4 dates incl. today); after clearing localStorage + IndexedDB and reload (0 cards), importing restores card at 4/5 locked and PDF opens with reader strip 4/5.
- **阅读精读 isolation**: seeded CET doc has 0 `.dc-checkin` in `#docGrid`, no stored `checkin`, reader strip hidden with 0 slots; CET extraction still yields 2 `PDF 提取` cards without check-in widgets.
- **Regression**: PDF.js 2 pages / 19 spans / 13,800 dark pixels; `框选` creates 1 saved annotation + overlay; zoom + → 125% (canvas 768 → 960), `适应宽度` → 100%; mobile pinch `130→160→190→220→250→280→310%`, canvas 1860; 精读 text reader pens toolbar; delete arms then removes.
- **UI / visual assertions**: mode cards radius 24px with transform transitions, cards 22px, hero 40px / weight 850, Inter in body stack, radial-gradient background, primary button gradient, search 14px + SVG icon, keyframes `rise/panelIn/badgePop/slotPop/checkinPop` present; light tokens `#f3f0e9 / #fffdf9 / #172033` vs dark `#0a1018 / #131c2a / #e9eff7`; dark doc card `rgb(19,28,42)` radius 20px; dark reader stage gradient + check-in border `rgb(43,106,98)`; 390px mobile grid `159.5px 159.5px`, scrollWidth == clientWidth == 390, button height 38px.
- **Edge cases**: duplicate / invalid / >5 dates sanitize to 5 unique valid dates keeping latest (incl. today) → 5/5 badge; 4/5 doc already including today is locked (`今日已打卡 ✓`), no today marker, no badge; mobile dark no overflow.

## Evidence highlights — v4 (21 checks)

- **iPhone storage-failure reproduction**: `indexedDB` undefined + `localStorage.setItem('cet-reader-pdf-file-*')` throws `QuotaExceededError`; 940 KB 13-page `real-casebook.pdf` imports in ~2.3 s into memory (`pdfCache` 940,234 bytes, `pdfStored:false`), opens 13 pages / 177 spans, amber `#pdfNotice` and status instruct reimport, 0 dialogs.
- **Reading still works**: compact reader check-in click → 1/5 locked + `dates:["2026-12-26"]`; box highlight → 1 annotation overlay + `高亮 1`; notice close; back home card `13 页 · 已高亮 1 处 · 1/5`; same-session reopen 0.7 s; reload keeps card + `· 原文需重新导入`; reopen shows reimport guidance with check-in 1/5; same-name reimport reuses id (docsCount 1) with 1/5 + 1 overlay; after storage recovery `pdfStored` cleared and reload opens directly; IndexedDB-only failure keeps ≤2 MB localStorage fallback (1,253,648 chars) and direct reopen; hanging `indexedDB.open` settles by 2.5 s timeout (import 4.1 s, reopen 0.57 s, reload open 3.15 s to guidance); backup restore with storage failure keeps 1/5 + 1 overlay + temporary notice.

## Evidence highlights — v5 (26 checks, current gate)

- **Mobile height ≥85%**: 390×844 dpr3 phone → `#pdfScroll` 758px / 844px = **0.898**; 375×667 dpr2 → 581px / 667px = **0.871**; desktop 1280×950 → 783px / 950px = 0.824, reader width 960; no horizontal overflow (`scrollWidth == clientWidth`).
- **Compact chrome**: check-in pill 34px mobile (38px desktop), `border-radius:999px`, toggle visible, `rcMsg`/slot labels hidden until expand; `#rcToggle` → expanded 188px with message `今天打卡就是第 1 次…`, stat + labels visible, collapse returns 34px and 89.8% PDF height; compact `今日打卡` still works (1/5, locked); `#pdfToolbar` 36px mobile / 40px desktop single row `nowrap`, zoom + → 125%, fit → 100%.
- **Text reader**: `.docx` opens text reader → `#toolbar` pill 42px at top (`x=39,w=312`), 5 tools visible (荧光笔 71 / 红笔 59 / 橡皮 40 / 撤销 40 / 滑动 40), `#toolbarToggle` present; click → `collapsed` 40×38 chip at right (gap 10px), tools hidden; click again → 42px; check-in pill 38px expands to 194px with message; wrap top padding 56px.
- **HD quality**: dpr3 phone canvas 1068×1511 for 356×503.8 CSS page → pixel ratio **3.000**, aspect delta 0.00014; dpr2 phone ratio 2.000; two-phase counters quick=2 / hd=2; after 125% zoom settle canvas 1335×1889 (ratio 3.000), `renderedZoom` 1.2499, `renderedHq:true`; high zoom (352% after pinch) settled canvas 3145×4451 = 13,998,395 px (≤14 MP budget), pixel ratio 2.51 vs displayed (above old 2× cap of 4096/dpr2).
- **Pinch / inertia / frame pacing**: stage `will-change: transform`, `backface-visibility: hidden`, transform `translate3d(...) scale3d(...)`; CDP two-finger pinch labels 130→310 monotonic, `gestureFrames:8`, `maxFrameGap:48.9ms`, no page `rendering:true` during gesture; on `touchEnd` zoom kept gliding 3.100 → 3.519 (+13.5%, cap 14%), `inertiaRuns:1`, `inertiaFrames:13`, then HD re-render matched final zoom.
- **Pan / wheel / scroll**: single-finger drag scrollTop 0→168 during gesture (`panFrames:6`), after release glided to 344 (`panInertiaFrames:72`); three Ctrl+wheel events target 1.562→0.708, mid-flight 0.761 (eased), settled 0.7076, `interacting:false`, HD re-render (dpr3); scroll to page 2 triggers render then HD settle: page 2 `renderedDpr:3, renderedHq:true`, ratio 3.0, page indicator `2`.
- **Desktop / dark / real PDF**: desktop fullscreen fixed reader, light + dark screenshots, dark check-in border `rgb(43,106,98)` and dark stage gradient; back home removes `pdf-reading` and restores flow; real 13-page 940 KB Chinese PDF on 390×844 dpr3 opens in ~3.1 s, 177 spans, 89.8% PDF height, 3× HD canvas.
- **Regressions on v5 file**: v4 suite 21/21 (storage-failure/persistence), v3 suite 41/41 (per-doc check-in, highlight, pinch, CET, backup, dark, mobile overflow).

## Obsolete assertions (expected failures)

- `D:\muse-work\cet-pdf-test.js` (v1) and `D:\Temp\cet-restructure\restructure-test.js` (v2) assert the global check-in card (`#checkinCard`, `#checkinBtn`, `.checkin-day`, `#checkinBadge`, `#checkinStat`, `cet-reader-checkin-v1`), which v3 removed by design.
- All non-check-in behavior those suites covered was re-verified in the v3 41-check suite. Do not use the old scripts as the release gate until updated.

## How to rerun

- Scripts are standalone Node scripts; each starts its own local HTTP server serving `D:/muse-work` and launches Edge headless via `playwright-core`:
  - v5 (current gate): `D:\Temp\cet-pdf5\test.js` — writes `D:\Temp\cet-pdf5\results.json` and `shots\` (11 evidence PNGs); also has `smoke.js` / `probe.js` for quick geometry checks.
  - v4: `D:\Temp\cet-pdf4\test.js` — writes to `D:\Temp\cet-pdf4\`.
  - v3: `D:\Temp\cet-pdf3\test.js` — expects `playwright-core` at `D:/Temp/cet-test/node_modules/playwright-core`, fixtures at `D:/Temp/cet-test`, writes results/screenshots to `D:\Temp\cet-pdf3\`.
  - v2: `D:\Temp\cet-restructure\restructure-test.js` — writes to `D:\Temp\cet-restructure\`.
  - v1: `D:\muse-work\cet-pdf-test.js` — `require('playwright-core')` resolved from the working environment, writes `cet-pdf-test-results.json` and shots under `D:\muse-work\`.
- Test dates are relative to the current local date in v3 for seeded history (`dk(off)`); v1/v2 fixtures/seeds may be date-sensitive — verify `TODAY` logic before running on a different date.

## Explicitly untested / unchanged paths

- OCR recognition itself (Tesseract.js CDN) and paragraph translation were not re-tested in v2/v3; only the photo crop UI was verified. Tesseract CDN failed with `ERR_CONNECTION_RESET` in the v1 environment.
- Deployment / hosted URL behavior was never tested because no redeploy was performed.
- PDF.js and Tesseract CDN availability outside the test environment is not verified.
