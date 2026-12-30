# Requirements

Requirements are reworded from an anonymised source ([SRC-LS-001](../10-references/anonymized-source-inventory.md)). "Explicit" means stated in the source. "Inferred" means I derived it, and it must be confirmed in discovery.

## Functional

| ID | Requirement | Origin | Priority |
|---|---|---|---|
| FR-001 | Build and optimise ETL/ELT pipelines from collection to scientific use | Explicit | Mandatory |
| FR-002 | Implement and evolve the OMOP Common Data Model | Explicit | Mandatory |
| FR-003 | Make systems interoperable and analyses standardised | Explicit | Mandatory |
| FR-004 | Support genomic, transcriptomic, proteomic and metabolomic data | Explicit | Mandatory |
| FR-005 | Serve analytical and scientific teams | Explicit | High |
| FR-006 | Make a published result reproducible from versioned inputs | Inferred | High |
| FR-007 | Support discovery through ontologies | Inferred | Medium |

## Governance

| ID | Requirement | Origin | Priority |
|---|---|---|---|
| GOV-001 | Governance practices aligned with GDPR | Explicit | Mandatory |
| GOV-002 | FAIR data principles | Explicit | Mandatory |
| GOV-003 | Develop and document data lineage | Explicit | Mandatory |
| GOV-004 | Data cataloguing | Explicit | High |
| GOV-005 | Shared quality standards | Explicit | High |
| GOV-006 | Enforce consent, purpose and use restrictions | Inferred | High |

## Security

| ID | Requirement | Origin | Priority |
|---|---|---|---|
| SEC-001 | Protect health and genetic data at rest, in transit and in use | Inferred | Mandatory |
| SEC-002 | Limit re-identification risk | Inferred | High |
| SEC-003 | Use hosting that meets applicable health-data hosting rules | Inferred | Mandatory where applicable |

## Non-functional and operational

| ID | Requirement | Origin | Priority |
|---|---|---|---|
| NFR-001 | Scale to omics volumes | Inferred | High |
| NFR-002 | Optimised pipeline performance | Explicit | High |
| NFR-003 | Run on a mainstream cloud, without dependence on one specific provider | Explicit (any of three accepted) | Medium |
| NFR-004 | Recover from failure within agreed objectives | Inferred | High |
| OPS-001 | Orchestrated, dependency-aware execution | Explicit | High |
| OPS-002 | Reproducible, tested deployment | Inferred | High |
| OPS-003 | Operational observability | Inferred | High |

## Business

| ID | Requirement | Origin | Priority |
|---|---|---|---|
| BUS-001 | Shorten the path from data to research result | Explicit | Mandatory |
| BUS-002 | Remain operable by a small, autonomous team | Explicit (small agile structure) | High |

## Unknowns that change the design

| Unknown | Why it matters | Default used here |
|---|---|---|
| Data volumes and growth | Compute sizing, storage tiering | Parameterised model, no figure claimed |
| Role: controller, processor or both | Contracts, hosting rules, erasure workflow | Both roles must be supported |
| Whether data is identifiable on arrival | Placement of pseudonymisation | Assume identifiable |
| Country of the data subjects | Applicable research and hosting law | European Union, with France as the strictest case examined |
| Existing cloud | Landing zone | Azure reference mapping, AWS equivalents listed |

See the [traceability matrix](../04-technical-validation/requirements-traceability.md).
