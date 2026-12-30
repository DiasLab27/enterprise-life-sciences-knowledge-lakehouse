# Team and RACI

| Role | MVP allocation | Key skill |
|---|---|---|
| Architect and technical lead | 0.6 to 1 | Decisions, trade-offs, stakeholder work |
| Data engineers | 2 | Spark, dbt, orchestration |
| Platform engineer | 0.5 to 1 | Cloud, Terraform, CI |
| Terminology steward | 0.5 | OMOP, SNOMED CT, LOINC |
| Bioinformatician | 0.3 | Assay formats |
| Security and data protection | 0.2 each | Review and approval |
| Semantic engineer | From graph phase | RDF, SHACL |

R responsible, A accountable, C consulted, I informed.

| Activity | Architect | Data eng. | Platform | Steward | Security | DPO | Domain owner | Operations |
|---|---|---|---|---|---|---|---|---|
| Architecture decisions | A/R | C | C | C | C | C | C | I |
| Source contract | C | R | I | C | C | C | A | I |
| Pseudonymisation | C | R | C | I | A | C | I | I |
| Concept mapping | I | C | I | A/R | I | I | C | I |
| Infrastructure | C | I | A/R | I | C | I | I | C |
| Quality thresholds | C | R | I | C | I | I | A | I |
| Study access | I | I | R | I | C | C | A | I |
| Impact assessment | R | C | C | I | R | C (formal advice) | A (for the controller) | I |
| Consent and purpose register | C | R | C | I | C | C | A | I |
| Person and specimen linkage | C | R | I | I | C | C | A | I |
| Go-live | R | C | C | C | C | C | A | C |
| Incident handling | C | R | R | I | C | I | I | A |

## Collaboration rhythm

| Meeting | Frequency | Output |
|---|---|---|
| Delivery review | Weekly | Demonstrated flow, risks |
| Mapping review | Weekly | Approved mappings |
| Architecture review | Every two weeks | ADRs accepted or rejected |
| Access committee | Every two weeks | Study decisions |
| Sponsor review | Monthly | Value, cost, next gate |

Escalation: anyone can stop a release for a privacy concern. The controller's representative lifts the stop, after written advice from the data protection officer. The officer advises and monitors, but does not take the decision, because that would compromise the independence of the role.
