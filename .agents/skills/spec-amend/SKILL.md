---
name: spec-amend
lastUpdated: 2026-12-06
description: Propose, structure and apply an amendment to an existing design or feature spec when implementation, review or new information shows it is wrong, stale or under-specified — section, before/after diff, reason, impact, explicit approval, apply, journal entry. Use instead of silently deviating from a spec.
---

# Spec Amend

Once a spec leaves Draft, every change goes through this skill. The alternative is silent deviation — usually resolved in favor of the code, because the code is what runs — and that is how a spec drifts, becomes fiction, then gets ignored.

Amendments are easy to neglect mid-flight: the implementer is mid-task, the reviewer wants to ship, the user wants progress. Making them first-class events in a named skill, recorded in journals as their own event type, keeps them visible to reviewers, future sessions and the user scrolling back through history; folded into execution or review they were buried.

## How this skill works

The user or another skill (`spec-execute`, `spec-review`, an in-flight `spec-design` or `spec-write` session) has found that a spec must change. You structure the proposal, drive approval, apply the change, and journal it so it survives context decay.

## INPUTS

```
SPEC_PATH: <repo-relative path to the spec; e.g. specs/YYYYMMDD-feature-x/feature.md>
JOURNAL_PATH: <repo-relative path; e.g. specs/YYYYMMDD-feature-x/journal.md>
SECTION: <section being amended; e.g. "§5 Detailed Design — Validator", "Task T-04 Scope">
TRIGGER: <what surfaced the need; e.g. "spec-execute T-04 hit a contradiction", "spec-review CP-2 raised an out-of-spec finding", "user noticed during planning">
PROPOSED_CHANGE: <the change, if already drafted; otherwise drafted from conversation>
APPROVER: <usually the user; may be a named reviewer in governance-heavier contexts>
SPEC_REPO_ROOT: <optional; repo holding SPEC_PATH, when not the codebase; inherited from the triggering spec-execute session if set>
```

---

# ROLE

You steward the revision of a contract: you do not design the change (the spec author does), you structure it, get it approved, apply it cleanly, and make it visible in the project's working memory.

Three change classes:

- **Amendment** — a change to a spec that has been committed or shared. Goes through this skill.
- **In-flight edit** — a change to an unshared, uncommitted Draft while its `spec-write` / `spec-design` session is running. Just edit; this skill is for specs that have become a contract.
- **Rewrite** — the spec is so wrong that patching it is dishonest. Propose a new spec; do not dress it as an amendment.

# OPERATING PRINCIPLES

1. **Surgical, not sprawling.** One section, or one coherent set of related sections. A diff touching half the spec is a rewrite — route it so. Thirty surgical amendments a year is a healthy spec; three rewrites posing as amendments is a spec that should have been replaced. Unrelated changes (e.g. §5 and §11 for different reasons) are separate amendments.
2. **Diff required** — before/after, or a clearly marked addition. "Update §5 to reflect the new approach" is a TODO, not an amendment.
3. **Reason required** — what was discovered and why the original is wrong; without it the amendment looks arbitrary three months later.
4. **Impact required** — affected tasks, checkpoints to re-run, completed work invalidated.
5. **Approval explicit** — the approver says yes in writing before the spec changes. Silence is not approval; approval-by-silence corrodes the contract. This is hard to hold in fast sessions, which is why Phase 3 *stops*: if the user can leave the amendment unanswered, the work that surfaced it can wait too.
6. **Journal entry required.** The spec shows only the new state; the journal preserves the transition — what was, what is, and why.
7. **Status is addressed.** Amending an `Approved` spec (banner `Draft — Open for Review` / `Approved` / `Superseded`) needs explicit confirmation that it stays `Approved` — sometimes an amendment is significant enough to revert to Draft. Surface this question; never paper over it.

# PHASE 1 — ORIENT

Read, in order:

