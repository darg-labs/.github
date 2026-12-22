# Releasing Darg Labs projects

This standard applies to every Darg Labs repository that does not have its own `RELEASING.md`.

## How a release is made

- **Releases are GitHub releases.** Each one has a tag (`v0.2.0`), notes taken from the repository's `CHANGELOG.md`, and any artefacts attached to it.
- **Every repository keeps a `CHANGELOG.md`** in the [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) format, with an `Unreleased` section at the top. A pull request that changes behaviour, a result or a published environment adds a line there. A release moves those lines under the new version and date.
- **Tags land only on a commit whose CI passed** on `main`. Don't tag a commit that hasn't finished CI, and never re-point a published tag; fix forward with a new version.
- **Drafts come first.** A release is created as a draft, its notes and artefacts are checked, and a maintainer then publishes it.
- **Results travel with the release.** If a release changes a number in a README or `CLAIMS.md`, the receipt for that number is committed before the tag, so the tagged commit reproduces it.
- **Package registries are not set up yet.** No project publishes to PyPI or crates.io today. Setting that up, including creating the registry projects, needs the owner's approval first; when it happens, it follows the rules below.

Releases are made by the maintainers.

## Prefer no secret at all

Where a registry supports **trusted publishing** (OpenID Connect from GitHub Actions), use it instead of a long-lived token. Each package is configured once on the registry's website, and the workflow needs `permissions: id-token: write`.

| Registry | How to publish | Secret needed |
|---|---|---|
| PyPI | `pypa/gh-action-pypi-publish` with a trusted publisher on pypi.org (environment `pypi`) | none |
| crates.io | `rust-lang/crates-io-auth-action` with a trusted publisher on crates.io | none (fallback: `CARGO_REGISTRY_TOKEN`) |
| npm | `npm publish --provenance` with a trusted publisher on npmjs.com | none (fallback: `NPM_TOKEN`) |
| GitHub Container Registry | `docker/login-action` with `GITHUB_TOKEN` and `packages: write` | none |

## Standard secret names

When a secret is unavoidable, use these names, set once as **organisation secrets** so every repository inherits them. Don't invent new names for the same thing.

| Secret | What it is | Used for |
|---|---|---|
| `PACKAGE_REPOS_TOKEN` | Fine-grained personal access token with **Contents: read and write** on the organisation's package repositories only (a Homebrew tap, a Scoop bucket, a winget fork) | Updating Homebrew formulae, Scoop manifests and similar after a release |
| `CARGO_REGISTRY_TOKEN` | crates.io API token scoped to `publish-update` for the organisation's crates | `cargo publish` until trusted publishing is configured |
| `NPM_TOKEN` | npm granular access token, publish rights on the organisation's packages | `npm publish` until trusted publishing is configured |
| `DOCKERHUB_USERNAME`, `DOCKERHUB_TOKEN` | Docker Hub user and access token | Only for projects that also publish to Docker Hub; prefer GHCR |
| `AUR_SSH_PRIVATE_KEY` | SSH key registered with the AUR account | Arch User Repository packages |
| `CHOCOLATEY_API_KEY`, `WINGET_TOKEN`, `SNAPCRAFT_STORE_CREDENTIALS`, `NUGET_API_KEY`, `RUBYGEMS_API_KEY`, `VSCE_PAT`, `OVSX_PAT` | Store-specific credentials, named as each store's documentation does | Only the projects that publish there |
| `<PROJECT>_SIGNING_KEY` | Project-specific signing key, e.g. `WAREMAX_SIGNING_KEY` | Signing release artefacts or indexes |

Code-signing secrets for desktop apps keep the names their tooling expects (`APPLE_CERTIFICATE`, `APPLE_CERTIFICATE_PASSWORD`, `APPLE_ID`, `APPLE_PASSWORD`, `APPLE_TEAM_ID`, `APPLE_SIGNING_IDENTITY`, `WINDOWS_CERTIFICATE`, `WINDOWS_CERTIFICATE_PASSWORD`, `TAURI_SIGNING_PRIVATE_KEY`, `TAURI_SIGNING_PRIVATE_KEY_PASSWORD`).

## Rules

- Never print secrets, and never pass them to steps that run pull-request code.
- Release jobs run only on tags or published releases, never on `pull_request` or `pull_request_target`.
- Give each job the least permissions it needs; set `permissions: {}` or `contents: read` at the top of the workflow and widen per job.
- Pin third-party actions to a full commit SHA, with the version in a comment.
- A failed publish must fail the job. Don't hide it with `|| true` or `|| echo`.
