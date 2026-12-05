---
name: deployment-infrastructure
description: Build or review CareerOS Docker images, GHCR release workflows, and Docker Compose deployment configuration. Use for container startup commands, runtime environment variables, networking, and deployment runbooks.
---

# CareerOS deployment infrastructure

Read [the Workspace deployment convention](../../../docs/architecture/deployment.md)
and the Infrastructure runbook it links before changing a deployment path.

- Build the application and its dependencies in the owning repository. Keep
  application startup commands and deployment-specific values in Compose.
  Leave generic base-image initialization in place when it is needed at startup.
- Pass the full application command as an argument list. Supply addresses,
  ports and service URLs through the deployment environment. Read Web settings
  at container startup so the same image can run with different settings.
- Trace addresses from the process that uses them. Check the bind address,
  network attachment and DNS name together. Confirm that browser URLs resolve
  from the browser and upstream URLs resolve from the calling container.
- Keep each image tied to its source repository and release version. Check
  external action refs against published upstream releases. Reuse an existing
  packaging PR when available and keep packaging separate from rollout.
- Render the effective Compose configuration for source builds and published
  images when both are supported. Verify the complete commands, selected image
  tags and environment overrides. Use a CI run to exercise the built image with
  the supplied command and distinguish a release preview from a publication.
