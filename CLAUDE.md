@AGENTS.md

## PR review gate (Tier R)

Adopted 2026-11-19 under the Claude workspace decision D-009. The full rule, tiers and checklist are in `C:\Users\grego\OneDrive\Desktop\Claude\workspace-reviews\CODEX-PR-REVIEW-GATE.md`.

Before merging a pull request in Tier R (money or ledger logic, authentication, secrets or permissions, database migrations, deploy or scheduled-write configuration, messages sent to anyone, safety guards and hooks), get an independent Codex review with `/codex-review`, using the diff and the checklist in that document. Fix blockers before merge, or merge only with Greg's written waiver recorded in the pull request. Tiers S (feature and bug work) and N (docs, copy, styling, test-only, lockfile-only) skip Codex.

Codex is read-only and never merges. Tests and a runtime check come first; the review supplements them. If the Codex call fails, record the error and wait. Do not route around it.
