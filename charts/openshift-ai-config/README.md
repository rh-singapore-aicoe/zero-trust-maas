# openshift-ai-config

This chart manages the `default-dsc` DataScienceCluster — the OpenShift AI
component set adopted from the console install by PR #13, including KServe
and Models-as-a-Service.

Three of its settings were merged without a recorded rationale and are
documented in the decision record
[`docs/openshift-ai-takeover.md`](../../docs/openshift-ai-takeover.md):

- the pattern-owned OperatorGroup in `redhat-ods-operator` and the
  post-install verification that exactly one OperatorGroup remains;
- `trustyai.mcpGuardrailsMode: false` — kept `false` for lab-scoped
  serving, revisit before exposing MaaS beyond the lab;
- `kserve.nim.airGapped: false` — online NIM model pulls from NGC
  (`nvcr.io`) are intended while no internal registry mirror exists.

Update the decision record (not just this README) when any of these change.
