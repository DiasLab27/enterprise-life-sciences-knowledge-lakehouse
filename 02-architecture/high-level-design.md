# High-Level Design

This is the **recommended target architecture**. It has not been deployed.

## Container view

```mermaid
flowchart TB
  SRC[Producers] --> LZ
  subgraph RZ[Restricted zone]
    LZ[Landing storage]
    CC[Contract checks]
    PS[Pseudonymisation job]
    IV[(Identity vault<br/>separate keys and admins)]
    LK[Person and specimen<br/>linkage]
    QZ[(Quarantine)]
    LZ --> CC --> LK --> PS
    LK <--> IV
    PS <--> IV
    CC -- rejected --> QZ
  end
  CON[(Consent and<br/>purpose register)] -.-> UC
  subgraph LH[Lakehouse, managed Databricks and Delta]
    BR[(Bronze)]
    SI[(Silver)]
    MAP[(Mapping registry)]
    VOC[(Vocabulary releases)]
    OM[(Gold OMOP CDM)]
    OX[(Gold omics features)]
    MT[(Gold research marts)]
    BR --> SI
    SI --> OM
    SI --> OX
    MAP --> OM
    VOC --> OM
    VOC --> MAP
    OM --> MT
    OX --> MT
  end
  PS --> BR
  subgraph KG[Phase 4, semantic layer]
    RML[RML engine]
    GDB[(Triple store<br/>with SHACL)]
    RML --> GDB
  end
  ONT[Public ontologies] --> GDB
  VOC --> RML
  CUR[(Curated assertions<br/>and dataset metadata)] --> RML
  UC{{Unity Catalog<br/>enforces access}} -.-> LH
  OMD{{OpenMetadata<br/>catalogue and lineage}} -.-> LH
  OMD -.-> KG
  DAG[Dagster] -.-> RZ
  DAG -.-> LH
  DAG -.-> KG
  MT --> WS[Research workspaces]
  OM --> WS
  GDB --> SQ[SPARQL users]
```

Solid arrows are data. Dotted arrows are control or metadata. Quarantine has no outbound data arrow: a corrected delivery re-enters through landing.

## Why each container exists

| Container | Requirement | If removed |
|---|---|---|
| Identity vault | SEC-002, GOV-001 | Analysts and administrators could re-link data |
| Linkage | FR-004 | Omics specimens cannot be joined to OMOP persons |
| Consent register | GOV-006 | Purpose filters have nothing to read |
| Bronze | FR-006 | No replay after a mapping correction |
| Silver | FR-001 | Cleansing and semantics become untestable together |
| Mapping registry | FR-002, GOV-003 | No provenance for a concept assignment |
| Vocabulary releases | FR-006 | Results change silently when a vocabulary changes |
| OMOP CDM | FR-002, FR-003 | No interoperability |
| Omics features | FR-004 | Molecular data is forced into a clinical model |
| Unity Catalog | SEC-001, GOV-006 | Permissions are documented but not applied |
| OpenMetadata | GOV-003, GOV-004 | No cross-tool discovery |
| Dagster | OPS-001 | No ordering across Spark, dbt, vocabularies and graph |
| Triple store | FR-007 | Ontology queries limited to SQL hierarchies. This is acceptable for the MVP |

## Security and trust boundaries

```mermaid
flowchart LR
  subgraph T0[Untrusted: producers]
    A[Source delivery]
  end
  subgraph T1[Restricted: identifiable]
    B[Landing and pseudonymisation]
    V[(Identity vault)]
  end
  subgraph T2[Controlled: pseudonymous]
    C[Bronze to Gold]
  end
  subgraph T3[Project: purpose-limited]
    D[Research workspace]
  end
  subgraph T4[Open knowledge]
    E[Graph without persons]
  end
  A -- mutual auth, scan, contract --> B
  B -- keyed pseudonym only --> C
  B <-- separate role and key --> V
  C -- row filter, mask, purpose --> D
  C -- aggregates and metadata only --> E
  D -- reviewed export only --> X[Outside]
```

## Deployment view

```mermaid
flowchart TB
  subgraph EU[EU cloud region, certified hosting to be evidenced]
    subgraph NET[Private network]
      DBX[Databricks workspaces: dev, test, prod]
      CT[Managed containers:<br/>Dagster, OpenMetadata and its search engine,<br/>triple store]
      PG[(Managed PostgreSQL<br/>service metadata)]
    end
    ST[(Object storage<br/>private endpoints)]
    KMS[Key management]
    VAULT[Isolated vault subscription]
    LOG[Central audit log]
  end
  GIT[GitLab CI] -- federated identity --> DBX
  GIT -- federated identity --> CT
  DBX --> ST
  DBX --> KMS
  CT --> PG
  DBX --> LOG
  VAULT --> LOG
  ST -- replicated backup --> DR[(Second EU region)]
```

The reference mapping uses Azure. Equivalents: ADLS Gen2 to S3, Key Vault to KMS and Secrets Manager, Container Apps to ECS. Logical design is unchanged.

## Failure and recovery

```mermaid
flowchart TD
  F[Asset fails] --> T{Cause}
  T -- transient --> R[Retry with backoff, maximum three]
  T -- contract or quality --> Q[Quarantine, notify owner]
  T -- bad mapping release --> M[Pin previous mapping release]
  T -- graph shape violation --> G[Commit refused, old graph stays live]
  Q --> N[New delivery through landing]
  M --> RB[Rebuild affected OMOP partitions]
  R --> OK[Resume downstream]
  N --> OK
  RB --> OK
```

See [reliability review](../04-technical-validation/reliability-review.md) for objectives and residual risk.
