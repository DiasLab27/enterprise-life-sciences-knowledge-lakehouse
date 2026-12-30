# Architecture Consolidation

Five earlier diagrams were compared. No version is treated as "the latest therefore the best". The five states required by the study are kept distinct:

| State | Meaning | Where |
|---|---|---|
| Original | What the author's five diagrams show | This page |
| Consolidated | What survives comparison | [Consolidation matrix](consolidation-matrix.md) |
| Recommended target | Consolidated design plus corrections from the review | [High-level design](high-level-design.md) |
| Minimum viable | Smallest useful subset | [MVP to enterprise](../06-delivery-strategy/mvp-to-enterprise.md) |
| Optional extensions | Added only when a trigger fires | Same page |

**Corrections proposed by this review are not presented as original decisions.** They are marked "review" below.

## Version-by-version reading

### V1, dual-flow lakehouse (SRC-LS-002)

- **Content:** Dagster, landing zone, quarantine, Bronze, then two parallel flows. Classic: Silver to SQL Gold. Semantic: OMOP Silver to a graph Gold. OpenMetadata, OpenLineage and Marquez on the side. Delta Sharing to consumers.
- **Strong idea:** relational and graph consumers are recognised as different.
- **Problems:** the quarantine zone has an arrow into Gold, so rejected data could be published. Marquez has an arrow into the graph although it holds only metadata. OMOP feeds only the graph, so SQL users never receive it.

### V2, data product platform (SRC-LS-003)

- **Content:** domain teams, Git repositories, CI and CD with contract validation and policy-as-code, three environments, managed Unity Catalog, Purview, Bronze/Silver/Gold.
- **Strong idea:** the only version with a real delivery chain, environment isolation and an enforcement point.
- **Problems:** no OMOP, no terminology, no omics specifics. Two governance tools with overlapping lineage and policy boxes.

### V3, ontology-driven platform (SRC-LS-004)

- **Content:** ontology loader and synonym service, dbt-based triplification, Gold as an RDF graph, Unity Catalog OSS holding "ontology definitions", SPARQL endpoint.
- **Strong idea:** ontologies are treated as versioned inputs; semantic consumers have their own endpoint.
- **Problems:** dbt compiles SQL and does not produce RDF. Unity Catalog OSS is not an ontology registry. Gold is only a graph, which excludes SQL and machine-learning users.

### V4, corrected lakehouse with OMOP (SRC-LS-005)

- **Content:** numbered ingestion steps, OMOP with dbt and GraphDB in a single box, enrichment by an external ontology server (SNOMED CT, LOINC, MONDO).
- **Strong idea:** OMOP becomes central, and terminology is an explicit dependency.
- **Problems:** Silver is drawn inside ingestion, before landing and Bronze. One box merges a relational model, a SQL tool and a triple store.

### V5, enrichment-service variant (SRC-LS-006)

- **Content:** like V4 with Gold and an enrichment service, and no Silver layer.
- **Strong idea:** quality and quarantine sit clearly before Bronze promotion.
- **Problems:** no Silver means mapping, cleansing and business shaping happen in one step, which cannot be tested or replayed separately.

## Contradictions across versions

| Topic | Versions disagree on | Resolution |
|---|---|---|
| Place of OMOP | Silver (V1), Gold-like (V4), absent (V2, V3, V5) | Gold, as a published standard: [ADR-002](../03-architecture-decisions/ADR-002.md) |
| Catalogue | OpenMetadata, Unity Catalog OSS, managed Unity Catalog, Purview | One enforcer, one catalogue: [ADR-003](../03-architecture-decisions/ADR-003.md) |
| Lineage store | OpenMetadata and Marquez together | OpenMetadata only: [ADR-004](../03-architecture-decisions/ADR-004.md) |
| RDF production | dbt (V3), unspecified (V1, V4, V5) | Declarative RML engine: [ADR-006](../03-architecture-decisions/ADR-006.md) |
| CI/CD | GitLab (four versions), Azure DevOps (V2) | GitLab CI, keeping V2's gates |
| Runtime | "Databricks / Kubernetes" without choice | Managed Databricks for data, containers for the few services: [ADR-001](../03-architecture-decisions/ADR-001.md) |

## What no version contained (review)

1. **Pseudonymisation and identity separation.** No diagram shows where identity is removed.
2. **Consent and purpose control.**
3. **Mapping governance:** unmapped, ambiguous and superseded mappings.
4. **Omics storage** distinct from OMOP tables.
5. **Erasure propagation** through Delta history, derived tables and the graph.
6. **Consistency rule** between Delta tables and the graph.
7. **Recovery objectives** and any restore procedure.

These seven additions account for most of the difference between the consolidated and recommended architectures.
