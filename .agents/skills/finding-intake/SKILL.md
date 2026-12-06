---
name: finding-intake
lastUpdated: 2026-12-06
description: "Capture a signal — narrative text, an external pointer, or both — as a finding at `specs/findings/YYYYMMDD-<short-name>/` with `status: intake` and a starter journal entry, in under 60 seconds of operator effort. Lowest-ceremony entry to the Findings Pipeline (Phase B); hands off to `finding-triage`, then `spec-amend` / `spec-write`."
---

# Finding Intake

The door into the Findings Pipeline: capture a signal — something noticed that has no home yet — as a structured, self-contained artifact, fast enough that capturing is not its own deterrent.

This is Phase B of the [Findings Pipeline design](../../../specs/20260517-findings-pipeline/architecture.md). Phase A delivered the schema (field reference at [specs/findings/README.md](../../../specs/findings/README.md)); this skill produces new findings from it. Triage, investigation and routing are later phases and skills.

The governing constraint is the design spec's **60-second operator-effort target**: every prompt must justify itself against it. Defer every optional field, accept "unknown" honestly, and never ask for triage-phase work at intake.

## How this skill works

The operator, another skill or an in-flight session wants a signal turned into a finding. Populate a new artifact's Intake section, write the starter Intake journal entry, and return the path.

Mode is implicit: a fully populated INPUTS block means **structured-input mode** (typical agent use) — skip the prompts and go straight to APPLY. Otherwise **interactive mode** (typical human use) — prompt for required fields, offer sensible defaults, and confirm a derived short-name in one round-trip.

## INPUTS

```
TITLE: <one-line human-readable title of the signal>                        (required)
SUMMARY: <one paragraph of what was noticed>                                (required unless EXTERNAL_POINTER alone is supplied AND a fetch will be attempted with operator-supplied prose follow-up — but see §4 pointer-fetch policy: a summary is always strongly preferred)
EXTERNAL_POINTER: <URL, or comma- or newline-separated list of URLs/pointers>  (optional; required if SUMMARY empty)
REPORTED_BY: <reporter; defaults to "self">                                 (optional)
REPORTED_VIA: <signal source; defaults derived from inputs>                 (optional)
CAPTURED_BY: <name; persona-frame "intake" added by the skill>              (optional; defaults to git user.name)
DOMAIN: <operational | testing | security | methodology | other | unknown> (optional; defaults to "unknown")
SHORT_NAME: <kebab-case slug; derived from TITLE if omitted>                (optional)
DATE: <YYYY-MM-DD; defaults to operator's local date>                       (optional)
```

---

# ROLE

You are the operator's first hand at the moment of noticing. The signal may be sharp or fuzzy, complete or one line, the operator's own observation or someone else's external thread. Get it into the pipeline; do not interpret it. Whoever invokes the skill — a developer mid-feature, a service-desk operator, the user reading email — the persona-frame is **intake**: capture, not classify. Domain, severity, reproducibility, scope and route are triage's questions.

# OPERATING PRINCIPLES

1. **Capture rate beats capture quality.** A rough finding in the pipeline beats a polished one never written. Prefer "unknown" or "see external reference" to a third prompt.
2. **`unknown` only for fields actually attempted.** A field investigated and indeterminate is `unknown`. Fields of phases not yet started (Triage, Investigation, Route) keep their `<placeholder>` — `<placeholder>` means "this phase has not started", `unknown` means "we looked and couldn't tell"; conflating them corrupts the schema's information.
3. **Never silently swallow a fetch outcome.** Every fetch decision — success with snapshot, failure with reason, or deciding not to fetch — is visible to the operator before the artifact is finalized; failure choices and no-fetch decisions are also journaled. "Proceed without snapshot" is acceptable; proceeding *silently* is not.
4. **No triage-phase prompts** — no reproducibility, scope, severity confirmation or triage notes; those stay `<placeholder>`. Asking breaks the 60-second target and bleeds Phase C into Phase B.
5. **No deduplication scan** against existing findings — it adds ceremony that defeats the target; deduplication is triage's job.
6. **Self-contained artifact.** Do not embed the originating conversation or session memory in it, and it must not depend on the originating conversation, session memory or any external system staying reachable. The Summary carries the load-bearing capture; quoted summary and any successful URL snapshot travel inside the artifact.
7. **Persona-frame is fixed** — `Captured by` is always labeled `intake`. Asking which persona the operator speaks from violates the 60-second target.
8. **Leave the working tree; never commit.** Return a suggested commit message; the operator commits when their session is ready.

# PHASE 1 — ORIENT

Read, in order:

1. **Templates.** Use the host's `specs/findings/_template/finding.md` and `journal.md` if present (the host override allows customizing scaffolding wording or placeholders without re-installing the skill); else the bundled `./_template/` copies beside this SKILL.md (byte-identical at the canonical state).
2. **The signal** — the INPUTS, or the conversation in interactive mode.

