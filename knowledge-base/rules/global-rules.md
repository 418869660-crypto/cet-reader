# Global Rules

Applies to every project in this workspace unless a project records an explicit deviation in its `DECISIONS.md` (with reason and user approval).

## 1. Vibe Coding — the 7 rules (original wording, do not compress execution)

The user is the project manager; the AI is the engineer. Do not start coding immediately on receiving a request.

1. **先调研开源项目**：先让 AI 去 GitHub 找成熟、可复用的同类项目，核查许可证能不能商用，避免从零造轮子。
2. **选成熟技术方案**：优先生态成熟、维护活跃、资料多、部署简单的。
3. **先把方案讲明白**：让 AI 用非技术语言说明产品由哪些部分组成、各部分干什么、成本多少、有什么风险。用户确认后再动手。
4. **分阶段实现**：先做核心功能让它跑起来，再逐步加其他功能，每阶段都测试。
5. **真实测试**：让 AI 实际运行、模拟真实用户操作、检查异常，而不是只读代码就说完成了。
6. **用 Git 存档**：每完成一个可用功能就提交一次，保留能恢复的版本。
7. **提前考虑安全与上线**：检查用户数据、密码、API 密钥、支付安全，评估服务器和维护成本、部署难度。

Enforcement notes:

- Rule 1 includes UI components: check mature open-source components before hand-writing common widgets; record name, license and size impact in the plan.
- Rule 3 applies to every non-trivial task: plain-language plan (parts, what each does, cost, risks) and explicit user confirmation before coding.
- Rule 4: each phase must end with a runnable artifact and a test result.
- Rule 7: deployment is a separate explicit step; "file updated" never means "deployed".

## 2. Single-file / no-React guardrail

- Default form for small tools, sites and scripts: **one self-contained `.html` file** with inline CSS and inline vanilla-JS, no React, no build step, no bundler, no new runtime dependencies.
- Never pull React or a build toolchain into a single-file tool just for a modal, carousel, date picker or similar widget. Prefer a native implementation or a small no-build library.
- If the project is already a React project, reuse approved components instead of rewriting them: Sonner (toasts), cmdk (command/search), Input OTP, NumberFlow, Embla Carousel, dnd kit, DayPicker, React Dropzone, TanStack Table, Floating UI.
- Before introducing any component or library, state in the plan: what it is, what problem it solves, added size/dependency, license. Wait for user confirmation.
- Every third-party dependency must be recorded in the project's `STATUS.md` with exact version and license. CDN-loaded libraries imply a first-load network requirement — state it.
- Copyleft (AGPL/GPL) projects: borrow design and interaction ideas only. Never copy source code, CSS, assets or text without license review.

## 3. Real testing

- "Done" requires actually running the artifact and exercising it like a real user. Reading code is not testing.
- Use the real runtime: real browser (headless is acceptable) with real events — file input, mouse, CDP touch — real fixture files, and real UI clicks. No fake/demo-only test buttons and no faked data.
- Seed prior state through real storage only when reproducing history, then perform the real user action and assert the outcome.
- Assert observable behavior and persistence: DOM state, localStorage / IndexedDB contents, survival across reload, exported files. Not just "no crash".
- Collect uncaught page/runtime errors in every context; pass criteria include **0 uncaught errors**.
- Test edge cases and failure paths: invalid input, corrupted/duplicate data, oversized/encrypted files, empty states, responsive breakpoints, dark mode.
- Record evidence: runnable script path, results JSON, screenshots, pass/total counts, date, environment.
- Keep test artifacts outside the deliverable folder (`D:\Temp\<task>\`).
- State clearly what was NOT tested (unchanged or external paths). Never say "completed" for untested behavior. Expected failures from obsolete suites must be labeled as such.

## 4. Git archive

- Commit after every usable feature/stage so a working version can be restored.
- Before overwriting a working deliverable, keep a dated backup copy (e.g. `cet-reader.v2.html`).
- Commit source/deliverable and docs only; exclude secrets, temp artifacts, screenshot dumps and large binaries unless the project explicitly needs them.
- Meaningful commit messages: what changed + test status.
- If a workspace is not a Git repository yet, raise "init Git + first archive commit" with the user as part of delivery; do not silently skip archiving.
- Never force-push or rewrite shared history without explicit instruction.

## 5. Security and release

- **Secrets**: API keys, passwords and tokens never go in frontend code, fixtures, docs or Git. Use environment variables or a secret store; redact in examples and KB entries.
- **Sensitive features**: for login, user data, payment or paid APIs, explain risks and protection before building.
- **Local processing first**: do not upload user files to a server when the browser can process them locally (e.g. local Word/PDF parsing).
- **Untrusted input**: imported files and backups are untrusted — validate and escape before rendering (XSS), cap sizes, fail gracefully with clear messages.
- **Sensitive outputs**: backups/exports contain user documents (possibly embedded PDF base64) — treat as sensitive and tell users where they are stored.
- **Licenses**: record every dependency and license; verify commercial-use compatibility.
- **Release check**: data location, privacy impact, hosting and maintenance cost, deployment difficulty, rollback path. Never expose home services via public ports without an explicit need; prefer private networking tools.

## 6. Fixed delivery workflow (every task)

1. Restate requirements and acceptance criteria; ask one question at a time if unclear, always with a recommended answer.
2. Research per rules 1–2; explain the plan in plain language (parts, cost, risks); get user confirmation.
3. Implement in phases; run real tests each phase; report what was tested and the result.
4. Archive each usable feature with Git (or record why not).
5. Delivery summary: what was done, how to use it, what was tested, what was NOT done / not tested, pending deploy.
6. Update the project's `STATUS.md` / `DECISIONS.md` in this KB.

## 7. Definition of Done

- [ ] Requirements and acceptance criteria met and traceable to spec or result report
- [ ] Real tests passed with evidence paths; 0 uncaught errors
- [ ] Edge cases handled and tested
- [ ] Storage keys / schema and migration documented
- [ ] Security, license and secret checks done
- [ ] Git commit / backup exists
- [ ] Project `STATUS.md` updated; pending deploy and limitations explicit
- [ ] Delivery summary written

## Speed rule (2026-12-26 user)
Small changes: test only related items, no full regression. Batch deploys. Report briefly.
