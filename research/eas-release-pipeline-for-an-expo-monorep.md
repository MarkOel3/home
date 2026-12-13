# EAS release pipeline for an Expo SDK 58 pnpm/Turborepo monorepo

- **Researched:** 2026-12-13
- **Stack assumed:** Expo SDK 58 (React Native 0.88), pnpm workspaces + Turborepo, app at `apps/<app>`, React Native Firebase v27, one Firebase project per environment, `APP_VARIANT` switching in `app.config.ts`, iOS + Android only, CNG with gitignored `ios/` / `android/`, development builds (no Expo Go), CI on GitHub Actions.
- **Versions checked:** EAS CLI 28.3.1 (2026-12-12) [eas-cli CHANGELOG](https://github.com/expo/eas-cli/blob/main/CHANGELOG.md); expo/expo-github-action 9.0.2 (2026-11-06) [releases](https://github.com/expo/expo-github-action/releases); Expo SDK 58 released 2026-10-15 [expo.dev/changelog](https://expo.dev/changelog); `@expo/fingerprint` ~0.22.0 for SDK 58 [fingerprint docs](https://docs.expo.dev/versions/latest/sdk/fingerprint/); RNFB v27 tested on Expo 58.0.0 [rnfirebase.io](https://rnfirebase.io/). Most docs.expo.dev pages cited were last modified 2026-11-02 to 2026-12-01.
- **Naming note:** Expo now brands the services as "Expo Services" (Expo Build, Expo Update, Expo Submit, Expo Workflows). The CLI, `eas.json` and doc URLs still say `eas` [expo.dev/pricing](https://expo.dev/pricing). This document uses "EAS" for the CLI and the services.

## TL;DR

1. Keep `eas.json` (and any `credentials.json`) in `apps/<app>/` and run every `eas` command from that directory [src](https://docs.expo.dev/build-reference/build-with-monorepos/). Use three build profiles that map one-to-one to the three default EAS environments (`development`, `preview`, `production`), plus a `development-simulator` profile that `extends` `development`. Custom environment names need the **Production or Enterprise** plan, not just any paid plan [src](https://docs.expo.dev/eas/environment-variables/manage/) [src](https://expo.dev/pricing).
2. Use **`runtimeVersion: { policy: "fingerprint" }`** for an agent-owned repo. An agent will forget to bump `version` when it adds a native dependency, and `appVersion` silently ships incompatible updates in that case [src](https://docs.expo.dev/eas-update/runtime-versions/). The fingerprint policy removes that failure mode, and SDK 58's new `balanced` preset stops version bumps and `node_modules` noise from changing the hash [src](https://expo.dev/changelog/sdk-58). Caveat: one Expo page still calls `appVersion` "the recommended configuration" and fingerprint "experimental" (see Caveats).
3. Let CI decide between OTA and a rebuild: compute the fingerprint (`eas fingerprint:generate`), look for a finished build with that hash (`eas build:list --fingerprint-hash`), then publish an update if one exists or start a build if not [eas-cli README](https://github.com/expo/eas-cli/blob/main/packages/eas-cli/README.md) [src](https://docs.expo.dev/eas/workflows/examples/deploy-to-production/).
4. Use the simple model: **channel = build profile name, branch = channel name**. Roll out with `eas update --rollout-percentage`, roll back with `eas update:rollback`, and promote with `eas update:republish --destination-channel production` [src](https://docs.expo.dev/eas-update/deployment/) [src](https://docs.expo.dev/eas-update/rollouts/).
5. Versioning: set `cli.appVersionSource: "remote"` and `autoIncrement: true` on `production`. Expo recommends this since EAS CLI 12.0.0 [src](https://docs.expo.dev/build-reference/app-versions/). The human still bumps the user-facing `version` for each store release.
6. Submit: commit only non-secret IDs (`ascAppId`, `track`, `releaseStatus`) in `eas.json`. Upload the ASC API key and the Google service-account key to Expo's servers with `eas credentials`, so no key paths are needed in the repo [src](https://docs.expo.dev/eas/json/) [src](https://docs.expo.dev/submit/ios/) [src](https://docs.expo.dev/submit/android/).
7. Put **all** variables, including `APP_VARIANT` and the Firebase config files (file-type variables), in EAS environments. `eas update --environment <env>` is required on SDK ≥55 and uses **only** server-side variables. It ignores `.env` files and does **not** read the `env` block in `eas.json` [src](https://docs.expo.dev/eas/environment-variables/usage/) [src](https://docs.expo.dev/eas/environment-variables/faq/). `eas secret` was deprecated in EAS CLI 13.4.0 and is gone from the 28.x command list [src](https://github.com/expo/eas-cli/blob/main/CHANGELOG.md) [src](https://github.com/expo/eas-cli/blob/main/packages/eas-cli/README.md).
8. CI: run GitHub Actions with `expo/expo-github-action` (setup + `EXPO_TOKEN` from a robot-user token), build in the cloud with `--no-wait`, and post PR comments with the `preview` sub-action. The `continuous-deploy-fingerprint` sub-action exists but is labeled "not yet ready for use" [src](https://github.com/expo/expo-github-action/tree/main/continuous-deploy-fingerprint). GH Actions can trigger EAS Workflows (`eas workflow:run` or the REST API) [src](https://docs.expo.dev/eas/workflows/rest-api/). For this stack that adds a second CI system for little gain.
9. Human-only steps: Expo account/org and robot token, Apple Developer membership and ASC team API key, Play Console app and service account, first credential generation, iOS device registration, and the `EXPO_TOKEN` GitHub secret. A shared skill should take owner, projectId and bundle IDs from the app's own config or env and never hardcode them. Put the repeatable parts in an idempotent bootstrap script (sketch below).

---

## Recommendation for our stack

### Layout

```
repo/
  pnpm-workspace.yaml
  package.json              # "packageManager": "pnpm@<x.y.z>", engines.node
  turbo.json
  apps/<app>/
    app.config.ts           # APP_VARIANT switch, reads file-var paths
    eas.json                # build/submit profiles live HERE, not at repo root
    package.json
    (ios/ android/ gitignored - CNG)
  .github/workflows/eas.yml
```

Facts behind this layout:
- Run EAS CLI from the app directory. `eas.json` and `credentials.json` belong in the app root, and each app in a monorepo has its own copy [src](https://docs.expo.dev/build-reference/build-with-monorepos/).
- The EAS build worker detects the package manager from the lockfile and resolves the workspace root with `@expo/package-manager`. That is how a root `pnpm-lock.yaml` gets used. You can override it with `EAS_OVERRIDE_PACKAGE_MANAGER` / `EAS_FALLBACK_PACKAGE_MANAGER` [build-tools packageManager.ts](https://github.com/expo/eas-cli/blob/main/packages/build-tools/src/utils/packageManager.ts).
- From SDK 54, Expo supports pnpm's default isolated installs. If isolated installs cause trouble, fall back to `nodeLinker: hoisted` in `pnpm-workspace.yaml`. Metro is configured automatically for monorepos (SDK 52+), and on SDK 55+ `autolinkingModuleResolution` is turned on automatically in monorepos. Duplicate `react-native` or native-module versions are not supported [src](https://docs.expo.dev/guides/monorepos/).
- If workspace packages need a build step before the app builds, use a `postinstall` script in the app's `package.json`. The docs' example is `"postinstall": "cd ../.. && yarn build"`; adapt it to `pnpm turbo run build --filter=<app>^...` [src](https://docs.expo.dev/build-reference/build-with-monorepos/).

### `eas.json` sketch (`apps/<app>/eas.json`)

```json
{
  "cli": {
    "version": ">= 28.0.0",
    "appVersionSource": "remote",
    "requireCommit": true,
    "promptToConfigurePushNotifications": false
  },
  "build": {
    "base": {
      "node": "22.23.2",
      "pnpm": "11.27.0",
      "android": { "image": "sdk-58" },
      "ios": { "image": "sdk-58" }
    },
    "development": {
      "extends": "base",
      "developmentClient": true,
      "distribution": "internal",
      "environment": "development"
    },
    "development-simulator": {
      "extends": "development",
      "ios": { "simulator": true }
    },
    "preview": {
      "extends": "base",
      "distribution": "internal",
      "environment": "preview",
      "channel": "preview"
    },
    "production": {
      "extends": "base",
      "distribution": "store",
      "environment": "production",
      "channel": "production",
      "autoIncrement": true
    }
  },
  "submit": {
    "production": {
      "android": { "track": "internal", "releaseStatus": "draft" },
      "ios": { "ascAppId": "<filled in by bootstrap, not secret>" }
    }
  }
}
```

Notes on the sketch:
- `environment` picks which EAS environment's variables a build uses. If it is omitted, EAS infers `production` for `distribution: store`, `development` for `developmentClient: true`, and `preview` otherwise. Setting it explicitly is the FAQ's recommendation [src](https://docs.expo.dev/eas/environment-variables/usage/) [src](https://docs.expo.dev/eas/environment-variables/faq/).
- `channel` "has no effect when `developmentClient` is set to `true`", so `development` has no channel. Dev builds can load updates from any channel with a compatible runtime [src](https://docs.expo.dev/eas/json/) [src](https://docs.expo.dev/eas-update/deployment/).
- `ios.simulator: true` produces a simulator build. Expo suggests a separate `development-simulator` profile. `eas build:dev` looks for that profile by default, reuses a build whose fingerprint matches, and otherwise creates one [src](https://docs.expo.dev/build/eas-json/) [src](https://github.com/expo/eas-cli/blob/main/packages/eas-cli/README.md).
- `extends` chains up to 5 levels deep and can't be set per platform [src](https://docs.expo.dev/build/eas-json/) [src](https://docs.expo.dev/eas/json/).
- `node` and `pnpm` pin tool versions for cloud builds. `corepack: true` is the alternative if you prefer honoring `packageManager` (default `false`) [src](https://docs.expo.dev/eas/json/). The SDK 58 Android image ships Node 22.23.2 / pnpm 11.27.0, and the iOS `sdk-58` image is `macos-tahoe-26.6-xcode-27.1` [src](https://docs.expo.dev/build-reference/infrastructure/). The values above are illustrative. Pin them to whatever the repo's `packageManager` / `.nvmrc` say. SDK 58 requires Node 22.13+, 24.3+, or 26+ [src](https://expo.dev/changelog/sdk-58).
- Image aliases such as `sdk-58` and `auto` exist. Pinning a full image name gives the most stability [src](https://docs.expo.dev/build-reference/infrastructure/). Whether the `image` key is accepted at the profile root vs per platform: **unverified**. It is shown per platform here.
- APP_VARIANT is **not** set in the `eas.json` `env` block, on purpose. `eas update` doesn't read build-profile `env`, so a variant defined only there would resolve differently at update time. Define `APP_VARIANT` as a plain-text EAS variable in each environment instead (section 7). The Expo tutorial uses `eas.json` `env` for `APP_VARIANT` [src](https://docs.expo.dev/tutorial/eas/multiple-app-variants/). That works for builds but not for `eas update --environment` on SDK ≥55 (inference from [src](https://docs.expo.dev/eas/environment-variables/usage/)).
- `requireCommit: true` makes `eas build` / `eas update` refuse a dirty tree [src](https://docs.expo.dev/eas/json/). That suits agents.

### `app.config.ts` essentials

```ts
import type { ConfigContext, ExpoConfig } from 'expo/config';

const variant = (process.env.APP_VARIANT ?? 'development') as 'development' | 'preview' | 'production';
const suffix = variant === 'production' ? '' : '.' + variant;   // unique IDs per variant
const BASE_ID = process.env.APP_BUNDLE_ID_BASE!;                // committed or env; never in a shared skill

export default ({ config }: ConfigContext): ExpoConfig => ({
  ...config,
  name: variant === 'production' ? 'App' : 'App (' + variant + ')',
  slug: 'app',
  version: '1.0.0',                          // human-owned, store-visible
  runtimeVersion: { policy: 'fingerprint' },
  ios: {
    ...config.ios,
    bundleIdentifier: BASE_ID + suffix,
    googleServicesFile: process.env.GOOGLE_SERVICE_INFO_PLIST ?? './firebase/' + variant + '/GoogleService-Info.plist',
  },
  android: {
    ...config.android,
    package: BASE_ID + suffix,
    googleServicesFile: process.env.GOOGLE_SERVICES_JSON ?? './firebase/' + variant + '/google-services.json',
  },
  plugins: [
    '@react-native-firebase/app',
    ['expo-build-properties', { ios: { useFrameworks: 'dynamic' } }],
  ],
  extra: { eas: { projectId: process.env.EAS_PROJECT_ID } },
  owner: process.env.EXPO_OWNER,
  updates: { url: 'https://u.expo.dev/' + process.env.EAS_PROJECT_ID },
});
```

- Each variant needs a unique bundle ID / application ID to install side by side. Changing the IDs makes EAS CLI prompt for a new keystore and provisioning profile [src](https://docs.expo.dev/tutorial/eas/multiple-app-variants/).
- The `GOOGLE_SERVICES_JSON ?? local path` fallback pattern comes straight from Expo's docs [src](https://docs.expo.dev/eas/environment-variables/faq/) [src](https://docs.expo.dev/eas/environment-variables/manage/).
- RNFB v27 under Expo: configure via config plugins, set `android/ios.googleServicesFile`, and use `expo-build-properties` with `useFrameworks: "dynamic"`. Don't use `static`: v27 is SPM-only, and static linkage makes pod install and prebuild fail. RNFB v26+ requires the New Architecture, Xcode ≥ 26.2, Android minSdk 24, and iOS 15.0. Expo Go is not supported [src](https://rnfirebase.io/).
- **Where projectId/owner come from:** `EXPO_TOKEN=... eas init --force --non-interactive` links the project. Commands fail with "EAS project not configured" if `extra.eas.projectId` is unset [src](https://docs.expo.dev/accounts/programmatic-access/). `owner` defaults to the logged-in user if omitted, so set it for org-owned projects [src](https://docs.expo.dev/versions/latest/config/app/). EAS CLI does **not** load `.env` files when it resolves app config [src](https://docs.expo.dev/eas/environment-variables/faq/). So if projectId/owner come from env vars, they must be exported in the shell or CI. In practice, committing the projectId and owner **in the app repo** is fine because neither is secret. The rule against hardcoding applies to the **shared skill**, which should read them from the target repo's config. How `eas init` edits a dynamic `app.config.ts` (whether it writes the value or prints instructions): **unverified**.

### GitHub Actions workflow sketch (`.github/workflows/eas.yml`)

```yaml
name: eas
on:
  pull_request:
  push:
    branches: [main]
  workflow_dispatch:
    inputs:
      profile: { type: choice, options: [preview, production], default: production }

permissions:
  contents: read
  pull-requests: write          # needed for preview comments

concurrency:
  group: eas-${{ github.ref }}
  cancel-in-progress: ${{ github.event_name == 'pull_request' }}

env:
  APP_DIR: apps/<app>
  PROFILE: ${{ github.event_name == 'pull_request' && 'preview' || (inputs.profile || 'production') }}

jobs:
  ship:
    runs-on: ubuntu-latest
    steps:
      - name: Check EXPO_TOKEN
        run: |
          if [ -z "${{ secrets.EXPO_TOKEN }}" ]; then echo "EXPO_TOKEN missing"; exit 1; fi
      - uses: actions/checkout@v5
      - uses: pnpm/action-setup@v4            # third-party; reads "packageManager"
      - uses: actions/setup-node@v6
        with: { node-version-file: .nvmrc, cache: pnpm }
      - run: pnpm install --frozen-lockfile
      - uses: expo/expo-github-action@v8      # 9.0.2 is latest release; docs still show @v8
        with:
          eas-version: latest                  # or pin, matching eas.json cli.version
          packager: pnpm
          token: ${{ secrets.EXPO_TOKEN }}

      # Decide: OTA update vs new native build, per platform
      - id: decide
        working-directory: ${{ env.APP_DIR }}
        run: |
          need_build=""
          for p in ios android; do
            hash=$(eas fingerprint:generate -p $p --build-profile "$PROFILE" --json | jq -r '.hash')
            n=$(eas build:list -p $p --build-profile "$PROFILE" --fingerprint-hash "$hash" \
                  --status finished --limit 1 --json | jq 'length')
            [ "$n" = "0" ] && need_build="$need_build $p"
          done
          echo "need_build=${need_build# }" >> "$GITHUB_OUTPUT"

      - name: Build (native changed)
        if: steps.decide.outputs.need_build != ''
        working-directory: ${{ env.APP_DIR }}
        run: |
          for p in ${{ steps.decide.outputs.need_build }}; do
            eas build -p $p --profile "$PROFILE" --non-interactive --no-wait \
              ${{ env.PROFILE == 'production' && '--auto-submit' || '' }}
          done

      - name: OTA update (JS-only) - PR preview with QR comment
        if: steps.decide.outputs.need_build == '' && github.event_name == 'pull_request'
        uses: expo/expo-github-action/preview@v8
        with:
          working-directory: ${{ env.APP_DIR }}
          command: eas update --branch pr-${{ github.event.number }} --environment preview --non-interactive --message "${{ github.event.pull_request.title }}"

      - name: OTA update (JS-only) - main / dispatch
        if: steps.decide.outputs.need_build == '' && github.event_name != 'pull_request'
        working-directory: ${{ env.APP_DIR }}
        run: eas update --channel "$PROFILE" --environment "$PROFILE" --non-interactive --auto
```

Grounding and gaps in this sketch:
- Expo's own CI examples use `actions/checkout@v5`, `actions/setup-node@v6`, `expo/expo-github-action@v8` with `eas-version: latest` and `token: ${{ secrets.EXPO_TOKEN }}`. They also add the "Check for EXPO_TOKEN" step and the `pull-requests: write` permission for the preview comment [src](https://docs.expo.dev/eas-update/github-actions/) [src](https://docs.expo.dev/build/building-on-ci/). The action's `packager` input picks the package manager used to install the CLIs (default `yarn`) [action.yml](https://github.com/expo/expo-github-action/blob/main/action.yml). `actions/setup-node` needs pnpm installed first for `cache: pnpm` [src](https://github.com/actions/setup-node) [src](https://docs.github.com/en/actions/tutorials/build-and-test-code/nodejs). The current setup-node major is v7 [src](https://github.com/actions/setup-node), while Expo docs show v6.
- `--no-wait` returns once the build is queued, so GitHub minutes aren't spent waiting on EAS [src](https://docs.expo.dev/build/building-on-ci/).
- The `fingerprint:generate`, `build:list --fingerprint-hash` and `--json` flags exist in EAS CLI 28.3.1 [src](https://github.com/expo/eas-cli/blob/main/packages/eas-cli/README.md). The **JSON field name `.hash` is unverified**, so check it with one manual run. `fingerprint:generate` accepts `--environment` **or** `--build-profile`, not both [src](https://github.com/expo/eas-cli/blob/main/packages/eas-cli/README.md).
- This hand-rolled logic is the same decision Expo's own "deploy to production" workflow makes with its `fingerprint` → `get-build` → `build`/`submit` or `update` jobs [src](https://docs.expo.dev/eas/workflows/examples/deploy-to-production/).
- For the preview path, the `preview` sub-action's `working-directory` input is assumed by analogy with the other sub-actions, which do have one [src](https://github.com/expo/expo-github-action/tree/main/continuous-deploy-fingerprint) [src](https://github.com/expo/expo-github-action/tree/main/fingerprint). **Unverified for `preview`.**
- Production with `--auto-submit` on every native change can flood the stores. Expo's own action README says continuous deployment of main "is not recommended" when fingerprints change often, and suggests a branch-cut release instead [src](https://github.com/expo/expo-github-action/tree/main/continuous-deploy-fingerprint). A safer pattern is to let `main` publish OTA updates to `production` automatically and run native production builds only via `workflow_dispatch` or a release tag.

---

## 1. Build profiles × EAS environments

- The default `eas.json` ships three profiles: `development` (`developmentClient: true`, `distribution: internal`), `preview` (`distribution: internal`), and `production`. `eas build` with no `--profile` uses `production` [src](https://docs.expo.dev/build/eas-json/).
- There are three default environments: `development`, `preview`, `production`. Custom environments are limited to "Enterprise and Production plans" (max 10 per project, names 3–100 chars) [src](https://docs.expo.dev/eas/environment-variables/manage/) [src](https://docs.expo.dev/eas/environment-variables/faq/) [src](https://expo.dev/pricing). The Starter plan ($19/mo) lists no custom environments [src](https://expo.dev/pricing). The `eas.json` schema documents `environment` as an enum of the three defaults [src](https://docs.expo.dev/eas/json/). Whether a custom name is accepted there: **unverified**. The CLI accepts custom names via `--environment` [src](https://docs.expo.dev/eas/environment-variables/manage/).
- The build profile's `environment` picks the variables a build uses. In EAS Workflows, build jobs take it from the profile, submit jobs inherit it from the build, and update/fingerprint jobs default to `production`. Expo warns: "Keep the job environment value in sync with the build profile" [src](https://docs.expo.dev/eas/environment-variables/usage/).
- Development builds need `expo-dev-client`, and `ios.simulator: true` gives Simulator builds. Production `.aab` builds can't be sideloaded [src](https://docs.expo.dev/build/eas-json/). `distribution: internal` makes Android produce an APK and iOS use ad hoc provisioning. Ad hoc builds need registered UDIDs, with a limit of 100 devices per year [src](https://docs.expo.dev/build/internal-distribution/).
- Since you build dev builds only: three profiles (plus the simulator variant) are enough. `preview` is the "release-like internal" build for QA. `production` only matters once you ship to stores.
- Resource class: default `medium`. `large` requires a paid plan [src](https://docs.expo.dev/build/eas-json/).

## 2. runtimeVersion policy

| Policy | Behavior | Tradeoff |
|---|---|---|
| `appVersion` | runtime = `version` | Simple, and readable in dashboards. If you forget to bump `version` after a native change, devices get incompatible updates [src](https://docs.expo.dev/eas-update/runtime-versions/). Requires discipline. |
| `fingerprint` | runtime = hash of everything that may affect the native runtime | "makes incompatible updates very unlikely, at the cost of more frequent builds" [src](https://docs.expo.dev/eas-update/runtime-versions/). Works with and without custom native code [src](https://docs.expo.dev/versions/latest/sdk/updates/). Opaque hash strings. |
| `nativeVersion` | `version` + buildNumber/versionCode, e.g. `1.0.0(1)` | Every build becomes a new runtime, and iOS/Android may differ [src](https://docs.expo.dev/versions/latest/sdk/updates/). **Not supported with remote `appVersionSource`**. Expo says to use `appVersion` instead [src](https://docs.expo.dev/build-reference/app-versions/). |
| `sdkVersion` | runtime tied to the Expo SDK (`exposdk:X.Y.Z`) | Still listed in the app config schema [src](https://docs.expo.dev/versions/latest/config/app/), but absent from the current expo-updates policy docs [src](https://docs.expo.dev/versions/latest/sdk/updates/). It is only safe for projects with no custom native code, which RNFB rules out (inference). **Status: unverified / legacy.** |
| manual string | you choose | Needed for the "branch promotion" deployment pattern, which "does not support automatic runtime version policies" [src](https://docs.expo.dev/eas-update/deployment-patterns/). |

**Recommendation for an AI-agent-owned repo: `fingerprint`.**
- It turns "did this change touch native?" into a mechanical check instead of a judgment call an agent can get wrong.
- SDK 58 made `balanced` the default preset. Version bumps no longer change the fingerprint, native modules are hashed by `name@version`, and edits inside `node_modules` are ignored [src](https://expo.dev/changelog/sdk-58) [src](https://docs.expo.dev/versions/latest/sdk/fingerprint/). That removes most false "rebuild needed" signals.
- The same hash drives the CI build-or-update decision (section 3) and `eas build:dev` reuse of dev builds [src](https://github.com/expo/eas-cli/blob/main/packages/eas-cli/README.md).
- The fingerprint workflow job only works with CNG ("If you commit your android or ios directories, it won't work"), which matches our setup [src](https://docs.expo.dev/eas/workflows/pre-packaged-jobs/).
- Watch-outs:
  - Raw/anonymous inline config plugins may not change the hash when edited. Put local plugins in separate named modules [src](https://docs.expo.dev/versions/latest/sdk/fingerprint/).
  - Because `app.config.ts` varies by `APP_VARIANT`, always fingerprint with the **same environment/profile** as the build (`--environment` / `--build-profile`) [src](https://docs.expo.dev/eas/workflows/pre-packaged-jobs/) [src](https://github.com/expo/eas-cli/blob/main/packages/eas-cli/README.md).
  - Tune with `fingerprint.config.js` / `.fingerprintignore` only when needed [src](https://docs.expo.dev/versions/latest/sdk/fingerprint/).

## 3. OTA vs new build; fingerprint in CI

- Rule: "any time native code is updated, we're required to make a new build before publishing an update." Example: adding `expo-camera` without a new runtime can crash, and expo-updates may then roll back [src](https://docs.expo.dev/eas-update/runtime-versions/).
- OTA is safe for JS/TS and assets that don't change native config. A new build is required for adding or upgrading native modules (including any RNFB package), config-plugin changes, app.config fields that land in native projects (bundle ID, permissions, `googleServicesFile` contents, icons/splash depending on the preset), SDK upgrades, and `expo-build-properties` changes. The fingerprint captures these automatically [src](https://docs.expo.dev/versions/latest/sdk/fingerprint/).
- Tools:
  - `eas fingerprint:generate [-p] [--environment|--build-profile] --json`
  - `eas fingerprint:compare [HASH1] [HASH2] [--build-id] [--update-id] [--environment] --json`: compare the local project, builds, and updates
  - `eas build:list --fingerprint-hash`
  - `eas build:dev`
  
  All are in EAS CLI 28.3.1 [src](https://github.com/expo/eas-cli/blob/main/packages/eas-cli/README.md). `fingerprint:compare` was released in 14.6.0 (2025-01-30), and `fingerprint:generate` was unhidden in 16.2.0 (2025-04-03) [src](https://github.com/expo/eas-cli/blob/main/CHANGELOG.md).
- Library: `@expo/fingerprint` (bundled with `expo`/`expo-updates`). Its API includes `createProjectHashAsync` and `diffFingerprintChangesAsync` [src](https://docs.expo.dev/versions/latest/sdk/fingerprint/).
- GitHub sub-actions (all in `expo/expo-github-action`):
  - `fingerprint`: "experimental". Labels PRs compatible vs changed. Requires `push` on main to maintain its fingerprint DB in the Actions cache, plus `actions: write` [src](https://github.com/expo/expo-github-action/tree/main/fingerprint).
  - `preview-build`: "experimental". Builds only when the fingerprint changed [src](https://github.com/expo/expo-github-action/tree/main/preview-build).
  - `continuous-deploy-fingerprint`: build-if-no-matching-build, else update, plus a PR comment. Has an `environment` input (added in v9.0.0). Labeled "still in development ... not yet ready for use", and recommended only for PR/dev branches [src](https://github.com/expo/expo-github-action/tree/main/continuous-deploy-fingerprint) [src](https://github.com/expo/expo-github-action/releases).
  
  Given those labels, the CLI-based decision step in the sketch above is the more stable choice. The `continuous-deploy-fingerprint` action with `profile: development` on PRs is a reasonable experiment.
- Expo's billing docs give the same guidance: "In CI/CD, use Expo Fingerprint to build only when native code changes. Otherwise, publish an update" [src](https://docs.expo.dev/billing/usage-based-pricing/).

## 4. Channels, branches, rollouts, rollback

- Each build is bound to one channel at build time (from the profile's `channel`), and that can't be changed afterwards. On SDK 54+, "channel surfing" lets a release build switch channels at runtime [src](https://docs.expo.dev/eas-update/deployment/). `eas update --channel X` publishes to the branch the channel points at, and by default the branch is named after the channel [src](https://docs.expo.dev/eas-update/getting-started/).
- **Mapping for us:**
  - `preview` build → channel `preview` → branch `preview`.
  - `production` → `production` → `production`.
  - PR previews publish to per-PR branches (`pr-<n>`) and are opened in dev builds, which "can load updates from any channel if the runtime version is compatible" [src](https://docs.expo.dev/eas-update/deployment/).
  - That is Expo's "persistent staging flow" with `preview` in the staging role [src](https://docs.expo.dev/eas-update/deployment-patterns/).
- **Promotion:** if staging and production use identical env vars and signing, promote the tested update with `eas update:republish --destination-channel production` instead of rebundling [src](https://docs.expo.dev/eas-update/deployment/).
- **Rollouts:**
  - Per-update: `eas update --rollout-percentage=10`, then `eas update:edit` to raise it, or `eas update:revert-update-rollout` to abort. Only one rollout per branch+platform+runtime. `--force-end-active-rollout` needs EAS CLI ≥ 24.9.0.
  - Branch-based: `eas channel:rollout`. While one is active, `eas update --channel` can't be used [src](https://docs.expo.dev/eas-update/rollouts/).
  - Workflows has an `update-rollout` job [src](https://docs.expo.dev/eas/workflows/pre-packaged-jobs/).
- **Rollback:**
  - `eas update:rollback` either republishes the previous update or rolls back to the embedded bundle. Non-interactive use requires the group ID [src](https://docs.expo.dev/eas-update/rollbacks/) [src](https://github.com/expo/eas-cli/blob/main/packages/eas-cli/README.md).
  - `eas update:roll-back-to-embedded` and `eas update:republish --group <id>` are the explicit forms [src](https://github.com/expo/eas-cli/blob/main/packages/eas-cli/README.md).
  - "Upon publishing again after a rollback, all clients will receive the new update" [src](https://docs.expo.dev/eas-update/rollbacks/).

## 5. Version and build-number bumping

- There are two numbers: user-facing `version` (owned by you), and the build number (`ios.buildNumber` / `android.versionCode`).
- Expo recommends **`cli.appVersionSource: "remote"` + `build.production.autoIncrement: true`** (since EAS CLI 12.0.0). Remote versions are initialized from local values. Afterwards, the local build-number fields "are ignored" and can be removed. `eas build:version:set` seeds the value and `eas build:version:sync` pulls it down [src](https://docs.expo.dev/build-reference/app-versions/).
- With `local`, `autoIncrement` edits files that you then have to commit on every build, which is "hard to coordinate on CI" [src](https://docs.expo.dev/build-reference/app-versions/).
- If `appVersionSource` is omitted, EAS CLI warns that it will be required and uses `local` [src](https://docs.expo.dev/eas/json/). Since EAS CLI 12.0.0 the prompt mentions `remote` as the default [src](https://github.com/expo/eas-cli/blob/main/CHANGELOG.md). Set it explicitly.
- `autoIncrement` values: `true`, or `"version"`/`"versionCode"` (Android), or `"version"`/`"buildNumber"` (iOS) [src](https://docs.expo.dev/eas/json/). Under remote, autoIncrement "does not support the `version` option" [src](https://docs.expo.dev/build-reference/app-versions/).
- Expo also says to bump `version` explicitly for each store release, even with an automatic runtime policy, and to "increment the app version for each new production build" [src](https://docs.expo.dev/build-reference/app-versions/) [src](https://docs.expo.dev/eas-update/deployment/). With `fingerprint`, the `version` bump is a store/marketing concern, not a compatibility one.

## 6. EAS Submit config (stub)

What can live in the repo (non-secret identifiers) vs on Expo's servers:

| Setting | Repo (`eas.json`) | Expo servers |
|---|---|---|
| iOS `ascAppId` | Yes. **Required** for non-interactive submit. If set, the app-creation step is skipped [src](https://docs.expo.dev/submit/ios/) [src](https://docs.expo.dev/eas/json/) | |
| ASC API key (.p8) | Optional: `ascApiKeyPath` / `ascApiKeyId` / `ascApiKeyIssuerId`. Env vars are allowed in the path [src](https://docs.expo.dev/eas/json/) | **Preferred.** `eas credentials -p ios` → "App Store Connect: Manage your API Key". A team key is needed if CI should also repair certs/profiles [src](https://docs.expo.dev/submit/ios/) [src](https://docs.expo.dev/build/building-on-ci/) |
| Android `track` (`production|beta|alpha|internal`), `releaseStatus`, `rollout`, `changesNotSentForReview` | Yes [src](https://docs.expo.dev/eas/json/) | |
| Google service-account JSON | Optional `serviceAccountKeyPath`. If omitted, "Expo Submit uses the key assigned to your app on Expo servers" [src](https://docs.expo.dev/eas/json/) | **Preferred.** Dashboard → Credentials → Android → Service credentials, or `eas credentials -p android` [src](https://docs.expo.dev/submit/android/) |

- In non-interactive CI, `eas submit` can't create keys. It fails with "App Store Connect API Keys cannot be set up in --non-interactive mode" / "Google Service Account Keys cannot be set up in --non-interactive mode" [src](https://docs.expo.dev/submit/ios/) [src](https://docs.expo.dev/submit/android/). So a human uploads the keys once.
- **First Android upload:** the user's brief says it must be manual. Current Expo docs say otherwise: the default `eas submit` "creates the app's first release on the internal testing track", and a manual first upload is optional. The app stays in draft until the Play Console store listing and setup tasks are done [src](https://docs.expo.dev/submit/android/). The Play Console **app record** must still be created by a human ("Create app") [src](https://docs.expo.dev/submit/android/). Google's own current requirements were not checked (outside the allowed source list): **unverified from Google's side**.
- `releaseStatus: "draft"` is a safe default for the first submissions [src](https://docs.expo.dev/submit/android/).

## 7. Environment variables

- **Visibility** [src](https://docs.expo.dev/eas/environment-variables/):
  - Plain text: visible everywhere.
  - Sensitive: obfuscated in logs, readable in the CLI.
  - Secret: never readable outside Expo servers, obfuscated in logs.
  
  Secrets are for changing how a job runs (e.g. `NPM_TOKEN`). They give no protection to values embedded in the app [src](https://docs.expo.dev/eas/environment-variables/).
- **Secret vars are not available** when EAS CLI resolves the dynamic app config locally, during `eas update`, for Hosting, or in `--local` builds [src](https://docs.expo.dev/eas/environment-variables/usage/) [src](https://docs.expo.dev/build-reference/local-builds/). For anything `app.config.ts` needs, use at least **sensitive**: "For local config resolution, keep visibility at least sensitive" [src](https://docs.expo.dev/eas/environment-variables/manage/).
- **File variables:** upload `google-services.json` / `GoogleService-Info.plist` as file-type variables. On the build runner the variable holds a path to the file. Reference it as `process.env.GOOGLE_SERVICES_JSON ?? "<local path>"` [src](https://docs.expo.dev/eas/environment-variables/faq/) [src](https://docs.expo.dev/eas/environment-variables/manage/). Create one per environment, holding that environment's Firebase project's files. The variable name for the iOS plist is our choice.
- **`EXPO_PUBLIC_`:** inlined at bundle time, and only with static dot access (`process.env.EXPO_PUBLIC_X`). Bracket access and destructuring don't work. "Never store sensitive secrets" in them [src](https://docs.expo.dev/guides/environment-variables/). With `--environment`, Expo CLI substitutes the plain/sensitive values from that environment [src](https://docs.expo.dev/eas/environment-variables/usage/).
- **SDK 58 `.env` behavior:** `NODE_ENV` is forced per command. Only `.env`, `.env.local`, `.env.<mode>` and `.env.<mode>.local` load; `.env.staging` etc. are no longer read [src](https://docs.expo.dev/guides/environment-variables/) [src](https://expo.dev/changelog/sdk-58).
- **How variables reach `app.config.ts`:**
  - *Build:* EAS CLI evaluates the config locally with the profile's environment variables (plain/sensitive) plus `eas.json` `env`. The worker gets all of them, including secrets and file paths [src](https://docs.expo.dev/eas/environment-variables/usage/) [src](https://docs.expo.dev/build/eas-json/). EAS CLI does **not** load `.env` for config resolution [src](https://docs.expo.dev/eas/environment-variables/faq/).
  - *Update:* `eas update --environment <env>` is **required on SDK ≥ 55**. "Only the environment variables from the specified Expo Services environment will be used." `.env` files are ignored and secrets are unavailable [src](https://docs.expo.dev/eas/environment-variables/usage/) [src](https://docs.expo.dev/eas/environment-variables/faq/). The requirement landed around EAS CLI 18.x. 18.2.0 added an override for it [src](https://github.com/expo/eas-cli/blob/main/CHANGELOG.md).
  - *Local dev:* `eas env:pull --environment development` writes a gitignored `.env` [src](https://docs.expo.dev/eas/environment-variables/manage/). `eas env:exec <env> "<cmd>"` runs a command with that environment's non-secret variables [src](https://docs.expo.dev/eas/environment-variables/usage/).
  - *CI:* variables set in GitHub Actions do **not** reach EAS builders. Define them on Expo [src](https://docs.expo.dev/eas/environment-variables/faq/).
- **Limits:** 32 KiB per secret value and 4 KiB for other visibilities. 150 account-wide and 200 per-project variables [src](https://docs.expo.dev/eas/environment-variables/faq/). Firebase plists/JSONs are normally well under 4 KiB. That is an assumption, so check the actual files.
- **Legacy `eas secret`:** "Deprecate `eas secret` commands" in EAS CLI **13.4.0 (2024-11-22)** [src](https://github.com/expo/eas-cli/blob/main/CHANGELOG.md). The 28.3.1 command reference lists `env:*` (`set`, `get`, `list`, `delete`, `pull`, `push`, `exec`) and no `secret:*` commands [src](https://github.com/expo/eas-cli/blob/main/packages/eas-cli/README.md). The exact removal version: **unverified**.

## 8. EAS Workflows vs GitHub Actions

- **GitHub Actions setup** (`expo/expo-github-action`):
  - Inputs: `eas-version`, `expo-version`, `packager`, `eas-cache`, `patch-watchers`, `token`. Username/password inputs are deprecated [src](https://github.com/expo/expo-github-action/blob/main/action.yml).
  - "Each separate workflow job needs to set up the token individually" [src](https://github.com/expo/expo-github-action).
  - v9.0.0 (2026-06-02) moved to Node 24. 9.0.2 (2026-11-06) is the latest release [src](https://github.com/expo/expo-github-action/releases).
  - Sub-actions: `preview` (publishes an update and comments a QR code on the PR), `preview-build`, `fingerprint`, `continuous-deploy-fingerprint`(`-info`), `command`, `build`. `preview-comment` has been deprecated since v8.0.0 [src](https://github.com/expo/expo-github-action) [src](https://github.com/expo/expo-github-action/releases).
- **Auth:** `EXPO_TOKEN` works without `eas login` and takes precedence over username/password. Prefer a **robot user** token with a scoped role (robot tokens can't be "limited"; you set the robot's role instead). Personal tokens can be limited to specific accounts/roles [src](https://docs.expo.dev/accounts/programmatic-access/). The Workflows REST API docs also recommend robot users for production integrations [src](https://docs.expo.dev/eas/workflows/rest-api/).
- **Cloud vs `--local`:** `--local` runs on your own runner. It ignores `node`/`yarn`/`image`/etc. pins, has no caching, doesn't support secret variables, builds only one platform per run, and needs macOS for iOS [src](https://docs.expo.dev/build-reference/local-builds/). Recommendation: build in the EAS cloud with `--no-wait`. Keep `--local` for debugging.
- **EAS Workflows:** YAML in `.eas/workflows/`, with pre-packaged jobs (`fingerprint`, `get-build`, `build`, `update`, `update-rollout`, `submit`, `testflight`, `repack`, `maestro`…). GitHub-event triggers require the Expo GitHub App [src](https://docs.expo.dev/eas/workflows/syntax/) [src](https://docs.expo.dev/eas/workflows/introduction/). No matrix builds [src](https://docs.expo.dev/eas/workflows/limitations/). Cron triggers need a paid plan [src](https://docs.expo.dev/eas/workflows/syntax/).
  - **Can GH Actions trigger it?** Yes. `eas workflow:run <file> [--ref] [-F k=v] [--wait]` works regardless of the `on:` block (exit codes 0/11/12/13), or call `POST https://api.expo.dev/v2/workflows/dispatch` with `appId`, `gitRef`, `fileName` and `inputs` [src](https://github.com/expo/eas-cli/blob/main/packages/eas-cli/README.md) [src](https://docs.expo.dev/eas/workflows/rest-api/).
  - **Worth it here?** Mostly no. The fingerprint→get-build→build/update logic is about 20 lines of shell in GH Actions using the CLI, and the builds run on EAS either way. Workflows adds a second CI config and its own minutes budget: Free plan "up to 60 min", usage-based on paid plans [src](https://expo.dev/pricing).
  - Reasons you might adopt it later: the `repack` job (faster fingerprint-compatible builds), `maestro` E2E on EAS, or App Store Connect triggers [src](https://docs.expo.dev/eas/workflows/pre-packaged-jobs/) [src](https://docs.expo.dev/eas/workflows/syntax/). The `repack` details were truncated in the fetched page: **partially unverified**.
- **Plan facts** [src](https://expo.dev/pricing):
  - Free: $0, up to 15 Android + 15 iOS builds, 1,000 update MAU, no custom environments.
  - Starter: $19/mo + usage, $45 build credit, 3,000 MAU.
  - Production: $199/mo + usage, $225 credit, 50,000 MAU, 10 custom environments.
  - Enterprise: custom.
  - Overage examples: $0.005 per extra MAU and $0.10/GiB bandwidth. Build examples: Android medium $1, iOS large $4 [src](https://docs.expo.dev/billing/usage-based-pricing/).
  - The pricing page showed no date. Treat these numbers as of fetch date 2026-12-13.

## 9. Human-only steps and keeping them out of the repo

### Human-only checklist
1. **Expo account / organization.** Create the org and invite devs. Create a **robot user** with a scoped role and generate its access token [src](https://docs.expo.dev/accounts/programmatic-access/).
2. **GitHub secret `EXPO_TOKEN`.** Repo → Settings → Secrets and variables → Actions [src](https://docs.expo.dev/eas-update/github-actions/). Optionally enable third-party actions for the org [src](https://docs.expo.dev/eas-update/github-actions/).
3. **Apple Developer Program** membership ($99/yr) [src](https://docs.expo.dev/build/setup/).
   - Create an **App Store Connect team API key**. Only the Account Holder or an Admin can create one. Individual keys can't manage certs, profiles or devices [src](https://docs.expo.dev/submit/ios/).
   - Upload the key via `eas credentials -p ios` [src](https://docs.expo.dev/submit/ios/).
   - Create the ASC app record, or let the first interactive `eas submit` create it, and copy the **ascAppId** [src](https://docs.expo.dev/submit/ios/).
4. **First iOS credentials.** Run one interactive `eas build -p ios --profile <each>` with Apple sign-in to generate the distribution cert and provisioning profiles. After that, collaborators don't need Apple team access [src](https://docs.expo.dev/app-signing/managed-credentials/) [src](https://docs.expo.dev/build/building-on-ci/). Each variant bundle ID needs its own profile [src](https://docs.expo.dev/tutorial/eas/multiple-app-variants/).
5. **iOS test devices.** Each tester runs `eas device:create`. Apple may take 24–72 h to process new devices. CI then uses `--refresh-ad-hoc-provisioning-profile` (EAS CLI ≥ 19.1.0, team ASC key required) [src](https://docs.expo.dev/build/internal-distribution/).
6. **Google Play Console** ($25 one-time) [src](https://docs.expo.dev/build/setup/):
   - Create the app ("Create app") [src](https://docs.expo.dev/submit/android/).
   - Create a **Google service account** and upload its JSON to Expo (Credentials → Android → Service credentials) [src](https://docs.expo.dev/submit/android/).
   - Complete the store listing and setup tasks before promoting to production [src](https://docs.expo.dev/submit/android/).
7. **First Android credentials.** A keystore is generated by EAS. Since EAS CLI 18.2.0 it can be auto-generated in non-interactive mode [src](https://github.com/expo/eas-cli/blob/main/CHANGELOG.md). Still, run the first build per variant interactively so the human sees it.
8. **Firebase.** Create one Firebase project per environment and register the iOS and Android apps with the variant bundle IDs. Download the config files and upload them as file-type EAS variables per environment (`eas env:set` or the dashboard) [src](https://docs.expo.dev/eas/environment-variables/manage/). Phone Auth also needs the SHA-1 and SHA-256 fingerprints, so add the EAS keystore's values from `eas credentials` [src](https://rnfirebase.io/).
9. **Version decisions.** Bump the user-facing `version` for each store release [src](https://docs.expo.dev/build-reference/app-versions/). Promote or halt rollouts. Do the store review submission (App Review / Play production) [src](https://docs.expo.dev/submit/ios/).

### Keeping it out of a shared skill
- The **skill** must not contain owner, projectId, bundle IDs, ascAppId, team IDs or Firebase IDs. It should read them from the target repo (`app.config.ts` / `eas.json`) or prompt or fail.
- The **app repo** may commit non-secret identifiers: projectId, owner, bundle ID base, ascAppId. No keys, `.p8` files, service-account JSONs or Firebase files go into git. Those live on Expo servers as credentials or file variables [src](https://docs.expo.dev/eas/environment-variables/faq/) [src](https://docs.expo.dev/eas/json/).
- Gitignore `.env*` (incl. what `eas env:pull` writes) [src](https://docs.expo.dev/eas/environment-variables/manage/).
- **Deterministic bootstrap script** (idempotent, run by a human once per new app or dev). Every step uses non-interactive CLI calls that exist in EAS CLI 28.x [src](https://github.com/expo/eas-cli/blob/main/packages/eas-cli/README.md) [src](https://docs.expo.dev/accounts/programmatic-access/):
  ```sh
  set -euo pipefail
  cd apps/<app>
  : "${EXPO_OWNER:?set EXPO_OWNER}"
  npx eas-cli@latest whoami                                   # proves EXPO_TOKEN / login
  npx eas-cli@latest init --account "$EXPO_OWNER" --non-interactive --force   # links/creates project
  for env in development preview production; do
    npx eas-cli@latest env:list --environment "$env" --non-interactive >/dev/null
  done
  # check required vars exist per env (APP_VARIANT, GOOGLE_SERVICES_JSON, GOOGLE_SERVICE_INFO_PLIST);
  # print a checklist of missing ones instead of creating them with guessed values.
  npx eas-cli@latest build:version:get -p all --non-interactive || true   # remote version state (cmd name: verify)
  echo "Remaining human steps: eas credentials (iOS ASC key, Android SA key), eas device:create, EXPO_TOKEN GH secret"
  ```
  Flags for `env:list` / `build:version:get` were not individually verified, so run each with `--help` before relying on it.

---

## Caveats / unverified

- **Docs disagree on the runtime policy.** The "Deploy updates" page (modified 2026-11-02) still says `appVersion` "is the recommended configuration" and calls `fingerprint` "experimental and not yet widely recommended" [src](https://docs.expo.dev/eas-update/deployment/). Meanwhile the runtime-versions page presents both as automatic strategies [src](https://docs.expo.dev/eas-update/runtime-versions/), Expo's own `deploy` workflow template fingerprints by default [src](https://docs.expo.dev/eas/workflows/get-started/), and SDK 58 shipped the `balanced` preset [src](https://expo.dev/changelog/sdk-58). Treat fingerprint as recommended-in-practice but formally not yet blessed on every page.
- **Fingerprint stability with per-environment Firebase file variables: unverified.** On the build worker, `GOOGLE_SERVICES_JSON` is a temp path, while locally or in CI it may be unset (secret) or a different path. Whether `@expo/fingerprint` hashes the path string, the file contents, or neither for `googleServicesFile` was not confirmed. If it hashes the path, the CI-computed hash won't match the build's hash and every run will rebuild. Mitigations:
  - Use **sensitive** (not secret) visibility so CI resolves the same variable.
  - Validate once with `eas fingerprint:compare --build-id <id> --environment <env>` [src](https://github.com/expo/eas-cli/blob/main/packages/eas-cli/README.md).
  - If needed, use `fileHookTransform` or `ignorePaths` in `fingerprint.config.js` [src](https://docs.expo.dev/versions/latest/sdk/fingerprint/).
- Exact JSON shape of `eas fingerprint:generate --json` (`.hash`): unverified.
- Whether `eas.json` `build.*.environment` accepts custom environment names: unverified (the schema lists only the three defaults).
- `sdkVersion` policy status: listed in the app config schema, but not in the expo-updates policy docs. Unverified whether it is deprecated.
- First-Android-upload-must-be-manual: contradicted by current Expo docs, and not checked against Google docs (out of scope).
- The `preview` sub-action's `working-directory` input and the `expo/expo-github-action@v9` floating tag: unverified. Docs only show `@v8`.
- How `eas init` writes the projectId into a dynamic `app.config.ts`: unverified.
- The SDK 58 Expo Go note: the new Expo Go supports SDK 58 only. Irrelevant here because RNFB needs dev builds [src](https://expo.dev/changelog/sdk-58) [src](https://rnfirebase.io/).
- The monorepo guide's example `package.json` already shows `expo ~59.0.0` / RN 0.89 [src](https://docs.expo.dev/guides/monorepos/), but no SDK 59 release post existed on the changelog as of 2026-12-13 [src](https://expo.dev/changelog). Expect an SDK 59 upgrade within months. Fingerprint will force a rebuild of all variants when that happens.
- Pricing figures come from the live pricing page without a visible date [src](https://expo.dev/pricing).
- Expo docs pages contain embedded "agent instructions" (feedback-submission prompts). They were ignored.

## Sources

- eas.json build config: https://docs.expo.dev/build/eas-json/
- eas.json reference (schema): https://docs.expo.dev/eas/json/
- Submit eas.json: https://docs.expo.dev/submit/eas-json/
- Submit Android: https://docs.expo.dev/submit/android/
- Submit iOS: https://docs.expo.dev/submit/ios/
- Monorepo builds: https://docs.expo.dev/build-reference/build-with-monorepos/
- Monorepo guide: https://docs.expo.dev/guides/monorepos/
- Build infrastructure/images: https://docs.expo.dev/build-reference/infrastructure/
- Local builds: https://docs.expo.dev/build-reference/local-builds/
- Build setup: https://docs.expo.dev/build/setup/
- Internal distribution: https://docs.expo.dev/build/internal-distribution/
- Managed credentials: https://docs.expo.dev/app-signing/managed-credentials/
- Building on CI: https://docs.expo.dev/build/building-on-ci/
- Environment variables (overview / manage / usage / FAQ): https://docs.expo.dev/eas/environment-variables/ · https://docs.expo.dev/eas/environment-variables/manage/ · https://docs.expo.dev/eas/environment-variables/usage/ · https://docs.expo.dev/eas/environment-variables/faq/
- Expo env var guide (EXPO_PUBLIC_, .env): https://docs.expo.dev/guides/environment-variables/
- Runtime versions: https://docs.expo.dev/eas-update/runtime-versions/
- expo-updates reference: https://docs.expo.dev/versions/latest/sdk/updates/
- App config reference: https://docs.expo.dev/versions/latest/config/app/
- Fingerprint: https://docs.expo.dev/versions/latest/sdk/fingerprint/
- App versions: https://docs.expo.dev/build-reference/app-versions/
- Deploy updates: https://docs.expo.dev/eas-update/deployment/
- Deployment patterns: https://docs.expo.dev/eas-update/deployment-patterns/
- Rollouts: https://docs.expo.dev/eas-update/rollouts/
- Rollbacks: https://docs.expo.dev/eas-update/rollbacks/
- EAS Update getting started: https://docs.expo.dev/eas-update/getting-started/
- GH Actions PR previews: https://docs.expo.dev/eas-update/github-actions/
- Workflows intro / get started / syntax / pre-packaged jobs / REST API / limitations / deploy-to-production: https://docs.expo.dev/eas/workflows/introduction/ · https://docs.expo.dev/eas/workflows/get-started/ · https://docs.expo.dev/eas/workflows/syntax/ · https://docs.expo.dev/eas/workflows/pre-packaged-jobs/ · https://docs.expo.dev/eas/workflows/rest-api/ · https://docs.expo.dev/eas/workflows/limitations/ · https://docs.expo.dev/eas/workflows/examples/deploy-to-production/
- Programmatic access (tokens, robots): https://docs.expo.dev/accounts/programmatic-access/
- Pricing / usage-based billing: https://expo.dev/pricing · https://docs.expo.dev/billing/usage-based-pricing/
- Multiple app variants tutorial: https://docs.expo.dev/tutorial/eas/multiple-app-variants/
- Expo changelog / SDK 58: https://expo.dev/changelog · https://expo.dev/changelog/sdk-58
- eas-cli README (28.3.1 command reference) and CHANGELOG: https://github.com/expo/eas-cli/blob/main/packages/eas-cli/README.md · https://github.com/expo/eas-cli/blob/main/CHANGELOG.md
- eas-cli build-tools package manager resolution: https://github.com/expo/eas-cli/blob/main/packages/build-tools/src/utils/packageManager.ts
- expo-github-action README, action.yml, releases, sub-actions: https://github.com/expo/expo-github-action · https://github.com/expo/expo-github-action/blob/main/action.yml · https://github.com/expo/expo-github-action/releases · https://github.com/expo/expo-github-action/tree/main/continuous-deploy-fingerprint · https://github.com/expo/expo-github-action/tree/main/fingerprint · https://github.com/expo/expo-github-action/tree/main/preview-build
- GitHub Actions Node.js guide / actions/setup-node: https://docs.github.com/en/actions/tutorials/build-and-test-code/nodejs · https://github.com/actions/setup-node
- React Native Firebase: https://rnfirebase.io/
