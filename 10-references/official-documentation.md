# Official Documentation

Read on 30 December 2026. Pages change, so check them again before relying on a detail.

| Ref | Subject | Finding used | Link |
|---|---|---|---|
| D-01 | OMOP CDM versions | v5.5 current; tool feature support mostly pending; additive changes | [CDM](https://ohdsi.github.io/CommonDataModel/), [changes](https://ohdsi.github.io/CommonDataModel/cdm55Changes.html) |
| D-01b | OMOP conventions | Concept 0, custom concepts, source values | [Conventions](https://ohdsi.github.io/CommonDataModel/dataModelConventions.html), [custom concepts](https://ohdsi.github.io/CommonDataModel/customConcepts.html) |
| D-02 | Data Quality Dashboard | Kahn framework; accepts v5.2 to v5.5, tested on v5.3 and v5.4 | [DQD](https://ohdsi.github.io/DataQualityDashboard/) |
| D-03 | DatabaseConnector | "Spark" listed; Java 21 recommended | [DatabaseConnector](https://ohdsi.github.io/DatabaseConnector/) |
| D-04 | Unity Catalog OSS | Sandbox project; no groups or service principals | [Repository](https://github.com/unitycatalog/unitycatalog), [authorisation](https://unitycatalog.io/docs/explanation/uc-basics/) |
| D-05 | OpenMetadata | Connectors; ontology features | [Documentation](https://docs.open-metadata.org/) |
| D-06 | GraphDB SHACL | Validation at commit; enable at creation | [SHACL](https://graphdb.ontotext.com/documentation/11.0/shacl-validation.html) |
| D-07 | Morph-KGC | RML; Databricks among sources; pandas-based | [Morph-KGC](https://morph-kgc.readthedocs.io/) |
| D-08 | Ontop | Databricks since 5.0.0 | [Ontop](https://ontop-vkg.org/guide/) |
| D-09 | Clustering | Incompatible with partitioning and Z-order; four keys | [Liquid clustering](https://docs.databricks.com/aws/en/delta/clustering) |
| D-10 | Federated identity | CI/CD providers listed | [Databricks federation](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/auth/oauth-federation) |
| D-11 | Purview | New governance accounts closed; support ends 12 November 2027 | [Connector page](https://learn.microsoft.com/en-us/purview/register-scan-azure-databricks-unity-catalog) |
| D-12 | SSSOM | Mapping provenance fields | [SSSOM](https://mapping-commons.github.io/sssom/) |
| D-13 | Genomic CDM | Self-described prototype | [Repository](https://github.com/OHDSI/Genomic-CDM) |
| D-14 | GDPR | Articles 4, 9 and 89 (33 and 34 cited from the regulation text, to re-read with counsel) | [Art. 4](https://gdpr-info.eu/art-4-gdpr/), [Art. 9](https://gdpr-info.eu/art-9-gdpr/), [Art. 89](https://gdpr-info.eu/art-89-gdpr/) |
| D-15 | European Health Data Space | Application dates | [European Commission](https://health.ec.europa.eu/ehealth-digital-health-and-care/european-health-data-space-regulation-ehds_en) |
| D-16 | FAIR | A1.2 and A2 | [FAIR principles](https://www.gofair.foundation/fair-principles/) |
| D-17 | SNOMED CT | Membership and charging | [SNOMED International](https://www.snomed.org/get-snomed) |
| D-18 | Delta Sharing reference server | Deprecated in favour of OpenSharing Server | [Repository](https://github.com/delta-io/delta-sharing) |

## Read only through search results

French health-data hosting framework dates ([agency](https://esante.gouv.fr/actualites/certification-hds-six-mois-pour-etre-pret)), French research methodology ([authority](https://www.cnil.fr/sites/cnil/files/2024-01/mr-004.pdf)), LOINC licence.

## Not verified

GraphDB free-edition limits and prices. OpenMetadata OpenLineage transport requirements. Dagster integration details. The scope of hosting certificates held by cloud and data-platform vendors.
