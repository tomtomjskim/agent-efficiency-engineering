# AEE research charter v0.3

Status: PROPOSED, Phase 0. Date: 2026-12-05.

AEE investigates the minimum end-to-end resource cost of producing an accepted, safe, reproducible deliverable at a specified quality level. It is an applied research program, not a claim of an entirely new academic discipline. Optimize total work rather than token count in isolation. Study cost, latency, compute, tool choice, capability reuse and human effort jointly; negative results are valuable.

## Work packages
| ID | Area | Scope |
|---|---|---|
| AEE-01 | Token Economics | Usage accounting, cache, reasoning and quota |
| AEE-02 | Context Engineering | Retrieval, compression, delta, cache and evidence preservation |
| AEE-03 | Communication | Language, typed messages, references and state |
| AEE-04 | Orchestration | Topology, delegation, scheduling and stopping |
| AEE-05 | Cognitive Routing | Model, effort and task-dependent escalation |
| AEE-06 | Verification | Tests, independent review, defect detection and cost |
| AEE-07 | Hybrid Computing | Local-local, hosted-local, scripts, runtimes and hardware |
| AEE-08 | Human Interaction | Clarification, approvals, final briefing and user time |
| AEE-09 | Complexity Governance | Simplest sufficient solution and research overhead |
| AEE-10 | Agent Interoperability | MCP capability access, A2A agent delegation, direct CLI/API/RPC controls |
| AEE-11 | Capability Engineering | SKILL.md, libraries, native tools, workflow recipes, discovery, dependencies and quality |
| AEE-12 | Multimodal Asset Engineering | Game builds, 2D/3D assets, images, instrumental/music/song/vocals/SFX, video and assembly |
| AEE-13 | Knowledge & Asset Reuse | Versioned artifacts, provenance, index invalidation, reuse economics |
| AEE-14 | Security & Reliability | Trust boundaries, permissions, injection defense, state consistency and recovery |
| AEE-15 | Observability & Causal Analysis | Event-linked timelines, telemetry coverage, watchdogs and attributable costs |
| AEE-16 | Continuous Evaluation & Evolution | Immutable baselines, regression, drift, conditional revalidation and policy lifecycle |

MCP is not equivalent to A2A. Agent capabilities may be exposed via an MCP adapter as a hypothesis; actual task delegation semantics, authorization, cancellation, recursion and recovery must be specified and tested. Do not assume any host supports every optional protocol feature. Compare direct access before adding layers. Local token processing still has compute, energy, memory and wall time costs. Skills and libraries can shift work to deterministic execution; the same capability should be compared through native/script/MCP access where possible.

## Roadmap
P0: independent literature and taxonomy review; source/claim registry, capability catalog, hypotheses, metric semantics, threat model, proposed fixtures; owner gate.
P1: minimal local telemetry adapter and smoke test on approved budget, test dedup/missing/failure cases and privacy.
P2: single-agent and symmetric cross-provider pilot; matched test sets and error taxonomy. No model ranking from pilot.
P3: communication/context and skill/MCP ablations using fixed tasks and same backend; test tool dependency recall and deterministic baseline.
P4: routing, local/local-cloud delegation and protocol comparison; introduce A2A or MCP adapter only if warranted. Small-media pilot: image, instrumental/music, game, short video; reuse existing tools before implementing.
P5: held-out confirmatory runs on validated promising arms; cross-modal integration, asset reuse and lifecycle cost. Publish reproducible results and negative findings.
P6: optional transfer to other agent systems only after evidence and overlap review. Maintain deprecation and version policy.

All phases require explicit run budgets and data/rights approval. No need for Redis, DB server, dashboard, new MCP server, or custom orchestration engine in P0. Python standard library/Git/JSONL are proposed defaults, not implementation requirements.

## Cross-cutting research operation
Private data and individual research libraries are a cross-cutting concern of AEE-02/13/14, not a separate framework. See private-data.md. All phases follow pipeline.md and use observability/timeline/regression/lifecycle/stop policy. P0 defines rules/schemas and challenges added hypotheses; P1 validates minimal local event and usage capture with synthetic fixtures and authorized smoke runs; P2 establishes scoped baselines; P3 tests selective guards and regression; P4–P5 evaluate drift/revalidation and total net cost; P6 transfers only validated policy. Phase progression remains owner-gated, not automatic.
