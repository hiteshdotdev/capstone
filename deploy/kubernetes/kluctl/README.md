# Application deployment

[Kluctl](https://kluctl.io) project that deploys the services, PostgreSQL and Traefik to Kubernetes.

## Deployment order

1. Namespaces
2. Traefik and the CloudNativePG operator
3. PostgreSQL cluster
4. Services, with database migrations run first as a pre-deploy job

Kluctl waits between these stages, so the database operator exists before the database is created.

## Environments

| Setting | Staging | Production |
| --- | --- | --- |
| Go API replicas | 1 | 3 |
| PostgreSQL instances | 1 | 2 |

Hostnames are in [`config/`](config). Each service keeps its image version in `services/<language>/<service>/config/<environment>.yaml`:

```yaml
clientReact:
  version: 2.0.0-0000-gf0717d7 # staging_services/react/client-react
```

The [Update GitOps Manifests](../../../.github/workflows/update-gitops-manifests.yml) workflow finds the line to change by its trailing comment, so keep that comment in place.

## Commands

| Command | Result |
| --- | --- |
| `task render-staging` | Prints the final YAML without deploying |
| `task deploy-staging` | Deploys to the staging context |
| `task delete-staging` | Removes the staging deployment |

Each has a `production` equivalent. Before deploying, set `context` in [`.kluctl.yaml`](.kluctl.yaml) to your own cluster and replace the course's image repositories and hostnames in the manifests.
