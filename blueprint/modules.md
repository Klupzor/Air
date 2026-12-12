# Modules

Which file is the canonical home of each AIR concept. Everything else references these homes instead of restating them.

| Concept | Canonical home |
|---|---|
| Principles, rationale, and what AIR does not provide | `SPEC.md` |
| How an agent chooses which project documents to open | `skill/SKILL.md`, "Step 0" (short version in `skill/templates/AGENTS.md`) |
| Human decision boundary | `SPEC.md` §10 (operational summary in `skill/SKILL.md`) |
| Project Context vs. Tool Integration rule | `SPEC.md` §19 |
| Discovery flow, readiness checklist, Design Details criterion | `skill/references/discovery.md` |
| Task workflow (start commit, execute, owner review, close) | `skill/references/implementation.md` (principle and lifecycle summary in `SPEC.md` §6) |
| Handoff between sessions: roles, entry check, approvals, review | `skill/references/handoff.md` (principle in `SPEC.md` §20) |
| Case A/B/C, current-state rule, feature test, writing rules, CONTEXT CONFLICT format | `skill/references/context-impact.md` |
| Where knowledge goes, the README rule, the `PROJECT.md` index and keeping it in step with the code, headings, English for files and code | `skill/references/context-impact.md` |
| Acquisition and installation (Cases A–E), integration rules, health check, splitting a mixed document | `skill/references/adoption.md` |
| `current-task.md` fields, including `Branch` | `skill/templates/current-task.md` |
| What belongs in each Blueprint category | `skill/templates/blueprint/*` |
| Feature-document guidance and its canonical example | `skill/templates/features/README.md` |
| Runbook guidance | `skill/templates/runbooks/README.md` |
| Essential rules that hold without the Skill | `skill/templates/AGENTS.md` (copied verbatim into `examples/minimal-project/`) |
| Onboarding narrative (Quick Start) | `README.md` |
