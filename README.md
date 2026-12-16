# qike-release

Public GitHub repository for the Qike Hello API build workflow. This repository contains the trusted build workflow and publishes an immutable GHCR image. The Rust source remains in private `QikEcommerce/qike-backend`.

The build runs only through `workflow_dispatch` on `main`. It validates the Qik Automation App actor and inputs, verifies that the exact source SHA is reachable from private `main`, uses a Contents: read GitHub App token scoped to `qike-backend`, tests with Rust 1.92.0, builds for linux/arm64 and pushes a SHA-tagged image. The uploaded manifest carries the source SHA, correlation ID, workflow SHA, image repository and digest.

## Repository configuration

The same Qik Automation GitHub App is used by `qike-backend`, `qike-release`, and `qike-infra`. Create these Actions secrets on this repository and on the private `qike-backend` repository:

- `QIK_CI_APP_ID`
- `QIK_CI_PRIVATE_KEY`
- Repository variable `QIK_CI_ACTOR`, set to the installed Qik Automation App bot login (for example, `<app-slug>[bot]`). The build fails closed if the variable is missing or the actor differs.

The App permission union is Actions: write, Checks: write, Contents: write, and Pull requests: write. This workflow requests a short-lived token scoped to `qike-backend` with Contents: read only. The encrypted App key is available to trusted `workflow_dispatch` runs on protected `main`; because the repository is public, protect workflow changes with review, do not expose the secret to pull-request jobs, and keep all cluster, Cloudflare, and product credentials out of this repository.

The public workflow exposes run status, source SHA and build logs. Only dispatch reviewed commits whose build logs are allowed to be public. Keep product secrets out of the source, build args, tests, artifacts and logs.

## Setup

Protect `main`, review workflow changes, and confirm the App installation scope matches the fixed workflow mapping. GitHub-hosted ARM runners are used to match the current Qike K3s node architecture. Never add Kubernetes credentials or Cloudflare credentials to this public repository.
