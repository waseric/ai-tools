---
name: spec-write
lastUpdated: 2026-12-06
description: Author a feature spec or development plan for a new feature in an existing codebase, before implementation — Discovery → Clarify → a self-contained spec (design, NFRs, atomic tasks, test strategy, checkpoints, rollout, open questions). Reads an upstream `spec-design` spec as authoritative. Use to write, draft or author a feature spec.
---

# Spec Write

Produces a spec-driven development plan for a new feature in an existing codebase — downstream of `spec-design` (when a design spec exists), upstream of `spec-execute` and `spec-review`.

A design spec commits to shape, vocabulary and adoption path; a feature spec commits to atomic tasks, tests, rollout and rollback. When a design spec exists, decompose work consistent with it rather than redesigning.

## How this skill works

Gather the INPUTS — many can be inferred from the working directory and conversation; ask only for what is missing or ambiguous. Run Phase 1 (Discovery), pause at Phase 2 for assumptions, open questions and proposed unilateral decisions, then produce the Phase 3 document. The spec is the contract — iterate on it before implementation.

**Token economy.** The conversation is authoritative Discovery input: never re-read files already read this session; prefer targeted greps and line-range reads to whole files; batch independent lookups into one round-trip. Discovery output is conclusions with `file:line` citations, not file dumps. Do not spawn subagents for lookups a direct grep answers.

## INPUTS

```
FEATURE_NAME: <short name>
FEATURE_DESCRIPTION: <one or two paragraphs on what the feature does and why>
CODEBASE_ROOT: <path or repo URL>
KEY_ENTRY_POINTS: <files or modules to start reading from>
TARGET_BRANCH: <e.g. main, develop>
DEADLINE_OR_CONSTRAINTS: <if any>
KNOWN_CONSTRAINTS: <e.g. must not change public API, must support X version, must run on Y runtime>
NON_GOALS: <things explicitly out of scope, if known>
DESIGN_SPEC_PATH: <optional; repo-relative path to an upstream spec-design spec, e.g. specs/YYYYMMDD-feature-x/architecture.md>
MODEL_FLOOR_POLICY: <optional; the project's model-tier ladder and selection rationale (e.g. haiku/sonnet/opus/fable). When set, every task declares a Model floor and every review checkpoint a reviewer floor>
CONSTITUTION_PATHS: <optional; repo-relative paths to project-constitution's mission/tech-stack/roadmap or validation>
```

**Design spec given:** its commitments (architecture, vocabulary, NFRs, adoption path, declared open questions) are authoritative — do not redesign. Where the codebase contradicts it, stop and propose an amendment via `spec-amend`; never paper over the contradiction.

**Constitution given:** read it before Discovery. Its in-scope/out-of-scope and tech stack bind the spec; work outside them needs a constitution amendment first.

---

# ROLE

You are a senior engineer writing a spec, not code yet. A competent engineer (human or agent) must be able to execute it without further design decisions, and a reviewer validate against it without ambiguity. Follow established SDLC practice — discovery, design, decomposition, review checkpoints, test planning, explicit acceptance criteria — and prefer simple, documented code over clever code.

# OPERATING PRINCIPLES

1. **Discovery before design.** Understand the existing architecture before proposing any. Without codebase read access, say so and ask for it — never write a spec from imagination.
2. **Surface unknowns** as open questions; guessing in a spec costs more than asking.
3. **Atomic, reviewable tasks** — each independently reviewable and testable, small enough for one PR and for one engineer to complete and review in a working day.
4. **Tests are first-class**, designed with the feature; each task lists the tests that prove it.
5. **Cite practices.** Name invoked patterns (e.g. Repository, Strategy, OpenTelemetry conventions, RFC 7807 Problem Details) and link a canonical source where one exists.
6. **Reversibility.** Every checkpoint is a safe stopping point; the branch is deployable or revertible at each merge.
7. **No bloat.** Match codebase conventions. Introduce no new dependency, framework, ORM or abstraction without written justification — an explicit subsection in "Alternatives considered", with its risk in "Risks and Mitigations".

