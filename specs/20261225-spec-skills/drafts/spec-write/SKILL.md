---
name: spec-write
lastUpdated: 2026-12-25
description: Write a spec that someone else can build, check and support, or change an existing one. Covers features, architecture and protocol designs, and amendments. Use to write, draft, design, amend or correct a spec, or when work shows that a spec is wrong. Replaces spec-design and spec-amend.
---

# Spec Write

Produce a spec that someone who wasn't here could build, check and support, and reach the same result. Make it no larger
than its goal needs.

The repo's own instructions win over this skill, including on paths, dates, commits and who approves. If they name no
approver, the approver is the user.

Older specs, journals and findings may name `spec-design` or `spec-amend`. Both are now this skill.

## First: is there a smaller way?

- Can the goal be met by removing something, or by changing something that already exists?
- Which objectives are real now, or named and expected? Leave out the rest.
- If a commit message could say it all and the change is easy to undo, tell the user no spec is needed.

Ask the user only what would change the result. Give your recommendation with each question, and list what you are
assuming.

## What a spec holds

| Part | What it says |
| --- | --- |
| **Goal** | What will be true when this is done, and for whom. Use the user's own words where you have them |
| **Limits** | What must not change, what someone might expect but is out of scope, and which earlier decisions bind it. A need such as speed, privacy or compatibility goes here if it shapes the design, stated so that it can be checked |
| **The change** | The design: parts, boundaries, interfaces, names and formats. Give the reason wherever someone might choose differently, and the options rejected |
| **Checks** | How anyone can see that the goal is met: a command or observation, and the result to expect |
| **Undo** | One line: the commit or existing backup to go back to, that it is recent enough, and what it leaves behind or loses, such as database rows |
| **Support** | Who looks after it, how anyone would notice that it failed, where to look, and how it is retired |

These are contents, not fixed headings. Add anything else only when it holds something, and never leave a section empty.
Someone must be able to build from the spec without this conversation, so state what it depends on or link to it.

Where they apply, also say:

- **What else depends on it.** When something shared is changed or removed, name its other users and how you looked for
  them.
- **Who or what gains access,** what becomes reachable, and which secrets it uses.
- **What was tested.** For each claim about how existing code or someone else's software behaves, test it or cite the
  source and version. Mark the rest "not tested". Say how the test setup differs from production.
- **What an interrupted or repeated run leaves behind**, for anything that can be killed halfway or run twice.
- **Exact production steps:** the command, the expected result, and the check afterwards.
- **What is still open,** who answers it, and before which step.
- **What can't be reversed,** and the check to make just before it. Build more undo than the one line only for a named,
  realistic risk that git and backups don't cover.

Point to the file that holds a value, or the command that shows it, instead of copying it. Say where a secret is kept,
never what it is. Finish lines are something you can check or a named event, never "stable for some days".

## Steps

A change that goes in all at once needs no list. Otherwise use small steps, `T-01`, `T-02` and so on, that can each be
put in and checked. Each one says what will be true, how to check it, and which steps it needs first. If the repo sets a
minimum model for work, name it on the step or review point.

Add a review point, `CP-1` and so on, where a mistake would be expensive or can't be undone. Say what is reviewed, when,
and what must be true to go on. Anything the review needs to look at is kept until the review has passed.

## Architecture

A bigger job settles its boundaries, interfaces, reasons and rejected options, and has them reviewed, before anything is
built. That is a section of the spec, unless the decisions will outlive the job. They get their own document when:

- several jobs share the decision, or others depend on an interface;
- a procedure will be repeated; or
- names or numbers must not collide.

The document describes the design as it is, and is rewritten when facts change. It keeps an order of work only while
work remains.

## A small example

```markdown
# Rotate the import log

> Status: Draft

**Goal.** The import log no longer fills the disk. Support can still read the last 14 days.
**Limits.** The log's format stays the same, because the billing report reads it.
**The change.** Add `deploy/logrotate/import`: daily, keep 14, compress, then send the importer `SIGHUP`. It reopens its log
on that signal (tested on staging, same version), so no restart is needed. Rejected: logging to the database, which is more to look after.
**Put it in.** `sudo install -m 644 deploy/logrotate/import /etc/logrotate.d/import`
**Check.** `sudo logrotate -d /etc/logrotate.d/import` prints no error. The day after, `import.log.1.gz` exists and `import.log` is growing.
**Not tested.** Rotation during an import. Staging has no overnight import.
**Undo.** Delete that file and revert the commit. Logs already rotated stay.
**Support.** The operations team. The disk alert fires if it stops working. Look at `/var/lib/logrotate/status`. Delete the file when the importer goes.
```

## Files

- `specs/<YYYYMMDD>-<name>/`, or the date form the repo already uses, holds `feature.md`, or `architecture.md` for a
  design that outlives one job.
- `journal.md` beside it holds the history. The spec holds none.
- The spec has one status line: `> Status: Draft`, `Approved`, `Built`, `Superseded by <link>` or `Retired`. `Built` is
  for a job. A design that outlives one job stays `Approved` while it is in force.
- A job across several repos has one spec. It names the repo and branch where each part lands.

A journal entry starts `## <YYYY-MM-DD> — <event>`. Entries are added, never rewritten. Record decisions and approvals
when they happen, with the approver's own words where they bind the work. If the journal already has a
`## Current State` or `## Grammar` block, keep the first up to date and follow the heading forms in the second. A new
journal needs neither. A state block is worth having only if one owner keeps it current.

## Changing a spec

Change the spec before building something different from it. This also covers any other agreed document, such as a
mission or roadmap.

1. **Get agreement.** For the goal, scope, permissions, production or anything that can't be undone, show the approver
   what it says now and what it would say. For anything else, follow the repo's rules, or ask the user. Silence is not
   agreement. Wording that changes no meaning needs none.
2. **Rewrite the passage** so the spec reads as if it had always said this. Don't stack notes on old text.
3. **Correct it everywhere.** Search the spec, and the specs that share the fact, for every other place that states it.
   A correction that reaches only one of them is the most common way a spec goes wrong.
4. **Add one journal entry,** `## <YYYY-MM-DD> — Amendment <YYYY-MM-DD>-<n>`: what changed, why, who agreed, and which
   steps or finished work it affects. Reopen finished work that no longer meets the spec. If the journal numbers
   amendments another way, follow that. If other specs change too, use the same ID in each of their journals.

A rejected change gets a journal line with the reason, so nobody proposes it again.

## Done

- Someone who has only the spec could build it, check it, support it and undo it.
- Every part serves the goal, and nothing could be removed.
- The approver has agreed, the status line says so, and the journal records it. If approval is still to come, the status
  is `Draft`.
- The spec and journal are committed as the repo does it. If you may not commit, name the uncommitted files.
- The user knows what is assumed, what is untested and what happens next.
