# Requirements Traceability

Coverage is at **design level**. "Fully addressed" means a mechanism and an acceptance criterion exist, not that it has run. Evidence codes are defined in [assumptions](../10-references/assumptions.md).

| ID | Requirement | Origin | Priority | Component | Mechanism | Business value | Coverage | Evidence | Remaining gap | Acceptance criterion | Validation |
|---|---|---|---|---|---|---|---|---|---|---|---|
| FR-001 | Pipelines end to end | Explicit | Mandatory | Dagster, Spark, dbt | Idempotent assets by delivery | Repeatable onboarding | Fully | E1, E3 | None at design | Same delivery run twice gives identical tables | Replay test |
| FR-002 | OMOP | Explicit | Mandatory | Gold OMOP, mapping registry | dbt from Silver | Standard cohorts | Fully | E2, E3 | Not built | No unexplained blocking check | DQD |
| FR-003 | Interoperability | Explicit | Mandatory | OMOP, vocabularies | Standard concepts plus source values | Cross-source studies | Fully | E2 | Depends on mapping quality | A standard cohort runs on two sources unchanged | Cohort test |
| FR-004 | Four omics types | Explicit | Mandatory | Omics schema | Files plus feature tables | Molecular and clinical join | Partially | E3 | Proteomics and metabolomics metadata not detailed | One dataset per type loaded and linked | Pilot |
| FR-005 | Serve scientists | Explicit | High | Workspaces, marts | Purpose-limited access | Faster access | Fully | E3 | User tests | Three users complete a task unaided | Usability test |
| FR-006 | Reproducibility | Inferred | High | Release tuple | Five pinned versions | Credible publication | Partially | E3 | Rebuild from Bronze not tested; erasure changes past inputs | Rebuilt release has equal checksums or explained differences | Rebuild drill |
| FR-007 | Ontology discovery | Inferred | Medium | OMOP hierarchy, later graph | SQL first, SPARQL later | Better search | Partially | E3 | Gate not passed | Five competency questions answered | POC-4 |
| GOV-001 | GDPR practice | Explicit | Mandatory | Vault, policies, audit | Privacy by design | Lawful operation | Partially | E2, E3 | Impact assessment missing | Signed assessment | DPO review |
| GOV-002 | FAIR | Explicit | Mandatory | Catalogue, metadata | Metadata open, data controlled | Reuse | Fully | E2, E3 | Identifier scheme | 100 % of releases have required metadata | Catalogue check |
| GOV-003 | Lineage | Explicit | Mandatory | UC, Dagster, registry, OpenMetadata | Three lineage types | Audit and impact | Partially | E2, E3 | Semantic lineage is custom | Any OMOP row traced to file and mapping | Trace test |
| GOV-004 | Catalogue | Explicit | High | OpenMetadata | Connectors | Findability | Fully | E2 | Connector proof | All Gold tables have owner and description | POC-2 |
| GOV-005 | Quality standards | Explicit | High | Contracts, dbt, DQD | Gates per layer | Trust | Fully | E2, E3 | Thresholds to agree | Failed gate blocks release | Fault injection |
| GOV-006 | Consent and purpose | Inferred | High | Row filters, register | Policy at query time | Ethical use | Partially | E3 | Source of consent unknown | Withdrawn person absent from next release | Withdrawal drill |
| SEC-001 | Protect sensitive data | Inferred | Mandatory | Network, keys, UC | Defence in depth | Risk reduction | Partially | E3 | No penetration test | No critical finding open | Security test |
| SEC-002 | Re-identification | Inferred | High | Vault, suppression | Separation, minimum counts | Protect persons | Partially | E3 | Residual genomic risk | Attack simulation reviewed | Privacy test |
| SEC-003 | Certified hosting | Inferred | Mandatory where applicable | Hosting chain | Contract evidence | Legal operation | Insufficient evidence | E2 | Provider scope unknown | Certificates reviewed by counsel | Legal review |
| NFR-001 | Omics scale | Inferred | High | Spark, clustering | Elastic compute | Growth | Partially | E3 | No volumes | Benchmark at 1x and 10x | Load test |
| NFR-002 | Performance | Explicit | High | Incremental models | Rebuild affected partitions | Fresh data | Partially | E3 | No baseline | Agreed window met at p95 | Benchmark |
| NFR-003 | Portability | Explicit | Medium | Delta, SQL, RML | Open formats | Exit option | Partially | E3 | Policies not portable | Tables read by a second engine | Exit test |
| NFR-004 | Recovery | Inferred | High | Backup, rebuild | Restore order | Continuity | Partially | E3 | Never drilled | Objectives met in a drill | DR test |
| OPS-001 | Orchestration | Explicit | High | Dagster | Asset graph | Fewer manual steps | Fully | E3, E6 | Integration page not read | Backfill one source without others | Backfill test |
| OPS-002 | Delivery | Inferred | High | GitLab CI, Terraform | Gated promotion | Safe change | Fully | E1, E3 | Not built | Environment rebuilt from Git | Rebuild test |
| OPS-003 | Observability | Inferred | High | Logs, asset checks | Indicators and alerts | Fast diagnosis | Fully | E3 | Targets to agree | Each alert has a runbook | Game day |
| BUS-001 | Faster research | Explicit | Mandatory | Whole flow | Reusable products | Shorter studies | Partially | E4 | No baseline | Lead time measured before and after | Value review |
| BUS-002 | Small team | Explicit | High | Managed services | Deferred components | Affordable operation | Fully | E3 | Skills in OMOP | Run effort within agreed budget | Quarterly review |

## Coverage calculation

Fully addressed counts 1, partially 0.5, insufficient evidence 0. All 25 requirements are in the denominator.

| Status | Count | Points |
|---|---|---|
| Fully | 11 | 11.0 |
| Partially | 13 | 6.5 |
| Insufficient evidence | 1 | 0.0 |
| **Total** | **25** | **17.5, that is 70 %** |

This 70 % measures **design coverage**. Verified operational coverage is 0 %, because nothing has been executed.
