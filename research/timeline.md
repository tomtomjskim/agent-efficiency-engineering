# Execution timeline and causal attribution

Local event schema: ../experiments/schemas/event.schema.json; example: ../experiments/fixtures/synthetic/timeline.jsonl (entirely synthetic, not observed runs).

Capture normalized event metadata at actual available boundaries: run/task, delegation, decision (observable short reason/approved rule only), model, tool, review, check, artifact, environment and watchdog. Do not request or reconstruct hidden chain-of-thought or store full sensitive messages. Evidence/usage/artifact references are opaque local catalog IDs, not paths or URLs. Local schema version and provider raw event schema/version must be retained separately.

## Ordering and dedup
- event_id unique per run; producer_id + sequence unique within one producer execution (reset creates new producer ID). Stable event_id on replay/retransmission. Same identity and identical canonical payload -> deduplicate; conflicting payload -> quarantine, no silent overwrite. Raw logs remain unchanged if authorized; derived normalization is versioned.
- run_id ties experiment attempts; trace_id and span_id identify operations; parent_span_id identifies containment within trace, causal_event_ids identify observed dependencies/handoffs/join across producers. Parent-child alone does not prove all sequencing. Different runs remain separate; cross-run comparisons are not causal links.
- occurred_at UTC when available, null if unknown; observed_at UTC ingestion time; clock_scope_id identifies a monotonic clock domain, optional monotonic_ms/duration_ms/clock_uncertainty_ms. Normalize source timezone without inventing exact time. Only compare monotonic values within the same clock scope. Different device clocks or ingestion order may disagree. Preserve partial order with explicit links; reject cycles/conflicting sequence and flag missing parent/link/events. Do not fabricate missing spans.
- Distinguish queue/wait, active execution and overlapping wall time. Sum agent-seconds separately, use union or verified dependency critical path for elapsed analysis. Do not sum parallel durations as wall clock. Critical path is only as complete as captured dependency and timing coverage. Separate correlation, plausible contributor and confirmed cause; controlled ablation required for causal claim.

## Trace integrity and measurement
Schema validates field shapes only. P1 validator should also test uniqueness, refs, sequence/order within producer, monotonic scope consistency, start/end pairing, nonnegative durations, graph acyclicity, unknown states, missing terminals, incomplete spans and usage aggregation scope. A timeout/cancel/blocked/partial run remains in attempted denominator; do not drop. If usage/clock/event data are inaccessible, record unknown and avoid confident conclusions. Use synthetic fixtures (including negative cases) before actual telemetry.

## Publication boundary
Local timeline lives under AEE_PRIVATE_ROOT/runs/<run-id>/; no raw trace copied to Git. Public reports may contain approved aggregates or synthetic diagrams only; never publish exact private times, paths, machine IDs, prompt bodies, sensitive tool arguments or raw IDs/hashes. Follow private-data.md. OTel span structure and links are inspiration (D014); no OTel exporter configured.
