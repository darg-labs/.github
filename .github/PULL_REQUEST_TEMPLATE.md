## What this changes

<!-- One or two sentences. Link the issue: "Fixes #N" or "Part of #N". -->

Fixes #

## Checklist

- [ ] **Tests.** I added or updated tests, and the repository's test commands pass locally. CI is green.
- [ ] **Receipts.** Every new or changed number is backed by a committed file (CSV, JSON or log under `results/` or `receipts/`), or a SHA256 and location for large artefacts. (N/A if this PR reports no numbers.)
- [ ] **CLAIMS row.** Each new or changed number has a row in `CLAIMS.md`: claim, evidence file, command, commit, hardware. (N/A if no numbers.)
- [ ] **Sealed seeds.** No sealed or held-out seed was used to build, tune, select or stop anything; sealed seeds were run only through the benchmark script.
- [ ] **Determinism.** If this changes a trajectory for a fixed seed and action sequence, the environment version is bumped and baselines are regenerated. (N/A otherwise.)
- [ ] **Docs.** README, `docs/` and "What doesn't work yet" are updated where behaviour, results or limits changed.
- [ ] **Small.** This PR makes one logical change.

## Notes for the reviewer

<!-- Anything that needs a careful look, known limits, hardware used, and whether AI tools helped write this PR. -->
