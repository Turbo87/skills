---
name: pause-after-commit
description: Pause after each commit with a 100-200-word plain-language handoff so the user can review before work continues. Use only when explicitly invoked.
disable-model-invocation: true
---

# Pause After Commit

When explicitly invoked, apply this workflow after every subsequent successful commit in the current task, including amendments, until the user changes or cancels it. This skill does not itself authorize committing or publishing changes.

## Hand off the committed change

After a commit succeeds, verify its identity and contents and report whether it is local or pushed. Provide a 100-200-word plain-language summary of that commit, not the entire project or a chronological account of the work.

Explain what changed, why it matters, and the resulting behavior. Include the relevant validation outcome and any material limitations. Point to the most useful files or diff locations for review without reciting every implementation detail.

Highlight anything the user should specifically examine, especially assumptions or design choices they have not explicitly agreed to, behavior changes, tradeoffs, and unresolved concerns. Clearly distinguish an agent-selected assumption from a user-approved decision. If nothing needs special attention, say so briefly rather than inventing a concern. A summary does not substitute for approval needed before making a consequential choice.

If a pre-commit review is also active, fold its concise findings and dispositions into this handoff. Keep the prose within the requested word range without padding or hiding important limitations.

## Pause for the user

End the turn after the handoff and state that you are waiting for the user's review. Do not begin the next implementation slice, edit files, amend the commit, create another commit, or publish changes while waiting. Do not leave subagents implementing later work in the background across the pause.

Wait for an explicit user response. Elapsed time, silence, and prior approval of the overall plan do not authorize continuing past this checkpoint. A question about the commit calls for an answer, not automatic continuation. Requested corrections authorize that correction work, followed by another handoff and pause if it produces a commit. An instruction to continue authorizes the next slice, which must pause again after its commit.

Keep remaining work visible when there are further planned slices. If the task is complete, say so while still leaving the committed result available for review.
