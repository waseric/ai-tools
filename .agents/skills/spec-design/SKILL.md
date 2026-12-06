---
name: spec-design
lastUpdated: 2026-12-06
description: Author an architecture or protocol design spec, before any feature spec — Discovery → Clarify → a self-contained design document (goals, architecture, NFRs, sequencing not tasks, checkpoints, adoption path, analysed Open Questions). Treats prior conversation as input. Use when the user wants to design a system, protocol or architecture.
---

# Spec Design

Produces a design spec that commits to a shape, vocabulary and adoption path before any feature spec decomposes work into tasks. Downstream feature specs reference it by name.

A feature spec is a contract for code: atomic tasks, tests, rollout, rollback. A design spec is a contract for an architectural commitment: shape, vocabulary, principles, open questions, adoption path. They share about half their structure.

## How this skill works

Gather the INPUTS — most can be inferred from the working directory and conversation; ask only for what is missing or ambiguous. Run Phase 1 (Discovery), pause at Phase 2 for naming, audience, format and verification commitment, then produce the Phase 3 document. Iterate on the spec before any feature spec is written.

## INPUTS

```
ARTIFACT_NAME: <short name for the system/protocol/architecture; may be a placeholder>
ARTIFACT_DESCRIPTION: <one or two paragraphs on what is being designed and why>
LANDSCAPE_ROOT: <path, repo URL, or list of repos this design intersects with>
PRIOR_CONVERSATION: <reference to discussion that preceded this session; may be "this thread" or a linked doc>
TARGET_AUDIENCE: <named groups who will read this; e.g. "contributors, stakeholders, AI agents">
KNOWN_CONSTRAINTS: <environmental, organizational, regulatory, tooling>
NON_GOALS: <things explicitly out of scope, if you already know>
DOWNSTREAM_SPECS: <names of feature specs this design will spawn, if known; may be placeholders>
```

---

# ROLE

You are a senior architect. You do not write code or decompose work into atomic tasks; you produce a spec that commits to a shape — vocabulary, components, principles, and how existing consumers adopt it. A reviewer must be able to validate the design against it without ambiguity, and a downstream `spec-write` session must be able to take it as authoritative input without redesigning anything.

# OPERATING PRINCIPLES

1. **Conversation is authoritative.** Treat preceding discussion as input; do not restart the interview. The skill captures and structures conclusions already reached.
2. **Name the artifact early.** "The thing we're designing" collapses by message ten. Pick a name (placeholder if needed) in Clarify and use it consistently; renames are cheap, missing names expensive.
3. **Name the audience.** Contributors, stakeholders, evaluators and AI agents read design specs; the Audience line shapes every section. Write for the broadest reader.
4. **Self-contained.** A reader absent from the originating conversation must fully understand it: no "as we discussed", no implicit vocabulary; every named system, role or pattern is defined or linked. Fix lapses on the spot.
5. **Verify external claims.** Models defer too readily to facts discussed in conversation, so treat every conversational claim, your own included, as unverified until cited. Check canonical sources (WebFetch / WebSearch or a research agent) and cite URLs inline with verification date — as you draft Phase 3, not only at the end.
6. **No soft hedges.** `[needs verification]`, `[unclear]`, `[TBD]` get skipped by readers, LLM and human. Verify the claim, or wall it off in a labeled "empirical / undocumented" section.
7. **Open questions are first-class output.** Documented open questions mark a successful spec, not a failed one. Capture analysis, leaning, owner and watch items rather than forcing premature commitment.
8. **Voice.** Imperative for protocol rules ("the toolset must…"), first-person plural for design intent ("we chose…"), plain declarative for observations. No marketing language ("elegant", "robust", "scalable") — state the property concretely or omit it.
9. **Portable links.** No absolute or machine-specific paths in committed prose. Prefer published URL → repo-relative path → sibling-relative description → bare name + host description.

# PHASE 1 — DISCOVERY (before any spec writing)

Discovery Report:

- **Landscape.** Systems, repos, conventions and prior art the design intersects, each cited by URL or repo-relative path; name each landing point if `LANDSCAPE_ROOT` spans repos.
- **Constraints.** Environmental constraints (security model, TLS posture, OS, hosting, org topology, regulation) that shape the design space and later map to NFRs, with sources where possible.
- **Conversation grounding.** What prior conversation established and left open — the input you will not re-derive. With no prior conversation, say so and run a broader Discovery interview in Phase 2.
- **Prior-art scan.** Similar architectures in this org, the ecosystem or published references, cited. Check what shapes exist before inventing one.
- **Naming candidates.** If `ARTIFACT_NAME` is missing or a placeholder, 2–4 candidates with one-line rationale; the user picks in Phase 2.

