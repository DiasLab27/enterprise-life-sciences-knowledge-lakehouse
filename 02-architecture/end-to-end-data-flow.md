# End-to-End Data Flow

## Clinical delivery, nominal case

```mermaid
sequenceDiagram
  autonumber
  participant S as Producer
  participant L as Landing
  participant P as Pseudonymisation
  participant V as Identity vault
  participant B as Bronze and Silver
  participant M as Mapping registry
  participant O as OMOP CDM
  participant Q as Quality gate
  participant C as Catalogue
  S->>L: Delivery with manifest and checksum
  L->>L: Validate contract
  alt invalid
    L-->>S: Rejection report, file quarantined
  else valid
    L->>P: Start by delivery_id
    P->>V: Keyed pseudonym operation
    P->>B: Pseudonymised rows
    B->>B: Clean, type, deduplicate
    B->>M: Look up source codes
    M-->>O: Approved mapping, or concept 0
    O->>Q: Run OMOP checks
    alt blocking failure
      Q-->>O: Keep previous release
    else pass
      Q->>C: Publish release and lineage
    end
  end
```

## Unmapped code

```mermaid
sequenceDiagram
  participant O as OMOP build
  participant M as Mapping registry
  participant T as Terminology steward
  participant R as Second reviewer
  O->>M: New source code, no mapping
  M->>O: concept_id 0, source value kept
  M->>T: Queue ranked by record count
  T->>M: Proposed concept with justification
  M->>R: Review
  R->>M: Approve or reject
  M->>O: Next mapping release rebuilds affected rows
```

No record is dropped because its code is unknown. It stays visible with concept 0, which is the documented OMOP convention.

## Knowledge graph refresh, phase 4

```mermaid
sequenceDiagram
  participant D as Dagster
  participant X as Delta sources
  participant R as RML engine
  participant G as Triple store
  participant A as Alias
  D->>X: Read pinned table versions
  D->>R: Mapping documents, release id
  R->>G: Load into new named graphs
  G->>G: SHACL validation at commit
  alt violation
    G-->>D: Commit refused with report
  else valid
    D->>G: Compare triple counts with source counts
    D->>A: Switch active release
  end
```

## Metadata flow

| Producer | Metadata | Path to catalogue | Status |
|---|---|---|---|
| Unity Catalog | Tables, columns, native lineage | OpenMetadata connector | Documented |
| Dagster | Pipelines and runs | OpenMetadata connector | Documented |
| dbt | Models, tests, descriptions | dbt artefacts | To confirm in proof of concept |
| Mapping registry | Code-to-concept decisions | Custom ingestion | Custom integration |
| RML engine | Table-to-graph lineage | Custom ingestion or OpenLineage event | Custom integration |
