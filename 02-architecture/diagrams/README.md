# Diagrams

## Overview diagrams (PNG)

| Diagram | File |
|---|---|
| Complete platform | [platform-architecture.png](platform-architecture.png) |
| One laboratory result, step by step | [record-journey.png](record-journey.png) |

They are explained on the [architecture page](../../ARCHITECTURE.md). Both show a target that has not been deployed.

## Detailed diagrams (Mermaid)

The detailed diagrams are Mermaid and live beside the text that explains them.

| View | Location |
|---|---|
| System context | [Architecture overview](../architecture-overview.md) |
| Containers, trust boundaries, deployment, failure flow | [High-level design](../high-level-design.md) |
| Sequences | [End-to-end data flow](../end-to-end-data-flow.md) |
| Vocabulary release | [Ontology management](../ontology-management.md) |
| Consent enforcement | [FAIR and privacy](../fair-and-privacy-assessment.md) |
| Component view of the OMOP build | Below |

## Component view: OMOP build

```mermaid
flowchart LR
  S[(Silver tables)] --> STG[Staging models]
  STG --> LK[Concept lookup]
  MR[(Mapping release)] --> LK
  VR[(Vocabulary release)] --> LK
  XW[(Person and visit crosswalk)] --> KEY[Key assignment]
  LK --> KEY
  KEY --> EV[CDM event tables]
  KEY --> PE[PERSON and VISIT]
  LK -- no mapping --> UQ[(Unmapped queue)]
  EV --> CHK{Quality gate}
  PE --> CHK
  CHK -- pass --> VW[Published views]
  CHK -- fail --> OLD[Previous release stays live]
```
