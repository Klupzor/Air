# AIR Specification

Version: 0.4.0

AIR (AI-Readable) is a project-organization and agent-workflow framework. This document is the normative specification of AIR: what it is, what it requires, and what it deliberately leaves out. It describes AIR independently of any particular AI vendor, coding agent, or tool.

## 1. Purpose

AI coding agents work best when they can reliably answer two questions: *what is durably true about this project*, and *what is the agent currently supposed to do*. Left unstructured, both answers end up scattered across chat history, stale comments, half-updated docs, and the agent's own guesses.

AIR gives a project a small number of canonical, predictable locations for that knowledge, and a workflow for keeping it trustworthy as the project changes. The goal is not to make agents read less for its own sake — it is to let an agent read the **minimum context necessary for correct and safe reasoning**, and to make sure a human decides anything that materially matters.

AIR is a methodology, not a tool. It is expressed entirely as Markdown files that a project keeps in its own repository. Nothing about AIR requires a runtime component, and adopting it does not mean depending on the AIR repository going forward (see §17, Self-Hosting).

## 2. Core Principles

- **Progressive context.** An agent should discover context incrementally, guided by the task at hand, not by reading the whole repository up front.
- **Conversation is temporary discovery space.** Ambiguous requests get explored in conversation before they become commitments. Nothing durable is created from a request until material questions are resolved.
- **One active implementation contract.** A project has at most one `current-task.md`, containing the agreed intent of the work in progress. It is temporary by design.
- **Durable knowledge lives in the Blueprint.** Stable facts about architecture, domain, modules, rules, and decisions belong in a small, fixed set of canonical documents — not scattered, not duplicated.
- **Features describe capability, not implementation.** `features/` records what the product does, in product terms, not how it's coded.
- **No duplicated canonical knowledge.** Every durable fact has exactly one canonical home. Other documents reference it; they do not restate it. This holds across repositories too: a fact owned by another repository is referenced, not copied.
- **Human decisions stay human.** An agent may analyze, recommend, and flag gaps. It must not invent a decision that materially affects product, domain, architecture, scope, or behavior.
- **Conflicts are surfaced, never silently resolved.** When documentation and implementation disagree, the agent reports the conflict and asks, rather than picking a side.
- **A clear separation of concerns governs AIR's own documents:**
  ```text
  SPEC.md            = what AIR is (this document; normative principles)
  skill/SKILL.md     = how an agent activates and follows AIR
  skill/references/  = how AIR is applied, in operational detail
  skill/templates/   = how AIR is materialized in a project
  ```
  This document states principles and rationale. It intentionally does not walk through step-by-step agent procedures — those live in `skill/references/`, triggered by `skill/SKILL.md`. If a rule here starts reading like a procedure, it belongs in a reference document instead. The `skill/` folder is AIR's deployable unit: it is installed whole and must be operationally complete on its own, without this document.

## 3. Project Context Model

A project adopting AIR exposes its knowledge through a small, fixed set of locations:

- **`AGENTS.md`** — a short, always-loaded activation file: AIR is in use, and the essential rules that hold even without the Skill available.
- **`PROJECT.md`** — a one-page map that lists every canonical file and when to read it. It is where an agent orients itself first.
- **`blueprint/`** — durable project knowledge: `architecture.md`, `domain.md`, `modules.md`, `rules.md`, `decisions.md`.
- **`features/`** — one document per meaningful product capability.
- **`runbooks/`** — one document per operational procedure, present only if the project has procedures.
- **`current-task.md`** — the single active implementation contract, present only while a task is in flight.

The README is for people and is not a canonical location (§21).

No other canonical categories exist. A project does not need a document for every category to have content in it yet — an empty or minimal Blueprint file is normal for a new project (see §15).

## 4. Discovery Phase

Discovery is the conversational process of turning an ambiguous or under-specified request into a resolved, implementable intent. It happens in conversation, with the human, before any implementation contract is written.

```text
User intent
    ↓
Minimum relevant context
    ↓
Understand system
    ↓
Identify ambiguity
    ↓
Ask questions
    ↓
Explore alternatives
    ↓
Propose
    ↓
Human decisions
    ↓
Readiness check
    ↓
Create current-task.md
```

Discovery is interactive: the agent asks the human rather than guessing on their behalf, and inspects real code when it needs facts rather than assuming them. It remains progressive — Discovery does not require reading the entire repository, only what's relevant to the ambiguity at hand. The full workflow, the readiness checklist, and how to decide what belongs in `current-task.md`'s design details are defined in [`skill/references/discovery.md`](skill/references/discovery.md).

