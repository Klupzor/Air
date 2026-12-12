<!--
The single active implementation contract for the project. It exists
only between Discovery converging and the commit that closes the task:
the start commit adds it on the branch named below, and the closing
commit (approved or abandoned) deletes it. Never overwrite a READY task
with a new one — close it first. The record of the task is git history;
this file is never archived. Full lifecycle: the AIR Skill's
references/implementation.md.
-->

# Current Task

## Status

READY

<!--
READY is the only status this file ever holds. Before Discovery
converges the file doesn't exist; partial convergence happens in
conversation.
-->

## Branch

<!--
Decided with the human during Discovery: "new branch <name>" for a
change large enough to review or discard on its own, otherwise "current
branch". The start commit is made here; whoever makes it asks if this
section is missing or unclear.
-->

## Objective

<!-- One or two sentences: what this task accomplishes and why. -->

## Feature

<!-- Which product capability (see features/) this task belongs to, if any. -->

## Context to Read

<!--
Each canonical file and section the task depends on, and why, including
every rule that applies (by name, without restating it). Point to a
section, not a whole file, unless the file is short. Leave out what the
task doesn't need: having opened a file while planning is no reason to
list it. Don't list the code to change; that belongs in Scope.
-->

| Where | Why |
|---|---|

## Decisions

<!--
Product, scope, domain, or behavior-level decisions made by the human
during Discovery — the *what and why*. Do not restate canonical
knowledge that already lives in blueprint/ or features/; reference it
instead.
-->

## Scope

<!-- What is explicitly in scope, and what is explicitly out of scope. -->

## Constraints

<!-- Technical, product, or timeline constraints that shape the implementation. -->

## Acceptance Criteria

<!-- Concrete, checkable conditions that define "done." -->

## Design Details

<!--
This section exists so two competent implementers don't accidentally
diverge on something that matters. It is not a technical design
document, and Discovery should not try to specify every function
signature or class structure here.

Only list a design detail under "Decided During Discovery" when two
reasonable implementations could produce materially different
behavior, architecture, interfaces, or future constraints. Anything
else — routine signatures, internal structure, naming — belongs under
"Left to the Implementer," or doesn't need to be mentioned at all.
-->

### Decided During Discovery

<!-- Design choices that materially affect the implementation and were resolved with the human. -->

### Left to the Implementer

<!-- Implementation details explicitly delegated — no human decision was needed. -->

## Expected Context Impact

<!--
The canonical documents and PROJECT.md rows this task is expected to
create, change, or delete (see the AIR Skill's
references/context-impact.md). It's an estimate, not a commitment: the
actual Context Impact Check happens after implementation, and whoever
reviews compares this with the diff.
-->
