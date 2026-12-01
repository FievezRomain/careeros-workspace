# careeros-identity-service

Authentication, authorization, account lifecycle and tenant isolation.

Repository: https://github.com/FievezRomain/careeros-identity-service

## Account data export

`GET /v1/account/export` implements `BR-ACC-003`. Identity builds a private
archive from owned service APIs with the caller's account and tenant grants.
Resume artifacts are verified against their recorded byte size and SHA-256.
The endpoint returns a complete ZIP or an error. Users can download it from
the Account page. [OpenAPI](../../contracts/openapi/identity/v1/openapi.yaml)

## Shared rules

- Version all public contracts.
- Validate authorization and ownership at the boundary.
- Use fictitious examples only.
- Propagate correlation IDs while redacting sensitive payloads.
- Require explicit user approval for consequential external actions.
