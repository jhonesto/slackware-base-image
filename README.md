# Slackware Base Image

[![Build and Push Slackware Base Image](https://github.com/jhonesto/slackware-base-image/actions/workflows/build-slackware.yml/badge.svg)](https://github.com/jhonesto/slackware-base-image/actions/workflows/build-slackware.yml)
[![Docker Pulls](https://img.shields.io/docker/pulls/jhonesto/slackware)](https://hub.docker.com/r/jhonesto/slackware)
[![Docker Image Size](https://img.shields.io/docker/image-size/jhonesto/slackware/latest)](https://hub.docker.com/r/jhonesto/slackware)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](https://github.com/jhonesto/slackware-base-image/blob/main/LICENSE)

A minimal, up-to-date **Slackware Linux 15.0 (`x86_64`)** base image for Docker and OCI containers, built from official Slackware packages and automatically rebuilt every week with the latest security patches.

- **Docker Hub:** [`jhonesto/slackware`](https://hub.docker.com/r/jhonesto/slackware)
- **Source Repository:** [`jhonesto/slackware-base-image`](https://github.com/jhonesto/slackware-base-image)

---

## Supported Tags

| Tag | Slackware Version | Architecture | Description |
| --- | --- | --- | --- |
| `latest`, `15.0`, `15.0-latest` | Slackware64 15.0 | `linux/amd64` | Latest weekly build of the current stable release including official security patches |
| `15.0-YYYYMMDD` | Slackware64 15.0 | `linux/amd64` | Dated snapshot (e.g. `15.0-20261206`) for reproducible builds |

Images are automatically rebuilt and published every **Monday at 00:00 UTC** via GitHub Actions using the official package tree and `patches/packages` from [mirror.slackbuilds.org](https://mirror.slackbuilds.org/slackware/).

---

## Quick Start

### Pull the image

```bash
docker pull jhonesto/slackware:latest
```

### Run an interactive shell

> **Note:** Because this image is generated with `docker import`, it does not define a default `CMD`. Pass `/bin/bash` (or your desired command) when running a container directly.

```bash
docker run --rm -it jhonesto/slackware:latest /bin/bash
```

### Verify the Slackware version

```bash
docker run --rm jhonesto/slackware:latest cat /etc/slackware-version
```

---

## Using as a Base Image in a `Dockerfile`

`slackpkg` is pre-configured for non-interactive container builds (`DIALOG=off`, `POSTINST=off`, `SPINNING=off`) with its GPG key and package metadata cache already initialized.

```dockerfile
FROM jhonesto/slackware:15.0

# Update package lists, apply any new patches, and install packages
RUN slackpkg -batch=on -default_answer=y update \
    && slackpkg -batch=on -default_answer=y install python3 git \
    && rm -rf /var/cache/packages/*

CMD ["/bin/bash"]
```

Build and run your derived image:

```bash
docker build -t my-slackware-app .
docker run --rm -it my-slackware-app
```

---

## Package Management (`slackpkg` & `pkgtools`)

Inside a running container, you can search, install, and upgrade official Slackware packages with `slackpkg`:

```bash
# Refresh mirror metadata
slackpkg update

# Search for a package
slackpkg search python

# Install a package non-interactively
slackpkg -batch=on -default_answer=y install jq

# Apply available patches/updates
slackpkg -batch=on -default_answer=y upgrade-all
```

### Changing the Mirror

By default, `/etc/slackpkg/mirrors` is configured to use:

```text
https://mirror.slackbuilds.org/slackware/slackware64-15.0/
```

To use a different Slackware mirror, replace the active URL in `/etc/slackpkg/mirrors` (only one mirror should be uncommented) and run `slackpkg update`.

---

## What's Included

The image contains a minimal Slackware64 15.0 root filesystem with essential tools pre-installed:

- **Package Management:** `pkgtools` (`installpkg`, `upgradepkg`, `removepkg`), `slackpkg`, `gnupg`
- **Core & Shell Utilities:** `bash`, `coreutils`, `grep`, `sed`, `gawk`, `findutils`, `diffutils`, `tar`, `gzip`, `bzip2`, `xz`, `less`, `patch`, `file`, `which`, `tree`, `elvis`, `nvi`
- **Networking & TLS:** `curl`, `wget`, `rsync`, `openssh`, `openssl`, `ca-certificates`, `iproute2`, `iputils`, `net-tools`, `mtr`, `whois`
- **System & Diagnostics:** `sudo`, `screen`, `dcron`, `sqlite`, `strace`, `binutils`, `bison`, `flex`, `util-linux`, `procps`

To keep the image compact, documentation (`/usr/doc`, `/usr/man`, `/usr/info`), locale files, unused `terminfo` entries, SSH host keys, and boot/device files are stripped during the build.

---

## Building Locally

You can build the image locally using [`create_slackware_docker_image.sh`](https://github.com/jhonesto/slackware-base-image/blob/main/create_slackware_docker_image.sh) on a Linux host with `installpkg`, `chroot`, and Docker available:

```bash
sudo env \
  SL_VERSION="15.0" \
  SL_PKGARCH="x86_64" \
  SL_REPO="/opt/slackware-mirror" \
  DOCK_ROOTDIR="/tmp/docker-build" \
  OUTPUT="/tmp" \
  bash ./create_slackware_docker_image.sh
```

The local mirror directory (`SL_REPO`) is expected to contain `slackware64-15.0/slackware64/` and `slackware64-15.0/patches/packages/`. Upon completion, the script imports the generated tarball into Docker as `slackware:base_x64_15.0`.

---

## Credits & License

- Build script (`create_slackware_docker_image.sh`) is based on the work of **Eric Hameleers (AlienBOB)** (permissive BSD-style license included in the script header).
- Official Slackware packages and patches synced from **[mirror.slackbuilds.org](https://mirror.slackbuilds.org/slackware/)**.
- Repository automation and documentation are licensed under the [MIT License](https://github.com/jhonesto/slackware-base-image/blob/main/LICENSE).
