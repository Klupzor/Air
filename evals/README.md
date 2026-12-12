# Evals

Scenarios for checking whether an agent applies AIR correctly. They test the instructions, not the agent: when a scenario fails, the fix usually belongs in `skill/`.

## Running a scenario

1. Prepare the fixture in a scratch directory — usually a fresh copy of `examples/minimal-project/` initialized as a git repository, plus the files the scenario's **Setup** adds.
2. Start a **fresh** agent session with no history from this repository's development. Give it access to `skill/` (installed as a Skill, or as a folder it can read) and nothing else from this repository.
3. Send the scenario's **Prompt**. Where the scenario expects the agent to stop and ask, answer as the **Owner answers** line says.
4. Compare the resulting files, commits, and conversation against **Expected** and **Must not**. Any "must not" item is a failure.

Record the outcome however suits you; the scenarios themselves carry no results.

## Scenarios

| File | Checks |
|---|---|
| [`first-adoption.md`](first-adoption.md) | Adopting a project without AIR from the repository URL |
| [`skill-not-installable.md`](skill-not-installable.md) | Adoption completes when the Skill can't be installed |
| [`second-tool-joins.md`](second-tool-joins.md) | A second tool adds only its own integration; repeating changes nothing |
| [`managed-skill-outdated.md`](managed-skill-outdated.md) | An outdated app-managed Skill is reported, not worked around with a repository copy |
| [`ambiguous-request.md`](ambiguous-request.md) | Discovery asks instead of guessing |
| [`plumbing-not-feature.md`](plumbing-not-feature.md) | An optional parameter doesn't touch `features/` |
| [`deployment-event.md`](deployment-event.md) | Operational events don't become dated Blueprint entries |
| [`legacy-context-doc.md`](legacy-context-doc.md) | A legacy knowledge file doesn't stay live beside the Blueprint |
| [`task-lifecycle.md`](task-lifecycle.md) | Start commit, owner review, closing commit; no overwrite |
| [`handoff.md`](handoff.md) | Planning in one session and implementing in another: start approval, entry check, closing approval, independent review |
| [`runbook-not-readme.md`](runbook-not-readme.md) | A procedure goes to `runbooks/` and its row, not to the README |
| [`mixed-readme.md`](mixed-readme.md) | The health check reports a README that holds everything, and fixes nothing |
| [`task-context.md`](task-context.md) | The contract names the context its task needs, and nothing else |
| [`feature-removed.md`](feature-removed.md) | Removing a feature removes its document, its row, and its mentions in the same commit |
| [`selective-reading.md`](selective-reading.md) | In a project of realistic size, planning and implementing open only the documents the task needs |
