# Architecture Differentiators

| Differentiator | Usual approach | This design | Proof to ask for |
|---|---|---|---|
| Mapping as a governed asset | Mapping spreadsheet or code | Versioned registry with author, reviewer and reason | Trace one value |
| OMOP at the edge | OMOP as staging format | Published product | Correct a mapping without re-ingestion |
| Omics boundary | Everything in OMOP, or no link | Specimen link and explicit extension rules | Run OHDSI tools without extensions |
| Graph with an entry gate | Graph in the first diagram | Five questions and an owner first | Read the questions |
| No person in the graph | Policy duplicated in the graph | Rule by construction | Query for persons |
| One enforcer | Several governance tools | One product in the query path | Deny test |
| Components removed openly | Tool accumulation | [Matrix](../02-architecture/consolidation-matrix.md) with reasons | Challenge any row |
