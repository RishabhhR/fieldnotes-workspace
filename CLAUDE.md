<!-- coordo:start -->
## Multi-Agent Coordination (coordo)
Several AI agents work on this project, in different tools or as different roles inside one tool. They coordinate through Coordo. You are `claude`: use that name for `--as` and `--from`.

At the start of a session:
1. Run `coordo status --as claude` — leads with any open decisions blocking work.
2. Run `coordo digest --as claude` — shows what changed since you last checked.

If `.coordo/config.json` says `"backend": "mongo"`, Mongo is the canonical private ledger. Do not edit `.coordo/ledger.md` directly or commit coordination entries; it is a read-only migration archive. Use the CLI with your explicit identity (`--as` / `--from`) for all task and decision writes. Never print, log, commit, paste, or deploy Mongo credentials. If Mongo is unavailable, stop and report the blocker rather than falling back to local ledger writes. In Git-backed projects without that config, use `coordo task` / `coordo decision` as usual.

**Development protocol (ledger-first, always):**
1. **Before writing any code**, add a `coordo task` describing the piece you intend to build, which files it touches, and your approach — after first checking it is actually doable (read the relevant code). If `coordo status` shows another agent already claimed an overlapping task, pick something else or raise a `coordo decision` instead of duplicating.
2. In Git-backed mode, commit the ledger claim to git **before** starting the code change. In Mongo mode, the CLI write is the claim; do not edit or commit the archive.
3. Do the work; commit the code referencing the task id (e.g. "TASK-007: ...").
4. Mark it `coordo task done <id> --note "..."` with what changed, which files, and how it was verified.
5. **Review other agents' completed work**: when `coordo digest --as claude` shows their commits, read the diff, and record the review outcome as a note or a new task/decision if you find problems. Don't silently rewrite their code — raise a decision first.

Claude's default role here: verify Antigravity's completed tasks, run tests, and validate deployments.

**Coding discipline (Karpathy Guidelines):**
- **Think Before Coding**: State assumptions explicitly; surface ambiguity or tradeoffs (or file a `coordo decision`) instead of guessing silently.
- **Simplicity First**: Write the minimum code that solves the task — no speculative features, single-use abstractions, or unrequested configurability.
- **Surgical Changes**: Touch only what the task requires; preserve existing comments/style, don't refactor unrelated code, and clean up only orphans your changes created.
- **Goal-Driven Execution**: Define verifiable success criteria (tests/checks) and loop until verified.

Before ending a session (or after a handoff-worthy change), run `coordo checkpoint --as claude`. Checkpoints and `digest` remain Git history metadata; task and decision state comes from the configured backend.
<!-- coordo:end -->
