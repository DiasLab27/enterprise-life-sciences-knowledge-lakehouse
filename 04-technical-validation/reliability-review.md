# Reliability Review

## Delivery guarantees

| Step | Guarantee | Mechanism |
|---|---|---|
| Landing to Bronze | At least once, deduplicated | `delivery_id` checksum |
| Bronze to Silver | Idempotent | Merge on business key and sequence |
| Silver to OMOP | Repeatable | Pinned vocabulary, mapping and code |
| OMOP publication | All or nothing for a study | One schema per release; the study is bound to it |
| Delta to graph | Consistent per release | New named graph, SHACL, alias switch |

Delta gives atomicity per table, not across a schema. The CDM has many tables, so each release has its own schema. This stops a study reading new `PERSON` with old `MEASUREMENT`. Moving a study to a new release is an explicit change of schema, decided by the study, and not a silent switch. A concurrent-reader test must confirm it.

## Proposed objectives (E5)

| Service | Availability target | RPO | RTO |
|---|---|---|---|
| Research access to Gold | 99.5 % in working hours | 24 h | 8 h |
| Ingestion | Best effort, 24 h tolerance | Last delivery (replay) | 24 h |
| Identity vault | 99.9 % | 0 for keys | 4 h |
| Catalogue | 99 % | 24 h | 24 h |
| Graph | 99 % | Rebuild | 24 h |

## Dependency behaviour

| Unavailable | Still works | Stops |
|---|---|---|
| A producer | Everything; freshness alert | That source |
| Vault | Reading and analysis | New ingestion |
| Dagster | Reading and analysis | New runs |
| OpenMetadata | Reading and access control | Discovery |
| Databricks | Nothing interactive | All processing; files remain in storage |

Retries are limited to three with exponential backoff, and only for transient errors. Quality failures are never retried automatically, because the data would be the same.
