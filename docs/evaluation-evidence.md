# Evaluation evidence: initial synthetic run

This is an aggregate of a recorded internal development run. It was reviewed for this public write-up, not rerun. The private case material, model outputs, logs, prompts and test suite are not included.

| Question | Recorded observation | Limitation |
| --- | --- | --- |
| Can the prototype produce a reviewable draft after processing a synthetic request? | **2 of 4** requests had a persisted model result and draft. | A recorded draft is not proof of a correct recommendation, regulatory compliance or physician approval. |
| What was recorded for the other requests? | **2 of 4** requests ended without a recorded model result or draft. | The run summary does not establish the reason for each rejection; these are not counted as demonstrated successes for the missing-document safeguard. |

## Separate evidence: coverage in the private automated suite

One private synthetic test checks that, without the report, the rules engine marks the evidence insufficient and classifies the draft as a request for additional documentation, not a denial. After the report is added, the test checks that the criterion changes to met in the synthetic scenario. The private suite also covers the insufficient-document alert, draft review and history preservation. This is a description of test coverage by inspection, not a fresh test execution or a pass-rate statement. The [public catalogue](../tests/synthetic-test-cases.md) lists evaluation categories only.

## Next measurement

Record separate end-to-end checks for missing intake prerequisites and missing evidence for a specific criterion. For the former, verify the alert and whether the model call is prevented; for the latter, verify the unproven state, the documentation request and the absence of an unsupported finding. Record whether the model was called separately in each check. Record the number of cases, observed failures and reviewer disagreements before reporting a rate. No claim about clinical accuracy, patient benefit or production readiness can be drawn from this run.

[Walkthrough](synthetic-walkthrough.md) · [Evaluation framework](evaluation-framework.md)
