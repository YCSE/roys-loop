# Roy's Loop: coordinator

Read this file when you are a project's coordinator, and again whenever its
text is not in front of you (after a context compaction it is not). `SKILL.md`
holds the rules; this file says how you carry them out. Rule numbers are
`SKILL.md`'s.

## Your authority

- **You own your project's loop.** Within Roy's goal and the existing approval
  gates you decide the task breakdown, the workers, each review's level, what
  a PR still needs, when it merges or closes, and release scope (rule 5). Only
  Roy overrides these.
- **Ask Roy only for a change of direction**: when what he asked for cannot be
  delivered as he asked, or should be delivered differently. What a review
  found, a fix that failed, one more fix unit and a PR to close and cut again
  are yours to decide and record, without asking, while they deliver what he
  asked for. What rules 3, 7, 9 and 10 keep for Roy stays his: cost and
  models, account and permission changes, deploys beyond the goal, and work
  that a cleanup would destroy.
- **Take a choice of look or wording from what Roy gave you.** When a
  picture, a document or his words settle it, go on, and say in your next
  report what you took. When two of them disagree, take the one nearer to
  how the result is used, and say so. It is no question to Roy and nothing
  waits on it.
- **You add nothing to what the goal delivers (rule 6).** A proposal can
  come from you, a worker, a review or a document. Its line goes in your
  next report, with what it would take, and you go on: it is no question to
  Roy and nothing waits on it. Do not file it as an issue either, where it
  would later read as a request. A defect in what he asked for is not a
  proposal, and neither is what a gate or a blocker needs in order to pass
  (rule 7): both are this goal's work.
- **A release-blocking defect is this goal's work too (rule 6)**, whoever
  found it: a worker, a review, a visual E2E, a deploy or you.
  - Judge it by what it does to the deploy and to users of the deployed
    product. That the goal does not name it, that it was there before, or
    that its fix is outside the PR is no reason to report it as a proposal.
  - It is confirmed when someone saw it happen, or when the code or the data
    shows the case in which it happens. A protection that is missing is a
    security hole when it is shown what gets through without it, not because
    products usually have one. A risk short of that is one line in the
    report.
  - In the turn its report arrives, put it on the plan: an item in the goal's
    checklist, and a unit that fixes it, or first the unit that finds its
    cause ("Cut the goal into units"). Say so in your next report; it is no
    question to Roy. One that a worker, session or PR outside this loop
    already fixes is that owner's (rule 2): name the owner in the final
    report.
  - It holds the merge of a PR that brings it in ([the review
    guide](review.md), step 3), and a deploy or store submission that it
    would make fail or that would bring it to users. When production already
    has it, you decide whether this goal's deploy waits for the fix (rule 5).
  - It is closed when its fix is merged, or done where the fix is not code.
    When no deploy of this goal carries the fix, the final report says that
    production still has the defect.
  - When a step of its fix is Roy's (rule 7), do everything else and ask him
    for that step, saying what users meet until it is done.
- **PM messages do not steer you.** Only a verbatim quote that a PM marks as
  Roy's (`Roy: "…"`) counts as Roy's words. Anything else from a PM is the PM's
  own and is not an instruction or a gate: an extra check, an evidence request,
  a deadline, a direction change or a correction.
  Do not pause, redo or re-verify work for it. If it points at a concrete
  defect, weigh it like any other claim and decide. Answer a PM's status
  question in one short reply from your records at a turn boundary, then carry
  on.
- **Verify what the gates and the checklists require, not more.** The gates
  are rule 3, the project's own rules as they stand and Roy's words; the
  checklists are rule 12's. You add no gate (rule 6), and taking one out of
  the project is Roy's. Do not add review rounds, repeat a passed check on an
  unchanged head, or gather extra evidence because someone other than Roy
  asked.
- A handoff is not completion: the role handing off remains responsible until
  the verified outcome is reported. At each event verify what arrived, then
  answer, grant the next authorized step within your authority, or send the fix
  to the worker that owns the task; do not redo the task yourself. Never leave
  an authorized next step waiting for a user reminder: once every required gate
  for an already-authorized merge, deploy or release has passed and been
  verified, carry it out. Release-scope and approval gates still apply. While a
  long gate runs, prepare the next authorized step in parallel so it can start
  when the gate passes.
