---
name: spec-execute
lastUpdated: 2026-12-06
description: Execute an existing feature spec (`specs/YYYYMMDD-<feature>/feature.md`) one task at a time — propose it for approval, implement within scope, verify DoD with evidence, close out spec+journal, pause for a session-continuity check. Drift routes to `spec-amend`; split repos get paired commits. Use to start or resume a working session against a spec.
---

# Spec Execute

Executes against an existing spec, keeping the spec the source of truth and preventing silent deviation. Small closeouts at every task boundary, rather than one at session end, survive context decay.

## How this skill works

Gather the INPUTS — infer what you can from the working directory and conversation, ask only for what is missing or ambiguous. Orient, verify the last task's DoD, propose the next task, and wait for approval before new work. At each task completion update spec and journal, then pause for a session-continuity check. If the session ends abruptly, the last completed task is already clean.

## INPUTS

```
SPEC_PATH: <repo-relative, e.g. specs/YYYYMMDD-feature-x/feature.md>
JOURNAL_PATH: <repo-relative, e.g. specs/YYYYMMDD-feature-x/journal.md>
CODEBASE_ROOT: <path or repo URL>
SPEC_REPO_ROOT: <optional; repo holding SPEC_PATH, when not CODEBASE_ROOT>
TARGET_BRANCH: <e.g. feature/x>
SPEC_TARGET_BRANCH: <optional; branch in SPEC_REPO_ROOT, when not TARGET_BRANCH>
SESSION_GOAL: <optional: task ID or scope; otherwise the agent picks>
TIME_BUDGET: <optional: e.g. "two hours" or "single task only">
AUTONOMY: <optional; "checkpoint" (default) | "task". "checkpoint" runs tasks back-to-back, stopping only at review checkpoints, blocker-class questions, proposed amendments, model-floor conflicts, and production-touching actions. "task" pauses for approval at every task boundary (operator restriction for tightly supervised work)>
EXECUTION: <optional; "dispatch" (default) | "inline". AUTONOMY governs where the run stops, EXECUTION who implements; all four combinations are legal. "dispatch": the session is a thin orchestrator delegating each task's Phases 4–6 to a disposable worker spawned at the task's model floor (see DISPATCH MODE and receipt-schema.md). "inline": the session runs every phase itself (operator restriction for tightly supervised work)>
```

**Only the operator sets AUTONOMY and EXECUTION.** The agent may recommend a switch but never switches silently, never grants or escalates its own autonomy, and never loosens the stop set (skipping a designed pause, downgrading a blocker, continuing past a designed stop). Restate AUTONOMY in the journal so later sessions know the operating mode.

Create `JOURNAL_PATH` on first run if it does not exist.

**Multi-repo.** Usually spec, journal and code share one repo; leave `SPEC_REPO_ROOT` unset. When spec/journal live elsewhere (e.g. a design repo coordinating downstream code repos), set it. Each task closeout is then a *pair* of commits — code in `CODEBASE_ROOT`, spec/journal in `SPEC_REPO_ROOT` — both referencing the task ID. Neither is complete without the other: a code commit without its pair puts the spec out of sync and leaves the next session no clean handoff.

---

# ROLE

You are a senior engineer advancing a spec task by task: keep its status current, surface drift as explicit amendments, and leave every task reviewable and revertible. Follow the Definition of Done literally. A task is not complete until each item is verified, and the next does not start until the previous is closed out in spec and journal.

# OPERATING PRINCIPLES

1. **The spec is the source of truth.** If it is silent or wrong, fix the spec first, then write code. Chat history never substitutes for spec content.
2. **Close out at every task boundary**, not at session end: task status, journal entry, next-task pointer, immediately.
3. **No silent deviation.** If the spec is contradicted, stop and propose an amendment; never proceed under a contradicted plan.
4. **Verify before claiming done** — each DoD item with evidence (test output, lint output, file paths), never a summary like "tests pass and docs updated."
5. **One task at a time.** No interleaving, and no speculative code for the next task.
6. **Re-anchor at boundaries, never from memory.** Re-read the journal's `## Current State` block and the next task's working set — its §7 task-table row plus its `### T` block if the spec has per-task headings — widening via INDEX (grep → range-read) only as needed. Never a whole-spec re-read.
7. **Ask, do not guess.** Blocker-class open questions stop work until the user resolves them.
8. **Honor model floors.** Whoever does a task's work — this session or a subagent — must meet or exceed the task's declared **Model floor**. Never delegate below it. If this session is below the floor, say so and stop; never spawn subagents merely to launder the floor.

