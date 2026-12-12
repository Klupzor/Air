# Implementation

How a READY `current-task.md` becomes finished, reviewed work. Written for a fresh agent with no access to the Discovery conversation that produced the task — the task file, and the branch it lives on, must be sufficient.

```text
1. Read → 2. Start commit → 3. Execute → 4. Owner review → 5. Close
```

`current-task.md` is in git from the start commit to the closing commit. Between them, any agent — in this session or a later one, in any tool — can resume by checking out the task's branch and reading the file.

**Handoff.** Load [`handoff.md`](handoff.md) before going on only if the owner, or the message that started you, says another session planned the task and is still involved — waiting for your report, or reviewing the work — or if you are that planner. A task planned in an earlier conversation, with nobody waiting, is not a handoff: follow this document as it is, start commit included.

## 1. Read `current-task.md`

Read it in full before doing anything else: objective, scope, constraints, acceptance criteria, `Branch`, `Context to Read`, and especially `Design Details`. If something Implementation needs is missing, that's a gap in the contract — raise it rather than inventing an answer.

## 2. Start commit

Put the task into git before writing any code. In a handoff, the planner does this.

- Use the branch the task's `Branch` section names — create it if it says "new branch", stay put if it says "current branch".
- If `Branch` is missing or unclear, ask the owner which branch to use before committing. Never silently start a task that calls for its own branch on the current one.
- Commit `current-task.md` alone, with a message summarizing the objective.

If the start commit already exists (you're resuming, or the task was handed off), skip this step.

## 3. Execute

1. **Read the context this task needs** — what `Context to Read` lists, and the project's working rules even if it doesn't list them. The list is where to start, not a limit: if the code or a doubt shows you need more, find it through `PROJECT.md`, and say in the review what was missing. Don't read the whole Blueprint by default.
2. **Inspect the relevant code** — what the task touches, what it depends on, and what depends on it. Documents describe intent; code is what runs. If they disagree, see "Conflicts," below.
3. **Implement** within `Scope` and `Constraints`. Follow `Design Details → Decided During Discovery` exactly; use your own judgment for `Left to the Implementer`.
4. **Test** against the `Acceptance Criteria`, adding or updating tests as the codebase's conventions call for.
5. **Context Impact Check** — follow [`context-impact.md`](context-impact.md), and apply what it calls for: nothing (Case A), a document update alongside the code (Case B), or a proposal for the owner (Case C). This includes "Keeping documents in step with the code" and its check.

## 4. Owner review

Present the result to the owner: what changed, how it was verified, any canonical-document updates or Case C proposals, and, in one line, what the check of documents against code found, such as "index: 1 row removed, no mentions left" or "no document changes". Then iterate on their feedback. Committing each round on the task branch is fine. The task isn't done until the owner says so.

## 5. Close

- **Approved** → if anything changed since the last check of documents against code, repeat it first. Then the final commit deletes `current-task.md` (together with any remaining work). Implementation narrative — what was tried, why an approach was chosen — goes in commit messages, never in canonical documents.
- **Rejected or abandoned** → an abandon commit deletes `current-task.md`, and its message states that the task was abandoned and why. Whether the branch is kept, merged, or discarded is the owner's decision.

Either way the task leaves no file behind: its record is the git history from start commit to closing commit, plus any canonical documents that changed.

## Conflicts

If the code and a canonical document disagree about something material to this task, don't silently pick one — surface it with the CONTEXT CONFLICT format in [`context-impact.md`](context-impact.md) and ask. If the conflict is unrelated to this task, note it and leave both sides alone.
