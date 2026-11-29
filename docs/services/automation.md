# careeros-automation

Credential-free exported workflows and approval gates.

Repository: https://github.com/FievezRomain/careeros-automation

## Shared rules

- Version all public contracts.
- Validate authorization and ownership at the boundary.
- Use fictitious examples only.
- Propagate correlation IDs while redacting sensitive payloads.
- Require explicit user approval for consequential external actions.

## V1-039 application follow-up

The private [follow-up webhook](../../contracts/openapi/automation/v1/openapi.yaml)
handles preparation and explicit delivery confirmation for one owned application.
It uses the person's chosen delay and latest tracked activity to compute the
due date. Terminal statuses cancel preparation and block delivery. Repeated
preparation for the same activity recovers the same draft.

The person reviews and approves the exact message version through Communication.
Before delegating delivery, the workflow verifies the preview and checks that
the same application activity is still eligible. Communication validates the
approval and deposits the exact version in the person's CareerOS inbox.

The n8n export ships inactive without credential values. It uses the caller's
CareerOS token at the Application and Communication boundaries. The workflow
retries transient dependency failures twice with the same idempotency key and
surfaces either the receipt or a bounded failure response. Configuration is
documented in the Automation repository's service overview.

## V1-053 Telegram recommendation notifications

The [private dispatch webhook](../../contracts/openapi/automation/v1/openapi.yaml)
accepts an owned delivery request ID. Communication authorizes the attempt
against the current notification preferences and stores the result. n8n
sends only the notification reason and CareerOS link to the verified chat.
An explicit Telegram rate limit can trigger up to two additional attempts,
each with a fresh Communication claim. The caller resumes longer delays at
the returned retry time. Ambiguous provider responses remain visible in
CareerOS as uncertain.

The bot webhook accepts Telegram's authenticated private start and sends
the link challenge to that chat. The person confirms it from their
signed-in CareerOS account. Both exports ship inactive and use runtime
credentials. Configuration is documented in the Automation repository's
`docs/v1-053-runbook.md`.

## V1-056 daily discovery

- `v1-056-profile-search-projection.json` consumes
  `profile.match-relevant-change.v1`, validates schema `1.0` and forwards only
  the minimum schedule and signature projection to the job service. The broker
  message is acknowledged only after successful processing.
- `v1-056-daily-opportunity-discovery.json` wakes every 15 minutes. The job
  service remains responsible for timezone windows, once-per-local-day
  selection and exact-signature retrieval sharing.
- Each UTC bucket uses one stable idempotency key and correlation identifier.
  Four attempts reuse that key with 30, 120 and 480 second backoffs; exhaustion
  publishes a minimal record to `careeros.discovery.run.v1.dlq`.
- Exports contain no credentials. The runtime injects
  `CAREEROS_AUTOMATION_TOKEN`, and RabbitMQ uses the externally configured
  `CAREEROS_RABBITMQ` credential.
- Execution payload persistence is disabled for the scheduled flow. Dead-letter
  records contain only schema version, idempotency key, correlation ID, attempt
  count, failure time and HTTP status.
- Generic scraping, CAPTCHA or protection bypass, application submission and
  notification delivery are outside these workflows.

Import order, broker policies and replay recovery are maintained in the
automation repository's `docs/v1-056-runbook.md`.
