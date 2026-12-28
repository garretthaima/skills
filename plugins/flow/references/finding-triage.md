# Finding triage: fold, ask or park

What happens to a finding in a branch or PR review, and to a finding an agent
wants to file on its own initiative: a defect an author notices outside the
issue, a reviewer's finding in or outside the diff. Shared by `issue-owner`,
`code-reviewer`, `drive`, `pre-merge-review` and `create-issue`. The
`close-epic` and `docs-audit` skills file by their own gates, not this rule.

## Why

An issue costs the owner a decision now and a PR later. A question in a
handoff costs a decision now. A finding earns either only when a user would be
worse off without the fix. Most do not, and for the ones that do, the cheapest
right place is usually the PR that is already open.

## Impact

Every finding carries one line: who meets it, how, and how you know.

| Reach | Meaning |
| ----- | ------- |
| `normal` | A user doing what the app is for meets it |
| `edge` | Reachable in the app, off the main path: a rare sequence, an unusual screen size, an admin-only tool |
| `crafted` | Only by a request the app itself never sends |
| `none` | No user can meet it today: style, dead code, a latent risk |

- Add `harm` when it loses, corrupts or exposes data or money, or lets one
  person act as another.
- Say `seen` when you ran it and watched it happen, `read` when you inferred it
  from the code.

Written as: `edge, read: a user who reopens a closed record cannot save it`.

In a repo that is not an app (a library, a CLI, infrastructure), read "user" as
whoever calls or runs it, and "the app" as its documented interface.

## Disposition

Every finding gets exactly one. Take the first that fits.

1. **`owner`**: the fix needs a product decision, or turns on taste the repo's
   rules do not settle. A fix that changes what the app is meant to do is one.
   A fix that only makes the app do what it was already meant to do is not,
   and neither is the same bug fixed in a second place. A reviewer's own
   preference that no rule states is not this either: it is `INFO`.
2. **`fold`**: fixed in the PR that is open. A finding folds when any of these
   is true:
   - it is in the diff, or the diff's change makes it wrong;
   - it is the same kind of bug as the one the issue is about: the same cause
     and the same shape of fix, wherever it sits. The issue names one instance
     of a problem, and the work is the problem. The same missing check on the
     sibling route, the same wrong comparison in the other caller, the same
     unescaped value in the next template all fold;
   - the issue's goal is not met without it, though the issue did not list it;
   - it sits in a file the PR already changes, the fix is a few lines, and any
     test it needs goes next to one the PR already has.
3. **`ask`**: proposed to the owner as an issue. Only a finding that clears the
   bar:
   - reach is `normal`, and it stops or misleads the user; or
   - something the app offers does not work or gives a wrong answer, for
     anyone who can reach it in the app; or
   - `harm`, by any reach but `none`.
4. **`park`**: everything else. Looks or reads wrong without stopping anyone;
   a crafted request that gets an ugly error and does no harm; style, dead
   code, a risk nobody can reach today, a missing test for code that works.
   Written down once, with no question and no issue.

## A finding in the diff

A finding in the diff, or one the diff's change makes wrong, is `fold` or
`owner`. It is never `ask` or `park`: a PR does not merge with a defect of its
own on a list. The one exception is an `INFO` that is not a small edit, which
is `park`.

## Limits on a fold outside the diff

A finding outside the diff stops being a fold, and is judged as `ask` or
`park`, when the fix:

- needs a schema change, a migration or a new dependency; or
- is not the same kind of bug, and would about double the diff.

The same kind of bug folds whatever its size. Split it only when the fix
would spread the PR over more files than can be read as one change: fold the
ones nearest the issue's own, and `ask` for the rest as one issue that lists
them.

A folded fix gets the same regression test as the issue's own, extended to it,
and a line in the PR body.

## When torn

- Between `fold` and `ask`: fold.
- Between `ask` and `park`: park, unless you marked it `harm` with any reach
  but `none`. Such a finding is never parked. If you are not sure the harm is
  real, it is `ask` with `read`.
- A run that would ask about more than three findings has set the bar too low.
  Read each against the bar again before writing the handoff. The recount
  never drops a `harm` finding that someone can reach.

## Where each goes

| Disposition | In a review | In a handoff |
| ----------- | ----------- | ------------ |
| `owner` | Stops the PR for the owner | **Needs you** |
| `fold` | The fix round, same PR | **What shipped** says what was folded in |
| `ask` | Listed, not fixed | **Untracked: file these?**, with its impact line |
| `park` | Listed, not fixed | **Parked**, one line each |

When there is a PR, the driver posts the parked findings as one comment on it,
starting with the line `Parked findings`, so a later search finds them.
