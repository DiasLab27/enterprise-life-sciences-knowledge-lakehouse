# Enterprise Life Sciences Knowledge Lakehouse

**How can heterogeneous clinical and omics data become interoperable, governed and reproducible research assets?**

> Independent architecture case study and professional portfolio. It was not commissioned by any organisation. It describes a target that has **not** been deployed and contains no implementation code.

## Executive summary

Researchers lose time translating local codes, checking origins and requesting access. This study proposes a lakehouse that removes identity at entry, publishes clinical data in the OMOP standard, keeps omics data in suitable structures, and records the reason behind each code mapping.

It consolidates five earlier designs by the author. The main work was subtraction: five products were removed or replaced, and four were deferred with explicit triggers.

| Result | Value | What it means |
|---|---|---|
| Design coverage | 70 % of 25 requirements | [Method and gaps](04-technical-validation/requirements-traceability.md) |
| Design readiness | 3.5 / 5 | Ready to fund a pilot |
| Operational readiness | 0.8 / 5 | Nothing deployed |
| Self-assessed board decision | Design conditionally approved, production **No-Go** | [Assessment](05-production-readiness/go-no-go-assessment.md) |

## Architecture

![Platform architecture: hospital, laboratory and omics sources enter a restricted zone where identity is replaced, then flow through Bronze, Silver and Gold to research workspaces](02-architecture/diagrams/platform-architecture.png)

**[Architecture on one page](ARCHITECTURE.md)**: context, both diagrams, and why each choice was made for scalability, robustness, cost and optimisation, with possible extensions.

## Key decisions

| Decision | Reason | Accepted cost |
|---|---|---|
| [OMOP v5.4 in Gold](03-architecture-decisions/ADR-002.md) | A standard is a contract; quality tooling is tested on this version | One more layer |
| [One enforcer, one explainer](03-architecture-decisions/ADR-003.md) | Only a product in the query path protects data | Two products to synchronise |
| [Pseudonyms before Bronze](03-architecture-decisions/ADR-008.md) | Fewer identifiable copies | The key becomes critical |
| [Omics outside OMOP](03-architecture-decisions/ADR-009.md) | Call sets do not fit clinical event tables | A local model to document |
| [Graph behind a gate](03-architecture-decisions/ADR-006.md) | No tool without a question | Ontology queries limited at first |

## Highlights

- **Security and governance.** Four trust zones, purpose-based row filters, no default export, three complementary types of lineage.
- **Scalability.** Volume is driven by variants, not patients. The design states where it stops working and what replaces it.
- **Reliability.** Build beside, check, then switch. A failed run leaves the previous release online.
- **FinOps.** Formulas, tags and guardrails. No price is claimed without volumes.
- **Delivery.** One source and one study first, in four to five months.

## Trade-offs to discuss

Managed control plane against portability. Standard model against source nuance. Release consistency against immediacy. For a small clinical-only scope, the study itself [recommends PostgreSQL](02-architecture/architecture-alternatives.md).

## Main risks

| Risk | Mitigation |
|---|---|
| Hosting certification not evidenced | Legal gate before real data |
| Plausible but wrong mappings | Double review, prevalence checks, impact query |
| Genomic re-identification | Controlled workspace; residual risk stays high |
| Identifiers in free text | Blocked by default |

Full [risk register](05-production-readiness/risk-register.md) and [blockers](05-production-readiness/production-blockers.md).

## Roadmap

Discovery and legal role, secure foundation, MVP with one study, more sources and assays, graph if the gate is passed, then collaboration. See the [roadmap](06-delivery-strategy/implementation-roadmap.md) and [playbook](06-delivery-strategy/from-scratch-playbook.md).

## Reading paths

| Reader | Time | Path |
|---|---|---|
| Recruiter or executive | 5 min | This page, then sections 1 and 2 of the [architecture page](ARCHITECTURE.md) and the [executive summary](07-rfp-response/executive-summary.md) |
| Technical hiring manager | 15 min | [Architecture page](ARCHITECTURE.md), [Overview](02-architecture/architecture-overview.md), [ADRs](03-architecture-decisions/README.md), [OMOP strategy](02-architecture/omop-modeling-strategy.md) |
| Principal architect | 45 min | [Consolidation](02-architecture/architecture-consolidation.md), [high-level](02-architecture/high-level-design.md) and [low-level design](02-architecture/low-level-design.md), [integration validation](04-technical-validation/integration-validation.md), [threat model](04-technical-validation/security-review.md), [failure modes](05-production-readiness/failure-mode-analysis.md) |

## Repository map

| Folder | Content |
|---|---|
| [01-business-context](01-business-context/business-problem.md) | Problem, requirements, success criteria |
| [02-architecture](02-architecture/architecture-overview.md) | Designs, [components](02-architecture/component-catalog.md), consolidation, [OMOP](02-architecture/omop-modeling-strategy.md), [ontologies](02-architecture/ontology-management.md), [mappings](02-architecture/semantic-mapping-strategy.md), [graph](02-architecture/knowledge-graph-lifecycle.md), [FAIR and privacy](02-architecture/fair-and-privacy-assessment.md) |
| [03-architecture-decisions](03-architecture-decisions/README.md) | Ten ADRs |
| [04-technical-validation](04-technical-validation/requirements-traceability.md) | Traceability, [integrations](04-technical-validation/integration-validation.md), [performance](04-technical-validation/performance-review.md), [security](04-technical-validation/security-review.md), [reliability](04-technical-validation/reliability-review.md), [operations](04-technical-validation/operational-excellence.md) |
| [05-production-readiness](05-production-readiness/production-readiness-scorecard.md) | [Design score](05-production-readiness/design-readiness-scorecard.md), [risks](05-production-readiness/risk-register.md), [failures](05-production-readiness/failure-mode-analysis.md), [tests](05-production-readiness/validation-plan.md), [recovery](05-production-readiness/disaster-recovery.md) |
| [06-delivery-strategy](06-delivery-strategy/from-scratch-playbook.md) | Construction plan, [team](06-delivery-strategy/team-and-raci.md), [first 90 days](06-delivery-strategy/30-60-90-day-plan.md) |
| [07-rfp-response](07-rfp-response/technical-proposal.md) | Proposal, [compliance](07-rfp-response/compliance-matrix.md), [business value](07-rfp-response/business-value.md) |
| [10-references](10-references/assumptions.md) | [Sources](10-references/anonymized-source-inventory.md), assumptions, [documentation](10-references/official-documentation.md), [glossary](10-references/glossary.md) |

## Author

Said Mohamed, Data & AI Architect.
