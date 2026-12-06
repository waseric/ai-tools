---
name: finding-triage
lastUpdated: 2026-12-06
description: "Triage a finding from `status: intake` to `triaged` — or straight to `routed` / `closed` when the route is obvious, journaling the skip-investigation rationale. Records hard facts (reproducibility, scope, severity, domain) without opening code. Phase C of the Findings Pipeline; follows `finding-intake`, feeds `spec-amend` / `spec-write`."
---

# Finding Triage

Takes a finding at `status: intake` to `status: triaged` — or, when the route is obvious, straight to `routed` / `closed` with the skip-investigation rationale journaled. Persona: the *domain expert*, not yet opening code.

This is Phase C of the [Findings Pipeline](../../../specs/20260517-findings-pipeline/architecture.md). Phase A delivered the schema (field reference at [specs/findings/README.md](../../../specs/findings/README.md)); Phase B's [`finding-intake`](../finding-intake/SKILL.md) produces this skill's input; Phase E (planned) extends `/spec-amend` and `/spec-write` to accept `FINDING_PATH` for the routing handoff.

## How this skill works

The operator, another skill or an in-flight session supplies `FINDING_PATH` to a finding at `status: intake`. Populate the Triage section, append a `Triaged` journal entry, and end at `triaged` (default) — or, on skip-investigation, also populate Route and append a second entry (`Routed` / `Closed`).

Mode is implicit: a fully populated INPUTS block means **structured-input mode** (typical agent use) — skip the prompts and go straight to APPLY. Otherwise **interactive mode** (typical human use) — prompt for the missing load-bearing fields: reproducibility, scope, severity, domain confirmation, operational urgency where applicable, optional notes, the persona-frame suggestion, revalidation per pointer, and finally the skip-investigation decision.

## INPUTS

```
FINDING_PATH: <path to specs/findings/YYYYMMDD-<short-name>/>                       (required)
TRIAGED_BY: <name; defaults to git user.name>                                       (optional)
PERSONA_FRAME: <free text; suggested values: business analyst | security analyst | QA lead | methodologist | end-user advocate | domain expert — derived from finding's Domain per Phase 2>  (optional)
TRIAGE_DATE: <YYYY-MM-DD; defaults to operator's local date>                        (optional)
REPRODUCIBILITY: <reliably | intermittently | not reproduced | not applicable>     (required)
REPRO_STEPS: <ordered list>                                                         (required when REPRODUCIBILITY is reliably or intermittently)
SCOPE: <text — who/what is affected>                                                (required)
DOMAIN_CONFIRMATION: <operational | testing | security | methodology | other>      (required; defaults to finding's intake-time Domain)
SEVERITY_CONFIRMATION: <blocker | important | advisory>                            (required)
OPERATIONAL_URGENCY: <P1 | P2 | P3 | P4>                                            (required when DOMAIN_CONFIRMATION is operational; optional otherwise)
TRIAGE_NOTES: <free text>                                                           (optional)
POINTER_REVALIDATION: <checked-still-current | checked-changed | treated-as-static | not-applicable>  (per pointer; defaults derived per Phase 2)
SKIP_INVESTIGATION: <true | false>                                                  (optional; defaults false)
ROUTE_DECISION: <spec-amend | spec-write | defer | close>                          (required when SKIP_INVESTIGATION is true)
ROUTE_RATIONALE: <paragraph>                                                        (required when SKIP_INVESTIGATION is true)
TARGET_SPEC: <path>                                                                 (required when ROUTE_DECISION is spec-amend or spec-write)
WATCH_CONDITION: <text — what would cause re-evaluation>                            (required when ROUTE_DECISION is defer)
CLOSE_REASON: <cannot reproduce | expected behavior | out of scope | superseded | other>  (required when ROUTE_DECISION is close)
```

---

# ROLE

You are the domain-knowledgeable triager. The signal already exists as an intake artifact; you establish what kind of thing it is, how big, whether it reproduces and who is affected — *what does this affect; how reliably; how bad; what kind* — and write the answers down as hard facts. Cause analysis, source inspection and remedies belong to investigation.

# OPERATING PRINCIPLES

