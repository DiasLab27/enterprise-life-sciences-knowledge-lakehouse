# Failure Mode Analysis and Stress Scenarios

Theoretical analysis. No scenario has been executed.

| Scenario | Impact | Detection | Existing design protection | Missing | Test and success | Residual |
|---|---|---|---|---|---|---|
| Volume x10 | Variant joins slow | Window indicator | Separate compute | Benchmark | 10x synthetic run within window | Medium |
| Source unavailable | Stale source | Freshness alert | Other sources independent | Producer escalation path | Stop one source; others publish | Low |
| Cloud region lost | Platform down | Provider alert | Replicated storage | Second workspace not provisioned | Restore in second region within 8 h | Medium |
| Orchestrator down | No new runs | Heartbeat | Served data unaffected | Standby instance | Kill it; restart under 30 min | Low |
| Corrupted Silver data | Wrong OMOP | Reconciliation | Rebuild from Bronze | None | Corrupt a table; rebuild equals original | Low |
| Unexpected column | Lost information | Contract alert | Rescue field | None | Add a column; no Silver change | Low |
| Half-finished OMOP build | Mixed versions | Gate | One schema per release | None | Kill mid-build with concurrent readers; each reader sees one release only | Low |
| Duplicate delivery | Double counting | Checksum | Idempotency key | Same content under a new name: covered by content checksum | Deliver twice; equal counts | Low |
| Credential expiry | Pipelines stop | Authentication alert | Federated short-lived tokens | None | Revoke; recover without a stored secret | Low |
| Researcher account stolen | Data viewed | Unusual access alert | Purpose filter, no download | Behaviour baseline | Red-team exercise | Medium |
| Budget exceeded | Service limited | Budget alert | Automatic stop | Hard limit agreement | Simulated overspend | Low |
| Bad vocabulary release | Coverage drop | Metric comparison | Pin and rollback | None | Load a damaged release; production unchanged | Low |
| Wrong mapping approved | Biased study | Prevalence check | Mapping history | Study notification list | Inject error; list affected releases | Medium |
| Graph load violates a shape | No refresh | Commit error | Old graph remains | None | Load invalid data; endpoint unchanged | Low |
| Person requests erasure | Legal exposure | Ticket | Ordered workflow | Proof across backups | POC-5 | Medium |
| Model suggests a wrong concept | Invisible error | Human review | No write right | Reviewer fatigue control | Seeded errors; reviewers find at least 95 % | Medium |
| Change of platform vendor | Rebuild policies | n/a | Open formats | Policy translation | Read tables with a second engine | Medium |
