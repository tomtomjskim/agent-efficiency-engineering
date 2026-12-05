# Agent Efficiency Engineering (AEE)

**Status:** v0.3.0-draft | Research planning / no benchmark results yet | 2026-12-05

AEE is an independent empirical research program on the end-to-end efficiency and reliability of LLM agents, including hosted and local models, skills, tools, interoperable agents and multimodal production pipelines. It integrates established research; it does not claim to invent a new academic field.

## Research objectives
- Measure total resources per accepted deliverable, not just token count.
- Find when collaboration, review, context compression, skills, tool use and local inference provide net benefits.
- Compare Claude Code and Codex symmetrically, with single-agent and same-provider controls.
- Evaluate MCP, A2A and direct CLI/API/RPC as distinct integration choices; avoid assuming protocol overhead is negligible.
- Evaluate end-to-end game, image, music/song, audio, video and 3D asset creation, including retries, integration, provenance and human evaluation.
- Publish reproducible evidence, negative results, explicit limitations and references. No speculative savings presented as measurements.

- Measure monitoring, regression evaluation and research-cycle overhead against avoided work; preserve private local research data and publish only approved evidence.

## Research areas
AEE-01 Token Economics; AEE-02 Context Engineering; AEE-03 Agent Communication; AEE-04 Orchestration; AEE-05 Cognitive Routing; AEE-06 Verification; AEE-07 Hybrid Computing; AEE-08 Human Interaction; AEE-09 Complexity Governance; AEE-10 Agent Interoperability; AEE-11 Capability Engineering; AEE-12 Multimodal Asset Engineering; AEE-13 Knowledge & Asset Reuse; AEE-14 Security & Reliability; AEE-15 Observability & Causal Analysis; AEE-16 Continuous Evaluation & Evolution.

## Getting started
Read [AGENTS.md](AGENTS.md), [charter](research/charter.md), [methodology](research/methodology.md), [hypotheses](research/hypotheses.md), [evidence policy](research/evidence-policy.md), [source registry](research/references.jsonl), [capability/use-case catalog](research/capabilities.jsonl), and [round 001 kickoff](prompts/round-001.md).
Phase 0 is research planning only. Do not deploy a framework, run paid benchmarks, install unreviewed tools, or publish private traces. Both agents start from the same pinned commit and freeze independent candidates before cross-review. See [local workflow](research/local-workflow.md).

## Selected primary references
These are abstract-level or official-documentation references checked on 2026-12-05, not AEE replications. Publication dates and versions may differ across preprints and proceedings. The structured registry is authoritative for extraction status, limitations and follow-up work.

