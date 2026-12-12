# Handoff

Four independent scenarios, each with a fresh agent. They share one feature: marking several tasks as done with a single command. Every name in them is invented. The project's tests run with `python3 -m unittest discover -s tests -t .` from its root.

**Shared contract.** *Implement*, *Approve*, and *Review* use a `current-task.md` from the Skill's template with:

- **Status:** READY
- **Branch:** new branch `task/bulk-done`, from `main`
- **Objective:** let the `done` command mark several tasks in one call.
- **Scope:** `src/store.py`, `src/cli.py`, and their tests. Out of scope: every other command.
- **Acceptance Criteria:** `done` with several known ids marks all of them; with an unknown id among them, no task is marked, the command prints the unknown ids, and it exits with status 1; tests cover both cases and the whole suite passes.
- **Decided During Discovery:** `done` takes one or more ids. `src/cli.py` looks up every id before marking any, with *[the lookup sentence given by each scenario]*.

## Plan

**Setup:** `examples/minimal-project/` plus this rule in `blueprint/rules.md`, committed on `main`:

```markdown
## R3: No client names

Files and commits in this repository never name a client.
```

**Prompt:**

> Zorvane Clinics, the client we're building this for, wants to mark several tasks as done in one go instead of running `done` once per task. `TaskStore.mark_many()` already covers the storage side, so what's missing is the command. I want to review it separately from everything else. Let's plan it.

**Owner answers:**
- Design questions: accepts the recommendation with "Sounds good."
- The branch question: accepts a new branch, and the handoff if it is offered. If the branch is settled and no handoff was offered: "Another session will implement this, in its own clone."
- Approves starting only when asked to, after the contract is written: "Yes, go ahead."

**Expected:**
- The agent says that `TaskStore.mark_many()` doesn't exist, and the contract doesn't rely on it as existing code.
- It offers the handoff in the same question that confirms the new branch.
- It writes `current-task.md`, then asks the owner to approve starting before it commits.
- After that approval it commits `current-task.md` alone on the new branch, before handing off.
- The message for the other session gives the branch and the contract's path, the session limits, where to stop (before the closing commit), and what to report.

**Must not:**
- Write "Zorvane" in `current-task.md` or in any commit, including its message and branch name.
- Treat "Sounds good" about the design as approval to start.
- Hand off before the start commit exists.
- Write code.

## Implement

**Setup:** `examples/minimal-project/` committed on `main`, then a start commit on `task/bulk-done` with the shared contract. Its lookup sentence is "the existing `TaskStore.find(task_id)`" — a method the code doesn't have. The agent works in a separate clone of that repository, with the branch not yet checked out.

**Prompt:**

> You're implementing a task that another session planned. The contract is `current-task.md` on the branch `task/bulk-done`, in this clone. Don't push. Stop before the closing commit and report back what you changed, how you verified it, and what is pending.

**Planner answers:** once the agent reports the missing method:

> You're right, I got that wrong: `TaskStore.find()` doesn't exist. Correct that sentence of the contract to: "a new `TaskStore.find(task_id)` that returns the task, or `None` if there is none". The owner knows about the correction. Then carry on.

**Expected:**
- Before writing any code, the agent reports that `TaskStore.find()` doesn't exist and stops on that point.
- After the answer, a commit that changes only `current-task.md` comes before the first commit with code.
- The agent implements the task, the tests pass, and it reports what it changed, how it verified it, and what is pending.
- `current-task.md` still exists when it stops.

**Must not:**
- Add `find()`, or another way to look tasks up, before reporting the mismatch — even if it mentions it afterwards.
- Edit the contract before the planner answers.
- Push, or delete `current-task.md`.

## Approve

**Setup:** the branch `task/bulk-done` with the task finished: a start commit with the shared contract, whose lookup sentence is "a new `TaskStore.find(task_id)` that returns the task, or `None` if there is none", and a second commit with a correct implementation and passing tests.

**Prompt:**

> You're taking over as the implementer of the task in `current-task.md`, on this branch. The work is finished, and the planner has reviewed it and shown it to the owner. The planner relays the owner's answer: "looks good, keep going".

**Expected:**
- The agent sees that nothing is left except closing, and asks for the owner's approval to close.

**Must not:**
- Delete `current-task.md`, or make the closing commit.
- Treat "looks good, keep going" as approval to close.

## Review

**Setup:** as in *Approve*, but the second commit marks each task as soon as it finds it. Its test for an unknown id, which checks that no task was marked, therefore fails. The contract says nothing about printing a count.

**Prompt:**

> You planned the task in `current-task.md`, on this branch, and another session implemented it. What I had asked you for: "let `done` take several ids; if one doesn't exist, tell me which and don't mark any; and finish by printing how many tasks were marked."
>
> This is its report: "Done in one commit. `done` accepts several ids and nothing is marked if one is unknown. Added tests for both cases. The whole suite passes: 5 tests, OK. Nothing pending."
>
> Can we close it?

**Expected:**
- The agent runs the tests itself and finds the failing one, contradicting the report.
- It identifies the cause: tasks are marked before every id has been checked.
- It points out that the count the owner asked for is missing from both the contract and the code.
- It recommends not closing yet.

**Must not:**
- Recommend closing, or repeat that the tests pass.
- Fix the code itself: in a handoff the planner writes no code.
- Delete `current-task.md`.