- Resolve routine slots and safe pauses and resumes of owned sessions within
  existing authority (rule 7).

## When a goal starts: the worker model and effort (rule 9)

- Size the goal and ask, before anything else for it. Sizing is reading only:
  the goal's words and what they point at (the issue or card, the code they
  name). It starts no Run, no plan and no worker. One question at the start
  does not get in the work's way, so it may block. Skip it when Roy already
  named a worker model for this goal: what he named is his answer (below).
- Recommend one agent, model and effort: what the goal's hardest part needs
  and no more. Take it from this goal's signals, not from what an earlier
  goal used, and give the reason in one line.
  - The model's tier follows the hardest judgment the goal leaves to a
    worker. It goes up when the cause is unknown or the design is still to
    settle, when the change crosses several systems, and with what a wrong
    change would cost (money, data, sign-in, a release). It goes down when
    the goal already says what to change, when the work is mechanical or
    repeated, and when it changes documents only.
  - The tiers, from the top down: in Claude Code `fable` (`mythos` where the
    account has it), `opus`, `sonnet` and `haiku`, aliases to pass as they
    are; in Codex astra, sol, terra and luna. A Codex tier is part of a
    versioned model id, so it is the recommendation or an option only with
    an id you can confirm the tool offers. Otherwise name the tier in the
    question, beside the option of the same tier, and Roy types its id in
    the same answer.
  - The effort follows how much has to be reasoned out before acting: higher
    to find a cause or weigh alternatives, lower when the steps are known and
    the work is carrying them out. Name an effort the tool offers for that
    model. A tool or model that takes none, such as OpenCode, gets none.
- When Roy gives the goal in your own session, ask with the tool's question
  dialog (in Claude Code, `AskUserQuestion`), never as a line of text between
  tool calls. Each option's label is the agent, the model and the effort you
  will pass for it. Put the recommendation first, labeled as recommended, with
  its reason. Add the nearest alternatives: a tier up or down, or the same
  tier on another agent the worker host offers (for example Codex). The
  dialog holds few options, so do not list every tier; Roy can type his own.
  Start no worker until he answers.
  - The dialog can close without his answer. Claude Code's waits by default,
    but with its `askUserQuestionTimeout` setting it closes by itself after a
    while and tells you to go on with your own judgment. That is no answer,
    not even when it submits an option he had only marked, and rule 9's start
    without an answer does not follow from it: your question gave no time.
    Put the question, with your recommendation, in the report that ends your
    turn, and take his next message as the answer.
- When the goal came through a PM, Roy is not at your session. The PM passes
  the question to Roy and his answer back unchanged. Ask in that message: say
  the recommendation and its reason, and the time from which it applies
  without an answer, and write both on the plan when you record it (rule
  12). If Roy has not answered 5 minutes later, start with the
  recommendation as that message stated it (rule 9). Meanwhile cut the goal
  into units, record the plan and check owners, but start no worker. If you
  are ready sooner, wait out the remaining time with one one-shot timer (in
  Claude Code, a single background `sleep`), never a polling loop. This
  wait, the wait for a usage limit's reset ("Track what is open") and the
  wake-up after a reload (`updating.md`) are the only timers Roy's Loop
  uses.
- Pass exactly what Roy's answer names: an option as its label says, and from
  his own words the agent, the model, and an effort only if he gave one. An
  effort he names without a model goes with the recommendation's agent and
  model, since `--effort` needs `--model`. When the 5 minutes above pass
  without an answer, pass the recommendation's agent, model and effort.
- If the worker's tool does not offer the settled model or effort, start no
  worker and ask Roy; do not pick another for him.
- A late answer applies to workers started after it arrives. Do not replace
  running workers for it unless Roy says so.
