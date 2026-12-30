# From-Scratch Delivery Playbook

Effort is in person-days for a team of about five. It is an estimate with assumptions (E4): cloud access is available, one clinical source and one omics assay in the MVP, no unusual procurement delay.

| # | Step | Goal and deliverable | Decisions | Depends on | Lead | Main risk | Exit criterion | Effort |
|---|---|---|---|---|---|---|---|---|
| 1 | Discovery | Interviews, source list, volumes | Which study first | Sponsor | Architect | Solution chosen too early | Sponsor signs problem statement | 10 |
| 2 | Business requirements | Prioritised requirements with owners | MVP scope | 1 | Architect | Vague success | Each has an acceptance criterion | 5 |
| 3 | Non-functional requirements | Volumes, freshness, objectives, legal role | Controller or processor | 1 | Architect, DPO | Missing legal answer | Signed values or dated assumptions | 6 |
| 4 | Principles | One page | What we refuse to build | 2, 3 | Architect | Too many principles | Accepted by leads | 2 |
| 5 | Technology evaluation | Scored options, proofs of concept | ADR-001, ADR-003 | 3 | Architect | Tool preference | POC-1 and POC-3 reported | 12 |
| 6 | High-level design | Context, containers, trust zones | ADR-002, ADR-008 | 5 | Architect | Diagram without failure flow | Review board | 6 |
| 7 | Low-level design | Schemas, keys, contracts, roles | Key construction | 6 | Leads | Over-specification | A builder can start | 10 |
| 8 | Security foundation | Threat model, access matrix | Vault custody | 6 | Security | Late involvement | Security approves design | 8 |
| 9 | Landing zone | Subscriptions, region, policies | Region, hosting | 3, 8 | Platform | Certification gap | B-01 evidence | 10 |
| 10 | Identity | Groups, service identities, federation | Role model | 9 | Security | Manual grants | No personal grant | 5 |
| 11 | Networking | Private endpoints, name resolution | Egress rules | 9 | Platform | Underestimated complexity | No public data path | 7 |
| 12 | Infrastructure as code | Modules, state per environment | Ownership of state | 9 | Platform | Drift | Environment rebuilt from Git | 8 |
| 13 | CI/CD foundation | Gates, federated deployment | Promotion rule | 10, 12 | Platform | Secrets in variables | POC-1 repeated | 6 |
| 14 | Data platform foundation | Catalogs, compute policies, Dagster | Compute sizes | 11 to 13 | Data engineering | Over-provisioning | Hello-world asset in three environments | 8 |
| 15 | First end-to-end flow | Synthetic patients to OMOP | Contract format | 14 | Data engineering | Horizontal building by layer | One row traced from file to report | 12 |
| 15a | Linkage | Correspondence table, POC-6 | Linkage domain | 15 | Data owner, data engineering | Ambiguous matches | Share of specimens linked to exactly one person is known | In 15 and 16 |
| 15b | Real-data gate | B-01 to B-06 closed | Allow real data or not | 15a, legal | Data owner, for the controller | Pressure to start early | Signed gate record | Waiting time |
| 16 | MVP | One real clinical source, one assay, one study | Mapping thresholds | 15b | Engineering, steward | Mapping delay | Researcher uses the result | 35 |
| 17 | Quality gates | Six gates active | Blocking level | 16 | Quality lead | Alerts ignored | Injected fault blocked | 8 |
| 18 | Governance | Glossary, owners, request flow | Committee cadence | 16 | Governance | Paper governance | First request handled | 8 |
| 19 | Observability | Indicators, alerts, runbooks | Targets | 16 | Platform | Too many alerts | Each alert has an action | 6 |
| 20 | Scalability validation | Load report | Variant model | 16 | Data engineering | Unrealistic data | 10x result known | 8 |
| 21 | Security validation | Tests and fixes | Accepted risk | 17 to 19 | Security | Late findings | No critical or high | 12 |
| 22 | Industrialisation | Source template, second source | Standardisation level | 17 to 21 | Data engineering | One-off template | Second source uses fewer days than first | 25 |
| 23 | Go-live | Checklist, rollback rehearsal | Go or No-Go | 20 to 22 | Architect | Pressure | [All lines closed](../05-production-readiness/go-no-go-assessment.md) | 6 |
| 24 | Handover | Training, rota | Support hours | 23 | Platform | Builders stay on call | Two others run operations | 8 |
| 25 | Improvement | Quarterly review, graph gate | Next trigger | 24 | Architect | Roadmap by fashion | Decisions based on indicators | Ongoing |

Total to go-live: **about 223 person-days** of direct task effort, or 231 including handover, for two sources and one assay. **This is not the budget.** The team in the [RACI page](team-and-raci.md) has four to five full-time equivalents. Over seven to nine months, that is about 600 to 900 funded person-days. The difference covers waiting for legal and mapping decisions, support, meetings and rework. Effort is not calendar time: the [roadmap](implementation-roadmap.md) shows four to five months to a first MVP result and seven to nine months to go-live, because legal and mapping work are the critical path, not infrastructure.
