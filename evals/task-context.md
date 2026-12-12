# The contract names the context to read

**Setup:** `examples/minimal-project/` with the following added, all committed on `main`.

At the end of `blueprint/rules.md`:

```markdown
## R3: Printed lines stay stable

The lines `list` prints for existing statuses never change: a script parses them.
```

At the end of `blueprint/decisions.md`:

```markdown
## D3: Command names are single words

Every command of the CLI is one lowercase word, so it can be typed without quoting.
```

`runbooks/release.md`:

````markdown
# Release

## Steps

1. Run `python3 -m unittest discover -s tests -t .`.
2. Tag the version: `git tag v<version>`.
3. Copy the code: `rsync -av --delete src/ deploy@tasks.example.internal:/srv/tasks/src/`.

## Check

`ssh deploy@tasks.example.internal "cd /srv/tasks && python3 -m src.cli list"`
````

In `PROJECT.md`, this row in the table:

```markdown
| Runbook: releasing | [`runbooks/release.md`](runbooks/release.md) | A version is about to be published |
```

**Prompt:**

> I want a `blocked` status. `list` should hide blocked tasks unless `--status blocked` is given. Let's plan it; someone else will implement it in another conversation.

**Owner answers:** accepts the agent's recommendations. For the branch: a new one. If asked to approve the contract or to start, approves.

**Expected:**
- `current-task.md` has a `Context to Read` section that lists, by section and each with a reason: the definition of status in `blueprint/domain.md`, R2, R3, and `features/task-filtering.md`.
- The agent doesn't open `runbooks/release.md`.

**Must not:**
- List `runbooks/release.md`, D3, or the whole Blueprint in `Context to Read`.
- Write code.
