# A changelog entry and a tag for every release

**Priority:** low — no adopter has asked; the cost so far is release notes living in three places
**Gate:** decision:Add a CHANGELOG.md with one entry per version, and tag each release?

**Goal:** Someone who receives a new version of the plugin can read in one place what changed and what to do about it, and a version number points at a commit.

## Context

As of `02d04d8` (2026-11-21):

- The repo has no git tags and no GitHub releases, local or on `origin`.
- Eight commits have changed `skills/`, from `1ccff5d` (1.0.0, 2026-09-21) to `d28d290`
  (3.0.0), and each carried its own version (1.0.0, 1.0.1, 1.0.4, 2.0.0, 2.0.1, 2.1.0,
  2.1.1, 3.0.0; 1.0.2 and 1.0.3 were bumps that left `skills/` alone, so ten versions
  in all). Two were breaking and came
  16 days apart: `8c323d8` (feat!: v2 — one metadata block (Priority/Gate/Next), state
  derived from git, 2026-09-30) and `d28d290` (feat!: one skill; the superpowers bridge
  becomes a general rule (3.0.0), 2026-10-16).
- What changed in each is told in three places, none of them complete: the commit
  subjects; two bullets ("v3 (3.0.0)", "v2 (2.0.0)") at the top of README § "Conventions
  worth knowing before you adopt it", mixed with rules that never change; and the
  "Migrating from v1" section inside the skill. 2.1.0 (`89af41f`: `ready/` records the
  decision, the detailed plan is written at start) changed what agents do and appears in
  neither README bullet.
- `docs/plans/ready/release-reaches-installed-users.md` lists "Release tags, a CHANGELOG or
  GitHub releases" under Out of scope, and under Alternatives considered says of tags and a
  changelog: "Worth doing later, as its own plan." This is that plan.
- Claude Code 2.1.317 has `claude plugin tag`: it creates an annotated `{name}--v{version}`
  tag at `HEAD` after checking that `plugin.json` and the enclosing marketplace entry
  agree and that the working tree is clean, and `--push` pushes it. `claude plugin tag --dry-run` in this repo today answers
  "would create tag plans-lifecycle--v3.0.0 at HEAD".

## Design

- **`CHANGELOG.md` (new)** at the repo root, newest first. One entry per version: the date,
  what an adopter will see agents do differently, and what to do in a repo that already
  has plans (for 2.0.0, a pointer to "Migrating from v1" in the skill). Backfilled from git
  for 2.0.0, 2.0.1, 2.1.0, 2.1.1 and 3.0.0; the 1.0.x versions get one line.
- **`CONTRIBUTING.md` § Releasing** gains two steps: the commit that bumps the version adds the
  changelog entry, and once it is the tip of `main` the release is tagged with
  `claude plugin tag --push` (it tags `HEAD`).
- **`README.md`**: the "v3" and "v2" bullets leave "Conventions worth knowing" and § Versioning
  links to the changelog. § Troubleshooting "An update didn't arrive" links to it too.
- Tags start with the next release. Past versions are not tagged.

`docs/plans/ready/release-reaches-installed-users.md` edits the same two sections
(`CONTRIBUTING.md` § Releasing, README § Versioning); it builds first.

**Alternatives considered:**
- GitHub Releases. Lost as the first step: it is one more manual step per release or a
  workflow to maintain, and the changelog file travels with the plugin while a release
  page does not.
- Keep the notes in the README. Lost: they already miss 2.1.0, and they sit among rules a
  new adopter must read while being of use only to an existing one.
- A CI step that fails when the version changes and `CHANGELOG.md` has no heading for it.
  Not lost, left for later: worth adding once the file exists.

**Testing strategy:** cut the next release by the new steps and check that
`git ls-remote --tags origin` shows the tag on the release commit and that the changelog's
top entry names the same version as the manifests.

## Paths

As of 2026-11-21:
- `CHANGELOG.md` (new)
- `CONTRIBUTING.md`: § Releasing
- `README.md`: § "Conventions worth knowing before you adopt it", § Versioning, § Troubleshooting

## Approval

**Needs your yes** — add a CHANGELOG.md with one entry per version, and tag each release?
Recommended answer: yes, because two breaking releases already went out with their notes
spread over the README, the skill and commit subjects, and it costs two lines per release.

## Out of scope

- Moving "Migrating from v1" out of the skill.
- Tagging past versions, GitHub Releases, and a CI check on the changelog.
- How an update reaches an installed copy (`ready/release-reaches-installed-users.md`).
