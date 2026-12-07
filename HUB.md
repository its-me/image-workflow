<!-- Multi-arch Docker image CI/CD workflow template using GitHub Actions -->

# Image Workflow

![Multi-stage image chain](media/chain.svg)

Template repository demonstrating a multi-arch Docker image CI/CD workflow with GitHub Actions.

Source: [github.com/its-me/image-workflow](https://github.com/its-me/image-workflow)

## Images

| Tag | Description | Dockerfile |
|---|---|---|
| `X.Y.Z` | Standalone single-stage image, built from busybox | [Dockerfile](Dockerfile) |
| `latest` | Latest standalone single-stage image | [Dockerfile](Dockerfile) |
| `chain-link-1-X.Y.Z` | First link of a multi-stage chain, extends the single-stage image | [Dockerfile.chain-link-1](Dockerfile.chain-link-1) |
| `chain-link-1` | Latest first-link image | [Dockerfile.chain-link-1](Dockerfile.chain-link-1) |
| `chain-link-2-X.Y.Z` | Second link, extends `chain-link-1` | [Dockerfile.chain-link-2](Dockerfile.chain-link-2) |
| `chain-link-2` | Latest second-link image | [Dockerfile.chain-link-2](Dockerfile.chain-link-2) |
| `simple-X.Y.Z` | Minimal single-platform build, extends the single-stage image | [Dockerfile.simple](Dockerfile.simple) |
| `simple` | Latest single-platform image | [Dockerfile.simple](Dockerfile.simple) |

## Platforms

`X.Y.Z`, `latest`, `chain-*`: `linux/amd64` · `linux/arm64` · `linux/arm/v7` · `linux/arm/v6` · `linux/arm/v5` · `linux/386` · `linux/ppc64le` · `linux/riscv64` · `linux/s390x`

`simple*`: `linux/amd64` only

## Registries

- [GitHub Container Registry](https://ghcr.io/its-me/workflow)
- [Docker Hub](https://hub.docker.com/r/1tsme/workflow)
- [Quay.io](https://quay.io/repository/itsme/workflow)
