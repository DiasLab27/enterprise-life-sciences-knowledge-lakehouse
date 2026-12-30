# Go / No-Go and Architecture Review Board Assessment

The board below is a self-assessment written from the viewpoint of several reviewers. It is not an external validation.

## Design decision: Conditionally approved

| Reviewer view | Position | Condition |
|---|---|---|
| Chief architect | Approve | Keep the graph gated |
| Security | Conditional | Close B-01, B-04 and B-05 before real data |
| Data governance | Approve | Name stewards |
| Domain expert | Conditional | Clinician or terminologist validates mapping rules |
| Reliability | Conditional | Run restore drill in the pilot |
| FinOps | Conditional | Costed MVP with tags |

## Production decision: No-Go

Four critical risks and seven blockers are open.

## Go-live checklist

| Area | Criterion | State |
|---|---|---|
| Legal | Impact assessment signed, hosting reviewed | Open |
| Security | No critical or high finding | Open |
| Data | Two sources reconciled and mapped | Open |
| Quality | No blocking OMOP check without exception | Open |
| Privacy | Withdrawal and erasure proven | Open |
| Performance | Full rebuild within window at p95 | Open |
| Recovery | Restore within objectives | Open |
| Operations | Runbooks used by people other than the builders | Open |
| Cost | Three months of tagged spend | Open |
| Rollback | Previous release restored in under 30 minutes | Open |

**Conditional Go** is possible for a research pilot when all Legal, Security and Privacy lines are closed and access is limited to one study. **Go** requires every line.
