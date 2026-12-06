# AuditIA

**Clinical AI for Medical Auditing, Regulatory Intelligence and AI Governance in Healthcare**

AuditIA is a physician-led Clinical AI decision-support project designed to address the complexity of medical auditing within the Brazilian supplementary healthcare system.

The project combines clinical document analysis, regulatory intelligence, evidence traceability, and human oversight to support structured, transparent, and accountable medical-auditing workflows.

Its core principle is that artificial intelligence should strengthen medical judgment, not replace it.

## Core capabilities

- Clinical document analysis
- Regulatory intelligence and evidence-based assessment, including correlation of TUSS, ANS coverage lists (Rol) and utilization guidelines (DUT)
- Structured medical-auditing decision support
- Identification of missing or insufficient clinical evidence
- Evidence traceability and physician review
- Clinical AI evaluation and safety-oriented governance

## Development status

AuditIA is currently under development as a demonstrative MVP using synthetic data, simulated healthcare-system integration, and generative AI.

The project is not clinically validated for production deployment and does not autonomously authorize or deny healthcare procedures.

Its development prioritizes clinical safety, privacy, regulatory consistency, human accountability, and continuous evaluation.

**Designed and led by Mirella Batista Cruz, MD — Physician, Medical Auditor and Product Owner.**

## See the prototype workflow

- [Watch the 65-second PET-CT walkthrough](docs/AuditIA_Demo_PET-CT_Identidade_Mirella.mp4) (MP4, Portuguese): an illustrative reconstruction of the same synthetic case before and after a supporting report is added.
- [Walk through a synthetic PET-CT request](docs/synthetic-walkthrough.md): see how a missing report leads to a rules-based draft request for additional documentation, not a denial. The scenario is illustrative, not a private case or a model transcript.
- [See the architecture and implementation status](docs/architecture.md): separate explicit checks, generative support and human review, and distinguish implemented, simulated and planned components.
- [Review evidence from an initial synthetic run](docs/evaluation-evidence.md): see what was recorded, the denominator and what the run does not establish.

## Observability and governance

Execution history and medical review are part of the prototype's documented approach to traceability. Continuous technical monitoring, clinical performance metrics and formal risk assessment are development priorities; their implementation and effectiveness are not established by this portfolio.

## Purpose

Medical auditing requires structured evidence review, explicit criteria, uncertainty management, traceability, and accountable human judgment. AuditIA explores how these principles can inform safer evaluation of Clinical AI systems.

This public repository demonstrates the project's **evaluation philosophy, safety priorities, and governance approach**. Complete prompts, scoring rubrics, benchmark datasets, internal test suites, implementation details, and proprietary workflow logic are intentionally not published.

## Evaluation areas

- Evidence grounding
- Logical consistency
- Missing-information handling
- Context and case isolation
- Robustness to untrusted source content
- Uncertainty and escalation
- Traceability and human oversight

## Safety testing

Private development includes synthetic adversarial and edge-case testing involving incomplete evidence, logical-rule handling, context isolation, and instruction robustness.

The public portfolio describes evaluation categories without disclosing the complete benchmark, prompts, expected-output specifications, or scoring rules.

## Design principles

**Evidence over inference · Traceability over fluency · Uncertainty over false certainty · Human accountability over automation**

## Documentation

- [Clinical AI Evaluation Framework](docs/evaluation-framework.md)
- [Safety & Governance](docs/safety-governance.md)
- [Synthetic Safety Test Catalogue](tests/synthetic-test-cases.md)

## Public vs. private boundary

**Public:** project purpose, high-level methodology, safety principles, selected evaluation categories, limitations.

**Private:** full prompts, system instructions, proprietary workflow logic, detailed scoring rubrics, complete benchmark/test set, unpublished analyses, implementation artifacts, and confidential materials.

## Project owner

**Mirella Batista Cruz, MD**  
Physician | Medical Auditing | Clinical AI Evaluation | AI Governance & Clinical Safety  
Ribeirão Preto, São Paulo, Brazil

[LinkedIn](https://www.linkedin.com/in/mirella-batista-cruz)

## Intellectual property

Copyright © 2026 Mirella Batista Cruz. **All rights reserved.**

This repository is provided for portfolio review and informational purposes only. No license is granted to reproduce, modify, distribute, commercialize, create derivative works from, incorporate into another product or service, or use these materials to develop or benchmark another system without prior written permission.

See [LICENSE](LICENSE), [NOTICE](NOTICE), and [SECURITY.md](SECURITY.md).

## Disclaimer

Public examples are synthetic and have no normative value. Nothing in this repository constitutes medical advice, coverage authorization or denial, regulatory guidance, or a validated autonomous clinical decision-support system.
