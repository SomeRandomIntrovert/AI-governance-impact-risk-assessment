# Retrospective Case Study: Amazon's Experimental Recruitment Tool

## Purpose and boundary

This case study demonstrates how an AI governance assessment can organize publicly reported information, identify potential impacts and risks, and make evidence gaps visible.

It is a retrospective portfolio exercise based on public reporting. It is not an assessment commissioned, conducted, approved or endorsed by Amazon. It does not claim access to Amazon's internal documentation, systems, controls or decision records.

## Publicly reported background

In October 2018, Reuters reported that Amazon had developed an experimental AI recruiting tool intended to review resumes and provide candidate scores. The reporting stated that the models were trained using historical resumes collected over approximately ten years, most of which came from men.

Reuters reported that the system learned patterns that disadvantaged women. Examples included penalizing resumes containing the term "women's" and downgrading graduates of two women's colleges. The report said Amazon had attempted to address the issue but ultimately abandoned the project after concerns that the system could learn other discriminatory patterns.

Amazon's statement, as reported, was that the tool was never used by its recruiters to evaluate candidates. Reuters' sources said recruiters looked at the tool's recommendations but never relied solely on the rankings, and Amazon did not dispute that recruiters looked at them. These accounts differ, and the public record does not settle which describes actual practice.

**Primary source:** Jeffrey Dastin, Reuters, 10 October 2018, ["Amazon scraps secret AI recruiting tool that showed bias against women"](https://www.reuters.com/article/us-amazon-com-jobs-automation-insight/amazon-scraps-secret-ai-recruiting-tool-showed-bias-against-women-idUSKCN1MK08G/).

## Governance questions raised

### Fairness and non-discrimination

Historical recruitment data can reproduce patterns present in past hiring decisions. If those patterns reflect unequal representation or historical bias, a model trained on the data may disadvantage qualified candidates from underrepresented groups.

The reported examples raise questions about whether the system's features and outputs were tested for disparate effects across relevant applicant groups, and whether evaluation covered proxy variables as well as explicit demographic indicators.

### Transparency and explainability

Applicants may not know that an automated tool is involved in screening or ranking. Recruiters may also need sufficient information to understand what a score represents, its limitations and when it should not be relied upon.

The public report does not establish the exact disclosures, explanations or documentation available to applicants or recruiters.

### Human oversight and agency

Human review can be an important safeguard, but the existence of a human in the process does not by itself establish meaningful oversight. Relevant questions include whether reviewers understood model limitations, independently assessed candidates, could challenge outputs and had authority to override recommendations.

The Reuters report records two accounts: Amazon's statement and the account of people familiar with the project. Neither gives a complete picture of the internal oversight process or its effectiveness.

### Privacy and data governance

Resume data contains personal information. A responsible assessment would examine data provenance, access controls, retention, permitted uses, security and whether the data used for model development was appropriate for the stated purpose.

The public reporting cited here does not establish the detailed internal privacy and security controls. These should therefore be treated as evidence gaps, not as confirmed control failures.

## Example risk scenario

**Scenario:** A recruitment ranking model trained on historically male-dominated hiring data may learn patterns that systematically lower the ranking of otherwise qualified female applicants.

**Potential consequences:** Unequal access to employment opportunities, reduced diversity in candidate selection, loss of qualified applicants and reputational or legal exposure for the organization.

This scenario is an assessor's formulation based on the reported bias. It should not be mistaken for Amazon's own risk statement.

## Treatment perspective

The reported outcome was that Amazon abandoned the experimental project. In a retrospective analysis, discontinuing a system can be described as an avoidance decision.

That does not mean the case proves that every underlying fairness concern was resolved, or that all possible risks were eliminated. It means the reported system was not progressed into broader deployment. Any assessment of a replacement system or a later recruitment process would require separate evidence.

## Workbook results

The assessment is recorded in the workbook as SYS-003 ([`workbook/`](../workbook/AI_Impact_Risk_Assessment_Workbook_v1.5.xlsx)): four impact assessments, four linked risks and a treatment record. Scores are practice judgments from public reporting, not findings about Amazon.

| Impact assessment | Severity | Likelihood | Score | Linked risk | Basis |
|---|---|---|---|---|---|
| IA-005 Fairness & Non-discrimination | 5 | 5 | 25 (Critical) | RSK-006 Algorithmic bias | Reported |
| IA-006 Individual Rights & Privacy | 4 | 3 | 12 (High) | RSK-007 Data privacy | Assessor hypothesis; no reporting on access controls |
| IA-007 Transparency & Explainability | 5 | 4 | 20 (Critical) | RSK-008 Insufficient transparency or explainability | Assessor assumption from general practice |
| IA-008 Autonomy & Human Agency | 4 | 3 | 12 (High) | RSK-009 Weak human oversight | Conflicting accounts |

Treatment is recorded as Avoid for all four risks, evidenced by the reported abandonment of the project. Residual likelihood is 1 (Rare) because the tool is no longer operated, while residual impact stays at its inherent level because the harm would be as severe if the approach were reused. The fairness risk notes the lesson for replacement systems: editing one biased term does not show that a model is fair.

## Evidence register: known, unknown and illustrative

| Topic | What the public reporting supports | What remains unknown or requires further evidence |
|---|---|---|
| Purpose | Experimental resume review and candidate scoring | Full documented intended-use statement and formal user requirements |
| Training data | Historical resumes over approximately ten years, mostly from men | Dataset composition, sampling, labels, quality and full provenance |
| Reported bias | Examples of penalizing the term "women's" and downgrading some women's colleges | Full testing results, affected population size and all other potential disparities |
| Deployment | Experimental tool; Amazon says its recruiters never used it to evaluate candidates | Detailed environment, access model and operational boundaries |
| Human review | Conflicting accounts: sources say recruiters looked at recommendations but did not rely solely on them; Amazon says the tool was never used to evaluate candidates | Which account describes actual practice, reviewer training, override rates, escalation process and effectiveness of oversight |
| Privacy and security | Resume data was involved | Specific access controls, retention practices, security testing and privacy assessments |
| Closure | Project reportedly abandoned | Internal closure records, residual issues and any subsequent remediation |

## Regulatory caution

The EU AI Act includes rules relevant to certain AI systems used for recruitment and selection. However, this retrospective case study does not establish that the historical experimental tool was within the Act's territorial or material scope, or that the Act applied to it at the time.

Any present-day analysis must consider the specific system, provider and deployer roles, intended purpose, territorial nexus, applicable dates and relevant provisions. A hypothetical classification discussion is not a legal conclusion about Amazon's historical project.

In the workbook the EU nexus is recorded as No and the tier as Not applicable, because the tool was reportedly retired by about early 2017, before the Act existed, and no EU market placement is reported. The workbook notes that a comparable resume-ranking tool offered in the EU today would be screened against the Act's employment pathway.

## Key learning

1. Historical data can encode past organizational patterns and create discriminatory outcomes.
2. Human involvement must be evaluated for quality and authority, not treated as a checkbox.
3. Unknown controls should remain explicit evidence gaps rather than being assumed absent or effective.
4. A risk assessment should separate reported facts from assumptions and illustrative scenarios.
5. Discontinuing a system is a meaningful treatment decision, but it should not be confused with proof that all related organizational risks have disappeared.

## Disclaimer

This case study is an independent educational analysis based on the cited public report. It is not legal advice, a formal audit, a compliance determination or a statement of Amazon's internal governance practices.