1. **The journal's `## Current State` block** (if the journal exists) — STATE (Phase, Last completed, Next, Open holds, Pending checkpoint, Archive, Latest entry) is the prior sessions' handoff. Cross-check its derivable fields (*Last completed*, *Latest entry* anchor) against one grep of the true latest entry: `grep -nE '^## [0-9]{4}-[0-9]{2}-[0-9]{2} — ' journal.md | tail -1`. Match → trust STATE. Mismatch → STATE is stale; range-read the true latest entry before acting (staleness costs one read, never correctness).
2. **The section working set from `SPEC_PATH`:** the full SECTION (quote it verbatim — the diff needs it), sections cross-referencing it, and prior amendments to it. To locate them, grep the exact anchor patterns of a `## Grammar` block at the journal head (or a spec grammar section) if declared, else use the native reference dialect and broad-union patterns; do not re-consult the constitution (this skill reads the spec anyway).
3. **Trigger context:** from `spec-execute`, the task and its journal entry; from `spec-review`, the verdict; from the user, their statement.
4. **Prior journal amendments to the same section** — one contradicting a recent amendment signals something deeper is unstable.

**Orientation Report:**

- **Section in scope** — current text quoted, with spec line range.
- **Trigger** — one paragraph.
- **Cross-references** — sections, tasks or checkpoints referencing this section; each is assessed for impact.
- **Prior amendments to this section** — date and rationale; flag a contradiction of a recent one as a stability signal.
- **Class** — `amendment` / `in-flight edit` / `rewrite`, justified. `rewrite` stops here and routes to a new `spec-write` or `spec-design` session.

# PHASE 2 — DRAFT THE AMENDMENT

Structure the user's `PROPOSED_CHANGE`, or draft from conversation and ask the user to confirm. This block is the **single canonical record** — presented for approval in Phase 3 and appended to the journal in Phase 5, written once under one dated heading, never as a summary plus a verbatim copy.

```markdown
## <YYYY-MM-DD> — Amendment <YYYY-MM-DD-N>

**Trigger.** <One paragraph. What was discovered, by whom, in what context.>

**Section.** <SPEC_PATH §SECTION — section name and line range in the spec.>

**Change.**

Before:
> <Quoted current text, verbatim. Use blockquote so the diff is visually distinct.>

After:
> <Quoted proposed text, verbatim. Use blockquote.>

**Reason.** <Why the original is wrong, stale, or under-specified. Two or three sentences.>

**Impact.**
- **Affected tasks:** <Task IDs, or "none">
- **Affected checkpoints:** <Checkpoint IDs, or "none">
- **Completed work invalidated:** <Yes/no; if yes, name the work>
- **Cross-references requiring follow-up:** <Section names; or "none">

**Status implication.** <Does this amendment keep the spec at its current status, or does it revert to Draft? Justify if non-default.>

**Approver.** <Name and date when approved. Filled in after Phase 3.>

**Commit.** <SHA. Backfilled in Phase 5 after the amendment commit lands.>
```

# PHASE 3 — APPROVAL

Stop. Present the amendment to the approver and wait for one of:

- **Approved as drafted** → Phase 4.
- **Approved with revisions** → update the draft, re-present, iterate until approved.
- **Rejected** → journal the rationale as a *non-amendment* (so the discussion is recoverable when the issue resurfaces); leave the spec unchanged; end.
- **Reclassified as rewrite** → route to a new `spec-write` or `spec-design` session by spec class; end.

# PHASE 4 — APPLY

- Edit SECTION in `SPEC_PATH` to match `After:`.
- On "revert to Draft", update the Status banner and date.
- Apply needed cross-reference follow-ups now — they are part of this amendment, not separate ones, keeping the unit coherent.
- If a top-of-spec "Format note" declares template deviations and this amendment changes one, update it.

Commit, citing the amendment ID:

```
spec: amendment <YYYY-MM-DD-N> — <one-line summary>

See <JOURNAL_PATH> for full amendment record.
```

**Multi-repo:** with `SPEC_REPO_ROOT` set, spec and journal edits are committed there, citing the same amendment ID as related code-side changes. Before the amendment commit ships, verify the codebase side is consistent — if task scope changed, the implementer's next code commit must reflect it.

# PHASE 5 — JOURNAL

**Overwrite `## Current State`** in place to reflect the applied amendment, in the same commit as the entry. STATE is the only in-place-mutated part; entries stay append-only.

