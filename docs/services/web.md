# careeros-web

User interface; no secrets or autonomous external actions.

Repository: https://github.com/FievezRomain/careeros-web

## Shared rules

- Version all public contracts.
- Validate authorization and ownership at the boundary.
- Use fictitious examples only.
- Propagate correlation IDs while redacting sensitive payloads.
- Require explicit user approval for consequential external actions.

## V1 application shell

- The browser application is a React/TypeScript SPA built with Vite and consumes only versioned
  service APIs.
- Authentication uses OIDC Authorization Code with PKCE. The SPA is a public client and never
  contains a client secret.
- The OIDC adapter retains the browser session between visits in origin-scoped storage and keeps
  authorization transactions in `sessionStorage`. Protected access expires after five days without
  a foreground return or user interaction. Background API reads and timers cannot renew it.
- Tokens remain inside the OIDC adapter and the access-token port. The Web serializes refreshes
  across tabs through Web Locks where supported so Keycloak can rotate refresh tokens.
- Every `/app` route is guarded by restored session state. Loading and restoration failures render
  no private shell, and anonymous sessions return to the public sign-in entry.
- Post-authentication navigation accepts only local `/app` paths, preventing external open
  redirects.
- The session adapter implements a local port injected through the authentication provider, so UI
  tests use deterministic fakes and never contact a live identity provider.

## Current navigation

The authenticated shell exposes Overview, Profile, Jobs, Resumes, Applications and Analytics navigation.
Profile, Jobs and Applications expose their owned records. Resume review opens
from a recommendation or a linked package receipt.

The public and authenticated interfaces can be switched between English and French. Product copy,
accessible labels, dates and numbers follow the selected locale immediately. The browser stores
only the locale preference and restores it on the next visit; source content remains unchanged.

## V1 analytics dashboard

The authenticated `/app/analytics` route reads
`GET /v1/analytics/funnel` with `analytics:funnel:read`. The dashboard
starts with the last 30 UTC calendar days, including today. It submits
inclusive dates as a start and an exclusive end to Analytics. The owner
can inspect observed counts and conversion rates with their cohort
numerator and denominator. The report labels its account scope and UTC
period.

Unavailable sources and observed zeroes have distinct display states.
Validated resumes have an unavailable count until Analytics receives a
validated-resume lifecycle source. The browser reads only the aggregate
report. Changes of account or period clear the prior figures, and stale or
denied requests cannot restore them.

Configure `analytics:funnel:read` as a default scope for authorized Web
access tokens before rollout. Route `/api/analytics` to the Analytics service and strip the
prefix, or set `VITE_ANALYTICS_API_BASE_URL`.

## V1 application pipeline

`/app/applications` lists owned applications with their current status and
pinned offer. Offer details and the current approved Resume review can open
the pipeline filtered to that exact opportunity version. The person can
reuse a matching draft or explicitly confirm a separate application.

The application detail allows the person to approve the exact reviewed
PDF and pinned offer, then open the immutable receipt. They can record a
manual status change or correction and explicitly reopen a closed phase.
Declaring submission requires confirmation of an action already taken
through the employer's channel.

Route `/api/applications` to the Application service and strip the prefix,
or set `VITE_APPLICATION_API_BASE_URL`. The web client requests
`applications:read`, `applications:write` and `applications:approve`.

## V1 profile onboarding

- `/app/profile` loads and edits owned experiences, education items and self-declared skills through
  the versioned profile API.
- Presentation code depends on a local `ProfilePort`. The HTTP adapter receives the access-token
  capability through dependency injection and validates successful API responses before rendering;
  raw tokens never enter components.
- The editor validates required values, chronological dates and current-item state before transport.
  The profile service remains authoritative for scopes, ownership and domain validation.
- Loading, empty, success, validation, service-error and authorization-denial states are explicit.
  Authorization denial renders no profile facts or provider payload details.

## V1 automatic-search controls

- The protected profile view lets an authenticated person activate, update, pause and resume their
  automatic opportunity search through the versioned profile API.
- The UI displays active or paused state, immutable criteria version, timezone and daily window.
  Before activation it shows the explicit `Europe/Paris`, `08:00`–`10:00` default.
- Every mutation sends a fresh idempotency key, and successful responses are validated at the HTTP
  adapter boundary before they reach presentation components.
- The view explains that role, skill, experience, location, work-preference and criteria changes
  request rematching, while contact-only and presentation-only changes do not. The profile service
  remains authoritative for ownership, validation and that classification.

## V1 job catalog and recommendations

- `/app/jobs` presents the matching service's ordered recommendations.
  `/app/jobs/catalog` shows the owned catalog and `/app/jobs/:id` opens an
  immutable opportunity version with source provenance and verification state.
- The web adapter reads `GET /v1/jobs`, `GET /v1/jobs/{opportunityId}`,
  `GET /v1/recommendations` and `GET /v1/recommendations/{groupId}`.
  The OIDC client requests `jobs:read` and `matching:recommendations:read`.
- The detail shows matching evidence only when the job group and evaluated version
  agree with the owned job response. Matching supplies the findings, weights,
  uncertainty, eligibility reason and score limitation.
- The gateway routes `/api/jobs` and `/api/matching` to the corresponding service
  and strips the prefix. Absolute gateway URLs can be configured through
  `VITE_JOB_API_BASE_URL` and `VITE_MATCHING_API_BASE_URL`.

## V1 recommendation resume review

The recommendations list and detail offer a create-resume action for an
eligible evaluation. The browser submits all pinned source identifiers and
opens the protected review with its PDF, missing facts and approval controls.
The resume gateway defaults to `/api/resume` and can be configured through
`VITE_RESUME_API_BASE_URL`.

## V1 resume ATS review

From the protected PDF review, the owner can explicitly run the CareerOS
structure and offer-relevance checks. The browser requests
`ats:extractions:read` alongside the existing Resume and Matching scopes.
Route `/api/ats` to the ATS service and strip the prefix, or set
`VITE_ATS_API_BASE_URL`.

The review displays the technical score, offer and PDF wording evidence, and
confirmed qualification shortfalls with their severity. It only displays
reports for the open PDF and its pinned offer. Historical profile evidence
does not produce an on-screen eligibility error. Regeneration opens the new
version without carrying forward the previous reports or approval.
