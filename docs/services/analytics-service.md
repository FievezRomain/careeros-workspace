# careeros-analytics-service

Privacy-conscious aggregates and operational metrics.

Repository: https://github.com/FievezRomain/careeros-analytics-service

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

## V1-042 owned funnel

`GET /v1/analytics/funnel?from=2026-01-01&to=2026-02-01` requires
`analytics:funnel:read`. The signed bearer supplies the account and tenant.
Dates are UTC calendar days with an inclusive start and exclusive end.
The report scope is `owned_lifecycle_observations`.

| Stage | First observed milestone |
| --- | --- |
| Detected | A qualifying recommendation from Matching |
| Saved | An explicit save event |
| Applied | An application recorded as submitted |
| Interviewed | An application recorded at interview |
| Offered | An application recorded at offer |
| Accepted | An explicit acceptance of an offer |

Current inputs provide detection, submission, interview and offer facts.
Save and acceptance counts are unavailable until their sources supply those
facts. A family with no observations is unavailable. A gap or unresolved
correction in an owned application history makes application metrics
unavailable while other sources can still report. Usable input may show
zero for a stage with no first occurrence in the period.

Application counts use the first effective stage per application, across
phases and periods. Late corrections recalculate the original observation's
period. For each adjacent conversion, the denominator is the first source
milestones in the period. The numerator is the portion of that cohort with
a first target milestone later in the sequence and inside the same period.
The result uses a fraction from 0 to 1 or an unavailable value. The historical
cohort and period describe the scope of the result.

## Shared rules

- Version all public contracts.
- Validate authorization and ownership at the boundary.
- Use fictitious examples only.
- Propagate correlation IDs while redacting sensitive payloads.
- Require explicit user approval for consequential external actions.