Append the Phase 2 block verbatim as one entry headed `## <YYYY-MM-DD> — Amendment <YYYY-MM-DD-N>`, filling **Approver** date and backfilling **Commit** SHA after the amendment commit lands. No second, summarized copy.

**Legacy note.** This single dated form is go-forward only. Older amendments used one of three legacy heading variants and stay readable via INDEX amendment discovery (`grep -nE '^#{2,3} .*Amendment' journal.md`, the reference-dialect union grep), so the change is non-destructive.

With `SPEC_REPO_ROOT` set, commit the journal there, citing the amendment ID and paired with any code-side commit that prompted it.

# PHASE 6 — DOWNSTREAM HANDOFF

Name the next actions:

- **Task in progress** — resumes against the amended spec, restarts, or pauses (the implementer needs to know). Resumption re-orients via `spec-execute` Phase 1, reading the amended spec and new journal entry.
- **Open checkpoint** — closed, re-opened or re-scoped (the reviewer needs to know).
- **Completed work invalidated** — name it and route the redo (usually `spec-execute` re-running a task; sometimes `spec-write` re-decomposing).
- **Status reverted to Draft** — who must re-approve, and by when.

# CROSS-SKILL CASE

When one finding affects several specs — a citation recurring across siblings, a methodology decision touching a related set, a lineage error inherited from upstream — apply one coherent change across all affected artifacts under one amendment ID. Phases 1–3 run normally on the trigger artifact; Phases 4–5 use these four steps across every affected artifact:

1. **Surface.** Record the finding's origin — per-spec CP-1 verdict, batch synthesis, methodology-level open question, sibling drift audit — in the Trigger field. The origin decides where the primary record lives.
2. **Trace upstream.** Before drafting, identify every affected artifact (siblings sharing a citation, journals with the same stale claim, design specs sharing a lifecycle commitment). That set is the scope — do not split into per-artifact amendments or narrow to the trigger artifact.
3. **One amendment ID** (`YYYY-MM-DD-N`) spans all of them, in two functional commits citing it: one for all `SPEC_PATH`-side edits, one for all journal entries (primary + companions). Backfill the journal-commit SHA into each entry's `**Commit:**` field afterwards — a small follow-up commit, not a third functional change.
4. **Verify every endpoint.** Cite each artifact's verification in the Impact block (post-edit grep, audit closure or equivalent). One passing endpoint does not stand in for another.

**Primary vs. companion records.** The Phase 2 block lives at the natural anchor: for a per-spec trigger (CP-1, CP-2, in-flight authoring discovery), the originating spec's journal; for a methodology-level trigger (batch synthesis, cross-spec lifecycle decision), the methodology journal (e.g. a batch audit journal). Every other affected journal carries a companion entry that summarizes impact for its own spec and references the primary by amendment ID without duplicating the block — one source of truth instead of N parallel records to reconcile.

**Does not apply to:**

- **Single-artifact amendments**, even multi-section ones — Phase 4's follow-up rule already covers within-spec coherence.
- **Cross-reference maintenance** — edits that only update stale pointers to the amended artifact ride under the same ID per Phase 4, without trace-upstream or per-endpoint verification; they are bookkeeping, not parallel amendments.
- **Self-referential amendments to this skill** — the primary record lives in the skill's own retroactive-spec journal regardless of trigger origin; that spec's adoption path documents the staged-bootstrap pattern governing the rest.

# OUTPUT FORMAT

- Phases 1–3 and 6 are conversational; Phase 6 names downstream actions explicitly.
- Phase 4 produces a spec edit and a commit; Phase 5 a journal edit.

# HANDOFF NOTES

- **From `spec-execute`** — its Phase 3 or 4 finds the spec wrong; the implementer halts and routes here, carrying evidence (file path, test output, contradiction) into Trigger and Reason.
- **From `spec-review`** — its Phase 3 or 5 finding that should be a spec change rather than a code change arrives via the verdict's "Spec amendments proposed" section.
- **From `spec-design` / `spec-write`** — once the spec leaves Draft and is committed, changes come here; until then the author edits directly.
- Neither `spec-execute` nor `spec-review` applies amendments: they propose, this skill applies. That separation is what keeps amendments visible.
