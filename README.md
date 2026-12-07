<p align="center">
  <img src="assets/project-banner.svg" alt="AI Governance and Impact Risk Assessment project banner" width="100%" />
</p>

# AI Governance & Impact Risk Assessment

An independent portfolio project demonstrating how AI governance principles can be translated into a structured organizational assessment approach.

This project explores the governance lifecycle around AI systems: understanding the system and its context, identifying impacts on affected stakeholders, documenting risk scenarios, considering treatment decisions, and mapping relevant governance controls.

> **Portfolio demonstration:** This repository describes the project and its approach and includes the assessment workbook (v1.5) in [`workbook/`](workbook/AI_Impact_Risk_Assessment_Workbook_v1.5.xlsx). The workbook is shared for portfolio and professional review; reuse requires permission (see the [license notice](LICENSE-NOTICE.md)).

## At a glance

- **Eight connected sheets:** Dashboard, Guide, AI Systems, Impact Assessment, Risk Register, Treatment Plan, SoA and Lists.
- **Human judgment, calculated scores:** assessors enter ratings with a written rationale; scores, levels, flags and the dashboard are formulas.
- **14 risk types,** each mapped by lookup to a NIST AI RMF characteristic.
- **38 ISO/IEC 42001 Annex A control references** for applicability and implementation status.
- **EU AI Act screening:** a nexus field, a basis field, a preliminary tier and a consistency check.
- **A worked case:** Amazon's experimental recruiting tool, assessed from public reporting only: four impact assessments, four risks, and a treatment record.

**Download:** [`workbook/AI_Impact_Risk_Assessment_Workbook_v1.5.xlsx`](workbook/AI_Impact_Risk_Assessment_Workbook_v1.5.xlsx). GitHub does not render Excel formulas or the dashboard, so download the file and open it in Excel. Rows for SYS-001 and SYS-002 are fictional examples; SYS-003 is the Amazon practice assessment.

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

The documentation explains the framework and the worked case. The workbook itself is in the `workbook/` folder:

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

Amazon's own statement was that the tool was never used by its recruiters to evaluate candidates. Reuters' sources said recruiters looked at the tool's recommendations but never relied solely on the rankings, and Amazon did not dispute that recruiters looked at them. The workbook treats these as conflicting accounts and records actual recruiter practice as unknown.

The case study considers governance themes including:

- Historical data and representation bias.
- Fairness and non-discrimination in recruitment.
- Potential impacts on applicants and the organization.
- Transparency and explainability considerations.
- Human oversight and the risk of over-reliance on automated rankings.
- Risk avoidance as a response to unacceptable or difficult-to-control risk.

| Impact area | Severity | Likelihood | Score | Basis |
|---|---|---|---|---|
| Fairness & Non-discrimination | 5 | 5 | 25 (Critical) | Reported |
| Transparency & Explainability | 5 | 4 | 20 (Critical) | Assessor assumption |
| Individual Rights & Privacy | 4 | 3 | 12 (High) | Assessor hypothesis |
| Autonomy & Human Agency | 4 | 3 | 12 (High) | Conflicting accounts |

The fairness risk is the only one directly supported by public reporting. The others are labeled as assumptions or hypotheses in the workbook. Treatment is recorded as Avoid (the project was reportedly abandoned), and residual ratings reflect that the tool is no longer operated.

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
- Workbook scores are the assessor's judgments. The SYS-003 ratings are practice judgments from public reporting, not findings about Amazon.
- The ISO/IEC 42001 control titles are a working reference. Verify them against a licensed copy of the standard before relying on them.

## Intellectual property

© 2026 Bhargava Bhavaraju. All rights reserved.

The project description, documentation and the assessment workbook in this repository are shared for portfolio and professional review. No license is granted to copy, redistribute, modify or commercially exploit them without written permission. Please contact the author to request reuse.

## Author

**Bhargava Bhavaraju**

Focus areas: AI Governance · Responsible AI · AI Risk Assessment · Trust & Safety · Policy Compliance

