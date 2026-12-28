---
name: create-issue
description: Create a well-formed GitHub issue with the right labels, after checking it is not already tracked. Use when the user wants to file an issue, capture a bug, feature or task, or turn a finding into tracked work.
allowed-tools: Read, Bash(gh issue list:*), Bash(gh issue view:*), Bash(gh label list:*), Bash(gh repo view:*), Bash(gh pr list:*)
---

Create a GitHub issue that is clear, correctly labeled and not a duplicate.
Read the `## Issues` section of `.claude/flow.md` first (contract and defaults:
`${CLAUDE_PLUGIN_ROOT}/references/project-contract.md`).

## 1. Check it is not already tracked (before writing anything)

Tracking lives in three places, and a search of issue titles alone misses two
of them. Check all three:

```bash
# a. open issues: title AND body
gh issue list --state open --limit 100 \
  --search "<distinctive term> in:title,body" \
  --json number,title -q '.[] | "#\(.number) \(.title)"'

# b. epic or tracking-issue checklists: a plan-of-record line IS tracking and
#    never appears in a title search. Read the body and look for the term.
gh issue view <epic> --json body -q .body

# c. recently closed issues: the fix may already have landed
gh issue list --state closed --limit 30 --search "<distinctive term>" \
  --json number,title,closedAt \
  -q '.[] | "#\(.number) \(.closedAt[0:10]) \(.title)"'
```

Pick the distinctive term: a class name, selector, endpoint, file path or error
string. Not a generic word like "overflow" or "mobile".

Then classify, and say which in your report:

- **Already an open issue**: do not file. Add new evidence as a comment there.
- **An unchecked line in an epic body**: file it as realizing that line, and
  edit the epic line to link the new issue, so it is not tracked twice.
- **Recently closed or fixed**: do not file. Say the plan of record may be stale.
- **Untracked**: file it.

## 2. Check it is worth an issue

This step is for a finding you are filing on your own initiative: something
a review or your own work turned up. Skip it when the user asked for the
issue or described the problem themselves, and when a skill that already
holds the user's yes is calling (`drive` filing the work it was given,
`docs-audit`, `close-epic`).

Triage it by `${CLAUDE_PLUGIN_ROOT}/references/finding-triage.md` and write
its impact line. Then:

- **`fold`**: a PR is open that it belongs in (`gh pr list`). Do not file.
  Say which PR.
- **`ask`**: it clears the bar. File it (continue below).
- **`park`**: do not file. Report it in one line with its impact.
- **`owner`**: do not file. Put the decision to the user.

A batch of such findings is triaged one by one before the list is shown. The
parked ones are shown as a count with one line each, not as drafts.

## 3. Shape the issue

- A specific **title** in the imperative. No `[Bug]` or `[Feature]` tag; the
  label says that. Apply the project's title or prefix convention if the
  contract gives one.
- A **body** with the problem or goal, the context (file paths, error text,
  repro steps for a bug) and acceptance criteria when they are not obvious.
  For a finding, the body opens with `Impact:` and its impact line.
- If the request is too vague to title, ask one question first.

## 4. Pick labels

Use the taxonomy in the contract. With no contract, use only labels that exist
(`gh label list`), at most one per dimension the repo has (type, area,
priority).

For a finding, where the repo has priority labels and the contract does not
define them, set priority from the impact line: the highest for `harm` or a `normal` reach that
stops a user, the lowest for anything a user can work around.

Never invent a label. If one is missing, propose adding it where the repo
defines its labels.

## 5. Confirm, then create and link

If the user asked for this issue in so many words, or a skill that already
holds the user's yes is calling (`drive` filing the work it was given,
`docs-audit`, `close-epic`), create it. Otherwise you are filing on your own initiative: show the drafted title,
body, labels and any epic edit, and ask once before creating anything.

```bash
gh issue create --title "<title>" \
  --body "<body>" --label "<a>,<b>"
```

- Parent: `gh issue edit <n> --parent <epic>` when it belongs to an epic.
- Blocked by an open issue: `gh issue edit <n> --add-blocked-by <m>`.
- Board: run the contract's board command when it gives one.
- Do not set assignees or milestones unless asked.

## 6. Report

The issue number and URL. If it relates to the current branch, say a PR can
close it with `Closes #<n>`.

For a batch of issues, show the whole list with labels and confirm once before
creating any.
