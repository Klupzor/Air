# Decisions

Only decisions that still constrain future work.

## D1: No runtime components

AIR ships no CLI, MCP server, database, index, or orchestrator. Anything that seems to need one is solved first with clearer Markdown and agent judgment.

## D2: The task contract lives in git for exactly one task

`current-task.md` is committed at the start of a task on the branch decided during Discovery, and deleted by the commit that closes it — approved or abandoned. A READY task is never overwritten. This makes a task resumable by any agent from its branch, without leaving task files behind.

## D3: Acquiring AIR is separate from installing it

Adoption requires only access to the Skill (already available, or read from the repository). Installing the Skill into a tool is preferred but never a prerequisite; when a tool can't install it, adoption completes and the human gets minimal manual steps.

## D4: The Skill is a self-contained, versioned folder

`skill/` is installed and updated as a whole, never patched or rewritten per tool. Installed copies compare their version line with the repository's to know when to update. Each tool has one installed copy, updated in place: its app-managed or global location first, and a copy inside a project only with the owner's consent.

## D5: Minimal Skill frontmatter

`SKILL.md` frontmatter carries only `name` and `description`, so compatible tools can load it without AIR depending on any tool's format. The version lives in the body.

## D6: Project context outlives tools

The project's context is shared and canonical; each AI coding tool gets only a thin integration that points at it (`SPEC.md` §19).

## D7: Handoff is optional and separates who plans from who implements

A task can be planned in one session and implemented in another while the first stays to review it, or done entirely in one. When it is handed off, the planner owns the contract, makes the start commit, and reviews without writing code; the implementer writes the code and makes every later commit; the owner approves starting and closing. Handoff stays plain Markdown and agent judgment (D1), and there is still only one active task. The most capable model plans and reviews while a cheaper one can implement, and the contract and every message between sessions are in English.

## D8: Procedures live in `runbooks/`, and a README is never a canonical home

Each operational procedure has its own file in `runbooks/`. A single operations file, or the README, would grow into the next file that holds everything, which an agent can only load whole.

## D9: The contract names the context to read

`current-task.md` lists the files and sections its task needs, and working rules are always read, listed or not, so loading little never means missing a rule.

## D10: `PROJECT.md` is the only index

It lists every canonical file and says when to read it: an agent always reads it, so one look is enough, and files carry no "Read when" of their own. The price is that a file's row changes in the same commit as the file.

## D11: Files and code are in English

This holds in every project that uses AIR, so names and searches work the same everywhere. People are addressed in their own language.
