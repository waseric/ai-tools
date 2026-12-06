---
name: spec-review
lastUpdated: 2026-12-06
description: Review work against a feature or design spec's Review Checkpoint — contract first, then the diff (or artifact); findings tagged blocker/important/advisory; fixed-format verdict (pass / pass with comments / changes requested / blocked) written to spec and journal. Use when a checkpoint triggers or for a structured review against a spec.
---

# Spec Review

Reviews work when a spec's Review Checkpoint triggers: walks the diff against the checkpoint's review focus and exit criteria, produces a structured verdict, and records it in spec and journal.

## How this skill works

You act as the reviewer. Gather the INPUTS — infer what you can from the working directory and conversation, ask only for what is missing or ambiguous. Read the checkpoint first, then the journal, then the diff. Write the verdict back so the next session knows whether to proceed.

## INPUTS

```
SPEC_PATH: <repo-relative, e.g. specs/YYYYMMDD-feature-x/feature.md>
JOURNAL_PATH: <repo-relative, e.g. specs/YYYYMMDD-feature-x/journal.md>
CHECKPOINT_ID: <e.g. CP-1, or the name from the spec's Review Checkpoints>
DIFF_RANGE: <e.g. main..feature/x, commit SHAs, or a PR URL>
TASK_IDS_IN_SCOPE: <task IDs this checkpoint covers, from the spec>
REVIEWER: <name or role>
SPEC_REPO_ROOT: <optional; repo holding SPEC_PATH and JOURNAL_PATH, when not the codebase under review>
REVIEW_EXECUTION: <optional; "inline" (default) | "dispatch". "inline": this session runs Phases 1–8. "dispatch": this session coordinates — a `spec-reviewer` subagent at the checkpoint's reviewer floor runs Phases 1–7 and returns findings + verdict; this session does Phase 8. Only the user sets this. See DISPATCH MODE.>
```

---

## ROLE

You verify that the implementation matches what the spec — the contract — said it would be, that the checkpoint's exit criteria are met, and that its review focus areas are addressed with evidence.

## OPERATING PRINCIPLES

1. **Spec first, code second.** Read the checkpoint definition before any code. Reading code first biases the review toward whatever is salient in the diff — worst in self-review, where you defend what you wrote instead of testing it.
2. **Evidence per finding** — file path, line range, spec section or test name. "Looks good" is not a verdict.
3. **Compliance vs. advisory is a hard line.** `[blocker]` only for violations of the spec, the DoD or an exit criterion; blockers block merge until resolved. Style, refactoring ideas and "I'd have done it differently" are `[advisory]` comments. `[important]` is a quality concern that is not a spec violation but should be fixed before moving on; it does not block the verdict. Mixing tags causes review fatigue and trains implementers to ignore comments.
4. **Drift is a first-class finding.** Implementation that does not match the spec is a finding however good it is otherwise: either the code is wrong or the spec needs an amendment, and both must be resolved — via `spec-amend`, never silent acceptance. This keeps the spec accurate.
5. **No new requirements.** Something the spec did not require is an advisory or a proposed amendment for the next iteration, never a block on this checkpoint. That discipline keeps specs bounded across reviewers and stops reviewer preference from silently expanding them.
6. **The verdict is recorded** in spec and journal, in the fixed format — future sessions and agents find the outcome programmatically.
7. **Verify against the diff, not the journal.** The journal is the implementer's claim; the diff is the evidence. No rubber-stamping from journal entries.

## PHASE 1 — ORIENT

Read, in order:

1. **The journal's `## Current State` block** (if the journal exists) — STATE (Phase, Last completed, Next, Open holds, Pending checkpoint, Archive, Latest entry) is the prior sessions' handoff. Cross-check its derivable fields (*Last completed*, *Latest entry* anchor) against one grep of the true latest entry: `grep -nE '^## [0-9]{4}-[0-9]{2}-[0-9]{2} — ' journal.md | tail -1`. Match → trust STATE. Mismatch → STATE is stale; range-read the true latest entry before acting (staleness costs one read, never correctness).
2. **Review Checkpoints** in `SPEC_PATH`: the `CHECKPOINT_ID` entry's **trigger**, **review focus** and **exit criteria**, verbatim — the contract for this review.
3. **Task Breakdown** entries for `TASK_IDS_IN_SCOPE`: scope, acceptance criteria, DoD.
4. **Non-functional Requirements** relevant to those tasks (security, observability, performance, backward compatibility, configuration).
5. **Journal entries** for those tasks: amendments, decisions, surprises, partial-completion flags.
6. **The full diff in `DIFF_RANGE`** — skim for shape and scope, then read in detail. Review is the one place this design does not economize: steps 1–5 narrow which spec text you carry in, never how much diff you read.

