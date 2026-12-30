# Compliance Matrix

C compliant by design, P partially compliant, E evidence missing.

| Theme | Requirements | Position | Reservation |
|---|---|---|---|
| Pipelines | FR-001, OPS-001 | C | To be built |
| OMOP and interoperability | FR-002, FR-003 | C | Mapping quality depends on a steward |
| Omics | FR-004 | P | Proteomics and metabolomics metadata to detail with users |
| Serving | FR-005 | C | User tests |
| Reproducibility | FR-006 | P | Rebuild drill; effect of erasure |
| Ontology discovery | FR-007 | P | SQL hierarchies first |
| FAIR, catalogue, quality | GOV-002, GOV-004, GOV-005 | C | Thresholds to agree |
| GDPR, lineage, consent | GOV-001, GOV-003, GOV-006 | P | Impact assessment, custom semantic lineage, consent source |
| Data protection | SEC-001, SEC-002 | P | Tests |
| Hosting | SEC-003 | E | Certificates |
| Scale, performance, portability, recovery | NFR-001 to NFR-004 | P | Volumes and drills |
| Delivery and observability | OPS-002, OPS-003 | C | To be built |
| Business outcome | BUS-001 | P | Baseline |
| Team size | BUS-002 | C | Skills plan |

Totals match the [traceability matrix](../04-technical-validation/requirements-traceability.md): 11 compliant, 13 partial, 1 without evidence.
