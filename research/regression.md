# Regression evaluation and immutable baselines

Status: P0 specification, no baseline measurements yet.

## Baseline contract
An approved baseline is immutable by ID and evidence references. Record scope, fixture/data version and split, requirement/evaluator/rubric versions, model/harness/prompt/effort, skill/tool/MCP/library/schema versions, hardware/runtime, cache state, budget, permission/data boundary, sampling/measurement definitions and coverage, run IDs, accepted/attempted counts, all outcomes, uncertainty, date and owner approval. Unknown versions explicit. Private data fingerprint/mapping stays private; public evidence uses safe IDs and public fixtures. Never replace the baseline merely because a later run is cheaper. Revalidation creates a new version or confirms scope; preserve prior outcomes.

Compare only compatible task strata and environment conditions. If changed model/hardware/evaluator is the object of study, register that factor and rerun control under matched relevant conditions; otherwise mark incomparable/stale. Fixed seed where supported is not proof of deterministic provider behavior. Use paired outcomes and suitable uncertainty; pilot does not establish model ranking. No hidden-test selection leakage.

## Test selection
| Change class | Required evaluation proposal |
|---|---|
| Documentation/source metadata | Link/ID/schema/claim/version check; no blanket model runs |
| Prompt/skill/context | Affected tasks, exact constraints, held-out cases and injected regression |
| Model/harness/runtime | Usage adapter smoke test and relevant shared sentinel suite |
| MCP/tool/schema/permission | Contract, authorization, state, timeout/idempotency and cross-tool dependencies |
| Orchestration/core policy | Stop/budget, integration, seeded critical defects, resource and independent review |
| Image/game/audio/video | Affected asset format and semantic checks plus integrated delivery acceptance |
| Unknown dependency/critical security or cross-cutting change | Broader/full required suite and owner review within authorized budget |

Use dependency map of policy -> capabilities/tools -> hypotheses -> manifests -> test cases -> baselines/decisions. Missing dependency knowledge -> conservative wider review or block, not falsely narrow scope. Always include registered safety/critical sentinels. Randomized or risk-based full audits calibrate selector misses; H31 compares selection to full suite. Costly tests cannot be omitted silently. No automatic paid runs.

## Dispositions
PASS = pre-registered hard gates satisfied and sufficient evidence of noninferiority/required resource improvement for scoped claim. FAIL = confirmed hard-gate violation or pre-registered unacceptable regression. INCONCLUSIVE = insufficient coverage/sample, missing measurements, incomparable baseline, uncertain effects or unresolved critical verification. NO_CHANGE = no material candidate change; skip redundant execution with reason. Quarantine on confirmed critical issue, or unknown critical safety coverage before applying candidate. Do not treat null as zero or test absence as pass. Report pass/fail counts with denominators, direction and uncertainty; do not hide retries/failures. Critical quality/rights/security regression blocks promotion even if tokens fall. Resource trade-offs use registered endpoint(s) and Pareto comparisons, not an arbitrary aggregate score.

## Recovery
Keep last applicable approved policy/config version; revert only that versioned change with owner authority and verify affected scope. If previous policy is stale or unsafe, suspend capability and reassess. Reverting Git/config does not undo external tool writes, billing, media dissemination or other irreversible effects. Use separate authorized incident recovery, backups/compensation and post-recovery evaluation. Retain all negative findings and link replacement decision.
