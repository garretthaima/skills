# Handoff Report Format

Shared output contract for the **final message** of any skill that completes a
unit of work (`drive`, `docs-audit`, `close-epic`).

Sibling contract: `review-report-format.md` governs findings. This one governs
"the work is done, here is the state".

## Why it is rigid

The owner skims the top blocks for what needs their attention, then reads down
only when they want depth. That works only if the blocks are in the same order
every time. Do not reorder, rename, merge or improve the sections for one run.

## The contract

Emit exactly these blocks, in this order. Above the rule is skim material and
stays terse. Depth goes below it.

```markdown
## Handoff

**Status**: <type>: <summary> · PR #<N>
<STATE> (<sha>) · #<issue> <closed|open>

**Needs you**
1. <decision or action only the owner can take>

**Follow-ups filed**
#<N>: <title>

**Untracked: file these?**
<finding>: <impact line>

**Already tracked**
#<N>: <finding, in your words>

---

**What shipped**
At most three sentences.

**Verified**
<suite counts, coverage>
<checks: green or red>

**Caught, not filed**
<finding>: <why not> · <file:line, or a command that shows it>

**Parked**
<finding>: <impact line> · <file:line>

**Cleanup**
<exact command, or "Done.">
```

## Rules per block

- **Status**: one line of what, one line of where it stands. `<STATE>` is one
  of `MERGED`, `PR OPEN`, `BLOCKED`, `RELEASED`. Always include the PR and the
  issue's state. One Status pair per issue when a run covered several.
- **Needs you**: the most important block. Numbered, each an action or decision
  only the owner can make, each standing alone: what it is, why it is blocked,
  what happens either way, the exact action wanted. Write `Nothing.` when there
  is none. Never omit the block. An FYI goes below the rule.
- **Follow-ups filed**: issues created this run, or `None.` Not issues you
  only commented on.
- **Untracked: file these?**: findings with the disposition `ask`
  (`finding-triage.md`), with no open issue and on no epic checklist. Each
  carries its impact line, so the owner can say file or skip without opening
  the code. `None.` when empty, which is the usual case: a finding that could
  have gone in an open PR should have, and one that does not clear the bar is
  **Parked**. More than three here means
  the bar was set too low; read each against it again first. A skill that
  defines its own entries for this block (`docs-audit`'s unverified claims)
  keeps them, and they do not count toward the three. Something you
  investigated and found to be correct behaviour goes under **Caught, not
  filed**.
- **Already tracked**: findings that have an existing home, so the owner does
  not triage them again. Includes an unchecked line in an epic body (cite the
  epic). `None.` when empty.

  Classify every finding before writing the report: search open issue bodies
  as well as titles, the epic bodies it could belong to, and recently closed
  issues. The procedure is step 1 of the `create-issue` skill.
- **What shipped**: three sentences at most. The diff is on the PR.
- **Verified**: what ran, with real numbers. Never "tests pass" without
  counts. Say what did not run.
- **Caught, not filed**: things you looked into that turned out not to be
  defects. Each entry carries a pointer the reader can check in under a minute: a `file:line`
  holding the rule that makes it correct, or a command that reproduces it. If
  you cannot give a pointer, triage it as a finding instead. Omit the block
  when empty.
- **Parked**: real findings with the disposition `park`. One line each, no
  question: the owner is not asked to decide anything. The same lines are in
  one comment on the PR. Omit the block when empty.
- **Cleanup**: the exact command, or `Done.`

## Hard rules

- Chat only. No published page for a handoff.
- No tables above the rule.
- Never claim a state you did not verify. `MERGED` means you checked.
- The blocks are fixed: same order, same names, including when half of them
  say `Nothing.` or `None.`
