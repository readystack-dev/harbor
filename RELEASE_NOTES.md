# Harbor v2.16.0 — ReadyStack release `v2.16.0-CE-ubuntu24.04-r5`

Generated 2026-12-28 from this release's build records and strategy. Statements that come from a single record name it in brackets; the others come from this release's strategy and build log.

## Release

- **Image:** `readystack/harbor:v2.16.0-CE-ubuntu24.04-r5` (linux/amd64). Index digest `sha256:346446ac19245533cb56b7dd5428f1a9d1e1530e63fef376fef86efabf364e33` [`docs/provenance/LOCKED_DIGEST.txt`].
- **Image manifest digest:** `sha256:1ad81433eade1c0e1a144af87d908b4ac6416ab3cebdacea0087dd141089dcd4` [`TARGET_DIGEST.txt`].
- **Upstream:** Harbor v2.16.0 built from source at `v2.16.0` of https://github.com/goharbor/harbor — upstream notes: https://github.com/goharbor/harbor/releases/tag/v2.16.0 [`docs/provenance/BUILD_RECIPE.json`].
- **Base image:** `ubuntu:24.04`; runtime user `harbor`.
- **Build:** `source-rebuild-go`, compiled offline with `--network=none`.
- **Supersedes:** ReadyStack release `v2.16.0-CE-ubuntu24.04-r4`.

## What changed in this release

