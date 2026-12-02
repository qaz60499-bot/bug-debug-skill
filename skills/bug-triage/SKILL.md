---
name: bug-triage
description: Diagnose errors, build or test failures, runtime exceptions, incorrect behavior, and intermittent bugs; establish evidence, make a minimal causal fix, and verify the original outcome. 报错排查、bug 定位、构建失败、运行错误、卡住诊断。
---

# Bug Triage

Find the earliest evidence-supported divergence, explain how it causes the observed fault, and verify the smallest correction. A stack frame, recent commit, or plausible story alone is not a root cause. Scale the investigation to the problem; a clear local defect does not need a full repository map or a ceremony of separate reports.

## Workflow

### 1. Establish the failure and success criterion

Record the actual symptom, expected behavior, exact input/action or command, relevant version/build, effective configuration and state, and bounded evidence locations. Identify the original failure signature and what observable result would prove recovery; an exit code alone may not prove the requested outcome.

Reproduce safely before changing behavior when feasible. Otherwise use existing traces/artifacts, state the missing reproduction, and keep the confidence limit. Capture a known-good comparison and relevant recent code/config/dependency changes when available. Check the active build and entry point against the files being inspected. Preserve pre-existing edits.

### 2. Classify cause and ownership

Use one or more evidence-supported domains: `PROJECT_BUG`, `CONFIGURATION_FAILURE`, `RUNTIME_STATE_FAILURE`, `TEST_OR_HARNESS_FAILURE`, `NETWORK_FAILURE`, `PROVIDER_FAILURE`, `ENVIRONMENT_FAILURE`, `TOOL_OR_PROTOCOL_FAILURE`, `AUTH_OR_QUOTA`, or `UNKNOWN_NEEDS_EVIDENCE`.

Classification is provisional and changes with evidence; it is not a prerequisite for bounded inspection or diagnostic experiments. An external trigger can reveal a separate project defect, such as incorrect error handling. Track both when supported.

`NO_PROGRESS` and `STALLED` describe progress, not a proven cause. Inspect session/tool/transport events and actual work before declaring a stall; silence or no file changes is insufficient. A timed-out mutation has an unknown outcome until actual state is checked; do not replay it blindly.

Change the layer that evidence identifies. A failing test can expose a product defect, test defect, or environment problem. Project-code fixes require evidence of `PROJECT_BUG`; configuration, state, or harness repairs require evidence at their own source. Multiple domains can coexist. An external failure alone does not justify a fallback or project rewrite.

### 3. Locate the first divergence

Use Forward Trace: input/action → entry/request → module boundaries → effective configuration/data/state → output. At the relevant boundary, compare the actual input/output with the expected contract and separate downstream errors from the first bad value or transition.

Use installed `repo-map` only when project ownership or the relevant structure is unclear; map the smallest useful area. Skip project scanning when the external/environmental cause explains the symptom and no evidence points to a separate project defect. Memory chooses candidate areas; current files and runtime establish facts. Use existing logs first; add bounded, temporary instrumentation only where it distinguishes hypotheses, without recording secrets.

### 4. Test a falsifiable explanation

For each serious candidate, record briefly: hypothesis, supporting and contradicting evidence, predicted observation, and the smallest check that would distinguish it from alternatives. Mark it `SUSPECTED`, `CONFIRMED`, or `UNKNOWN`; keep rejected hypotheses and their disproof when the investigation spans attempts.

Test one causal variable at a time, controlling other relevant inputs/state. Temporary probes or isolated experimental edits are permitted to obtain evidence before a cause is confirmed; they are not a shipped fix. Define their expected outcome and cleanup first. Prefer direct observations or a known-good comparison over adding mechanisms.

One causal variable does not mean one changed line or file: a required, coherent change across a contract boundary can form a single experiment or correction.

For difficult, intermittent, regression, or multi-component failures, read [references/diagnostic-experiments.md](references/diagnostic-experiments.md) for input reduction, change bisection, boundary checks, and state/order experiments. Do not load all methods for a simple defect. Apply the conditional Reverse route below when triggered.

### 5. Close the causal chain

