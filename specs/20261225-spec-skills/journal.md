# Journal — the spec skills

## 2026-12-25 — Drafted

The maintainer approved three skills in place of five, as drafts only. Deploying them needs a separate go. Their words,
which bind the design: specs "must be timeless, KISS, theoretically re-achievable from the same spec", and "ability to
restore state is also based on KISS, with realistic risk assessment".

Written: [architecture.md](architecture.md), the three [drafts](drafts/), [where-it-went.md](where-it-went.md) and
[switch.md](switch.md). The masters in `.agents/skills/` and the deployed copies are unchanged.

- **Not tested:** any of the drafts on a real job.
- **Next:** independent review of the drafts.

## 2026-12-25 — Review of the drafts at `d29801e`

**Verdict:** changes requested. No blockers, nine important findings, four advisories. All were accepted, and the drafts
and lists are corrected.

- **Put back:** access, exposure and secrets in a design; open questions; the repo's existing tests; a review point's
  minimum model; how a failure would be noticed; correcting guides at close.
- **Existing specs:** task status is kept up to date where a spec has it, and older task lists are not removed.
- **Undo:** the spec says what undoing would lose, and the session stops and asks if it would lose anything written
  since.
- **Corrected explanation:** an important finding giving "changes requested" is a change from the old skill, and is now
  listed as one.
- **Next:** the reviewer checks the corrections.

## 2026-12-25 — Second review, at `542e03b`

**Verdict:** pass with comments. All thirteen findings are closed. The review covers the text only.

- **Not tested:** checks 2 to 4 in [architecture.md](architecture.md#checks).
- **Next:** those checks, then the maintainer's go for the switch.
