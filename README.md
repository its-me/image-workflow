# Image workflow

![Multi-stage image chain](media/chain.svg)

Template repository demonstrating a GitHub Actions workflow that builds multi-arch container images and publishes them to GHCR, Docker Hub and Quay.io. Comes as a standalone busybox image, a two-link chain of images built on top of it, and a minimal single-platform image, rebuilt for every release of [its-me/dummy.releases](https://github.com/its-me/dummy.releases).

## Images

| Image | Dockerfile | Base |
|-------|------------|------|
| Single-stage: standalone image, built from busybox | [`Dockerfile`](Dockerfile) | `busybox` |
| Chain link 1: first link of a multi-stage chain | [`Dockerfile.chain-link-1`](Dockerfile.chain-link-1) | the single-stage image |
| Chain link 2: second link of the chain | [`Dockerfile.chain-link-2`](Dockerfile.chain-link-2) | chain link 1 |
| Simple: minimal single-platform build | [`Dockerfile.simple`](Dockerfile.simple) | the single-stage image |

```
docker pull ghcr.io/its-me/workflow:latest
docker pull ghcr.io/its-me/workflow:chain-link-2
docker pull ghcr.io/its-me/workflow:simple
```

## Tags

| Tag | Description |
|-----|-------------|
| `latest` | Latest single-stage image |
| `<version>` | Specific single-stage image release (e.g. `0.5.1`) |
| `chain-link-1` | Latest chain link 1 image |
| `chain-link-1-<version>` | Specific chain link 1 release |
| `chain-link-2` | Latest chain link 2 image |
| `chain-link-2-<version>` | Specific chain link 2 release |
| `simple` | Latest simple image |
| `simple-<version>` | Specific simple image release |

## Platforms

Single-stage and chain images: `linux/amd64` · `linux/arm64` · `linux/arm/v7` · `linux/arm/v6` · `linux/arm/v5` · `linux/386` · `linux/ppc64le` · `linux/riscv64` · `linux/s390x`

Simple image: `linux/amd64`

## Registries

| Registry | Image |
|----------|-------|
| GitHub Container Registry | [`ghcr.io/its-me/workflow`](https://ghcr.io/its-me/workflow) |
| Docker Hub | [`1tsme/workflow`](https://hub.docker.com/r/1tsme/workflow) |
| Quay.io | [`quay.io/itsme/workflow`](https://quay.io/repository/itsme/workflow) |

## How it's built

- A daily check dispatches all build workflows for every release of [its-me/dummy.releases](https://github.com/its-me/dummy.releases) that has no tag in this repository yet
- Every build is tied to a `v*` tag (or a manual dispatch naming one); ordinary pushes and pull requests build nothing
- Builds run per platform, push by digest to GHCR, assemble a multi-arch manifest, then copy it to Docker Hub and Quay.io; the simple image skips the matrix and pushes directly
- The repository tag is created once the release is published everywhere, so a failed release is retried by the next check
- These actions do the publishing:

  | Action | Purpose |
  |--------|---------|
  | [its-me/action.image.mirror](https://github.com/its-me/action.image.mirror) | Copy image tags from GHCR to Docker Hub and Quay.io |
  | [its-me/action.hub.description](https://github.com/its-me/action.hub.description) | Update the Docker Hub repository description |
  | [its-me/action.quay.description](https://github.com/its-me/action.quay.description) | Update the Quay.io repository description |

## License

[MIT](LICENSE)
