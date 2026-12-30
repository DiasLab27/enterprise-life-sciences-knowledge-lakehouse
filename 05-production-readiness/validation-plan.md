# Validation Plan

## What kind of proof each claim needs

| Proof type | Claims |
|---|---|
| Shown by source documents | Expected OMOP, governance, lineage; components considered |
| Coherent by design | Layering, release switch, idempotency |
| Supported by official documentation | Connectors, SHACL at commit, adapter features |
| Needs a proof of concept | [POC-1 to POC-6](../04-technical-validation/integration-validation.md) |
| Needs a load test | Variant joins, full OMOP rebuild, quality-check duration |
| Needs security validation | Access matrix, penetration test, re-identification exercise |
| Needs operational validation | Restore, erasure, vocabulary rollback, on-call |

## Sequence

| Order | Test | Data | Exit criterion | Blocks |
|---|---|---|---|---|
| 1 | Deployment without secrets | None | POC-1 passed | Everything |
| 2 | Contract and replay | Synthetic | Second delivery changes nothing | Real data |
| 3 | OMOP quality run | Synthetic patients | POC-3 passed | Pilot |
| 4 | Access matrix | Synthetic | All cells behave as designed | Real data |
| 5 | Impact assessment and hosting review | Documents | Signed | Real data |
| 6 | Erasure and linkage drills | Synthetic | POC-5 and POC-6 passed | Real data |
| 7 | Pilot source, side by side with source counts | Real, approved | Reconciled; steward accepts mappings | Second source |
| 8 | Load test | Synthetic 1x and 10x | Window met | Go-live |
| 9 | Penetration test | Production-like | No critical or high finding open | Go-live |
| 10 | Restore drill | Production-like | Objectives met | Go-live |

## Data quality validation

| Check | Method | Acceptance |
|---|---|---|
| Completeness | Source rows = current Silver rows + superseded versions + duplicates removed + rejected rows | Exact |
| OMOP conversion | Every Silver row has at least one OMOP row or one documented exclusion. OMOP rows = sum of mapping targets per Silver row, because one code can map to several concepts | Exact |
| Mapping | Two reviewers on a random sample of 200 mappings | Agreement of 90 % or more |
| Clinical plausibility | Ten sentinel conditions against source prevalence | Difference explained |
| Reproducibility | Rebuild from the release tuple | Equal, or explained |

## Operational acceptance

Operations accepts the platform when two people other than the builders can onboard a synthetic source, handle RB-1 to RB-5, restore a table and rebuild an environment using only the documentation.