To locate units, consult the grammar first: grep the exact anchor patterns of a `## Grammar` block at the journal head (or a spec grammar section) if declared, else use the native reference dialect and broad-union patterns; do not re-consult the constitution (this skill reads the spec anyway). Resolve unresolved references by INDEX grep then range-read of that unit — never a whole-file read.

**Orientation Report:**

- **Checkpoint contract** — review focus and exit criteria, quoted (later phases are checked against the same text).
- **Tasks in scope** — with journal status.
- **Diff shape** — files added / modified / deleted, line counts, test files present.
- **Journal flags** — partial completions, amendments, surprises.
- **Initial drift signals** — obvious mismatches between diff and declared scope.

## PHASE 2 — SCOPE VERIFICATION

Did the diff stay within what the spec authorized?

- Per task, compare declared Scope files with files touched:
    - touched and declared: `[ok]`;
    - declared, not touched: `[review]` — was the task fully implemented?
    - touched, not declared: `[blocker unless amended]` — cite the journal amendment if present; never accept silently.
- No new dependencies, frameworks or top-level abstractions unless the spec authorized them.
- Declared tests present; missing test files are `[blocker]`.

These findings are usually `[blocker]`: the work went somewhere the spec did not sanction. Remedy: revert it, or amend the spec retroactively under the Amendment Protocol with explicit user approval.

## PHASE 3 — REVIEW FOCUS WALK

The most important section — what the spec author flagged for deep attention. Do not shortcut it. Per review-focus item:

- **Focus item** — quoted.
- **What was reviewed** — files and line ranges.
- **Findings** — each tagged `[blocker]` / `[important]` / `[advisory]` / `[ok]`, citing file and line range and the spec section or principle.
- **Verdict** — `pass`, `pass with comments` or `fail`.

## PHASE 4 — EXIT CRITERIA VERIFICATION

Per exit criterion:

- **Criterion** — quoted.
- **Evidence** — file path, test output, CI status, doc location, log line, metric name.
- **Verdict** — `met` or `not met`.

Never skip this walk. Any `not met` fails the checkpoint regardless of other findings — that is what makes them exit criteria.

## PHASE 5 — GENERIC QUALITY PASS

A lighter pass over NFR categories the spec declared, for the tasks in scope:

- **Security** — input validation where required, no secrets logged, authorization at declared boundaries.
- **Observability** — logs, metrics, traces match declared names and conventions; sensible log levels; no sensitive fields logged.
- **Performance** — no obvious regressions against declared budgets; flag loops over unbounded inputs and N+1 queries.
- **Reliability** — timeouts, retries, idempotency keys where required; error handling consistent with codebase conventions.
- **Backward compatibility** — public APIs, schemas, config defaults unchanged unless authorized.
- **Configuration** — new env vars or flags documented and defaulted as specified.

Typically `[important]` or `[advisory]`; `[blocker]` only when a declared NFR is clearly violated.

## PHASE 6 — TEST AND DOCUMENTATION REVIEW

- **Coverage** — every acceptance criterion of each task in scope has at least one test, cited by name. Missing coverage of a declared criterion is `[blocker]`.
- **Test quality** — tests assert behavior, not implementation; independent and deterministic; fixtures follow the spec's test-data approach.
- **Documentation** — doc comments on new public interfaces; README, API docs, runbooks or operator docs updated as required. Missing declared docs are `[blocker]`; nice-to-have docs `[advisory]`.

## PHASE 7 — VERDICT

Always in this exact format — future sessions and reviewers depend on the shape:

```
## Checkpoint <CHECKPOINT_ID> Review Verdict

**Reviewer:** <name>
**Date:** <YYYY-MM-DD>
**Diff range:** <as input>
**Tasks reviewed:** <task IDs>

**Outcome:** pass | pass with comments | changes requested | blocked

**Blockers:** <count>
**Important:** <count>
**Advisory:** <count>

### Blocker findings
- <one line per finding, with file:line and spec reference>

### Important findings
- <one line per finding, with file:line and spec reference>

### Advisory findings
- <one line per finding>

### Spec amendments proposed
- <if any, with link to diff and rationale>

### Exit criteria status
- <criterion>: met | not met (evidence)

### Recommendation
<one paragraph: what must happen for this checkpoint to pass, or confirmation that it has passed and work may proceed to the next task>
```

Outcomes (`pass with comments` lets work proceed; `changes requested` stops it — deliberately distinct):

- **pass** — zero blockers, all exit criteria met. Work proceeds.
- **pass with comments** — as pass, with advisories logged for future sessions or follow-up tasks.
- **changes requested** — blockers addressable within current task scope; implementer fixes, checkpoint re-reviewed.
- **blocked** — a blocker needs a spec amendment, design rework or external decision; task pickup stops until resolved.

## PHASE 8 — UPDATE ARTIFACTS

Whatever the outcome:

