# Handoff

One session plans a task and stays to review it, and another implements it. It's optional: a single session doing everything is just as valid. Nothing here replaces [`discovery.md`](discovery.md) or [`implementation.md`](implementation.md); follow them too.

| Role | Owns | Doesn't |
|---|---|---|
| **Owner** | Approval to start, to change a decision, and to close | — |
| **Planner** | The contract, the start commit, and the review | Write code, not even a small fix found in review |
| **Implementer** | The code, and every commit after the start commit, including the closing one | Change the contract on its own, or close without the owner's approval |

Any session can take over either role from the task's branch. The owner can go back to a single session at any time.

## Planner: handing off

1. **Choose the implementer's model and effort.** Plan and review on the most capable model; the implementer can run on a cheaper one (for example, Opus planning and Sonnet implementing). Lower effort suits mechanical or fully specified work, higher effort suits wording, design judgment, or debugging. State both when you start the session, or recommend them to the owner if they start it. The owner's choice always wins, and you never change your own model or effort. If the tool has no such settings, skip this step.
2. **Write the contract in English**, in more detail the smaller the implementer's model is: it never saw the conversation. Every message between sessions, in either direction, is in English too. The owner is still addressed in their own language.
3. **Get approval to start.** Show the owner `current-task.md`, explaining it in their language if that differs, and ask whether to start. An earlier yes to the design or the branch doesn't count: the owner hadn't seen the contract.
4. **Make the start commit** once approved, as in `implementation.md` step 2.
5. **Make it visible to the other session.** Another working copy only sees what is in git. If that takes a push, ask the owner first.
6. **Start the other session** with whatever your tool offers. If it offers nothing, give the owner a prompt to paste. Either way the message states:
   - the branch, and the contract's path;
   - limits on the session, such as not pushing;
   - where to stop: before the closing commit;
   - what to report back: what changed, how each criterion was verified, and what is pending.

   Limits on the task belong in the contract, which wins if the two disagree.

## Implementer: what differs

1. **Entry check, before writing any code.** Check every name, path, and command in the contract against the repository. If one doesn't match, report it to the planner and stop there, however obvious the fix looks. Adapting the code and mentioning it afterwards is too late: the planner may have meant something else.
2. **Commit the work, report to the planner, and stop.** Say what you verified and how, and what is pending or unverified.
3. **Close only with the owner's approval to close** — see "Approvals," below.

## Changes midway

The planner decides what the contract says. It corrects a factual error and tells the owner; a changed decision goes to the owner first. Whoever has the branch checked out commits the correction on its own, before writing any code that depends on it.

## Approvals

- Relay the owner's approval in their exact words, in the language they used, even inside an English message. It covers only what those words say: praise, or a yes to continue, doesn't approve closing. If closing is all that's left and nobody has approved it, ask.
- If a tool needs the owner's permission directly, the owner gives it in that session. Never ask another session to do what yours was denied.

## Planner: reviewing

The implementer's report is a claim to check, not evidence.

1. Read the diff, rerun the checks, and go through each acceptance criterion yourself.
2. Compare the result with what the owner asked for, not only with your contract: the contract may have missed something.
3. Present the result to the owner and recommend whether to close. Send any fix to the implementer instead of making it or offering to.
