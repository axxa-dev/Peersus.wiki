# Submitting an extension

An extension depends only on the `peersus-api` contract. The guide on the
[`extensions` branch](https://github.com/axxa-dev/Peersus/blob/extensions/README.md) is the full checklist; in short:

1. Fork, branch from `extensions`, and add your extension under `extension/<name>/`, nothing else.
2. WebAssembly is mandatory and must build, test and package for Linux, Android and macOS (Windows optional).
3. The manifest carries at least one **license** and one **notice** page.
4. Open one pull request **into `extensions`** with the extension template filled in.

## What happens to the pull request

| Label | Set by | Meaning |
|---|---|---|
| `scope:extension`, `platform:*` | triage | what the PR changes |
| `run:ci` | maintainer | start the checks (again after each push) |
| `review:waived` | maintainer | do not wait for review bots; never skips an unresolved thread |
| `ci:pending` / `ci:failed` / `ci:passed` | triage | CI state of the **latest** commit, not approval |
| `review:maintainer` | triage | CI passed, reviewers done, no open thread: the maintainers are assigned and asked to review |

Then the maintainer decides. **Admission** is a separate protected step that signs and stages that exact revision and
its packages; publishing the version and merging are further maintainer actions. Opening a PR, a label or green CI
publishes nothing.