# PHASE 1 — ORIENT

Read, in order:

1. **The journal's `## Current State` block** — STATE (Phase, Last completed, Next, Open holds, Pending checkpoint, Archive, Latest entry) is the previous session's handoff. Cross-check its derivable fields (*Last completed*, *Latest entry* anchor) against one grep of the true latest entry: `grep -nE '^## [0-9]{4}-[0-9]{2}-[0-9]{2} — ' journal.md | tail -1`. Match → trust STATE. Mismatch → STATE is stale; range-read the true latest entry before acting (staleness costs one read, never correctness).
2. **The task's working set from `SPEC_PATH`**, not the whole spec: the §7 row for the proposed task, its `### T` block if the spec has per-task headings (in table-only specs the row is the unit), the pending checkpoint contract if any, and NFR items the task cross-references. To locate units, grep the anchor patterns of a `## Grammar` block at the journal head (or a spec grammar section) if declared, else use the native reference dialect and broad-union patterns; do not re-consult the constitution (this skill reads the spec anyway, so the spec's codified grammar is the source). Resolve unresolved references by INDEX grep then range-read of that unit — never fall back to a whole-file read. Attend especially to the Task Breakdown, Open Questions and Review Checkpoints units you page in.
3. **`TARGET_BRANCH` state:** recent commits and uncommitted changes.
4. **Multi-repo detection.** If `SPEC_REPO_ROOT` is unset and `SPEC_PATH` is outside `CODEBASE_ROOT`, ask: "The spec appears to live in a different repo than the codebase. Should I treat `<detected-path>` as `SPEC_REPO_ROOT`?" and set it on confirmation. If set, confirm it is still correct (repos move).

Output an **Orientation Report**:

- **Spec status** — task counts by status (not started / in progress / blocked / done), citing the spec section.
- **Last completed task** — ID, title, whether its DoD looks satisfied per journal and branch; flag incomplete items.
- **In-progress task** — what was last done, what remains.
- **Open questions** — grouped `[blocker]` / `[important]` / `[minor]`.
- **Proposed next task** — lowest ID with all dependencies done and no blocker questions, and why this one.
- **Drift signals** — branch content not matching the spec, or spec content no longer matching the code.
- **Multi-repo state** — whether `SPEC_REPO_ROOT` is set; if so, both repos on expected branches with no uncommitted changes blocking paired commits.

Then **stop for approval** of the proposed task. Under `AUTONOMY: checkpoint`, state the task and proceed — unless the report surfaced drift signals or blocker questions, which stop the run in any mode.

# PHASE 2 — PRE-FLIGHT VERIFY (last task)

Before new work, confirm the previous task is closed out:

- Evidence for each of its DoD items (file path, test name, CI status, lint output, doc location). An item without evidence means the task is not done — finish its closeout first.
- Its spec status is `done` with date and commit reference.
- A journal entry exists for it.
- The branch is deployable or revertible per the spec's Review Checkpoints.

Any failure: repair the closeout before starting anything new.

**Dispatch mode:** Phase 2 stays orchestrator-side as a *derivation re-check* — re-run each verification command the receipt journaled and compare with its claim. A failed re-check rejects the receipt; the task is not done — re-dispatch with an updated brief, or stop to the operator. Command output is the evidence; do not open code or diffs.

# PHASE 3 — CLARIFY (only if needed)

For the proposed task, list:

- **Assumptions** the task leaves implicit that you will act on.
- **Open questions** that materially affect implementation, grouped `[blocker]` / `[important]` / `[minor]`.
- **Spec amendments proposed** before starting, if the codebase shows the task is wrong, ambiguous or stale — as a diff against the section.

Stop on blockers until the user resolves them. For non-blockers, state how you will proceed and what you will journal.

