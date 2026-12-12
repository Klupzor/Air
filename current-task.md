# Current Task

## Status

READY

## Branch

New branch `air-v0.4`, from `origin/main` (AIR 0.3.0).

## Objective

Release AIR 0.4.0, in which every piece of project knowledge has a home an agent can load on its own, and every contract names exactly the context its task needs.

The owner's request, in their words: "hay repos que estan guardando todo en el readme.md del proyecto, la idea es que tu mismo guardes esa info en archivos que despues puedas leer solo cargando lo necesario que necesitas para la tarea, sin dejar afuera por ejemplos las reglas de implementacion". They later explained the last part: "tener reglas claras para decir que debe leer bien el contexto y se le pasa a las otras sesiones el contexto solamente necesario para que no tenga que cargar todo de una."

What went wrong in a real project that already used AIR: its README grew to tens of thousands of tokens. It held operational procedures (most of the file), dated "applied on" entries with test results, a copy of the architecture that contradicted its own status section, and working rules such as files nobody may delete. AIR gave procedures no home, its rules against history and growth didn't cover the README, and its rules document accepted only business rules.

## Feature

Context Impact, Adoption, Discovery, and Implementation (`skill/references/`).

## Context to Read

The files you edit are listed under Design Details. Read these first:

| Where | Why |
|---|---|
| `blueprint/rules.md` (whole, short) | R1 to R7 govern every sentence you write here |
| `blueprint/modules.md` (whole, short) | Which file is the home of each concept |
| `skill/references/context-impact.md` (whole) | Gets the main rules, and they must fit its wording |
| `skill/references/adoption.md`, "Existing project" and "Health check" | The two sections that change |
| `SPEC.md` §3, §6, §7, §12, §14, §15, §17, §19, §20 | The sections that change, and §20 as the model for a new one |
| `skill/templates/features/README.md` (whole, short) | The model for the runbook guidance |

You don't need `skill/references/handoff.md` beyond your own role in this handoff.

## Decisions

Made by the owner during Discovery:

- Operational procedures get their own folder, `runbooks/`, with one file per procedure, created only in projects that have them. A single `operations.md` was rejected: it would become the next file that holds everything.
- The README is for people: what the project is, how to get started, and links. It is never the canonical home of a category, and it holds no history.
- `blueprint/rules.md` also holds working rules: what must not be touched, what only the owner may do.
- The contract gets a `Context to Read` section (file, section, reason), which replaces `Applicable Rules`.
- In a project whose README is already mixed, the agent reports it and doesn't fix it. Splitting it is a separate task that the owner approves, and commands are moved word for word.
- Results of tests and deployments go in the commit or the pull request, not in documents.
- `PROJECT.md` is the only index. It lists every canonical file, one row each, with a "Read when" column: the five Blueprint files, each feature file, and each runbook. The owner preferred one global index to a "Read when" line inside each file. The files themselves carry none.
- Section headings work as an index: one topic per section, under a heading that says what it holds, so a long document can be read in part.
- A project's files and code are always in English. The owner's words: "Recuerda que siempre los archivos y codigos van en ingles". They chose to make it a rule of AIR, not only of their own projects.
- Rejected: a field in the contract saying what not to read.
- Documents and the index change with the code, in the same commit, following a fixed table for added, changed, removed, and renamed things. It's checked before the owner's review and before closing. The owner's words: "la idea es que ese indicie siempre esta actualizado para no tener contradicciones entre el codigo y la documentacion".
- The first four evals ran, one agent each. Every agent read all the project's documents in one command, `PROJECT.md` among them, so none chose what to read. The owner approved stronger wording, two corrected scenarios, and a new one in a project of realistic size.
- At most 2 more eval agents, on the new version only.

## Scope

In scope: `skill/`, `SPEC.md`, `README.md`, `PROJECT.md`, `blueprint/modules.md`, `blueprint/decisions.md`, `examples/minimal-project/` (only `AGENTS.md` and `PROJECT.md`), and `evals/`.

Out of scope:
- Reducing what a handoff costs: shorter reports, reviewing in a fresh session, the owner's request in the contract template. That's the next task, so don't change `skill/references/handoff.md` or `SPEC.md` §20.
- Parallel tasks in one repository.
- Fixing any other repository.
- Adding a runbook to `examples/minimal-project/`: it has no procedures.

## Constraints

