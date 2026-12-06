# careeros-profile-service

Canonical verified professional profile and preferences.

Repository: https://github.com/FievezRomain/careeros-profile-service

Storage failures handled by the HTTP adapter return a `503` problem with code
`PERSISTENCE_UNAVAILABLE` and the request's correlation ID. The persistence
warning includes the correlation ID and omits SQL statements, parameters and driver details.

## Shared rules

- Version all public contracts.
- Validate authorization and ownership at the boundary.
- Use fictitious examples only.
- Propagate correlation IDs while redacting sensitive payloads.
- Require explicit user approval for consequential external actions.

## V1 profile-fact boundary

- Experience, education and skill facts expose server-recorded provenance and a closed
  `unconfirmed` or `userConfirmed` validation status.
- Direct entries start confirmed. Resume imports and generated suggestions remain unconfirmed
  until the owner explicitly confirms the current value.
- Replacements are recorded as user corrections by the service; clients cannot claim this
  provenance themselves.
- Immutable snapshots capture fact values, provenance and confirmation status atomically. Later
  profile changes never rewrite a snapshot already selected by another artifact.
- Snapshot creation follows the shared idempotency convention with a minimum 24-hour outcome
  retention. Reads and mutations always filter by both trusted tenant and account identifiers.

## Profile data export

`GET /v1/profile/export` requires `profile:read` and returns a no-store JSON attachment.
The authenticated tenant and account determine which current facts, retained snapshots and
search criteria versions are included. The export excludes delivery events, request
fingerprints, idempotency keys and retrieval signatures.

This API supplies the Profile portion of a future account export. [BR-PRO-011 and BR-ACC-003](../business-rules/catalog.md)

## Delivery order and consumers

The additive OpenAPI 1.1 contract is published before the profile-service producer rollout.
Resume and matching consumers may adopt snapshot identifiers only after the producer is deployed;
they must continue to accept the existing live-profile contract during that rollout. No consumer
may read the profile database or reconstruct provenance outside this service.

## Match event feed

`GET /v1/internal/profile/match-events` requires the owner-bound
`profile:match-events:read` scope. It reads committed events in position order
for the authenticated account and tenant. Store the last successfully handled
position and pass it as `after` on the next read. Replaying a position returns
the same retained events. Read up to 100 events per page, with a default of 50.
The feed uses `Cache-Control: no-store` and contains the existing minimum event
payload.

Positions are allocated in the same transaction as the profile change so that
a concurrent write cannot appear behind a saved cursor. The migration assigns
positions to retained events before appending new ones.
[BR-PRO-012](../business-rules/catalog.md)

## V1 automatic-search boundary

- The service owns an authenticated person's automatic-search criteria, state and immutable
  versions. Criteria include target roles, locations, remote policy, contract types, exclusions,
  recommendation threshold, IANA timezone and daily execution window.
- Activation, updates, pause and resume are idempotent owner-scoped operations. The explicit
  default schedule is `Europe/Paris`, `08:00`–`10:00`; downstream automation must consume the
  stored schedule rather than infer another default.
- A provider-neutral retrieval signature contains only normalized roles, locations, remote policy,
  contract types and exclusions. It excludes thresholds, contact data and raw profile facts, and
  may be shared only when its normalized dimensions are exactly equivalent.
- Criteria, role, skill, experience, location and work-preference changes request rematching.
  Contact-only and presentation-only changes do not. The profile mutation and its versioned
  match-relevant outbox event are committed atomically with correlation metadata.

The owner may save or clear a private career-direction note in the current search.
`POST /v1/profile/search-criteria/direction-suggestions` requires `profile:write`.
It returns cited proposals for review and leaves the search and evidence untouched.
The owner selects and edits the proposals to retain. Objectives are preferences.
Confirmed evidence can record a responsibility, achievement, domain knowledge or constraint.
Notes and reviewed selections follow the owned search's version and export policy.
Public retrieval signatures and matching snapshots omit the private data.
Search criteria can be saved whenever the interpretation capability is unavailable.
[BR-PRO-015](../business-rules/catalog.md)

`POST /v1/profile/search-criteria/role-suggestions` uses only the owner's
confirmed profile labels and saved preferences. The owner selects or edits
the role families to use. The provider signature includes at most 20 unique
role terms, with retained role families taking precedence if the list is full.
Searches without roles use configured structured sources.
[BR-PRO-016](../business-rules/catalog.md)
