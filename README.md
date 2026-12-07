# Image Workflow

Template repository demonstrating a multi-arch Docker image CI/CD workflow with GitHub Actions.

## Workflow

- A daily check triggers all builds below for every release of [its-me/dummy.releases](https://github.com/its-me/dummy.releases) not yet tagged in this repo; the tag is created once the release succeeds (also for manual runs)
- Every build is tied to a `v*` semver tag (or a manual dispatch naming one) — no build-only/test runs on ordinary pushes or PRs
- `workflow` and `chain` support 9 platforms: `linux/amd64`, `linux/arm64`, `linux/arm/v7`, `linux/arm/v6`, `linux/arm/v5`, `linux/386`, `linux/ppc64le`, `linux/riscv64`, `linux/s390x`; `simple` supports `linux/amd64` only

## Images

| Tag | Description |
|---|---|
| `X.Y.Z` | Standalone single-stage image, built from busybox |
| `latest` | Latest standalone single-stage image |
| `chain-link-1-X.Y.Z` | First link of a multi-stage chain, extends the single-stage image |
| `chain-link-1` | Latest first-link image |
| `chain-link-2-X.Y.Z` | Second link, extends `chain-link-1` |
| `chain-link-2` | Latest second-link image |
| `simple-X.Y.Z` | Minimal single-platform build, extends the single-stage image |
| `simple` | Latest single-platform image |

## Registries

| Registry | Repository |
|---|---|
| GitHub Container Registry | [ghcr.io/its-me/workflow](https://ghcr.io/its-me/workflow) |
| Docker Hub | [hub.docker.com/r/1tsme/workflow](https://hub.docker.com/r/1tsme/workflow) |
| Quay.io | [quay.io/repository/itsme/workflow](https://quay.io/repository/itsme/workflow) |

## Actions used

| Action | Purpose |
|---|---|
| [its-me/action.image.mirror](https://github.com/its-me/action.image.mirror) | Copy image tags from GHCR to Docker Hub/Quay.io |
| [its-me/action.hub.description](https://github.com/its-me/action.hub.description) | Update the Docker Hub repository description |
| [its-me/action.quay.description](https://github.com/its-me/action.quay.description) | Update the Quay.io repository description |

## License

[MIT](LICENSE)
