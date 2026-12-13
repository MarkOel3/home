# Monorepo tooling for Expo (iOS/Android) + Firebase Cloud Functions + shared TS packages

**Question:** How should a monorepo holding an Expo app (iOS and Android only, no web), Firebase Cloud Functions (2nd gen) and shared TypeScript packages be set up today? This covers the package manager, the task runner, how to deploy functions that use workspace dependencies, and known pitfalls. The setup is for codebases that an AI agent owns long term and a human reviews. We want opinionated, very strict, maintained and widely adopted tooling.

**Date:** 2026-12-13. Versions on that date, from `npm view`: expo 58.1.3, react-native 0.89.0, pnpm 12.29.0, turbo 2.11.14, nx 24.1.1, firebase-tools 15.39.0, firebase-functions 7.4.0, tsdown 0.23.10, typescript 7.0.2, bun 1.4.5, isolate-package 1.39.0, firebase-tools-with-isolate 15.39.0.

## TL;DR recommendation

- **Package manager: pnpm 12 workspaces** with the default **isolated** `node_modules`. Expo has supported isolated installs since SDK 54. SDK 55 turned on autolinking module resolution by default in monorepos. Use pnpm **catalogs** with `catalogMode: strict` so the workspace has one version of each dependency, which matters most for `react` and `react-native`. Switch to `nodeLinker: hoisted` only if a native library breaks. Firebase's Cloud Build installs with npm, yarn or pnpm, but not Bun, so pnpm is the one choice that works on both deploy targets.
- **Task runner: Turborepo.** It has about 3x the monthly downloads of Nx. Expo's own monorepo example (byCedric), create-t3-turbo and 0x80's mono-ts all use it. It needs no framework plugin. Avoid Nx's `@nx/expo` plugin: it lags behind Expo. Its newest-SDK constants are for SDK 56, while SDK 58 is current.
- **Shared packages: Turborepo "Just-in-Time" internal packages.** Their `exports` point at `.ts` source, with no build step and **no TS project references**. Turborepo explicitly recommends against project references. Metro compiles these packages for the app, and the functions bundler compiles them for the functions.
- **Functions deploy:** bundle the functions entry with **tsdown** (Rolldown). Inline the workspace packages with `deps.alwaysBundle` and leave npm dependencies external. Keep `workspace:*` entries out of the functions `dependencies` by putting them in `devDependencies`. Then **official firebase-tools** deploys a plain package.
  - **Alternative:** if you need a pruned, deterministic lockfile in Cloud Build, use **firebase-tools-with-isolate**. It is a drop-in fork maintained by one person and synced with upstream every day.
  - The feature request for upstream monorepo support (#653) has been open since 2018.
- **Functions runtime: `nodejs24`.** It is GA in firebase-tools, deprecated 2028-04-30. Use Node 24 LTS locally and on EAS as well. Expo SDK 58 accepts Node 24.3 or newer.

## 1. Package manager

### What Expo supports
- Expo has "first-class support for Bun, npm, pnpm, and Yarn (v1 Classic and Berry)". Expo detects monorepos automatically and configures new apps added to one. https://docs.expo.dev/guides/monorepos/
- Bun, npm and Yarn declare workspaces in the `workspaces` field of the root `package.json`. pnpm uses `pnpm-workspace.yaml`. Bun, npm and pnpm accept `"workspace:*"`, which "prevents resolving a same-named package from the npm registry". https://docs.expo.dev/guides/monorepos/
  - Note: the README of byCedric's example says npm does not support the workspace protocol and that you must use `"*"` with npm. The two sources disagree, so check this before using npm. https://github.com/byCedric/expo-monorepo-example
- **Metro:** since SDK 52, `expo/metro-config` configures monorepos automatically. The guide says to remove `watchFolders`, `resolver.nodeModulesPath`, `extraNodeModules` and `disableHierarchicalLookup` from custom configs. https://docs.expo.dev/guides/monorepos/
  - SDK 56 turned on the On-demand Filesystem by default. It "eliminates `watchFolders` as a load-bearing configuration option". SDK 56 also replaced Watchman with a native Node watcher by default. https://expo.dev/changelog/sdk-56

### Isolated vs hoisted node_modules
- "Bun and pnpm have first-class isolated installs". pnpm isolates by default. npm and Yarn hoist by default. https://docs.expo.dev/guides/monorepos/
- Support by SDK, from https://docs.expo.dev/guides/monorepos/ and https://expo.dev/changelog/sdk-54:
  - **SDK 54 (2025-09-10)** added support for isolated dependencies. "Some React Native libraries may still fail with build or resolution errors."
  - **SDK 53:** Expo recommended disabling isolation.
  - **Fallback:** set `nodeLinker: hoisted` in `pnpm-workspace.yaml`.
- **SDK 54 autolinking:** autolinking now follows the declared `dependencies` and `peerDependencies` instead of scanning `node_modules`, and links transitive React Native modules. The changelog notes that this affects Bun and pnpm isolated installs. Verify the result with `npx expo-modules-autolinking verify -v`. https://expo.dev/changelog/sdk-54
- **SDK 55 (2026-02-25):** "`expo.experiments.autolinkingModuleResolution` is now enabled by default in monorepos". This makes Metro resolve the same single copy of native modules and `react` that autolinking picks. https://expo.dev/changelog/sdk-55 , https://docs.expo.dev/guides/monorepos/
- **SDK 56 (2026-05-21):** Expo works with global virtual stores in Bun and pnpm, which deduplicate installed Node modules across projects. https://expo.dev/changelog/sdk-56
- pnpm's `nodeLinker` values: `isolated` is the default. `hoisted` gives a flat tree for "tooling that doesn't work well with symlinks". `pnp` creates no `node_modules`. https://pnpm.io/settings/node-modules
- **Reference repo:** Expo's own reference, byCedric/expo-monorepo-example, uses pnpm with the default isolated linker. It sets no `nodeLinker`, only `minimumReleaseAge: 1440`, and uses Turborepo. https://github.com/byCedric/expo-monorepo-example

### pnpm strictness features
- **Catalogs:** a catalog defines a version range once in `pnpm-workspace.yaml`, and packages reference it with the `catalog:` protocol. With `catalogMode: strict`, `pnpm add` "only allows dependency versions from the catalog". https://pnpm.io/catalogs
- **Supply-chain defaults:**
  - `minimumReleaseAge` defaults to 1440 minutes.
  - `strictDepBuilds` is on, so a build script that isn't listed in `allowBuilds` fails the install.
  - `blockExoticSubdeps` is on.
  - `trustPolicy: no-downgrade` is available but you have to turn it on.

  https://pnpm.io/supply-chain-security
- **`pnpm deploy`:** since v12.2.0 it no longer requires `injectWorkspacePackages`. It produces a directory that is already installed. https://pnpm.io/cli/deploy

### EAS Build
- EAS images for SDK 58 ship Node 22.23.x, Bun 1.4.2, Yarn 1.22.22, pnpm 11.27.0 (Android) or 11.28.2 (iOS), and npm 10.9.9. https://docs.expo.dev/build-reference/infrastructure/
  - Those pnpm versions are **older than the current pnpm 12**. Pin versions in `eas.json` with the `node`, `pnpm` and `bun` fields of a build profile, or set `"corepack": true`. https://docs.expo.dev/eas/json/
- Run `eas build` from the app directory. `eas.json` and `credentials.json` live in each app's directory. Use a `postinstall` script if other workspaces need building. https://docs.expo.dev/build-reference/build-with-monorepos/
- **Open regression:** EAS fails in PREPARE_PROJECT on pnpm monorepos whose root `package.json` has `devEngines.packageManager` with `onFail: "error"`. npm 11 rejects `npm config get userconfig` with `EBADDEVENGINES`. The reported workaround is `onFail: "warn"`. Issue opened in eas-cli 27.1.0 and still open on 2026-11-27. https://github.com/expo/eas-cli/issues/4779

### Firebase side
- Cloud Functions installs Node dependencies "with npm, yarn, or pnpm". It respects a lockfile (`package-lock.json`, `yarn.lock` or `pnpm-lock.yaml`) if one is present. Local modules can be referenced with `file:`. The CLI ignores the local `node_modules` on deploy. **Bun is not listed.** https://firebase.google.com/docs/functions/handle-dependencies

### Verdict
pnpm is the one manager with first-class support on Expo, on EAS and in Firebase Cloud Build that also adds strictness on top: isolated installs, catalogs and build-script allowlists. Bun is fine for Expo, but Firebase's install step does not support it, and isolate-package supports Bun only partly (https://github.com/0x80/isolate-package).

## 2. Task runner

- **Adoption:**

  | Tool | Downloads (npm, last month, 2026-12-13) | GitHub stars | Latest version |
  |---|---|---|---|
  | turbo | about 207M | 31.5k | 2.11.14 |
  | nx | about 66M | 29.5k | 24.1.1 |
  | @nx/expo | about 1.2M | n/a | n/a |
  | create-expo-stack | about 5.6k | n/a | n/a |

  Sources: https://api.npmjs.org/downloads/point/last-month/turbo , https://github.com/vercel/turborepo , https://github.com/nrwl/nx
- **Expo's docs:** the monorepo guide and the SDK 54 to 58 changelogs do not recommend any task runner. https://docs.expo.dev/guides/monorepos/ , https://expo.dev/changelog/sdk-58
- **Turborepo's framework guides** cover only Next.js, SvelteKit, Vite and Nuxt. There is no Expo guide. Turborepo says it "works with any framework". https://turborepo.dev/docs/guides/frameworks
- **Templates in use** all pair pnpm with Turborepo:
  - **byCedric/expo-monorepo-example** (995 stars) is maintained by an Expo team member. It uses Turborepo to cache builds and Metro output. https://github.com/byCedric/expo-monorepo-example
  - **create-t3-turbo** (6.1k stars) uses Expo with pnpm catalogs. https://github.com/t3-oss/create-t3-turbo
  - **0x80/mono-ts** uses Firebase with pnpm and Turborepo. https://github.com/0x80/mono-ts
- **Nx `@nx/expo`:** the plugin's `versions.ts` sets the lowest supported SDK to 53 and only has constants for SDKs 53 to 56. SDK 56 is the default for new projects. Meanwhile Expo SDK 58 was released on 2026-10-15. https://github.com/nrwl/nx/blob/master/packages/expo/src/utils/versions.ts , https://expo.dev/changelog
  - Nx recommends package manager workspaces together with TS project references (2025-01-29). https://nx.dev/blog/new-nx-experience-for-typescript-monorepos
- **No task runner:** `pnpm -r` and `--filter` work, but give you no caching and no dependency-aware task graph. For an agent that runs lint, typecheck and test after every change, Turborepo's cache pays off.

**Verdict:** use Turborepo. It is the most adopted, is used by the Expo-aligned references, has a small config surface, and has no plugin that has to keep pace with Expo SDKs.

## 3. Deploying Firebase Functions with workspace dependencies

### Why `workspace:*` breaks
`firebase deploy` uploads the functions source without `node_modules` and installs the dependencies remotely with npm, yarn or pnpm (https://firebase.google.com/docs/functions/handle-dependencies). A `workspace:*` dependency cannot resolve outside the workspace.

Upstream support is the feature request "Support mono-repos in deployment". It has been open since 2018-01-31 and has had comments as recently as April 2026. https://github.com/firebase/firebase-tools/issues/653

The pnpm fixes in the firebase-tools releases do not add workspace-protocol deploys:
- v11.22.0: "pnpm support broke for function emulation and deployment" was fixed.
- v11.21.0 and v11.23.1 fixed monorepo function discovery.

https://github.com/firebase/firebase-tools/releases

### Option A: bundle with tsdown (recommended)
- **What tsdown is:** an official Rolldown project from VoidZero, still pre-1.0 at v0.23.10. https://tsdown.dev/guide/
- **What it bundles:** by default it leaves `dependencies`, `peerDependencies` and `optionalDependencies` external, and bundles `devDependencies` only when they are imported. `deps.alwaysBundle` forces a package into the bundle. It replaces the deprecated `noExternal`. https://tsdown.dev/options/dependencies
- **How to set it up:**
  1. List the workspace packages in the functions package's `devDependencies` (`workspace:*`), so tsdown inlines them.
  2. Keep `firebase-functions`, `firebase-admin` and the other npm dependencies in `dependencies`.
  3. Point `main` at the bundled output.

  The uploaded `package.json` then only names registry packages.
- **Building before deploy:** Firebase's own TypeScript template uses a `predeploy` hook (`npm --prefix functions run build`) and `main: lib/index.js`. https://firebase.google.com/docs/functions/typescript
- **Caveat:** no lockfile is uploaded, because the root `pnpm-lock.yaml` sits outside the functions source. Cloud Build therefore resolves the external dependencies' ranges fresh. Pin external dependencies to exact versions to reduce drift.
- **Alternative bundlers:** tsup 9.0.0 or esbuild work the same way. The adoption numbers are about 55.8M (tsup), 1.89B (esbuild) and 32.9M (tsdown) downloads per month.

### Option B: isolate-package and firebase-tools-with-isolate
- **isolate-package** copies the target package and its internal dependencies into one directory, references them as `file:`, and writes a **pruned lockfile**. It supports npm, pnpm and Yarn, and Bun partly. It is "Compatible with Firebase Functions (1st and 2nd generation)". https://github.com/0x80/isolate-package
- **Why not `pnpm deploy`:** it ships an installed `node_modules`, but Firebase expects source plus a lockfile. https://isolate-package.codecompose.dev/comparison
- **firebase-tools-with-isolate** is a fork of firebase-tools with about 50 lines of changes. Isolation runs automatically when the functions source sits inside a detected monorepo. A daily GitHub Action syncs it to every upstream release, and its version numbers match upstream (15.39.0, published 2026-12-10). https://github.com/0x80/firebase-tools-with-isolate
  - It has about 127k downloads per month, and the repo has 52 stars.
  - **Limitation:** "firebase-tools has a limitation that prevents running predeploy commands containing `=`". Wrap a filtered turbo command in a root script instead. Same source.
- **Trade-off:** you get deterministic lockfiles, at the cost of depending on a fork kept up by one maintainer.

### Node runtime (2nd gen)
- **firebase-tools runtime table:** https://github.com/firebase/firebase-tools/blob/master/src/deploy/functions/runtimes/supported/types.ts

  | Runtime | Status | Deprecated | Decommissioned |
  |---|---|---|---|
  | nodejs20 | GA | 2026-04-30 | 2026-10-30 (already past) |
  | nodejs22 | GA | 2027-04-30 | |
  | nodejs24 | GA | 2028-04-30 | 2028-10-31 |
  | nodejs26 | beta | 2029-04-30 | |

- **Google Cloud runtime-support page:** its dates match the table above. https://docs.cloud.google.com/functions/docs/runtime-support
- **Release history:**
  - firebase-tools v14.26.0 (2025-11-21) added nodejs24 as beta.
  - v15.37.0 (2026-11-19) added the Node.js 26 preview.
  - v15.39.0 fixed deploys that skipped functions when only the runtime changed.

  https://github.com/firebase/firebase-tools/releases
- **Firebase's own docs are out of date.** The pages still list only Node 18, 20 and 22. https://firebase.google.com/docs/functions/manage-functions , https://firebase.google.com/docs/functions/get-started
- **How to set the runtime:** set `"runtime": "nodejs24"` in `firebase.json`. The CLI prefers it over `engines`. https://firebase.google.com/docs/functions/manage-functions

## 4. TypeScript across packages

- **Turborepo internal packages** come in three kinds:
  - Just-in-Time packages: `exports` point at `.ts` source and there is no build step. Turborepo cannot cache a build for them, and `compilerOptions.paths` cannot be used inside them, so use Node subpath imports.
  - Compiled packages.
  - Publishable packages.

  https://turborepo.dev/docs/core-concepts/internal-packages
- **Turborepo on project references:** "We don't recommend using TypeScript Project References". Give each package its own `tsconfig.json` that extends a shared config package. https://turborepo.dev/docs/guides/tools/typescript
- **Nx takes the opposite position:** it recommends workspaces plus project references. https://nx.dev/blog/new-nx-experience-for-typescript-monorepos
- **Matt Pocock** has written that running `tsc` across many packages is awkward, and that project references mean maintaining reference lists by hand. https://x.com/mattpocockuk/status/1793994363694981218 (his public monorepo uses Turborepo and pnpm: https://github.com/mattpocock/total-typescript-monorepo)
- **Expo:** extend `expo/tsconfig.base`. Strict mode is off by default, so set `"strict": true`. https://docs.expo.dev/guides/typescript/
- **Expo's TypeScript versions:** SDK 56 moved to TypeScript 6.0.3, and its CLI's TS resolution was rewritten to "prepare for TS 7". That fixed monorepo bugs with `paths`. https://expo.dev/changelog/sdk-56
  - TypeScript 7.0.2 is on npm, but no source here confirms that Expo SDK 58 supports it. Keep the version that `npx expo install --fix` selects.
- **React Native 0.87 (SDK 58)** makes the Strict TypeScript API the default. Deep imports from `react-native/Libraries/*` are now type errors. https://expo.dev/changelog/sdk-58

## Pitfalls

1. **Duplicate React or React Native.** Expo's guide says duplicate React Native versions in one monorepo are not supported, and duplicate React versions in one app cause runtime errors. Check with `pnpm why --depth=10 react-native`. Fix with `overrides` or `resolutions`. With pnpm, use catalogs. https://docs.expo.dev/guides/monorepos/
2. **Duplicate native modules.** expo-doctor's `AutolinkingDependencyDuplicatesCheck` reports them: "Native builds may only contain one version of any given native module". https://github.com/expo/expo/tree/main/packages/expo-doctor/src/checks
3. **Multiple lockfiles.** expo-doctor's `LockfileCheck` warns about them. Keep exactly one `pnpm-lock.yaml` at the root. Same source.
4. **Custom Metro configs.** `MetroConfigCheck` flags configs that don't extend `expo/metro-config` or that override defaults such as `watchFolders`. Since SDK 52, don't hand-roll monorepo Metro config. Same source, and https://docs.expo.dev/guides/monorepos/
5. **Native dependencies not declared.** Since SDK 54, autolinking follows declared dependencies. A native module that is only hoisted but not declared in `dependencies` or `peerDependencies` will not link. A shared UI package should list native modules as `peerDependencies`, and the app must depend on them. https://expo.dev/changelog/sdk-54
6. **Hardcoded `node_modules` paths** in Gradle or Podfile scripts break under hoisting or isolation ("Script '...' does not exist"). Use `require.resolve`, or `patch-package` for libraries that still hardcode paths. https://docs.expo.dev/guides/monorepos/
7. **Hermes v1 on Android** is not recommended for monorepos as of SDK 55. https://expo.dev/changelog/sdk-55
8. **pnpm and EAS:**
   - The pnpm on EAS images is older than local pnpm 12, so pin it in `eas.json`. https://docs.expo.dev/build-reference/infrastructure/
   - `devEngines.packageManager` with `onFail: "error"` breaks EAS. https://github.com/expo/eas-cli/issues/4779
9. **Firebase:**
   - `workspace:*` must not reach the uploaded `package.json` (§3).
   - Predeploy commands can't contain `=`. https://github.com/0x80/firebase-tools-with-isolate
   - Firebase's docs pages list stale runtimes, so trust firebase-tools' runtime table.
   - The functions emulator has an open issue with Yarn's pnpm linker. https://github.com/firebase/firebase-tools/issues/10813
10. **Node versions:** Expo SDK 58 requires Node 22.13+, 24.3+ or 26+, and odd-numbered releases are not supported. https://expo.dev/changelog/sdk-58 . Use Node 24 everywhere: locally, on EAS through `eas.json` `node`, and in functions through `nodejs24`.
11. **Nx `@nx/expo`** lags Expo SDK releases (§2).
12. **expo-router and react-navigation installed together:** SDK 56 added an expo-doctor warning for this. https://expo.dev/changelog/sdk-56

## Recommended setup for our stack

```
/
├─ package.json             # private, packageManager: pnpm@12.x, scripts call turbo
├─ pnpm-workspace.yaml      # packages: apps/*, packages/*, functions (or services/*)
│                           # catalog: react, react-native, expo, typescript, zod, firebase-*
│                           # catalogMode: strict; minimumReleaseAge; allowBuilds allowlist
│                           # (nodeLinker left at default "isolated")
├─ turbo.json               # tasks: lint, typecheck, test, build (functions only)
├─ firebase.json            # functions: { source: "functions", runtime: "nodejs24",
│                           #   predeploy: ["pnpm build:functions"] }
├─ apps/mobile/             # Expo SDK 58, CNG (no ios/android dirs), eas.json here,
│                           # eas.json profiles pin node 24.x + pnpm version
├─ functions/               # tsdown entry -> lib/index.js; internal pkgs in devDependencies
│                           # (workspace:*) and alwaysBundle'd; npm deps exact-pinned
└─ packages/
   ├─ tsconfig/             # strict base config (extends nothing Expo-specific)
   └─ shared/               # JIT package: exports -> ./src/*.ts, no build step,
                            # platform-neutral (no react-native imports if used by functions)
```

Rules for the agent:
- Add every dependency through `catalog:`.
- Run `npx expo install --fix` and `npx expo-doctor@latest` in CI.
- Run `pnpm why react-native` and `pnpm why react` in CI. Each should report exactly one version.
- Typecheck each package with its own `tsc --noEmit` through turbo. Don't use project references.
- Shared code used by both the app and functions must not import React Native or Node-only APIs. Split it into separate packages when needed.

Caveats:
- **Isolated installs.** If an older React Native library fails with isolated installs, set `nodeLinker: hoisted`. This is Expo's documented fallback.
- **Deterministic function installs.** If deterministic installs for functions become a requirement, switch to firebase-tools-with-isolate. That means a fork from a single maintainer.
- **tsdown is pre-1.0.** tsup and esbuild are stable alternatives.
- **Node 24 on EAS.** The SDK 58 images ship Node 22.23. Setting Node 24 in `eas.json` is allowed, but I haven't verified it on EAS here.
- **Things I could not confirm:**
  - Whether pnpm 12 runs on EAS through `eas.json` `pnpm` or `corepack` without problems.
  - Whether Expo supports TypeScript 7.
  - Whether Cloud Build accepts a `pnpm-lock.yaml` produced by pnpm 12.

## Sources
- https://docs.expo.dev/guides/monorepos/ (last modified 2026-11-17)
- https://docs.expo.dev/build-reference/infrastructure/
- https://docs.expo.dev/build-reference/build-with-monorepos/
- https://docs.expo.dev/eas/json/
- https://docs.expo.dev/guides/typescript/
- https://expo.dev/changelog/sdk-54 , /sdk-55 , /sdk-56 , /sdk-57 , /sdk-58 , https://expo.dev/changelog
- https://github.com/expo/expo/tree/main/packages/expo-doctor/src/checks
- https://github.com/expo/eas-cli/issues/4779
- https://github.com/byCedric/expo-monorepo-example
- https://github.com/t3-oss/create-t3-turbo
- https://pnpm.io/settings , https://pnpm.io/settings/node-modules , https://pnpm.io/catalogs , https://pnpm.io/supply-chain-security , https://pnpm.io/cli/deploy
- https://turborepo.dev/docs/core-concepts/internal-packages , https://turborepo.dev/docs/guides/tools/typescript , https://turborepo.dev/docs/guides/frameworks
- https://nx.dev/blog/new-nx-experience-for-typescript-monorepos
- https://github.com/nrwl/nx/blob/master/packages/expo/src/utils/versions.ts
- https://firebase.google.com/docs/functions/handle-dependencies , https://firebase.google.com/docs/functions/manage-functions , https://firebase.google.com/docs/functions/typescript , https://firebase.google.com/docs/functions/get-started
- https://docs.cloud.google.com/functions/docs/runtime-support
- https://github.com/firebase/firebase-tools/releases , https://github.com/firebase/firebase-tools/issues/653 , https://github.com/firebase/firebase-tools/issues/10813
- https://github.com/firebase/firebase-tools/blob/master/src/deploy/functions/runtimes/supported/types.ts
- https://github.com/0x80/isolate-package , https://isolate-package.codecompose.dev/comparison , https://github.com/0x80/firebase-tools-with-isolate , https://github.com/0x80/mono-ts
- https://tsdown.dev/guide/ , https://tsdown.dev/options/dependencies
- https://github.com/mattpocock/total-typescript-monorepo , https://x.com/mattpocockuk/status/1793994363694981218
- npm registry: `npm view <pkg> version` and https://api.npmjs.org/downloads/point/last-month/<pkg> (queried 2026-12-13)
