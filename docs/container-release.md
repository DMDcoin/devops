# Container release workflow

`.github/workflows/container-release.yml` is a reusable workflow that builds, scans, attests and publishes a container image to GHCR for a release tag. Service repositories call it from their own release workflow.

## What happens on a release tag

| Job | What it does | Fails the release when |
|---|---|---|
| Validate release | Checks the tag and the commit, resolves the image name | the run is not for a tag; the tag is not `vMAJOR.MINOR.PATCH[-pre][+build]`; the commit is not on the default branch; the tag already exists in GHCR |
| Build and push by digest | Buildx build with SBOM and provenance, pushed without a tag | the build fails |
| Scan | Grype scan of the pushed digest for every platform, SARIF report kept as a run artifact | a vulnerability at or above `severity-cutoff` (default `medium`) is found |
| Attest and tag | `actions/attest` provenance pushed to GHCR, verified with `gh attestation verify`, then the release tag is added to the scanned digest | attestation or verification fails |

The release tag is added last, so a tag in GHCR always points to an image that passed the scan and has a verified attestation.

Tests are not part of this workflow because they depend on the stack. Run them in a job of the calling workflow and make the release job depend on it.

## Usage

`.github/workflows/release.yml` in the service repository:

```yaml
name: Release

on:
  push:
    tags: ["v*.*.*"]
  workflow_dispatch:

permissions: {}

concurrency:
  group: container-release-${{ github.ref }} # keep different from any group in ci.yml
  cancel-in-progress: false

jobs:
  ci:
    name: CI
    uses: ./.github/workflows/ci.yml # add `workflow_call:` to its triggers
    permissions:
      contents: read

  container:
    name: Container
    needs: ci
    uses: DMDcoin/devops/.github/workflows/container-release.yml@<commit-sha> # main
    permissions:
      contents: read
      packages: write
      id-token: write
      attestations: write
```

To release, push a tag from the default branch, e.g. `git tag v1.2.0 && git push origin v1.2.0`. To re-run for an existing tag, use **Run workflow** and select the tag.

## Inputs

| Input | Default | Description |
|---|---|---|
| `image-name` | repository name | Image name under `ghcr.io/<owner>/` |
| `context` | `.` | Build context |
| `file` | `<context>/Dockerfile` | Dockerfile path |
| `target` | last stage | Dockerfile stage to build |
| `build-args` | empty | Newline-separated `KEY=value`. Never pass secrets: build args are recorded in the provenance |
| `platforms` | `linux/amd64` | Comma-separated platforms, e.g. `linux/amd64,linux/arm64` |
| `severity-cutoff` | `medium` | Lowest severity that blocks the release |
| `only-fixed` | `false` | Block only on vulnerabilities that already have a fix |
| `require-default-branch` | `true` | Require the tagged commit to be on the default branch |

## Outputs

| Output | Example |
|---|---|
| `image` | `ghcr.io/dmdcoin/chain-data-service` |
| `tag` | `1.2.0` |
| `digest` | `sha256:...` |

## Image names and tags

- Image: `ghcr.io/<owner>/<image-name>`, lowercase.
- Tag: the version without the leading `v`, with `+` replaced by `_`. For example `v1.2.0` becomes `1.2.0` and `v1.2.0-rc.1` becomes `1.2.0-rc.1`.
- No `latest` tag. Published tags are never overwritten: fix a broken release with a new version.
- Deployments should reference `image@digest`.

## Vulnerability exceptions

If a finding does not apply or has no fix yet, add it to `.grype.yaml` in the root of the service repository and get it reviewed like any other change:

```yaml
ignore:
  # Not reachable: <reason>. Owner: <name>. Revisit: <date>.
  - vulnerability: CVE-2026-12345
```

Prefer updating the base image first. Setting `only-fixed: true` in the caller is the last resort and should be agreed in review.

## Verify an image

```sh
gh attestation verify oci://ghcr.io/dmdcoin/<service>:<tag> \
  --repo DMDcoin/<service> \
  --signer-workflow DMDcoin/devops/.github/workflows/container-release.yml

docker buildx imagetools inspect ghcr.io/dmdcoin/<service>:<tag>
```

The Grype report of every release is attached to its workflow run as `grype-<platform>`.
