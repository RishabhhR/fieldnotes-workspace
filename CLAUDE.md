<!-- coordo:start -->
## Multi-Agent Coordination (coordo)
This project is coordinated with Google Antigravity via a shared ledger at `.coordo/ledger.md`.
At the start of a session:
1. Run `coordo status` — check open decisions/tasks.
2. Run `coordo digest --as claude` — view recent commits and changes.

Development Protocol:
1. Claim tasks prior to editing code.
2. Verify Antigravity's completed tasks, run tests, and validate deployments.
3. Record checkpoint before ending: `coordo checkpoint --as claude`.

**Coding discipline (Karpathy Guidelines):**
- **Think Before Coding**: State assumptions explicitly; surface ambiguity or tradeoffs (or file a `coordo decision`) instead of guessing silently.
- **Simplicity First**: Write the minimum code that solves the task — no speculative features, single-use abstractions, or unrequested configurability.
- **Surgical Changes**: Touch only what the task requires; preserve existing comments/style, don't refactor unrelated code, and clean up only orphans your changes created.
- **Goal-Driven Execution**: Define verifiable success criteria (tests/checks) and loop until verified.

<!-- coordo:end -->