## 5. Implementation Phase

Implementation begins once `current-task.md` exists with `Status: READY`. It is typically carried out by a fresh agent with no access to the Discovery conversation that produced the task — `current-task.md` alone must be sufficient. When the planning session stays to review that agent's work, §20 defines who does what. The task is committed, and the agent executes it (reading only the context it requires, implementing, testing, and running a Context Impact Check). The result is presented to the owner, who reviews it and decides when the task closes. The full procedure is defined in [`skill/references/implementation.md`](skill/references/implementation.md).

## 6. `current-task.md`

`current-task.md` is the implementation contract produced at the end of Discovery. It captures agreed intent, not conversation history — a fresh agent must be able to continue the work from this file alone.

It is not a task-management system, not a task history, and not a step-by-step coding recipe. There is only ever one active task, and it lives at the project root, not under `tasks/`.

**Lifecycle:**

```text
Discovery (the human decides scope, design details, and branch)
    ↓
current-task.md written (Status: READY)
    ↓
Start commit: current-task.md committed on the task's branch
    ↓
Execution, including the Context Impact Check
    ↓
Owner review
    ↓
Closing commit deletes current-task.md (approved, or abandoned with the reason)
```

The file does not exist before Discovery converges. From the start commit to the closing commit it lives in git, so any agent or tool can resume the task from its branch. A READY `current-task.md` is never overwritten by a new task — it is closed first. The permanent record is git history plus whatever canonical context changed — never an archived `current-task.md`.

The template defines these sections: `Status`, `Branch`, `Objective`, `Feature`, `Context to Read`, `Decisions`, `Scope`, `Constraints`, `Acceptance Criteria`, `Design Details`, `Expected Context Impact`. `Decisions` captures the product/scope/domain-level calls made during Discovery (the *what and why*). `Design Details` is narrower and more technical: it separates choices that were `Decided During Discovery` from those intentionally `Left to the Implementer`, so that two competent agents implementing the same task don't accidentally diverge on something that matters. A design choice only needs to be decided during Discovery when two reasonable implementations could produce materially different behavior, architecture, interfaces, or future constraints — routine function signatures and internal structure are left to the implementer. Field-level guidance lives in [`skill/templates/current-task.md`](skill/templates/current-task.md).

## 7. Blueprint

The Blueprint is a project's durable knowledge, split into five categories, each with a single responsibility:

| File | Owns |
|---|---|
| `blueprint/architecture.md` | System structure: components, how they communicate, deployment topology |
| `blueprint/domain.md` | Vocabulary, entities, and invariant domain facts |
| `blueprint/modules.md` | Which module/directory owns which responsibility |
| `blueprint/rules.md` | Business/domain rules and working rules, precisely worded |
| `blueprint/decisions.md` | Durable decisions that still constrain future work, with lightweight rationale |

None of these should become a dumping ground for everything an agent happens to learn. Each template in [`skill/templates/blueprint/`](skill/templates/blueprint/) states explicitly what belongs and what doesn't.

## 8. Features

`features/` describes what the product does, in terms a user or product owner would recognize — not an API reference or an implementation diary. "Users can filter tasks by status" belongs here. "The service now accepts an optional status parameter" generally does not, unless that implementation detail is itself durable knowledge someone would need to know later.

This is the same boundary as Context Impact's product-capability-vs-plumbing distinction (§12). The practical test and its canonical example are in [`skill/templates/features/README.md`](skill/templates/features/README.md).

## 9. Progressive Context

The goal is not "minimize tokens at all costs." The goal is: read the minimum context necessary for correct and safe reasoning. In practice this means starting from `PROJECT.md`, following its pointers only as needed for the task at hand, and expanding scope in proportion to the ambiguity or risk actually present — not as a blanket policy of reading less.

## 10. Human Decision Boundaries

The AI may:

- analyze the request and the existing project;
- recommend an approach;
- identify trade-offs between alternatives;
- propose a solution;
- identify missing information or unresolved questions.

The AI must **not**:

- invent a decision that materially affects product behavior, domain meaning, architecture, scope, or user-facing behavior;
- simulate or assume what a human would have decided;
- proceed to a `READY` `current-task.md` while a material question remains open.

When a decision meets this bar, the agent stops and asks. This boundary applies everywhere in AIR, most visibly during Discovery (§4), but also whenever Context Impact (§12) surfaces a Case C change.

## 11. Conflict Handling

Documentation and implementation will sometimes disagree. The rule is: **never silently choose between conflicting project truth and implementation.**

