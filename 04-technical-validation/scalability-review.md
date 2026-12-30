# Scalability Review and Capacity Plan

No volume was provided. This page gives a model and thresholds, not a claim of capacity.

## Model

| Symbol | Meaning | Source |
|---|---|---|
| P | Persons | Discovery |
| E | Clinical events per person | Discovery |
| S | Sequenced specimens | Discovery |
| V | Variants stored per specimen | Pipeline choice (all sites or variants only) |
| b | Bytes per stored row after compression | Measure |

Clinical rows = P × E. Variant rows = S × V. Table size = rows × b.

### Illustration with invented inputs (E4)

| Scenario | P | E | Clinical rows | S | V | Variant rows |
|---|---|---|---|---|---|---|
| Nominal | 100,000 | 500 | 50 million | 1,000 | 4 million | 4 billion |
| x10 | 1,000,000 | 500 | 500 million | 10,000 | 4 million | 40 billion |
| x100 | 10,000,000 | 500 | 5 billion | 100,000 | 4 million | 400 billion |

**Lesson:** the clinical part remains modest. Omics variant rows dominate even at small sample counts. Sizing the platform from the number of patients alone would be wrong.

## What changes with scale

| Component | Nominal | x10 | x100 |
|---|---|---|---|
| Clinical OMOP | Full or incremental rebuild | Incremental by person and date | Incremental, dedicated warehouse |
| Variant storage | One row per specimen variant | Clustering, partition of work by chromosome | **Redesign:** store variant catalogue and genotypes separately, or use a specialised format |
| Mapping join | Broadcast vocabulary | Same | Same, vocabulary size does not grow with patients |
| Quality checks | Full | Full nightly, subset per run | Sample plus incremental |
| Dagster | One instance | Per-source concurrency limits | Separate queues |
| Knowledge graph | Not affected by patients | Same | Same |

## Bottlenecks in probable order

1. **Human mapping review.** It does not scale with compute.
2. Variant table shuffle on specimen joins.
3. Source extraction windows.
4. Quality-check duration on wide OMOP tables.

## Workload isolation

Ingestion, OMOP build, research and catalogue use separate compute. A research query cannot delay a release. Each has a budget and an automatic stop.
