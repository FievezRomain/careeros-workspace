# careeros-matching-service

Explainable ranking of profile/job snapshot pairs.

Repository: https://github.com/FievezRomain/careeros-matching-service

Recommendation storage failures handled by the HTTP adapter return a `503` problem with code
`PERSISTENCE_UNAVAILABLE` and the request's correlation ID. The persistence
warning includes the correlation ID and omits SQL statements, parameters and driver details.

## V1-023 deterministic scoring

`POST /v1/internal/matches/score` evaluates one confirmed profile snapshot and
one opportunity version for an account-bound caller with `matching:score`.
The stateless result includes the scorer version, evidence for each known
finding, unassessed requirements, hard conflicts and the score limitation.
Mandatory requirements have greater weight. A link-only opportunity remains
unscored until source requirements can be verified. See the service overview
and `/openapi.json` for the payload contract.

## V1-024 requirement extraction

`POST /v1/internal/requirements/extract` uses the AI gateway's versioned
`extract-job-requirements` capability for a single owned opportunity version.
The service checks each source excerpt, records extraction provenance and keeps
suggestions separate from confirmed scoring inputs. Link-only opportunities are
unassessed. See the service OpenAPI and BR-MAT-003 and BR-AI-002.

## V1-025 score explanation

The scoring response shows each requirement's contribution and the confirmed level
behind it. The versioned explanation exposes evidence coverage and hypothetical
score bounds over the same requirements. Link-only opportunities carry an explicit
reason for lacking a score or bounds. See BR-MAT-003 through BR-MAT-006.

## V1-058 recommendation pipeline

Owned, versioned profile and opportunity projections drive evaluations, listing
transitions and `recommendation.created.v1` outbox events. The matching database
stores scoped history and version-level extraction evidence. See
[ADR 0007](../decisions/0007-recommendation-projections.md) and BR-MAT-001 through
BR-MAT-009 for the projection and notification boundaries.

### Explicit qualification minima

Matching compares standalone, verified minima for experience duration, skill
level and CEFR with confirmed values on the corresponding profile facts.
It reports a hard conflict when a mandatory minimum has a confirmed shortfall.
Unknown values remain unassessed. See BR-MAT-010.

The recommendation response reports `directionAlignment` when the saved
search has approved role families. A verified offer title can support that
alignment. Link-only sources and titles with insufficient overlap report
`unknown`. Eligibility and the confirmed-profile compatibility score keep
their own evidence rules. See BR-MAT-013.

## Shared rules

- Version all public contracts.
- Validate authorization and ownership at the boundary.
- Use fictitious examples only.
- Propagate correlation IDs while redacting sensitive payloads.
- Require explicit user approval for consequential external actions.
