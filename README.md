[![ReadyStack](https://readystack.dev/logo.svg)](https://readystack.dev)

**Stable, Open-source Releases, Automated** · [readystack.dev](https://readystack.dev)

[![Docker Hub](https://img.shields.io/badge/Docker%20Hub-readystack%2Fharbor-2496ED?logo=docker&logoColor=white)](https://hub.docker.com/r/readystack/harbor) [![Docker pulls](https://img.shields.io/docker/pulls/readystack/harbor)](https://hub.docker.com/r/readystack/harbor)

# Harbor: ReadyStack build kit

The offline build kit for the Docker image `readystack/harbor:v2.16.0-CE-ubuntu24.04-r5`. It holds what the image is built from (upstream source, base images, toolchain, pinned dependencies) and the documents, so the image can be rebuilt with no network access (`docker build --network=none`).

- Release: [v2.16.0-CE-ubuntu24.04-r5](https://github.com/readystack-dev/harbor/releases/tag/v2.16.0-CE-ubuntu24.04-r5)
- Image: [`docker.io/readystack/harbor:v2.16.0-CE-ubuntu24.04-r5`](https://hub.docker.com/r/readystack/harbor/tags), manifest digest `sha256:346446ac19245533cb56b7dd5428f1a9d1e1530e63fef376fef86efabf364e33`
- Product page: https://readystack.dev/products/harbor
- Defects: this repository's Issues (defects recorded from 25 November 2026 on) and https://readystack.dev/defects.html?product=harbor

## The image

One non-root container running Harbor's own processes under supervisord: core (API, auth, token service, /v2 proxy), jobservice (replication, garbage collection, retention and other jobs), registryctl, the registry, and nginx serving the web portal on port 8080. PostgreSQL and Redis are NOT inside the image: point it at your own PostgreSQL database and Redis server. No vulnerability scanner is bundled; register an external scanner (for example a Trivy adapter) in Administration > Interrogation Services if you want scanning.

## Who uses Harbor and why

Platform and DevOps teams who run their own container registry for Kubernetes and other container platforms.

Harbor is an open-source registry that stores container images, scans them for vulnerabilities, signs them, controls access by role, and replicates images between registries.

A typical use: A company wants every image its clusters run to come from a registry it controls. Teams push images to their projects in Harbor, each image is scanned for vulnerabilities, a policy check keeps vulnerable images from being deployed, and replication copies images to a second registry near another data centre.

From the upstream project's own description: https://github.com/goharbor/harbor, https://goharbor.io/.

Harbor is distributed under its upstream licence (Apache-2.0); the kit contains upstream's source under that licence, and each vendored component under its own.

## Download

From the [v2.16.0-CE-ubuntu24.04-r5 release](https://github.com/readystack-dev/harbor/releases/tag/v2.16.0-CE-ubuntu24.04-r5): `ReadyStack-harbor-v2.16.0-CE-ubuntu24.04-r5.tar.gz` (505.9 MB), SHA-256 `43006de257b0a3ceae3d54f7623e9ccdc6f6ae959a39b5ebcf60935dcfead730`.

```sh
sha256sum --check --ignore-missing SHA256SUMS
```

## Verify and rebuild

The rebuild statement is signed with the ReadyStack release key. Check the signature before you rely on it:

```sh
cosign verify-blob --key https://readystack.dev/keys/cosign.pub \
  --bundle ReadyStack-harbor-v2.16.0-CE-ubuntu24.04-r5.rebuild.json.sigstore ReadyStack-harbor-v2.16.0-CE-ubuntu24.04-r5.rebuild.json
```

Unpack with `-p` so file modes are kept, then follow the kit's own README.md and docs/REBUILD.md:

```sh
tar -xpzf ReadyStack-harbor-v2.16.0-CE-ubuntu24.04-r5.tar.gz
cd v2.16.0-CE-ubuntu24.04-r5
less README.md docs/REBUILD.md
```

The build trail (`ReadyStack-harbor-v2.16.0-CE-ubuntu24.04-r5.trail.json`, signed the same way, and its Markdown copy) records how this release was built and checked.

## This repository

`recipe/` holds the kit's recipe files (Dockerfiles, build scripts, pins) as published at https://readystack.dev/products/harbor/recipe. The complete kit is the release download. Each release is a tag here. How to report a vulnerability: [SECURITY.md](SECURITY.md).

## About ReadyStack

**Stable, Open-source Releases, Automated.** ReadyStack releases popular open-source apps every week with every available critical and high security fix applied, plus full documentation, reference data, tests and a build recipe that recreates each release bit-for-bit. Each release is rebuilt from its pinned inputs with the network off, checked against its published digest, signed, and scanned and graded again every day. The images and build kits are free, and ReadyStack is soon to be a nonprofit.

[readystack.dev](https://readystack.dev) · [All products](https://readystack.dev/products.html) · [Build kits on GitHub](https://github.com/readystack-dev) · [Defect log](https://readystack.dev/defects.html) · contact@readystack.dev

— ReadyStack · https://readystack.dev
