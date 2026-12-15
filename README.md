# qike-release

Public GitHub repository for the Qike Hello API build workflow. This repository contains the trusted build workflow and publishes an immutable GHCR image. The Rust source remains in private `QikEcommerce/qike-backend`.

The build runs only through `workflow_dispatch` on `main`. It validates the dispatch App actor and inputs, verifies that the exact source SHA is reachable from private `main`, uses a read-only GitHub App token scoped to `qike-backend`, tests with Rust 1.92.0, builds for linux/arm64 and pushes a SHA-tagged image. The uploaded manifest carries the source SHA, correlation ID, workflow SHA, image repository and digest.

## Repository configuration

Create these secrets on this public repository:

- `QIK_CI_SOURCE_APP_ID`
- `QIK_CI_SOURCE_PRIVATE_KEY`
- Repository variable `QIK_CI_DISPATCH_ACTOR`, set to the installed `Qik CI Dispatch` App bot login (for example, `<app-slug>[bot]`). The build fails closed if the variable is missing or the actor differs.

The source app needs `Contents: Read` on `QikEcommerce/qike-backend` only. Do not add any GitOps writer key, kubeconfig, Cloudflare token or cluster credential.

Set repository visibility to public before installing the workflow. Configure the generated GHCR package visibility explicitly after the first successful push. If the package stays private, create a `qik-ghcr-pull` Docker config Secret in `hello-api-sit`.

The public workflow exposes run status, source SHA and build logs. Only dispatch reviewed commits whose build logs are allowed to be public. Keep product secrets out of the source, build args, tests, artifacts and logs.

## Setup

Protect `main`, review workflow changes, and confirm the private source repository name and App installation scope match the fixed workflow mapping. GitHub-hosted ARM runners are used to match the current Qike K3s node architecture. Do not add the GitOps writer or Kubernetes credentials to this public repository.
