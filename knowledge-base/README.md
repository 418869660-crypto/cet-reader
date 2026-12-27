# Universal Project Knowledge Base

Single source of truth for how projects in this workspace are specified, built, tested, archived and handed over. Written for both humans and AI agents.

Location: `D:\muse-work\knowledge-base`

## Structure

| Path | Purpose |
|---|---|
| `rules/global-rules.md` | Non-negotiable rules for every project: Vibe Coding 7 rules, single-file / no-React guardrail, real testing, Git archive, security, delivery protocol, Definition of Done. |
| `specs/sdd-template.md` | Spec-Driven Development template. Fill it before non-trivial work; link the filled spec from the project's `STATUS.md`. |
| `skills/` | Reusable, project-agnostic playbooks in `SKILL.md` format (see `skills/README.md`). |
| `projects/_template/` | Starting point for a new project folder: `STATUS.md`, `DECISIONS.md`. |
| `projects/<slug>/` | One folder per project. `STATUS.md` = current truth; `DECISIONS.md` = append-only decision log. Extra files (e.g. `STORAGE.md`, `TESTS.md`, `README.md`) are allowed when the project needs them. |
| `projects/cet-reader/` | CET Reader single-file app — reference project and first full entry. |

## Projects

| Project | Status | Current version | Updated | Folder |
|---|---|---|---|---|
| CET Reader | Complete — pending deploy | v3 | 2026-12-26 | `projects/cet-reader/` |

## Skills

| Skill | Scope | Location |
|---|---|---|
| Vibe Coding workflow | Research → plan → phased build → real test → archive | Runtime skill `D:\TraeSkills\vibe-coding\SKILL.md`; rules distilled in `rules/global-rules.md` |

Local reusable skills go in `skills/<skill-name>/SKILL.md` and must be indexed in `skills/README.md` and in the table above.

## How an agent uses this KB

1. **Before work**: read this README → `rules/global-rules.md` → the project's `STATUS.md` and `DECISIONS.md`. For non-trivial work or new features, fill or update a spec from `specs/sdd-template.md` and link it from `STATUS.md`.
2. **During work**: obey the global rules; record every new architectural choice, deviation or trade-off in the project's `DECISIONS.md` (append-only).
3. **After each delivered stage**: run real tests, update `STATUS.md` (features, storage keys, tests, pending deploy, limitations, next steps), update the project's row in the Projects table, and write a result report with evidence paths.
4. **Before claiming anything is done**: verify against the Definition of Done in `rules/global-rules.md` and the project's pending list.

## Agent maintenance rules

### Ownership and truth

- `STATUS.md` is the only place that describes a project's *current* state. If code, result report and `STATUS.md` disagree, fix `STATUS.md` in the same working session.
- `DECISIONS.md` is append-only. Never rewrite or delete an accepted decision; add a new entry and mark the old one `superseded by D-XXX`.
- Every statement must be traceable to evidence (result report, test JSON, file path, git commit). Do not invent test results, metrics or "done" claims. Unknown or untested → mark `unverified` or `pending`.
- Never duplicate global rules into project files; reference `rules/global-rules.md` instead.
- Keep the source-of-truth hierarchy: deliverable file/report → project `STATUS.md` → this README index. If they conflict, the deliverable + test evidence wins and the docs get corrected.

### What to update, and when

| Trigger | Files to update |
|---|---|
| New project created | `projects/<slug>/STATUS.md` + `DECISIONS.md` copied from `_template`; add a row to the Projects table |
| Stage / feature delivered | Project `STATUS.md` (features, tests, pending list, version, updated date) |
| New irreversible choice or deviation | Project `DECISIONS.md` (new `D-XXX` entry, supersede old if needed) |
| Storage key / schema change | Project `STATUS.md` storage table (+ `STORAGE.md` if present) with version and migration note |
| Test run completed | Project `STATUS.md` test table; detailed evidence in the test report / results JSON |
| Deploy performed | Update or clear "Pending deploy" in `STATUS.md`; record target, version, date |
| New reusable skill | `skills/<name>/SKILL.md`; index in `skills/README.md` and this README |
| Project paused / archived / superseded | Status in project `STATUS.md` and Projects table |

### Content hygiene

- Keep docs concise and current. Link to result reports and test artifacts instead of pasting long logs, full test output or full fixture data.
- Temporary test scripts, results JSON, screenshots and fixtures belong outside deliverables (e.g. `D:\Temp\<task>\`), never inside `knowledge-base/` or next to the deliverable.
- Never store secrets or sensitive data: API keys, passwords, tokens, cookies, personal identifiers, private user content. Redact examples.
- Use UTF-8 Markdown, dates `YYYY-MM-DD`, decision IDs `D-001…`, test IDs `T-01…`, requirement IDs `FR-1…`.
- Preserve unrelated content on edits; make minimal, reviewable diffs.
- Project status vocabulary: `active`, `complete`, `complete — pending deploy`, `paused`, `archived`, `superseded`.
- When a delivered result report lives outside the KB, record its absolute path in `STATUS.md` (reports are evidence; the KB is the index and current-state summary).
