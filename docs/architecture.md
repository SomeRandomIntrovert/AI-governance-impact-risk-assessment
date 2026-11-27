# Architecture and Assessment Flow

The diagram below describes the **conceptual governance lifecycle** represented by this portfolio project. It is not a technical architecture of an AI model, nor a reproduction of the proprietary workbook's internal design.

```mermaid
flowchart TD
    A["AI system context<br/>Purpose • ownership • data • users"] --> B["Impact assessment<br/>Affected people • potential consequences"]
    B --> C["Risk scenarios<br/>Cause • event • consequence"]
    C --> D["Risk evaluation<br/>Evidence • rationale • uncertainty"]
    D --> E["Treatment decision<br/>Avoid • reduce • share • accept"]
    E --> F["Governance controls<br/>Applicability • implementation • evidence"]
    F --> G["Monitoring and reporting<br/>Review • incidents • change"]
    G -->|"New evidence or material change"| A
    G -->|"Control issue or emerging risk"| C
```

## How to read the flow

1. **Understand the system** before judging its risks.
2. **Identify impacts** on people, groups, organizations and other relevant stakeholders.
3. **Describe risk scenarios** that could lead to those impacts.
4. **Evaluate risks** using approved criteria, with a recorded rationale and evidence.
5. **Select a response** that is consistent with authority, risk appetite and legal obligations.
6. **Review relevant controls**, distinguishing applicability from implementation and effectiveness.
7. **Monitor and revisit** the assessment as systems, evidence and operating conditions change.

## Important distinction

This is an iterative governance process, not a mandatory one-way sequence. An incident, control failure or regulatory change may trigger a focused review at any stage. A dashboard or completed workbook is an aid to oversight; neither is proof of compliance or effective governance.
