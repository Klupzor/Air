# Context Impact

How to keep a project's canonical documents — the Blueprint, `features/`, `runbooks/`, `PROJECT.md`, `AGENTS.md` — accurate as the code changes, without letting them grow into logs or duplicates. Run it after implementing and testing (Implementation step 3), and apply its writing rules any time you edit a canonical document or the README (which isn't canonical). Every question here is the same one: *has this change made a canonical document wrong or incomplete?*

## Where knowledge goes

| Home | Holds |
|---|---|
| `blueprint/architecture.md` | System structure and how its parts communicate |
| `blueprint/domain.md` | Vocabulary, entities, domain facts |
| `blueprint/modules.md` | Which module owns what |
| `blueprint/rules.md` | Business rules and working rules |
| `blueprint/decisions.md` | Decisions that still constrain work, and why |
| `features/` | What the product does, one capability per file |
| `runbooks/` | Operational procedures, one per file |
| `README.md` | For people: what the project is, how to get started, links |
| Commit message or pull request | What happened: history, results of tests and deployments |

Asked to document something, put it in its home, even if the README already has similar content, and say where it went. If the owner asks for the README by name, propose the home plus a link from the README. If the README already holds knowledge that belongs elsewhere, report it; don't move it as a side effect.

**The README is never the canonical home of a category.** It says what the project is, how to get started, and where the rest lives. A one-line summary with a link is fine; a category's content, a procedure, project status, or history is not.

## Durable truth

**A change does not become durable project knowledge merely because it is user-visible or technically observable.** Durable means "a future reader needs to know this to reason correctly about the project," not "this happened."

**Canonical documents describe what is true now — never what happened.** No dated entries, no "applied so far," "previously," "no longer," or "since <date>" narration, no tombstones for resolved questions or superseded decisions. When something changes, rewrite the affected statement so it is simply true; when something stops mattering, remove it. The event itself — when it happened, what was tried, why — goes in the commit message. This covers the README and runbooks too: the result of a test or a deployment goes in the commit or pull request. Operational events (deployed, applied, connected, migrated) are not durable knowledge; record only a resulting fact, and only if it changes how future work must be done.

**Features describe capability, not interface.** Before touching `features/`, ask: *would a user describe what the product does differently after this change?* If not — a new optional parameter, flag, CLI syntax, endpoint shape, internal option — leave `features/` alone. The canonical example lives in [`../templates/features/README.md`](../templates/features/README.md).

## Case A / B / C

**Case A — No durable change.** Every canonical document is still accurate. Update nothing.

> Example: `TaskStore.list()` now uses a dict internally. Behavior and documented rules are unchanged.

**Case B — Durable truth changed safely.** An established fact changed, as already agreed in Discovery or by the task itself. Update the affected document in the same change set as the code, so the owner reviews both together — no separate approval conversation, but never an invisible edit either.

> Example: the task changed the default status of new tasks; update that rule in `blueprint/rules.md`.

**Case C — Architectural or domain change.** Architecture, ownership, or another standing decision changed. Identify the affected documents, propose the specific change, get the owner's approval, and only then apply it.

> Example: payment validation moved to another module — propose the `blueprint/modules.md` update rather than committing it unilaterally.

B versus C is judgment: anything that would surprise the owner if it landed without warning is C. When unsure between A and B, prefer A.

## Keeping documents in step with the code

This applies to features, runbooks, and anything else a canonical file describes, in the same commit as the code:

| In the code | The document | Its row in `PROJECT.md` |
|---|---|---|
| Added | Create it | Add it |
| Behavior changed | Update it | Only if the situation that calls for it changed |
| Removed | Delete it, or cut that part if it also covers something that stays; and remove what other documents say about it: rules, modules, architecture, runbooks, links | Delete it, or match what's left |
| Renamed or split | Rename or split it, and fix links to it | Match it |
| Internal change, same behavior | Nothing | Nothing |

Then check, with two searches: every canonical file has a row and every row points to a file that exists (the `current-task.md` row aside); and no document still mentions a name the change removed or renamed. Leave no tombstones. Removing what the task agreed to remove is Case B; if it also changes the architecture or another standing decision, that part is Case C.

## Dependency checking

Changing one concept can make other documents stale. Ask:

> What durable concept changed, and which canonical documents describe or depend on that concept?

Answer by reasoning, not by consulting a map — AIR deliberately keeps no dependency registry. Scale the check to the change: a local change needs a glance at the file you touched; a business rule change needs the related domain, rule, and feature documents; an architectural or ownership change needs a broader review of the Blueprint.

## Writing rules

- **One home per fact.** Before stating anything, search for where it already lives. If it has a home, reference it; if you find the same fact in two places, collapse it to one.
- **One index.** `PROJECT.md` lists every canonical file — Blueprint, features, runbooks, or an existing document that holds a category — with "Read when": the situation that makes the file useful, in a few words, not a summary of its content. Whoever adds, renames, splits, or deletes a canonical file changes its row in the same commit. A file that isn't listed is a file nobody opens.
- **Headings are the index inside a file.** One topic per section, under a heading that says what it holds and makes sense without the sections around it. Keep the ID where one is cited.
- **Files and code are in English:** file names, documents, `current-task.md`, identifiers, and comments. Exceptions: text the product shows its users, and exact quotes. Talk to people in their own language. In a project already written in another language, don't translate as a side effect: ask the owner whether new files switch to English.
- **Facts owned by another repository** are referenced, not restated — a service's deployment status belongs to that service's repository.
- **Never describe another document's contents or structure** ("X says…", "this is stated identically in Y"). Such claims rot silently. Quote only text you have just read, verbatim.
- **Don't reword accurate text.** A rewritten sentence that means the same thing is churn, not an update.
- **Size is a signal.** A Blueprint file or the README growing past roughly 200 lines is likely becoming a dumping ground — propose a prune or split to the owner, as you would a Case C change. This is a smell, not a limit. For a runbook, the signal is two procedures in one file, not its length.

## Conflicts

A conflict is a canonical document and the code disagreeing. You'll usually notice one while inspecting code or during this check.

- **Non-blocking** — unrelated to the decision at hand. Report it briefly and leave both sides alone; no drive-by fixes.
- **Blocking** — it stands in the way of a decision this task needs. Surface it and ask the owner which side becomes canonical:

```text
CONTEXT CONFLICT

Documentation says:
Module A owns payment validation.

Code currently does:
Module B owns payment validation.

This affects the requested consolidation because consolidation requires choosing one ownership model.

Which behavior should become canonical?
```

Never silently choose between documented truth and implementation.
