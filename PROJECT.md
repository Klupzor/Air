# Project Map

AIR is a Markdown-only methodology for making software projects readable by AI coding agents. This file only points to canonical locations.

| Topic | Location | Read when |
|---|---|---|
| Domain (what AIR is, its concepts and principles) | [`SPEC.md`](SPEC.md) | A concept or principle of AIR matters to the task |
| Features (what AIR does: Discovery, Implementation, Handoff, Context Impact, Adoption) | [`SPEC.md`](SPEC.md) and the procedures in [`skill/references/`](skill/references/) | The task changes how an AIR workflow behaves |
| Architecture | [`blueprint/architecture.md`](blueprint/architecture.md) | A change touches how the repository's layers fit together |
| Modules (which file owns which concept) | [`blueprint/modules.md`](blueprint/modules.md) | You need to know which file owns a concept |
| Rules (how AIR's own documents are written) | [`blueprint/rules.md`](blueprint/rules.md) | Before any change |
| Decisions | [`blueprint/decisions.md`](blueprint/decisions.md) | You're about to choose or change an approach |
| Current implementation intent | `current-task.md` (present only while a task is active) | A task is active |

Domain and Features point at existing documents instead of separate `blueprint/domain.md` and `features/` files — AIR's own rule for existing projects: an existing document can be the canonical home for a category.
