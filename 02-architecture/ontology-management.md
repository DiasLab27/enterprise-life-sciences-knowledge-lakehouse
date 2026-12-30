# Ontology and Vocabulary Management

## Two different supplies

| | OMOP standardised vocabularies | Biomedical ontologies |
|---|---|---|
| Examples | SNOMED CT, LOINC, RxNorm as packaged by OHDSI | MONDO, HPO, Gene Ontology, other OBO ontologies |
| Used for | Mapping codes in SQL | Graph navigation and discovery |
| Stored in | `vocabulary` schema in Delta | Triple store named graphs, one per release |
| Phase | MVP | Phase 4 |

This distinction removes the need for an external ontology server in the MVP. The mapping work needs `CONCEPT`, `CONCEPT_RELATIONSHIP` and `CONCEPT_ANCESTOR`, which are tables. See [ADR-005](../03-architecture-decisions/ADR-005.md).

## What an ontology server would add

A terminology API: search with synonyms, hierarchy expansion, value-set expansion and code validation for applications. It is worth operating when at least two applications need that API online. It does not store patient data, does not decide mappings and does not replace the mapping registry.

## What the catalogue does and does not do

OpenMetadata 2.1 documents ontology support, including releases, SPARQL over a release, and an RDF projection that relies on Apache Jena Fuseki. I still do not treat it as a full ontology registry: licence tracking, OMOP vocabulary deltas and mapping impact analysis remain in the process below. This limit must be tested, not assumed.

## Release process

```mermaid
flowchart LR
  N[New release published] --> S[Stage beside current]
  S --> D[Compute difference]
  D --> I[Impact: mappings, cohorts, records]
  I --> R{Steward review}
  R -- approve --> T[Rebuild OMOP in test]
  T --> Q[Quality comparison]
  Q --> P[Pin new release in production]
  R -- reject --> K[Keep current release]
```

| Difference | Action |
|---|---|
| Concept deprecated with a replacement | Propose replacement, require review when the relation is not equivalence |
| Concept deprecated without replacement | Return records to the unmapped queue |
| Domain change (for example, observation to measurement) | Rebuild both target tables |
| New, more precise concept | Optional refinement, never automatic |

## Licences

| Source | Position | Action |
|---|---|---|
| SNOMED CT | France is listed as a member of SNOMED International, and use in member territories is free of charge | Register as required; check each non-member location |
| LOINC | Described as free of charge with a notice requirement; the licence page itself could not be read | Legal check of current text |
| MONDO and OBO ontologies | Licence varies by ontology | Record licence per named graph |
