# FinOps Review

No cloud price was collected for this case, and no total is claimed. The page gives the formula and the levers.

## Cost model

| Item | Formula | Main driver |
|---|---|---|
| Processing | Units per hour × hours × unit price, plus virtual machines when not serverless | Full rebuild frequency |
| Interactive research | Warehouse hours × size × price | Idle time |
| Storage | GB × months × tier price | Raw omics files |
| Table history | Daily changed GB × retention days × price | Retention |
| Containers and databases | Fixed monthly | Number of services |
| Triple store licence | Quote | High-availability edition |
| Security and logs | GB ingested × price | Log verbosity |
| People | Days per month × daily cost | Mapping review and operation |

## Scenarios

| | MVP | Enterprise | High scale |
|---|---|---|---|
| Sources | 1 to 2 | 10 | More than 30 |
| Omics | One assay | Four assays | Population scale |
| Fixed services | Dagster, OpenMetadata, its search engine, one database | Plus triple store | Plus high availability |
| Dominant cost | People | People and processing | Raw omics storage and processing |
| First lever | Do not deploy the graph | Automatic stop, incremental builds | Archive tier, variant redesign |

Monthly cost = sum of items. Annual cost = 12 × monthly + one-time work (impact assessment, security test, onboarding). Values are filled after the MVP with billing tags.

## Avoided cost from consolidation

Removing or deferring Marquez, Unity Catalog OSS, Purview, an ontology server, a message broker with CDC, and Kubernetes avoids at least six run-time services. The saving is mostly **engineering time**, and I do not put a number on it without a baseline.

## Hidden costs

Clinical terminologist time. Vocabulary upgrades twice a year. Restore drills. Re-publication after a mapping error. These exceed infrastructure cost in small programmes (E4), so the budget must name them.

## Guardrails

Mandatory tags (source, study, environment), monthly budget alerts at 50, 80 and 100 %, automatic stop on every interactive resource, and approval for full rebuilds in production.
