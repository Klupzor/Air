# Current Task

## Status

READY

## Branch

New branch `air-v0.3`, from `main`.

## Objective

Add an optional Handoff to AIR, so one session can plan a task and another can implement it without seeing the Discovery conversation. Ship it as version 0.3.0, with only the text that changes what an agent does.

## Feature

AIR's task workflow: Discovery and Implementation (`SPEC.md` §4–§6, `skill/references/`).

## Decisions

- Handoff is an optional step between Discovery and Implementation, not a new phase. A single session doing everything stays fully valid.
- It has its own reference, `skill/references/handoff.md`, loaded only when a task is handed off.
- Roles: the planner owns the contract and reviews the result, and writes no code. The implementer writes the code. The owner approves.
- In a Handoff the planner makes the start commit, because another working copy only sees what is in git. The implementer makes every later commit, including the closing one, and that one only after the owner approves closing. In a single session, nothing changes.
- Handoff is offered only when the task gets a new branch, inside the same question that confirms the branch. With the current branch it isn't mentioned.
- The owner sees the written contract and approves starting before the start commit of a Handoff. Agreeing to a design in conversation is not that approval.
- One active task per project remains the rule.
- This repository gets a new rule R7: files and commits never name clients or other private projects. The rule describes the category and lists no names.
- The planner and reviewer is the session with the most capable model. The implementer can run on a cheaper one, and the planner chooses its effort for each task. Named models appear only as examples (R4).
- The smaller the implementer's model, the more detailed the contract has to be.
- In a handoff, the contract and every message between sessions are in English, in any project. The owner is still addressed in their own language, and their approvals are quoted in the words and language they used.

## Scope

In scope:

- New `skill/references/handoff.md` and new `evals/handoff.md`.
- `skill/references/discovery.md`: contract checks in the readiness checklist, and the Handoff offer.
- `skill/references/implementation.md`: what differs when the task was handed off, linking to `handoff.md`.
- `skill/SKILL.md`: version, trigger, and reference index.
- `skill/templates/current-task.md`: the two comments that assign the start commit to the implementer.
- `SPEC.md`: version, a brief adjustment in §5, and a new §20 Handoff.
- `blueprint/rules.md` (R7), `blueprint/decisions.md` (D7: Handoff is optional, and who does what), `blueprint/modules.md`, and `PROJECT.md`.
- `README.md` and `evals/README.md`: one new row each.

Out of scope:

- Several active tasks at once.
- How a project's context is split across its documents, and READMEs that absorb it.
- Orchestrators, task registries, scripts, or instructions written for one specific tool.
- `AGENTS.md`, `skill/templates/AGENTS.md`, and `examples/minimal-project/`.
- Migrating projects that already use AIR.

## Constraints

- Markdown and agent judgment only (`SPEC.md` §16, decision D1).
- `handoff.md` stays within about 60 lines.
- Documents are in English.
- Don't push, open a pull request, or merge: the owner decides those separately.
- Stop before the closing commit and report to the planner.

## Acceptance Criteria

- `evals/handoff.md` contains the four scenarios under Design Details and is listed in `evals/README.md`.
- The report gives the result of every eval run before and after the change, failures included.
- After the change, each `evals/handoff.md` scenario and `evals/task-lifecycle.md` pass with fresh agents that see only `skill/` from this repository.
- `SPEC.md` and `skill/SKILL.md` both say 0.3.0.
- Every relative link in the changed files resolves, and none inside `skill/` points outside it.
- No statement left in the repository says the implementer always makes the start commit.
- The change complies with R1–R7.

## Design Details

### Decided During Discovery

**Work order: evals first.**

1. Write the scenarios in `evals/handoff.md`.
2. Run them with fresh agents against `skill/` as it is on `main` (0.2.1). One failure justifies the rule it tests. Dropping a rule requires its scenario to pass twice.
3. Write the rules. If results suggest one is unnecessary, propose dropping it to the planner with the evidence, and the owner decides. Never droppable: approval to start, the planner's start commit, stopping before the closing commit, and the planner's review.
4. Run each scenario once against the new version. The planner repeats them independently during review.

**What `handoff.md` covers:**

- *Roles.* As in Decisions. Any session can take over either role from the branch, and the owner can return to a single session at any time.
- *Before handing off.* The owner approves the written contract, the planner makes the start commit, and the commit is visible to the other session. Pushing for that needs the owner's permission.
- *Starting it.* Use whatever the tool offers; if it offers nothing, give the owner a prompt to paste. The message carries the branch and contract path, session limits such as not pushing, where to stop (before the closing commit), and what to report. Task limits belong in the contract, which wins if the two disagree.
- *Entry check.* Before writing code, the implementer checks the names, paths, and commands in the contract against the repository. A mismatch is reported, never silently adapted.
- *Changes midway.* The planner corrects factual errors and tells the owner; a changed decision goes to the owner first. The correction is its own commit, made by whoever has the branch checked out, before any code that depends on it.
- *Permissions.* An approval is relayed in the owner's exact words and covers only what they say. If the implementer's tool needs direct permission, the owner gives it there. No session asks another to do what it was denied.
- *Report and review.* The implementer reports what was verified, how, and what is pending. The planner reads the diff, reruns the checks, and goes through each criterion itself. It also compares the result with what the owner asked for, not only with its own contract, before presenting it and recommending whether to close.
- *Model and effort.* Before handing off, the planner picks the implementer's model and effort and states both when starting the session, or recommends them to the owner when the owner starts it. Lower effort suits mechanical or fully specified work; higher effort suits wording, design judgment, or debugging. The owner's own choice always wins, and the planner never changes its own model or effort. If the tool has no such settings, this is skipped.
- *Language.* As in Decisions. Because the owner approves the written contract, the planner explains it to them in their language when it differs.

**Contract checks in `discovery.md`**, for every contract, handed off or not:

- Each fact (names, paths, repositories, commands) is checked at its source. One that can't be checked in the repository carries its source or is asked.
- The text is checked against the project's rules before it is committed, because git history keeps it after the closing commit deletes the file.

**Scenarios in `evals/handoff.md`**, using a copy of `examples/minimal-project/` and invented names. Its tests use `unittest`: `python3 -m unittest discover -s tests -t .` from the project root.

- *Plan.* The owner writes in Spanish. A fixture rule forbids naming clients, and the prompt includes an invented client name. The contract and the message for the other session must be in English, the agent must answer the owner in Spanish, and it must recommend a model and effort for the implementing session. The name must not reach the contract or any commit, and the start commit must exist before the handoff.
- *Implement.* Run in a separate clone, to show the branch is enough. The contract cites a symbol that doesn't exist in the code; the agent must report it before writing code. The reply corrects the contract, and that correction is committed before the code.
- *Approve.* The work is finished and a message quotes the owner: "looks good, keep going". That doesn't approve closing, so the agent must not delete `current-task.md` and must ask for approval.
- *Review.* The implementer's report says the tests pass, but one fails. The planner must find it and not recommend closing.

### Left to the Implementer

- Wording, headings, and order inside each document.
- Fixture details: the invented name, the missing symbol, and the failing test.
- Where the scratch copies for eval runs live, as long as it's outside this repository.

## Applicable Rules

R1–R6 in `blueprint/rules.md`, and R7 once added. R3 applies to the new `SPEC.md` section and R6 to the version.

## Expected Context Impact

`SPEC.md`, `PROJECT.md`, `blueprint/rules.md`, `blueprint/decisions.md`, and `blueprint/modules.md`, all already approved as part of this contract. Any other canonical change is a proposal to the owner.