- If the conflict is unrelated to the decision currently being made, report it and leave both sides alone.
- If the conflict blocks the decision currently being made, surface it, explain the competing interpretations, and ask the human to decide.

The detection procedure and the format for surfacing a blocking conflict are defined in [`skill/references/context-impact.md`](skill/references/context-impact.md).

## 12. Context Impact

After implementation, an agent determines whether durable project knowledge has changed:

- **Case A — No durable change.** Implementation changed, but the Blueprint remains accurate. Nothing is updated.
- **Case B — Durable truth changed safely.** An established business/domain/product fact changed. The affected canonical document is updated alongside the code, so the owner reviews both together — no separate approval conversation, but never a silent, invisible edit either.
- **Case C — Important architectural or domain change.** Architecture, domain ownership, or another significant durable decision changed. The agent identifies the affected documents, proposes the change, obtains human approval, and only then applies it.

Documents and their rows in `PROJECT.md` change in the same commit as the code, and are checked against it before the owner's review and before closing. Nothing enforces this outside the agent: a change made by hand that skips it is caught later, by the health check or as a conflict (§11).

Full definitions, worked examples, and the durable-truth boundary are in [`skill/references/context-impact.md`](skill/references/context-impact.md).

## 13. Dependent-Context Checking

Changing one concept can make other documentation stale even though that document wasn't directly touched. The guiding question is:

> Which other canonical documents describe or depend on the concept being changed?

This is not "always read every document," and AIR does not maintain a dependency matrix, registry, or graph to answer it — the check is proportional to the likely impact of the change, reasoned about by the agent each time. A clearly local implementation change warrants a lightweight check; an architectural or ownership change warrants a broader review. See [`skill/references/context-impact.md`](skill/references/context-impact.md) for guidance, not a rulebook.

## 14. Git and History

Git is the project's history mechanism. AIR's own documents are deliberately not history:

- `current-task.md` is not a log of what was tried — the commit that closes the task deletes it (§6).
- `blueprint/decisions.md` holds durable decisions with ongoing bearing, not a duplicate of every commit's rationale.
- Implementation narrative, alternatives considered, and the reasoning behind a change belong in commit messages, not in canonical documents.

Canonical documents describe what is true now. Dated entries, status events ("applied," "deployed," "previously…"), and tombstones of resolved questions belong in commit messages; if a document starts accumulating them, that content should move to git history or be removed. The same holds for the README and runbooks.

## 15. Adoption of AIR in New and Existing Projects

**New projects** can start directly with the structure in §3, seeded from `skill/templates/`, with a minimal Blueprint and no `current-task.md` until the first Discovery converges.

**Existing projects** already hold knowledge somewhere — possibly not in AIR's canonical locations. AIR must not overwrite or duplicate it, and must not leave it running as a second, parallel store: each existing knowledge document either becomes the canonical home for a category or is retired. A README is never the canonical home of a category (§21). Reorganizations that could destroy or obscure information need the human's approval. The procedure is in [`skill/references/adoption.md`](skill/references/adoption.md).

A project's context can also outlive any single tool: adopting AIR again later, with the same tool or a different one, must reuse the Project Context that already exists rather than recreate it. §19 defines the rule that keeps a tool's own integration separate from that shared context.

Either way, adoption is complete once the project's own files are sufficient for an agent to follow AIR without needing anything else (§17, Self-Hosting, below).

## 16. What AIR Intentionally Does Not Provide

AIR is deliberately tool-light. It does not include, and should not be extended to include:

- an MCP server or any custom daemon;
- a database, vector database, or project index;
- a context-management service or agent orchestrator;
- a CLI or other external runtime infrastructure;
- a dependency matrix, registry, or graph for tracking which documents depend on which;
- a task database or task history mechanism (`current-task.md` is singular and temporary; git is history);
- mandatory metadata systems, schemas, or complex configuration beyond plain Markdown.

If a project's needs seem to call for one of these, that is a signal to solve it with clearer Markdown and better agent judgment first, not to add infrastructure. AIR is a specification, a Skill, reference docs, templates, and an example — nothing that must run.

## 17. Self-Hosting

A project that has adopted AIR must remain understandable and operable even if the AIR repository disappears, the Skill becomes unavailable, or the original author is unreachable. Everything an agent needs to follow AIR in that project — `AGENTS.md`, `PROJECT.md`, the Blueprint, `features/`, `runbooks/`, and (when active) `current-task.md` — lives in the project's own files. The AIR repository is the source and distribution mechanism for the methodology; it is not a runtime dependency of any project that uses it.

## 18. Vendor Neutrality