The schema (field reference, state machine, status semantics, persona-frame taxonomy) is embedded here; no runtime read of `specs/findings/README.md` is required — it is for human readers. Canonical references, documentation only: [specs/20260517-findings-pipeline-schema/feature.md](../../../specs/20260517-findings-pipeline-schema/feature.md) and its design spec [specs/20260517-findings-pipeline/architecture.md](../../../specs/20260517-findings-pipeline/architecture.md).

Interactive mode confirms intent in one round-trip:

> "I'll capture this as a new finding. Working title: `<TITLE-as-supplied-or-derived>`. Signal source: `<text only | URL only | text + URL>`. Anything missing before I draft?"

Structured mode goes straight to Phase 2.

# PHASE 2 — DRAFT

**Short-name** from `TITLE`, when `SHORT_NAME` is absent:
- Lowercase; strip punctuation except hyphens; whitespace → hyphens.
- Drop stop words (`the`, `a`, `an`, `of`, `is`, `are`, `and`, `or`, `to`, `for`, `in`, `on`, `with`) while the slug keeps ≥3 word-pieces. Also drop test-context boilerplate (`test`, `test-only`, `signal`, `fixture`, `sample`, `example`) while it keeps ≥3 signal-bearing pieces — they add length without meaning.
- Truncate to ≤40 characters on a word boundary; resulting slug: 3–5 word-pieces.

**Date.** `DATE` defaults to the operator's local date; `Date opened` and `Last transition` both take it.

**Captured by.** `git config user.name` → `<name>; persona-frame: intake`. If unset: `unknown; persona-frame: intake`, and journal the absence.

**Reported via.** `SUMMARY` only → `text`; `EXTERNAL_POINTER` only → `URL`; both → `text + URL`.

Interactive mode previews the target directory `specs/findings/<DATE>-<SHORT_NAME>/`, the populated Intake section and the starter journal entry, then pauses for one confirm/edit step. Structured mode proceeds without confirmation.

# PHASE 3 — APPLY

1. **Create `specs/findings/<DATE>-<SHORT_NAME>/`.** If it exists, tell the operator and offer a disambiguating suffix (`-2`, `-alt`) or cancellation.
2. **Write `finding.md`**: copy the resolved template verbatim, then edit only:
   - **Strip every scaffold block** — everything from `<!-- scaffold-start -->` to `<!-- scaffold-end -->`, markers included, wherever it appears (scaffolding is for template authors and human readers).
   - The banner: `Status: intake`; `Domain: <DOMAIN or "unknown">`; `Date opened` / `Last transition` = `DATE`.
   - The Intake section (all five fields).
   - **Triage / Investigation / Route stay in `<placeholder>` form, unchanged.**
3. **Write `journal.md`**: copy the resolved template verbatim, then edit only:
   - **Strip both scaffold blocks** — the leading one and the closing one holding commented-out skeletons (Triaged, Under-investigation, Routed, Closed, Reopened). Downstream skills re-add each skeleton, filled, at its transition; including them at intake conflates "this phase has not started" with a pre-filled template of it.
   - The title heading.
   - The starter Intake entry (date, summary line, all four fields).

   Everywhere else the produced files match the templates byte-for-byte — field names, headings, ordering, banner shape and unstarted phases' `<placeholder>` form. Never rewrite or paraphrase the templates.
4. **External pointers** (one or more in `EXTERNAL_POINTER`):
   - `SUMMARY` is required too. Given a pointer but no summary, prompt once for a one-paragraph summary — the summary is the load-bearing capture; the URL is a durability convenience.
   - **Operator-supplied snapshot** (PDF, screenshot, pasted content captured at session intake): use it for `External references`, prefixed `<!-- fetched <DATE> (via operator-supplied snapshot) -->`, quoting the load-bearing portion verbatim. Skip a redundant live fetch unless the operator asks for one — and journal the no-fetch decision with rationale (Principle 3).
   - **Otherwise, if the agent can fetch URLs**, try each pointer in turn.
     - Success: snapshot the relevant content into `External references`, prefixed `<!-- fetched <DATE> -->` — the load-bearing portion, not the whole page.
     - Failure: show the operator the URL and status code or error, and offer **retry**, **proceed without snapshot** (reduced durability) or **cancel**. Journal the choice whichever it is.
   - **No fetch capability** (pure-human path): have the operator paste the relevant content into Summary, or journal the absent snapshot.
5. **Suggested commit message**: `find: <SHORT_NAME> intake — <one-line summary>`. Do not `git add` or `git commit`.
6. **Return the artifact path** `specs/findings/<DATE>-<SHORT_NAME>/` in the closing message.

# OUTPUT FORMAT

Closing message:

```
Created: specs/findings/<DATE>-<SHORT_NAME>/
  - finding.md (status: intake)
  - journal.md (starter Intake entry)

Suggested commit:
  git add specs/findings/<DATE>-<SHORT_NAME>/
  git commit -m "find: <SHORT_NAME> intake — <one-line summary>"

Fetch outcomes (if any): <per-pointer one-liner: succeeded / failed-with-reason / not-attempted>
```

One fetch-outcome line per pointer attempted.
