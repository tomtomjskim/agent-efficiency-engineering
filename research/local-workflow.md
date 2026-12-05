# Local two-agent workflow

Clone once after owner accepts the planning baseline. Both worktrees are based on the same clean pinned main SHA. Git worktrees provide path isolation, not a security sandbox; restrict filesystem access and do not read other candidate work before both freezes. For stronger isolation, use separate clones with controlled permissions.

```bash
git clone https://github.com/tomtomjskim/agent-efficiency-engineering.git
cd agent-efficiency-engineering
git status --short
BASE=$(git rev-parse HEAD)
git worktree add -b research/codex ../aee-codex "$BASE"
git worktree add -b research/claude ../aee-claude "$BASE"
```

Use separate terminals. Start codex in ../aee-codex and claude in ../aee-claude. Verify CLI versions/help and read-only capability inventory first. Use normal approved permissions; do not enable full access or bypass confirmations. Do not use branch commands blindly if paths/branches already exist. Prompt: read prompts/round-001.md and use the correct ROLE. Commit local round files only; report SHA, source coverage, hypotheses and blockers. Owner records both candidate SHAs, then authorizes cross-review. Review peer via explicit immutable SHA (read-only), write separate findings on your own branch. One revision cycle by default; one additional only if new material evidence. Owner chooses merge or leaves disagreement unresolved. If requested later, rotate integrator (record keeper) without overriding evidence or reviewer. Do not launch third-party code or paid tests in P0.

Local environment inventory (do not publish sensitive contents): installed version and flags of Codex/Claude; available local models and runtime/version, context limit, hardware class and memory; tool/MCP server names and schemas without secrets/endpoints if private; skill path/metadata hash/version/license; library version and dependency lock; account/budget category without credentials. Note capabilities unavailable. Never read tokens/config secrets for inventory.

## Individual local research library and upgrade
Read private-data.md before accessing any personal data. Set AEE_PRIVATE_ROOT independently in each terminal/worktree using the local initialization guide (outside Git recommended). Do not commit the actual directory, paths, configuration or private catalog. Optional .aee-private/ is ignored. Distinct roots are organizational isolation only; use separate permission boundaries when needed. Shared research inputs must be explicit and approved, not an implicit home-directory scan.
If both agents have not started, fetch updated main and pin the same v0.3 commit. If either already started from v0.2, do not reset/rebase/peek at peer work automatically. Complete and record the frozen round under its original SHA, or owner deliberately restarts both under the same new SHA with old work preserved. Branch names/paths may already exist; check git status and worktree list before any changes. No forced push or destructive cleanup.
