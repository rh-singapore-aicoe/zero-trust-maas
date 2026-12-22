# zero-trust-maas
Converged pattern for working in the Red Hat Singapore AI CoE.

## What is it used for?
1. To run the lab's core infrastructure for running AI Models on HPE DGX Fur(ies).
2. To provide core platforms for agentic SDLC with fullsend.
3. Demonstrating zero trust principles for agents on top of this.



### Working with this repository
Architectural design principles are to be articulated with speckit.
Future refinement will include the use of fullsend.

Operator-facing decisions are recorded as short docs under `docs/`:

- [OpenShift AI takeover](docs/openshift-ai-takeover.md) — OperatorGroup
  ownership and verification, `trustyai.mcpGuardrailsMode`,
  `kserve.nim.airGapped` (from #13, tracked in #15).