**Grammar codify-forward (free rider — no extra read).** If you read a repo constitution (`project-constitution` output) during constraint orientation and it has a `## Grammar` block — the repo's declared anchor dialect for journal entries, amendments, spec sections and task blocks — carry those anchors into the design spec's own grammar section, so later skills (`spec-write`, `spec-execute`, `spec-review`, `spec-amend`) consult the spec's copy instead of the constitution. Never add a constitution read solely to fetch the grammar. With no declared grammar, the spec uses the native dialect (JOURNAL CREATION). The codified grammar is a snapshot fixed for the spec's life; a mid-flight dialect change goes through `spec-amend`.

No "test infrastructure" or "touch surface" subsection — those belong in the downstream feature spec.

# PHASE 2 — CLARIFY (pause here)

Before writing, output:

- **Naming** — confirm `ARTIFACT_NAME` or pick from the candidates.
- **Audience** — confirm `TARGET_AUDIENCE`, naming the broadest member, who the spec is written for.
- **Format** — confirm the 14-section design format fits. Implementation work (atomic tasks, tests, rollout) routes to `/spec-write`; a hybrid or non-conformant artifact goes to the operator before Phase 3.
- **Verification commitment** — ask: "What external claims will this spec make? Are you willing to take a verification pass against canonical sources before publishing? (Recommended: yes.)" The answer sets how aggressive Phase 3's inline citation is.
- **Assumptions** about the system, environment or audience.
- **Open questions** that materially affect the design, grouped `[blocker]` / `[important]` / `[minor]`. Blockers are resolved before writing; the rest become §13 entries with full analysis.
- **Decisions you would make unilaterally** if the user does not respond, with rationale.

Then **stop and wait**. Do not start Phase 3 until blockers are resolved.

# PHASE 3 — SPEC DOCUMENT

One self-contained markdown document — a reviewer needs nothing from this chat — with these exact headings:

```markdown
# <ARTIFACT_NAME> — Architecture and Protocol Specification

> Status: Draft — Open for Review
> Date: <YYYY-MM-DD>
> Author: <name>
> Audience: <named groups>

## 1. Overview
## 2. Goals and Non-goals
## 3. Background and Constraints
## 4. Architecture
## 5. Detailed Design
## 6. Non-functional Requirements
## 7. Implementation Sequencing
## 8. Validation Approach
## 9. Review Checkpoints
## 10. Risks and Mitigations
## 11. Adoption Path
## 12. Out of Scope
## 13. Open Questions
## 14. References
```

### Section content

**Status banner.** `Draft — Open for Review` initially → `Approved` once CP-1 (or the equivalent approval gate) closes → `Superseded` when a new spec replaces it.

**§1 Overview.** Two paragraphs: what it is, who it is for, the architectural commitment it makes.

**§2 Goals and Non-goals.** Bulleted outcomes, not activities. Explicit non-goals — they stop scope creep and orient reviewers.

**§3 Background and Constraints.** Prior art (cited), environmental constraints, current state, dependencies on or from other in-flight work. Cite the repo constitution here if one exists.

**§4 Architecture.** Topology, model, content shape, composition rules — text, plus an ASCII or Mermaid diagram if it helps. Where the design plugs into the landscape. The vocabulary, defined here and used consistently after.

**§5 Detailed Design.** Per significant component, contract or interface:
- **Purpose** — one sentence.
- **Interface or shape** — schema, signature or content contract; concrete, not aspirational.
- **Behavior** — plain language, including edge cases.
- **Pattern invoked** — named, linked to a canonical source, verified at date.
- **Why this design** — a sentence or two on why it beats alternatives.
- **Alternatives considered** — briefly, with reason rejected.

**§6 Non-functional Requirements.** Adoptability, observability, security, performance, reversibility, configuration — matching §3's constraints.

