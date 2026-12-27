# SDD — <Project / Feature Name>

> Spec-Driven Development template. Copy to `specs/<slug>.md` or the project folder before non-trivial work. Fill every section; write `N/A — <reason>` when a section does not apply. Requirements must have testable acceptance criteria. Update the spec whenever scope changes and link it from the project's `STATUS.md`.

## 0. Metadata

| Field | Value |
|---|---|
| Spec ID | SDD-<NNN> |
| Project | `<project-slug>` |
| Version | v0.1 (draft / approved / implemented) |
| Date | YYYY-MM-DD |
| Owner (user) | |
| Implementer | AI agent |
| Related decisions | `projects/<slug>/DECISIONS.md` D-XXX |
| Deliverable path | |
| Status | draft / approved / in progress / delivered / superseded |

## 1. Background and problem

- What exists today (baseline version, file path, current behavior).
- What is broken, missing or requested.
- Why it matters to the user.

## 2. Goals and non-goals

### Goals
- G-1:
- G-2:

### Non-goals (explicitly out of scope)
- NG-1:

## 3. Users and scenarios

| Scenario | User action | Expected outcome |
|---|---|---|
| S-1 | | |

## 4. Functional requirements

| ID | Requirement | Acceptance criteria (observable, testable) | Phase |
|---|---|---|---|
| FR-1 | | | P1 |
| FR-2 | | | P1 |

## 5. Non-functional requirements

- Compatibility (browsers, devices, viewport widths):
- Performance (gesture smoothness, load size, render limits):
- Offline / network dependency:
- Accessibility (keyboard, ARIA, reduced motion, contrast):
- Localization / UI language:
- Data persistence and migration:

## 6. Constraints and dependencies

| Item | Version | License | Why used / impact |
|---|---|---|---|
| (existing library / CDN) | | | |
| (new library, if any) | | | size, license, user approval required |

- Project form constraint: single-file HTML, inline CSS/JS, no React, no build step (or state the approved exception).
- Data location constraint (keep large data on D drive; temp artifacts outside deliverable folder).
- Preserve existing features: list regression-critical behaviors.

## 7. Technical design

### 7.1 Architecture / components
- Part 1 — responsibility, inputs, outputs.
- Part 2 — ...

### 7.2 Data model and storage map

| Data | Location (localStorage / IndexedDB / file) | Key / field | Schema / limits |
|---|---|---|---|
| | | | |

- Migration / backward compatibility with old saved data and backups:

### 7.3 Key algorithms / flows
- Flow A (steps):
- Flow B (steps):

### 7.4 Error handling and edge cases

| Case | Expected behavior |
|---|---|
| Invalid input | |
| Oversized file | |
| Corrupted / duplicate stored data | |
| Unsupported format | |

## 8. UI / UX and visual design

- Layout and responsive rules (breakpoints, overflow check):
- Design tokens (light / dark):
- Typography:
- Motion and `prefers-reduced-motion`:
- Interaction details (hover, focus ring, touch targets):
- Accessibility (ARIA, keyboard navigation):

## 9. Security, privacy, compliance

- Secrets handling:
- User data: local vs server, backup sensitivity:
- Untrusted input handling (escaping, size caps):
- Third-party licenses and code-copy policy:
- Hosting / deployment risk and cost:

## 10. Test plan

- Environment (browser, driver, server, device emulation):
- Fixtures (name, content, size):
- Test matrix (ID, area, steps, assertion):

| Test ID | Area | Steps / input | Expected assertion |
|---|---|---|---|
| T-01 | | | |

- Evidence to produce: test script, results JSON, screenshots directory.
- Pass criteria: all checks pass, 0 uncaught page errors, no horizontal overflow where required.
- Real-user rules: seed state through real storage; click real buttons; no fake controls.
- Explicitly untested paths:

## 11. Delivery phases

| Phase | Scope | Test gate | Git commit / backup | Exit criteria |
|---|---|---|---|---|
| P1 | | | | |
| P2 | | | | |

## 12. Risks and open questions

| Risk / question | Impact | Mitigation / recommendation | Status |
|---|---|---|---|
| | | | open / resolved |

## 13. Rollout, deployment and rollback

- Deploy target:
- Pre-deploy checks:
- Rollback method (backup file / previous version):
- Post-deploy verification:
- Deployment status: not deployed / deployed YYYY-MM-DD (record explicitly)

## 14. Change log

| Date | Version | Change | Author |
|---|---|---|---|
| | v0.1 | Initial draft | |

## 15. Definition of Done

- [ ] All FR acceptance criteria verified by real tests
- [ ] Non-goals respected (nothing extra added)
- [ ] Edge cases tested
- [ ] Storage keys / migration documented
- [ ] Security and license checks complete
- [ ] Git commit / backup created
- [ ] `STATUS.md` and `DECISIONS.md` updated
- [ ] Pending deploy / untested items stated in delivery summary
