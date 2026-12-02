# Updates and channels

A build follows one **channel**, fixed when it is built:

| Channel | For | Published |
|---|---|---|
| `dev` | development builds, mostly trials | yes, as GitHub prereleases `v0.1.0-dev.N` |
| `pre` | prereleases for testers | when the maintainer publishes one |
| `stable` | releases | not yet; a product build does not update itself |

A build never switches channel by itself and refuses a release of another channel even when its signature is valid.
Every build keeps the version `0.1.0`; builds differ by their build number, commit and file digests.

## What Peersus does

- Every six hours it looks for a newer release of its channel.
- It verifies the release's signed list and the SHA-256 of each file before any installer sees it, and takes only a
  build newer than the one running (and never older than the newest it ever verified).
- At every start it compares its own programs with the signed list of the release they came from and puts back any
  that are missing or damaged.

## What you control

**Settings → Device → Updates** has two switches, both off by default:

- **Update automatically**: off, Peersus says a version is available and waits for *Update now*.
- **Restart after an update**: off, it offers *Restart now*. It never restarts during a transfer or a pairing.

## Where it can replace itself

| Installation | Self-update |
|---|---|
| Linux, a folder of programs you can write to (the installer's) | yes |
| Linux AppImage or Flatpak, or a folder you cannot write | no; it says who keeps it current |
| Android community build | yes, when Stellar or Shizuku is running and allowed Peersus |
| Windows, macOS | not yet |

Extensions update through the Store, each with its own switch ([[Extensions and the Store]]).
Full contract: [application updates](https://github.com/axxa-dev/Peersus/blob/main/docs/app-update.md).
