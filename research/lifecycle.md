# Research result lifecycle and drift

Do not assign permanent validity to an experimental conclusion. Lifecycle applies to evidence-backed claims and policy decisions separately from hypothesis registration. Hypothesis status remains proposed_unvalidated until evaluated; its experimental result can support, fail to support, contradict or be inconclusive. Never overwrite original evidence.

Lifecycle states for an evaluation/decision record:
- PROPOSED -> REGISTERED -> EVALUATED (after actual execution; outcomes separately recorded).
- EVALUATED -> VALIDATED only with owner-approved scoped evidence, or REJECTED/INCONCLUSIVE.
- VALIDATED -> STALE when applicability may be affected by material change or review-age trigger. STALE is not proof of falsity.
- STALE -> VALIDATED only by new linked revalidation record, or SUPERSEDED / REVOKED when evidence or authority warrants.
- VALIDATED -> REVOKED directly for confirmed invalid/unsafe claim; quarantined capability is blocked. Preserve history; no silent resurrection.
- REJECTED/INCONCLUSIVE may seed new proposed hypothesis/experiment with new ID/version and reason, never rewritten as passed.

Each record stores id/version, status, dependencies (source revision, model/harness, capability/tool/skill/schema, fixture/evaluator, hardware, policy), validated scope, last_checked_at, next_review_due (nullable when no agreed cadence), trigger reason, evidence refs, owner and replaces/replaced_by IDs. Missing age policy is unknown, not infinite validity. Document change detection limits. If provider revision is opaque, compare observable configuration and safe approved behavior probes; do not claim exact version or drift causality. Changes in private data rights/access may immediately revoke use; don't reproduce inaccessible raw data.

Recheck on owner-authorized material change, significant observed regression, credible source correction/retraction, agreed maximum-age review or new evidence. Fixed periodic evaluation is a comparator (H32), not yet an enabled schedule. Assess affected scope first; unknown impact requires conservative review. No time-driven agent launches or automatic self-updating policies in P0. If no trigger, no new round. For revoked/stale policy with safety impact, stop applying it pending decision. Any rollback must respect regression.md and stop-policy.md.
