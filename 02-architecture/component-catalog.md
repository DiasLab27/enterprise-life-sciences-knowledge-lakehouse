# Component Catalogue

| Component | Responsibility | Owner | Interfaces | State held | Failure effect | Phase |
|---|---|---|---|---|---|---|
| Landing storage | Receive deliveries | Platform | File drop, API pull | Files, short retention | New data delayed | MVP |
| Contract checks | Reject invalid deliveries | Data engineering | Contract document in Git | None | Deliveries wait | MVP |
| Pseudonymisation job | Replace identifiers | Security with data engineering | Vault key operation | None | No promotion to Bronze | MVP |
| Person and specimen linkage | Resolve source identifiers to one master identifier inside an approved linkage domain | Data owner, with security | Correspondence table, manual review queue | Correspondence table in the vault | New specimens stay unlinked | MVP |
| Consent and purpose register | State what each person allows, for which purpose, with a date | Data owner | Table joined by row filters | Consent history | **Reads refused** if missing or older than the agreed limit | MVP |
| Identity vault | Hold keys and re-identification crosswalk | Security | Two-person access | Crosswalk | New persons blocked; reading continues | MVP |
| Databricks and Delta | Transform and store | Platform | SQL, Spark | All tables | Platform unavailable | MVP |
| Unity Catalog | Access, audit, native lineage | Platform, policies by governance | SQL grants, API | Policies | Reads refused | MVP |
| dbt project | SQL transforms and tests | Data engineering | Git | None | OMOP refresh delayed | MVP |
| Mapping registry | Record each code-to-concept decision | Terminology steward | Reviewed table | Mapping history | Last release used | MVP |
| Vocabulary releases | Pinned OHDSI vocabulary | Terminology steward | Bulk load | Versioned tables | Last release used | MVP |
| Data Quality Dashboard | OMOP conformance checks | Data quality lead | R job over SQL | Result tables | Release blocked | MVP |
| Dagster | Order and observe assets | Platform | UI, API | Run metadata in PostgreSQL | No new runs; served data unaffected | MVP |
| OpenMetadata | Catalogue, glossary, cross-tool lineage | Governance | Connectors, API | Metadata | Discovery unavailable; access unaffected | MVP, light |
| RML engine | Produce RDF from tables | Semantic engineer | Mapping documents | None | Graph refresh delayed | Phase 4 |
| Triple store | SPARQL and SHACL validation | Semantic engineer | SPARQL | Graph, rebuildable | Semantic queries unavailable | Phase 4 |

## Single points of failure

| Component | Why it is one | Treatment |
|---|---|---|
| Identity vault key | Losing it breaks pseudonym continuity | Escrowed key copy, restore drill |
| Databricks control plane | Vendor-managed | Accept; data stays readable in Delta |
| Dagster single instance | MVP runs one daemon | Accept in MVP; restart target 30 minutes |
| Terminology steward | One person may hold all mapping knowledge | Second reviewer and written rules |
