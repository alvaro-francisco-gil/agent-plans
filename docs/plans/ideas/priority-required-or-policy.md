# Priority: required by the convention, or a per-repo choice

**Priority:** medium — the one file this repo ships gives agents two opposite instructions about the same field
**Gate:** decision:Is `Priority` required on every plan by the convention itself (yes), or does each adopting repo choose (no)?

**Goal:** The skill says one thing about `Priority`, so an agent in a stranger's repo stops having to guess whether a plan without it is a defect.

## Context

As of `02d04d8` (2026-11-21), `skills/managing-plans-lifecycle/SKILL.md` holds both readings:

- **Required.** The metadata table lists `Priority` as `required` in `ideas/`, `ready/` and
  `ongoing/`. "Creating a new plan" asks for "at least `**Priority:** low | medium | high`",
  and `ideas/` → `ready/` says "Set or re-check the mandatory **Priority** label."
- **A per-repo choice.** The Layering note at the top lists "whether the priority label is
  required" among the things that belong in the repo's own instructions. The last
  anti-pattern reads "Enforcing a convention the repo never adopted — the priority label
  being the usual case. Check the repo's instructions first."

The second reading is left over from v1. In `1ccff5d` (feat: the plans lifecycle
convention, packaged for Claude, Codex, Cursor and Gemini) the skill had a section
"Priority label (per-repo)" that said not to add the field where a repo had not declared
it. `8c323d8` (feat!: v2 — one metadata block (Priority/Gate/Next), state derived from
git) replaced that section with the table, and left the Layering note and the anti-pattern
as they were.

The same leftover is repeated outside the skill:

- `README.md` § Layering: "whether a priority label is required".
- `CONTRIBUTING.md` § Per-repo policy: "The skill defers these to the adopting repo", then
  "Priority label: required."

What already treats it as part of every plan: `docs/decisions/metadata-block-and-derived-state.md`
(the block is `Priority` / `Gate` / `Next`, and "Any tool that reads plans must read the
block from the preamble only"; it does not use the word "required"), and the first prompt
in README § Try it ("Creates
`docs/plans/ideas/api-rate-limiting.md` with a `Priority` line").

## Design

Recommended: **required by the convention.**

- `SKILL.md`, Layering note: drop "whether the priority label is required" from the list of
  repo-specific things.
- `SKILL.md`, last anti-pattern: keep the rule (don't enforce what a repo never adopted) and
  change its example to something that is still optional, such as `ongoing/soak/` or
  `Landed`.
- `README.md` § Layering: drop the same phrase.
- `CONTRIBUTING.md` § Per-repo policy: remove the "Priority label: required" bullet, since it is
  no longer an answer to a question the skill asks.
- The skill's text changes, so the version is bumped in the same commit in every manifest
  that carries one.

Nothing else in the skill moves: the table and the transitions already say "required",
and "Migrating from v1" already says "`Priority` stays".

**Alternatives considered:**
- Make it truly optional: the table says "required unless the repo's instructions opt out",
  and "mandatory" leaves the `ready/` step. Lost: the v2 decision record defines the block
  with `Priority` in it, and the failure it records is a header most plans did not carry
  (the v1 `## Status` section, found in 2 of 23 `ongoing/` plans in the largest adopter).
- Leave both. Lost: an agent that reads the anti-pattern last will skip the field in a repo
  that has no policy section, which is every repo on its first day.

**Testing strategy:** the CONTRIBUTING.md definition of verified: install the new version in a
clean repo with no policy section, ask for an idea to be written down, and see the file
carry a `Priority` line. Then promote a plan that lacks one to `ready/` and see the agent
set it, not skip it as "a convention the repo never adopted". (The skill's survey section
has no step that calls out a missing `Priority`; v1's did, and `8c323d8` removed it, so a
survey flagging it is not something this change produces.)

## Paths

As of 2026-11-21:
- `skills/managing-plans-lifecycle/SKILL.md`: the Layering note, the last anti-pattern
- `README.md`: § Layering
- `CONTRIBUTING.md`: § Per-repo policy
- `.claude-plugin/plugin.json`, `.codex-plugin/plugin.json`, `.cursor-plugin/plugin.json`,
  `gemini-extension.json`: the version

## Approval

**Needs your yes** — is `Priority` required on every plan by the convention itself?
Recommended answer: yes, because v2 already made it required in the table, in "Creating a
new plan" and in `ideas/` → `ready/`, and only two sentences from v1 in the skill (repeated
in the README and in this repo's `CONTRIBUTING.md`) still say otherwise.

## Out of scope

- Whether `Gate` and `Next` should be required earlier than `ongoing/`.
- Any other key in the block (`Landed`, `Due`).
- Checking plans in CI (`plans-self-check-in-ci`).
