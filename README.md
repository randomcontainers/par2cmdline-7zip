# par2cmdline-7zip

par2cmdline with 7-Zip, for splitting data into archive volumes, protecting them with recovery files and extracting them after a repair.

This image is the default image of [par2cmdline](https://github.com/randomcontainers/par2cmdline) (`ghcr.io/randomcontainers/par2cmdline:latest`), published under its own name. The contents are the same; the digests differ. It contains par2cmdline and 7-Zip, on Ubuntu or Alpine, for `linux/amd64` and `linux/arm64`.

These are unofficial builds, not affiliated with or endorsed by the upstream projects. Report problems with the image in [randomcontainers/par2cmdline](https://github.com/randomcontainers/par2cmdline/issues) and problems with a tool itself in that tool's own issue tracker.

## Quick start

```sh
docker run --rm --user "$(id -u):$(id -g)" -v "$PWD:/work" ghcr.io/randomcontainers/par2cmdline-7zip create -r10 -m1024 -t4 backup.par2 backup.tar
```

The examples in the [par2cmdline README](https://github.com/randomcontainers/par2cmdline#readme) work with this image too.

## Tags

`<version>` is the par2cmdline version.

| Tags | Base |
|---|---|
| `latest`, `<version>`, `ubuntu`, `<version>-ubuntu`, `<version>-ubuntu26.04` | Ubuntu 26.04 |
| `alpine`, `<version>-alpine`, `<version>-alpine3.24` | Alpine 3.24 |

`latest` and `<version>` are the Ubuntu 26.04 images. The images are currently built on Ubuntu 26.04 and Alpine 3.24. Tags without a distro version move to the next distro release when the project does; tags ending in `ubuntu26.04` or `alpine3.24` stay on that release and are no longer rebuilt once the project moves to the next one.

Only the tags of the par2cmdline version currently in [par2cmdline's package.yml](https://github.com/randomcontainers/par2cmdline/blob/main/package.yml) are rebuilt, exact-version tags included, so pin a digest when you need the same bytes every time. Tags of older versions stay as they were last built. The published tags and their digests are listed on the [package page](https://github.com/orgs/randomcontainers/packages/container/package/par2cmdline-7zip).

## Platforms

`linux/amd64` and `linux/arm64`, both built natively on GitHub-hosted runners.

## Files and permissions

The working directory is `/work`. The image runs as UID 1000, and any other UID works too: `HOME` is then `/`, and caches go to `/cache`, which anyone can write to. How to get output files owned by you depends on how you run containers:

| Runtime | Flag |
|---|---|
| Docker on Linux (rootful), GitHub Actions | `--user "$(id -u):$(id -g)"` |
| Rootless Podman | `--userns=keep-id` |
| Rootless Docker | `--user 0:0` (root in the container is your user on the host) |
| Docker Desktop on macOS or Windows | none, file ownership is mapped for you |

## Contents

| Package | License | Repository |
|---|---|---|
| [par2cmdline](https://github.com/Parchive/par2cmdline) | `GPL-2.0-or-later AND MIT AND Unicode-3.0` | [randomcontainers/par2cmdline](https://github.com/randomcontainers/par2cmdline) |
| [7-Zip](https://www.7-zip.org/) | `LGPL-2.1-or-later AND BSD-2-Clause AND BSD-3-Clause AND LicenseRef-7-Zip-unRAR` | [randomcontainers/7zip](https://github.com/randomcontainers/7zip) |

## Verifying

Each image has a build provenance attestation from this repository's GitHub Actions run. The run uses the shared build workflow of [randomcontainers/ci](https://github.com/randomcontainers/ci), which signs the attestation, so name both repositories:

```sh
gh attestation verify oci://ghcr.io/randomcontainers/par2cmdline-7zip:latest \
  --repo randomcontainers/par2cmdline-7zip --signer-repo randomcontainers/ci
```

Images published since November 2026 also have a keyless cosign signature from the same workflow, for admission controllers that check cosign signatures. Tags last built before then have only the attestation.

```sh
cosign verify ghcr.io/randomcontainers/par2cmdline-7zip:latest \
  --certificate-identity https://github.com/randomcontainers/ci/.github/workflows/build.yml@refs/tags/v1 \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com \
  --certificate-github-workflow-repository randomcontainers/par2cmdline-7zip
```

Images from `ghcr.io/randomcontainers/par2cmdline` are built in [randomcontainers/par2cmdline](https://github.com/randomcontainers/par2cmdline), so use `randomcontainers/par2cmdline` in `--repo` and `--certificate-github-workflow-repository`.

## Updates

The images are rebuilt when a new image of a package above is published, for example after an upstream release. They are also rebuilt when the base image changes and at least every 7 days, so distro security fixes reach the current tags. The package repositories describe how each upstream release is picked up.

## Licenses

The image contents are licensed under `GPL-2.0-or-later AND MIT AND Unicode-3.0 AND LGPL-2.1-or-later AND BSD-2-Clause AND BSD-3-Clause AND LicenseRef-7-Zip-unRAR`. The version of each package is in `/usr/local/share/randomcontainers/<package>/version` and its license files are in `/usr/local/share/randomcontainers/<package>/licenses/`.

Corresponding source:

- par2cmdline: [randomcontainers/par2cmdline](https://github.com/randomcontainers/par2cmdline#licenses) has a `v<version>` release with the source of each par2cmdline version it builds.
- 7-Zip: [randomcontainers/7zip](https://github.com/randomcontainers/7zip#licenses) has a `v<version>` release with the source of each 7-Zip version it builds.

Ubuntu and Alpine packages keep their own licenses. The SBOM of each platform image lists them with their versions:

```sh
docker buildx imagetools inspect ghcr.io/randomcontainers/par2cmdline-7zip:latest --format '{{ json .SBOM }}'
```

The files in this repository are available under the MIT license, see [LICENSE](LICENSE).

## Requesting a tool

To suggest another tool, use the [Request a tool](https://github.com/randomcontainers/.github/issues/new?template=tool-request.yml) form.

## This repository

The files here are generated from the `combos` section of `package.yml` in [randomcontainers/par2cmdline](https://github.com/randomcontainers/par2cmdline). Open issues and pull requests there.
