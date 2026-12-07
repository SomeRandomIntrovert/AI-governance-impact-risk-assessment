# Framework Overview

## Purpose

This project demonstrates a structured, evidence-aware approach to AI governance assessment. It is intended to help an organization build a shared understanding of an AI system, its context, potential impacts, associated risks and relevant governance controls.

The Excel workbook that implements this lifecycle is included in [`workbook/`](../workbook/AI_Impact_Risk_Assessment_Workbook_v1.5.xlsx) for portfolio review. This document describes the conceptual lifecycle; the workbook shows one practical implementation of it.

## Conceptual assessment lifecycle

```mermaid
flowchart TD
    A[Understand the AI system and its context] --> B[Identify affected stakeholders and potential impacts]
    B --> C[Describe material risk scenarios]
    C --> D[Evaluate response options and treatment decisions]
    D --> E[Map relevant governance controls]
    E --> F[Consolidate governance status and reporting]
    F -. new evidence, incidents or system changes .-> A
    C -. emerging or changed risk .-> C
    E -. control testing and review .-> D
```

The sequence is a useful starting point, not a rigid one-way process. An incident, audit finding, new regulation or system change may require an organization to begin with a targeted review of an existing risk or control and then revisit related assessment records.

## Core components

### 1. AI system context

Establish what the system is, why it is used, who owns it, who uses it, what data it processes, where it operates and which people or groups may be affected. Clarify intended use and known limitations.

### 2. Impact assessment

Consider potential positive and negative effects on individuals, groups, society and the organization. Relevant dimensions may include fairness, privacy, safety, transparency, explainability, accessibility and human agency. Identify evidence gaps and assumptions rather than presenting unknowns as facts.

### 3. Risk identification and evaluation

Translate material impact findings into clear risk scenarios. A useful scenario explains the possible event or condition, its contributing cause and the consequences for affected parties or the organization. Evaluate risk using the organization's approved criteria and retain the rationale and evidence behind judgements.

### 4. Risk response

Consider whether a risk should be avoided, reduced, shared or accepted, subject to organizational authority, legal obligations and risk appetite. A planned control should not be treated as effective merely because it has been proposed or documented.

### 5. Governance control mapping

Consider which management-system controls and governance practices are relevant. Applicability, implementation and operating effectiveness are separate questions. A mapping exercise is not proof that a control is effective or that an organization conforms to a standard.

### 6. Monitoring and review

Revisit assessments when material changes occur, such as changes to model behaviour, intended use, data, deployment context, affected populations, incidents, regulatory expectations or control performance.

## Framework references

The project uses public materials from ISO/IEC 42001:2023, the EU Artificial Intelligence Act and the NIST AI Risk Management Framework as reference points. These sources have different purposes and should not be treated as interchangeable.

## Important limitations

This is an independent portfolio demonstration. It is not an official implementation of any standard, legal compliance assessment, audit, certification or legal opinion. Real organizational use requires appropriate governance ownership, competent review, stakeholder engagement, reliable evidence and jurisdiction-specific legal analysis.
