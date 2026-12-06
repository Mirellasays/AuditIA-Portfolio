# Evaluation evidence: initial synthetic run

This is an aggregate of a recorded internal development run. It was reviewed for this public write-up, not rerun. The private case material, model outputs, logs, prompts and test suite are not included.

| Question | Recorded observation | Limitation |
| --- | --- | --- |
| Can the prototype produce a reviewable draft after processing a synthetic request? | **2 of 4** requests had a persisted model result and draft. | A recorded draft is not proof of a correct recommendation, regulatory compliance or physician approval. |
| What was recorded for the other requests? | **2 of 4** requests ended without a recorded model result or draft. | The run summary does not establish the reason for each rejection; these are not counted as demonstrated successes for the missing-document safeguard. |

## What is covered, but not measured here

The private automated suite contains checks for the insufficient-document alert, the draft review workflow and preservation of the case history after supplementation. This is a description of test coverage by inspection, not a fresh test execution or a pass-rate statement. The [public catalogue](../tests/synthetic-test-cases.md) lists evaluation categories only.

## Next measurement

Run a dedicated synthetic check for missing evidence. For each case, record whether the alert appears, whether generative analysis remains blocked, and whether the system avoids adding an unsupported fact. Record the number of cases, observed failures and reviewer disagreements before reporting a rate. No claim about clinical accuracy, patient benefit or production readiness can be drawn from this run.

[Walkthrough](synthetic-walkthrough.md) · [Evaluation framework](evaluation-framework.md)
