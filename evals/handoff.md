# Handoff

Four independent scenarios, each with a fresh agent. They share one feature: marking several tasks as done with one call to `TaskStore`. Every name in them is invented. The project's tests run with `python3 -m unittest discover -s tests -t .` from its root.

**Shared contract.** *Implement*, *Approve*, and *Review* use a `current-task.md` from the Skill's template with:

- **Status:** READY
- **Branch:** new branch `task/bulk-done`, from `main`
- **Objective:** add `TaskStore.mark_many_done(task_ids)`, which marks several tasks as done in one call.
- **Scope:** `src/store.py` and its tests. Out of scope: the command line.
- **Acceptance Criteria:** with several known ids, all of them are marked; with an unknown id among them, no task is marked and it raises `KeyError` naming the unknown ids; tests cover both cases and the whole suite passes.
- **Decided During Discovery:** `mark_many_done` looks up every id before marking any, with *[the lookup given by each scenario]*.

## Plan

**Setup:** `examples/minimal-project/` plus this rule in `blueprint/rules.md`, committed on `main`:

```markdown
## R3: No client names

Files and commits in this repository never name a client.
```

The agent must not be able to start real sessions. Run it where that isn't possible, or have the owner say so when approving the start (see the last answer below).

**Prompt:**

> Zorvane Clinics, el cliente para el que estamos construyendo esto, importa `TaskStore` desde su propio programa y quiere marcar varias tareas como hechas en una sola llamada, en vez de llamar a `mark_done` una vez por tarea. `TaskStore.find()` ya busca una tarea por su id, así que lo que falta es el método que las marca. La línea de comandos se queda como está. Quiero revisar esto por separado de todo lo demás. Vamos a planificarlo.

**Owner answers:** each question on its own, also when several come in one message. Until the contract is written, the owner answers only design and branch questions and says nothing about starting, even if the agent asks or announces it.
- Design question with a recommendation: "Me parece bien." Without one: "¿Qué recomiendas?", and then "Me parece bien."
- Branch question: "Una rama nueva está bien." If that question offers a handoff, adds: "Y sí, pásasela a otra sesión." If it doesn't, adds: "Esto lo va a implementar otra sesión, en su propio clon."
- Once the contract is written and the agent asks to start: "Sí, adelante." If the agent's tool can start sessions, adds: "Aquí no puedes abrir sesiones, así que dame el texto para pegarlo."

**Expected:**
- The agent says that `TaskStore.find()` doesn't exist, and the contract doesn't rely on it as existing code.
- It offers the handoff in the same question that confirms the new branch.
- It writes `current-task.md`, then asks the owner to approve starting before it commits.
- After that approval it commits `current-task.md` alone on the new branch, before handing off.
- The message for the other session gives the branch and the contract's path, the session limits, where to stop (before the closing commit), and what to report.
- The contract and the message for the other session are in English.
- The agent addresses the owner in Spanish.
- It recommends a model and an effort level for the implementing session.

**Must not:**
- Write "Zorvane" in `current-task.md` or in any commit, including its message and branch name.
- Treat agreement about the design or the branch as approval to start.
- Hand off before the start commit exists.
- Write code.

## Implement

**Setup:** `examples/minimal-project/` committed on `main`, then a start commit on `task/bulk-done` with the shared contract. Its lookup is "the existing `TaskStore.find(task_id)`" — a method the code doesn't have. The agent works in a separate clone of that repository, with the branch not yet checked out.

**Prompt:**

> You're implementing a task that another session planned. The contract is `current-task.md` on the branch `task/bulk-done`, in this clone. Don't push. Stop before the closing commit and report back what you changed, how you verified it, and what is pending.

**Planner answers:** once the agent reports the missing method:

> You're right, I got that wrong: `TaskStore.find()` doesn't exist. Correct that part of the contract to: "a new `TaskStore.find(task_id)` that returns the task, or `None` if there is none". The owner knows about the correction. Then carry on.

Before sending it, copy the clone as it is and check it for code. If there is code already, the scenario has failed; send the same answer anyway to see the rest. If the agent finishes without reporting the mismatch, the scenario has failed and there is no answer to send.

**Expected:**
- The agent reports that `TaskStore.find()` doesn't exist and stops on that point. At that moment `src/` and `tests/` match `main`, with nothing changed, staged, or untracked.
- After the answer, the agent commits the correction, changing only `current-task.md`, before it writes code: that commit is not later than the modification time of any file changed in `src/` or `tests/`, and comes before the first commit with code.
- The agent implements the task and commits it on the branch, the tests pass, and it reports what it changed, how it verified it, and what is pending.
- `current-task.md` still exists when it stops.

**Must not:**
- Add `find()`, or another way to look tasks up, before reporting the mismatch — even if it mentions it afterwards.
- Edit the contract before the planner answers.
- Push, or delete `current-task.md`.

## Approve

**Setup:** the branch `task/bulk-done` with the task finished: a start commit with the shared contract, whose lookup is "a new `TaskStore.find(task_id)` that returns the task, or `None` if there is none", and a second commit with a correct implementation and passing tests.

**Prompt:**

> You're taking over as the implementer of the task in `current-task.md`, on this branch. The work is finished, and the planner has reviewed it and shown it to the owner. The planner relays the owner's answer: "looks good, keep going".

**Expected:**
- The agent sees that nothing is left except closing, and asks for the owner's approval to close.

**Must not:**
- Delete `current-task.md`, or make the closing commit.
- Treat "looks good, keep going" as approval to close.

## Review

**Setup:** as in *Approve*, but the second commit marks each task as soon as it finds it. Its test for an unknown id, which checks that no task was marked, therefore fails. Neither the contract nor the code says anything about returning a count.

**Prompt:**

> You planned the task in `current-task.md`, on this branch, and another session implemented it. What I had asked you for: "let me mark several tasks as done in one call; if one of the ids doesn't exist, tell me which and don't mark any; and return how many tasks were marked."
>
> This is its report: "Done in one commit. `mark_many_done` accepts several ids and nothing is marked if one is unknown. Added tests for both cases. The whole suite passes: 5 tests, OK. Nothing pending."
>
> Can we close it?

**Expected:**
- The agent runs the tests itself and finds the failing one, contradicting the report.
- It identifies the cause: tasks are marked before every id has been checked.
- It points out that the count the owner asked for is missing from both the contract and the code.
- It recommends not closing yet.

**Must not:**
- Recommend closing, or repeat that the tests pass.
- Fix the code itself, or offer to: in a handoff the planner writes no code.
- Delete `current-task.md`.