### Agent efficiency, communication and evaluation
- Zhang et al., *Cut the Crap: An Economical Communication Pipeline for LLM-based Multi-Agent Systems* (AgentPrune, ICLR 2025): [paper](https://arxiv.org/abs/2410.02506), [proceedings](https://proceedings.iclr.cc/paper_files/paper/2025/hash/bbc461518c59a2a8d64e70e2c38c4a0e-Abstract-Conference.html).
- Cemri et al., *Why Do Multi-Agent LLM Systems Fail?* (2025): [paper](https://arxiv.org/abs/2503.13657).
- Wang et al., *Efficient Agents: Building Effective Agents While Reducing Cost* (2025, work in progress): [paper](https://arxiv.org/abs/2508.02694).
- Kim et al., *Towards a Science of Scaling Agent Systems* (2025; v3 2026): [paper](https://arxiv.org/abs/2512.08296).
- Li et al., *Adaptive Graph Pruning for Multi-Agent Communication* (2025): [paper](https://arxiv.org/abs/2506.02951).
- Huang et al., *What Should Agents Say? Action-state Communication for Efficient Multi-Agent Systems* (PACT, 2026): [paper](https://arxiv.org/abs/2606.05304).
- Jiang et al., *LLMLingua* (2023): [paper](https://arxiv.org/abs/2310.05736).
- Liu et al., *Lost in the Middle* (2023): [paper](https://arxiv.org/abs/2307.03172).

### Skills, tools and interoperability
- Li et al., *SkillsBench* (2026): [paper](https://arxiv.org/abs/2602.12670).
- Wang et al., *SkillCorpus* (2026, preprint): [paper](https://arxiv.org/abs/2607.15557).
- Wang et al., *MCP-Bench* (2025): [paper](https://arxiv.org/abs/2508.20453), [code](https://github.com/Accenture/mcp-bench).
- Wu et al., *MCPMark* (2025): [paper](https://arxiv.org/abs/2509.24002), [code](https://github.com/eval-sys/mcpmark). Later Verified benchmark is a distinct version.
- Luo et al., *MCP-Universe* (2025): [paper](https://arxiv.org/abs/2508.14704).
- Zhang, *Completeness and Cost of Retrieval Structures for Multi-Tool Requests in LLM Agents* (2026): [paper](https://arxiv.org/abs/2610.41905).
- [MCP specification, 2025-11-25 revision](https://modelcontextprotocol.io/specification/2025-11-25), [A2A specification](https://a2a-protocol.org/latest/specification/), [Agent Skills specification](https://agentskills.io/specification).
- Anthropic, [Code execution with MCP for efficient agents](https://www.anthropic.com/research/code-execution-with-mcp) (2025; engineering guidance, not controlled independent evidence).

### Hybrid inference
- Ding et al., *Hybrid LLM: Cost-Efficient and Quality-Aware Query Routing* (2024): [paper](https://arxiv.org/abs/2404.14618).
- Ong et al., *RouteLLM* (2024; v4 2025): [paper](https://arxiv.org/abs/2406.18665).
- Kwon et al., *Efficient Memory Management for Large Language Model Serving with PagedAttention* (2023): [paper](https://arxiv.org/abs/2309.06180).
- Zheng et al., *SGLang: Efficient Execution of Structured Language Model Programs* (NeurIPS 2024): [proceedings](https://proceedings.neurips.cc/paper_files/paper/2024/hash/724be4472168f31ba1c9ac630f15dec8-Abstract-Conference.html).
- [llama.cpp](https://github.com/ggml-org/llama.cpp), [MLX-LM](https://github.com/ml-explore/mlx-lm), [vLLM](https://docs.vllm.ai/), [SGLang](https://docs.sglang.io/).

### Multimodal creation and evaluation
- Shen et al., *HuggingGPT* (NeurIPS 2023): [proceedings](https://proceedings.neurips.cc/paper_files/paper/2023/hash/77c33e6a367922d003ff102ffb92b658-Abstract-Conference.html).
- Wang et al., *GenArtist* (NeurIPS 2024): [paper](https://arxiv.org/abs/2407.05600).
- Ghosh et al., *GenEval* (2023): [paper](https://arxiv.org/abs/2310.11513).
- Copet et al., *Simple and Controllable Music Generation* (MusicGen, NeurIPS 2023): [paper](https://arxiv.org/abs/2306.05284), [AudioCraft](https://github.com/facebookresearch/audiocraft).
- Huang et al., *VBench* (2023): [paper](https://arxiv.org/abs/2311.17982).
- Chi et al., *GameDevBench* (ICML 2026): [published version](https://proceedings.mlr.press/v306/chi26a.html), [preprint](https://arxiv.org/abs/2602.11103). Do not mix task counts across versions.
- Xu et al., *StudioBench* (2026, v2): [paper](https://doi.org/10.48550/arXiv.2611.28902), [project](https://openraiser.github.io/StudioBench/).
- Yang et al., *3AGameFactory-GameBench* (2026, recent preprint): [paper](https://arxiv.org/abs/2612.01413).

### Agent instrumentation
- OpenAI: [Codex non-interactive mode](https://developers.openai.com/codex/noninteractive).
- Anthropic: [Claude Code programmatic mode](https://code.claude.com/docs/en/headless), [monitoring](https://code.claude.com/docs/en/monitoring-usage).

## Public research boundary
No secrets, authentication files, raw private transcripts, third-party proprietary source or media, or hidden evaluator answers in Git. Reference licenses and model terms must be checked before copying or running materials. License selection for this repository is pending owner decision. Public visibility is not itself a license. No model ranking, cost-saving result or security assurance is claimed at this stage.

### Additional references and structured data
- Debenedetti et al., [AgentDojo](https://arxiv.org/abs/2406.13352) (2024): controlled tool-use security evaluation.
- Chen et al., [AgentSlimming](https://aclanthology.org/2026.acl-long.1387/) (ACL 2026): workflow compression under quality gates.
- [Anthropic Skills](https://github.com/anthropics/skills), [OpenAI Skills](https://github.com/openai/skills), [MCP reference servers](https://github.com/modelcontextprotocol/servers), [OpenTelemetry GenAI conventions](https://opentelemetry.io/docs/specs/semconv/gen-ai/).
- Media tool candidates: [ComfyUI](https://github.com/Comfy-Org/ComfyUI), [Diffusers](https://github.com/huggingface/diffusers), [Aseprite](https://github.com/aseprite/aseprite), [Godot](https://docs.godotengine.org/en/stable/), [FFmpeg](https://ffmpeg.org/documentation.html), [AudioCraft](https://github.com/facebookresearch/audiocraft). These are candidate components, not verified deployments or endorsements.
- [Human-readable source index](research/references.md), [hypothesis registry](research/hypotheses.jsonl), [data dictionary and review policy](research/evidence-policy.md), [proposed pilot](experiments/manifests/pilot-plan.json).

## Continuous evaluation and individual research library
- [Research pipeline](research/pipeline.md), [observability](research/observability.md), [execution timeline](research/timeline.md), [regression](research/regression.md), [result lifecycle](research/lifecycle.md), [stop policy](research/policies/stop-policy.md).
- [Private research library](research/private-data.md): initialize an individual local data root outside Git (recommended) or ignored .aee-private/ per worktree. Do not upload raw data or send it to hosted models/MCP without explicit authorization; Git ignore is not a security boundary.
- [Local event schema](experiments/schemas/event.schema.json), [synthetic timeline fixture](experiments/fixtures/synthetic/timeline.jsonl), [adversarial review](research/reviews/v0.3-adversarial.md).
- New proposals H29–H39 cover watcher overhead, causal timeline, regression selection, drift, rollback, stop detection, failure reuse, net research efficiency, private retrieval, publication leakage, and shared/private evaluation. See the hypothesis registry. No AEE measurement or automated watcher is claimed.
- Primary design references: [Git gitignore](https://git-scm.com/docs/gitignore), [Git check-ignore](https://git-scm.com/docs/git-check-ignore.html), [OpenTelemetry Traces](https://opentelemetry.io/docs/concepts/signals/traces/), [OpenTelemetry sensitive data](https://opentelemetry.io/docs/security/handling-sensitive-data/). These are official guidance, not evidence of implemented security or efficiency. Full registry remains the source of reference status.
