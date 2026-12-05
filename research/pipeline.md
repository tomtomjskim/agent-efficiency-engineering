# Continuous research and evaluation pipeline

Status: proposed v0.3; document/specification only. Research phases P0–P6 remain the roadmap; this is the recurring process within a phase, not a replacement roadmap or a new orchestration service.

Observe -> Diagnose -> Hypothesize -> Register -> Execute -> Evaluate -> Decide -> Apply/archive -> Observe (only on a justified trigger). Maintain separate research round, run and policy version IDs. Each iteration has owner-approved scope, input revision, expected outputs, data permissions, execution budget, time/call limit and stop criteria. A round never implies permission to run experiments.

| Gate | Input | Required output / exit condition |
|---|---|---|
| G0 Observe | Explicit task, allowed telemetry, known dependency/source changes | Deduplicated observation, origin/coverage, scope, no invented data |
| G1 Diagnose | Observation and available trace/evidence | Alternative causes, uncertainty, minimal test, impact set |
| G2 Register | Falsifiable question | Immutable manifest (baseline/candidate, fixtures, budgets, evaluator and stopping criteria); owner approval before runs |
| G3 Execute | Approved manifest and permitted inputs | Append-only events/usage, failures/retries, artifact IDs, environment manifest |
| G4 Evaluate | Comparable attempts and checks | Functional/resource/quality/security results, regression disposition, uncertainty, independent review when justified |
| G5 Decide | Evidence plus review/dissent | accept/reject/inconclusive/quarantine decision with owner, scope and baseline ID; no model self-promotion |
| G6 Apply/archive | Approved decision | Versioned policy change or no change; retain superseded/negative results, publish sanitized evidence only |
| G7 Watch | Active policy plus dependency/change trigger or bounded age | Mark impacted results stale, classify and enqueue a new proposal if warranted; no unapproved continuous execution |

Preflight: deterministic checks first. Stage transitions reference exact input/output artifact IDs and authorized decision record. No skipping critical verification. For simple changes, use narrow review; for core, external-state, security or uncertain changes, independent review + appropriate regression suite. Emergency mitigation stops/disables an unsafe path within approved authority; separate follow-up verification and recovery. Review and research themselves count against the resource budget. Separate observation from causal proof, authored hypothesis from measured result, and approval from automated tool exit code.

Trigger examples: confirmed regression; meaningful model/harness/tool/skill/fixture/evaluator/hardware change; source revision/retraction; user-approved new hypothesis; expired validation review interval; new evidence in unresolved item. Deduplicate by affected scope and change identity. Unknown dependency impact triggers wider assessment, not automatic mass experiments. No change/new evidence -> end cycle. No automatic paid execution, scheduled monitoring service, auto-push or self-modification. A future scheduler requires explicit owner approval, measurable net benefit and stop policy.

## Minimum records
- Round record: base SHA, objective, participants, isolated candidates, reviews, dissent, decision, next trigger.
- Run manifest: task/arm/fixture/prompt versions, model/harness/tool/skill/evaluator, permission boundary, private data snapshot ID if authorized, budgets and comparable conditions; version unknown explicitly marked.
- Observation/trace: see observability.md, timeline.md and local event schema. Keep raw events local.
- Evaluation: pinned baseline and candidate, result/denominator, coverage, uncertainty, resource and regression decisions; see regression.md.
- Decision: evidence, dependencies, approved scope, conditions, revision, owner, lifecycle state, follow-up and rollback target if applicable.
- Private source and export ledger: private-data.md.

## Research loop cost
AEE's own monitoring, logging, retries, test runs, storage, human review, analysis, source refresh and policy maintenance are measured against avoided work and defects over an explicit workload/horizon. Do not equate raw tokens across models or combine non-monetized resources into invented dollar savings. H36 measures the net result. If the minimum workflow is already adequate, no new agent/module/service.
