# Knowledge Graph Lifecycle

## Entry gate

The graph is **not** part of the MVP. The source requirements ask for OMOP, lineage and governance; the graph is my addition from earlier designs. It is built only when all three conditions hold:

1. At least five competency questions are written by scientists and cannot be answered reasonably with OMOP vocabulary tables.
2. A named product owner will use the answers.
3. A semantic engineer is available for operation, not only for construction.

Example competency question: "Which datasets contain expression data for genes associated with any subtype of a given disease, according to a named ontology release?"

## Content

| Named graph | Source | Person-level? |
|---|---|---|
| `ontology/<name>/<release>` | Public ontology file | No |
| `concept/<vocabulary release>` | OMOP concepts and codes | No |
| `assertion/<release>` | Curated gene, variant and disease statements with citation | No |
| `dataset/<release>` | Catalogue description, assay types, consent class, counts above a disclosure threshold | No |

## Who produces RDF

An RML engine reads versioned Delta tables with declarative mapping documents. Morph-KGC documents Databricks among its sources and is the first candidate. dbt prepares the input tables and stops there.

## Consistency with Delta

| Rule | Mechanism |
|---|---|
| Delta is authoritative | No manual edit in the triple store |
| A graph release names its inputs | Release metadata lists each Delta version |
| No half-loaded graph is visible | Load new named graphs, validate, then switch the active release |
| Drift is detected | Entity and relation counts compared after each build |
| Staleness is explicit | The release date is returned with query results |

This gives **release consistency**, not transactional consistency. There is always a delay, and it is stated.

## Updates, corrections, deletions

The default is a full rebuild per named graph, because a rebuild cannot leave orphan triples. An incremental path is considered only if rebuild time exceeds the agreed window. A correction in Delta appears at the next release. Person erasure does not reach the graph, because no person is stored there; aggregate counts are refreshed at the next release.

## SHACL

GraphDB documents that shapes are checked when a transaction commits and that a violation raises an exception. It also states that SHACL support must be enabled **when the repository is created**. This becomes a provisioning requirement. Typical shapes: each gene has one identifier from the agreed authority, each assertion has a citation and date, each dataset has an owner and a consent class.

## Rebuild drill

Delete the test repository, recreate it from pinned Delta versions and ontology files, and compare counts and competency-question answers. Success proves that the graph is disposable. The drill runs before go-live and every quarter.
