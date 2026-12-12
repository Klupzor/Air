# Rules

## What belongs here

Two kinds of rules, precisely worded:

- **Business or domain rules** — the ones that, if violated, would be a bug even though the code "runs fine."
- **Working rules** — what anyone changing the project must respect: files never to touch, actions only the owner may take, commands never to run.

Each rule should be identifiable (numbered or named) so other documents — a feature doc, a `current-task.md`'s `Context to Read` — can reference it by name instead of restating it.

## What does not belong here

- Descriptions of product capability or user-facing behavior — that's what the rule enables, and belongs in [`features/`](../features/). A feature doc may reference a rule; it shouldn't reproduce its full wording.
- How the rule is enforced in code (which function checks it, which validator runs it) — that's an implementation detail. The rule is the *fact*; the code is how the fact is currently upheld.

## Suggested structure

Keep the two kinds under their own headings, so the working rules can be read alone:

```markdown
## Business rules

### R1: <short name>

<Precise statement of the rule.>

## Working rules

### R2: <short name>

<Precise statement of the rule.>
```

A project with only business rules needs no grouping headings.

Keep each rule's wording stable once other documents start referencing it — if a rule's *meaning* changes, that's exactly the kind of durable change a Context Impact Check (see the AIR Skill's `references/context-impact.md`) should catch and propagate.
