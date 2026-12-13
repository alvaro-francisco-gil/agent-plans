# Decisions get a lifecycle: indexed, rechecked, consolidated, enforced

**Priority:** high

**Goal:** `docs/decisions/` stops being a folder an agent reads only when it happens to open
the right file. Every decision carries a one-line summary and the paths it binds, a generated
index makes the whole folder readable in one screen, and the skill defines three maintenance
passes — recheck, consolidate, enforce — that any adopting repo can run, by hand or on a
schedule.

## Why

The skill says how a decision is *born* (extracted when a plan retires) and nothing about
what happens to it afterwards. Across one adopter's repos there are ~370 decision files;
the largest folder (60 files, ~45,000 words) is too long for an agent to read
whole, so agents re-argue settled questions or undo them without knowing. Two thirds of
that folder's files carry a `Revisit when` trigger that nothing ever checks, many of them
checkable (a data threshold, a monthly cost, an upstream feature shipping). Several
state rules that live only in prose although they cost production bugs.

## Design / approach

**1. A metadata block, like plans have** (decided in [one-metadata-block](../../decisions/one-metadata-block.md)
for plans; the same reasoning applies). Between the title and the first `## `:

```markdown
# Feed reads a per-user read model, not the source documents

**Summary:** each feed is one query on a per-user projection that only the backend writes
**Binds:** server/projections/**, shared/models/feed*
**Recheck:** 2027-06-01
```

- `Summary` — one line, the decision itself, not its topic. Required.
- `Binds` — globs of the code it constrains. Optional; what makes review and enforcement possible.
- `Recheck` — a date, only when `Revisit when` names something time can settle. Optional.
- `Superseded-by` — a slug, on a decision kept only for history. Optional; most superseded
  decisions are deleted instead.

The ADR-lite sections (Context / Decision / Rejected / What this binds / Revisit when) stay.

**2. A generated index.** `docs/decisions/_index.md` (or the repo's plans map, where one
exists): one row per decision, summary, binds, recheck. Generated, never hand-edited, same
rule as the plans map. The skill ships the generator's contract, not a script per stack.

**3. Three passes the skill defines**, each filing plans, never silently editing:
- **Recheck** — read every `Revisit when` and `Recheck`; for each trigger that has come true
  (or whose date passed), file an `ideas/` plan to reconsider it. Cheap; run often.
- **Consolidate** — find decisions that repeat each other, contradict each other, restate
  the code, or outgrew one decision per file; merge, split or delete them in one sweep
  commit. Token-heavy; run monthly.
- **Enforce** — for each `What this binds` rule with no test, lint or check behind it, file
  an `ideas/` plan for the check, ranked by what breaking it has already cost. A decision
  backed by a check can then shrink to its *why*.

## Depends on / relates to

- [templates-and-madr](templates-and-madr.md): the decision template carries this block.
- Pilot in the largest adopting repo first, then fold what
  worked back here and bump the plugin version.

## Pilot results (2026-12-13)

First run in the largest adopting repo, 60 decisions, one agent per 20 files writing the block
and auditing each decision in the same read:
- **Binds validation pays:** a generator that fails when a glob matches no tracked file kept
  every block honest on the first pass.
- **`--for <base>`** (decisions whose Binds match a diff) worked as a pre-push review input.
- **Recheck dates were rarely right:** 0 of 60 triggers could be settled by time. Most are
  events (an upstream ships, a threshold is crossed), so the recheck pass must read the
  trigger text, not only a date.
- **Consolidate found real rot:** about 10 decisions contradicted the code, ~15 had stale
  paths or facts, 4 merge groups, 5 triggers had already fired.
- **Enforce found ~35 prose-only rules**; one dependency deny-list closed five at once.

## Open questions

- `Binds` as globs or as prose paths? Globs let a reviewer match a diff mechanically.
- Do the passes live in `managing-plans-lifecycle` or a second skill (`maintaining-decisions`)?
  Leaning second skill: the lifecycle skill is already long, and the passes are triggered
  differently (by a schedule, not a plan move).
