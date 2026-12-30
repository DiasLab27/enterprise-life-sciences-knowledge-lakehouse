# Success Criteria

These targets are proposals to negotiate in discovery (E5). None has been measured.

| Outcome | Indicator | Proposed target | How it is measured |
|---|---|---|---|
| Faster onboarding | Working days from source delivery to certified OMOP tables | Baseline first, then halve it within three sources | Dagster asset timestamps |
| Interoperability | Share of clinical **records** mapped to a standard concept | At least 95 % for conditions, drugs and laboratory tests | Record-weighted mapping coverage |
| Mapping trust | Share of mapped records whose mapping was reviewed by a human | 100 % of the top 80 % of record volume | Mapping registry |
| Data quality | Failing OMOP quality checks without a documented exception | 0 blocking | Data Quality Dashboard report |
| Reproducibility | Published result rebuilt from its release identifier | 100 % of sampled releases | Quarterly rebuild test |
| Access speed | Time from approved request to access | 2 working days or less | Request workflow |
| Privacy | Access events without an active purpose | 0 | Daily audit reconciliation |
| Cost control | Cost per certified source and per study | Known and tagged, no target before baseline | Billing tags |

## What would make this programme a failure

- An OMOP database that passes structural checks but whose mappings no scientist trusts.
- A knowledge graph no one queries.
- A catalogue that documents tables without controlling access to them.

Each has a counter-measure: the [mapping strategy](../02-architecture/semantic-mapping-strategy.md), the [graph entry gate](../02-architecture/knowledge-graph-lifecycle.md), and the [separation between catalogue and enforcement](../03-architecture-decisions/ADR-003.md).
