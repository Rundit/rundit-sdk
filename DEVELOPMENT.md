# Developing and publishing the Rundit SDK

This public repository generates [@rundit-sdk/client](packages/client/README.md) and
[@rundit-sdk/embed](packages/embed/README.md) from [the OpenAPI contract](spec/sdk.openapi.json).
The API is defined in `rundit-platform/rundit-backend/src/sdk-api/`. Only the emitted
spec crosses from the private Platform monorepo into this repository.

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

## Test a Platform API change locally

Contributors with Platform access can use sibling `rundit-platform/` and `rundit-sdk/`
checkouts. Install dependencies once with `npm ci` here and `npm install` in Platform.
Check for uncommitted changes in `spec/` and `packages/` before the next step.

From the **Platform root**, run

```sh
npm run build:local -w rundit-mcp -- --regen-sdk
```

This emits the backend spec, replaces `spec/sdk.openapi.json` here, regenerates the
SDK, links Platform's installed client to `packages/client` and rebuilds the MCP server.
Use `--sdk-dir=/absolute/path/to/rundit-sdk` after `--regen-sdk` for a different checkout.
Run the SDK checks above from this repository after regeneration.

To switch Platform back to its published dependency, run
`npm run build:local -w rundit-mcp -- --remove` there. This runs `npm install` in Platform.
Review both working trees afterwards. Removing the link leaves local SDK output in place.
Leave the spec sync and release commits to CI.

## How a spec reaches npm

Platform's `.github/workflows/pipeline.yml` generates the spec during backend checks.
When deployment is enabled and the backend deploy succeeds, the selected `ship-sdk-spec`
job uses a GitHub App to push a changed spec to the SDK branch configured in
`.github/deploy-targets.yml`. The test target maps Platform `main` to SDK `develop`.
Check the target configuration before assuming another environment ships a spec.

[Publish SDK Packages](.github/workflows/publish.yml) runs on pushes that change
`spec/sdk.openapi.json` on these SDK branches, or on manual dispatch.

| SDK branch | npm tag | Version and repository updates |
| --- | --- | --- |
| `develop` | `rc` | For each package, take the higher of its version in `versions.json` and its npm `latest` version, bump the patch, then append `-rc.<run_number>`. Preview output stays in CI. |
| `production` | `latest` | Bump `versions.json`, regenerate, publish, then commit `packages/` and `versions.json` back to the branch. |

1. Generate from the committed spec. The drift check compares only `paths` and
   `components` in each package's generated `openapi.json` with those in the package
   published under the target npm tag. If they match for both packages, CI skips
   publication. To publish a generator-only fix that changes runtime code, types or
   documentation without changing those fields, run the workflow manually with
   `force_publish=true`.
2. Before publishing, check the surface, wire contract and compatibility with that tag.
   Breaking changes warn for pre-1.0 packages by default. Set `SDK_ENFORCE_BREAKING=true`
   locally to enforce the gate there too. The manual `allow_breaking` input permits an
   intentional break independently of `force_publish`.
3. The workflow currently sets the bump to **patch** for both channels.
   `npm run sdk:classify-bump -- latest` is available for analysis. Its result does
   not determine the release version.
4. Publish with npm provenance. After a successful publish the workflow requests a
   hosted MCP rebuild, even if the stable source commit fails. Check the rollout
   separately before retrying a failed run. Platform also checks the publish run
   and npm tag before deploying MCP for a new SDK release.

## Maintainer checklist

- The Platform GitHub App needs access to push the spec and read workflow runs in
  `Rundit/rundit-sdk`. Branch rules must also permit the stable release commit from
  GitHub Actions. Check both identities when investigating push failures.
- Both npm packages use GitHub Actions trusted publishing with owner `Rundit`,
  repository `rundit-sdk` and workflow filename `publish.yml`. The job updates npm
  and requests `id-token: write` for OIDC and `contents: write` for release commits.
- Keep the Cloud 66 hooks for the MCP service in `CLOUD66_MCP_REDEPLOY_HOOK_TEST`
  (preview) and `CLOUD66_MCP_REDEPLOY_HOOK_PROD` (stable). Check the build and
  deployment in Cloud 66 without logging hook URLs.
