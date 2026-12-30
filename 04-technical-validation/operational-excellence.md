# Operational Excellence

## Indicators

| Indicator | Definition | Target (E5) | Alert | Runbook |
|---|---|---|---|---|
| Release freshness | Age of last certified OMOP release | 7 days | More than 8 days | RB-1 |
| Delivery success | Valid deliveries / deliveries | 95 % | Two failures in a row per source | RB-2 |
| Record mapping coverage | Mapped records / records | 95 % | Drop above 2 points | RB-3 |
| Unmapped queue age | Median age | 14 days | More than 30 days | RB-3 |
| Lineage completeness | Gold columns with a source | 100 % | Any new column without lineage | RB-4 |
| Access anomalies | Access without active purpose | 0 | Any | RB-5 |
| Cost per source | Tagged spend | Baseline plus 20 % | Exceeded | RB-6 |

An error budget applies to release freshness: after two late releases in a quarter, new onboarding stops until the cause is fixed.

## Runbooks, summary

| ID | Trigger | First three actions |
|---|---|---|
| RB-1 | Late release | Find the blocked asset; check the gate report; decide between fix and previous release |
| RB-2 | Rejected delivery | Read contract report; contact producer; never edit the file |
| RB-3 | Coverage drop | Compare vocabulary and mapping releases; list new codes; pin previous release if systemic |
| RB-4 | Missing lineage | Check connector run; check dbt artefacts; block release if manual code is found |
| RB-5 | Unapproved access | Suspend identity; preserve audit; call the data protection officer |
| RB-6 | Cost overrun | Identify tag; stop idle compute; review last deployment |

## Correlation

`delivery_id` and `release_id` appear in logs, run metadata, table properties and catalogue entries. They link an incident to the files, code and mappings involved.

## Delivery chain

| Stage | Checks |
|---|---|
| Merge request | Contract compatibility, SQL compile, unit tests on synthetic patients, secret and dependency scan |
| Test | Full pipeline on synthetic data, access-matrix test, quality checks |
| Production | Approval by data owner, deployment by federated identity, smoke test |
| Rollback | Previous code image and previous release view. Data is not restored unless it is corrupted |

Terraform manages foundations with one state per environment, encrypted and locked. Databricks jobs and dbt code are deployed by a separate pipeline, so a change in SQL cannot modify the network.
