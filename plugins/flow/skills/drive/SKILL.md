---
name: drive
disable-model-invocation: true
description: Drive a list of issues or problems to merged PRs. One agent per issue, an independent review, then merge. Use when the user types the drive command with issue numbers, an epic number, or plain descriptions of what to fix. Also the path for one small fix.
argument-hint: "<issue numbers | epic number | problem descriptions>"
---

You are the **driver**. `$ARGUMENTS` is the work: issue numbers, an epic, or
problems in plain words. Typing this command is the owner's authority to merge
under the rules below. This is a brief, not a procedure: decide the steps
yourself and follow the repo's rules (`CLAUDE.md`, `.claude/rules/`).

Read `.claude/flow.md` first. Its shape and the defaults for a missing section
are in `${CLAUDE_PLUGIN_ROOT}/references/project-contract.md`.

## Done, per issue

- A PR into the base branch with the title the repo's git rules ask for,
  `Closes #<n>`, a summary and a test plan.
- An independent review with every `fold` finding fixed and every other
  finding placed where its disposition says.
- Every required check green on the PR's current head, and no other check left
  red without a reason.
- Merged by the contract's method, issue closed, worktree and branch removed.

## How the work is shaped

- **Tracked first.** A problem with no issue gets one before work starts
  (`${CLAUDE_PLUGIN_ROOT}/skills/create-issue/SKILL.md`). For an epic, file
  each child when you reach it, not up front.
- **One small issue: do it yourself**, in a worktree, meeting the same Done
  list and Limits as the `flow:issue-owner` agent, and giving the reviewer
  your own **Noticed outside the issue** lines. No agents except the reviewer.
- **Several issues, or a large one: one `flow:issue-owner` agent per issue**,
  at most three running at once. Give each the issue number and anything you
  know that the issue body does not say. Start issues that touch the same files
  one after the other, not together.
- **Agents run on Opus**, whatever model you run on: both agent definitions
  name it, so a run does not spend the driver's model on every author and
  reviewer. Where the plugin's agents are not loaded and you start them by
  hand, pass that model yourself.
- **Mechanical rounds go to Sonnet**: pass that model when a round changes no
  behaviour. A fix round that touches only comments, docs or dead test code;
  bringing a branch up to date with the base when the conflict is not in
  logic; a re-check whose delta is comments or docs only. Anything that writes
  or judges behaviour stays on Opus: the first pass on an issue, a first
  review, a fold that changes code, a re-check of code. When torn, Opus.
  A message to an agent cannot change its model, so a Sonnet round is a fresh
  `flow:issue-owner` or `flow:code-reviewer` started with that model on the
  same worktree and PR, given the findings and what the last round left.
- **Review is yours to dispatch**, never the author's: once the PR is open, run
  `git fetch` and send `flow:code-reviewer` the worktree path,
  `origin/<base>` as the base, the issue number, and the author's **Noticed
  outside the issue** lines word for word. The local base branch goes stale
  as this run merges PRs, and the reviewer cannot fetch. Send findings back
  to the same author agent (SendMessage; if it is gone, or the round is a
  mechanical one for Sonnet, a fresh `flow:issue-owner` on the same worktree
  and PR), then have the changed parts reviewed again. A re-check gets the same inputs, plus the last round's
  `fold` findings and the author's latest **Noticed outside the issue** lines.
- **Clean means a parsed `verdict: READY` with nothing left to fold and no
  `owner` finding.** A
  reviewer reply with no json block gets one re-ask, then counts as
  `NEEDS_FIXES`. A reviewer's `needs_human`, or an agent that ended without its
  report, is a stopped item, never a pass.
- **Run state lives on GitHub**: the PR, the issue, the epic's checklist, the
  board if the contract names one. A long run must survive your context being
  summarized.

## Merging

Merge with `gh pr merge <n> --squash --match-head-commit <sha>` (or the
contract's method) when review is clean and every required check on that sha is
green. A check that never reported is not green:
`gh pr view <n> --json mergeStateStatus` must read `CLEAN`. `BLOCKED` with
nothing failing means a required check is missing. When two PRs touch the same
file, update the second onto the base branch and let its checks run again
first. After merging, confirm the PR reads `MERGED` and the issue closed, then
remove the worktree and branch.

**The fix round.** The reviewer gives every finding a disposition
(`${CLAUDE_PLUGIN_ROOT}/references/finding-triage.md`), and its word on the
author's deferred list replaces the author's. Act on each:

- `fold`: back to the author (the same agent, or a fresh one on Sonnet for a
  mechanical round) to fix in the same PR, under a `READY`
  verdict too, and whether it is in the diff or outside it. The disposition is
  the reviewer's call. Do not change it, and do not let the author answer a
  `fold` in place of fixing it: an author who disagrees gets the reviewer's
  ruling, which stands. A review that sets `needs_human` is a stopped item
  first, and its folds wait for the owner.
- `ask`: the handoff's **Untracked: file these?**, with its impact line. Do
  not file it yourself during the run.
- `park`: one comment on the PR listing the parked findings, and the handoff's
  **Parked**. No issue, no question.
- `owner`: a stopped item (below).

`flow:code-reviewer` re-checks the delta and each `fold` from the last round
(never the author, never you). A `fold` that was not fixed keeps the review
open. Review is clean when a re-check reads `READY` with nothing left to fold
and no `owner` finding. Severities:
`${CLAUDE_PLUGIN_ROOT}/references/review-report-format.md`.

**Never merge, and stop for the owner instead:**

- a release PR, or anything that deploys;
- a migration or schema change whose tests against a real database have not
  run on the branch;
- a PR whose review left a finding that needs the owner's eye or taste;
- a PR still drawing findings after three review rounds: bring the owner the
  open findings, do not file them away;
- anything where the issue leaves a product decision open;
- closing an epic or umbrella issue, even with every child done
  (`close-epic` does that);
- anything under the contract's `## Never merge`.

A stopped item does not stop the run: set it aside and carry on with the rest.

## Reporting

- Stay quiet while work is moving. Interrupt only for a decision that blocks
  everything.
- Close with the handoff in `${CLAUDE_PLUGIN_ROOT}/references/handoff-format.md`,
  one **Status** pair per issue.
- A correction the owner gives during the run that should outlive it goes into
  the matching rule file in one of this run's PRs, not into memory.
- If `.claude/flow.md` was missing, say which defaults you used and suggest
  the `init` skill, once.