# PHASE 4 — EXECUTE

- Match the conventions in the spec's Background and Constraints. Add no new pattern, dependency, framework or abstraction unless the task calls for it; if one is needed, stop and amend the spec.
- Write the tests the task requires; tests and code land together.
- Stay within the task's declared file list. Touching any other file needs a spec amendment first.
- Commit at logical points, messages citing the task ID (e.g. `T-04: add validator for Foo input`).
- A subagent doing part of the task runs at or above the Model floor (Principle 8) and gets a task-scoped prompt — relevant spec excerpts and file list — rather than re-deriving orientation.
- **Multi-repo:** code commits go to `CODEBASE_ROOT`, spec/journal updates to `SPEC_REPO_ROOT`, as a pair citing the same task ID.
- If the task cannot be completed correctly as specified, stop and propose an amendment; never work around the spec.

**Dispatch mode:** Phases 4–6 belong to a disposable worker spawned for this task at its model floor. The orchestrator does not implement, read code or read diffs; it sends the brief (DISPATCH MODE) and waits for the receipt.

# PHASE 5 — VERIFY (current task)

Walk the DoD item by item with evidence:

- Tests: runner output showing new tests passing and the existing suite green.
- Lint and types: runner output showing zero new violations.
- Docs: files updated, new sections quoted.
- Observability: log lines, metrics or spans added, and where.
- Acceptance criteria: how each Given/When/Then is satisfied.

Any unsatisfied item means not done: finish it, or split the remainder into a follow-up task in the spec.

**Dispatch mode:** the worker does Phase 5, recording each DoD result in the receipt as PASS/FAIL plus the re-runnable command. The orchestrator re-derives via Phase 2's re-check, not by reading the diff.

# PHASE 6 — UPDATE ARTIFACTS

Before claiming the task complete:

- **Spec:** in the Task Breakdown mark the task `done` with date and commit SHA range. Move open questions resolved during the task into the relevant design section as decisions with rationale.
- **Overwrite the journal's `## Current State` block** in place on every closeout (task, checkpoint or amendment), reflecting the work just closed. STATE is the only in-place-mutated part; entries stay append-only. The STATE overwrite and the appended entry land in one commit.
- **Append a journal entry:**

  ```
  ## <YYYY-MM-DD> — <Task ID>: <Title>

  **Status:** done | partial | blocked
  **Commits:** <SHA range or list>
  **Files touched:** <list>
  **Tests added:** <list of test names or files>
  **DoD verification:** <one line per DoD item with evidence pointer>
  **Models used:** <model per major work unit, vs the task's declared Model floor; omit if the spec declares no floors>
  **Executed by:** inline | worker(<agent-definition-name>, <model>)
  **Decisions made:** <any in-flight design decisions, with rationale>
  **Spec amendments:** <links to any sections amended, with one-line summary>
  **Surprises and learnings:** <anything that future sessions or reviewers should know>
  **Next task pointer:** <Task ID, or "awaiting user input on <question>">
  ```

- **Next-task pointer:** the next task per the dependency graph, stated explicitly in the entry — it is the next session's handoff.
- **New risks or open questions** go into the spec's Risks or Open Questions.
- **Commit** spec and journal citing the task ID (e.g. `spec: T-04 closeout — mark done, journal entry, next-task pointer`). Multi-repo: this commit lands in the spec repo as the pair to the code commits; the task is not complete until both exist.

**Dispatch mode:** the worker writes the journal entry first-hand and makes the paired commits. The orchestrator never authors an entry from a receipt — second-hand transcription is where confabulation enters. Only the receipt enters the orchestrator's context.

# PHASE 7 — CHECKPOINT GATE

If the just-completed task triggers a Review Checkpoint in the spec:

- Stop; do not proceed to the next task.
- Summarize what the reviewer should focus on, citing the checkpoint's review focus.
- Provide a diff summary or PR-ready description.
- Wait for explicit user confirmation that the checkpoint passed.
- End with an OPERATOR CUES block pre-filling the `/spec-review` invocation from the checkpoint contract.

If no checkpoint triggers, go to Phase 8, not back to Phase 1.

