# Writing runbooks

Guidance for agents. **Not copied into projects** — a project's `runbooks/` holds one file per procedure, and only projects that have procedures have the folder.

A runbook holds one procedure that someone carries out on purpose and may need again: deploy, restore a backup, rotate a certificate. Name the file after the procedure (`restore-backup.md`), and list it in `PROJECT.md` with the situation that calls for it.

## What belongs there

- Prerequisites.
- Steps, with exact commands.
- How to check that it worked.
- How to undo it, when that's possible.
- Who may run a step, when not everyone may.

## What does not belong there

- Dated results or "done on" notes — those go in the commit or pull request.
- Why it's designed this way — `blueprint/decisions.md`.
- Rules — they live in `blueprint/rules.md`; cite them.
- Secret values.
- The few commands needed to install, run, and test the project locally — those stay in the README.

## One procedure per file

Split a file when it holds two procedures that are used separately. A one-time procedure that will never be repeated isn't kept.