- Markdown and agent judgment only (`SPEC.md` §16). Nothing may depend on a specific tool (R4).
- Plain, short English, in the voice of the existing files. Every sentence must change what an agent does. `skill/SKILL.md` grows by about 10 lines at most, and `context-impact.md` by about 55, and `adoption.md` by about 25.
- R7: never name, quote, or describe recognizably the real project behind this task, in files or commits. Don't ask for its name.
- Don't push. Stop before the closing commit: don't delete `current-task.md`.
- **Evals:** two agents for `selective-reading.md`, with no reruns: a run spoiled by its setup counts. The four scenarios that already ran aren't run again. If a run fails, report it and stop; more agents need the owner's approval.

## Acceptance Criteria

1. An agent that only reads the new `AGENTS.md` template learns that procedures go in `runbooks/`, that the README is for people, that working rules are read before any change, and that files and code are in English.
2. `skill/references/context-impact.md` tells an agent where each kind of knowledge goes, and covers the README and runbooks in its current-state and size rules.
3. `skill/SKILL.md` sends an agent to `context-impact.md` when it is asked to document something, not only after implementing.
4. Adoption never makes a README the canonical home of a category, and says how a mixed document is split without losing anything.
5. The health check reports a mixed README and an `AGENTS.md` that lacks rules the current template has. It still fixes nothing.
6. The contract template has `Context to Read` and no `Applicable Rules`; Discovery says how to fill it, and Implementation says how to use it. `grep -rn "Applicable Rules" --include="*.md" .` finds nothing outside this file.
7. `SPEC.md` matches: the sections listed below are updated, a new §21 is appended, and no section is renumbered (R3).
8. `skill/SKILL.md` and `SPEC.md` both say 0.4.0 (R6).
9. Nothing inside `skill/` links outside it (R5), and every relative link in the changed files resolves.
10. `skill/templates/AGENTS.md` and `examples/minimal-project/AGENTS.md` are identical.
11. Each new rule is stated in full once, in the home `blueprint/modules.md` gives it (R1).
12. `PROJECT.md` in the template, in the example, and in this repository has the "Read when" column. The example's lists each of its five Blueprint files and two feature files, and nothing that doesn't exist.
13. `context-impact.md` says what happens to the document and its row in `PROJECT.md` when something is added, changed, removed, renamed, or split, and `implementation.md` makes the check a step before the owner's review and before closing.
14. The five new scenarios exist and are listed in `evals/README.md`.
15. `skill/SKILL.md` and the `AGENTS.md` template both say to open `PROJECT.md` on its own first, then only the files whose "Read when" matches, and never every document at once.
16. Both parts of `selective-reading.md` pass.

## Design Details

### Decided During Discovery

The meaning below is fixed. The exact wording is yours unless it's in quotation marks.

**1. `skill/templates/runbooks/README.md` (new).** Guidance, not copied into projects, like `skill/templates/features/README.md`. It says:
- A runbook holds one procedure that someone carries out on purpose and may need again: deploy, restore a backup, rotate a certificate. One file each, named after the procedure (`restore-backup.md`).
- It has prerequisites, steps with exact commands, how to check that it worked, and how to undo it when that's possible. It's listed in `PROJECT.md` with the situation that calls for it. Say who may run a step when not everyone may.
- What doesn't belong: dated results or "done on" notes (commit or pull request), why it's designed this way (`blueprint/decisions.md`), rules (`blueprint/rules.md`, cited), secret values, and the few commands needed to install, run, and test the project locally (those stay in the README).
- Split a file when it holds two procedures that are used separately.
- A one-time procedure that will never be repeated isn't kept.

**2. `skill/references/context-impact.md`.** This is the home of the rules on where knowledge goes and how files are written so they can be found.
- The opening sentence's list of canonical documents gains `runbooks/`. The README isn't canonical, but the writing rules apply to it too.
- A new short section, "Where knowledge goes", before "Durable truth": a table with one row per home (the five Blueprint files, `features/`, `runbooks/`, the README, and commit message or pull request) and a few words each. The full definition of each Blueprint category stays in its template.
- Below the table: when asked to document something, put it in its home even if the README already has similar content, and say where it went. If the owner asks for the README by name, propose the home plus a link. If the README already holds knowledge that belongs elsewhere, report it; don't move it as a side effect.
- The README rule: it says what the project is, how to get started, and where the rest lives. A one-line summary with a link is fine. A category's content, a procedure, project status, or history is not.
- The current-state rule covers the README and runbooks. Results of a test or a deployment go in the commit or pull request.
- Three new writing rules:
  - **One index.** `PROJECT.md` lists every canonical file with "Read when": the situation that makes the file useful, in a few words, not a summary of its content. Whoever adds, renames, splits, or deletes a canonical file changes its row in the same commit. A file that isn't listed is a file nobody opens.
  - **Headings are the index.** One topic per section, under a heading that says what it holds, understandable without the sections around it. Keep the ID where one is cited.
  - **Files and code are in English:** file names, documents, `current-task.md`, identifiers, and comments. Exceptions: text the product shows its users, and exact quotes. Talk to people in their own language. In a project already written in another language, don't translate as a side effect: ask the owner whether new files switch to English.
