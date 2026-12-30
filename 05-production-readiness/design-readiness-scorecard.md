# Design Readiness Scorecard

Scale: 0 absent, 1 identified, 2 partly designed, 3 coherent design, 4 detailed design with validation criteria, 5 implemented and proven. Weights reflect the source requirements, where OMOP, governance and lineage dominate.

| Dimension | Weight | Score | Why | Evidence missing | Next level needs |
|---|---|---|---|---|---|
| Functional fit | 12 | 4 | Every mandatory requirement has a mechanism | User confirmation | Pilot |
| Architecture quality | 10 | 4 | Clear layers, few services, ADRs | External review | Implementation |
| Scalability | 7 | 3 | Model and thresholds | Volumes | Benchmark design with real inputs |
| Performance | 6 | 3 | Protocol defined | Baseline | Same |
| Reliability | 8 | 3 | Release switch, replay, objectives | Drill plan accepted by operations | Tested restore |
| Security | 14 | 3 | Trust zones, threat model | Hosting evidence, network detail | Reviewed low-level security design |
| Governance and lineage | 18 | 4 | Roles, contracts, three lineage types | Consent source | Working trace |
| Data quality and mapping | 10 | 4 | Six gates, mapping registry | Agreed thresholds | DQD run |
| FinOps | 4 | 2 | Formulas and levers only | Prices and volumes | Costed MVP |
| Observability | 4 | 3 | Indicators and runbooks | Agreed targets | Alerts tested |
| DevOps | 4 | 3 | Stages and state separation | Repository standards | Pipeline proof |
| Delivery feasibility | 3 | 3 | Phased plan | Real team | Named staff |

Weighted score: (48 + 40 + 21 + 18 + 24 + 42 + 72 + 40 + 8 + 12 + 12 + 9) / 100 = 346 / 100 = **3.5 out of 5**.

Meaning: coherent enough to fund a pilot, not detailed enough to build every part. See [operational readiness](production-readiness-scorecard.md), which is a different question.
