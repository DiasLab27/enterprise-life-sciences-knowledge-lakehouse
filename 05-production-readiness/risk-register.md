# Risk Register

P and I are probability and impact, from 1 to 5. Level is P × I: 15 and above Critical, 10 to 14 High, 5 to 9 Medium, below 5 Low. Values are judgement.

| ID | Risk | P | I | Level | Mitigation | Owner | Residual |
|---|---|---|---|---|---|---|---|
| R-01 | Hosting chain lacks the required certification | 3 | 5 | Critical | Legal and contract check before any real data; self-hosted fallback | Sponsor, for the controller | Medium |
| R-02 | Direct identifiers hidden in free text reach Bronze | 4 | 4 | Critical | Block free text, detection scan, manual sample | Security lead | Medium |
| R-03 | Wrong mappings produce wrong science | 3 | 5 | Critical | Double review, sentinel prevalence, impact query | Terminology steward | Medium |
| R-04 | Genomic re-identification | 3 | 5 | Critical | Controlled workspace, no export, stricter policy | Data owner, for the controller | High, accepted only by committee |
| R-05 | Erasure misses a copy | 3 | 4 | High | Ordered propagation, POC-5 | Data engineering lead | Low |
| R-06 | No terminology steward available | 3 | 4 | High | Fund the role before the second source | Sponsor | Medium |
| R-07 | Vault key lost | 1 | 5 | Medium | Escrow, yearly drill | Security lead | Low |
| R-08 | Graph built without users | 3 | 3 | Medium | Entry gate | Product owner | Low |
| R-09 | OHDSI tools fail on Databricks | 2 | 4 | Medium | POC-3; port priority checks | Data quality lead | Low |
| R-10 | Cost overrun from full rebuilds | 3 | 3 | Medium | Impact estimate, approval, budgets | Platform lead | Low |
| R-11 | Vendor dependency for policies | 3 | 3 | Medium | Policies as code, exit test | Architect | Medium |
| R-12 | Tool version drift | 4 | 2 | Medium | Pinned versions, half-yearly review | Platform lead | Low |
| R-13 | Access from outside the EU by a vendor or its parent company | 3 | 4 | High | Legal analysis of the hosting chain, customer-managed keys, vendor access on approval and logged, self-hosted fallback | Sponsor, for the controller | Medium |
| R-14 | Specimens cannot be linked reliably to persons | 3 | 4 | High | POC-6 before the MVP, manual review of uncertain matches | Data owner | Medium |

Four critical risks are open. Each one blocks production regardless of the average score.
