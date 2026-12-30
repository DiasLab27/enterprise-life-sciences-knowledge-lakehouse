# Disaster Recovery and Erasure

## Objectives

See the [reliability review](../04-technical-validation/reliability-review.md). They are proposals.

## What must be backed up and what can be rebuilt

| Asset | Strategy | Why |
|---|---|---|
| Vault keys, linkage table and pseudonym crosswalk | Escrowed backup, separate administrators | Cannot be rebuilt |
| `person_id` crosswalk | Second-region copy | Losing it changes every OMOP person identifier |
| Consent and purpose register | Second-region copy, restored with policies | Reads must stay refused without it |
| Suppression list | Second-region copy, restored **before** any data | Prevents erased persons from returning |
| Bronze | Second-region copy | Producers may not be able to resend |
| Mapping registry | Second-region copy and export to Git | Human work |
| Published releases | Second-region copy | Scientific evidence |
| Silver, OMOP, marts | Rebuild | Derived |
| Omics raw files | Second copy or contractual recovery from producer | Volume decides |
| Graph | Rebuild | Derived |
| OpenMetadata database | Daily backup | Glossary and ownership are human work |
| Dagster database | Daily backup | Convenience |

Delta time travel is **not** a backup. It lives in the same storage account and disappears with cleanup.

## Restore order

```mermaid
flowchart LR
  A[Identity and network] --> B[Vault]
  B --> C[Storage and catalogue]
  C --> D[Policies]
  D --> E[Published releases]
  E --> F[Mapping registry]
  F --> G[Pipelines]
  G --> H[Catalogue service]
  H --> I[Graph]
```

Policies come before data. A restore that exposes data without row filters is an incident, not a recovery.

## Erasure order

1. Register the request and block the person in the row filter. The effect is immediate.
   Add the pseudonym to the **suppression list**. It is applied at each ingestion, restore and rollback.
2. Delete from Silver, OMOP releases still served, omics features, live marts and copies in research workspaces.
3. Delete from Bronze, landing and quarantine. Delete raw sequence, alignment and variant files in every storage tier, archive included.
4. Purge table history after the retention window.
5. Destroy the linkage entry, the pseudonym entry in the vault and the `person_id` crosswalk entry. The suppression list keeps only a keyed value, whose retention must be justified in the impact assessment.
6. Let backups expire, and record the date.
7. Refresh aggregate counts in the graph at its next release.
8. Produce a proof with row counts at zero.

Frozen scientific releases need a decision by the data controller, after formal advice from the data protection officer, because research exemptions may apply.

## Drills

Restore a table every month, rebuild the graph every quarter, restore in the second region every year, run erasure with a synthetic person every quarter.