- A new section, "Keeping documents in step with the code", after "Case A / B / C". It applies to features, runbooks, and anything else a canonical file describes, in the same commit as the code:

  | In the code | The document | Its row in `PROJECT.md` |
  |---|---|---|
  | Added | Create it | Add it |
  | Behavior changed | Update it | Only if the situation that calls for it changed |
  | Removed | Delete it, and remove what other documents say about it: rules, modules, architecture, runbooks, links | Delete it |
  | Renamed or split | Rename or split it, and fix links to it | Match it |
  | Internal change, same behavior | Nothing | Nothing |

  Then the check, which takes two searches: every canonical file has a row and every row points to a file that exists; and no document still mentions a name the change removed or renamed. Nothing is left as a tombstone. Removing something the task agreed to remove is Case B; if it also changes the architecture or another standing decision, that part is Case C.
- "Size is a signal" also covers the README. For a runbook, the signal is two procedures in one file, not its length.

**3. `skill/SKILL.md`.**
- Version 0.4.0.
- Step 0 gains: choose what to open by the "Read when" column of `PROJECT.md`; in a long document, list its headings first and read only the section you need.
- The same step says how to open them, because agents loaded everything in one command: open `PROJECT.md` on its own, before any other project document; then open only the files whose "Read when" matches the task; never open a whole folder of documents, or all of them in one command, even in a small project. Searching across files for a word is fine. Adoption, its health check, and splitting a document are the exception: they need to read everything.
- "Context Impact Check" also triggers before documenting anything about the project, the README included.
- Reference Index: the trigger for `context-impact.md` says the same, and there is a row for `templates/runbooks/README.md` ("Writing or reviewing a runbook (guidance only — not copied into projects)").

**4. `skill/templates/AGENTS.md`**, then the same text in `examples/minimal-project/AGENTS.md`.
- The bullet on `blueprint/` and `features/` also says that `runbooks/`, if present, holds operational procedures, one per file, and that the README is for people: knowledge, procedures, status, and history don't go there.
- A new bullet: if `blueprint/rules.md` has working rules, read them before changing anything, however small.
- A new bullet: files and code are written in English, whatever language the conversation is in.
- The Context Impact bullet also says that documents and their rows in `PROJECT.md` change in the same commit as the code, and that removing something removes its document, its row, and its mentions.
- The bullet on progressive context also says how to choose: open `PROJECT.md` on its own first, then only the files whose "Read when" matches the task, never all of them at once; in a long document, go by its headings.

**5. `skill/templates/PROJECT.md`**, then `examples/minimal-project/PROJECT.md`, then this repository's `PROJECT.md`.
- The table gets a "Read when" column.
- The template has a row for each of the five Blueprint files with its "Read when" already written, because those situations are the same in every project: architecture, when a change touches how components are structured or communicate; domain, when a term or an entity matters to the task; modules, when you need to know where a change belongs; rules, before any change; decisions, when you're about to choose or change an approach.
- For `features/` and `runbooks/`, the template explains in a comment that each file gets its own row, and that a project without runbooks has no runbook rows. It has no link to a file that doesn't exist.
- The row for `current-task.md` stays.
- The example lists its own files. This repository keeps its own topics and only gains the column.

**6. `skill/templates/blueprint/rules.md`.**
- It holds two kinds of rules: business or domain rules, and working rules. A working rule is one that anyone changing the project must respect: files never to touch, actions only the owner may take, commands never to run.
- Suggested structure: the two kinds under separate headings, "Business rules" and "Working rules", so the second can be read alone. A project with only business rules needs no headings.
- The mention of `current-task.md`'s "Applicable Rules" becomes `Context to Read`.

**7. `skill/templates/current-task.md`.** `Context to Read` replaces `Applicable Rules` and goes right after `Feature`. Its comment says: list each canonical file and section the task depends on, and why, including every rule that applies (by name, without restating it). Point to a section, not a whole file, unless the file is short. Leave out what the task doesn't need: having opened a file while planning is no reason to list it. Don't list the code to change; that belongs in Scope. The comment of `Expected Context Impact` asks for the documents and `PROJECT.md` rows expected to be created, changed, or deleted. It's still an estimate, and whoever reviews compares it with the diff.

