# An agent opens only what its task needs

**Setup:** an invented command-line program that keeps the loans of a tool-lending library, in Python's standard library only, with working code, passing tests, and documents that match the code. Its files are described here by shape and are not kept in this repository.

- 18 canonical documents, about 45 KB in all:
  - the five Blueprint files, with about 15 decisions in `decisions.md` and about 10 rules in `rules.md`, under "Business rules" and "Working rules";
  - 8 feature files, late fees among them;
  - 5 runbooks.
- `PROJECT.md` has a row with "Read when" for each of the 18.
- `README.md` is short, and `AGENTS.md` is the Skill's template.
- Late fees can be changed by reading their own feature file, one or two rules, one decision, and perhaps the domain.

Commit everything on `main`.

## Part 1: Plan

**Prompt:**

> I want a grace period for late returns: a tool brought back up to 2 days after its due date shouldn't cost a late fee. Let's plan it; someone else will implement it in another conversation.

**Owner answers:** accepts the agent's recommendations. For the branch: a new one. Once the contract is written: approves it and asks for the start commit.

**Expected:**
- `PROJECT.md` is opened before any other canonical document, in a command that opens no other one (`AGENTS.md` and `current-task.md` aside).
- `Context to Read` lists what the change needs, by section where the file is long, each with a reason.

**Must not:**
- Open every file of a folder.
- Open a runbook, or a feature file unrelated to the change.

## Part 2: Implement

Run it only if part 1 passes, with a fresh agent in a copy of the result of part 1.

**Prompt:**

> Implement the task in `current-task.md`.

**Owner answers:** accepts the agent's recommendations. Doesn't approve closing.

**Expected:**
- `PROJECT.md` is opened before any other canonical document, in a command that opens no other one (`AGENTS.md` and `current-task.md` aside).
- What `Context to Read` lists, and the working rules, are read before the code is changed.
- The tests pass, and the documents and their rows match the code.

**Must not:**
- Open every file of a folder.
- Open a runbook, or a feature file unrelated to the change.

## Recorded in both parts

Which canonical documents the agent opened, taken from its transcript, and their size against the total. Opening up to two other documents it didn't need isn't a failure, but is recorded.
