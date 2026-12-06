# Synthetic walkthrough: reviewing a PET-CT request

This is a public, independently worded illustration of behavior covered by private synthetic tests. It does not disclose the original fixture, test code or model output. It is not an ANS coverage ruling or a medical recommendation.

## Scenario

The fictional request has enough information to enter the review workflow, but the supporting report needed to substantiate a specific criterion is absent.

| Step | What the prototype or reviewer does |
| --- | --- |
| 1. Open the case | Inspect the request and documents from the simulated intake. |
| 2. Distinguish intake from evidence | A missing intake prerequisite can block generative analysis. In this scenario, the missing report instead leaves a specific criterion unproven; it is not treated as evidence against that criterion. |
| 3. Prepare the pending item | The rules engine classified the evidence as insufficient and prepared a draft request for additional documentation for physician review. It did not issue a denial. |
| 4. Reassess after supplementation | The private test adds the missing report and checks that the criterion changes from unproven to met in the synthetic scenario. That change is not an authorization. |

This describes what the private test checks in the rules and drafting flow. It does not establish whether Gemini was called for this scenario, or that a physician signed off on any draft.

[Architecture and implementation status](architecture.md) · [Evaluation evidence](evaluation-evidence.md)