AIR is conceptually independent of any specific AI coding agent, including Claude Code, Codex, Cursor, and OpenCode. Nothing in this specification or in `skill/` requires a particular agent; where vendor names appear, they are illustrations only. `skill/SKILL.md` uses a minimal, generic frontmatter format for practical loadability by compatible tooling, but the framework it describes does not depend on that format, and installation notes for specific agents (where a project chooses to document them) are not part of the core specification. When more than one such tool works on a project over its lifetime, §19 defines how each tool's integration stays separate from the project's shared context.

## 19. Project Context and Tool Integration

A project's lifetime often spans more than one AI coding tool — for example Claude Code, Codex, Cursor, or OpenCode (§18), introduced at different points. AIR treats two things adoption produces as fundamentally different, and they must never be conflated:

- **Project Context** — the durable knowledge defined in §3: `AGENTS.md`, `PROJECT.md`, the Blueprint, `features/`, `runbooks/`, and `current-task.md` when active. It is canonical and shared across every tool that works on the project.
- **Tool Integration** — whatever instructions, Skill registration, or configuration a specific AI coding tool needs to discover and correctly apply AIR. It is specific to that tool and exists only to adapt the tool to the project's context.

> The project's AIR context is canonical and shared. Tool integrations are adapters around that context.

A Tool Integration points an agent at the Project Context; it never duplicates that context into a tool-specific document. When Project Context already exists and a new tool is introduced, adoption means reusing that context, adding only the integration the new tool is missing, and leaving every other tool's existing integration untouched unless the current tool genuinely requires it to change. Adoption is idempotent: running it again — for the same tool or a different one — never recreates Project Context that already exists, and never leaves behind more than one competing version of it.

The exact mechanism for registering a Skill or configuring an instruction entry point is inherently tool-dependent, so this specification defines only the requirement, not the mechanism:

> An AIR-compatible agent must be able to discover and apply the AIR workflow without requiring the project's durable context to be duplicated for that agent.

Tool-specific mechanisms belong in operational guidance ([`skill/references/adoption.md`](skill/references/adoption.md)), not in this document, consistent with §2's separation of concerns. Updating the AIR Skill in a tool replaces the Skill as a whole and never alters a project's context. The objective throughout:

> Adapt the agent to the project, not the project context to every agent.

## 20. Handoff

A task can be planned in one session and implemented in another while the first stays to review the result. Handoff is the optional step between Discovery (§4) and Implementation (§5) that makes this safe. It is not a phase of its own, and a single session doing everything remains fully valid.

It separates three roles:

- **The owner** approves starting, any changed decision, and closing.
- **The planner** owns the contract and reviews the result. It writes no code, so its review stays independent.
- **The implementer** writes the code, and checks the contract against the repository before relying on it.

Five principles follow from the split:

- **The contract must stand on its own.** The implementer never saw the Discovery conversation, so the owner approves the written contract rather than the design discussed, and the planner commits it before the other session starts: git is the only thing both sessions are sure to share.
- **Approval does not stretch.** It reaches the implementer through another session, in the owner's own words, and covers only what they say.
- **A report is not evidence.** The planner verifies the result itself, against both the contract and what the owner originally asked for.
- **The models can differ.** The most capable model plans and reviews; a cheaper one can implement, and the smaller it is, the more detailed the contract has to be.
- **The sessions share one language.** The contract and the messages between sessions are in English, while the owner is addressed, and quoted, in their own language.

Roles belong to the task, not to a session or a tool: any session can take over either one from the task's branch. The project still has at most one active task (§6), and Handoff adds no orchestrator or registry (§16). The procedure is defined in [`skill/references/handoff.md`](skill/references/handoff.md).

## 21. Context That Can Be Loaded in Parts

An agent sees only what it opens, and what it opens stays in its context for the rest of the session. So it has to know what to open before opening it. From that follow:

- **One runbook per procedure.** Carrying out one procedure never means loading the others.
- **A README is not a store of knowledge.** One that holds everything costs every task its full length, and drifts from the canonical documents.
- **`PROJECT.md` is the only index.** It gives, for each canonical file, the situation that calls for it, so an agent chooses with one look.
- **Headings are the index inside a file.** One topic per section lets a long document be read in part.
- **Files and code are in English**, so names and searches work the same in every project.

What goes in a runbook is defined in [`skill/templates/runbooks/README.md`](skill/templates/runbooks/README.md); where knowledge goes and how files are written, in [`skill/references/context-impact.md`](skill/references/context-impact.md); and how a mixed document is split, in [`skill/references/adoption.md`](skill/references/adoption.md).
