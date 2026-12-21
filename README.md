<a href="https://posit.co/products/enterprise/connect">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://cdn.posit.co/platform/containers/logos/logo_connecttag-reverse.svg">
  <source media="(prefers-color-scheme: light)" srcset="https://cdn.posit.co/platform/containers/logos/logo_connecttag-fullcolor.svg">
  <img alt="Posit Connect Logo" src="https://cdn.posit.co/platform/containers/logos/logo_connecttag-fullcolor.svg">
</picture>
</a>

# Posit Connect container images

Container images for [Posit Connect](https://docs.posit.co/connect/).

[![Production CI Build Status](https://github.com/posit-dev/images-connect/actions/workflows/production.yml/badge.svg?branch=main)](https://github.com/posit-dev/images-connect/actions/workflows/production.yml)
[![Development CI Build Status](https://github.com/posit-dev/images-connect/actions/workflows/development.yml/badge.svg?branch=main)](https://github.com/posit-dev/images-connect/actions/workflows/development.yml)
[![Content CI Build Status](https://github.com/posit-dev/images-connect/actions/workflows/content.yml/badge.svg?branch=main)](https://github.com/posit-dev/images-connect/actions/workflows/content.yml)
[![Latest Version](https://img.shields.io/docker/v/posit/connect?sort=semver&label=latest)](https://hub.docker.com/r/posit/connect/tags)

## Prerequisites

| Tool | Required for | Install |
|------|-------------|---------|
| [Docker](https://docs.docker.com/get-docker/) | Running containers locally | [Get Docker](https://docs.docker.com/get-docker/) |
| [Helm](https://helm.sh/docs/intro/install/) | Deploying on Kubernetes | [Install Helm](https://helm.sh/docs/intro/install/) |
| [kubectl](https://kubernetes.io/docs/tasks/tools/) | Deploying on Kubernetes | [Install kubectl](https://kubernetes.io/docs/tasks/tools/) |
| Product license | Running Connect | [Licensing FAQ](https://docs.posit.co/licensing/licensing-faq.html), [Request a trial license](https://posit.co/trial-license/) |

## Images

| Image | Description | Docker Hub | GitHub Container Registry |
|:------|:------------|:-----------|:--------------------------|
| [connect](./connect/) | Provides the Connect application.<br>This image is for all containerized deployments of Connect. | [`docker.io/posit/connect`](https://hub.docker.com/r/posit/connect) | [`ghcr.io/posit-dev/connect`](https://github.com/posit-dev/images-connect/pkgs/container/connect) |
| [connect-content](./connect-content/) | Provides the runtime environments for executing content deployed to Connect.<br>This image is for Off-Host Execution (OHE) deployments on Kubernetes. | [`docker.io/posit/connect-content`](https://hub.docker.com/r/posit/connect-content) | [`ghcr.io/posit-dev/connect-content`](https://github.com/posit-dev/images-connect/pkgs/container/connect-content) |
| [connect-content-init](./connect-content-init/) | An init container for Connect that pulls runtime components into a shared volume.<br>This image is for Off-Host Execution (OHE) deployments on Kubernetes. | [`docker.io/posit/connect-content-init`](https://hub.docker.com/r/posit/connect-content-init) | [`ghcr.io/posit-dev/connect-content-init`](https://github.com/posit-dev/images-connect/pkgs/container/connect-content-init) |

Posit publishes additional container images to [Docker Hub](https://hub.docker.com/u/posit) and [GitHub Container Registry](https://github.com/orgs/posit-dev/packages).

## Running the images

For local Docker, you only need the `connect` image. The `connect-content` and `connect-content-init` images are for [Off-Host Execution (OHE) deployments](https://docs.posit.co/connect/admin/appendix/off-host/arch-overview/#off-host-execution) on Kubernetes, where published content runs in separate pods from the Connect server.

See the [Connect installation guide](https://docs.posit.co/connect/admin/getting-started/) for full setup instructions.

## Deploying on Kubernetes

Use the [Posit Connect Helm chart](https://docs.posit.co/helm/charts/rstudio-connect/README.html) to deploy on Kubernetes. These images are the default in chart versions `>= 0.20.0`; see the [image migration guide](https://docs.posit.co/helm/docs/migrating-to-posit-images.html) if you are upgrading from an earlier chart version.

Content image tags follow the pattern `R{r_version}-python{python_version}-{os}`. Append `-pro` for images with Posit Professional Drivers. See the chart's [`executionEnvironments`](https://docs.posit.co/helm/charts/rstudio-connect/README.html) value for how to register content images for off-host execution.

## Content image matrix

The `connect-content` images are built as a matrix of R and Python versions, defined under `matrix` for `connect-content` in [`bakery.yaml`](./bakery.yaml). There is no hand-maintained version list: Bakery resolves the set at build time.

- **R and Python:** each uses `count: 3` with `latest: true`, meaning the three most recent minor versions (the newest patch release of each). Every R version is paired with every Python version, so the matrix is 3 × 3 per variant and OS.
- **Quarto:** `latest: true` alone means a single version, the newest release.
- **Variants:** `min` (primary) and `std`; `std` is also tagged `pro`.
- **Operating systems:** Ubuntu 26.04 and Ubuntu 24.04 (primary), each for `linux/amd64` and `linux/arm64`.
- **Tags:** `R{r_version}-python{python_version}-{os}`, with variant suffixes as described under [Deploying on Kubernetes](#deploying-on-kubernetes).

Because the versions are resolved on each build, new R and Python minor releases roll into the matrix, and the oldest drop out, without editing `bakery.yaml`. The [`content.yml`](./.github/workflows/content.yml) workflow builds the matrix (matrix versions only) on pushes to `main`, on a weekly schedule, and on manual dispatch.

## Build

You can build Open Container Initiative (OCI) container images from the definitions in this repository using one of the following container build tools:

* [docker buildx](https://github.com/docker/buildx#installing)
* [buildah](https://github.com/containers/buildah/blob/main/install.md)
* [podman](https://podman.io/docs/installation)

Each Containerfile uses the root of the repository as the build context.

```shell
PCT_VERSION="2026.12"

# Build the standard Connect image using docker
docker buildx build \
    --tag connect:${PCT_VERSION} \
    --file connect/${PCT_VERSION}/Containerfile.ubuntu2404.std \
    .

# Build the standard Connect image using buildah
buildah build \
    --tag connect:${PCT_VERSION} \
    --file connect/${PCT_VERSION}/Containerfile.ubuntu2404.std \
    .

# Build the standard Connect image using podman
podman build \
    --tag connect:${PCT_VERSION} \
    --file connect/${PCT_VERSION}/Containerfile.ubuntu2404.std \
    .
```

For builds using the `bakery` CLI, see the [contributing guide](CONTRIBUTING.md).

## Contributing

To build images with `bakery` or run the test suite, see the [contributing guide](CONTRIBUTING.md).
For image maintainers, the contributing guide also covers adding versions, updating
dependencies, backporting to older versions, known footguns, and CI failure diagnosis.

## Customizing images

Each image serves a different role. The right image to customize depends on what you want to change.

| I want to… | Customize | Example |
|:-----------|:----------|:--------|
| Install specific versions of R or Python (Kubernetes) | `connect-content` | [common/R](https://github.com/posit-dev/images-examples/tree/main/extending/common/R) · [common/python](https://github.com/posit-dev/images-examples/tree/main/extending/common/python) |
| Add system libraries that content packages need (Kubernetes) | `connect-content` | [common/system-dependencies](https://github.com/posit-dev/images-examples/tree/main/extending/common/system-dependencies) |
| Install R on the Connect server (local Docker) | `connect` (Minimal) | [common/R](https://github.com/posit-dev/images-examples/tree/main/extending/common/R) |
| Install Quarto on the Connect server (local Docker) | `connect` (Minimal) | [server/quarto](https://github.com/posit-dev/images-examples/tree/main/extending/connect/server/quarto) |
| Configure a Python package index | any | [Admin docs](https://docs.posit.co/connect/admin/python/package-management/#python-package-repositories) |
| Upgrade the Connect server version | `connect` + `connect-content-init` (keep in sync) | — |
| Add custom runtime components for off-host execution | `connect-content-init` | [Custom container images](https://docs.posit.co/helm/examples/connect/container-images/custom-images.html) |

For detailed guidance and full example code, see the [Connect extending examples](https://github.com/posit-dev/images-examples/tree/main/extending/connect).

## Related repositories

This repository is part of the [Posit Container Images](https://github.com/posit-dev/images) ecosystem. For shared build tooling and CI workflows, see [images-shared](https://github.com/posit-dev/images-shared).

## Share your feedback

We invite you to join us on [GitHub Discussions](https://github.com/posit-dev/images/discussions) to ask questions and share feedback.

## Issues

If you encounter any issues or have any questions, please [open an issue](https://github.com/posit-dev/images-connect/issues). We appreciate your feedback.

## Code of Conduct

We expect all contributors to adhere to the project's [Code of Conduct](CODE_OF_CONDUCT.md) and create a positive and inclusive community.

## License

Posit licenses these container images and associated tooling under the [MIT License](LICENSE.md).