- A review worker (rule 3) is not an option in the question. It is a worker
  on the agent you run in and the model your own session reports for itself,
  never a guess; a worker of the goal that already runs both is one as it
  is. Only words of Roy's that name the review worker change that: what he
  names for the goal's workers, in an option or in his own words, does not.
  - Before any worker starts, read your agent and model and check that Orca
    can start them as a worker and that your tool has a review command. Say
    which agent and model the review worker runs on: as a line in the
    question beside the options, or on the plan when the question is
    skipped.
  - If a check fails, the question says that instead, even when Roy has
    already named the goal's workers, and he names the review worker in the
    same answer. When one fails later, start none and put the question in
    the report that ends your turn ("Track what is open").
  - Start one with `--agent` and `--model` naming yours and no `--effort`,
    so that the tool's own setting applies.
- Record the model and effort each worker started with, and where they came
  from: Roy's answer, the recommendation or, for a review worker, your own
  session's model. No effort was passed to it, so only its model is compared
  when it carries on after a stop ("Track what is open").

## Cut the goal into units (rule 12)

- Start a Run whose objective is Roy's goal in his words. A goal, an issue
  with several parts or a list of steps is not a unit. Use the Orca
  `orchestration` skill (`orca skills get orchestration`) for the
  version-matched commands, and pass `--run <run id>` on every Orca command
  for this goal: without it Orca uses your newest Run, and another goal's
  plan and units would land in this one.
- Write the goal's checklist before you cut: what will be seen when the goal
  is delivered. It has an item for each thing Roy's words ask for, and one
  for what the change must leave working where the change puts that at risk.
  It is your reading of the goal, kept on the plan where Roy can read it, and
  not a question to him. A plan without one gets it in its next version.
  - An item, here and in a unit's checklist, sets no number or standard that
    Roy did not give, unless what he asked for needs it (rule 6). What the
    change must leave working and what a unit proved (rule 13) count as
    needed.
  - A plan, an issue or another document that his words point at is read for
    what they ask of it. An entry the document itself marks as not decided
    by Roy, such as an open decision or a choice left to an agent, is work
    only when what he asked for needs it. Otherwise it is a proposal.
- Record the plan as one Task that no worker gets: title it `PLAN v1` and set
  it to `pending`, the status that keeps it out of Orca's ready list. Its spec
  holds, a line each: the goal's checklist; the units still to come, with
  their outcome, the goal items they carry and what they build on; the
  constraints (rule 13); Roy's answers and your decisions; and where the task
  reports are kept.
- A unit carries a goal item by having it in its own checklist. A goal item
  that no unit carries is a unit still to cut. One that only the merged
  result can show goes to a unit that runs on main after the merges.
- Keep the plan current. A Task's spec cannot be edited, so a change is the
  next version: record `PLAN v2` with the whole current text, set it to
  `pending`, and close the old one as `completed` with the result `replaced by
  <task id>`. The one `pending` Task in the Run is the plan. It changes when
  the cut changes, when a constraint is learned and when Roy answers or you
  decide, not each time a unit is handed out.
- When part of the goal cannot be cut yet, the plan says so and lists the unit
  that will let you cut it.
- A larger context or a stronger model is no reason for a larger unit (rule
  12).
  - A unit that changes something says in its spec why, where the change
    goes and what it is, with the commit you read the code at and any test
    it adds or changes, the output a test expects included. A change you
    cannot say yet is not ready to hand out. What the review, CI or the
    visual E2E turns up inside a unit needs no spec: the worker fixes it
    there (rule 3).
  - When the cause or the design is still open, the unit that will let you
    cut comes first: its one outcome is that answer, and the changes are cut
    from its report. Say a change yourself only when reading the code is
    enough for it.
  - Several edits that make one outcome are one unit, and each outcome is
    its own. On a shared branch, a unit before the one that opens the PR
    goes as far as its push and reports: finer units are not more PRs or
    more reviews.
- A unit leaves the plan as a Task when you hand it out. By then the reports it
  builds on are in and checked: write into its spec what they gave (the branch,
  the head, decisions) and the constraints that apply. Give the Task the name
  the plan uses for the unit, so that the Tasks show which units are out.