Use Forward Impact Trace: candidate cause → intermediate configuration/data/state/module effects → the original failure signature. Mark `CONFIRMED` only when direct evidence accounts for those links and distinguishes credible alternatives. A controlled counterexample can supply this evidence; a code location or correlated change cannot. Unclosed links stay `SUSPECTED`/`UNKNOWN`.

### 6. Correct and verify

Use installed `safe-edit` for the smallest causal correction. Use `code-review` to inspect meaningful side effects and `test-and-verify` to choose checks proportional to risk; use `plan-before-code` only when complexity warrants it. Keep these scoped to the actual change. These supporting skills provide methods, not additional permissions; if unavailable, retain the minimal-edit and verification contract here and disclose a material limitation.

For a meaningful behavior bug, prefer a regression test or small executable reproducer that fails for the original reason before the fix and passes afterward. Use an isolated baseline if the fix already exists; never revert unrelated work to demonstrate failure. A reversible low-impact/configuration correction may use a direct before/after check instead of a new test framework. Do not weaken assertions, skip the failing case, or alter expected behavior just to get green tests; correct a faulty test only against an independent contract.

Run the original reproduction on the corrected version when feasible, then the nearest relevant success/boundary cases and required project checks. If the original environment is unavailable, complete useful local checks and state which original acceptance criterion remains unverified. Inspect actual output and persisted state/artifacts when relevant. Distinguish unit/mock results from integration/device/production observations. Reuse still-applicable evidence; changed code, build, configuration, or inputs invalidate affected results. Stop expanding checks when the acceptance evidence and required checks are satisfied.

### 7. Learn from a failed attempt

If the fix fails, record whether the original symptom persisted, changed, or was never exercised. Remove only your disproven experimental changes, preserve evidence, and return to classification/hypothesis testing. Increase search breadth, not change breadth; use Reverse when evidence remains incomplete.

Another patch requires new causal evidence. Repeated attempts without a distinguishing observation enter diagnosis-only mode: continue bounded evidence gathering, not speculative patching. If current access/tools cannot resolve the missing fact, report that fact and the next discriminating observation. A fixed number of failures does not prove an architectural defect or authorize a rewrite.

## Conditional Reverse route

Invoke the installed `universal-reverse-engineering` when Forward Trace cannot explain the symptom; static expectations disagree with the actual runtime beyond an already-explained build/configuration difference; configuration/state provenance remains unclear; a first minimal fix failed with incomplete evidence; or hidden/external/generated configuration, external state, or runtime overrides are suspected.

- Read this instance's full `universal-reverse-engineering/SKILL.md`; its `routing.md` owns routing and `workflow.md` owns analysis. Request only the needed provenance/artifact/runtime question. A source/configuration question does not by itself require binary tools or dynamic instrumentation.
- Use the full skill registered for the current environment without bypassing instance isolation. Do not use retired lightweight routers, copy the reverse procedure here, or create another debug/reverse skill. If unavailable, continue the bounded source/log/configuration checks already possible here and report only the missing specialist capability; do not block unrelated repairs or invent specialist evidence.
- Pass the concrete symptom, target/version/build, expected and actual values, Forward Trace boundary, evidence locations, hypotheses, attempted checks, and the bounded provenance question.
- Request source findings, causal evidence locations, and Observation / Inference / Unknown. An Inference does not become `CONFIRMED` merely by returning from Reverse. Return to step 5 and connect the intermediate effects to the original fault before accepting a fix.
- Reuse the returned evidence. Do not cycle between skills for the same unresolved question without new observations or a materially different discriminating check.

## Guardrails and completion

- No fallback, retry, watchdog, or second recovery/state mechanism unless causal evidence establishes its necessity for this fault. An unknown cause is not such evidence.
- Preserve behavior, dependencies, and unrelated changes unless the confirmed cause requires a scoped correction. Remove your temporary instrumentation when no longer needed.
- Mitigation can restore service without proving a permanent fix; report it as mitigation. Apply only actions already within the user's scope.
- Without observed verification of the original outcome, report the fix as unverified or partially verified.

Report proportionally: failure domain, cause/confidence and evidence, causal chain, minimal change/files, verification outcome and boundary, and remaining uncertainty. Mention Reverse only if used. A small repair needs a short answer; a long investigation benefits from an evidence/attempt record.
