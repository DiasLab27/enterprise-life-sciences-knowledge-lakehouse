# Architecture Alternatives

## Three platform options

| Criterion (weight) | A. Managed lakehouse (selected) | B. Self-hosted open source on Kubernetes | C. PostgreSQL OMOP plus file storage |
|---|---|---|---|
| Fine-grained protection (25) | 5 | 2 | 3 |
| Fit for OMOP (15) | 4 | 3 | 5 |
| Fit for omics volume (15) | 5 | 4 | 1 |
| Operable by a small team (20) | 4 | 1 | 5 |
| Portability (10) | 3 | 5 | 4 |
| Cost at low volume (15) | 3 | 3 | 5 |
| **Weighted score out of 5** | **4.15** | **2.70** | **3.80** |

Scores are architect judgement (E3), not measurements. The computation is weight times score, divided by 100:

| Option | Computation | Result |
|---|---|---|
| A | 125 + 60 + 75 + 80 + 30 + 45 = 415 | 4.15 |
| B | 50 + 45 + 60 + 20 + 50 + 45 = 270 | 2.70 |
| C | 75 + 75 + 15 + 100 + 40 + 75 = 380 | 3.80 |

### Reading

Option C is a serious contender. If omics data stays in files and only clinical data is modelled, PostgreSQL is simpler, cheaper and the best-supported OMOP target. **I would choose C for a clinical-only project under roughly one hundred million rows** (E4, to test). Option A wins because omics is an explicit requirement and because row- and column-level policies must cover clinical and molecular data together.

Option B is the fallback if no managed offer can evidence the hosting certification the organization needs. It would then require an engine that enforces fine-grained policies, which Unity Catalog OSS does not provide today.

## Graph alternatives

| Option | Strength | Weakness | Position |
|---|---|---|---|
| No graph: OMOP `CONCEPT_ANCESTOR` in SQL | Nothing to operate | Covers only OMOP vocabularies | **MVP** |
| Virtual graph (Ontop over Databricks) | No copy, so always consistent | Limited reasoning; warehouse latency and cost | Proof-of-concept candidate |
| Materialised RDF (RML engine and triple store) | Full SPARQL, SHACL, fast traversal | Second store to synchronise | **Phase 4 target** |
| Property graph | Familiar to developers | Weaker fit with OWL and OBO ontologies | Rejected |

The proof of concept compares virtual and materialised on the same competency questions. If the virtual graph answers them within the agreed latency, it wins because it removes a store.