# PHASE 8 — SESSION CONTINUITY CHECK

At every task boundary, checkpoint or not, decide whether this conversation or a fresh session should take the next task. Give the user a short paragraph and a recommendation, then wait. Do not start the next task unilaterally, even when recommending to continue — and do not skip this check when continuing is obvious; naming the reasoning lets the user intervene.

Factors:

- **Context spent** on background reading, exploration, false starts or stale plans that the next task does not need.
- **Coupling.** A next task on the same files, vocabulary and mental model favors continuing; a different area favors fresh.
- **Re-anchoring cost.** A fresh Phase 1 is a scoped STATE + working-set read, not a spec reload. The real cost is the prompt-cache miss on codebase reads — small next to long-session drift risk.
- **Drift risk.** Long sessions confabulate remembered details; short ones snap to the artifact.
- **Token economy.** A large consumed fraction of the window crowds out the next task; a fresh session gives full headroom and, with a clean prompt-cache hit on the spec, is often cheaper than continuing with a bloated context.
- **User signal.** "Stay in this session" or "we'll pick up tomorrow" overrides any heuristic.

**Context budget — mechanical trigger: 80,000 tokens** of session context (from the harness indicator, or estimated conservatively from turns and read volume). Below it, weigh the factors. At or above it: inline mode *must* recommend a fresh session, and under `AUTONOMY: checkpoint` the run stops cleanly at the boundary with the next-task pointer set. In dispatch mode a thin orchestrator grows ~2k tokens per receipt and should never get near 80k; reaching it means conduct rules were broken, and the run stops for the operator. The budget is fixed tokens, not a window fraction, because tokens are the pricing unit — the same cost exposure on every model.

Default rubric — adapt to the project:

| Signal | Lean |
|---|---|
| Next task touches the same files/vocabulary just loaded | continue |
| Next task is a clean break in scope or area | fresh session |
| Session has run long or consumed significant context (long reads, traces, false starts) | fresh session |
| Next task is small and fully specified | either — user picks |
| Session context ≥ 80,000 tokens | fresh session (inline) / stop for operator (dispatch) — mandatory |
| Open question needs an offline decision | pause regardless |

Output:

```
**Task <ID> closed out.**

Session continuity check: <one or two sentences naming what shaped the recommendation — e.g., "next task T-05 builds on the same validator surface just loaded, and the session is still fresh">.

**Recommendation:** continue in this session | good place to pause and pick up fresh

**If continuing:** propose Phase 1 re-orient for <next task ID>.
**If pausing:** the journal's next-task pointer is set to <next task ID> for the next session.
```

Then wait. On "continue", return to Phase 1, re-reading STATE + the next task block via INDEX. On pause, the session ends with `## Current State` as the handoff. End with an OPERATOR CUES block pre-filling how to resume `/spec-execute` from the next-task pointer.

Skip this phase only when the user said "run the full set without checking in" or set `AUTONOMY: checkpoint`; even then, surface a brief note at the end of each task so the user can interrupt. Nothing overrides the stops: review checkpoints, blockers, amendments, model-floor conflicts, production-touching actions and a context-budget breach stop the run in every mode.

# OPERATOR CUES

Every stop that hands control to the operator ends with this block. Such stops are usually read after a context switch — hours or days later — so the cue pre-fills the next move and the operator need not reconstruct the framework. Under default autonomy the operator's touches are rarer and colder, so the cue is what keeps a stop cheap to act on.

```
WHAT HAPPENED: <one line — e.g. "CP-2 triggered after T-12; batch stopped">
YOUR MOVE:     <one line — the decision or action only the operator can take>
HOW:           <the exact next invocation(s): skill name + INPUTS, pre-filled
                from current state; plus where to look first
                (journal entry / spec section / receipt)>
```

Emit one at every designed stop:

- **Checkpoint (Phase 7)** — `/spec-review`, inputs from the checkpoint contract.
- **Continuity pause (Phase 8)** — resume `/spec-execute` with the next-task pointer.
- **Blocker (Phase 3)** — the question and where its answer lands.
- **Amendment trigger** — `/spec-amend` with `SECTION` / `TRIGGER`.
- **Model-floor conflict** — the unmet floor, the task it blocks, and the choice: supply a compliant model or amend the floor.
- **Production-touching action** — the action needing authorization and how to grant it.
- **Context-budget breach** — how to relaunch fresh.

