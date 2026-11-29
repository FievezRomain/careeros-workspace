# careeros-analytics-service

Privacy-conscious aggregates and operational metrics.

Repository: https://github.com/FievezRomain/careeros-analytics-service

Example: derive a privacy-conscious funnel from lifecycle events, such as 42 jobs analyzed, 12 shortlisted, 5 resumes validated, 3 applications submitted and 1 interview, without copying raw CV or application content.

## V1-041 lifecycle ingestion

The [Analytics API](../../contracts/openapi/analytics/v1/openapi.yaml)
accepts owner-bound events from a trusted relay. Recommendation events come
from Matching's versioned outbox. Application status observations use the
transition ID, phase, position and correction reference from the owned history.
The relay emits only the fields in the Analytics event contract.

Analytics records minimized observations after checking the token's account,
tenant and source permission. It acknowledges identical replays and keeps
corrections separate from earlier observations even when delivery is out of
order. It stores opaque references and lifecycle states in its own database.
See [ADR 0009](../decisions/0009-analytics-lifecycle-ingestion.md) and the
service repository's deployment and relay instructions.

## Shared rules

- Version all public contracts.
- Validate authorization and ownership at the boundary.
- Use fictitious examples only.
- Propagate correlation IDs while redacting sensitive payloads.
- Require explicit user approval for consequential external actions.
