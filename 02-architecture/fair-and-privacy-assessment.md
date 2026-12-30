# FAIR and Privacy Assessment

This is an architecture assessment, not legal advice. Legal conclusions belong to the data protection officer and counsel.

## FAIR does not mean open

Principle A1.2 explicitly allows an authentication and authorisation procedure, and A2 asks that metadata remain accessible even when data is not. The platform therefore publishes **metadata**, and controls **data**.

| Principle | Mechanism | Gap |
|---|---|---|
| Findable | Persistent dataset identifier, catalogue entry required for release | External identifier scheme to choose |
| Accessible | Documented request procedure, standard protocols | Turnaround depends on the access committee |
| Interoperable | OMOP, public ontologies, declared assay metadata | Omics metadata standard to select per assay |
| Reusable | Licence, consent class, provenance and quality report per release | Needs producer cooperation |

## Applicable rules

| Rule | Why it may apply | Architectural effect | Certainty |
|---|---|---|---|
| GDPR Art. 9 | Genetic and health data are special categories | Lawful basis and exception recorded per dataset | High if EU persons |
| GDPR Art. 4(5) | Pseudonymised data can still be attributed with additional information, so it remains personal data | No "anonymous" label on pseudonymised tables | High |
| GDPR Art. 89 | Research safeguards | Minimisation and pseudonymisation by design | High for research |
| GDPR Art. 35 | Large-scale special-category processing | Impact assessment before production | High |
| French health-data hosting certification | Hosting certain health data for third parties | Evidence that the hosting chain is certified under the second framework version; the transition ended 16 May 2026 | To confirm: depends on role and data origin |
| French research reference methodologies | Reuse of health data for research | Study registration; a data warehouse follows a separate regime | To confirm |
| European Health Data Space | Secondary use of electronic health data | In force since March 2025; secondary-use rules start for most categories in March 2029 and for others such as genomic data in March 2031 | Prepare, not yet applicable |
| Medical-device rules | Only if software supports diagnosis | Out of scope by design | Low |

## Controls

| Risk | Control | Limit |
|---|---|---|
| Direct identification | Keyed pseudonym before Bronze; vault with separate administrators | Protects against outsiders and analysts, not collusion |
| Re-identification by rare traits | Small-count suppression, generalised dates and locations, no free-text release | Genomes are identifying in themselves. **Pseudonymising a genome does not make it anonymous** |
| Use beyond consent | Consent and purpose attributes joined in row filters | Needs a reliable consent source |
| Withdrawal of consent | Exclusion from new releases, erasure workflow | Past published analyses follow the ethics decision |
| Export | Research workspace without direct download; reviewed export | Screenshots cannot be prevented |
| Administrator access | Just-in-time elevation, audit to a separate account | Residual trust in the cloud provider |

## Consent enforcement

```mermaid
flowchart LR
  C[(Consent and purpose register)] --> F{{Row filter}}
  U[User with approved project] --> F
  D[(Gold data)] --> F
  F -- purpose matches --> R[Rows returned]
  F -- otherwise --> N[No rows]
```

The filter reads the current register at query time for live tables. Frozen releases contain only persons eligible at the release date, and a withdrawal creates a new release.
