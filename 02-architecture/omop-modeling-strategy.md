# OMOP Modelling Strategy

## Version

**Target: CDM v5.4, with v5.5 planned.** The OHDSI site states that v5.5 is the current version. It also shows that feature support for v5.5 is not yet released in most tools, and the Data Quality Dashboard documentation says the package supports v5.5 but is currently tested only against v5.3 and v5.4. Version 5.5 adds seven optional fields and three vocabulary-metadata tables and removes nothing, so the later upgrade is additive.

## Where the transformation happens

Silver to Gold, in dbt. Silver keeps the source's own meaning, so a mapping correction rebuilds Gold without touching ingestion. Placing OMOP in Silver, as one earlier version did, would mix two kinds of change that have different owners and different test methods.

## Is OMOP sufficient for omics?

No. OMOP is built around persons, visits and clinical events. The OHDSI genomic extension repository describes itself as a prototype for reference, so it is not a stable foundation.

| Data | OMOP | Outside OMOP |
|---|---|---|
| Diagnosis, drug, laboratory result | Yes | |
| Specimen | `SPECIMEN` | Assay detail |
| Interpreted variant used in care or cohort selection | `MEASUREMENT` or `OBSERVATION` with a genomic concept when one exists | Full call set |
| Raw reads, alignments, matrices | No | Files and omics tables |
| Protein and metabolite abundance | Only when a standard laboratory concept exists | Omics feature table |

## Extension rules

1. Never alter a standard CDM table. Extensions are separate tables with an `ext_` prefix.
2. Each extension row references a CDM key (`person_id`, `specimen_id`, `measurement_id`).
3. OHDSI tools must run with extensions absent. This is tested by running the quality checks on the CDM schema alone.
4. When the standard adds an equivalent, the extension is migrated and retired.

## Core conventions applied

| Situation | Rule |
|---|---|
| No standard concept | `concept_id` 0, source value and source concept retained |
| Local code needing an identifier | Custom concept above 2,000,000,000, non-standard, used only in source-concept fields |
| Unit absent by nature | NULL, not 0 |
| Source values | Kept for quality assurance, not used by standard analytics |
| Observation period | Defined by a written rule for each source, for example first to last contact with a maximum gap. Without it, incidence figures are meaningless |
| Domain routing | The domain of the **standard concept** decides the target table. A source diagnosis code can produce an observation or a measurement |
| Release metadata | `CDM_SOURCE` records CDM version, vocabulary version, source extraction date and release date |

## Open question: French terminologies

French sources use national code systems, such as CIM-10 and CCAM for hospital activity, and UCD or CIP for medicines. Their coverage in the vocabulary release must be checked code by code in the first weeks. Missing mappings go through the [mapping registry](semantic-mapping-strategy.md). I have not verified this coverage.

## Cohort tooling

The tool that researchers use to define cohorts is not selected. OHDSI tools must be tested on this SQL engine before any promise is made (UNVERIFIED).

## Relational and RDF: different jobs

| | OMOP tables | RDF graph |
|---|---|---|
| Unit of meaning | A clinical event for a person | A statement between entities |
| World assumption | Closed: missing usually means not recorded in this database | Open: missing means unknown |
| Best at | Cohorts, statistics, incidence | Hierarchies, cross-ontology links, dataset discovery |
| Person-level data | Yes, controlled | No |

The bridge is the OMOP `concept_id` and its original vocabulary code, exposed as an identifier in the graph. A question that needs both runs in two steps: the graph returns a list of concepts, then SQL builds the cohort under Unity Catalog control.

## Quality control

| Level | Check |
|---|---|
| Structural | OHDSI Data Quality Dashboard conformance, completeness and plausibility checks |
| Mapping | Coverage by record and by distinct code, share reviewed, share mapped to a non-equivalent target |
| Clinical | Prevalence of ten sentinel conditions compared with the source system |
| Reconciliation | Row counts source to Silver to OMOP, with each loss explained |

A database can pass the first line and still be clinically wrong. That is why lines two to four exist.