- Upstream version unchanged (v2.16.0); ReadyStack rebuild.
- Minimum dependency versions ReadyStack enforces on top of upstream (raised only where upstream's own version was lower); shipped versions from the SBOM [`docs/sbom/SBOM.json`]:
  - `github.com/Azure/go-ntlmssp` at least `v0.1.1`: not raised, upstream already pins `v0.1.1` (shipped: `v0.1.1`)
  - `golang.org/x/net` raised from upstream's `v0.60.0` to at least `v0.64.0` (shipped: `v0.64.0`)
  - `github.com/klauspost/compress` raised from upstream's `v1.18.7` to at least `v1.20.2` (shipped: `v1.20.2`)
  - `github.com/satori/go.uuid` raised from upstream's `v1.2.0` to at least `v1.2.1-0.20181016170032-d91630c85102` (shipped: `v1.2.1-0.20181016170032-d91630c85102`)
  - `github.com/go-jose/go-jose/v4` at least `v4.1.6`: not raised, upstream already pins `v4.1.6` (shipped: `v4.1.6`)
  - `google.golang.org/grpc` raised from upstream's `v1.83.1` to at least `v1.83.2` (shipped: `v1.83.2`)
  - `go.opentelemetry.io/otel` raised from upstream's `v1.46.0` to at least `v1.47.0` (shipped: `v1.47.0`)
  - `go.opentelemetry.io/otel/sdk` raised from upstream's `v1.46.0` to at least `v1.47.0` (shipped: `v1.47.0`)
  - `go.opentelemetry.io/otel/trace` raised from upstream's `v1.46.0` to at least `v1.47.0` (shipped: `v1.47.0`)
  - `github.com/grpc-ecosystem/grpc-gateway/v2` raised from upstream's `v2.26.3` to at least `v2.29.0` (shipped: `v2.29.0`)
- Harbor v2.16.0 is unchanged from the release this supersedes (v2.16.0-CE-ubuntu24.04-r4); this release rebuilds it. Changes: github.com/grpc-ecosystem/grpc-gateway/v2 moves from v2.26.3 to 2.29.0 (GHSA-6gx8-r37x-4vw8); stdlib moves from go1.27.4 to 1.27.5 (GO-2026-7037, GO-2026-7038, GO-2026-7039, GO-2026-7051, ...); apache2-utils moves from 2.4.58-1ubuntu8.20 to 2.4.58-1ubuntu8.21 (CVE-2026-106165, CVE-2026-121991, CVE-2026-128881, CVE-2026-130807, ...); libc-bin moves from 2.39-0ubuntu8.12 to 2.39-0ubuntu8.14 (CVE-2026-100290, CVE-2026-115819, CVE-2026-121758, CVE-2026-124024, ...); libc6 moves from 2.39-0ubuntu8.12 to 2.39-0ubuntu8.14 (CVE-2026-100290, CVE-2026-115819, CVE-2026-121758, CVE-2026-124024, ...); golang.org/x/net moves from v0.62.0 to 0.64.0 (GO-2026-7051, GO-2026-7052); login moves from 1:4.13+dfsg1-4ubuntu3.2 to 1:4.13+dfsg1-4ubuntu3.4 (CVE-2026-150246); passwd moves from 1:4.13+dfsg1-4ubuntu3.2 to 1:4.13+dfsg1-4ubuntu3.4 (CVE-2026-150246); perl-base moves from 5.38.2-3.2ubuntu0.7 to 5.38.2-3.2ubuntu0.9 (CVE-2026-139841, CVE-2026-139842, CVE-2026-139843, CVE-2026-139845, ...); libgssapi-krb5-2 moves from 1.20.1-6ubuntu2.12 to 1.20.1-6ubuntu2.13 (CVE-2026-131918, CVE-2026-137717, CVE-2026-138338, CVE-2026-144713, ...); libk5crypto3 moves from 1.20.1-6ubuntu2.12 to 1.20.1-6ubuntu2.13 (CVE-2026-131918, CVE-2026-137717, CVE-2026-138338, CVE-2026-144713, ...); libkrb5-3 moves from 1.20.1-6ubuntu2.12 to 1.20.1-6ubuntu2.13 (CVE-2026-131918, CVE-2026-137717, CVE-2026-138338, CVE-2026-144713, ...); libkrb5support0 moves from 1.20.1-6ubuntu2.12 to 1.20.1-6ubuntu2.13 (CVE-2026-131918, CVE-2026-137717, CVE-2026-138338, CVE-2026-144713, ...); libexpat1 moves from 2.6.1-2ubuntu0.8 to 2.6.1-2ubuntu0.10 (CVE-2026-141595, CVE-2026-141596, CVE-2026-154165); curl moves from 8.5.0-2ubuntu10.16 to 8.5.0-2ubuntu10.17 (CVE-2026-111951, CVE-2026-125700, CVE-2026-8926); libcurl4t64 moves from 8.5.0-2ubuntu10.16 to 8.5.0-2ubuntu10.17 (CVE-2026-111951, CVE-2026-125700, CVE-2026-8926); gcc-14-base moves from 14.2.0-4ubuntu2~24.04.1 to 14.2.0-4ubuntu2~24.04.2 (CVE-2026-102010); libgcc-s1 moves from 14.2.0-4ubuntu2~24.04.1 to 14.2.0-4ubuntu2~24.04.2 (CVE-2026-102010); libstdc++6 moves from 14.2.0-4ubuntu2~24.04.1 to 14.2.0-4ubuntu2~24.04.2 (CVE-2026-102010). Settings, ports and data volumes are those of v2.16.0-CE-ubuntu24.04-r4: replace the container with this image on the same volumes.

## Security status at release (measured 2026-12-28)

- **Docker Scout:** 0 fixable critical/high vulnerabilities; runs as `harbor` (non-root); SBOM + provenance attestations present (SPDX SBOM + SLSA v1) [`docs/provenance/SCOUT_VERDICT.json`].
- **OSV cross-check:** no fixable critical/high vulnerability beyond Docker Scout's findings.
- **Signature:** cosign signature verified by ReadyStack's release gate before publishing; check it yourself with `cosign verify --key https://readystack.dev/keys/cosign.pub readystack/harbor:v2.16.0-CE-ubuntu24.04-r5` (signatures are recorded in the public Sigstore transparency log).
- **ReadyStack release check at release:** passed (ReadyStack's own test, not a Docker Scout grade). Vulnerabilities are disclosed every day and the image never changes, so it is re-checked daily, beside Docker Scout's own dated grade, at https://readystack.dev/queue.
- **Before exposing this service:** HARBOR_ADMIN_PASSWORD is only applied when the database is first initialised; change the admin password in the portal afterwards and keep the variable out of shell history.
- **Before exposing this service:** Port 8080 is plain HTTP. Put a TLS-terminating proxy in front of it and set EXT_ENDPOINT to its https:// URL before exposing Harbor beyond localhost. The proxy must pass on the Host header the client sent, including its port, send X-Forwarded-Proto: https and accept request bodies of any size (nginx: `proxy_set_header Host $http_host;`, `proxy_set_header X-Forwarded-Proto https;`, `client_max_body_size 0;`); without them every docker push through the proxy fails.
- **Before exposing this service:** /data/secret holds the key that decrypts credentials stored in the database; protect and back it up with the database.

## Reproducibility

Rebuilds offline from this archive to the identical image digest `sha256:1ad81433eade1c0e1a144af87d908b4ac6416ab3cebdacea0087dd141089dcd4`: run `./BUILD_OFFLINE.sh`, then `./VERIFY_OFFLINE.sh` (add `--online` to confirm the Docker Hub tag holds the same digest). Before publishing, ReadyStack rebuilt the kit with `./BUILD_OFFLINE.sh` and compared the result with the published digest [`docs/provenance/REPRO_VERIFICATION.json`], then ran `./BUILD_OFFLINE.sh` and `./VERIFY_OFFLINE.sh` from this archive (without `--online`).

## Validation

- 3 of 3 use cases passed (3 authored) against the running image [`docs/validation/test-results.json`].
- The cases are `GET /api/v2.0/ping` (200), `GET /api/v2.0/systeminfo` (200), `GET /service/token?service=harbor-registry&scope=repository:library/probe:pull,push` (200); the suite checks nothing else.

## Known issues

- **low** (ReadyStack package): The image refuses to start without HARBOR_ADMIN_PASSWORD, although Harbor uses it only when it first initialises its database [`RSD-harbor-ea46f7464e`] (carried from `v2.15.4-CE-ubuntu24.04-r2`, recorded there as `RSD-harbor-8f5f574c48`)

## Defects fixed

- 5 problems found before release and fixed before it shipped (5 by review); each is listed in `docs/defects/defects.json`.

## Verify this archive

```
sha256sum -c CHECKSUMS.sha256
./BUILD_OFFLINE.sh && ./VERIFY_OFFLINE.sh --online
cosign verify --key https://readystack.dev/keys/cosign.pub readystack/harbor:v2.16.0-CE-ubuntu24.04-r5
```

ReadyStack records every signature in the public Sigstore transparency log (Rekor), so the command needs no extra flags.

