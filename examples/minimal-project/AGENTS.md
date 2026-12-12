# Agent Instructions

This project uses [AIR](https://github.com/Klupzor/Air) (AI-Readable). If the AIR Skill is available to you, load it and follow it — it explains the full workflow. The rules below are the essentials that hold even if the Skill isn't available.

- Start at [`PROJECT.md`](PROJECT.md), opened on its own. Use progressive context: then open only the files whose "Read when" matches the task, never all of them at once, and in a long document, go by its headings.
- If `blueprint/rules.md` has working rules, read them before changing anything, however small.
- Write files and code in English, whatever language the conversation is in.
- For anything beyond a trivial, unambiguous change, resolve material ambiguity in conversation (Discovery) before writing or acting on an implementation contract.
- `current-task.md`, if present, is the single active implementation contract. It is written once Discovery has converged, committed at the start of the task on the branch it names, and deleted by the commit that closes the task. Never overwrite it with a new task.
- `blueprint/` holds durable project knowledge (architecture, domain, modules, rules, decisions). `features/` describes product capabilities. `runbooks/`, if present, holds operational procedures, one per file. The README is for people: knowledge, procedures, status, and history don't go there. Don't duplicate canonical knowledge across documents — including into any tool-specific integration file (a Skill config or another tool's instruction file) — reference it instead.
- Never invent a decision that materially affects product, domain, architecture, scope, or behavior. Ask a human.
- If documentation and code disagree, surface the conflict and ask — never silently pick a side.
- After a meaningful implementation change, run a Context Impact Check: decide whether any canonical document is now stale, and update it if so. Documents and their rows in `PROJECT.md` change in the same commit as the code; removing something removes its document, its row, and its mentions. Canonical documents state what is true now — never a dated log of what happened; that belongs in commit messages.

This file is intentionally short and self-contained on purpose: it must hold even if the AIR Skill and the AIR repository itself are both unavailable. See the AIR specification for the reasoning behind these rules, if you have access to it.
