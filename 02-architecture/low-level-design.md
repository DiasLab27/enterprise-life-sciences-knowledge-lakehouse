# Low-Level Design

Conceptual detail only. Nothing on this page is executable.

## Catalogue layout

| Catalog | Schemas | Readers |
|---|---|---|
| `restricted_<env>` | `landing`, `quarantine` | Ingestion service principal only |
| `core_<env>` | `bronze`, `silver_<source>`, `mapping`, `vocabulary` | Engineers, stewards |
| `product_<env>` | `omop_cdm_<release>`, `omop_results_<release>`, `omics`, `mart_<study>` | Approved researchers, by purpose |

`<env>` is dev, test or prod. Dev and test hold synthetic data only.

## Keys and identity

| Key | Construction | Property |
|---|---|---|
| `person_pseudo_id` | Keyed hash (HMAC) of the master identifier and the linkage domain, key held in the vault | Not reversible without the key. An unkeyed hash is rejected because identifiers can be enumerated |
| `person_id` (OMOP integer) | Surrogate from a persistent crosswalk on `person_pseudo_id` | Stable across rebuilds |
| `specimen_id` | Surrogate from source specimen and person pseudonym | Joins omics to OMOP |
| `delivery_id` | Source, delivery date, content checksum | Idempotency key |

### Person and specimen linkage

Clinical and omics sources often name the same person differently. If each source had its own key scope, no specimen could ever join an OMOP person. The rule is therefore:

1. The key scope is a **linkage domain**: one approved study programme, with its legal basis and its list of sources.
2. Inside the restricted zone, a linkage step resolves each source identifier to one master identifier, using an approved correspondence table. Uncertain matches go to manual review.
3. The keyed hash is computed on the master identifier. The correspondence table stays in the vault.
4. Sources outside an approved linkage domain keep separate scopes. Their persons are **not** counted together, because the same person could appear twice.

POC-6 measures the result: the share of specimens linked to exactly one OMOP person.

## Idempotency, late data and corrections

| Case | Behaviour |
|---|---|
| Same file delivered twice | Same checksum, so the delivery is skipped and logged |
| Partial re-run | Silver merge on business key and source sequence, so the result is unchanged |
| Late record | Merged by event date; affected OMOP partitions are recomputed |
| Correction | New Bronze row; Silver closes the previous version; OMOP reflects the current state |
| Deletion or erasure | Tombstone by `person_pseudo_id`, propagated in dependency order (see [disaster recovery and erasure](../05-production-readiness/disaster-recovery.md)) |
| Unexpected new column | Kept in a rescue field, contract alert raised, no automatic promotion to Silver |
| Type change or missing column | Delivery rejected |

## Release identifiers

A published mart records five identifiers: the list of `delivery_id` values, the OMOP vocabulary release, the mapping registry release, the code commit and the container image digest. Together they form the **reproducibility tuple**.

A rebuild re-reads those deliveries from append-only Bronze. Delta table versions are not used, because history is purged for retention and erasure. If a person was erased since the release, the rebuild differs, and the difference is recorded as a count with its reason. A release that must live for years is copied to a protected release schema.

Each CDM release is built in **its own schema**, `omop_cdm_<release>`, and a study is bound to one release schema. A reader therefore never sees half of a release. An alias to the current release is offered for exploration only, because switching many views is not documented as one atomic operation.

## Row provenance

Standard OMOP tables have no field for a mapping identifier. Provenance is kept in an extension table, `ext_event_provenance`:

| Field | Meaning |
|---|---|
| CDM table name and event identifier | The OMOP row |
| `delivery_id` and source row key | Where it came from |
| Mapping identifier and mapping release | Which decision produced the concept |

This table is large: one row for each event and mapping. Its size is part of the load test.

## Omics handling

| Artefact | Storage | Exposed as |
|---|---|---|
| Raw sequence and alignment files | Object storage, registered with checksum, archived tier after processing | Reference only |
| Variant calls | Files plus a normalised variant table (assembly, chromosome, position, reference, alternate, sample) | Partition-free table clustered by assembly, chromosome, position |
| Expression, protein, metabolite matrices | Long-format feature table with assay, platform, normalisation method, unit | Joined through `specimen_id` |
| Clinically interpreted finding | OMOP `MEASUREMENT` or `OBSERVATION` | Standard OMOP tools |

The genome assembly is a mandatory column. Two variants without a common assembly must never be joined.

## Table maintenance

New Gold tables use liquid clustering rather than partitioning with Z-order; the two are documented as incompatible. OMOP event tables cluster on `person_id` and the event date, within the documented limit of four keys.

## dbt scope

| In dbt | Not in dbt |
|---|---|
| Silver to OMOP SQL, OMOP to marts, tests, documentation | File ingestion, pseudonymisation, RDF production, vocabulary download, omics parsing |
