# Review Report Format

Shared output contract for the review-type skills and agents in this plugin
(`pre-merge-review`, `code-reviewer`, `close-epic`, `epic-verifier`,
`docs-audit`).

## Severity

| Severity | Meaning |
| -------- | ------- |
| `CRITICAL` | Security hole, data loss, broken auth. Blocks everything |
| `HIGH` | Must fix before merge or epic close |
| `MEDIUM` | Should fix |
| `LOW` | Minor: little or no effect on a user |
| `INFO` | Observation |

In a branch or PR review, "blocks" and "must fix" apply to a finding with the
disposition `fold` or `owner`.

Severity follows impact, not the kind of defect: a clear rule violation that no
user can meet is `LOW`, and a small one that corrupts data is `HIGH`.

In a branch or PR review, what happens to a finding is its disposition, not
its severity: `fold` (fixed in this PR), `ask` (proposed to the owner as an
issue), `park` (written down, nothing asked) or `owner` (stops the PR for the
owner). The rule that picks one is `finding-triage.md`. An epic closeout files
follow-ups for its gaps, and a docs audit fixes or files by its own gate:
their findings carry no `impact` or `disposition`.

## Finding shape

Fields: `severity`, `file`, `line`, `issue`, `fix`, and in a branch or PR
review also `impact` and `disposition`.

- JSON keeps `file` (string) and `line` (integer) separate.
- Markdown renders the location as `file:line`.
- `impact` is the one line from `finding-triage.md`: reach, `harm` if any,
  `seen` or `read`, then who meets it and how.

```json
{ "severity": "HIGH", "file": "server/src/modules/foo/service.ts", "line": 42, "issue": "", "fix": "", "impact": "normal, seen: ", "disposition": "fold" }
```

Markdown finding line:

- **HIGH** `server/src/modules/foo/service.ts:42`: issue text. Fix: fix text.
  Impact: impact line. Disposition: `fold`.

When a finding enforces a written rule, cite the rule file, so the comment
teaches the rule.

## Verdicts

- Branch review: `READY` | `NEEDS_FIXES`. `READY` means no CRITICAL or HIGH
  finding with the disposition `fold` or `owner`. A `READY` can still list
  findings to fold, and findings of any severity marked `ask` or `park`.
- Epic closeout: `CLOSED` | `HELD_OPEN`.
- Docs audit: `CLEAN` | `FINDINGS`.

## Report skeleton (markdown)

1. One-line summary: what was reviewed and how much.
2. **Verdict**.
3. Findings grouped by severity, highest first. Omit empty groups.
4. Test results, only when tests were run, with real counts.
5. Next steps: the fix list, follow-up issues filed, or "none".

## Agent envelope

An agent in this plugin ends its reply with exactly one fenced json block:

```json
{ "result": {}, "needs_human": false, "reason": "" }
```

`result` is the agent's own shape. `needs_human: true` with a `reason` means
the agent could not settle something and a person must. A reply with no json
block is not a pass: the caller re-asks once, then treats it as a failure.