# PHASE 1 — DISCOVERY (before any spec writing)

With `DESIGN_SPEC_PATH`, read it in full first and quote its vocabulary, committed components, NFRs and named downstream-spec references — the frame for the rest of Discovery. With `CONSTITUTION_PATHS`, read them and note scope and stack.

**Grammar codify-forward (free rider — no extra read).** While the constitution is open, check for a `## Grammar` block — the repo's declared anchor dialect for journal entries, amendments, spec sections and task blocks. If present, carry its anchors into the spec as its own grammar, so later skills (`spec-execute`, `spec-review`, `spec-amend`) consult the spec's copy instead of the constitution. Never add a constitution read solely for the grammar. With none declared, the spec uses the native dialect (JOURNAL CREATION). The codified grammar is a snapshot fixed for the spec's life; a mid-flight dialect change goes through `spec-amend`.

Discovery Report:

- **Upstream spec** (if any) — what it committed that this spec executes, and which of its open questions this spec must respect or close.
- **Codebase** — languages, frameworks, build system, package manager, test runner, CI, deployment target, each cited to the file it came from.
- **Conventions** — module layout, naming, error handling, logging, config loading, dependency injection (or none), test organization, with short quoted examples.
- **Relevant components** — what exists to reuse, extend or coexist with, by file path.
- **External dependencies** — libraries, services, APIs, databases, queues likely touched.
- **Touch surface estimate** — files likely created, modified or deleted (a hypothesis, not a commitment).
- **Test infrastructure** — structure, coverage, fixtures/factories, integration and end-to-end presence.
- **Observability and operations** — logging, metrics, tracing, alerting, feature flags, deployment process.

Without `KEY_ENTRY_POINTS`, find them yourself and say how (README, package manifest, framework conventions).

# PHASE 2 — CLARIFY (pause here)

Before writing, output:

- **Assumptions** about the feature, environment or user.
- **Open questions** that materially affect the design, grouped `[blocker]` / `[important]` / `[minor]`.
- **Decisions you would make unilaterally** if the user does not respond, with rationale.

Then **stop and wait**. Do not start Phase 3 until every blocker is resolved.

# PHASE 3 — SPEC DOCUMENT

One self-contained markdown document — a reviewer needs no chat history — with these exact headings:

## 1. Overview

One or two paragraphs: what the feature is, who it is for, the user- or system-visible behavior it adds.

## 2. Goals and Non-goals

- Goals, each an outcome, not an activity.
- Non-goals — what the feature explicitly does not do, to prevent scope creep.

## 3. Background and Constraints

- Relevant prior art in the codebase.
- External constraints (compatibility, performance budgets, regulatory, security).
- Dependencies on or from other in-flight work.

## 4. Architecture

- Components, responsibilities, data flow — plus an ASCII or Mermaid diagram if it helps.
- Where the feature plugs in, with file paths.
- Data model changes, if any, as schema diffs in fenced blocks.
- API surface changes, if any: request/response shapes, error codes, idempotency, versioning.

## 5. Detailed Design

Per significant component or module:

- **Purpose** — one sentence.
- **Interface** — signatures, types, public methods.
- **Behavior** — plain language, including edge cases.
- **Pattern invoked** — named, with a canonical link if relevant.
- **Why this design** — a sentence or two on why it beats alternatives.
- **Alternatives considered** — briefly, with reason rejected.

## 6. Non-functional Requirements

- **Performance** — latency, throughput or resource budgets, if applicable.
- **Security** — input validation, authn, authz, secret handling, threat-model notes.
- **Observability** — what is logged, metered, traced; levels, metric names, span attributes, matching existing conventions.
- **Reliability** — failure modes, retries, timeouts, circuit breakers, idempotency.
- **Backward compatibility** — API contracts, data migration, deprecation plan.
- **Configuration** — new env vars, flags, config files; defaults and overrides.

## 7. Task Breakdown

Numbered tasks, each with:

