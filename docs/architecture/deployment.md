# CareerOS deployment convention

CareerOS publishes one versioned image per application repository. The same
image can run in multiple environments. Infrastructure supplies the startup
commands, runtime configuration and network topology.

| Layer | Responsibility |
| --- | --- |
| Application Dockerfile | Install locked dependencies, package build artifacts, and set the runtime filesystem and user. |
| Docker Compose | Select the image or local build. Supply the complete application `command`, environment, networks, port mappings and health checks. |
| Deployment environment | Select each image tag independently and supply addresses and other environment-specific values. Commit examples with placeholder values. Supply secrets through the deployment's secret mechanism. |
| Release workflow | Validate the build on pull requests. Publish the release in the owning repository, then publish the image built from the tagged revision. |

## Container startup

Compose starts Nginx for Web and Uvicorn with the appropriate application
factory for each API. Use an exec-form command so the application receives
shutdown signals directly. Application images leave the service command to
Compose. The Nginx base image still runs its generic initialization so it can
render the proxy template at startup. Compose may clear a legacy API image
entrypoint during a transition to complete startup commands.

## Environment and networking

Put image versions and deployment endpoints in the deployment environment file.
Keep deployment addresses out of image defaults and browser bundles. The Web
container loads its public settings at startup so different deployments can
reuse its image. Keep the port and health check consistent with the service's
bind address.

Choose addresses that resolve from the caller. A Docker service name works for
containers sharing a network when the destination listens on that network.
`127.0.0.1` is suitable for the local Compose stack where Web and the APIs share
a network namespace. A URL sent to the browser must resolve from the browser.

## Verification

- Render the effective Compose model with `docker compose config` for source
  builds and the published-image override. Check the complete commands and
  confirm the image configuration can run without a build context.
- Exercise the image with the deployment-supplied command and representative
  environment values. Check the configured health route or proxy path when the
  relevant dependencies are available.
- Verify that external action refs exist and exercise the release calculation
  in read-only CI. Calculate the version from merged pull-request metadata so
  it works with squash merges. After publication, verify the registry tag
  before using it as a deployment pin.

See the [Infrastructure runbook](https://github.com/FievezRomain/careeros-infrastructure/blob/main/docs/local-v1.md)
for the Compose files, environment examples and startup commands.
