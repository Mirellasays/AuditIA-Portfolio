# Synthetic walkthrough: reviewing a PET-CT request

This public walkthrough uses an independently written fictional scenario. It illustrates the prototype's documented flow, not an actual patient, a clinical recommendation, an ANS coverage ruling, or a screenshot of the private application.

## Scenario

A simulated queue delivers a fictional PET-CT request with an indication but no required supporting report for this scenario. The applicable reference and the document requirement are part of the demonstration, not a universal rule for PET-CT.

| Step | What a reviewer sees or does |
| --- | --- |
| 1. Receive | Open a request from the simulated queue and inspect the documents linked to that case. |
| 2. Check completeness | Compare the available documents with the explicit requirements of the scenario. The missing report is surfaced as a pending item; the guarded flow does not send the incomplete case for generative analysis. |
| 3. Review the pending item | Illustrative reviewer note: “Supporting report not available in the submitted documents. Request the report before reassessment.” This is example wording, not a transcript or a model output. No authorization or denial is issued. |
| 4. Reassess after supplementation | If the required evidence and an applicable rule are available, the prototype can prepare a preliminary draft. The auditor verifies the source, checks that cited evidence belongs to the current case and can correct or discard the draft. |
| 5. Record the review | The medical review and run history are retained in the prototype. Review and draft status are not equivalent to an authorization or denial in a payer system. |

**What was observed separately.** In a recorded private synthetic run, the prototype persisted preliminary drafts for two requests. One can be summarized as “drafted a preliminary unfavorable recommendation for physician review.” That is a description of the output, not a judgment that it was clinically correct. No reviewer sign-off for that run is asserted here. See the [evaluation note](evaluation-evidence.md) for the denominator and limitations.

[Architecture and implementation status](architecture.md) · [Evaluation evidence](evaluation-evidence.md)
