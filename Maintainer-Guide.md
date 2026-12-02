# Maintainer guide

## Branches

| Branch | Holds |
|---|---|
| `main` | the application, one signed commit during development |
| `backup/main-<commit>` | the previous `main`, kept at every snapshot of the application |
| `extensions` | admitted extensions, their guide and submission workflows |
| `submission/<name>-<date>` | one extension's submission, as a PR into `extensions` |

## Development prerelease

1. Actions → **Development release** → Run workflow: channel `dev` (or `pre`), and a build number higher than any
   published one.
   ```sh
   gh workflow run release.yml --repo axxa-dev/Peersus --ref main -f channel=dev -f build=<N>
   ```
2. CI builds and signs the Linux archive, the AppImage and the Android APKs, and builds the Flatpak bundle.
3. It stops at **Review deployments** (`application-release-publication`): approve to publish the prerelease.

## Admitting an extension

After `review:maintainer`: Actions → **Admit reviewed extension** with five values (`id@version`, PR, CI run, exact
commit, SHA-256 of `review.json`). Approve it in `extension-approval`. It signs and stages; publishing the release
`extension/<id>/v<version>`, merging and refreshing the website follow separately.

## CI runners

Heavy jobs (the Linux gate, the PR resource comparison, the prerelease and Flatpak builds, a submission's build) run on
Blacksmith while its free monthly minutes and its health allow, else on the fallback. The **Runner budget** workflow
keeps the count every 15 minutes. Repository variables:

| Variable | Default | Effect |
|---|---|---|
| `CI_RUNNER_MODE` | `auto` | `blacksmith`, `avrea` or `github` forces one |
| `CI_BLACKSMITH_BUDGET` | `2400` | Blacksmith minutes this repository may use a month |
| `CI_FALLBACK_RUNNER` | `avrea-ubuntu-24.04-2-vcpu` | where heavy jobs go otherwise |

Details: [development](https://github.com/axxa-dev/Peersus/blob/main/docs/development.md).
