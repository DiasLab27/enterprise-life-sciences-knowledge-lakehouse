# Integration Validation

Sources are listed in [official documentation](../10-references/official-documentation.md) (consulted 30 December 2026). "Documented" does not mean tested by the author.

| Source | Target | Mechanism | Supported configuration | Version | Authentication | Format | Failure handling | Security | Reference | Status | Proof of concept |
|---|---|---|---|---|---|---|---|---|---|---|---|
| Dagster | Databricks | Job trigger through API | Integration library | Pin at build | Federated service principal | JSON | Retry, idempotent run key | Start-only rights | To read | UNVERIFIED | POC-1 |
| dbt | Databricks | dbt-databricks adapter | Delta tables, liquid clustering configuration | Clustering since 1.6.2 | Service principal | SQL | Transactional per model | Schema-scoped | D-09 | DOCUMENTED SUPPORT | None |
| Unity Catalog | OpenMetadata | Connector | Database connector listed as production | 2.1.x docs | Service principal | API | Re-run | Metadata only | D-05 | DOCUMENTED SUPPORT | POC-2 |
| Dagster | OpenMetadata | Connector | Pipeline connector listed as production | 2.1.x docs | Token | API | Re-run | Internal network | D-05 | DOCUMENTED SUPPORT | POC-2 |
| OpenLineage event | OpenMetadata | Connector | Listed as production; transport requirements not read | 2.1.x docs | To confirm | Events | Buffer | Internal network | D-05 | CONDITIONALLY SUPPORTED | POC-2 |
| Mapping registry | OpenMetadata | Custom job | None | n/a | Service principal | API | Re-run | No codes about persons | n/a | CUSTOM INTEGRATION REQUIRED | POC-2 |
| OMOP on Databricks | Data Quality Dashboard | R through DatabaseConnector | "Spark" listed as platform; Java 21 recommended | DQD 2.9.1, tested on CDM 5.3 and 5.4 | Service principal | JDBC | Re-run | Runs inside platform | D-02, D-03 | CONDITIONALLY SUPPORTED | POC-3 |
| Delta tables | Morph-KGC | RML mapping | Databricks listed as source | To pin | Service principal | SQL to RDF | Rebuild named graph | No person tables granted | D-07 | DOCUMENTED SUPPORT | POC-4 |
| Databricks | Ontop | Virtual graph | Databricks since 5.0.0 | 5.5.0 | Service principal | JDBC | Query error | Uses warehouse policy identity | D-08 | DOCUMENTED SUPPORT | POC-4 |
| RDF files | GraphDB | Transactional load | SHACL validated at commit if enabled at repository creation | 11.0 docs read | Service account | RDF | Commit refused | No persons | D-06 | DOCUMENTED SUPPORT | POC-4 |
| GitLab CI | Databricks | Federated identity | GitLab listed among CI/CD providers | Current | OIDC | Token | Fail closed | No stored secret | D-10 | DOCUMENTED SUPPORT | POC-1 |
| dbt | RDF | None | dbt does not output RDF | n/a | n/a | n/a | n/a | n/a | n/a | NOT SUPPORTED | None |
| Consent register | Unity Catalog row filter | Filter function reading a register table | Own design; managed row filters, masks and audit pages to read | Current | Service principal | SQL | Refuse when missing or stale | No researcher access to the register | To read | UNVERIFIED | POC-5 |
| Gold OMOP | Cohort tool | To be selected | OHDSI tools on this engine to test | n/a | Named identity | SQL | n/a | Row filters must apply | To read | UNVERIFIED | POC-3 |
| Unity Catalog OSS | Row-level protection | None found | No such privilege in the pages read | 0.8.0 | n/a | n/a | n/a | n/a | D-04 | UNVERIFIED | None, removed |

## Proofs of concept

| ID | Question | Success | Decision if it fails |
|---|---|---|---|
| POC-1 | Can CI deploy and Dagster start a job without a stored secret? | No long-lived secret in any system | Time-limited secret in a vault, risk accepted formally |
| POC-2 | Does the catalogue show lineage from delivery to OMOP column? | One full path visible, including mapping release | Unity Catalog lineage plus registry query |
| POC-3 | Does the quality dashboard run on Databricks within the release window? | Complete run, results stored in Delta | Port priority checks to dbt |
| POC-4 | Is a graph needed, and which kind? | Five competency questions; latency agreed with users | Stay on SQL hierarchies |
| POC-5 | Does a withdrawn person disappear everywhere? | No row or file in live tables, history, raw files, quarantine, marts or research copies; still absent after a restore | Block production |
| POC-6 | Can specimens be linked to persons across a clinical and an omics source? | Share of specimens linked to exactly one OMOP person, agreed with the study owner | Start with one source that already holds both identifiers |
