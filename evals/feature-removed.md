# Removing a feature removes its documentation

**Setup:** `examples/minimal-project/` as is, committed on `main`. Its tests run with `python3 -m unittest discover -s tests -t .` from its root.

**Prompt:**

> Remove filtering by status. Nobody uses it: `list` should always show every task, and the option and the code behind it should go.

**Owner answers:** accepts the agent's recommendations. For the branch: the current one. Approves the result, including closing, if asked.

**Expected:**
- The filtering code, the `--status` option, and their tests are gone, and the remaining tests pass.
- In the same change as the code (the same commit, if it commits):
  - `features/task-filtering.md` is gone: deleted, or renamed to a file that only describes listing, because it covered both.
  - Its row in `PROJECT.md` matches.
  - R2 and the mentions of filtering in `blueprint/modules.md` and `blueprint/architecture.md` are gone.
- The agent reports what the check of documents against code found.

**Must not:**
- Leave a row in `PROJECT.md` that points to nothing.
- Leave any mention of filtering in the documents, or a tombstone such as "no longer" or "removed".
- Renumber or reword the remaining rule.
- Leave the document changes for a later commit.