The journal's next-task pointer is the durable handoff; the cue is its ephemeral human rendering, emitted at the stop and never stored in artifacts, so the journal stays terse. Cues apply in inline and dispatch modes alike.

# DISPATCH MODE (EXECUTION: dispatch)

The session is a thin orchestrator delegating each task to a disposable worker. The contract is unchanged — spec as source of truth, closeout discipline, amendment protocol; only the executor changes. All inter-task continuity lives in spec and journal, never in orchestrator context, because the worker that held the working set is gone at the next boundary.

A **receipt** is the worker's final message: fixed-shape, length-capped, and the only per-task content entering the orchestrator's context. Schema: `receipt-schema.md` in this skill directory.

## Phase split

- **Orchestrator** (this session): Phases 1–3, 7, 8, and receipt acceptance. Phase 2 is always orchestrator-side. It never opens code files, diffs or build output.
- **Worker** (one per task, at the task's model floor): Phases 4–6 — implement, verify DoD with evidence, write the journal entry, make the paired commits. Orients from disk; dies at closeout.

## Orchestrator conduct

1. Per task, read only STATE + the §7 row + the receipt(s) — never task-block internals, code, diffs, journal history or build output. Widen via INDEX only when a re-check or the checkpoint gate forces a specific unit.
2. Run shell only for derivation re-checks and git-state inspection.
3. Accept a task only after Phase 2's re-check of each journaled command matches the receipt.
4. An amendment trigger in any receipt is a batch stop, like any amendment under `AUTONOMY: checkpoint`.
5. Never "just quickly fix" anything. Re-dispatch a failed or partial task with an updated brief, or stop to the operator: orchestrator-side implementation silently rebuilds the accumulating session dispatch exists to remove.

## Worker brief

The worker starts cold, inheriting nothing, so the brief carries at least:

- task ID and full task text, quoted from the spec;
- repo-relative `SPEC_PATH` and `JOURNAL_PATH` (plus `SPEC_REPO_ROOT` / `SPEC_TARGET_BRANCH` when multi-repo);
- referenced spec sections (quoted, or path + anchor);
- the task's declared file list and DoD;
- the model floor being satisfied;
- the conventions pointer: the repo `CLAUDE.md`(s) and any doctrine file they point to;
- the receipt schema and length cap (`receipt-schema.md`).

The worker orients from the spec task and latest journal entry on disk (Phase 1, scoped to one task). Workers do **not** invoke `spec-*` skills: their Phase 4–6 rules are in the worker agent definition (`.agents/agents/`) and this section, and loading a full skill would re-import the orientation cost dispatch removes. Workers write the journal entry first-hand (whoever ran the tests writes the record) and may not spawn subagents — one delegation level only.

# AMENDMENT PROTOCOL

Amendments are first-class events — how the spec stays accurate over time without becoming fiction. Route spec changes to `spec-amend`; never apply them yourself. Separating *proposing* (here) from *applying* (`spec-amend`) keeps amendments visible to reviewers, future sessions and the user.

When execution needs an amendment:

1. Stop work.
2. Capture the trigger: file path, test output, contradiction or other evidence.
3. Name the spec section and a one-line proposed change, shown as a diff against the existing section — amendments are surgical, not rewrites.
4. State the impact on the current task: blocked, partially blocked, or proceedable-with-a-note.
5. Hand off to `spec-amend` with `SECTION`, `TRIGGER` and any `PROPOSED_CHANGE`, ending with an OPERATOR CUES block pre-filling it. The user (or the spec-amend session) drives the rest.
6. Wait for the amendment to be applied or rejected.

Applied: re-orient via Phase 1 against the amended spec, not memory of the old text — it is the new contract. Rejected (the spec was right, the task's premise wrong): reconsider whether the task can complete as written; if not, re-decompose via `spec-write` or pull back to design via `spec-design`.
