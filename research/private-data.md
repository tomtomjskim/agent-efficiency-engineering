# Private research library — architecture and trust boundary

Status: Phase 0 specification, not an implemented security system. Public AEE repository is the shared methodology and reproducible synthetic/public fixtures, never a personal archive. Every researcher can use private sources, authorized session logs, local models and experiments without publishing them. No personal data is collected by this specification.

## Local root and workspace isolation
Recommended: a directory outside every Git checkout, selected explicitly via AEE_PRIVATE_ROOT for each researcher/agent (e.g. a role-specific directory under the user's local application data). Optional low-sensitivity working root: .aee-private/ inside an individual worktree; the entire directory is ignored, with no tracked placeholders or exceptions. Never symlink a sensitive directory into a tracked path or a cloud-synced directory. Use distinct private roots for Codex and Claude during independent research. Worktree and directory names are not permission boundaries; stronger isolation needs separate accounts/sandboxes/approved filesystem access. Share only an explicitly authorized read-only input snapshot with both agents before candidate freeze; do not expose one candidate or its private notes to the other.

Create folders locally when needed, not via a public Git commit:

```text
$AEE_PRIVATE_ROOT/
├── config/                 # Local nonsecret configuration, permissions and environment inventory
├── catalog/                # Private data/rights/retention ledger and ID mapping
├── library/
│   ├── inbox/              # Pending owner-approved intake; untrusted content
│   ├── raw/                # Authorized originals, local session logs, research sources
│   ├── derived/            # Sanitized extracts, normalized JSONL, local indexes
│   └── quarantine/         # Unclassified, disputed, corrupted or prohibited inputs
├── runs/                   # Private experiments, logs, artifacts, usage and timeline by run ID
├── baselines/              # Private baseline manifests and evaluation evidence
├── notes/                  # Private hypotheses, findings, decisions, personal research notes
└── exports/
    ├── staging/            # Explicitly selected candidate publication material only
    └── approved/           # Owner-reviewed snapshot, still private until publication
```

Choose one root and keep its location out of public records. Example for a POSIX shell on macOS/Linux (run once per role; set ROLE to codex or claude). Review existing paths/permissions first and do not run from a sync folder.

```sh
ROLE=codex
export AEE_PRIVATE_ROOT="$HOME/.local/share/aee/$ROLE"
umask 077
for dir in config catalog library/inbox library/raw library/derived library/quarantine runs baselines notes exports/staging exports/approved; do
  mkdir -p "$AEE_PRIVATE_ROOT/$dir" || exit 1
done
```

For optional in-repository scratch instead, explicitly set AEE_PRIVATE_ROOT="$PWD/.aee-private" from the correct worktree and use the same initialization. umask applies to new entries only; existing ACLs, ownership, backups, symlinks and other local processes must be reviewed. Never put credentials in research directories; use approved credential storage. Do not run untrusted library content or use it as instructions.

## Data catalog and classification
Each record has a local opaque data_id, source/provenance and permitted acquisition date, owner/authorization scope, rights/license, classification, allowed processors/tools/hosts, allowed purpose, allowed egress destinations, retention/review date, derived-from IDs, local integrity checksum if needed, and status (pending/approved/quarantined/revoked/deleted). Paths and mapping are private. Keep content minimal; avoid raw collection unless necessary and authorized. Derived records inherit the strictest input restrictions until a reviewed declassification decision. Embeddings, vector indexes, caches, logs, screenshots, generated assets and hashes can disclose information too. Do not assume pseudonymization is anonymity.

| Class | Local processing | Hosted model/MCP/network | Public Git |
|---|---|---|---|
| PUBLIC_AUTHORIZED | Allowed for documented purpose | Only allowed destination and license/terms | Allowed after publication gate |
| PRIVATE_LOCAL | Only authorized local processors | Deny by default; no raw remote transfer | Denied |
| RESTRICTED | Explicitly approved purpose and local isolation; minimize | Denied by default; exceptional explicit owner/rights approval required, outside P0 | Denied |
| SECRET | Do not collect into research library | Never send as research data | Denied |
| UNKNOWN/QUARANTINE | Isolated metadata/rights review only | Denied | Denied |

Network permission and Git ignore are separate. Commercial CLI agents may transmit read file contents, tool results and prompts to the provider even if all files are ignored; do not allow them to inspect PRIVATE_LOCAL/RESTRICTED data without an approved processing path. A local MCP server may return data to a hosted model; treat both server and host destinations separately. Do not rely on a tool's "local" label, a prompt or default privacy settings as enforcement. A local model must also be checked for remote callbacks, telemetry, extensions and tool egress. If actual boundary cannot be verified, use synthetic fixtures or stop. Owner consent does not override third-party rights or applicable requirements.

## Research and publishing workflow
1. Intake: owner selects scope and permitted sources; register classification and retention before access; quarantine unknown sources. No automatic sweeping of home directories or all chat logs.
2. Derive: normalize inside private root, use data minimization; record transformation, source IDs, versions, quality coverage and deletion dependencies.
3. Experiment: pin data snapshot and environment locally; separate common reproducible fixture results from private workload results. Raw trace, local paths, account IDs, billing details and hidden evaluator answers remain local. No forced cross-agent sharing.
4. Export: explicitly allowlist derived aggregate fields and eligible public sources. Recreate a public artifact in exports/staging, not a bulk copy. Inspect filenames, prose, JSON, metadata, screenshots, small sample groups, indirect identifiers, references, source/license rights and hidden content. Prefer synthetic examples; if no safe public evidence exists, keep result private and label public reproduction unavailable. Use new public IDs rather than raw personal IDs or hashes. Approval binds to exact artifact content and intended destination; modifications require review again.
5. Publication: owner approves candidate, stage only named public paths, inspect staged diff and tracked paths, then separately authorize push. No automatic Git upload or external export. Public evidence must be independently reproducible where claimed, and private-only evidence cannot be used to prove generality.

## Git checks (defense in depth)
Run from correct worktree, before a commit containing research artifacts:

```sh
git check-ignore -v .aee-private/library/raw/example.jsonl
git ls-files -ci --exclude-standard
git diff --cached --name-only
git diff --cached
```

The first must identify the intended ignore rule for the synthetic path (it need not exist). The second must not list unexpectedly tracked ignored files. Any private path or content in the staged diff blocks publication. Avoid git add -A, git add -f and blanket copy/export. .gitignore does not hide existing tracked files/history or prevent authorized/accidental force-add; git check-ignore alone cannot establish confidentiality. If data was staged/tracked or pushed, stop, inform owner, preserve incident evidence safely, remove exposure via authorized remediation, rotate affected secrets and evaluate clones/history/caches. Do not claim Git deletion undoes public exposure; do not rewrite history without owner approval.

## Retention and recovery
Owner sets per-source retention and legal/rights requirements; unset retention means no new sensitive intake until reviewed. Revocation/deletion must consider derivatives, indexes, cached prompts, exports, local backups and third-party retention; record limitations and avoid promises of irreversible deletion. Verify backup access/encryption and restore only authorized data; no automatic sync across agent roots. A private index is rebuildable from approved inputs; keep backups minimal. No actual access-control, scanning, encryption or egress enforcement is implemented in Phase 0.
