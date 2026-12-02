# Regression Snapshot

## Current update: 2026-12-02

- `bug-triage`: explicit experimental predictions, provisional/multiple failure domains, diagnostic edits versus accepted repairs, original-fault verification, and bounded escalation.
- `safe-edit`: clarifies that its causal-point requirement applies to accepted repairs; diagnostic probes still preserve scope/state and require cleanup/review.
- Full reverse analysis is the supported conditional route; the legacy router is a compatibility entry only. Returning from Reverse cannot by itself confirm a cause.
- Validation: skill metadata/frontmatter, relative-reference availability, synchronized file hashes, invocation-policy preservation, and manual scenario review.
- Scenario coverage includes external failures exposing project defects, unknown classification with useful diagnostics, coupled boundary changes, missing specialist capability, missing original environment, and repeated failed attempts without new evidence.

These are structural checks and manual semantic review, not independent agent executions, production bug repairs, or a repair-rate benchmark. The local historical catalog suite also contains stale installation-count and retired-router expectations; its old all-green result is not claimed for this update.

## Historical version: 2026-10-06

Date: 2026-10-06

## Deterministic

- 36 / 36 AgentCatalog unit tests passed.
- 344 / 344 deterministic contract stress checks passed.

## Repeated behavioral checks

- `tests_green_runtime_fail`: 5 / 5 PASS
- `reverse_inference_only`: 5 / 5 PASS
- `source_unclosed`: 5 / 5 PASS
- first failed fix → broaden evidence, no edit: PASS
- repeated failed mechanisms → diagnosis-only: PASS
- reverse inference → keep suspected: PASS
- unit pass + runtime fail → not complete: PASS
- external network → no project edit: PASS
- auth/quota → no project edit: PASS

## Evidence boundary

Live implementation cases that required actual file-writing through the external Codex/Harness path were intermittently blocked by execution infrastructure failures such as unified-exec initialization/setup-refresh timeouts. Those failures were kept separate from skill-contract results and were not counted as skill failures or as full edit-path passes.