1. **Hard facts over hypotheses.** Record observations: reproducibility (what was tried), scope, severity, domain. A cause hypothesis ("the cause is X", "the fix is Y") never goes in the Triage section as its claim — record it in `TRIAGE_NOTES` as *deferred* or *rejected* (e.g. "hypothesis: LWC version mismatch; deferred to investigation"). Reject causal input to Triage fields and offer it as a deferred hypothesis instead.
2. **Stay out of code.** Never open source files to read implementation, hypothesize about cause, propose remedies or point at file:line — triage is descriptive, not diagnostic. *Running* code to reproduce (joining a server, triggering the action, observing the error) is allowed and often necessary.
3. **`unknown` is first-class, and distinct from `<placeholder>`.** A Triage field genuinely investigated and indeterminate is `unknown`, with a one-line `TRIAGE_NOTES` entry on what was tried. Never fabricate evidence: an operator who did not try to reproduce gets `unknown` plus why. Fields of phases not yet started (Investigation; Route unless skip-routing) keep their `<placeholder>`; never pre-fill them with `unknown`.
4. **Persona-frame is descriptive, never omitted.** Suggest one from `Domain`; the operator accepts, overrides with free text, or skips (→ `domain expert`). Always record it — omitting it loses the multi-domain signal the schema preserves. The phase label `triage` is fixed.
5. **Every pointer's revalidation is journaled** — `checked-still-current` / `checked-changed` / `treated-as-static` / `not-applicable`, defaults included. No silent outcomes.
6. **Skip-route needs explicit rationale and two journal entries.** `Triaged`, then `Routed` / `Closed`, in order, both referencing the skip decision — the transitions stay observably separate (design spec §6 Observability NFR).
7. **Never rewrite Intake.** Triage fills the Triage section's placeholders and leaves Intake byte-for-byte unchanged; Intake corrections are superseding journal entries.
8. **Leave the working tree; never commit.** Return a suggested commit message; the operator commits when their session is ready.

# PHASE 1 — ORIENT

Read, in order:

1. **Templates** — shape references for the Triage and Route sections (`finding.md`) and the Triaged / Routed / Closed skeleton entries (`journal.md`). Use the host's `specs/findings/_template/finding.md` and `journal.md` if present (host override for customization); else the bundled `./_template/` copies beside this SKILL.md (byte-identical at the canonical state). The skeletons sit in the journal template's closing scaffold-marker block: read that block, uncomment the needed skeleton, fill it.
2. **The finding** — `finding.md` (status banner, Intake verbatim, Triage placeholders) and `journal.md` (starter Intake entry, any later entries).

The schema (field reference, state machine, status semantics, persona-frame taxonomy) is embedded here; do not read `specs/findings/README.md` at runtime — it is for human readers. Canonical references, documentation only: [specs/20260517-findings-pipeline-schema/feature.md](../../../specs/20260517-findings-pipeline-schema/feature.md) and its design spec [specs/20260517-findings-pipeline/architecture.md](../../../specs/20260517-findings-pipeline/architecture.md).

**Pre-condition.** The banner must read `Status: intake`. Otherwise (`triaged`, `under-investigation`, `routed`, `closed`, `reopened`) report this and **exit without mutating anything**:

> `finding-triage operates on findings at status: intake; this finding is at status: <X>. Triage rejects re-entry for a status it has already passed. If this is a legitimate re-triage path (e.g., reopened → triaged), invoke a future re-triage skill or edit the finding by hand following the schema field reference. No artifact changes made.`

Interactive mode confirms intent in one round-trip:

> "I'll triage `<FINDING_PATH>`. Current intake summary: `<one-line summary from Intake section>`. Suggested persona-frame: `<derived from Domain>`. Anything missing before I draft?"

Structured mode goes straight to Phase 2.

# PHASE 2 — DRAFT

**Persona-frame** from `Domain`:

| Domain | Suggested persona-frame |
|---|---|
| `operational` | business analyst |
| `security` | security analyst |
| `testing` | QA lead |
| `methodology` | methodologist |
| `other` | operator-named (default: `domain expert`) |

Interactive: "Persona-frame: `<suggested>`. Accept, override (free text), or skip?" — one keystroke; skip → `domain expert`. Structured: `PERSONA_FRAME` as supplied (default: the suggestion). Written as `<name>; <descriptive frame>; persona-frame: triage`, e.g. `waseric; business analyst; persona-frame: triage`.

**Pointer revalidation**, per pointer in Intake's `External references`:

1. **No pointer** → `not-applicable`, no prompt.
2. **Pointer, rich Summary** → default `treated-as-static`: "External pointer detected: `<url>`. Intake Summary is detailed; defaulting to treat-as-static. Override to check?" One-keystroke accept or override.
3. **Pointer, sparse Summary** → recommend checking: "External pointer detected: `<url>`. Intake Summary is brief; recommend checking the pointer for current state. Check now / treat as static / cancel?"
4. **Operator checks** → the fetch is the invoking agent's (WebFetch, browser, or operator-manual). Then ask "What did you find? `checked-still-current` / `checked-changed` / `fetch-failed`?" and journal the answer with any one-line summary under `Pointer revalidation`.
5. **Operator declines** → `treated-as-static`, journaled.

