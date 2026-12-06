# Prototype architecture and implementation status

AuditIA supports medical auditing; it does not make or transmit payer decisions. This view describes the demonstrative MVP, not production infrastructure.

```mermaid
flowchart TD
    A["Simulated payer queue + synthetic documents"] --> B["Document intake and evidence extraction"]
    B --> C{"Explicit checks: document completeness and applicable rule"}
    C -->|"Prerequisite missing"| D["Surface pending item for physician review"]
    C -->|"Prerequisites available"| E["Generative support: summarize evidence and draft a recommendation"]
    E --> F["Physician checks sources and reviews the draft"]
    D --> F
    F --> G["Prototype record: run and review history"]
```

| Component | Status | Responsibility and boundary |
| --- | --- | --- |
| Payer queue and case input | **Simulated** | The intake mimics a payer workflow using fictional data. There is no live payer connection or patient data in the public demonstration. |
| Document intake and explicit checks | **Implemented in the prototype** | The documented flow checks prerequisites and associates evidence with the case and the applicable rule reference. Those checks are separate from the model's interpretation of free text. |
| Generative support | **Implemented in the prototype** | Produces preliminary structured support and drafts for eligible synthetic cases. The output is not the source of truth for coverage rules or a final decision. |
| Physician review and local history | **Implemented in the prototype** | The reviewer can compare the draft with the evidence, correct or discard it, and record a review. The local history is not presented as a production compliance guarantee. |
| Live integration and production controls | **Roadmap / not established here** | A live payer integration, production monitoring, formal risk assessment and clinical performance validation require separate work and approval. |

[Walkthrough](synthetic-walkthrough.md) · [Safety and governance](safety-governance.md)
