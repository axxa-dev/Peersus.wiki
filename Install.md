# Install

Download Peersus only from [the download page](https://peersus.axxa.dev/install.html) or the project's
[GitHub releases](https://github.com/axxa-dev/Peersus/releases), never a copy under its name elsewhere.

The published builds are **development prereleases** (`v0.1.0-dev.N`): built by CI from `main`, signed with the
maintainer's `dev` update key, and approved by the maintainer before they are published. Expect changes.

## Linux

**One command** (x86_64): downloads the newest development prerelease, checks the signed list of digests with
`openssl` and `sha256sum` before anything of Peersus runs, and installs it for your user.

```sh
curl -fsSL https://peersus.axxa.dev/install.sh | sh
```

Or take a file from a release (older prereleases do not have every format):

| File | What it is | Updates itself |
|---|---|---|
| `peersus-…-linux-x86_64.tar.gz` | the programs in one folder | yes, in a folder you can write to |
| `peersus-…-linux-x86_64.AppImage` | one file you make executable and run | no; download the newer file |
| `peersus-…-linux-x86_64.flatpak` | a Flatpak bundle: `flatpak install --user <file>` (needs the Flathub remote for its runtime) | no; install the newer bundle |

Check a downloaded file against the release's list: `sha256sum -c --ignore-missing SHA256SUMS`. The list itself is
signed (`SHA256SUMS.sig`); Peersus and the installer verify that signature. The Flatpak bundle is outside the update
list (Peersus never installs a Flatpak) and carries GitHub build provenance instead:
`gh attestation verify <file> --repo axxa-dev/Peersus`.

A working desktop secret service (keyring) is needed for the device identity to persist.

## Android

Android 12 (API 31) or newer. Each release has one APK per architecture: `android-aarch64` for phones and tablets,
`android-x86_64` for emulators and x86 devices. Install it as any downloaded APK. It replaces an earlier Peersus build
of the same signer without removing your data, and Android refuses an older build.

## Windows and macOS

There are no packages yet. macOS needs a signed and notarized application before another Mac opens it, and Windows has
no packaging; both remain [[Building from Source]] experiments.

## First start

Peersus starts with no extension installed. Continue with [[Pairing and Transfers]].
