# Observability and watchdog design

Phase 0 proposal. Reuse existing CLI events and local resources where observable. No continuously running LLM watcher, telemetry server, external exporter or OpenTelemetry Collector is required. OTel terminology is a reference only (D008, D014, D015); the AEE event format is not OTLP.

| Signal | Minimal observation | Rule/action proposal | Caveat |
|---|---|---|---|
| Budget | Provider usage/calls and elapsed time, local resources | Warn/stop at registered cap when enforceable; avoid new calls if near limit | Delayed/unknown usage -> conservative decision, cannot promise preemptive cap |
| Loop | Canonical state fingerprint and repeated failure/action; new evidence | Escalate/stop repeated state within cap | Same command on changed input may be legitimate |
| Context | Input size, eligible ref reuse, repeated payload indicator | Flag abnormal duplicate load | A cache hit is not zero cost; do not record raw context for monitoring |
| Complexity | Added tools/agents/modules/calls and justification | Flag unnecessary complexity and request simpler baseline | Counts alone do not prove overengineering |
| Quality | Test outcomes, seeded defect recall, media acceptance | Block known critical failure; trigger targeted regression | Unavailable checks are unknown, not pass |
| Tools/security | Timeout, retries, denied permission, duplicate write, anomalous egress | Stop affected capability, quarantine and owner escalation | No unauthorized state reversal |
| Environment/evidence | Approved environment manifest diff, source revision or claim conflict | Mark dependent results stale / request validation | Provider alias may hide changes; use safe probes and age fallback only if approved |
| Local resource | Process memory, queue/latency, compute, available measurement | Limit approved concurrency, stop on cap | Cross-hardware and energy measurements are not directly interchangeable |
| Monitor health | Missing events/sequence gaps, lag, conflicting duplicates, unavailable exporter | Mark trace incomplete and prohibit unsupported attribution | A quiet watchdog does not prove healthy execution |

Define each rule ID, severity, measurable trigger/threshold/window, scope, actions, false positive/negative cost, owner and expiry. Numeric thresholds must be registered per experiment, not silently universal. Default response classes: INFO (record), WARN (investigate), BLOCK (prevent next permitted action and notify owner where supported), UNKNOWN (coverage missing). LLM diagnosis is optional only for ambiguity after deterministic filtering, with fixed budget. Watchdog cannot widen permissions or issue irreversible operations.

Record total input/cache/output/observable reasoning tokens with provider-native semantics, measured/estimated/unknown flags, aggregation scope and coverage. Separate queue/active/wall time, tool and model calls, media generation credits/compute, storage and human effort; avoid inclusive/child/cumulative double count. Collect lightweight events without prompts/results/private content; raw provider events are optional authorized local material, not automatically public. Sampling can hide rare failures: mandatory terminal outcomes, security events and budget boundaries are retained if observable; declare sampling policy, dropped counts and overhead. Missing coverage means inconclusive for dependent conclusions.

P1 smoke-test plan: synthetic event stream with duplicate/conflict/out-of-order/clock skew/missing event, usage totals and repeated-state canaries; one authorized minimal real run per harness only after budget and permission gate. Compare event/monitor disabled vs enabled where safe, measure added elapsed time, storage, tokens and false alarms. Never disable required safety controls for live benchmarks. No new watchdog runtime is implemented here.