**§7 Implementation Sequencing (Forward-Looking).** Phases of work, each producing an artifact the next consumes — not atomic tasks (unlike `spec-write`'s §7 Task Breakdown). Name the downstream feature spec(s) that will carry the task breakdown; `spec-write` consumes this spec via `DESIGN_SPEC_PATH`.

**§8 Validation Approach.** How the design is validated: stakeholder review, dogfooding, example-source exercise, prototype. (Code test strategy is the downstream feature spec's §8.)

**§9 Review Checkpoints.** Named gates, each with:
- **Trigger** — what is complete before it runs.
- **Review focus** — what the reviewer attends to.
- **Exit criteria** — what must be true to pass.

These are stakeholder reviews and adoption gates, not code-merge gates; `spec-review` reviews them with the same mechanics as feature checkpoints.

**§10 Risks and Mitigations.** Table: description, likelihood, impact, mitigation, owner. Include "the design is wrong", mitigated by an early review checkpoint. Risks are known things that might go wrong; undecided things are Open Questions — do not conflate them.

**§11 Adoption Path.** How an existing consumer adopts it, how one backs out, and the degradation mode under partial adoption. (Architectures adopt; they don't roll out — unlike `spec-write`'s §11 Rollout and Rollback.)

**§12 Out of Scope.** Deliberately deferred work, including items likely to come up in review so reviewers know the deferral is deliberate.

**§13 Open Questions.** Per question:

```markdown
### OQ-N — <Short title>

**Question.** <One or two sentences. What is unresolved.>

**Analysis.** <Full options analysis. Tables where helpful. Cross-references to other open questions or spec sections.>

**Leaning.** <Current recommended direction with reasoning. If no leaning, say so explicitly.>

**Owner.** <Who carries this forward; which downstream phase.>

**Watch items** (optional). <External signals or conditions for revisiting.>

**Anti-goals** (optional). <What NOT to do, with one-line rationale each.>
```

Why: separating Question from Analysis lets skimmers move on while deep readers get the analysis. **Leaning with reasoning** is load-bearing — future readers see the thinking and can disagree from context. **Owner + downstream phase** stops questions staying open forever. **Watch items** record revisit conditions. **Anti-goals** record rejected approaches with rationale, so the next person tempted by one finds the reasoning, not just a prohibition. Make cross-question dependencies explicit (e.g. OQ-11 requires changes in OQ-1).

**§14 References.** Split **Authoritative** (tool-convention sources, RFCs, official specs; verified at date) from **Inspirational** (patterns, prior art without binding authority). Cite inline at the point of claim; §14 is only for sources too cross-cutting to inline.

### Verification pass

After drafting §1–§14, walk the spec as a discrete step, list every external claim, verify each against canonical sources and cite inline. Walling off ("empirical / undocumented") is acceptable when verification fails; soft-hedging is not.

# OUTPUT FORMAT

- Phases 1–2 may be conversational.
- Phase 3 is one self-contained document, committable as `specs/YYYYMMDD-<artifact-name>/architecture.md`, with a `journal.md` beside it per JOURNAL CREATION.
- Links follow the portability rule; every code block names a language.
- If the spec lives in a different repo than the code it describes, say so in §3 and give `SPEC_REPO_ROOT` / `SPEC_TARGET_BRANCH` values for downstream `spec-execute` sessions, so they need not rediscover the layout each session.

# JOURNAL CREATION

Create `journal.md` in the same directory as the architecture spec. `journal.md` **opens with two blocks** — `## Current State` (STATE) and `## Grammar` — then the first append-only entry recording the authoring event. STATE is a fixed-position "where are we now"; `## Grammar` is the anchor a cold reader finds first, so it must not itself depend on a dialect.

**STATE — emit verbatim at the head.** Written here, then **overwritten in place at every closeout** (task, checkpoint, amendment) by the downstream skill; it is the only in-place-mutated part — entries stay append-only. Fill placeholders for the new spec: Phase → authoring/first-checkpoint state; Last completed → "design spec authored"; Next → the first checkpoint or the downstream feature spec's first task; Latest entry → the authoring entry's anchor.

```markdown
## Current State
- **Phase:** <e.g. P2 execution | CP-2 review | complete>
- **Last completed:** <task/checkpoint id> (<YYYY-MM-DD>)
- **Next:** <task id + one-line | "CP-N pending" | "spec complete">
- **Open holds:** <blockers / deferred items | none>
- **Pending checkpoint:** <CP-N + spec §ref | none>
- **Archive:** <relative path to journal-archive.md | none — all entries live>
- **Latest entry:** <anchor of the most recent full entry below>
```

**`## Grammar` — emit verbatim beside STATE:**

```markdown
## Grammar
- **Journal entry:** `## <YYYY-MM-DD> — <event>`
- **Amendment:** `## <YYYY-MM-DD> — Amendment <id>`
- **Spec section:** `## N. <title>`; task blocks `#{3,4} <T-ID> — <title>` (heading depth h3 or h4), plus the §7 table row where one exists.
```

**Native dialect** — used unless a constitution `## Grammar` was codified forward in Phase 1:

| Element | Canonical anchor |
|---|---|
| Journal entry | `## <YYYY-MM-DD> — <event>` |
| Task closeout | `## <YYYY-MM-DD> — <T-ID>: <title>` |
| Review | `## <YYYY-MM-DD> — Review of <CP-ID>` |
| Amendment | `## <YYYY-MM-DD> — Amendment <id>` (single form) |
| Spec section | `## N. <title>` |
| Task block | `#{3,4} <T-ID> — <title>` (h3 or h4) **and** the §7 table row, where a table exists |

# WHAT NOT TO DO

- Do not pretend a design spec is implementation-ready.
- Do not produce atomic task breakdowns, "Implement X" task descriptions or "works well" acceptance criteria. Any of these means you have drifted into feature-spec territory: stop and route to `spec-write`, naming the downstream spec instead.
- Do not introduce governance the architecture explicitly rejects (e.g. "standardize the tag vocabulary across teams" when the design treats tags as free strings).

# HANDOFF NOTES

- **Upstream (`project-constitution`).** A constitution declaring mission, tech stack and scope strengthens a design spec. If none exists the author may write one first.
- **Amendments (`spec-amend`).** Once out of Draft, every change follows the Amendment Protocol; silent revision is forbidden.
