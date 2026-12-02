# Diagnostic experiments

Read only the section that can resolve the current uncertainty. Prefer the project's existing tests, debugger, logs, and profilers; these methods do not require installing an external framework.

## A compact experiment record

For a nontrivial investigation, keep a short record in the current task's evidence location:

| Candidate | Supporting / contradicting evidence | Predicted distinguishing observation | Check and actual result | Decision |
|---|---|---|---|---|
| A configuration source overrides the default | File says A, observed runtime says B; source unknown | Effective value changes when that source alone is varied in an isolated run | Record command, build, input, and observation | Suspected / confirmed / rejected / unresolved |

Define the measurement before changing anything. A failed experiment is useful when it rules out a candidate. Restore only your own experimental change before trying a different explanation. Do not create a permanent log/database for a short investigation.

## Reduce an input without losing the bug

Use when a large input, action sequence, or group of tests hides the trigger.

1. Fix the original failure oracle: the specific wrong output, exception, invariant violation, or state transition. Any nonzero exit is too broad if unrelated failures are possible.
2. Confirm the original input produces that failure under the recorded conditions.
3. Remove a portion of input/actions/tests on an isolated copy; retain the reduction only if the same fault remains. Preserve validity constraints and relevant order/state.
4. Distinguish `FAIL` (same fault), `PASS` (valid run without that fault), and `UNRESOLVED` (invalid input, setup error, unrelated failure, or insufficient observation). An unresolved run proves neither recovery nor the suspected cause.
5. Stop when further useful reduction does not preserve the fault or the bounded investigation budget is exhausted. The reduced reproducer identifies a trigger; it is not automatically a root-cause explanation or a globally smallest input.

Example: shrinking a Unicode parsing case until it raises a missing-file error has lost the original fault. Keep the previous reproducer and classify the new result as unresolved.

## Compare good and bad behavior

Use when a nearby working case or last known-good version exists.

Compare relevant differences in input, environment, dependency lockfiles, effective configuration, artifact version, and persistent state. Hold unrelated factors constant. A working example provides a hypothesis, not permission to copy its entire implementation.

Use `git bisect` only with a repeatable pass/fail oracle and genuinely good/bad revisions. Prefer an isolated worktree or checkout so the user's working tree and ongoing tasks remain intact. Inspect repository setup before running historical code, use existing dependencies where possible, and keep services/state isolated. Mark revisions that cannot build/run the oracle as skipped/unresolved; do not count them as the target bug. Preserve the bisect result/log and clean up the task's bisect state. The first failing revision is a localization clue; inspect its causal change before declaring the cause.

Do not use a flaky test as a binary oracle without first controlling its variability or defining an appropriate bounded sampling rule. Do not install packages or execute fetched repository setup merely because a reference suggests them.

## Find the failing boundary

Use for UI → API, process → process, build → artifact, configuration loader → consumer, or similar multi-component paths.

Select the boundary immediately before/after the unexplained divergence. Correlate the same request/run using existing identifiers and timestamps; record the relevant input, output, effective setting, and state transition. Check semantic contracts, not just success flags: a successful transport can carry wrong data, and a process exit does not prove the correct artifact was produced.

Use narrow existing telemetry first. If insufficient, add a temporary probe that records only necessary, redacted values and has a cleanup path. Avoid changing execution timing unnecessarily. Once the bad boundary is located, investigate its producer/consumer rather than instrumenting the entire system. Route unresolved provenance or opaque runtime behavior through the existing Reverse skill.

## Investigate intermittent or order-dependent failures

Record failures/attempts, seed when available, input, test/action order, relevant concurrency, time source, and process/persistent state. Use a bounded sample chosen for the observed frequency and cost; one successful retry does not show that the defect is gone.

Choose the smallest experiment that separates competing explanations:

- Test passes alone but fails after another test: compare isolated run with the shortest failing order; inspect leaked state and cleanup.
- Concurrent run fails while a sequential control succeeds: inspect ordering, ownership, cancellation, and late callbacks. Serialization is diagnostic evidence, not automatically the final fix.
- Timing-dependent failure: observe the required event/condition or use an existing controllable clock/scheduler. Adding a sleep or increasing a timeout can hide the problem.
- State-dependent failure: compare equivalent controlled starting states; do not erase a live database/cache or restart someone else's process as a generic test.

Keep acceptance tied to the original behavior and relevant concurrency/order cases. Report the observed sample and what remains uncertain; a passing sample is not proof of absence.

## Timeouts, external failures, and recovery

Determine whether the request was read-only or could have committed a side effect. For mutations, inspect existing operation IDs, idempotency records, status endpoints, or resulting state before replay. A transport failure can coexist with a completed operation.

Check the actual provider/account/endpoint and bounded error evidence before changing project code. A retry or timeout policy requires a demonstrated transient failure mode, safe operation semantics, a bounded stopping condition, and scope authorization. Do not switch accounts, transports, or owners to make the error disappear. Keep recovery/mitigation separate from confirmed root-cause repair.

## Method provenance

Reviewed 2026-12-02. These are method references, not dependencies or instructions to install/execute their code. The guidance above is adapted to the local evidence, scope, and verification rules; no external implementation is vendored.

- [obra/superpowers: systematic-debugging](https://github.com/obra/superpowers/blob/22f0b463e7a5e579904dd6211a520321035526f7/skills/systematic-debugging/SKILL.md): hypothesis experiments, good/bad comparisons, and boundary evidence. Do not import its fixed failure-count architecture verdict or mandatory workflow wholesale.
- [multica-ai/andrej-karpathy-skills: karpathy-guidelines](https://github.com/multica-ai/andrej-karpathy-skills/blob/2c606141936f1eeef17fa3043a72095b4765b9c2/skills/karpathy-guidelines/SKILL.md): explicit assumptions, minimal changes, and observable success. This is a third-party Karpathy-inspired skill, not a skill published by Karpathy himself.
- [karpathy/autoresearch: program.md](https://github.com/karpathy/autoresearch/blob/228791fb499afffb54b46200aca536f79142f117/program.md): establish a baseline and preserve the evaluation criterion. Its unbounded optimization loop and branch-reset workflow are not adopted for bug repair.
- [uds-se/debuggingbook: DeltaDebugger](https://github.com/uds-se/debuggingbook/blob/35dfb6c7a1932e4d5e9ca9858b4b1e80eb7447a5/docs/code/DeltaDebugger.py): preserve the failure while reducing input and distinguish unresolved outcomes. A minimized trigger is not proof of the causal mechanism.
