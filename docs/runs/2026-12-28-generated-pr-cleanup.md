# Generated proposal review, December 28, 2026

## Summary

Issue #398 covers recurring agents proposing the same changes under new branch names. All 38 open proposals in the review came from Jules. The latest was October 13. The repository CI workflow verifies changes and contains no scheduled PR creator.

## Scope and decisions

Low-risk documentation and repository maintenance only. AGENTS.md now requires report-only recurring scans and a search for existing work before implementation. This is guidance for cooperating agents. No tenant behavior or automation permissions change.

Treat the following as useful future ideas. Retain proposals as closed PR references under the issues below. Do not merge generated variants as a batch.

- #395 covers preview isolation. Preserve sanitization and test link behavior and containment.
- #396 covers pin lookup, keyboard focus and disclosure controls. Check duplicate IDs, ordering, focus and associations in both states.
- #397 covers repeated workspace reads. Require access parity, isolation tests and review before changing authorization.
- Historical triage is in #314, #315 and #316. Generator journals, log files and unrelated lockfile churn are noise.

## Validation and recovery

Check the documentation diff with git diff --check and run npm run verify. See the linked PR for results. Browser testing does not apply to this documentation change.

Before retiring generated refs, verify a recovery bundle against the remote tips, link proposals to issues, and check for changed heads or active work. Retain divergent human work and dirty checkouts. Verify the remaining open PRs and branches after cleanup.