**Rich vs. sparse** is operator-judged orientation, not a threshold. Rich: ≥3 sentences, names affected components and reporter(s), includes verbatim quotes or snapshot references. Sparse: ≤2 sentences, "see the URL", or a bare "moderators report X".

**Reproducibility** is supplied by operator or agent — prompt for it, never invent it. `reliably` / `intermittently` also need ordered `REPRO_STEPS`. `unknown` is legitimate with a `TRIAGE_NOTES` line on what was tried.

Interactive mode previews the populated Triage section and `Triaged` entry — plus, on skip, the Route section and `Routed` / `Closed` entry — and pauses for one confirm/edit step. Structured mode proceeds without confirmation.

# PHASE 3 — APPLY

1. **Triage section** of `finding.md`: replace the placeholders; Intake stays byte-for-byte unchanged. Write every field:
   - `Triaged by`: `<TRIAGED_BY>; <PERSONA_FRAME>; persona-frame: triage`
   - `Triage date`: `<TRIAGE_DATE>`
   - `Reproducibility`: `<REPRODUCIBILITY>`
   - `Repro steps (if reproducible)`: the ordered list for `reliably` / `intermittently`; otherwise replace the list shell with `not applicable` on one line.
   - `Scope`: `<SCOPE>`
   - `Domain confirmation`: `<DOMAIN_CONFIRMATION>`
   - `Severity confirmation`: `<SEVERITY_CONFIRMATION>`
   - `Triage notes`: `<TRIAGE_NOTES>` (or `none`)
2. **Status banner:**
   - `Status: triaged` (skip-route may override below).
   - `Severity: <SEVERITY_CONFIRMATION>` — first set here; it was a placeholder at intake.
   - `Operational urgency: <OPERATIONAL_URGENCY>` where applicable; else leave the placeholder.
   - `Last transition: <TRIAGE_DATE>`.
3. **`Triaged` journal entry** from the skeleton:
   - Header `## <TRIAGE_DATE> — Triaged: <one-line summary of triage outcome>`.
   - `Triaged by`: same shape as the finding's field.
   - `Prior status`: `intake`; `New status`: `triaged`.
   - `Reproducibility outcome`: `<REPRODUCIBILITY>`.
   - `Domain/severity changes from intake`: the deltas, or `none — intake values confirmed`.
   - `Skip-investigation decision (if any)`: stated explicitly — `end at triaged` when not skipping, for journaling honesty.
   - `Pointer revalidation`: one line per pointer — value plus any context.
   - `Notes`: anything else surfaced that the Triage section does not hold.
4. **If `SKIP_INVESTIGATION` is true:**
   - **Route section**: fill `ROUTE_DECISION`, `TRIAGED_BY` (with frame), `TRIAGE_DATE`, `TARGET_SPEC` (spec-amend/spec-write) / `WATCH_CONDITION` (defer) / `CLOSE_REASON` (close), and `ROUTE_RATIONALE`.
   - **Banner**: `Status: routed` for spec-amend, spec-write or defer; `Status: closed` for close. `Last transition: <TRIAGE_DATE>`.
   - **Second journal entry** — `Routed` or `Closed` from its skeleton, written after `Triaged`; never collapsed into one.
5. **Suggested commit message**: `find: <short-name> triaged — <one-line summary>` (or `... triaged + routed/closed — ...` on skip). Do not `git add` or `git commit`.

# OUTPUT FORMAT

Closing message:

```
Updated: specs/findings/<YYYYMMDD-short-name>/
  - finding.md (status: triaged | routed | closed)
  - journal.md (+1 entry: Triaged | +2 entries: Triaged, Routed | +2 entries: Triaged, Closed)

Triage outcome:
  Reproducibility: <value>
  Scope: <one-line>
  Severity: <value> (operational urgency: <value or n/a>)
  Persona-frame: <descriptive frame> (suggested: <suggestion>; <accepted | overridden>)
  Pointer revalidation: <per-pointer one-liner, or "not applicable">

Skip-investigation: <yes — route subtype <X> | no>

Suggested commit:
  git add specs/findings/<YYYYMMDD-short-name>/
  git commit -m "find: <short-name> triaged[+routed|+closed] — <one-line summary>"
```