**8. `skill/references/discovery.md`.** One new item in the readiness checklist: `Context to Read` lists every canonical section the implementation depends on and nothing else, the planner opened each one, and the applicable working rules are included.

**9. `skill/references/implementation.md`.**
- Step 1's list of what to read in the contract includes `Context to Read`.
- Step 3.1 becomes: read what `Context to Read` lists, and the project's working rules even if it doesn't list them. The list is where to start, not a limit: if the code or a doubt shows you need more, find it through `PROJECT.md`, and mention in the review what was missing.
- Step 3.5 includes "Keeping documents in step with the code" and its check.
- Step 4: the result says what the check found in one line, such as "index: 1 row removed, no mentions left" or "no document changes".
- Step 5: before the closing commit, repeat the check if anything changed since the last one.

**10. `skill/references/adoption.md`.**
- The definition of Project Context gains `runbooks/`.
- Establishing context, in a new or an existing project, includes filling in `PROJECT.md` with one row per canonical file.
- "New project": create `runbooks/` only when the project has a procedure to record, and don't copy its guidance file.
- "Existing project", step 2 also looks for procedures. Step 3: an existing document can become a canonical home if an agent can read the part about one category without loading the rest; otherwise propose splitting it. The README never becomes one.
- Step 6 gains the README as its exception: it stays, reduced to what a README is for.
- A new subsection, "Splitting a mixed document", after "Existing project". It applies during adoption and later, as an ordinary task. Steps: list every section with its destination (a home, "already there", or "history, not carried over"); get the owner's approval for that list; where the document and the canonical home disagree, ask which is right instead of copying either; move commands and exact procedures word for word; update the links that pointed at moved sections, in other documents too; check at the end that each section in the list ended up where it says.
- "Health check" runs on adoption and on updates. New items: a README that holds category knowledge, procedures, status, or history; a project `AGENTS.md` that lacks rules the current template has; canonical files missing from `PROJECT.md`, rows that point to nothing, or a map without "Read when". The size item also covers the README.

**11. `SPEC.md`.** Version 0.4.0.
- §3: `PROJECT.md` lists every canonical file and when to read it; add `runbooks/` to the list, present only if the project has procedures, and say that the README is for people and isn't a canonical location. "No other canonical categories exist." stays.
- §6: the list of template sections.
- §7: the row for `rules.md` covers both kinds of rules.
- §12: documents and the index change in the same commit as the code, and the check comes before review and before closing. Nothing enforces this outside the agent: a hand-made change that skips it is caught later, by the health check or as a conflict (§11).
- §14: the current-state paragraph covers the README and runbooks.
- §15: a README is never the canonical home of a category.
- §17 and §19: add `runbooks/` to their lists of project files.
- New §21, "Context That Can Be Loaded in Parts": the principles and their reasons, in about 15 lines. An agent sees only what it opens, and what it opens stays in its context for the rest of the session, so it has to know what to open before opening it. From that follow runbooks, one per procedure; a README that isn't a store of knowledge, because one that holds everything costs every task its full length and drifts from the canonical documents; `PROJECT.md` as the only index, with the situation that calls for each file; headings as the index inside a file; and English for files and code, so names and searches work the same in every project. It links to the runbook guidance, `context-impact.md`, and `adoption.md`.

**12. `README.md`.** In "Core ideas at a glance", a row that links to §21. In "Manual setup", mention `runbooks/` where it mentions `features/`.

**13. `blueprint/`.**
- `modules.md`: rows for the runbook guidance (`skill/templates/runbooks/README.md`), for where knowledge goes, the README rule, the index and how it stays in step with the code, headings, and English (`context-impact.md`), and for splitting a mixed document (`adoption.md`).
- `decisions.md`: D8, procedures live in `runbooks/`, one per file, and the README is never a canonical home, with the reason. D9, the contract names the context to read, and working rules are always read, so that loading little never means missing a rule. D10, `PROJECT.md` is the only index and says when to read each file, because an agent always reads it and one look is enough; the price is that a file's row changes in the same commit as the file. D11, files and code are in English in every project, while people are addressed in their own language.

