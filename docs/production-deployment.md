# oengo-api production deployment

Pull requests run the existing quality/tests. Pushes to main and develop continue publishing images, but cannot SSH into production. An explicit main-branch workflow dispatch with `deploy: true` builds and publishes the reviewed revision, then requests approval through the production environment.

The failed run reached SSH authentication and was rejected by the host. This change cannot repair an external SSH account or install a missing service. Before attempting deployment:

- Independently verify the host and server fingerprint. Authorize the deployment public key for a dedicated operator account. Set `SERVER_HOST`, `SERVER_USER`, `SERVER_SSH_KEY` and `SERVER_SSH_FINGERPRINT` as protected production environment secrets; do not commit keys.
- Configure required reviewers and restrict the GitHub `production` environment to main. Verify the existing service at `/opt/oenexa/services/oengo-api/docker-compose.yml` is an isolated **production** Compose project named `oengo-api`, with service `oengo-api` already running. The repository's standalone local-development Compose is **not** a production deployment configuration.
- The production service's `image` must resolve to `${DEPLOY_IMAGE:?set reviewed image}` from the workflow and the host must already have authorized GHCR pull access. Keep database volumes, private networks, secrets and edge routing managed by the operator. Do not point the workflow at a shared root stack.
- Verify staging, backups where relevant, and the previous deployed image for rollback before approving. Dispatch from main with `deploy: true`; confirm deployment and application health.
- If authentication, path, service, image, or health validation fails, investigate before retrying. Do not bypass these checks.

The workflow updates only the already running named service using its reviewed immutable image digest; it does not provision the service or modify unrelated Compose projects.
