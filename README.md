<p align="center">
  <img src="https://raw.githubusercontent.com/home-server-project/.github/main/logo/banner-navy-mid.png" alt="Home Server Project banner">
</p>

# Home Server Gina

[![LTS build](https://github.com/home-server-project/home-server-gina/actions/workflows/build.yml/badge.svg)](https://github.com/home-server-project/home-server-gina/actions/workflows/build.yml) 
[![Testing build](https://github.com/home-server-project/home-server-gina/actions/workflows/build-testing.yml/badge.svg)](https://github.com/home-server-project/home-server-gina/actions/workflows/build-testing.yml)

> [!IMPORTANT]
> Home Server Gina is a thin downstream Home Server Project image layer. It is **not a fork of Fedora CoreOS or Universal Blue uCore**, and it does not replace their operating-system engineering.
>
> The kernel, Fedora CoreOS base, bootc/rpm-ostree stack, storage stack, virtualization stack, container stack, drivers and core uCore functionality remain upstream.

Home Server Gina is built on [Universal Blue uCore](https://github.com/ublue-os/ucore) LTS, with a deliberately small home-server administration and UPS tooling layer added on top.

## Announcements

2026.08.18 - [Homebrew](https://github.com/ublue-os/brew) integrated to Gina, few packages been removed like micro, btop, fastfetch, superfile. Installation availeble via `brew install <package_name>`

## Upstream foundation

We chose Universal Blue uCore deliberately.

Universal Blue does excellent work building practical uCore server and HCI images on top of [Fedora CoreOS](https://fedoraproject.org/coreos/), including the LTS image line used directly by Gina.

Fedora CoreOS remains the atomic, image-based operating-system foundation underneath uCore. Home Server Project stays intentionally close to that upstream work and adds only a small set of host-side administration, diagnostics, UPS and convenience tools rather than trying to become a separate all-in-one server distribution.

```text
Fedora CoreOS
      |
      v
Universal Blue uCore / uCore HCI LTS
      |
      v
Home Server Gina / Gina HCI
      |
      v
small Home Server Project tool layer
```

Home Server Gina is an independent community project and is not affiliated with or endorsed by Universal Blue or the Fedora Project.

## Download the installer ISO

One ISO supports all 11 editions. During installation, choose an image family, then select your edition.

| Image family | Minimal | Standard server | HCI (virtualization) |
| --- | --- | --- | --- |
| **Home Server Gina** | — | Home Server Gina LTS | Home Server Gina HCI LTS |
| Universal Blue uCore | uCore Minimal LTS | uCore LTS | uCore HCI LTS |
| Universal Blue uCore with NVIDIA Open | uCore Minimal LTS NVIDIA Open | uCore LTS NVIDIA Open | uCore HCI LTS NVIDIA Open |
| Universal Blue uCore with NVIDIA LTS | uCore Minimal LTS NVIDIA LTS | uCore LTS NVIDIA LTS | uCore HCI LTS NVIDIA LTS |

- [Download v1.1.0 for amd64 from GitHub](https://github.com/home-server-project/home-server-gina/releases/download/v1.1.0/home-server-installer-v1.1.0-amd64.iso)
- [Download from SourceForge](https://sourceforge.net/projects/homeservergina/files/hsp-gina-installer.iso/download) (alternative)

## Other Home Server Project OS

Prefer a slower-moving Enterprise Linux 10 foundation with a broader built-in home-server toolkit? See [Home Server Rose](https://github.com/home-server-project/home-server-rose).

Rose and Gina follow the same Home Server Project philosophy, but use different upstream foundations:

- **Rose** — AlmaLinux OS 10 / Enterprise Linux foundation, broader built-in host layer
- **Gina** — Fedora CoreOS + Universal Blue uCore LTS foundation, thinner downstream layer and newer LTS kernel line

## Images

The repository builds two image variants in parallel.

| Variant | LTS image | Upstream base | Purpose |
|---|---|---|---|
| Home Server Gina | `ghcr.io/home-server-project/home-server-gina:lts` | `ghcr.io/ublue-os/ucore:lts` | Thin home-server administration layer on uCore LTS |
| Home Server Gina HCI | `ghcr.io/home-server-project/home-server-gina-hci:lts` | `ghcr.io/ublue-os/ucore-hci:lts` | Same Home Server layer on the upstream uCore HCI LTS image, plus Gina's HCI-only utility |

### Release channels

| Channel | Moving tag | Source branch | Build trigger |
|---|---|---|---|
| LTS | `:lts` | `main` | Weekly on Saturday (UTC), relevant pushes to main, or manual run |
| Testing | `:testing` | `testing` | Manual only |

Testing is intentionally manual-only. Pushes to `testing` do not start image builds; the testing workflow is run only when a test image is actually needed.

## What is included

Gina deliberately keeps its custom layer small, so the individual tools remain useful to show directly.

| Tool | Purpose |
|---|---|
| NUT / NUT client | Native UPS monitoring and shutdown integration |
| UPSide | Cockpit interface for NUT |
| PowerTOP | Power diagnostics |
| NetBird | Alternative mesh-VPN client alongside upstream Tailscale |
| Homebrew | Optional CLI software through the verified uBlue Brew bootc integration |
| VirtUI Manager | Terminal libvirt/QEMU virtual machine manager — Gina HCI only |

The Fedora software added directly by Gina is declared in [`build_files/software.env`](build_files/software.env). Fedora packages follow the Fedora/uCore package sources. UPSide and VirtUI Manager are consumed as verified RPM artifacts from [Home Server Packages](https://github.com/home-server-project/home-server-packages). Homebrew integration is supplied by [uBlue Brew](https://github.com/ublue-os/brew), resolved to an exact signed digest for each build.

Everything else stays as close as possible to upstream uCore.

Applications such as Jellyfin, Plex, databases, media automation, download stacks, application servers and large monitoring platforms belong in containers rather than being baked into Gina.

## UPS and power

Native UPS integration is one of the main reasons this small downstream layer exists.

Gina includes NUT, the NUT client, UPSide and PowerTOP, but no machine-specific UPS configuration is baked into the image. UPS model, USB identity, credentials, shutdown thresholds and battery policy remain local to each server.

A system with no UPS should work normally.

PowerTOP is included for diagnostics only. Gina does not automatically enable `powertop --auto-tune`.

For UPSide configuration and troubleshooting, see [`docs/nut-upside-coreos-troubleshooting.md`](docs/nut-upside-coreos-troubleshooting.md).

## Networking

Upstream uCore already includes Tailscale. Gina additionally provides the native [NetBird](https://github.com/netbirdio/netbird) client for users who prefer NetBird or operate their own NetBird infrastructure.

No NetBird account, setup key or management-server configuration is included. NetBird is installed with its system service enabled, but remains unenrolled and unconfigured until the administrator connects it.

## Kernel scope

Gina does not maintain, replace or independently select a kernel.

The project builds only from the upstream **uCore LTS** and **uCore HCI LTS** image lines. The kernel delivered by those upstream LTS images is the kernel Gina receives.

Kernel regressions and kernel issues remain upstream issues.

## Installation

### Fresh install

For a fresh installation, there are two installation-media options:

- **Generic Installer ISO** — open the [Home Server Installer v1.1.0 release](https://github.com/home-server-project/home-server-gina/releases/tag/v1.1.0), download the published ISO and configure your password and/or SSH access during installation.
- **Personalized Builder ISO** — use [Home Server Gina Builder](https://github.com/home-server-project/home-server-gina-builder) to create fresh installation media with your SSH public key already embedded.

Both use the current published Home Server Installer release. In the Installer, choose one of the Gina targets:

- **Home Server Gina LTS** — `ghcr.io/home-server-project/home-server-gina:lts`
- **Home Server Gina HCI LTS** — `ghcr.io/home-server-project/home-server-gina-hci:lts`

The Installer also supports selected upstream uCore LTS targets. See the [Home Server Installer README](installer/) for the complete current target list, installation behavior, storage layout, SSH access and testing notes.

The Installer downloads, verifies and installs the selected image directly as the first bootable deployment. An internet connection is required during the normal installation path.

### Existing compatible bootc/uCore installation

For Home Server Gina:

```bash
sudo bootc switch ghcr.io/home-server-project/home-server-gina:lts
```

For Home Server Gina HCI:

```bash
sudo bootc switch ghcr.io/home-server-project/home-server-gina-hci:lts
```

Then reboot.

## Updates

The scheduled GitHub Actions workflow rebuilds Gina weekly from the current upstream uCore LTS images. Relevant repository changes and manual workflow runs can also build the stable images. The testing workflow is manual-only.

Fedora/uCore system content follows the upstream base images. UPSide and VirtUI Manager follow the verified `:stable` artifacts published by Home Server Packages. uBlue Brew follows its current `:latest` image, which Gina resolves to an exact digest and verifies with the uBlue signing key before composition. Homebrew updates its metadata normally through `brew update`; installed formula upgrades remain administrator-controlled.

The build then rechunks, publishes and signs the resulting images.

## Image signing and releases

Published images are signed with Cosign using the Home Server Project signing key.

The workflow signs the exact image digest published to GHCR. Successful builds also publish immutable tags in the existing format:

```text
lts-YYYYMMDD-<git-sha>
```

A Gina LTS release is created only after both the regular and HCI images are available with matching release tags.

These Gina GitHub Releases describe the signed Gina and Gina HCI operating-system image builds. Bootable installation media has a separate versioned release, [Home Server Installer v1.1.0](https://github.com/home-server-project/home-server-gina/releases/tag/v1.1.0).

Testing builds use the separate moving `:testing` tag plus a matching immutable testing tag and do not create GitHub Releases.

## Issue policy

Open an issue in this repository when the problem is caused by something Home Server Gina adds or integrates.

Examples:

- NUT or another Gina-added package failed to install
- UPSide, NetBird, Homebrew integration or another added utility is missing or packaged incorrectly
- VirtUI Manager integration is broken in Gina HCI
- the Home Server Project build workflow fails
- Gina image signing or publication is broken

If the same problem happens on plain upstream uCore or Fedora CoreOS, report it to the project that maintains that component.

Kernel regressions, hardware drivers, Fedora CoreOS problems, bootc/rpm-ostree problems, Podman, Cockpit itself, libvirt/KVM and core uCore services remain upstream responsibilities.

<details>
<summary><strong>Upstream issue trackers</strong></summary>

- [Universal Blue uCore](https://github.com/ublue-os/ucore/issues)
- [Fedora CoreOS](https://github.com/coreos/fedora-coreos-tracker/issues)
- [bootc](https://github.com/bootc-dev/bootc/issues)
- [rpm-ostree](https://github.com/coreos/rpm-ostree/issues)
- [Cockpit](https://github.com/cockpit-project/cockpit/issues)
- [Podman](https://github.com/containers/podman/issues)
- [Network UPS Tools](https://github.com/networkupstools/nut/issues)
- [UPSide](https://github.com/deviationist/cockpit-upside/issues)
- [NetBird](https://github.com/netbirdio/netbird/issues)
- [uBlue Brew](https://github.com/ublue-os/brew/issues)
- [Homebrew](https://github.com/Homebrew/brew/issues)
- [VirtUI Manager](https://github.com/aginies/virtui-manager/issues)

</details>

## Feature requests

Small host-side administration, diagnostic or hardware-management utilities can be considered for Gina.

Large applications and services that naturally belong in containers should stay out of the OS image. The goal is to keep the Gina-specific layer small and understandable.

## Architectures

Currently published and tested by this project:

```text
x86_64 / amd64
```

ARM64 is not currently published by Gina.

## Upstream and references

<details>
<summary><strong>Project and upstream links</strong></summary>

- [Fedora CoreOS](https://fedoraproject.org/coreos/)
- [Universal Blue uCore](https://github.com/ublue-os/ucore)
- [Universal Blue image-template](https://github.com/ublue-os/image-template)
- [uBlue Brew](https://github.com/ublue-os/brew)
- [Homebrew](https://brew.sh/)
- [Home Server Packages](https://github.com/home-server-project/home-server-packages)
- [Home Server Rose](https://github.com/home-server-project/home-server-rose)
- [Home Server Project](https://github.com/home-server-project)
- [Home Server Gina Builder](https://github.com/home-server-project/home-server-gina-builder)
- [Home Server Installer](installer/)

</details>

See [`UPSTREAM.md`](UPSTREAM.md) for upstream attribution and relationship details.

## License

Apache-2.0. Third-party software included in the images retains its own upstream license. See [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md) for direct third-party additions and notices.
