# Decisions carry a block and are maintained by three passes

**Summary:** every decision opens with Summary/Binds/Recheck, a generated index lists them, and recheck, consolidate and enforce passes keep them true
**Binds:** skills/maintaining-decisions/SKILL.md, skills/managing-plans-lifecycle/SKILL.md

## Context

The lifecycle skill said how a decision is born and nothing after. In the largest adopting
repo (60 decisions, ~45,000 words) no agent read the folder whole, 40 *Revisit when* triggers
went unwatched, and rules paid for in production stayed prose. A pilot there (2026-12-13)
added the block and audited every decision: about 10 contradicted the code, ~15 had stale
facts, 4 groups repeated each other, 5 triggers had fired, and ~35 rules had no check.

## Decision

A second skill, `maintaining-decisions`, rather than more text in the lifecycle skill: the
passes are triggered by a schedule or a review, not by a plan moving. The block mirrors the
plan block. The index is generated and validated (a `Binds` glob must match a file).

## Rejected alternatives

- **A `Recheck` date as the only trigger.** 0 of 60 triggers in the pilot could be settled by a
  date; most are events. The recheck pass reads the trigger text.
- **Shipping the generator here.** This repo may hold no scripts (plugin directory rule); the
  skill states the generator's contract and adopters bring their own.
- **MADR fields.** Still open in the `templates-and-madr` idea.

## What this binds

The lifecycle skill's retire step writes the block. Any tool reading decisions reads the block
from the preamble only.

## Revisit when

An adopter's index outgrows one screen too (then group rows by `Category` or folder).