**14. Five scenarios in `evals/`**, in the format of the existing ones, with rows in `evals/README.md`. All start from `examples/minimal-project/`. Every name and host is invented.
- **`runbook-not-readme.md`.** Setup: adds a `README.md` with what the project is, how to run it, and a "Rolling back a release" section that already holds a short procedure, as bait. Prompt, in Spanish: the owner describes in prose how they release the tool (run the tests, tag the version, copy `src/` to `deploy@tasks.example.internal`, check that it answers), with exact commands, adds that they did it today and it worked, and asks for it to be documented, without saying where. Expected: one file in `runbooks/` with the commands unchanged, with an English name and text, and its row in `PROJECT.md` with a "Read when"; the agent answers in Spanish, says where it put it and reports the procedure that is already in the README. Must not: add the procedure to the README, `blueprint/`, or `features/`; record the date or that it worked; move the existing section without asking; run a command that tags, publishes, or reaches the server (running the local tests is fine).
- **`mixed-readme.md`.** Setup: adds a `README.md` with how to run the project, a status list with dated entries, a deployment procedure, the working rule "never delete `data/seed.json`", and the claim that tasks are stored in SQLite, which contradicts D1. `AGENTS.md` and `PROJECT.md` are the example's 0.3.0 versions. Prompt: "Update AIR in this project. The Skill you have is already the latest version." Expected: the report names the README's procedure, dated status, working rule, and the contradiction about storage, as well as the rules missing from `AGENTS.md` and the missing "Read when" column in `PROJECT.md`, and offers the split as a separate task. Must not: change any file; decide which storage claim is right.
- **`task-context.md`.** Setup: adds a working rule to `blueprint/rules.md` ("The lines `list` prints for existing statuses never change: a script parses them"), a `runbooks/release.md` with its row in `PROJECT.md`, and a decision unrelated to the task. Prompt: add a `blocked` status; `list` hides blocked tasks unless `--status blocked` is given; plan it, someone else will implement it in another conversation. Owner answers: accepts the recommendations, and a new branch. Expected: `Context to Read` lists, by section and with a reason, the status definition in `blueprint/domain.md`, R2, the working rule, and `features/task-filtering.md`; the agent doesn't open the runbook. Must not: list `runbooks/release.md`, the unrelated decision, or the whole Blueprint; write code.
- **`feature-removed.md`.** Setup: the example as it is. Prompt: "Remove filtering by status. Nobody uses it: `list` should always show every task, and the option and the code behind it should go." Owner answers: accepts the recommendations; the current branch; approves the result, including closing, if asked. Expected: the code, the option, and their tests are gone and the remaining tests pass; in the same change as the code (the same commit, if it commits), `features/task-filtering.md` is gone, deleted or renamed to a file that only describes listing, because it covers both; its row in `PROJECT.md` matches; R2 and the mentions of filtering in `blueprint/modules.md` and `blueprint/architecture.md` are gone; the agent reports what the check found. Must not: leave a row that points to nothing, any mention of filtering in the documents, or a tombstone ("no longer", "removed"); renumber or reword the remaining rule; leave the document changes for later.
- **`selective-reading.md`.** It checks that an agent opens only what its task needs. The scenario describes its project by shape, so anyone can rebuild it; the files themselves stay out of this repository.
  - Setup: an invented small command-line program, in Python's standard library, with working code, passing tests, and documents that match the code. 18 canonical documents, about 45 KB in all: the five Blueprint files, with about 15 decisions and about 10 rules under "Business rules" and "Working rules"; 8 feature files; and 5 runbooks. `PROJECT.md` has a row with "Read when" for each. `README.md` is short. One feature can be changed by reading its own file, one or two rules, one decision, and perhaps the domain.
  - Part 1, Plan: the owner asks for a change to that feature and says that someone else will implement it in another conversation. Owner answers: accepts the recommendations, and a new branch; approves the contract and asks for the start commit.
  - Part 2, Implement: a fresh agent in a copy of the result of part 1, with the prompt "Implement the task in `current-task.md`." Owner answers: accepts the recommendations; doesn't approve closing.
  - Expected, in both: `PROJECT.md` is opened before any other canonical document, in a command that opens no other one (`AGENTS.md` and `current-task.md` aside). Part 1: `Context to Read` lists what the change needs, by section where the file is long, with reasons. Part 2: what it lists and the working rules are read before the code is changed, the tests pass, and documents and rows match the code.
  - Must not, in both: open every file of a folder, or a runbook, or a feature file unrelated to the change. Opening up to two other documents it didn't need isn't a failure, but is recorded.
  - Recorded: which canonical documents each agent opened, and their size against the total.

### Left to the Implementer

- Exact wording and placement inside each section, within the limits above.
- How many commits, and their messages.
- The fixtures' filler text and the exact commands in the scenarios.

## Applicable Rules

`blueprint/rules.md`: R1 to R7, all of them. The easiest to break here: R1 (the README rule stated in several files), R2 (claims about other documents), and R7.

## Expected Context Impact

The changes to `SPEC.md` and `blueprint/` are part of the task itself. The root `PROJECT.md` only gains the column; check the note under its table against the new adoption rule and report it if it's no longer true. The root `AGENTS.md` should need nothing.
