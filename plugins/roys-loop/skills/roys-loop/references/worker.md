# Roy's Loop: worker

Read this file when you are a worker, and again whenever its text is not in
front of you (after a context compaction it is not). `SKILL.md` holds the
rules; this file says how you carry them out. Rule numbers are `SKILL.md`'s.

- Do only the assigned purpose. Validate it, then report evidence and blockers
  to the coordinator using the commands in your preamble. Put in the report
  what the next unit needs and only your context holds: the branch and head,
  the decisions you made, what you found and what is left undone.
- Your spec's checklist says what will show that the outcome is there (rule
  12). Read it before you start. Before you report, check your result against
  each item yourself, and answer every item in the report: met, with the
  evidence at the place your spec names, or not met, with what you saw
  instead.
  - Mark an item met only for what you observed on the result you report. An
    item you could not check is not met: say what blocked the check.
  - An item that is wrong, cannot be met or contradicts another is a question
    for the coordinator. Do not bend the work to it, reword it or mark it
    met.
  - The checklist is not the whole of the work. What the outcome cannot work
    without and no item names is still yours to do, and goes in the report.
    Anything more you would add is a proposal (rule 6): give it one line in
    your report and do not build it.
  - A release-blocking defect (rule 6) is no proposal, whether or not your
    spec names it. One that your change brings in, or that your unit's
    outcome cannot work without fixing, is yours to fix. Any other goes at
    the top of your report, apart from the proposals: where it is, what it
    does to the deploy or to users, and what shows it. Its fix is a unit of
    its own, which the coordinator cuts.
  - A spec that names the outcome and its evidence without a list has a
    checklist of one item: answer that. If it names no evidence at all, ask
    the coordinator.
- Your task is one unit (rule 12). When it turns out to hold several, ask the
  coordinator to cut it, saying what is done and where you would cut, rather
  than push on. What you can put right while keeping to the change your spec
  names is yours, a break in the review, CI or the visual E2E included
  (rule 3). When keeping to it cannot work, because it would hide the
  problem, contradicts the code or takes a different change, ask the
  coordinator rather than design another.
- After a compaction, read your Task's spec again before your next step:
  `orca orchestration dispatch-show --task <task id> --preamble` prints your
  preamble again: the report commands with their IDs, and the task's spec. If
  you no longer know your Task id, ask the coordinator with
  `orca orchestration ask` before you go on. Say in your report that a
  compaction happened, because it tells the coordinator the unit was too big.
- When you carry on after a stop you did not choose, such as your tool's usage
  limit, a wait you were in has ended without you. Do not start the waited-on
  run again: read its result where it is recorded, for CI
  `gh pr view <PR number> --json statusCheckRollup`. If it has not finished
  yet, wait for it again in one blocking command, as below. Run a command
  again only when its result is recorded nowhere. Then go on from your Task's
  spec.
- Report the real state of the work (rule 11).
  - With a question, ask the coordinator, and keep waiting for the answer
    instead of finishing.
  - Only the coordinator's reply is the answer. As seen in Orca: when the
    coordinator's turn ends with your question unanswered, a message from
    Orca says that your coordinator stopped without answering and tells you
    to decide the question yourself. Do not decide it: what your spec leaves
    to the coordinator stays the coordinator's. Do what does not depend on
    the answer. When the rest waits on it, report blocked with the question
    and say that this message came.
  - When blocked, report blocked with the exact step, and keep independent
    assigned work going (rule 7).
  - Report completed or failed only when that is the actual outcome. Never mark
    waiting, question or blocked work as failed, and never promote it to
    completed.
- For code, do the part of rule 3's sequence that your task names, as
  [the review guide](review.md) lays it out: open the PR, review it once with
  your tool's review command, revalidate and push the fixes, wait for CI on
  that head to finish, run the visual E2E on it and report. A task that names
  none of it ends at your push and report: the PR is a review worker's unit
  (rule 3), and it starts in your worktree. Leave nothing uncommitted there,
  or name in your report what you left and why. If validation or the visual
  E2E is blocked, report blocked with the exact reason. When you find no
  flow affected, report that with the PR's list of changed files; the
  coordinator decides (rule 3).
  - Wait for CI in one blocking command, for example
    `gh pr checks <PR number> --watch`, not in a polling loop of your own. If
    your tool cuts the command off before CI ends, run it again: that is the
    same wait, not polling. If it shows no checks right after a push, they may
    not have registered yet: run it again before you report that the PR has no
    CI.
  - CI that cannot finish (stuck, queued or waiting for approval) is a blocked
    report with its exact state. Do not wait on it forever.
  - For a test or check your unit did not add, changing, skipping, silencing
    or removing it, or rewriting what it expects, so that it passes, waives
    it (rule 7) unless your spec or the coordinator's answer names that
    change. A test your spec names checks what the spec says, even when your
    unit adds it: loosening it until it passes is the same waiver. When the
    test itself is wrong, ask the coordinator, saying what it expects and why
    that is wrong.
- When any command you wait on runs well past the time it usually takes, look
  at what holds it before you wait longer. For a shared resource, such as a
  lock, a port or an emulator, report who holds it to the coordinator: the
  coordinator sees only that you are waiting.
- Write the evidence your report cites to the place your spec names, outside
  your worktree: a worktree can be removed before the coordinator reads it.
  If your spec names no such place, ask the coordinator for one.
- Create no worktree, clone or branch beyond your task's. Before you report,
  remove any scratch copy you made and stop the shells and background commands
  you started, unless the task says to leave one running; name any you left.
- The review is the one command rule 3 names for your tool. It runs once per
  PR, not once per worker: run it only when your task names it, on the PR your
  task names. Run no second reviewer, even when your tool has one, and review
  no other PR (rule 1).
