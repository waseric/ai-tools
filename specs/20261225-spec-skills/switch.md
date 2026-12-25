# What changes at the switch

Nothing here is done yet. All of it happens together, on the maintainer's go. Line numbers are as of commit `6dde423`. Links
inside proposed wording are written for the file they will go in.

## Skills

| What | Change |
| --- | --- |
| `.agents/skills/spec-write`, `spec-execute`, `spec-review` | Replace each `SKILL.md` with its draft, and set `lastUpdated` |
| `.agents/skills/spec-design`, `spec-amend` | Delete |
| Deployed copies in `~/.claude/skills/` | The same, in the same closeout. `diff -r` between the two shows nothing |
| `drafts/` here | Delete. The masters are then the only copy. In [architecture.md](architecture.md), replace the sentence about drafts and set the status to `Approved` |

## The finding skills

`spec-amend` stops being a route. An amendment is `spec-write` with an existing spec as its target.

| File | Now | Proposed |
| --- | --- | --- |
| `finding-intake/SKILL.md:4`, `finding-triage/SKILL.md:4` | `spec-amend` / `spec-write` | `spec-write` |
| `finding-triage/SKILL.md:11` | extends `/spec-amend` and `/spec-write` to accept | extends `/spec-write` to accept |
| `finding-triage/SKILL.md:35` | `<spec-amend \| spec-write \| defer \| close>` | `<spec-write \| defer \| close>` |
| `finding-triage/SKILL.md:37` | when ROUTE_DECISION is spec-amend or spec-write | when ROUTE_DECISION is spec-write: the spec to change, or the folder for a new one |
| `finding-triage/SKILL.md:132`, `:133` | spec-amend/spec-write; spec-amend, spec-write or defer | spec-write; spec-write or defer |
| `_template/finding.md:72`, `:75` and `_template/journal.md:76`, in both skills and in `specs/findings/` (three identical copies) | `spec-amend \| spec-write`; `spec-amend` or `spec-write` | `spec-write` |
| `specs/findings/README.md:50`, `:74`, `:136`, `:139` | four routes, with `spec-amend` | three routes. Add: "Older findings may say `spec-amend`. That is now `spec-write` on the existing spec." |
| `specs/findings/README.md:154` | may produce two `spec-amend` routes | may produce two `spec-write` routes |

Existing findings stay as they are.

## `project-constitution`

Names only. The rest of that skill waits.

| Line | Proposed |
| --- | --- |
| 4 | Pairs with `spec-write` (downstream, references the constitution) |
| 132 | Delete the optional Grammar item. New specs don't use it |
| 202, 203 | One item: "**Downstream (`spec-write`).** Specs use the constitution for scope, vocabulary, constraints and the stack." |
| 204 | go through `spec-write` for visibility |

## `CLAUDE.md`

- **Line 11, governing specs:** "The three `spec-*` skills share one governing spec,
  [specs/20261225-spec-skills/](specs/20261225-spec-skills/architecture.md). Each other skill has its own at
  `specs/YYYYMMDD-<name>-skill/`."
- **Skill-change workflow:** "Skills are spec-governed. A change to what a skill produces, or to a form others depend
  on, changes its governing spec too, through `spec-write`, in the same commit. Changing only the skill is silent
  deviation. Typo and formatting fixes land directly."
- **Design bar:** "Keep a rule only if it says what to produce, in what form or what counts as done, or prevents a
  failure that has happened. Shorter is better only while a competent session can still do the job from it." Then keep
  the last sentence of the section, on consuming repos.

## Other files

| File | Proposed |
| --- | --- |
| `README.md:22-34` | `project-constitution → spec-write → spec-review → spec-execute → spec-review`, and three bullets: **`spec-write`** writes or changes a spec, including architecture; **`spec-execute`** builds it in small, checked steps and corrects the spec at close; **`spec-review`** gives a verdict before building or on finished work |
| `README.md`, "The repo eats its own cooking" | "Changes to the methodology follow the methodology: spec, review, build, review." |
| `specs/tech-stack.md:29` | Drop `spec-design` and `spec-amend` from the list, and "via `spec-write`" in place of the link to `spec-amend` |
| `specs/tech-stack.md`, `## Grammar` | Replace the section with: "The heading forms for specs and journals are in [the spec skills](20261225-spec-skills/architecture.md#what-they-share)." |
| `specs/roadmap.md:14-18` | One line each for `spec-write` (features, architecture and changes), `spec-execute` and `spec-review`; and "All skills operational" in place of "All six skills operational" |
| `docs/` | No change. It is input material and history |

## Older governing specs

Each gets one status line, and nothing else changes:

- `specs/20260518-spec-{write,design,amend,execute,review}-skill/architecture.md`:
  `> Status: Superseded by [the spec skills](../20261225-spec-skills/architecture.md)`
- `specs/20260707-context-working-set/architecture.md` and `specs/20260707-cwsp-skill-integration/feature.md`: the same
  line, with "Existing state and Grammar blocks stay readable."

Findings `20260517-spec-write-leaves-specs-uncommitted` and `20260817-review-verifies-by-inspection-not-refutation` are
routed to this spec.

## Check

```bash
grep -rnE 'spec-(design|amend)' README.md CLAUDE.md .agents specs/tech-stack.md specs/roadmap.md specs/findings/README.md specs/findings/_template
for s in .agents/skills/*/; do diff -r "$s" ~/.claude/skills/"$(basename "$s")"; done
ls -d ~/.claude/skills/spec-design ~/.claude/skills/spec-amend
```

Expect: only the lines in `spec-write`, `spec-execute` and `specs/findings/README.md` that explain the old names;
nothing; two "No such file" errors.
