# Bug Debug Skill

A portable public archive of a structured debugging workflow for coding agents.

## What it does

The workflow standardizes:

1. Failure classification before editing
2. Conditional repository mapping
3. Forward Trace to the earliest divergence
4. Evidence states: CONFIRMED / SUSPECTED / UNKNOWN
5. Conditional reverse-provenance investigation when static and runtime behavior diverge
6. Forward Impact Trace before root-cause confirmation
7. Bounded diagnostic experiments, followed by minimal repairs supported by causal evidence
8. Code review focused on correctness/state/data integrity
9. Runtime / state / artifact / semantic verification
10. Diagnosis-only mode after repeated failed fixes instead of stacking retry/fallback/watchdog mechanisms

## Included skills

- `bug-triage` — main debugging router
- `repo-map` — bounded repository mapping
- `safe-edit` — minimal evidence-supported edits
- `code-review` — correctness-first review
- `test-and-verify` — risk-proportionate verification
- `plan-before-code` — bounded planning for larger changes
- `universal-reverse-engineering` — full conditional provenance and artifact analysis workflow
- `universal-reverse-engineering-router` — deprecated compatibility entry that forwards to the full skill
- `architecture-review` — targeted architecture auditing, mechanism review and evidence-gated simplification

## Architecture Review

The additional `skills/architecture-review/` skill is independent of the Debug pipeline. Its one-shot audit selects native search, Knip, dependency-cruiser and jscpd only when relevant; for reverse provenance and runtime confirmation it delegates to already-installed skills rather than duplicating them.

To run locally: install the pinned analyzers with `npm ci --prefix skills/architecture-review/tools` (Node.js and ripgrep are also required), then execute `node skills/architecture-review/scripts/architecture.mjs audit --request <absolute-request.json>`. On Windows, if `rg.exe` is absent from PATH, set `ARCHITECTURE_RG_PATH` to your installed ripgrep binary. Deep Harness follow-ups require the separately installed `repo-map`, `universal-reverse-engineering`, `bug-triage`, `test-and-verify`, and `safe-edit` skills.

This is a portable archive without `node_modules`, local runtime output, credentials, or machine-specific paths. The archive does not claim that all engines, runtime paths or model token costs were tested on every platform.

## Design principles

- Evidence first
- Runtime truth over stale memory
- Search breadth may increase after a failed fix; change breadth should not
- Tests passing does not prove the requested bug is fixed
- External failures should not default to project-code edits
- Finding a source value does not prove the causal chain
- Avoid compensating mechanisms without causal evidence

## Validation snapshot

The 2026-12-02 update adds falsifiable experiments, failure-preserving input reduction, intermittent/order-dependent diagnostics, test/harness classification, and explicit verification limits. `safe-edit` now explicitly permits bounded diagnostic probes before accepting a permanent repair. Advanced methods load on demand from `bug-triage/references/diagnostic-experiments.md`.

Current validation covers skill metadata, local reference resolution, unchanged invocation settings, synchronized content, and a manual review of routing/repair scenarios. It is not a measured improvement in autonomous repair success or a new live-model benchmark. See [REGRESSION.md](REGRESSION.md) for the evidence boundary.

The **historical 2026-10-06 version** was reported as regression-tested with:

- 36 / 36 unit tests passing
- 344 / 344 deterministic contract checks passing
- Repeated live decision checks for reverse gating, failed-fix handling, runtime-vs-test verification, external failure routing, and source-chain closure

Live file-edit E2E coverage can still depend on the execution harness used by the host agent.

## Portability note

The debugging entry removes machine-specific maintenance paths and runtime-instance details. Install the included full `universal-reverse-engineering` skill when specialist provenance analysis is needed, following its own platform/tool requirements. Ordinary source/log/configuration diagnosis can continue without specialist tools; missing capability must remain explicit. The deprecated lightweight entry is not a standalone fallback.
