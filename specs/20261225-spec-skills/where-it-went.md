# Where each part of the old skills went

Covers every part of the five older skills that set data, a format or an outcome. "Kept" means the same meaning, often
in fewer words.

## Writing: `spec-write` and `spec-design`

| Old part | Now |
| --- | --- |
| `INPUTS` block (paths, conventions, model policy) | Cut. The request and the repo's own instructions hold these. Any input given that way is still understood |
| Read the repo's conventions first; ask before assuming | Kept: the repo's rules win, ask only what would change the result, list assumptions |
| Question grades: blocker, important, minor | Cut. Only questions that change the result are asked |
| 14 fixed headings | Replaced by six contents with free headings, and others only when they hold something |
| Non-functional requirements | "Limits", when they shape the design and can be checked. Security is asked for by name: who gains access, what becomes reachable, which secrets. How a failure shows is in "Support" |
| Rejected options and reasons | Kept in "The change" |
| Task fields: ID, scope, acceptance criteria, tests, done, dependencies | Three: what will be true, how to check it, which steps come first. The ID form is kept |
| Task size, `TIME_BUDGET` | Cut. `TIME_BUDGET` was never used. A step is small enough when it can be put in and checked by itself |
| Minimum model per task and review point | Kept where the repo sets one |
| Test strategy section | "Checks", plus tested, not tested, and how the test setup differs from production |
| Review checkpoints: trigger, focus, exit criteria | Kept as "review point" with the same `CP-N` ID: when, what, and what must be true |
| Risks section | Cut as a section. The risks that caused later changes are asked for by name: other users of a shared thing, test against production, interrupted runs, steps that can't be undone |
| Rollout and rollback, feature-flag line | Exact production steps, and one line of undo that also says what it would lose |
| Out of scope | "Limits" |
| Open questions with six fields | Cut as a form. The spec says what is still open, who answers it and before which step, and `spec-execute` looks for it |
| References: authoritative or inspirational | Cut as a section. Link where the reader needs it |
| Check claims about other software, with source and date | Kept: test it, or cite the source and version; mark the rest |
| Property-based tests; pattern per component | Cut. Absent or "none" in every spec that was searched |
| New dependency needs a reason | Covered by "is there a smaller way?" and by reasons for choices |
| Status banner | Kept as one line. `Built` and `Retired` are new |
| Date, author and audience lines | Cut. Git and the journal have them |
| Folder and file names | Kept |
| Spec in one repo, code in another | Kept, without the variable names |
| Design: goals, architecture, interfaces, sequencing, adoption path | "Architecture". The order of work goes once the work is done |
| `## Grammar` block copied into each spec | Cut for new specs. An existing block is followed |
| `## Current State` block in each journal | Optional. An existing block is kept up to date |

New: support and retirement, undo that is recent enough, no waiting periods as finish lines, and ending with the files
committed. The last answers the finding
[spec-write-leaves-specs-uncommitted](../findings/20260517-spec-write-leaves-specs-uncommitted/finding.md).

## Changing a spec: `spec-amend`

| Old part | Now |
| --- | --- |
| Explicit approval; silence is not approval | Kept. The approver is whoever the repo names, otherwise the user |
| Three classes: amendment, in-flight edit, rewrite | Cut. One distinction is left: whether the meaning changes |
| Before/after diff block in the spec or journal | Cut. Git has it. The approver still sees from what to what for goal, scope, permissions, production and anything that can't be undone |
| Reason, impact on tasks and finished work | Kept in the journal entry |
| Cross-reference check | Kept, and made stronger: correct every place that states the fact |
| One ID for a change across specs | Kept |
| Rejected amendments are recorded | Kept |
| Commit hash added to the entry afterwards | Cut. `git log` on the journal shows it |
| Entry form and ID | Kept. A journal with its own numbering keeps it |

## Building: `spec-execute`

| Old part | Now |
| --- | --- |
| Propose each task and wait | Cut, as in the current default. `AUTONOMY: task` in an older brief is still understood, and only the user can loosen the stops |
| Fixed list of stops | Kept as five |
| Definition of done with evidence | Kept: the check was run, and the result itself looked at |
| Stay within scope; no silent deviation | Kept |
| Paired commits for two repos | Kept |
| Closeout entry fields | Four: done, checked, not tested, next. Files changed and hashes come from the commits |
| Task status updated in the spec | Cut for new specs, because the journal has it. A spec that already keeps it is kept up to date |
| Existing tests, lint and type checks still pass | Kept |
| Documentation updated | Kept, at close |
| Compare the journal with reality on resuming | Kept |
| `OPERATOR CUES` block | The form is cut, the outcome kept: what happened, the one decision, exact steps, expected result |
| Stop below the minimum model | Kept |
| Which session does the work, use of subagents, context handling | Cut. It says how to work. What must be true is kept: the next session can carry on from the files |
| Reading only part of a long spec | One line, for older specs |

New: a check just before anything that can't be undone, and the comparison of spec and result at close.

## Reviewing: `spec-review`

| Old part | Now |
| --- | --- |
| Contract first, then the full diff | Kept |
| Verify against the work, not the journal | Kept |
| `[blocker]`, `[important]`, `[advisory]` | Kept. The meaning of `[important]` changes, see the next line. `[ok]` is now a line under "Checked" |
| Four outcomes | Kept, with one change. An important finding used to allow a pass with comments. It now gives "changes requested", because a review ends when only advisories are left. Review points already closed stay closed |
| Differences between spec and work are findings | Kept, in both directions |
| Adds no requirements | Kept |
| Every acceptance criterion has a test, cited by name | Now "does each check pass when you run it?". A missing check is something the spec asks for that is missing |
| Architecture, security, test and documentation walks | Cut as lists. The spec's own limits and checks say what matters |
| Exit criteria met or not met | "Checked" |
| Result written to the spec and the journal | The journal, and the spec only where it already keeps one |
| Review in one's own session, never through a subagent | Cut, because it says how to work. The reviewer is someone who didn't do the work; a repo can say more |
| Reviewer's minimum model | Kept |
| Self-review allowed | Kept, and the verdict must say so |

New: the review before building, trying to break the claims, saying what wasn't checked, and ending at advisories. The
second answers the finding
[review-verifies-by-inspection-not-refutation](../findings/20260817-review-verifies-by-inspection-not-refutation/finding.md).
