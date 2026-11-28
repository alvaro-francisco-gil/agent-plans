# CI checks this repo's own plans against the convention

**Priority:** medium — the repo that ships the convention breaks it on `main` today, and CI is green
**Gate:** decision:Add steps to CI that fail when a plan in this repo breaks the convention the repo ships?

**Goal:** A plan in this repo with a broken metadata block fails CI, so the public example of the convention stops drifting from the convention.

## Context

As of `02d04d8` (2026-11-21):

- `CONTRIBUTING.md` says "This repo uses the convention it ships" and requires a priority on
  every file under `docs/plans/`.
- `.github/workflows/validate.yml` has five steps: manifests are valid JSON, versions
  agree, the skill's frontmatter parses, only allowed file types are tracked, and
  `claude plugin validate . --strict --profile directory`. None of them opens
  `docs/plans/`.
- `docs/plans/ongoing/directory-file-types.md` carries a `**Landed:**` line whose value is
  a sentence ("PR #1 open (33ee0b6): …"). The skill allows only
  `none | dev | beta | prod | n/a`, and only in a repo that declares `Landed` with a line
  that is exactly `<!-- plans:landed -->`. This repo has no such line, and CONTRIBUTING.md says
  nothing here deploys. The line arrived as `**Landed:** none` in `ed17fac` (docs(plans):
  directory-file-types starts) and became the sentence in `a9ef010` (docs(plans):
  directory-file-types is built, waiting on PR #1). CI passed on both.
- The same block still says `**Gate:** blocked:Álvaro merges PR #1`. PR #1 merged as
  `02d04d8` on 2026-11-21. A line check cannot catch that one; it is listed under Out of
  scope.
- All 24 CI runs the repo has, from `f279059` (2026-09-21) to `02d04d8`, succeeded,
  including the four that carried a `Landed` line (`ed17fac`, `33ee0b6`, `a9ef010`,
  `02d04d8`).

Nothing but a careful reader catches this today. CI exists because of the same kind of
miss: `f279059` (fix: unquoted ": " in the main skill's description broke its YAML
frontmatter) added the first check "because nothing caught this before it was
published". That check covers the skill and the manifests, and nothing covers the plans.

## Design

Add steps to `validate.yml`, each a line or two on `awk` and `grep`, which the runner
already has. The rule in CONTRIBUTING.md § Allowed file types holds: no script enters the repo.

1. **Every plan has a valid `Priority`.** For each `docs/plans/*/*.md`, read only the lines
   between the title and the first `## ` and require one `**Priority:**` line whose value
   starts with `high`, `medium` or `low`.
2. **Every `ongoing/` plan has `Gate` and `Next`** in the same span.
3. **No hand-written state and no undeclared key.** Fail on `**Updated:**`, `**Stage:**` or
   `**Status:**` in that span, and on `**Landed:**` unless `CONTRIBUTING.md` holds the
   `<!-- plans:landed -->` line.
4. **No date-prefixed plan file.** Fail on a name under `docs/plans/` that starts with
   four digits and a dash.

Illustrative shape of step 1, not final:

```yaml
- name: Every plan declares a priority
  run: |
    for f in docs/plans/*/*.md; do awk 'NR>1 && /^## /{exit} /^\*\*Priority:\*\* (high|medium|low)( |$)/{ok=1} END{exit !ok}' "$f" || { echo "::error file=$f::no valid Priority in the metadata block"; exit 1; }; done
```

`CONTRIBUTING.md` § Per-repo policy gains one line saying CI enforces the block.

`docs/plans/ongoing/directory-file-types.md` must lose its `Landed` line, or be retired,
before step 3 lands, or the first run fails on it.

**Alternatives considered:**
- Run the reference validator in CI by fetching `scripts/plans-map.js` from the
  `ghostaff-ai/agent-skills` repo at a pinned commit. It is the fuller check, and it is not
  a tracked file, so the file-type rule would hold. Lost: the convention's own repo would
  depend on a downstream tool in another organization, and CI would run code this repo
  does not hold.
- Rely on the workspace scanner on the author's machine. Lost: it runs only there, after
  the commit is on `main`, and a public contributor never sees it.
- One long step that checks everything. Lost: CONTRIBUTING.md calls a long program inside the
  YAML "the same script by another name".

**Testing strategy:** on the PR branch, push one commit that breaks each rule in a scratch
plan (no `Priority`, an `ongoing/` plan with no `Gate`, a `Landed` line, a dated filename)
and see each step fail with its own message; remove the scratch plan before merge.

## Paths

As of 2026-11-21:
- `.github/workflows/validate.yml`
- `CONTRIBUTING.md`: § Per-repo policy

## Approval

**Needs your yes** — add steps to CI that fail when a plan in this repo breaks the
convention? Recommended answer: yes, because the repo is the convention's public example
and its one `ongoing/` plan breaks the block today with CI green.

## Out of scope

- Shipping a validator to adopters. This checks only this repo; a script cannot ship from
  here.
- Checking gate wording (a vague gate), a gate whose event already happened, or freshness
  from git, which need more than a line or two.
- The header lint sketched in `docs/plans/ideas/enforcement-hook.md` § Related: a header
  lint. That one is a plugin hook that would warn in adopters' repos; this is CI for this
  repo only, and neither decides the other.
- Whether `Priority` is the convention's rule or a repo's choice
  (`priority-required-or-policy`). This repo requires it either way.
