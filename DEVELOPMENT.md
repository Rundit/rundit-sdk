# Developing and publishing the Rundit SDK

This repository generates [@rundit-sdk/client](packages/client/README.md) and
[@rundit-sdk/embed](packages/embed/README.md) from [the OpenAPI contract](spec/sdk.openapi.json).

## Work from the committed spec

Use Node 24 and run these commands from the SDK root. Generation rewrites `packages/`,
including the package documentation and agent instructions. Check for local edits first.
Make generator changes in [scripts](scripts/) and review the resulting diff.

```sh
npm ci
npm run sdk:generate
npm run sdk:check-surface
npm run sdk:check-wire-contract
```

The surface check looks for internal references and type-checks a consumer. The wire tests
exercise generated requests and responses, including a redirect test that binds to localhost.

To compare with the published preview, run the following with npm registry access.
Substitute `latest` for `rc` to check against stable.

```sh
npm run sdk:detect-drift -- rc
SDK_DIST_TAG=rc npm run sdk:check-compatibility
```

## Publishing to npm

[Publish SDK Packages](.github/workflows/publish.yml) runs when a push to either
branch below changes `spec/sdk.openapi.json`. Maintainers can also run it manually.
The workflow uses npm trusted publishing with provenance.

| SDK branch | npm tag | Release |
| --- | --- | --- |
| `develop` | `rc` | Preview packages are published without committing the generated output. |
| `production` | `latest` | The workflow bumps `versions.json`, regenerates and publishes the packages, then commits `packages/` and `versions.json` to the branch. |

### When a release runs

The drift check compares only `paths` and `components` in each generated
`openapi.json` with the corresponding file published under the target npm tag.
If both packages match, the workflow skips publication.

To publish a generator-only fix that changes runtime code, types or documentation
without changing those fields, run the workflow manually on the intended branch
with `force_publish=true`. This bypasses the drift check. The surface, wire contract
and compatibility checks still run.

The compatibility check compares each package with the target npm tag. Breaking
changes produce warnings by default for pre-1.0 packages. Set
`SDK_ENFORCE_BREAKING=true` locally to make them fail the check. For intentional
breaking changes, the manual workflow accepts `allow_breaking` independently of
`force_publish`.

### How versions are chosen

Both channels classify the client against npm’s stable `latest` tag. After
generation, run `npm run sdk:classify-bump -- latest client` to check the bump.
Pre-1.0 breaking changes get a minor bump by default. Embed keeps its patch
bump. If publication runs with an unchanged client contract, the client also
gets a patch.

For previews the generator takes the higher of each package’s version in
[versions.json](versions.json) and its stable npm version. The workflow passes
the client bump via `SDK_PRERELEASE_BUMP_CLIENT` and appends `-rc.<run_number>`.
From `0.3.10`, run 42 with a client minor bump produces `0.4.0-rc.42` for the
client and `0.3.11-rc.42` for Embed. Production applies the same bumps to
`versions.json` before generation and publishes `0.4.0` and `0.3.11` respectively.
