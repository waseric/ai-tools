---
name: spec-execute
lastUpdated: 2026-12-25
description: Build what an approved spec describes, in small steps that are each checked and recorded, until it is live and the spec matches what was built. Use to start, continue or finish work on a spec, including one whose code is in another repo.
---

# Spec Execute

Produce the change the spec describes, live and checked, with a spec that matches what was built and a journal that
shows it.

The repo's own instructions win over this skill, including on commits, stops and who approves. If they name no approver,
the approver is the user.

## Before the first step

- The spec is approved. If it isn't, get approval first.
- You know its goal, its limits, the next step, any open question due before that step, and the latest journal entry.
  Older specs may be long: read those parts, then what the step points to. Some of their limits are under
  "Non-functional Requirements".
- What the journal says is done really is done. Check it against the commits and the running system, and correct the
  journal if it isn't.

## Each step

Work in small steps: build it, test it, put it in, check the result, go on. A step is done when:

- **it does what the spec says and no more.** Report anything else you notice, and don't fix it here;
- **its check was run and passed.** Look at the result itself. "No error" is not a pass. If a check can't be run, say
  so. The repo's existing tests and checks still pass;
- **it is committed,** citing the spec and the step. If the spec and the code are in different repos, commit in both and
  cite the step in each;
- **the journal has an entry,** in the same commit where possible.

```markdown
## <YYYY-MM-DD> — <T-ID>: <title>

- **Done:** <what is now true; commits, with the repo if it is another one>
- **Checked:** <the command or observation, and its result>
- **Not tested:** <what, and why; leave out if nothing>
- **Next:** <the next step, or what is being waited for>
```

If the spec has no steps, use its name in place of the ID. Entries are added, never rewritten. If the journal has a
`## Current State` block, update it with each entry. If it has a `## Grammar` block, use the heading forms given there.
If the spec keeps a status for each step, update that too. Record rulings and decisions when they happen, in the user's
own words where they bind the work. Say where a secret is kept, never what it is, and leave secrets out of quoted
output.

A session can lose its memory at any time. The next one must be able to carry on from the spec and the journal alone.

## When to stop

Go from step to step without asking. Stop for the approver when:

- the spec has a review point here;
- the goal, scope or permissions would change;
- the next action touches production or can't be undone, and that exact action hasn't been approved;
- the step names a minimum model that you don't meet;
- you are blocked, or the user or repo asked for a stop here.

Only the user can loosen this list. Older briefs may say `AUTONOMY: task`, which means stop after every step.
`AUTONOMY: checkpoint` means the list above.

A stop must make sense to someone who has read nothing else. Say what happened, the one decision or action needed and
what you recommend. If they must do something, give the exact steps with real values filled in, the result to expect,
and what to tell you afterwards.

**Just before something that can't be undone,** check again that nothing still uses it, that any backup you rely on
exists and is recent enough, and that no open review still needs it.

## When the spec is wrong

Don't build around it. Stop that step, change the spec with `spec-write`, then go on. Without that skill: get the change
agreed, rewrite the passage everywhere it appears, and add a journal entry saying what changed, why and who agreed.
Older specs call this `spec-amend`.

If something fails after it goes in, undo it as the spec says, if that was approved and loses nothing written since.
Otherwise stop and ask. Either way, tell the user and record what happened.

## Closing the spec

- The spec's checks pass on what is live.
- **The spec matches what was built.** Compare every name, path, interface, step and claim with the real thing, and
  correct the spec. Facts first learned by running it belong there too.
- After the last review, the order of work is removed. Steps someone would need to do it again stay. An older spec with
  a task list keeps it.
- Guides and runbooks that describe the old behaviour are corrected.
- Temporary files, access and test setups are removed, after any review that needs them has passed.
- Whoever supports it knows it is live and where the spec is.
- Anything left over is listed with who has it.
- The status line says `Built`, or stays `Approved` for a design that outlives the job, and everything is committed.