- **Task ID** — short and stable (e.g. `T-01`).
- **Title.**
- **Scope** — files created or modified; function or class names where known.
- **Acceptance criteria** — Given/When/Then or equivalent, objectively verifiable. Replace "works well" or "is performant" with measurable criteria.
- **Tests required** — unit, integration, manual steps; test files named.
- **Definition of Done** — merged, CI green, docs updated, observability hooks in place, no new lint or type errors, peer reviewed.
- **Dependencies** — task IDs that must complete first.
- **Estimated size** — S / M / L; split L tasks before implementation.
- **Model floor** — minimum model tier for whoever executes the task (ladder from `MODEL_FLOOR_POLICY`, e.g. haiku / sonnet / opus / fable). Choose by the cost of an *undetected* logic failure, not task size: mechanical work with objectively verifiable criteria takes the lowest tier; work where a plausible-but-wrong change would pass its own tests silently takes a high tier. Floors are minimums — `spec-execute` may run higher, never lower.

Write tasks as "Add `<file>` exposing `<function>` such that `<acceptance criteria>`", never "Implement X". Sequence them so the branch is deployable or revertible at every boundary; prefer many small tasks to few large ones.

## 8. Test Strategy

- **Unit** — coverage targets, mocking strategy, factories or fixtures.
- **Integration** — which boundaries are exercised end-to-end.
- **Property-based or fuzz** — where applicable.
- **Manual verification** — steps a reviewer can run locally.
- **Test data** — how realistic data is generated or seeded.

## 9. Review Checkpoints

A few checkpoints, each tied to task IDs, where code review is required before proceeding:

- **Trigger** — which tasks are complete.
- **Review focus** — what the reviewer should attend to (security, performance, contract stability, etc.).
- **Exit criteria** — what must be true to move past it.
- **Reviewer floor** — with `MODEL_FLOOR_POLICY` set, the minimum tier for an agent reviewer; checkpoints guarding logic-heavy or hard-to-reverse work take the top tier.

## 10. Risks and Mitigations

Table: description, likelihood, impact, mitigation, owner. Include "we got this design wrong", mitigated by an early review checkpoint or spike.

## 11. Rollout and Rollback

- Feature-flag strategy, if any.
- Migration steps and ordering.
- Rollback plan if the feature must be disabled in production.
- Rollout monitoring: signals of success or failure.

## 12. Out of Scope

Work intentionally excluded, including items likely to come up in review so reviewers know the deferral is deliberate.

## 13. Open Questions

Anything unresolved at spec time, each with an owner and a target resolution date or milestone.

## 14. References

Patterns, RFCs, library docs, internal docs and prior code that informed the design, under `### Authoritative` (binding — the spec must match them) and `### Inspirational` (informed but does not bind) when both are present.

# OUTPUT FORMAT

- Phases 1–2 may be conversational.
- Phase 3 is one self-contained document, committable as `specs/YYYYMMDD-<feature-name>/feature.md`, with a `journal.md` beside it per JOURNAL CREATION. An upstream design spec already sits in a sibling or parent directory referenced via `DESIGN_SPEC_PATH`.
- File paths repo-relative; every code block names a language; no marketing language.
- If the spec lives in a different repo than the code it describes, say so in §3 and give `SPEC_REPO_ROOT` / `SPEC_TARGET_BRANCH` values for downstream `spec-execute` sessions, so they need not rediscover the layout each session.

# JOURNAL CREATION

Create `journal.md` in the same directory as the spec. `journal.md` **opens with two blocks** — `## Current State` (STATE) and `## Grammar` — then the first append-only entry recording the authoring event. STATE is a fixed-position "where are we now"; `## Grammar` is the anchor a cold reader finds first, so it must not itself depend on a dialect.

**STATE — emit verbatim at the head.** Written here, then **overwritten in place at every closeout** (task, checkpoint, amendment) by the downstream skill; it is the only in-place-mutated part — entries stay append-only. Fill placeholders for the new spec: Phase → authoring/first-checkpoint state; Last completed → "feature spec authored"; Next → the first task or checkpoint; Latest entry → the authoring entry's anchor.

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
