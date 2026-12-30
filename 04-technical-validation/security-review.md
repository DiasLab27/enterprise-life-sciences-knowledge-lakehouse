# Security Review and Threat Model

## Position

The design is coherent for zero-trust access inside one platform. Its main unresolved items are **hosting evidence, consent source and penetration testing**.

## STRIDE by trust boundary

| Boundary | Threat | Scenario | Control | Residual |
|---|---|---|---|---|
| Producer to landing | Spoofing | False producer sends data | Mutual authentication, allow-listed sender | Low |
| Producer to landing | Tampering | File changed in transit | Checksum in a separate manifest | Low |
| Producer to landing | Denial of service | Oversized or malformed archive | Size limits, isolated parser | Medium |
| Landing to Bronze | Information disclosure | Identifier hidden in free text | Free text blocked by default; detection scan | **High** until tested |
| Vault | Elevation of privilege | Administrator re-links persons | Two-person rule, separate subscription, alert on each use | Medium |
| Bronze to Gold | Repudiation | "I did not query this" | Named identities, audit in a separate account | Low |
| Gold to workspace | Information disclosure | Small cohort identifies a person | Minimum count, reviewed export | Medium |
| Catalogue | Information disclosure | Dataset name reveals a rare disease group | Restricted metadata class | Medium |
| CI/CD | Tampering | Malicious dependency | Pinned dependencies, signed images, inventory of components | Medium |
| Graph endpoint | Denial of service | Unbounded SPARQL query | Time and result limits | Low |

## Access model

| Role | Restricted | Core | Product |
|---|---|---|---|
| Ingestion service | Write | Write Bronze | None |
| Data engineer | None | Read and write in dev and test; read by elevation in prod | None by default |
| Steward | None | Mapping tables | OMOP aggregates |
| Researcher | None | None | Approved study only |
| Platform administrator | No data grant | No data grant | No data grant |
| Metastore administrator | Separate, temporary role; can grant itself access, so every use raises an alert | Same | Same |

Role defines the task. Attributes (study, purpose, consent class) define the rows. Unity Catalog applies both.

## Key points often missed

- "No data grant" does not mean "cannot". A metastore administrator can grant itself rights. The role is separate, temporary, approved by two people and monitored outside the platform.
- A vendor or its parent company may be subject to the law of a country outside the EU. EU storage does not settle this question. It is risk R-13 and needs a legal opinion.

- An unkeyed hash of a national or hospital identifier can be reversed by enumeration. The design uses a keyed function.
- Table history and backups contain deleted persons until they are purged. Erasure includes both.
- Row filters and masks interact with sharing. The documentation states that a shared asset protected by such policies can be shared only by a privileged owner and that recipients see it in full. This supports the decision to defer sharing.
- A prompt-injection threat exists only if a language model proposes mappings. The model would receive codes and labels, never records, and has no write permission.

## Incident response

| Event | First action | Notify |
|---|---|---|
| Suspected disclosure | Revoke identity, preserve logs | Controller and data protection officer immediately. The controller has 72 hours after becoming aware to notify the authority, unless a risk to persons is unlikely (GDPR Art. 33). Persons are informed if the risk is high (Art. 34) |
| Vault key exposure | Disable key, stop ingestion | Security lead, data protection officer |
| Over-permissive grant | Remove, query audit since the grant date | Data owner |

## Required tests before production

Access-matrix test, penetration test, secret scan, restore of the vault key, erasure drill, re-identification exercise by a team that did not build the platform.