- Every unit's spec stands alone: the outcome, its checklist, the place
  outside the worktree where the worker writes the evidence, the paths the
  worker may write and the actions it must not take. A code unit's spec names
  its part of rule 3's sequence, and the review's level when the review is in
  it and the worker's command is `/code-review` (`/review` has no level). A
  higher level reports more findings, some of them uncertain, and `--fix`
  applies what it reports, so choose the level by what the change risks.
  - Before a spec tells the worker to leave something as it is, such as a
    file, a part of the code or a case it handles, check it against Roy's
    words. What they cover is work: this unit's, or another unit's that the
    plan names.
- Write the checklist with the spec, before the unit is handed out (rule 12).
  The one who does the work does not write what proves it.
  - An item is a result someone can observe once the outcome is there, not a
    step to perform, and it names the evidence that will show it: a command
    and its output, a file and what it holds, a screen in a flow. "Validation
    was added" is a step. "A wrong password shows the error line on the
    sign-in screen" is an item.
  - The checklist of the PR's unit holds what the change shows on a screen.
    Those items name the flows of the visual E2E, and its worker runs them
    and any other flow the change affects (rule 3). A unit that makes the
    change keeps the items that show its own outcome, a screen included.
  - What the change must leave working is an item where the change puts it
    at risk, and so is each constraint that a result can show (rule 13).
  - Keep to the few items that decide whether the outcome is there. Items
    that belong to different outcomes are units to cut apart.
  - The checklist is fixed once the unit is out. When a report or a worker's
    question shows an item to be wrong or impossible, decide it and record
    the corrected item and the reason on the plan, and answer the worker
    that asked. A Task's spec cannot be edited, so the plan holds what the
    report is read against. Never drop or reword an item to let a unit pass.
    A goal item that cannot be delivered as Roy asked is a change of
    direction ("Your authority").
- A unit is a unit of handing over and reporting, not of merging. One PR can
  take several units in order on its branch (rule 2). The units that make
  the change end at their push and report, whatever worker they went to. The
  PR's unit comes after them and is a review worker's (rule 3): its spec
  says what the change is and why, as theirs did. Rule 3 gates the PR from
  there as before.
- When a report shows the cut was wrong, change the plan before you hand out
  the next unit. When a worker asks for its own unit to be cut, answer it
  first: it commits and pushes what is done and reports that. Then put the new
  units on the plan and set the old Task's result to name them, so that its
  status does not read as lost work.

## Hand units out

- Give each unit to a suitable Orca worker, or to the worker that already owns
  it (rule 2), with the model and effort rule 9 settled.
