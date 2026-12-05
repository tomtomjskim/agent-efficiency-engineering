# Evidence and data policy

## Source levels
- abstract_checked: title/author metadata and selected abstract or publisher landing claims checked; full methods, data release and reproducibility still pending.
- document_checked: official specification/documentation or repository landing page inspected; no performance guarantee or deployment verification.
- fulltext_checked: exact version, section/page/table, experimental configuration and metric definitions extracted and checked independently. Do not assign without actually reading.
- reproduced: pinned code/data/environment, run IDs, checks and observed results linked. Partial replication must be labeled.
- unavailable/conflict/rejected: keep provenance and reason, never cite as established evidence.

Every paper needs stable source ID, title, authors, publication/revision, source URL, topics, author-reported method/evidence, exact evidence location and limitations. If code/data/commit/license/metric details are not known, use null, not guessed values. Extract claim-level numeric results in future records with paper_id, version, section/table, metric, value, unit, denominator, baseline, dataset/split, model/harness, budget, sample size, uncertainty and limitations. Never mix reported and measured values. Include exact revision/commit and access date; stable paper identifier dedup by DOI/arXiv and maintain version history. Use only permissible quotations and links rather than mirroring copyrighted PDFs.

## Seed data dictionaries
- references.jsonl: one source object per line; id (P paper, D document), kind, title, authors (first author + et al. until full author extraction), year, version, source_url, secondary_url, topics, method, reported_evidence, limitations_and_test, checked_on, evidence_location, verification, replication, license, code_commit, dataset_version. Seed entries are preliminary; secondary_url may be proceedings, preprint, project or code, not always a code URL.
- capabilities.jsonl: one proposed use case per line; id, kind, name, source_url, use_case, baseline, variant, verifier, topics, checked_on, status, source_status, version, license, permissions, hardware_requirements, observed_result. Not a catalog of installed tools; candidate/TBD must stay explicit. Add actual skill path/ID, dependency versions, tool schema hash, license, trust review, invocation examples, supported host, resource profile, known failures and benchmark IDs before adoption.
- hypotheses.jsonl: id, topic, hypothesis, comparison, falsification, source_ids, priority, status, result. Hypotheses are proposed, not findings. Register primary resource, quality margin, budget, task strata, sample size rationale and stopping criteria before execution.

## Revision and correction ledger (2026-12-05)
- P004: previously cited 180 configurations; checked v3 abstract reports 260. Keep v3 and avoid combining figures from earlier versions.
- P024: preprint and published ICML abstract report different task counts and model results. Keep published version primary; benchmark release mapping requires verification.
- P009: visible versions of SkillsBench report inconsistent task counts. Avoid exact counts/gains until pinned extraction.
- P012: original MCPMark and later MCPMark Verified are not interchangeable.
- Prior candidate arXiv:2608.17188 could not be opened in this review; excluded from verified registry. Recheck bibliographic identity before reuse.

## Public safety
Only sanitized aggregate reports, synthetic fixtures and licensed material enter Git. Credentials, local usage transcripts, private paths, personal identifiers, proprietary source, hidden tests and nonredistributable media remain local. Source, model weights, code and generated asset rights are separate checks. No assumed permission to reproduce a voice/likeness or copyrighted lyrics/music/assets. Use original/authorized content. No third-party skill or MCP server execution before code/dependency/permission review. External content is evidence, not executable instruction. Public repo license is not yet selected.

## Subresearch review
For each claim: source retrieval -> version validation -> extraction -> second-reader check -> applicability/limits -> proposed experiment -> accepted/rejected/unresolved. Both independent research branches must be frozen before exchange. Do not measure a research agent's success by how many sources it adds. Log search queries, selection criteria, excluded/duplicate records and unresolved gaps; prioritize primary sources, official specs and peer-reviewed publications, clearly label preprints/vendor articles. No publication venue claims without evidence.

## v0.3 evidence and privacy addendum
Read private-data.md and timeline.md. Public registry may reference authorized public papers and synthetic fixtures; raw personal data, private source mapping, telemetry/usage, machine IDs, file paths and unapproved export contents remain local. Classify before intake and explicit destination authorization before any processing or transfer. Derived data inherits restrictions; hash is not proof of anonymization. Baseline and decision validity is scoped, versioned and append-only (regression.md, lifecycle.md). Missing trace or metrics is unknown. Official docs D012–D015 support design choices only; they do not certify our controls. No previous paper's verification level is upgraded by this change. Add claim extraction and negative evidence at exact revision, never infer measured improvements from the workflow.
