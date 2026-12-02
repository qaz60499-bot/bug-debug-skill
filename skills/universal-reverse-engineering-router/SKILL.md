---
name: universal-reverse-engineering-router
description: Deprecated compatibility entry for explicit references to the old reverse-engineering-router name. Forward to the installed full universal-reverse-engineering skill; ordinary debugging starts in bug-triage.
metadata:
  version: "2.1.2-router"
  updated: "2026-12-02"
  deprecated: true
---

# Legacy reverse entry

This entry preserves the old name. It does not provide a separate provenance procedure or substitute for the full method.

For a specialist question already routed by `bug-triage`, read the full `universal-reverse-engineering/SKILL.md` registered in the current environment. Pass the concrete target/version, expected and observed behavior, evidence, attempted checks, and the unresolved question. Use only the relevant capabilities and existing authorization.

Return findings as Observation / Inference / Unknown. Let `bug-triage` connect them to the original fault and verify the correction; merely returning a finding does not confirm a root cause.

If the full method is unavailable, report the missing capability and continue only source/log/configuration checks already possible in `bug-triage`. Do not copy another skill, cross instance boundaries, install tools automatically, or loop between entries without new evidence.
