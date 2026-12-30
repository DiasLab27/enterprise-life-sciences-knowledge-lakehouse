# Governance Review

## Who decides

| Decision | Accountable | Forum |
|---|---|---|
| Accept a source | Data owner | Onboarding review |
| Approve a mapping | Terminology steward plus reviewer | Mapping review, weekly |
| Grant study access | Data access committee | Request workflow |
| Upgrade a vocabulary | Terminology steward | Release review |
| Change classification | Data owner, after advice from the data protection officer | Exception review |

## Data contract, conceptual content

| Section | Content |
|---|---|
| Identity | Source, owner, contact role, version |
| Schema | Fields, types, units, allowed values |
| Meaning | Code system and version for each coded field |
| Privacy | Classification, identifiers present, lawful basis reference, consent class |
| Service | Frequency, lateness tolerance, correction rule, notice period for change |
| Quality | Checks and consequence of failure |

A compatible change adds an optional field. An incompatible change needs a new major version and a transition period.

## Data quality plan

| Layer | Question asked | Tool | On failure |
|---|---|---|---|
| Landing | Did the producer keep the contract? | Contract checks | Reject delivery |
| Silver | Is each field valid and unique? | dbt tests | Stop the source |
| OMOP | Does it follow the CDM? | DQD | Keep previous release |
| Mapping | Do we understand the codes? | Registry metrics | Warn, block below threshold |
| Clinical | Does it look like the real population? | Sentinel prevalence | Steward decision |
| Graph | Are statements well-formed? | SHACL | Refuse commit |

## Retention and erasure

| Zone | Retention proposal (E5) |
|---|---|
| Landing | 30 days, then deletion |
| Quarantine | 30 days, same protection as landing |
| Bronze and Silver | Study or legal duration, set per dataset |
| Table history | Short enough to make erasure effective, for example 7 to 30 days |
| Releases | According to publication and ethics rules |
| Audit log | According to security policy, stored apart |

## Assessment

Strong: separation of enforcement and description, mapping provenance, explicit owners. Weak: consent source unknown, no steward named, no policy tested. Data mesh is not adopted. Its useful parts, ownership and contracts, are.
