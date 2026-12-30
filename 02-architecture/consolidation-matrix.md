# Consolidation Matrix

Decisions: KEEP, MERGE, REPLACE, REMOVE, OPTIONAL, DEFER, REQUIRES VALIDATION. "Ops" is operational complexity. V1 to V5 are defined in [architecture consolidation](architecture-consolidation.md).

| Component or decision | Source | Requirement | Purpose | Advantage | Limitation | Ops | Cost | Security | Scalability | Decision | Rationale | Validation |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Object store landing zone | V1, V3 to V5 | FR-001 | Receive deliveries | Decouples sources | Can hold identifiable data | Low | Low | Restricted zone | High | KEEP | Needed for replay | Access test |
| Delta Lake | All | FR-001, FR-006 | ACID tables and versions | Time travel, open format | History must be purged for erasure | Low | Low | Neutral | High | KEEP | Common to every version | Erasure test |
| Spark | V2 implied, brief | NFR-001 | Distributed transforms | Handles omics volumes | Excessive for small vocabularies | Medium | Medium | Neutral | High | KEEP | Used only where volume needs it | Benchmark |
| dbt | V1, V3 to V5 | FR-002 | SQL transforms, tests, docs | Reviewable OMOP logic | Cannot emit RDF | Low | Low | Neutral | Warehouse-bound | KEEP | Scope restricted to SQL | None |
| dbt-based triplification | V3 | FR-007 | Produce RDF | One tool | Not a dbt capability | n/a | n/a | n/a | n/a | REPLACE | RML engine, ADR-006 | Proof of concept |
| Dagster | V1, V4, V5 | OPS-001 | Cross-system orchestration | Asset graph spans Spark, dbt, graph, vocabularies | One more service to run | Medium | Low | Secrets broker needed | Adequate | KEEP | ADR-007 | Failover test |
| Debezium CDC | V1, V3 to V5 | FR-001 | Change capture from PostgreSQL | Low latency, deletes visible | Needs Kafka or equivalent | High | Medium | Broad source rights | High | DEFER | No latency requirement stated | Trigger: need under 24 h |
| Quarantine zone | V1, V3 to V5 | GOV-005 | Isolate rejects | Auditable rejects | Drawn feeding Gold | Low | Low | Same class as source | High | KEEP | Exit is re-ingestion only | Negative test |
| Great Expectations | V1, V3 to V5 | GOV-005 | Validate deliveries | Readable rules | Overlaps dbt tests | Medium | Low | Neutral | Medium | MERGE | Landing contract checks only | None |
| OHDSI Data Quality Dashboard | Review | FR-002, GOV-005 | OMOP conformance checks | Community-standard checks | R toolchain; tested on v5.3 and v5.4 | Medium | Low | Runs in platform | Medium | KEEP (added) | Generic tools do not know OMOP | Databricks run |
| OMOP CDM | V1, V4 | FR-002 | Standard clinical model | Shared analytics | Weak fit for raw omics | Medium | Low | Pseudonymous persons | High | KEEP | ADR-002, version 5.4 | DQD |
| External ontology server | V4, V5 | FR-007 | Terminology API | Hierarchy and synonym API | Extra service, licences | High | Medium | Neutral | Medium | DEFER | OMOP vocabulary tables already cover mapping, ADR-005 | Trigger: two or more API consumers |
| Ontology loader | V3 | FR-007 | Import ontology releases | Versioned inputs | Drawn as a service | Low | Low | Neutral | High | MERGE | Becomes a Dagster asset | None |
| RDF, OWL, SPARQL | V1, V3 to V5 | FR-007 | Semantic queries | Standards | Skills scarce | Medium | Medium | Separate policy surface | Medium | KEEP, gated | Phase 4, ADR-006 | Competency questions |
| GraphDB | V1, V4, V5 | FR-007 | Triple store with SHACL | Validation at commit | SHACL must be enabled at creation; HA edition is commercial | Medium | Licence | Own access model | Medium | REQUIRES VALIDATION | Free-edition limits unverified | Licence and load test |
| SHACL | V1, V3 to V5 | GOV-005 | Graph constraints | Declarative | Not for tables | Low | Low | Neutral | Medium | KEEP, gated | Scope is the graph only | Shape tests |
| OpenMetadata | V1, V4, V5 | GOV-003, GOV-004 | Catalogue, glossary, lineage | Spans all tools | Does not protect data | Medium | Low | Metadata can be sensitive | Adequate | KEEP | ADR-003 | Connector proof |
| Unity Catalog OSS | V3 | SEC-001 | Catalogue and permissions | Open source | Sandbox project, no groups or service principals | High | Low | Insufficient | Unproven | REMOVE | Cannot protect health data, ADR-003 | None |
| Managed Unity Catalog | V2 | SEC-001 | Enforce access | Row filters, masks, audit | Vendor dependency | Low | Included | Strong | High | KEEP | Only true enforcement point | Policy tests |
| Microsoft Purview | V2 | GOV-004 | Enterprise catalogue | Microsoft integration | New governance accounts closed; support ends 12 Nov 2027 | Medium | Medium | Neutral | n/a | REMOVE | Not a viable new dependency | None |
| Marquez | V1, V3 to V5 | GOV-003 | Lineage backend | Simple | Duplicates OpenMetadata | Medium | Low | Neutral | Medium | REMOVE | ADR-004 | None |
| OpenLineage | V1, V3 to V5 | GOV-003 | Lineage event format | Vendor-neutral | Patchy native support | Low | Low | Neutral | High | OPTIONAL | Only for tools without a connector | Connector proof |
| Delta Sharing | All but V2 | FR-005 | External sharing | Open protocol | A copy leaves control | Medium | Egress | High risk for health data | High | DEFER | "Bring analysis to data" first | Legal review |
| GitLab CI and Terraform | V1, V3 to V5 | OPS-002 | Delivery and provisioning | Reproducible | State file is sensitive | Medium | Low | Federated identity | n/a | KEEP | Plus contract gates from V2 | Rebuild test |
| Azure DevOps | V2 | OPS-002 | Delivery | Mature gates | Duplicate of GitLab | n/a | n/a | n/a | n/a | REMOVE | One delivery system | None |
| Person and specimen linkage | Review | FR-004, SEC-002 | Join omics to persons | Makes the core use case possible | Needs an approved scope and correspondence table | High | Medium | Highly sensitive table | High | KEEP (added) | [Low-level design](low-level-design.md) | POC-6 |
| Consent and purpose register | Review | GOV-006 | Feed purpose filters | Policy becomes enforceable | Source unknown | High | Medium | Sensitive | High | KEEP (added) | Row filters read it | POC-5 |
| Kubernetes | V1, V3 to V5 | OPS-002 | Host services | Portable | Heavy for four services | High | Medium | Hardening effort | High | OPTIONAL | Managed containers first | Trigger: more than five services |
| Data contracts | V2 | FR-001 | Producer obligations | Early failure | Needs negotiation | Low | Low | Carries classification | High | KEEP | Merged with landing checks | Contract test |
| Data mesh | V2 | BUS-002 | Domain ownership | Scales with teams | Over-sized for one small team | High | High | Federated risk | High | DEFER | Keep named owners only | Trigger: three autonomous domains |

**Result: 30 decisions.** 16 KEEP (two of them gated to phase 4, three added by the review), 2 MERGE, 1 REPLACE, 4 REMOVE, 2 OPTIONAL, 4 DEFER, 1 REQUIRES VALIDATION.