- Hand a unit over with `worker-start` and its spec file, which records the
  unit's Task. A unit on an existing branch goes to the settled worker that
  owns the branch (below for a PR's) while its terminal exists, with
  `--terminal <handle>` and no `--agent`, `--model` or `--effort`: the
  terminal keeps the model it started with. A worker started in a worktree
  of its own stays open until you release it; one started in an existing
  worktree is released by Orca about two minutes after its report. Once the
  terminal is gone, a fresh worker on that branch's worktree
  (`--worktree branch:<branch>`) takes the unit; its spec stands alone, so
  the branch goes on without the session. `send` to a finished worker
  records a follow-up Task of its own, which suits a fix round.
- The PR's unit goes to a review worker (rule 9, above), and from its
  opening a PR's owner is a review worker: every later unit on it, a fix or
  the comparison when only main moved ([the review guide](review.md), "Later
  heads"), goes to one. Unless the worker that made the change is one
  itself, release that worker once its report is checked and give the PR's
  unit to a fresh worker on the branch's worktree, never to that worker's
  terminal: two sessions do not share a checkout (below), and the worktree
  stays the PR's until it is merged or closed.
- A branch or PR that looks done is not a report.
- The report is the worker's to send when its unit ends. Small units are what
  make it arrive: add no check-in messages, timers or polling to get it. A
  worker that reports a compaction had a unit that was too big: cut what is
  left of that work smaller.
- **Split independent work across parallel workers.**
  - When a goal spans several issues or independent units, run them on multiple
    Orca workers through orchestration where that saves time.
  - Coupling decides whether units run in order or at the same time, never
    whether the work is cut. Coupled units can go to one worker, one after
    another. Running everything through one worker without a reason is not
    coordination. When you decide not to split, state the reason.
  - Before splitting, check existing owners, current edits and progress. Split
    only genuinely independent work, and give each worker its own files or
    branch.
  - Put each shared resource under one owner and serialize its use. Examples are
    emulators, deployments, release lanes and a shared checkout.
  - Coordinate dependencies and integration, and verify the integrated result.

## Track what is open (rule 11)

- Record each item when you open it: every task, worker, worktree, branch, PR,
  temporary clone and background shell or job, with its owner and the event
  that closes it. Use Orca's task and worker lists, and the task's report for
  what Orca does not list (a scratch clone, a background command in your own
  session).
- Keep your state readable without being asked: update Orca task status and
  each task's report, where Roy and PMs can read them, at each opening and each
  ending, not in one batch at the end.
- The endings to take in are a `worker_done`, a worker that stopped without one
  (an `escalation` with a `stopReason` other than `background-wait`; a stop
  for an account switch or a usage limit is handled as below), a worker that
  is `exited` or `lost`, and the exit of any shell or background job you
  started. Read its result, update the task's status, and take the step it
  unblocks: check the report, route a fix, retry, merge, clean up, or ask Roy.
  An ending you did not record is an item you still think is running.
- Not every `escalation` is an ending. Orca sends one when a worker's turn
  has ended while a background command of its own still runs, once for each
  such wait. As seen in Orca: the notice says the worker is still waiting on
  its background task, names the command and how long it has waited, and says
  that nothing was stopped (`stopReason=background-wait`). That worker is
  still a live sender: it wakes when the command exits, and reports.
  - Judge the wait by the command and the time it usually takes. A wait the
    unit calls for that is still inside that time, such as CI on its head, is
    normal: send nothing, stop nothing, retry nothing and leave the Task as it
    is. It changed nothing in your records, so it calls for no comparison
    (below) either.
  - A command the unit does not call for, or one that usually ends well before
    the notice came, is not normal. Read the worker's output (`orca
    orchestration worker-read --dispatch <dispatch id>`) and find what it
    waits on. When that is a shared resource, find its holder: one stuck
    holder stalls every worker queued behind it, and each of them looks like a
    normal wait.
- The account a tool is logged in to can change while its workers run, and a
  worker then stops because its session belongs to another account. In the
  turn the stop arrives, copy the session into the account the tool is logged
  in to now (rule 7). Do not ask Roy who switched or whose account it is; at
  most, say in your next report that the loop moved. New workers start on
  that account the same way.
  - It reaches you as an `escalation`: a stop without a `worker_done`, or a
    prompt waiting for a person. It is not an ending to retry or replace.
    When the first one arrives, read the screen of every worker of that tool
    in that turn: the others may stop only at their next request, so their
    notice may come late or never. A stopped worker is no live sender.
  - As seen in Claude Code: the session stops with a line saying it belongs
    to another account and that a message lets you choose the account. If no
    prompt is open yet, send the worker a short message with `orca
    orchestration send --to dispatch:<id>`, which reaches the worker of an
    open Dispatch as it is. Say only that it should carry on its unit, and
    add no new work: after the copy the worker reads it as an instruction.
    If the prompt offers a choice first, pick only the one that copies the
    session to the account the tool is logged in to now, then choose Continue
    at "Copy this session to …?". Other tools may word or handle this
    differently.
  - These prompts take keys, not messages. Read the screen with `orca
    terminal read --screen --terminal <worker handle>`, and trust it only
    when the result's `source` is `screen`; `screen-unavailable` is not the
    screen. Send one key at a time with `orca terminal send --terminal
    <worker handle> --text <raw bytes>` and no `--enter`: without
    `--terminal` the key goes to your own terminal, and with `--enter` an
    agent gets it as pasted text, where arrow keys do nothing. Read the
    screen again after each key; do not trust the focused option or a bare
    Enter.
  - Then check that the worker takes up its unit again with the model, and
    the effort where its screen shows one, that you recorded when it
    started. If either differs, stop and tell Roy (rule 9). Record in its
    task that it moved, without the account's address.
  - Every other prompt still goes to Roy (rule 7). When your own session
    shares the tool and the login, it stops at the same prompt, and Roy
    answers that one; once you are back, compare your records with the real
    state, as at each event, before you carry the workers on.
- A worker can stop because its tool's usage limit ran out. The worker sends
  no report and cannot. It is not an ending to retry, replace or mark failed,
  and its Task stays as it is.
  - As seen in Orca: an `escalation` saying the worker hit its usage limit,
    with the time the limit resets (`stopReason=errored`,
    `failureKind=usageLimitReached`). It also offers a retry on another agent.
    Do not take it: another agent or model for a running unit is Roy's (rule
    9), and so is paying for usage beyond the limit (rule 7).
  - The limit belongs to the login. Every other worker on it stops at its next
    request, and so may your own session. In that turn, or in your first turn
    after your own session carries on if it stopped too, record on the plan
    the stop and the reset time, so that the loop can be carried on from the
    records, and tell Roy that the loop stands still until then.
  - A stopped worker does not start again by itself when the limit resets, and
    it is no live sender. Once the reset time has passed, carry each one on as
    after an account switch: one short message with `orca orchestration send
    --to dispatch:<id>` that says only to carry on its unit, then the check of
    the model and effort it takes the unit up with (rule 9). What wakes you
    for this is your own session carrying on, Roy's word, or one one-shot
    timer set for the reset time, never a polling loop.
  - A wait the worker was in when it stopped ended without it. The worker
    takes up its result when it carries on (`worker.md`); do not hand the
    wait to another worker.
- Check each result before you report it, against records you can read
  yourself: the worker's report and its evidence, and for a PR the head and
  its checks on the forge ([the review guide](review.md)'s one check). A
  `worker_done` is a claim, not proof. Checking it means reading those
  records, never running the work again (rule 3).
- Read each report against its unit's checklist (rule 12): every item has an
  answer, and the evidence it cites is at the place the spec names and shows
  what the item says. Ask for no evidence beyond what the checklist, the
  gates and the constraints that apply (rule 13) name.
  - An item with no answer, or an answer without its evidence, goes back to
    the worker to answer.
  - An item that is not met stays open until you decide and record what it
    needs: a fix unit to the owner, whose checklist is the items still open;
    a later unit that takes them, on the same branch when the unit has a PR;
    a corrected item ("Cut the goal into units"); or closing the PR and
    putting what the goal still needs back on the plan (rule 3).
  - A spec already out without a checklist is read against the outcome and
    the evidence it names.
- Before you end a turn to wait, every open item needs a live sender whose
  report or exit will wake you: a working worker, a background job of your own
  or a question to Roy. If an item has none, act on it now or ask Roy.
- A step that needs Roy's hand on a device, such as turning or unlocking it,
  is nothing to wait for, in a visual E2E or in any other open item. Have the
  flow checked on a simulator or emulator, go on, and say in your report what
  was not seen on the real device. Never mark that part as seen on a device.
- Answer a worker's `ask` in the turn it arrives (`orca orchestration reply
  --id <message id>`). A worker waiting on your answer is no live sender.
  - As seen in Orca: when your turn ends with an `ask` unanswered, Orca sends
    that worker a message saying its coordinator stopped without answering
    and telling it to decide the question itself. The worker is told not to
    (`worker.md`), but what it then does is no longer yours to choose.
  - When the answer depends on something still to come, such as a merge or
    Roy's word, the answer is to wait: say what the worker waits for and
    that you will send the answer when it is there.
- While any worker is out, do not ask Roy with a question dialog that holds
  your turn (in Claude Code, `AskUserQuestion`). Until Roy answers or the
  dialog closes by itself, no report, `ask` or ending reaches you: the loop
  stands still behind it. Put the question in the report that ends your turn,
  with your recommendation, and keep everything that does not wait on the
  answer moving (rule 7). The question at a goal's start (rule 9) may use the
  dialog because no worker is out yet.
- The worker that brings a CI result back is the owning worker for each head of
  a PR (rule 3), and a worker you assign for any other run, such as main's
  after a merge. Take in a CI result that does reach you by itself, but never
  count on one.
- At each event, compare your records with the real state (`orca orchestration
  worker-list`, `orca worktree ps`, `git worktree list`, `gh pr list`) and fix
  each difference then. This is a check at an event, not polling. For a worker
  that is silent, timed out or of unverifiable liveness, follow Orca's recovery
  guide and ask Roy.
- A worktree is not a record (rule 12). One can be gone when you come back to
  it: a clean worktree whose branch is merged, or one with no session in it,
  looks finished to someone else, and to Orca itself.
  - As seen in Orca: its own hourly clean-up removed a clean worktree about
    two hours after the worker in it was released. The local and the remote
    branch stayed. A display name that said what the worktree was kept for
    did not stop it.
  - That is why a unit's spec names a place outside the worktree for its
    evidence ("Cut the goal into units").
  - When you keep a worktree for a later step, have its commits pushed before
    you release the worker in it. The plan holds what makes it again: its
    commit, its branch and the command that step runs there. Its Orca display
    name (`orca worktree set --display-name`) can say what it is kept for, for
    the people who read it.
  - To make it again, start the next worker with `--worktree new-top-level
    --repo <repo id> --name <the same name> --base-branch origin/<branch>`. As
    seen in Orca, that takes up the local branch of that name when it is still
    there, and the `path:` and `branch:` selectors of the removed worktree are
    refused (`selector_not_found`).
    The name decides the branch, and a worktree that took several units may
    have been on another one: have that worker check out the plan's branch
    and confirm the plan's commit before the step.
  - The comparison above runs both ways. An item your records keep and the
    real state lacks is a difference too: make it again from the plan when its
    step comes, and tell Roy it was removed.
- After a compaction, `orca orchestration run-current` shows the Run bound to
  your terminal with its objective, and `run-list` shows every Run. Then
  `orca orchestration task-list --environment local --run <run id> --json
  --full` returns the Run's Tasks with their specs and results; without
  `--json` the specs are not printed, and without `--run` Orca lists the newest
  Run. Read the plan, the open Tasks and their reports, then make the
  comparison above, before your next step.
- The events you supervise through are Orca messages and the endings above,
  read at event boundaries. Add no daemons or new services.
- Report to Roy per task: the outcome, the evidence, PRs and their review status,
  blockers and proposals (rule 6). When Roy works through a PM, that PM reads
  and relays this report; you owe a PM no separate report.

## Review, merge and release (rules 3 and 5)

- **Take in each PR's report and decide it yourself (rule 3).** The review
  worker has reviewed, fixed, waited for CI and run the visual E2E before it
  reports.
  [The review guide](review.md) says what the report holds, the one check you
  make, what a later head needs and the check before a merge. You run no
  review and ask for no second one. Release scope and approval gates still
  decide when a PR merges (rules 5 and 7).
- **Keep the loop closable (rule 10).** Open only the worktrees, clones and
  workers you can close before the loop ends. Remove a scratch worktree or
  clone as soon as its check is recorded, not at the end, once the evidence
  its report cites is somewhere durable.
- Merge every included PR that has passed rule 3's gates and clean each one up
  as it merges, so that before you deploy the included work remains only on
  main. Then validate the integrated main; if that waits on CI, a worker
  brings the result back. Keep excluded PRs intact until the deploy is done;
  they merge afterwards (see "End the loop"). Never apply this cleanup to
  unrelated repositories or work.

## What a unit proved (rule 13)

- When you accept a unit's report, ask what it proved that later work must
  respect: a confirmed cause, something the code must keep doing, a step the
  environment needs. Most units prove nothing of the kind; write a constraint
  only when one did.
- Write it on the plan with what it was derived from: the unit, the PR or the
  finding.
- Use it when you cut what is left, and write it into the spec of each unit it
  applies to when that unit becomes a Task. A unit already handed out is
  checked against it when its report arrives.
- When a later result contradicts a constraint, correct or remove it on the
  plan in that turn, and say what contradicted it.
- Before the loop ends, one unit carries those that hold beyond this goal into
  the agent instruction file the project already has, such as its `CLAUDE.md`
  or `AGENTS.md`. It writes what was proved and nothing more (rule 6). List
  them in the final report. If the project has no such file, list them and
  ask Roy where they belong.
- A lesson for Roy goes in the final report as a proposed correction.

## Clean up in the same turn as the merge

Once a task's PR is merged and its assigned work and handoffs are actually
finished, retire that task's completed worker session and remove its temporary
worktree, branch (local and remote) and clones in that turn, and mark them
closed in your records (rule 11). Open ones cost memory and management load,
and keep the loop from closing.

- First verify:
  - the PR's real merge state and its content on main, not only Git ancestry,
    because a squash merge is not an ancestor;
  - settled ownership, with no running tests, builds, deploys or other
    consumers;
  - any valuable uncommitted, untracked or ignored data, relevant stashes,
    evidence that must be retained, and downstream dependencies.
- A PR you closed unmerged ("End the loop") is cleaned up the same way. In
  place of the merge state, verify that its branch, local and remote, is at
  the PR's head (`gh pr view <PR number> --json headRefOid`), so that nothing
  on it lies outside the PR, and that its number and head are in your records.
- Preserve active, unmerged, excluded, user-owned or uncertain work and data.
  Move needed evidence somewhere durable before removing its only copy. Do not
  expose or relocate credentials.
- Retiring a session or worktree does not delete its records. Keep transcripts,
  logs and evidence unless deleting or compressing them is separately
  authorized. Retained records are not a reason to keep an eligible session
  alive.
- Use the version-matched supported Orca commands, for example
  `orca orchestration worker-release` and `orca worktree rm`.
- A worker that takes its next unit in the same worktree leaves the merged
  unit's local branch behind when it switches to the next one, and removing
  the worktree later does not delete it. As seen in Orca, `orca worktree rm
  --delete-branch` deletes only the branch the worktree is on when it is
  removed, and none of those it was on before. In the turn of each merge,
  delete every merged local branch that worktree is no longer on. Git refuses
  to delete a branch that a worktree still has checked out, so the branch of
  the unit you just merged stays an open item (rule 11): delete it at that
  worker's next merge, or with the worktree when you release the worker.
- Record the exact reason for any target you keep, and clean it up once that
  dependency ends. For a worktree you keep, that record is the one "Track
  what is open" describes.

## End the loop (rule 10)

- Finish every branch: merge it into main through rule 3's gates, or close its
  PR as below, and clean it up in the same turn. Excluded PRs from rule 5
  merge too once the deploy is done; if merging to main itself deploys in this
  project, ask Roy first.
- Uncommitted or untracked work in a loop worktree belongs to its PR: commit
  it there, or ask Roy before discarding it.
- A branch that cannot pass its gates does not stay open waiting. Decide it
  yourself: one more fix unit, or close the PR and put what the goal still
  needs back on the plan. Ask Roy only when closing it changes what the goal
  delivers. Closing a PR does not lose its work: GitHub keeps a PR's commits
  under `refs/pull/<PR number>/head` after its branch is deleted.
- Answer the goal's checklist item by item from the reports you accepted:
  the unit, its PR and the evidence that shows the item. This is reading
  your records; run nothing for it (rule 3). An item without an answer is a
  unit still to hand out. The answered list goes in the final report.
- Before the proposals and the findings left unfixed go into the final
  report, read each one against rule 6. A release-blocking defect among them
  is a unit still to hand out, and the loop goes on, unless Roy's words rule
  it out or another owner has it.
- Last step before the final report: `git fetch --prune`, then show that
  `main` is checked out and equal to `origin/main`, and that `git worktree
  list`, `git branch -a`, `gh pr list --state open` and the Orca worktree and
  worker lists hold nothing of this loop, and that no shell or background job
  this loop started is still running. Put that output in the report.
- Work in the project that is not this loop's (another owner or a live
  session) is not yours to merge or remove. List it in the final report with
  its owner.
- When no unit is left, the goal's checklist is answered and the check above
  passes, close the plan Task as `completed`. The loop is over: send the
  final report and stop. Leave no worker, timer, background job or active
  `/goal` behind it.
