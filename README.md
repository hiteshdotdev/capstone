<div align="center">

# Monorepo CI/CD with GitHub Actions and GitOps

Six workflows that test, build, version and roll out five containerized services from one repository.

[![Run Tests](https://github.com/hiteshdotdev/capstone/actions/workflows/test.yml/badge.svg?branch=main)](https://github.com/hiteshdotdev/capstone/actions/workflows/test.yml)
[![Build and Push](https://github.com/hiteshdotdev/capstone/actions/workflows/build-push.yml/badge.svg)](https://github.com/hiteshdotdev/capstone/actions/workflows/build-push.yml)
[![Update GitOps Manifests](https://github.com/hiteshdotdev/capstone/actions/workflows/update-gitops-manifests.yml/badge.svg)](https://github.com/hiteshdotdev/capstone/actions/workflows/update-gitops-manifests.yml)
[![Release Please](https://github.com/hiteshdotdev/capstone/actions/workflows/release-please.yml/badge.svg?branch=main)](https://github.com/hiteshdotdev/capstone/actions/workflows/release-please.yml)

[Pipeline](#pipeline) · [Example release](#one-change-from-commit-to-staging) · [Design decisions](#design-decisions) · [Services](#services) · [Run it locally](#run-it-locally) · [Current limits](#current-limits)

</div>

- **Builds only what changed.** A change to one service tests and builds that service, not all five.
- **Publishes multi-architecture images.** Every image on [Docker Hub](https://hub.docker.com/u/hiteshdotdev) supports `amd64` and `arm64`.
- **Records rollouts in Git.** Each new image tag is committed to the staging configuration.
- **Versions each service separately.** Release Please maintains the version, changelog and Git tag for each one.
- **Traces its own runs.** Workflow timings are exported to Honeycomb through OpenTelemetry.

## Pipeline

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./readme-assets/pipeline-dark.svg">
  <img alt="Pull requests and pushes to main run tests. Pushes to main also build changed services, publish images to Docker Hub and commit the new tag to the staging configuration. Release Please creates version tags, which start another build." src="./readme-assets/pipeline-light.svg">
</picture>

| Workflow | Runs on | What it does |
| --- | --- | --- |
| [Run Tests](.github/workflows/test.yml) | Pull request, push to `main` | Detects changed services and tests each in its own job |
| [Build and Push](.github/workflows/build-push.yml) | Push to `main`, `service@x.y.z` tag | Builds and publishes images, then starts the manifest update |
| [Update GitOps Manifests](.github/workflows/update-gitops-manifests.yml) | Started by the build, or manually | Writes the new image tag to the environment's config and commits it |
| [Release Please](.github/workflows/release-please.yml) | Push to `main` | Opens a release pull request, then tags the services when it is merged |
| [Export Timing Data](.github/workflows/export-timing-data.yml) | Completion of a test, build or release run | Sends the run to Honeycomb as a trace |
| [Close Stale Issues and PRs](.github/workflows/close-stale-issues-and-prs.yml) | Nightly | Marks issues and pull requests idle for 30 days as stale, then closes them |

## One change, from commit to staging

This is the history of the React client's 2.0.0 release:

| Step | Result |
| --- | --- |
| 1. A breaking change is merged | [Pull request 12](https://github.com/hiteshdotdev/capstone/pull/12), titled `feat!: updated major version` |
| 2. Release Please proposes the release | [Pull request 13](https://github.com/hiteshdotdev/capstone/pull/13) bumps the version and changelog |
| 3. Merging it creates a tag | [`services/react/client-react@2.0.0`](https://github.com/hiteshdotdev/capstone/releases/tag/services%2Freact%2Fclient-react%402.0.0) |
| 4. The image is built and published | [`hiteshdotdev/client-react-nginx:2.0.0-0000-gf0717d7`](https://hub.docker.com/r/hiteshdotdev/client-react-nginx/tags?name=2.0.0-0000-gf0717d7) |
| 5. The bot updates the staging config | [Commit `ae0701e`](https://github.com/hiteshdotdev/capstone/commit/ae0701e) changes one line |

The image tag points back to its source:

```text
2.0.0  -  0000  -  gf0717d7
  |         |          |
  |         |          commit that was built (f0717d7)
  |         commits since that release
  last release of this service
```

## Design decisions

**Change detection drives the job matrix.** [`paths-filter`](.github/utils/file-filters.yml) returns the changed services as a JSON list, which becomes the matrix for the next job. If nothing relevant changed, that job is skipped. The Go API and its database migrations are treated as one unit, so a change to either runs both.

**Building and deploying are separate workflows.** The build never needs cluster credentials. It starts a second workflow that edits the desired state in Git, so a rollout can be reviewed, repeated or reverted like any other commit.

**Parallel deployments don't overwrite each other.** Runs for the same service and environment are queued with a concurrency group. Different services can still push to `main` at the same moment, so the commit step rebases and retries with exponential backoff. Bot commits carry `[skip ci]` to prevent loops.

**Release Please uses a personal access token.** Events created with the default `GITHUB_TOKEN` don't start other workflows. The token lets release pull requests run tests and release tags start builds.

**The Go API and its migrator share a version.** They are linked in the [release configuration](.github/utils/release-please-config.json), so a schema and the API that depends on it are released together.

**Dependencies are cached and most actions are pinned.** Go, npm, Poetry and Docker layers are cached between runs. All but one third-party action are pinned to a commit SHA, so a moved tag can't change what runs.

## Services

The application is deliberately small. Two APIs record each request in PostgreSQL and return the current count, which the React client displays.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./readme-assets/architecture-dark.svg">
  <img alt="Traefik routes browser traffic to the React client, Go API and Node API. Both APIs use PostgreSQL. A load generator calls the Node API, and a migration job prepares the database." src="./readme-assets/architecture-light.svg">
</picture>

| Service | Stack | Image |
| --- | --- | --- |
| [client-react](services/react/client-react) | React, Vite, unprivileged nginx | [client-react-nginx](https://hub.docker.com/r/hiteshdotdev/client-react-nginx) |
| [api-golang](services/go/api-golang) | Go, Gin, `scratch` image, non-root | [api-golang](https://hub.docker.com/r/hiteshdotdev/api-golang) |
| [api-node](services/node/api-node) | Node.js, Express, non-root | [capstone-api-node](https://hub.docker.com/r/hiteshdotdev/capstone-api-node) |
| [load-generator-python](services/python/load-generator-python) | Python, Poetry | [load-generator-python](https://hub.docker.com/r/hiteshdotdev/load-generator-python) |
| [api-golang-migrator](services/other/api-golang-migrator) | golang-migrate, SQL | [db-migrator](https://hub.docker.com/r/hiteshdotdev/db-migrator) |

The [Kubernetes configuration](deploy/kubernetes/kluctl) uses Kluctl, with separate staging and production values.

## Repository layout

```text
.
├── .github/
│   ├── actions/setup-dependencies/   Composite action that installs Task
│   ├── utils/                        Path filters and release configuration
│   └── workflows/                    The six workflows
├── deploy/kubernetes/
│   ├── kluctl/                       Application manifests and environment config
│   └── kluctl-gitops/                Kluctl controller and GitOps deployments
├── services/                         Five services, each with a Dockerfile and Taskfile
├── utils/Taskfile.yaml               Image tagging and commit helpers
├── devbox.json                       Development tools
└── Taskfile.yaml                     Entry point for local tasks
```

## Run it locally

You need Docker and [Devbox](https://www.jetify.com/devbox), which installs the other tools.

Start the database:

```bash
devbox shell
task api-golang-migrator:run-postgres
```

In a second terminal, create the table and start the Go API on port 8000:

```bash
devbox shell
task api-golang-migrator:run-psql-init-script
task api-golang:run
```

In a third, start the Node API on port 3000:

```bash
devbox shell
task api-node:install
task api-node:run
```

In a fourth, start the client, then open the address Vite prints:

```bash
devbox shell
task client-react:install
task client-react:run
```

To run the test workflow itself on your machine with [`act`](https://github.com/nektos/act):

```bash
cd .github/workflows/test && task test
```

<details>
<summary><b>Set up the pipeline in a fork</b></summary>

<br>

Add these under **Settings → Secrets and variables → Actions**:

| Name | Type | Used for |
| --- | --- | --- |
| `DOCKERHUB_USERNAME` | Variable | Docker Hub login |
| `DOCKERHUB_TOKEN` | Secret | Pushing images |
| `GHA_CAPSTONE_PERSONAL_ACCESS_TOKEN` | Secret | Release pull requests and tags |
| `HONEYCOMB_OTLP_HEADERS` | Secret | Trace export, as `x-honeycomb-team=YOUR_API_KEY` |

Then change `IMAGE_REPO` in each service's `Taskfile.yaml` to your own Docker Hub repository.

</details>

## Current limits

- **Automated rollouts stop at staging.** Builds from release tags also update staging. The production and manual-build paths in `build-push.yml` are not working yet.
- **No live cluster is connected.** The manifests still use the course's image repositories, hostnames and Git source, so staging updates are recorded in Git but not applied from this repository.
- **Service tests are placeholders.** They prove that each language's toolchain runs in CI, not that the application is correct.
- **Database credentials are demo values stored in the manifests.** A real deployment needs a secret manager.

## Credits

This is my capstone for the [DevOps Directive GitHub Actions course](https://github.com/sidpalas/devops-directive-github-actions-course) by Sid Palas. I built the workflows, composite action, path filters and release configuration in `.github/`, following the course. The services, Kubernetes manifests and Taskfile helpers come from the course's starter code, with small changes.

The course code is licensed for [non-commercial use](LICENSE).
