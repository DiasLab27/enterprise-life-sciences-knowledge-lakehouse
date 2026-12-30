# Performance Review

## Expected cost drivers

| Step | Driver | Design choice |
|---|---|---|
| Pseudonymisation | Key operations | One wrapped data key per batch, not one vault call per row |
| Silver merge | Files touched | Merge restricted to affected keys and dates |
| Concept mapping | Repeated lookups | Broadcast of the pinned mapping table |
| OMOP build | Wide recomputation | Incremental by delivery; full rebuild on vocabulary change |
| Variant join | Skew on common variants | Cluster on position; pre-aggregate for cohort work |
| Marts | Repeated study queries | Materialise only released studies |

## A vocabulary release is the worst case

A new mapping or vocabulary can affect every clinical row. The capacity plan therefore sizes for a **full OMOP rebuild**, not for the daily increment. The impact query estimates affected rows first. When they are below about 20 % (E4, to calibrate), a targeted rebuild is chosen.

## Validation protocol

| Item | Rule |
|---|---|
| Data | Synthetic patients at three sizes; synthetic variants with realistic skew |
| Scenarios | Daily increment, full rebuild, vocabulary change, five concurrent studies |
| Repetitions | Five runs; report median and p95 |
| Record | Runtime version, compute size, input rows, bytes shuffled, cost units |
| Pass | Agreed window met at p95 and row reconciliation exact |

No result is reported here, because no run has been made.
