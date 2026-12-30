# Life Sciences Lakehouse: Architecture on One Page

> Independent design study. This is a **target**: nothing here has been deployed or load-tested. Volumes are examples chosen for sizing.

**Reading time.** Two minutes: sections 1 and 2. Ten minutes: the whole page. Each section links to the detailed documents.

## 1. Context

A Life Sciences Organization wants its researchers to combine hospital records, laboratory results and omics data (genes, RNA, proteins, metabolites).

| Today | Consequence |
|---|---|
| Each hospital uses its own codes | Two patient groups cannot be compared without manual translation |
| Clinical and molecular data live in separate systems | Linking a gene to a disease starts with weeks of preparation |
| The origin of a value is not recorded | A published result may be impossible to reproduce |
| Health and genetic data are sensitive | Access is either blocked or too wide |

**The goal:** turn each delivery into research data that is standardised, protected, traceable and reproducible, with a team small enough to be realistic.

**Not known yet:** real volumes, hosting certification, and where patient consent is recorded. The design says what each answer would change.

## 2. The solution

![Platform architecture: hospital, laboratory and omics sources enter a restricted zone where identity is replaced, then flow through Bronze, Silver and Gold tables to research workspaces, under Unity Catalog and OpenMetadata](02-architecture/diagrams/platform-architecture.png)

**In plain words.** Files arrive in a locked area. The platform checks them, replaces the patient's identity with a code, then stores the data. It translates local medical codes into an international standard (OMOP). Each study receives its own fixed release. If a check fails, researchers keep the previous release.

**For a technical reader**

| Part | Responsibility |
|---|---|
| Dagster | Runs and records every step, across tools |
| Restricted zone | Contract checks, person–specimen link, pseudonyms by keyed hash. No human access by default |
| Databricks and Delta Lake | Bronze (as received, pseudonymised), Silver (clean, source meaning), Gold (published) |
| dbt | Transformations and field tests |
| Mapping registry | Which local code became which standard concept, who approved it and why |
| Unity Catalog | **Enforces** access on every query |
| OpenMetadata | **Explains** the data: glossary, owners, search. It grants no access |

### Follow one laboratory result

![One laboratory result followed through six steps, with the check applied at each step, who can read it, three kinds of lineage and the erasure process](02-architecture/diagrams/record-journey.png)

The most dangerous error here is silent: a wrong code translation gives a wrong scientific result and no error message. That is why a mapping is a reviewed decision with two approvals.

## 3. Why these choices

### Scalability

| Choice | Why | Limit and proof needed |
|---|---|---|
| Size the platform on variants, not patients | With example inputs, 100,000 patients give 50 million clinical rows, but only 1,000 sequenced specimens give 4 **billion** variant rows | Replace the example inputs during discovery |
| Omics tables outside OMOP, linked by specimen | Clinical tables stay small and standard. Molecular tables can grow alone | The link must be proven on real sources (POC-6) |
| Separate compute for ingestion, OMOP build and research | A heavy research query cannot delay a release | Load test before go-live |

**Where it stops.** At 100 times the example volume, one row per variant and specimen is no longer sensible: 400 billion rows. Variants and genotypes must then be stored separately. The first real bottleneck comes earlier, and it is human: experts reviewing mappings.

Details: [scalability review](04-technical-validation/scalability-review.md), [performance review](04-technical-validation/performance-review.md)

### Robustness

| Choice | Why | Limit and proof needed |
|---|---|---|
| One schema per release | Delta updates one table at a time. A schema per release stops a study from mixing old and new tables | Uses more storage |
| Quality gates before publication | A bad delivery stops before researchers see it | Thresholds must be agreed with data stewards |
| Identity replaced **before** Bronze | Fewer copies contain direct identifiers | The key becomes critical: separate vault and administrators |
| Restore policies before data | A restored table without its filters would be a data leak | Restore drill in a second region |

Proposed recovery objective for research access: back within 8 hours, with at most 24 hours of data to replay. It has not been tested.

Details: [reliability review](04-technical-validation/reliability-review.md), [recovery and erasure](05-production-readiness/disaster-recovery.md)

### Cost

| Choice | Why | Limit and proof needed |
|---|---|---|
| Remove or defer at least six services | Each service needs upgrades, monitoring and skills. In a small programme, people cost more than infrastructure | Saving not quantified: no baseline exists |
| Start with one source and one study | Real usage replaces guesses before the budget grows | Pilot of four to five months |
| Automatic stop, budget alerts and cost tags | Idle research compute is an easy waste to avoid | Unit costs known after the pilot |

This page gives no total price, because volumes are unknown. The [FinOps review](04-technical-validation/finops-review.md) gives the formulas.

### Optimisation

| Choice | Effect |
|---|---|
| Incremental clinical build by person and date, when volume requires it | Avoids recalculating unchanged patients |
| Broadcast the vocabulary in mapping joins | Its size does not grow with patients, so the join stays cheap |
| Cluster variants and split work by chromosome | Queries read less data |
| Review the most frequent codes first | The best return on scarce expert time |

## 4. What I considered and did not choose

| Alternative | Why not here | When it is the better answer |
|---|---|---|
| PostgreSQL with OMOP | Too limited for billions of variants | **Clinical data only, under about 100 million rows.** Simpler and cheaper |
| Self-hosted open source on Kubernetes | Heavy to operate; weaker fine-grained protection | No managed offer has the required hosting certification |
| Knowledge graph from day one | No proven question needs it yet | See extensions |

Scores and sensitivity: [architecture alternatives](02-architecture/architecture-alternatives.md)

## 5. Possible extensions

Each extension has a condition, so the platform grows only when there is a need.

| Extension | What it adds | Condition |
|---|---|---|
| Knowledge graph (RDF and SHACL) | Questions across diseases, genes and datasets | Five written questions that SQL cannot answer reasonably, a product owner and a semantic engineer |
| Ontology server | Online code validation for applications | Two or more applications need it |
| Change data capture | Fresher data | A source is needed in under 24 hours |
| External data sharing | Collaboration with partners | A signed legal agreement for a named recipient |
| Newer OMOP version | Additional clinical and genomic fields | OHDSI tools support and test it |
| Machine learning on study releases | Reproducible training data | Purpose and consent allow it |

## 6. Honest status

| Question | Answer |
|---|---|
| Is it running? | No. Design readiness 3.5 out of 5, operational readiness 0.8 out of 5 (self-assessed) |
| Requirements covered by the design | 70 % of 25, by [this method](04-technical-validation/requirements-traceability.md) |
| Biggest risks | Hosting certification, wrong mappings, re-identification from genetic data |
| First proofs | Deployment without stored secrets, full OMOP quality run, erasure of a synthetic person |
| Can it go to production? | **Not yet.** See the [blockers](05-production-readiness/production-blockers.md) |

## Go deeper

[High-level design](02-architecture/high-level-design.md) · [OMOP strategy](02-architecture/omop-modeling-strategy.md) · [Security review](04-technical-validation/security-review.md) · [Decisions](03-architecture-decisions/README.md) · [Roadmap](06-delivery-strategy/implementation-roadmap.md)

Product names and logos belong to their owners and are used only to identify the technologies.
