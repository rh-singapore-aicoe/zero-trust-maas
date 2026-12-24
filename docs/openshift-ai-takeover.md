# OpenShift AI takeover: recorded decisions and runbook

PR #13 moved the console-installed OpenShift AI 3.6 stack under pattern
management: the `rhods-operator` subscription (`stable-3.x`), a pattern-owned
OperatorGroup in `redhat-ods-operator`, and the `default-dsc`
DataScienceCluster in `charts/openshift-ai-config`. The review of that PR
([run 50742469522](https://github.com/rh-singapore-aicoe/zero-trust-maas/actions/runs/50742469522))
flagged three settings that were merged without a recorded rationale. This
page is that record: it documents each decision, its reason, and when to
revisit it. It is tracked by #15.

This is a lab environment (HPE DGX Fury) with egress only via the HP NAT
from the allowlisted lab egress IP, serving a closed, curated set of
models behind authenticated Routes; external clients reach those Routes
through the same NAT from the allowlisted egress IP (see
`charts/glm-flash/templates/route.yaml`, which documents that inbound
reachability).

## 1. OperatorGroup ownership in `redhat-ods-operator` (post-install verification)

**Decision:** the pattern owns the OperatorGroup in `redhat-ods-operator`
(`variants/prod/values-prod.yaml`, `operatorGroup: true`,
`targetNamespaces: []`). AllNamespaces is the only install mode
`rhods-operator` supports, matching the file's convention for eso,
cert-manager and kuadrant-system.

OLM does not support two OperatorGroups in one namespace; a
console-created OperatorGroup left behind from the pre-pattern install can
block or disrupt the `rhods-operator` CSV. Whether one still exists on the
target cluster is not verifiable from this repository, so **verify after
every install/upgrade sync** rather than assuming a one-time cleanup is
done:

1. Wait for the `prod` clustergroup and the `openshift-ai-config`
   application to be Synced/Healthy (`make argo-healthcheck`).
2. Confirm exactly one OperatorGroup, named `redhat-ods-operator`
   (the pattern names OperatorGroups after their namespace) and managed
   by Argo CD. Argo CD does not set `metadata.ownerReferences` on
   Application-managed resources; it tracks ownership in labels and
   annotations, so check those instead:
   `oc get operatorgroups -n redhat-ods-operator`
   `oc get operatorgroup redhat-ods-operator -n redhat-ods-operator --show-labels`
   (`app.kubernetes.io/instance` names the managing Application), or
   `oc get operatorgroup redhat-ods-operator -n redhat-ods-operator -o jsonpath='{.metadata.annotations.argocd\.argoproj\.io/tracking-id}'`
3. Confirm the CSV isSucceeded: `oc get csv -n redhat-ods-operator`.
4. If a second, console-created OperatorGroup appears (any other name),
   delete it — it predates the pattern and is not reconciled by Argo CD:
   `oc delete operatorgroup <console-created-name> -n redhat-ods-operator`.
   Do **not** delete `redhat-ods-operator` itself: Argo CD self-heals it on
   the next sync. If the console-created one happens to share the name
   `redhat-ods-operator`, Argo CD has already adopted it and no deletion is
   needed.
5. Confirm the DataScienceCluster settles:
   `oc get dsc default-dsc -o jsonpath='{.status.conditions}'`.
6. Record the verification date below.

| Verified (date) | OperatorGroups found | Console OG deleted | Verified by |
|---|---|---|---|
| _pending first run_ | | | |

## 2. `trustyai.mcpGuardrailsMode: false` (MCP guardrails)

**Decision: keep `false` for now.** One paragraph, per #15:

`mcpGuardrailsMode: false` in
`charts/openshift-ai-config/templates/datasciencecluster.yaml` codifies the
console-era configuration adopted in #13 rather than an affirmative choice
to disable guardrails — at merge time no rationale existed anywhere in the
repo. It is kept `false` because this deployment is lab-scoped: it serves a
curated model set to internal agent-SDLC workloads, every serving endpoint
is an authenticated Route on the allowlisted egress path, and the pattern
deploys no guardrails inference backend to enforce against. The rest of the
TrustyAI config keeps the restrictive posture (`lmeval.permitCodeExecution:
deny`, `lmeval.permitOnline: deny`).

**Revisit trigger:** flip to `true` before Models-as-a-Service is exposed
beyond the lab, or as soon as a guardrails backend is deployed — this is a
zero-trust repo and enabling enforcement is the default we should grow
into, not away from.

## 3. `kserve.nim.airGapped: false` (NIM egress)

**Decision: keep `false`; online NIM model pulls are intended.** One
paragraph, per #15:

`airGapped: false` lets KServe NIM workloads pull model artifacts from
NVIDIA's public registry (NGC, `nvcr.io`) at serving time. That online pull
is intentional: the lab has internet egress through the allowlisted NAT
path and no internal model-registry mirror is deployed, so NIM serving
would fail without it. The egress/supply-chain surface is bounded by that
allowlisted path — model-serving pods reach NGC over the same lab egress
the cluster already uses; they do not widen it. The model registry built by
`aiHub` lands in `rhoai-model-registries` and is unaffected.

**Revisit trigger:** deploy an internal registry mirror and set
`airGapped: true` to remove the external dependency and shrink the
supply-chain surface.
