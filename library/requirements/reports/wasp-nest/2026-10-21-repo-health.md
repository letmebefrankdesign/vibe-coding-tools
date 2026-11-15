# Repo health (Ship Gate gate 3) - 2026-10-21 - feat/site-compliance-stinger

**Data collection mode:** 3, local clone only. `gh` is not installed on this machine, so branch protection, rulesets and repository settings could not be read; those dimensions are marked "not assessed", not passed.
**Scope:** pre-commit check for the site-compliance pair. Commit only; no push.

## Pre-commit checks

| Check | Result | Evidence |
|---|---|---|
| Not committing to the default branch | Pass | `git branch --show-current` = `feat/site-compliance-stinger` |
| Commit message convention | Pass (planned) | History uses `chore: ...`; this commit uses `feat(wasp-nest-core): ...` (Conventional Commits) |
| No secrets in the change | Pass | Security audit sweeps clean (`2026-10-21-security-audit.md`) |
| No raw research or reports in the commit | Pass (planned) | Files staged by explicit path; `references/research/raw/` and `library/` excluded (publication validator forbids raw research) |
| No large or binary files | Pass | Largest new file 12 KB (text) |
| `.gitignore` covers env files and dependencies | Pass | `.gitignore`: `.env`, `.env.*`, `node_modules/`, `dist/` |
| CI present | Pass | `.github/workflows/release.yml` (release and promotion); no PR validation workflow, recommend running `tools/validate_publication.py` in CI (hand off to ci-release-wasp-drone) |
| CODEOWNERS | Not present | No `CODEOWNERS` at root, `.github/` or `docs/`; recommend one naming the source-repo owner |
| Issue / PR templates | Not present | No `.github/ISSUE_TEMPLATE/` or PR template |
| Branch protection / rulesets | Not assessed | Requires `gh` or API access |

## Dimension scores (mode 3, assessable dimensions only)

| Dimension | Score | Note |
|---|---|---|
| Branch protection / rulesets | n/a | not assessed |
| Commit quality | 7/10 | Mostly `chore:` publishes; two non-conventional release subjects |
| CODEOWNERS | 0/10 | absent |
| CI workflow density | 4/10 | release only, no PR checks |
| Docs presence | 9/10 | README, LICENSE, THIRD-PARTY-NOTICES, learn/ |
| Repository settings | n/a | not assessed |
| Templates | 0/10 | absent |
| .gitignore | 8/10 | covers env, deps, build output |

None of the gaps above are introduced by this branch, and none block this commit. They are noted for the repo owner.

## Verdict

Cleared to commit on the feature branch. Push and PR remain a separate decision for Frank (and, for the published marketplace, Mario).
