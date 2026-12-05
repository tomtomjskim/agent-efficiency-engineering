# Methodology and experimental gates

## Two levels of research
Meta-level: Codex and Claude are equal independent researchers; neither gets permanent authority. Object-level: experimental roles are assigned and compared. A solver-reviewer arm is not a true manager-worker hierarchy; separate delegation experiments when needed. Both cross-provider directions are necessary but insufficient alone.

| Arm | Configuration |
|---|---|
| E01 | Codex alone |
| E02 | Claude alone |
| E03 | Claude author + independent Codex review; author repairs |
| E04 | Codex author + independent Claude review; author repairs |
| E05 | Codex author + fresh Codex review |
| E06 | Claude author + fresh Claude review |
| E07 | Parallel independent candidates + deterministic selection (human adjudication if required) |
| E08 | Program/rule control + selective LLM |

Start with E01–E04 on six proposed development tasks (24 planned executions; not powered to rank models). E05–E08 are follow-up controls. Include no-review baseline and same-provider comparisons to separate collaboration gain from diversity gain. Hidden final tests may not select candidates; use public tests for development. Counterbalance arm order, reset worktrees/env state, separate warm/cold caching where observable, pin fixture/requirements/model/harness version/prompt/effort/config/allowed tools/permissions/budget. Compare practical default configuration separately from budget-matched experiments; product configurations confound model and harness effects unless isolated. Keep failed, blocked, timed-out, partial and skipped attempts, record reasons. Use paired task-level effects and task-stratified intervals; register sample size rationale and non-inferiority margins before confirmatory results. Pilot only calibrates feasibility and variance.

## Resource accounting
Primary endpoints: accepted-task rate, time and resource per accepted deliverable. Quality and safety gates first. For each comparable metric, sum all attributable attempted, failed, review, retry, retrieval, tool, generation, inspection and synthesis costs and divide by accepted count; zero accepted -> null/zero-success. Do not collapse cross-provider token counts into equivalent compute. Report model-specific tokens and total raw counts if comparable definitions are confirmed. Log provider-native usage, coverage and aggregation scope, input total/uncached/cache read/cache write, output/observable reasoning, tool/result/message bytes, calls, wall time, agent-seconds, retries, human intervention. Codex cached input may be a subset of reported input; verify local version and do not double count. Claude OTel input may exclude cache read/write; reconcile exact exporter semantics before summing. Do not add inclusive root totals to children or cumulative summaries to individual calls. Dedup stable session/request/event keys; hidden usage and inaccessible events are unknown, not zero. Distinguish measured/estimated/unknown; subscription quota is not billed API USD. Use actual billing if available, documented estimates separately. Local: model/quantization/backend, hardware, TTFT, decode rate, peak RAM/VRAM, CPU/GPU duration, energy only with defined measurement; account warmup, loading, batching and network. Compare total cost of reuse including maintenance and invalidation. Do not pretend unsupported measurement exists.

## Interoperability and skill ablation
Use same backend, operation, payload, model and fixture. Direct CLI/API/RPC is mandatory control against MCP wrapper; compare eager schemas, progressive discovery, raw/filtered/reference outputs and batched code execution separately. For true agent delegation compare direct task transfer, MCP-agent adapter and A2A; record supported version/features, discovery, permission, bytes, per-hop latency, cancellation, timeout, idempotency, duplicate and stale outcomes, recursion and recovery. Simulate failures in disposable environments. Tool retrieval requires all-needed-tool recall and dependency closure. Skill experiments: no skill vs curated minimal vs full vs self-generated; same scripts, exact revisions, metadata vs full load, related/irrelevant/conflicting skills; account creation/maintenance, scripts and selection. Avoid all combinations at once; one factor per ablation, held-out confirmation and opposite provider direction. Compare deterministic program before new LLM loop.

## Multimodal and asset lifecycle
Define brief and required artifacts before generation; preserve rights/provenance and use licensed or original fixtures. Baselines: direct generator/free-form agent, fixed tool workflow, staged selective agent workflow, with same generator/backend where the question is orchestration. Separate generator changes into distinct experiments. Compare preview vs full render, targeted repair vs whole regeneration, reusable style/scene/stem references vs cold production. Track total LLM usage, generator/API credits or compute seconds, storage and bytes, render queue, failed/rejected attempts, human review, asset integration and final assembly. Metrics per accepted asset AND accepted integrated deliverable; aggregate failures and unused assets. Record immutable artifact hash, model version, seed if supported, parameters, source/ref IDs, tool/library versions, format, size, duration, resolution, dependency graph, rights, verification and all revisions. Acknowledge nondeterministic hosted media APIs.

| Domain | Minimal fixture | Deterministic checks | Human/semantic checks |
|---|---|---|---|
| Image | Original icon or character variation | resolution, alpha, format, layout where measurable | brief, identity/style, unintended edit drift |
| Game | Small playable 2D scene; sprites, UI, SFX | build/load, asset refs, smoke/playtest assertions, perf | usability, coherent gameplay, asset fit |
| 3D | Simple prop with texture and export | topology/format/scale, missing textures/rig | silhouette/material and brief consistency |
| Music/Song | Original short instrumental or original lyric/vocal task as separate class | duration, clipping, format, beat/lyrics only with validated methods | melody/structure, vocal intelligibility, coherence, listening preference |
| Video | Short original shot sequence with audio | duration, resolution, codecs, frames, A/V sync | continuity, semantic fit, motion, pacing, audio mix |

No model-only aesthetic judge as truth; blind rubric, randomized order, multiple raters when feasible, disagreement and calibration against humans. Automated metrics (e.g. GenEval/VBench) are partial indicators; never substitute for acceptance of final game/video/song. Rights/safety/final build are hard gates. Cheap draft can be a poor predictor of expensive final output; test this failure mode. Actual media generation is deferred until budget and rights approved.

## Promotion and stop criteria
Pre-register primary resource/quality floor and tolerable trade-offs. Proposed, not ratified, target: at least 20% improvement in a preselected resource with acceptable uncertainty, no new critical safety/quality regression; proposed acceptance noninferiority margin at most 5 percentage points if task-appropriate. Use confidence intervals or paired uncertainty, not arbitrary weighted score; insufficient evidence -> inconclusive. Pareto frontier for quality/resources. Stop on acceptance, budget/time/turn cap, repeated state without new evidence, unavailable rights/permission/telemetry, or unresolved critical issue. At most one default recovery retry for a classified transient failure; more needs justification within approved budget. Do not hide failures or remove essential tests. Always include final report overhead. No uncontrolled recursive agent invocation.
