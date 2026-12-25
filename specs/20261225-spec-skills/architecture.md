# The spec skills

> Status: Draft

Governs `spec-write`, `spec-execute` and `spec-review`. Until the switch, the text is in [drafts/](drafts/), and the
five skills in `.agents/skills/` stay in force. History is in the [journal](journal.md).

## Goal

A spec holds what is needed to reach its objectives and nothing more. Someone who has only the spec can build it, check
it, support it and get the same result, now or later. The skills work the same for one session alone and for a team
whose members each own a role. The goal and the decisions survive a session losing its memory, because they are in the
files.

## Limits

- Existing specs and journals stay valid and are not converted. The skills can read and continue them, including those
  with a `## Current State` or `## Grammar` block.
- Each skill works by itself in any repo, with no other file from this one ([portability
  principle](../tech-stack.md#atomic-skill-portability-principle)).
- The skills name no consumer, tool vendor or team. The consuming repo's rules win. Without any, the approver is the
  user.
- The skills say what to produce, in what form, and what counts as done. How a session works is its own business. A rule
  stays only if it does that or prevents a failure that has happened.

## The skills

| Skill | Produces | Done when |
| --- | --- | --- |
| `spec-write` | A new spec, or an agreed change to one, including architecture | Someone else could build, check, support and undo it, and the approver agreed |
| `spec-execute` | The change, live and checked, in small steps | The checks pass on what is live, and the spec matches it |
| `spec-review` | A verdict with evidence, before building or on finished work | The verdict is recorded and only advisories are left, or it says what must change |

## What they share

Specs, journals and other skills depend on these forms. Each skill carries the ones it needs, so a change to a form is
made in every skill that has it, in one commit.

| Form | Where it is defined |
| --- | --- |
| What a spec holds, and when architecture gets its own document | `spec-write`, "What a spec holds" and "Architecture" |
| Folder and file names, and the status line | `spec-write`, "Files" |
| IDs: `T-NN` for a step, `CP-N` for a review point | `spec-write`, "Steps" |
| Journal entry, `## <YYYY-MM-DD> — <event>` | `spec-write`, "Files" |
| Amendment entry and ID | `spec-write`, "Changing a spec" |
| Step entry | `spec-execute`, "Each step" |
| Verdict entry, finding tags and outcomes | `spec-review`, "Findings" and "Verdict" |

The heading forms are those the older skills used, so one search finds old and new entries.

## Why this shape

- **Three skills, not five.** Writing a design, writing a feature spec and changing either one need the same care and
  the same contents. Three separate skills repeated most of their text and left the user to choose between them.
- **Contents, not headings.** Fixed sections were filled in because they were there. A removal with two steps got
  fourteen of them.
- **A change rewrites the passage.** Notes and before/after blocks stacked on old text left specs that contradicted
  themselves. The history is in git and one journal entry.
- **Compare at close.** Often a correction reached the code or a later spec but never the design, so the design couldn't
  be built from again.
- **Undo is one line.** Rollbacks built in advance cost more than they were used. What did matter was a copy that was
  recent enough, and knowing what it left in databases.
- **The first review question is "is there a smaller way?"** Reviews that only compared work with the spec passed work
  that was larger than its goal.
- **Reviews try to break the claims.** Re-running a check that can't fail finds nothing.

Rejected: keeping the five skills with shorter text, which leaves the overlap; one skill for everything, because a
reviewer should not carry the builder's instructions; and stubs under the old names, since `spec-write` says what became
of them and each stub would load in every session.

## Checks

1. **Nothing was lost by accident.** [where-it-went.md](where-it-went.md) accounts for each part of the old skills that
   set data, format or outcome.
2. **They work on a real, small job.** One session writes the spec, another builds it and a third reviews it. Each
   question or change caused by something missing from the spec is recorded, and none is about the design. After losing
   its context, one of them states the goal, limits and next step correctly from the files.
3. **An old spec still works.** On paper, a session continues a spec written with the older skills that has an open
   question, task status, journal blocks and a review point still to come. It converts nothing.
4. **They stand alone.** In a repo with no specs and no team rules, `spec-write` produces a usable spec and asks the
   user for approval.

**Not tested:** 2, 3 and 4. They come before the switch.

## Undo

Revert the switch commit and copy the masters to the deployed location again. Specs written in the meantime are plain
Markdown and stay as they are.

## Support

This repo's maintainer looks after them. Someone who finds that a skill caused a bad spec records a finding in
[specs/findings/](../findings/README.md). A skill is retired by a change to this document that says what replaces it.

## Left to do

The review, checks 2 to 4, the maintainer's go, then the changes in [switch.md](switch.md) in one go. Remove this
section and `switch.md` when that is done.
