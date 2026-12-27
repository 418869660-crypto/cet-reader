# Skills

Reusable, project-agnostic playbooks (agent skills) shared across projects in this knowledge base.

## What belongs here

- Repeatable procedures that apply to more than one project: testing recipes, release checklists, parsing/migration workflows, UI review checklists.
- Short, actionable instructions an agent can execute directly.
- Each skill lives in `skills/<skill-name>/SKILL.md` with YAML frontmatter (`name`, `description`) followed by the procedure.

## What does not belong here

- Project-specific facts (belong in `projects/<slug>/`).
- Global mandatory rules (belong in `rules/global-rules.md`).
- Secrets, credentials, personal data, raw logs.

## Index

| Skill | Purpose | Location |
|---|---|---|
| Vibe Coding workflow (external) | Research → plan → phased build → real test → archive | `D:\TraeSkills\vibe-coding\SKILL.md`; distilled into `../rules/global-rules.md` |

No KB-local skills yet. Use `_template/SKILL.md` to add one.

## Adding a skill

1. Copy `_template/SKILL.md` to `skills/<kebab-case-name>/SKILL.md`.
2. Fill frontmatter `name` (same as folder) and `description` (when to use it).
3. Write the procedure with concrete steps, commands/paths, and verification criteria.
4. Add a row to the Index table above and to the Skills table in the root `README.md`.

## Maintenance

- Update a skill when the workflow or lessons change; keep it concise and executable.
- Skills must not contradict `rules/global-rules.md`; if a skill needs an exception, state it explicitly and record the decision in the affected project.
- Remove or mark `superseded` skills instead of leaving stale duplicates.