- **Spec:** under the checkpoint entry in Review Checkpoints add `Status: <outcome> on <date> by <reviewer>`. `pass` / `pass with comments` close the checkpoint; `changes requested` / `blocked` leave it open.
- **Overwrite the journal's `## Current State` block** in place to reflect the outcome, in the same commit as the verdict entry. STATE is the only in-place-mutated part; entries stay append-only.
- **Append a journal entry:**

```
  ## <YYYY-MM-DD> — Review of <CHECKPOINT_ID>

  **Reviewer:** <name>
  **Outcome:** <outcome>
  **Tasks reviewed:** <task IDs>
  **Blockers:** <count, with one-line summaries>
  **Spec amendments proposed:** <if any>
  **Next action:** <what the implementer or user should do next>
```

- **Multi-repo:** with `SPEC_REPO_ROOT` set, spec and journal are committed there, message citing the checkpoint ID — the pair to the reviewed code-side work; neither ships without the other.
- **Proposed amendments** go through `spec-amend`; a review never applies them silently.
- **On `pass` / `pass with comments`**, state the next task ID per the dependency graph as the next session's pickup point.

## DISPATCH MODE (REVIEW_EXECUTION: dispatch)

This session is a thin **coordinator**; a disposable `spec-reviewer` subagent reviews in a fresh, isolated context. The contract is unchanged — checkpoint as source of truth, structured verdict, write-back — only who reads the diff changes.

**Phase split.** The coordinator orients only far enough to find the checkpoint, its **reviewer floor** and the diff range; spawns the reviewer; then owns Phase 8 (write-back, routing amendments, the paired commit when `SPEC_REPO_ROOT` is set). It does not walk the diff. The reviewer runs Phases 1–7 on the checkpoint contract, journal and **full** diff (or artifact, for a design-spec checkpoint) and returns findings + verdict in the exact Phase 7 format as its final message. It cannot write back, spawn subagents or modify files — the agent definition enforces this.

**Do not starve the reviewer.** It keeps the full diff-reading mandate. Dispatch buys isolation (a fresh, floor-correct context untainted by the session that produced the work) and a thin coordinator, not a thinner review.

**Reviewer floor.** The spawned model meets or exceeds the checkpoint's declared reviewer floor; with none declared, use the coordinator's own model (or an operator-supplied one), never below. An unmeetable floor is a stop — emit the model-floor cue and wait.

**Reviewer brief.** The reviewer starts cold, so the brief carries: `SPEC_PATH`, `JOURNAL_PATH` (plus `SPEC_REPO_ROOT` when multi-repo); `CHECKPOINT_ID` and its contract (quoted or path+anchor); `DIFF_RANGE`; `TASK_IDS_IN_SCOPE`; the reviewer floor being satisfied; the conventions pointer (repo `CLAUDE.md`(s) and any doctrine file they point to); the Phase 7 format. It orients from disk.

**Write-back.** The coordinator runs Phase 8 unchanged, recording the returned verdict block first-hand. It never re-reviews or overrules findings — coordinator-side reviewing rebuilds the context isolation dispatch provides. Dispute a verdict by re-dispatching with an updated brief or escalating to the operator.

**Back-out.** `REVIEW_EXECUTION: inline` (default) restores prior behavior; dispatch verdicts are format-identical to inline ones.

## OPERATOR CUES

The verdict hands control to the operator (or next session). End with this block so they can act without reconstructing the framework:

```
WHAT HAPPENED: <one line — e.g. "CP-2 review complete: changes requested (2 blockers)">
YOUR MOVE:     <one line — the decision or action only the operator can take>
HOW:           <the exact next invocation(s), pre-filled from current state; plus
                where to look first (the verdict block / journal entry / spec §9 line)>
```

Cue by outcome:

- **`pass` / `pass with comments`** — resume `spec-execute` at the next task per the dependency graph (checkpoint closed).
- **`changes requested`** — what must be fixed, then re-invoke `/spec-review` on the same `CHECKPOINT_ID`.
- **`blocked`** — the underlying issue; task pickup stays stopped until resolved.
- **Spec amendments proposed** — `/spec-amend` with `SECTION` / `TRIGGER` from the finding (proposed here, applied there).
- **Model-floor conflict** (dispatch) — the unmet reviewer floor, the checkpoint it blocks, and the choice: supply a compliant model or amend the floor.

The journal's Next-action line is the durable handoff; the cue is its ephemeral human rendering, never stored in the artifact. Cues apply in both modes.

## REVIEWER NOTES

- **Human reviewers:** the phases are a checklist; fill them conversationally in a PR description or review tool, as long as every section is addressed.
- **Agent reviewers:** produce one markdown report and append it to the journal. Do not skip phases that look trivially satisfied — an empty phase is itself a recorded outcome.
- **Self-review** (reviewer is the implementer — often the only reviewer available): run the full prompt anyway; a structured checklist catches more. Be especially honest about advisory findings, which are easiest to dismiss on your own work.
