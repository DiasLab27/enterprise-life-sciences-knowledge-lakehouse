# MVP to Enterprise

## Minimum viable architecture

```mermaid
flowchart LR
  S[One clinical source<br/>and one assay] --> L[Restricted landing<br/>contract and pseudonyms]
  L --> B[(Bronze)] --> V[(Silver)]
  V --> O[(OMOP v5.4)]
  V --> X[(Omics features)]
  M[(Mapping registry<br/>and vocabulary)] --> O
  O --> R[Study mart]
  X --> R
  U{{Unity Catalog}} -.-> R
  D[Dagster] -.-> L
  C{{OpenMetadata light}} -.-> R
```

| In | Out, and why |
|---|---|
| Pseudonymisation, linkage, vault, consent register, audit | Never postponed |
| OMOP for the domains needed by one study | Full CDM coverage waits for demand |
| Mapping registry with double review | Never postponed |
| Dagster, dbt, quality dashboard | |
| OpenMetadata with two connectors | Glossary workflow later |
| | Graph, ontology server, CDC, sharing, Kubernetes |

**Value test:** a researcher answers a real question that needs both clinical and molecular data, and can say which releases produced it.

## Extension triggers

| Extension | Trigger | Cost introduced |
|---|---|---|
| Knowledge graph | Three gate conditions | Store, skills, licence |
| Ontology server | Two applications need online terminology | Service |
| CDC | Freshness need below 24 h | Broker and connectors |
| External sharing | Approved agreement and recipient controls | Legal, monitoring |
| Kubernetes | More than five hosted services | Platform team |
| Data mesh | Three domains with their own engineers | Federated governance |

## If the budget is halved

Remove OpenMetadata first and use Unity Catalog descriptions. Then restrict to one assay. Keep the vault, mapping review and quality gates: removing them would save money by removing trust.
