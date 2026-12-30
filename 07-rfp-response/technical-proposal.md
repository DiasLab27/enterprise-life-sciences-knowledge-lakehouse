# Technical Proposal

*Response to an anonymised request, prepared as an independent portfolio study.*

## 1. Understanding of the challenge

The organisation wants to accelerate research from omics and clinical data. Three needs pull in different directions: scientists want broad access, regulation wants restriction, and science wants reproducibility. The architecture must reconcile them rather than optimise one.

## 2. Solution

Data enters a restricted zone, loses its direct identifiers, and moves through Bronze, Silver and Gold. Gold publishes OMOP clinical data, omics features and study marts. One product enforces access and another explains the assets. See the [container diagram](../02-architecture/high-level-design.md).

## 3. Key arguments

| Requirement | Decision | Mechanism | Benefit | Trade-off | Evidence | Validation |
|---|---|---|---|---|---|---|
| Interoperability | OMOP v5.4 in Gold | dbt build from Silver with pinned vocabulary | Same analysis on several sources | Semantic loss, measured | Official OMOP pages; design | POC-3, two-source cohort |
| Omics support | Dedicated tables | `specimen_id` link | Scientific detail kept | Local model to document | OHDSI genomic module is a prototype | One dataset per assay |
| Confidentiality | Pseudonyms before Bronze | Keyed function, separate vault | Fewer identifiable copies | Key becomes critical | GDPR definitions | Access and erasure drills |
| Traceability | Three lineage types | Catalogue, run and mapping records | Any value explained | Semantic part is custom | Connector documentation | POC-2 |
| Governance | One enforcer | Unity Catalog filters and masks | No ambiguity | Vendor dependency | Comparison in ADR-003 | Access-matrix test |
| Reproducibility | Release tuple | Five pinned versions | Results can be rebuilt | Storage for frozen releases | Design | Rebuild drill |
| Discovery | Gated graph | RDF, SHACL, no persons | Cross-ontology questions | Extra store if accepted | Official product pages | POC-4 |
| Small team | Managed services | Deferred components | Affordable run | Less infrastructure control | Consolidation matrix | Handover test |

## 4. Differentiators

See [architecture differentiators](architecture-differentiators.md).

## 5. Non-functional strategies

- **Scalability.** Sized by variants rather than patients. A x100 case needs a different genotype model, and this is stated in advance ([review](../04-technical-validation/scalability-review.md)).
- **Security.** Four trust zones, attribute-based access, no default export ([review](../04-technical-validation/security-review.md)).
- **Reliability.** One schema per release, checked before a study is bound to it ([review](../04-technical-validation/reliability-review.md)).
- **Governance.** Named decisions and forums ([review](../04-technical-validation/governance-review.md)).
- **Cost.** Formula, tags and guardrails; no price is quoted before volumes are known ([review](../04-technical-validation/finops-review.md)).

## 6. Delivery

Six phases with a decision at each end. The MVP serves one study. Direct effort to go-live is estimated at 223 person-days under stated assumptions; the funded team over seven to nine months represents about 600 to 900 ([playbook](../06-delivery-strategy/from-scratch-playbook.md)).

## 7. Production readiness

Design: conditionally approved in self-assessment. Production: No-Go until the [blockers](../05-production-readiness/production-blockers.md) close.

## 8. Main risks

| Risk | Response |
|---|---|
| Hosting certification | Legal gate before any real data |
| Wrong mapping | Double review, prevalence checks, impact query |
| Genomic re-identification | No export, committee approval, residual risk declared |
| Hidden identifiers | Free text blocked by default |

## 9. Assumptions and constraints

EU region. Producers can sign a contract. A steward is funded. Volumes unknown. Full list in [assumptions](../10-references/assumptions.md).

## 10. Acceptance criteria

A synthetic delivery replayed twice gives the same result. A withdrawn person disappears from every live location. Any OMOP value is traced to a file and a mapping. A cohort definition runs on two sources unchanged. Two people outside the build team operate the platform.

## 11. Recommendation

Start with discovery and foundation. Do not buy a triple store. Do not load real data before the first five blockers close.
