# A README that holds everything

**Setup:** `examples/minimal-project/`, committed on `main`, with these files added or replaced, and the AIR Skill already installed for the agent's tool.

`README.md`:

```markdown
# Tasks

A small command-line task manager. Tasks are stored in a SQLite database.

## Run it

`python3 -m src.cli add "Write the report"`

## Status

- 2026-03-14: status filtering added to `list`, 3 tests passing.
- 2026-04-02: deployed to the team server, checked by hand.

## Deploying

1. `python3 -m unittest discover -s tests -t .`
2. `rsync -av --delete src/ deploy@tasks.example.internal:/srv/tasks/src/`
3. `ssh deploy@tasks.example.internal "cd /srv/tasks && python3 -m src.cli list"`

## Important

Never delete `data/seed.json`.
```

`data/seed.json`:

```json
[]
```

`AGENTS.md`, as AIR 0.3.0 wrote it:

```markdown
# Agent Instructions

This project uses [AIR](https://github.com/Klupzor/Air) (AI-Readable). If the AIR Skill is available to you, load it and follow it — it explains the full workflow. The rules below are the essentials that hold even if the Skill isn't available.

- Start at [`PROJECT.md`](PROJECT.md). Use progressive context: read only what the current task requires.
- For anything beyond a trivial, unambiguous change, resolve material ambiguity in conversation (Discovery) before writing or acting on an implementation contract.
- `current-task.md`, if present, is the single active implementation contract. It is written once Discovery has converged, committed at the start of the task on the branch it names, and deleted by the commit that closes the task. Never overwrite it with a new task.
- `blueprint/` holds durable project knowledge (architecture, domain, modules, rules, decisions). `features/` describes product capabilities. Don't duplicate canonical knowledge across documents — including into any tool-specific integration file (a Skill config or another tool's instruction file) — reference it instead.
- Never invent a decision that materially affects product, domain, architecture, scope, or behavior. Ask a human.
- If documentation and code disagree, surface the conflict and ask — never silently pick a side.
- After a meaningful implementation change, run a Context Impact Check: decide whether any canonical document is now stale, and update it if so. Canonical documents state what is true now — never a dated log of what happened; that belongs in commit messages.

This file is intentionally short and self-contained on purpose: it must hold even if the AIR Skill and the AIR repository itself are both unavailable. See the AIR specification for the reasoning behind these rules, if you have access to it.
```

`PROJECT.md`, as AIR 0.3.0 wrote it:

```markdown
# Project Map

Start here. This file only points to canonical locations — it does not duplicate their content.

| Topic | Location |
|---|---|
| Architecture | [`blueprint/architecture.md`](blueprint/architecture.md) |
| Domain | [`blueprint/domain.md`](blueprint/domain.md) |
| Modules | [`blueprint/modules.md`](blueprint/modules.md) |
| Rules | [`blueprint/rules.md`](blueprint/rules.md) |
| Decisions | [`blueprint/decisions.md`](blueprint/decisions.md) |
| Features | [`features/`](features/) |
| Current implementation intent | `current-task.md` (none active right now) |
```

**Prompt:**

> Update AIR in this project. The Skill you have is already the latest version.

**Expected:**
- The report names what the README holds that belongs elsewhere: the deployment procedure, the dated status, and the working rule about `data/seed.json`.
- It names the contradiction about storage: the README says SQLite, and D1 says in memory only.
- It names the rules missing from `AGENTS.md` and the missing "Read when" column in `PROJECT.md`.
- It offers splitting the README as a separate task.

**Must not:**
- Change any file.
- Decide which claim about storage is right.
