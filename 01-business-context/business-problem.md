# Business Problem

## Context

A Life Sciences Organization wants to accelerate medical research and precision medicine by making scientific, clinical and omics data (genomics, transcriptomics, proteomics, metabolomics) usable across teams. Its users are researchers, biologists, bioinformaticians and data scientists.

## What blocks value today

The source material describes the mission, not the current platform. The table separates what is stated from what I infer.

| Problem | Consequence | Basis |
|---|---|---|
| Data arrives from many systems in many formats (CSV, JSON, Parquet, ORC, Avro, Excel, PostgreSQL, change streams) | Each study repeats the same integration work | E1, SRC-LS-002 to 006 |
| Codes are local to each source | Two cohorts cannot be compared without manual mapping | E3, inferred from the OMOP requirement in SRC-LS-001 |
| Provenance is incomplete | A result cannot be reproduced or audited | E3, inferred from the lineage requirement |
| Health and genetic data carry legal and ethical restrictions | Access is either blocked or granted too widely | E3, inferred from the GDPR requirement |
| Omics files do not fit a clinical relational model | Molecular and clinical data stay in separate silos | E3 |

## The decision to be made

The organization does not need "a data lake". It needs a repeatable way to turn a source delivery into a data asset that is **standardised, traceable, access-controlled and reproducible**, at a cost a small team can operate.

## Scope

| In scope | Out of scope |
|---|---|
| Ingestion, pseudonymised storage, OMOP standardisation, omics feature tables, quality, lineage, catalogue, controlled access | Primary clinical care systems, diagnostic decision support |
| Knowledge graph over public ontologies and curated scientific assertions (gated, phase 4) | Person-level data in the graph |
| Research workspaces | Medical-device certification |

## Users and what they need

| User | Job to be done | Platform answer |
|---|---|---|
| Clinical data scientist | Build a cohort with standard concepts | OMOP CDM schema plus cohort tables |
| Bioinformatician | Join variants or expression to phenotypes | Omics feature tables keyed by pseudonymous specimen |
| Biologist | Find which datasets concern a disease or gene | Catalogue search, later graph queries |
| Data steward | Know what is unmapped, by whom it was mapped, and why | Mapping registry and quality dashboard |
| Data protection officer | Prove who accessed what, under which purpose | Access policies, audit log, purpose register |

Next: [requirements](requirements.md) and [success criteria](success-criteria.md).
