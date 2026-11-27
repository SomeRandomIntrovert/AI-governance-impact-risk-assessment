<p align="center">
  <img src="assets/project-banner.svg" alt="AI Governance and Impact Risk Assessment project banner" width="100%" />
</p>

# AI Governance & Impact Risk Assessment

An independent portfolio project demonstrating how AI governance principles can be translated into a structured organizational assessment approach.

This project explores the governance lifecycle around AI systems: understanding the system and its context, identifying impacts on affected stakeholders, documenting risk scenarios, considering treatment decisions, and mapping relevant governance controls.

> **Portfolio demonstration:** This repository describes the project and its approach. The underlying Excel workbook, detailed templates, formulas, scoring configuration and implementation logic are proprietary and are intentionally not published.

## Project overview

Organizations need a repeatable way to understand where AI is used, who may be affected, what could go wrong, and how risks and controls are governed throughout an AI system's lifecycle.

I designed an Excel-based assessment workbook to support this process. The workbook brings together several connected governance activities:

- **AI system inventory** — documenting system purpose, intended use, ownership, data, affected parties, lifecycle and oversight context.
- **Impact assessment** — identifying potential effects on individuals, groups and organizations, including fairness, privacy, transparency and human agency.
- **Risk register** — translating material impact findings into specific risk scenarios, causes and consequences, with inherent and residual risk considerations.
- **Risk treatment** — documenting decisions to avoid, mitigate, transfer or accept risks, where appropriate.
- **Statement of Applicability (SoA)** — considering the applicability of relevant ISO/IEC 42001 Annex A controls and recording implementation status.
- **Governance reporting** — providing a consolidated view of assessment and risk information.

The workbook is designed to support iterative assessment. Ratings and conclusions may change as evidence emerges, systems change, incidents occur or controls are tested.

## Project documentation

The public documentation explains the framework at a conceptual level without publishing the proprietary workbook or its implementation:

- [Framework overview](docs/framework-overview.md)
- [Architecture and assessment flow](docs/architecture.md)
- [Assessment methodology](docs/assessment-methodology.md)
- [Governance frameworks and regulatory references](docs/governance-frameworks.md)
- [Amazon recruitment AI case study](docs/case-study-amazon-recruitment-ai.md)
- [Documentation index](docs/README.md)

## Frameworks and reference points

The project draws on the following public frameworks and regulatory material:

- **ISO/IEC 42001:2023** — AI management system requirements and Annex A reference controls.
- **EU Artificial Intelligence Act** — preliminary consideration of scope, AI system classification pathways and relevant obligations.
- **NIST AI Risk Management Framework (AI RMF)** — risk governance concepts and lifecycle-oriented AI risk management.

These references serve different purposes. The project does not treat a workbook mapping as proof of legal compliance, conformity, certification or effective control implementation.

## Practical case study: Amazon's experimental recruitment tool

I applied the assessment approach retrospectively to the experimental AI recruitment tool reported by Reuters in October 2018.

The reporting described a tool developed to review resumes and provide candidate scores. Its models were trained using historical resumes collected over approximately ten years, most of which came from men. The reporting described gender-related bias, including the penalization of resumes containing the term "women's" and the downgrading of graduates from two women's colleges. Amazon reportedly abandoned the project after concerns that the system could learn other discriminatory patterns.

The case study considers governance themes including:

- Historical data and representation bias.
- Fairness and non-discrimination in recruitment.
- Potential impacts on applicants and the organization.
- Transparency and explainability considerations.
- Human oversight and the risk of over-reliance on automated rankings.
- Risk avoidance as a response to unacceptable or difficult-to-control risk.

**Evidence discipline:** Publicly reported facts are distinguished from assessor hypotheses, assumptions and evidence gaps. Details not established by public reporting—such as the complete system architecture, internal control design, access permissions and formal oversight procedures—are not presented as known facts.

This is a retrospective learning exercise, not an assessment commissioned, approved or endorsed by Amazon. It does not establish that the historical system was subject to the EU AI Act; any regulatory analysis is illustrative and must be assessed against the relevant law, dates and territorial scope.

**Case study source:** Jeffrey Dastin, Reuters, [“Amazon scraps secret AI recruiting tool that showed bias against women” (10 October 2018)](https://www.reuters.com/article/us-amazon-com-jobs-automation-insight/amazon-scraps-secret-ai-recruiting-tool-showed-bias-against-women-idUSKCN1MK08G/). A reproduced copy of the Reuters report is also available [here](https://finance.yahoo.com/news/amazon-scraps-secret-ai-recruiting-174002175.html).

## Assessment principles

The project is guided by several practical principles:

1. **Context before conclusions** — understand the AI system, its intended use, data and affected stakeholders before drawing conclusions.
2. **Evidence and rationale** — document why a rating or judgement was made, what evidence supports it, and what remains uncertain.
3. **Unknown is not the same as absent** — an unverified control or practice should be recorded as unknown or requiring investigation, not assumed not to exist.
4. **Impacts and risks are related but distinct** — impact assessment considers what could happen and to whom; the risk register expresses the scenario that may lead to that outcome.
5. **Inherent and residual risk are distinct** — planned controls do not reduce residual risk until implementation and effectiveness are supported by evidence.
6. **Iterative governance** — assessments should be revisited when new evidence, incidents, system changes or monitoring results warrant it.
7. **Proportionate conclusions** — a framework reference or completed spreadsheet field is not, by itself, proof of compliance or effective governance.

## Scope and limitations

- This is an independent portfolio project and a practical learning demonstration.
- It is not legal advice, a formal audit, a conformity assessment or a certification exercise.
- The workbook is an assessment aid; organizational adoption requires defined governance roles, approved risk criteria, stakeholder participation, evidence collection and appropriate review.
- Regulatory applicability depends on the facts, jurisdiction, timing and legal interpretation relevant to the particular AI system.
- The detailed workbook and its proprietary implementation are not included in this repository.

## Intellectual property

© 2026 Bhargava Bhavaraju. All rights reserved.

The project description and explanatory materials in this repository are shared for portfolio and professional review. The underlying Excel workbook, original assessment templates, formulas, scoring configuration, dropdown/reference data, dashboard logic and detailed implementation materials are not licensed for reuse, redistribution, modification or commercial use.

No license is granted to reproduce the proprietary workbook or its implementation. Please contact the author for permission before reusing any original project materials.

## Author

**Bhargava Bhavaraju**

Focus areas: AI Governance · Responsible AI · AI Risk Assessment · Trust & Safety · Policy Compliance

