---
name: spec-review
lastUpdated: 2026-12-25
description: Review a spec before it is built, or finished work against its spec, and give a verdict with evidence. Looks first for a smaller way, then tries to prove the claims wrong. Use at a review point or checkpoint, before a risky change, or when asked to review a spec or work done from one.
---

# Spec Review

Produce a verdict that someone can act on, with evidence they can check.

The repo's own instructions win over this skill, including on who reviews and where verdicts go. The reviewer is someone
who didn't write or build what is reviewed. If that isn't possible, say in the verdict that it is a self-review. A
reviewer changes nothing except the record of the review.

Read the spec's goal, limits and review point before the work, so that you judge it against what was agreed. Then read
the whole diff or document itself. The journal tells you where to look, not what is true. If the review point names a
minimum model that you don't meet, say so and stop.

## Before building

1. **Is there a smaller way, or can something be removed?**
2. Which objectives are real now, or named and expected?
3. What does each part serve? A part that serves none of them is a finding.
4. Could someone with only this spec build it, check it, support it and retire it?
5. Are the claims it relies on true? Test the ones that would hurt most if wrong, above all about other people's
   software.
6. What else depends on what it changes or removes?
7. What new access or exposure does it bring, and does the spec say so?
8. Is the undo line true: does that commit or backup exist, is it recent enough, and what would it leave behind or lose?
9. For a bigger design: are the boundaries, interfaces, reasons and rejected options settled?

## Finished work

1. Does each check pass when you run it yourself? For a list or a count, compare the items and not only the totals.
2. **How could it pass and still be wrong?** Look for an error that was swallowed, an empty result read as success, or a
   test that can't fail. Try to break it, and record what you tried, even if it held.
3. What was built that the spec doesn't ask for, and what does the spec ask for that is missing? Either one is a
   finding, however good the work is.
4. Does the spec describe what was built, everywhere it mentions it?
5. For production: were the steps the approved ones, and was the check afterwards done?

## Findings

Each finding has a number, a tag, where it is (`file:line`, or a command and its result), what is wrong, and what would
settle it.

- `[blocker]`: it breaks the spec, doesn't meet the goal, or would do harm. Work can't go on.
- `[important]`: not against the spec, but fix it before moving on.
- `[advisory]`: worth knowing. It may be left.

A review adds no requirements. If the spec itself should ask for more, or for less, propose that as a change to the
spec. If you couldn't check something, say so. Never count it as passed.

## Verdict

```markdown
## <YYYY-MM-DD> — Review of <CP-ID, or what was reviewed>

**Verdict:** pass | pass with comments | changes requested | blocked
**Reviewed:** <files, and the commit or range>

**Checked:** <claim, how, result; one line or row each>
**Tried to break:** <what, and what happened>
**Not checked:** <what, and why; leave out if nothing>

**Findings**
- **R1 `[blocker]`** <where>: <what is wrong>. <What would settle it>.
```

- **pass:** nothing to fix.
- **pass with comments:** only advisories are left. Work goes on.
- **changes requested:** blockers or important findings that can be fixed within the spec. Review again afterwards.
- **blocked:** it can't go on without a change to the spec or a decision from someone else. Name who.

The verdict goes in the spec's `journal.md`, or where the repo keeps verdicts with a line in the journal. If the spec
keeps a status under its review point, update that too, and a `## Current State` block if there is one. Follow a
`## Grammar` block's heading forms. Commit it as the repo does. Leave out secrets, and say where they are kept if it
matters.

A second review covers the earlier findings and what changed since. Reviews end when only advisories are left.

Tell the user the verdict, any decision they must make, and what happens next, so that it makes sense to someone who
hasn't read the review.
