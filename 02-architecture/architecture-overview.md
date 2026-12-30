# Architecture Overview

## In one paragraph

Deliveries land in a restricted zone, where contracts are checked and identities are replaced by pseudonyms. Bronze stores the pseudonymised delivery unchanged. Silver holds clean, source-shaped tables. Gold publishes three products: an OMOP CDM database, omics feature tables, and research marts. Managed Unity Catalog decides who can read what. OpenMetadata explains what exists and where it came from. In phase 4, a knowledge graph is built from public ontologies and curated assertions, never from person-level records.

## Principles

| Principle | Consequence in the design |
|---|---|
| Privacy before persistence | Pseudonymisation happens before Bronze |
| One enforcer, one explainer | Unity Catalog enforces; OpenMetadata documents |
| Standards at the boundary | OMOP is a published contract, not an internal staging format |
| Never lose the source | Source codes, units and values travel beside standard concepts |
| Derived stores are disposable | Graph and marts can be rebuilt from Delta |
| Every version is an input | Vocabularies, mappings, code and data all carry a release identifier |
| Add a component when a trigger fires | CDC, ontology server, sharing and Kubernetes are deferred |

## System context

```mermaid
flowchart LR
  subgraph Producers
    EHR[Clinical systems]
    LAB[Laboratory systems]
    SEQ[Sequencing and omics platforms]
    TRI[Clinical trial exports]
  end
  VOC[OHDSI vocabulary releases]
  ONT[Public ontologies]
  IDP[Identity provider]
  P((Life Sciences<br/>Knowledge Lakehouse))
  subgraph Users
    DS[Data scientists]
    BIO[Biologists and bioinformaticians]
    ST[Data stewards]
    DPO[Data protection officer]
  end
  EHR --> P
  LAB --> P
  SEQ --> P
  TRI --> P
  VOC --> P
  ONT --> P
  IDP --> P
  P --> DS
  P --> BIO
  ST <--> P
  P --> DPO
```

## Layer responsibilities

| Layer | Contains | Does | Must not do |
|---|---|---|---|
| Restricted landing | Files as delivered, possibly identifiable | Contract check, malware scan, pseudonymisation | Be readable by analysts |
| Bronze | Pseudonymised copy of each delivery, append-only | Preserve for replay, add delivery metadata | Correct or map values |
| Silver | Typed, deduplicated, source-shaped tables; omics files registered with checksums | Cleansing, unit parsing, keys, current and historical state | Apply OMOP semantics |
| Gold OMOP | OMOP CDM v5.4 schema with a results schema | Standard concepts, source values; mapping reference in an extension table | Hold data OMOP cannot express |
| Gold omics | Variant, expression, protein and metabolite features | Link to specimen and person pseudonyms | Copy raw sequence files |
| Gold marts | Study-ready datasets with a release identifier | Purpose-limited projection | Become the only copy of logic |
| Knowledge graph (phase 4) | Ontologies, curated assertions, dataset descriptions | Semantic discovery | Contain person-level data |

Details: [high-level design](high-level-design.md), [low-level design](low-level-design.md), [data flow](end-to-end-data-flow.md).
