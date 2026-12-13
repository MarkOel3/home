# Research: Current Expo baseline (as of 2026-12-13)

Ticket: MarkOel3/home#3 (parent map #1). Question: what is the current recommended Expo baseline for a new iOS + Android (no web) app? Covers SDK version, Expo Router, New Architecture, dev builds vs Expo Go, React Compiler, CNG/prebuild, and what `create-expo-app` templates give you, plus what is stable and what is experimental.

## TL;DR

- **SDK 58** is the current stable release. It shipped 2026-10-15; `expo@latest` = 58.1.3. It pairs React Native 0.88 with React 19.3.0, and TypeScript ~6.0.3 ships in the template.
- **SDK 59** is in pre-release: npm `next` = 59.0.1, and `expo-template-default` has an `sdk-59` tag. No stable announcement had been seen on the changelog as of this writing. Expo ships three SDKs a year, so expect 59 soon.
- The **New Architecture** is mandatory and can't be disabled from SDK 55 on. The legacy architecture has been frozen since June 2025.
- **Hermes V1** has been the default JS engine since SDK 56.
- **Expo Router** is the default navigation and is now versioned with the SDK (`expo-router@58.1.0`). Since SDK 56 it no longer depends on React Navigation.
- **React Compiler** is stable (1.0, 2025-10-07). The default template turns it on with `experiments.reactCompiler: true`. Lint rules ship in `eslint-config-expo` from SDK 55 on.
- **Development builds** are what Expo recommends for any app you ship. Expo Go only runs one SDK at a time, has had store-release delays (SDK 56 and 57), and has required login since 2026-09-03.
- **CNG** applies to every Expo project now. `prebuild` cleans and regenerates by default (SDK 57+). `/ios` and `/android` should be generated and gitignored.
- **Monorepos** have first-class support. Metro is configured automatically, and pnpm isolated installs have been supported since SDK 54, with known library caveats.

## 1. SDK version and pairings

| SDK | Released | React Native | React | Min Node |
|---|---|---|---|---|
| 58 (latest) | 2026-10-15 | 0.88 | 19.3.0 | 22.13.x (also 24.3+ or 26+; odd versions not supported) |
| 57 | 2026-06-30 | 0.86 | 19.2.3 | 22.13.x |
| 56 | 2026-05-21 | 0.85 | 19.2.3 | 20.19.x |

- "Each Expo SDK release targets a single React Native version." "New Expo SDK versions are released three times each year." Source: https://docs.expo.dev/versions/latest/
- SDK 58 platform minimums: Android 7+, compileSdk 37, targetSdk 36; iOS 16.4+, Xcode 26.4+. Source: https://docs.expo.dev/versions/latest/
- SDK 58 makes the UIKit scene-based lifecycle the default: prebuild generates `SceneDelegate.swift`. This is required for apps built with the iOS 27 SDK. R8 is on by default for Android release builds. Sources: https://expo.dev/changelog/sdk-58 and https://expo.dev/changelog/sdk-57
- Since RN 0.87 the Strict TypeScript API is the default. Deep imports from `react-native/Libraries/*` are type errors. The `customConditions` opt-out is due for removal after RN 0.89. Source: https://expo.dev/changelog/sdk-58
- SDKs have roughly a one-year support lifetime. Source: https://expo.dev/changelog/sdk-57
- npm dist-tags, checked 2026-12-13: `expo` latest = 58.1.3, next = 59.0.1. `react-native` latest = 0.89.0 (SDK 59 territory).

## 2. Expo Router

- It is the default in `create-expo-app` ("Expo Router library already installed and configured") and is "only available in Expo CLI projects with Metro." Source: https://docs.expo.dev/router/introduction/
- SDK 56: "`expo-router` no longer depends on `react-navigation`". A codemod exists for the migration. Stack v5 and the Android `Stack.Toolbar` were experimental then. Source: https://expo.dev/changelog/sdk-56
- SDK 58 stable features: data loaders, SSR and middleware "no longer need experimental flags". Native tabs, toolbars and the standard navigation integration are also stable. `withLayoutContext` is deprecated in favour of `integrateWithRouter`. The `PerformanceObserver` API is experimental. Source: https://expo.dev/changelog/sdk-58
- Typed routes: the template enables `experiments.typedRoutes: true`. The flag still lives under `experiments`.
- Most of the server and web features are irrelevant for a native-only app.

## 3. New Architecture

- "SDK 55+: The New Architecture is always enabled and cannot be disabled." SDK 54 was the last SDK where it could be disabled. The legacy arch has been frozen since June 2025. RN 0.82 was the first RN that runs entirely on the New Architecture. Source: https://docs.expo.dev/guides/new-architecture/
- All `expo-*` packages support it. Third-party libraries may still need updates, and "the interop is not perfect". Source: same page.
- Hermes V1 has been the default engine since SDK 56; you can opt out with `useHermesV1` in `expo-build-properties`. SDK 56 and early SDK 57 had a Hermes V1 memory regression with reanimated and worklets, fixed in `expo@57.0.9`. Sources: https://expo.dev/changelog/sdk-56 and https://expo.dev/changelog/sdk-57

## 4. Development builds vs Expo Go

- "A development build is recommended when you want to create your own app and release to app stores." A dev build is "your own version of Expo Go" and supports any native library and native config. Source: https://docs.expo.dev/develop/development-builds/introduction/
- Expo Go supports one SDK only ("The new Expo Go will support only SDK 58"). It was missing from the stores for SDK 56 and delayed for 57 (TestFlight or `eas go` instead). Expo calls it "not recommended as a development environment for production apps". Since 2026-09-03 you must log in to use it. Sources: https://expo.dev/changelog/sdk-58, https://expo.dev/changelog/sdk-57, https://expo.dev/changelog/sdk-56, https://expo.dev/changelog
- Firebase (React Native Firebase) needs native code, so Expo Go is not an option for our stack.
- Dev builds can be built locally (`npx expo run:ios|android`, no account; iOS needs macOS), on EAS cloud, or with `eas build --local`. Source: https://docs.expo.dev/develop/development-builds/introduction/

## 5. CNG / prebuild / config plugins

- "All Expo projects now use Continuous Native Generation." `npx create-expo-app` projects have no `android`/`ios` directories, and `expo run` and `eas build` prebuild automatically. Source: https://docs.expo.dev/workflow/continuous-native-generation/
- SDK 57: `expo prebuild` "clears and regenerates" native directories by default; `--no-clean` opts out. Source: https://expo.dev/changelog/sdk-57
- Re-run prebuild after you add or upgrade a native library, change the app config, or upgrade the SDK. Source: https://docs.expo.dev/develop/development-builds/introduction/
- SDK 56 turned precompiled iOS Expo modules on by default. Source: https://expo.dev/changelog/sdk-56
- Experimental or preview in SDK 58: Expo Modules 2.0 (beta), Swift Package Manager autolinking (preview; CocoaPods is still the default), the Noxcturnal transformer (experimental Babel replacement), `@expo/agent-cli` (experimental). Source: https://expo.dev/changelog/sdk-58

## 6. React Compiler

- React Compiler 1.0 has been stable since 2025-10-07: "fully production-ready". The post adds that "Expo SDK 54 and up has the compiler enabled by default". The compiler lint rules ship in `eslint-plugin-react-hooks` `recommended`. Source: https://react.dev/blog/2025/10/07/react-compiler-1
- On SDK 54+ Expo sets up Babel for the compiler automatically. You enable it with `expo.experiments.reactCompiler: true`. The flag name is still under `experiments`, but the compiler itself is stable. It only compiles app code, not node_modules. Class components are not optimized. `'use no memo'` opts a component out. Source: https://docs.expo.dev/guides/react-compiler/
- From SDK 55, "React Compiler lint rules are included by default with `eslint-config-expo`". Source: same page.

## 7. What `create-expo-app` gives you

Templates are `default` (multi-screen, Router + TS), `blank`, `blank-typescript`, `tabs` and `bare-minimum` (native dirs generated). Source: https://docs.expo.dev/more/create-expo/

I inspected `expo-template-default@58.0.39` from the npm tarball on 2026-12-13:
- **Dependencies:** expo ~58.1.3, expo-router ~58.1.0, react/react-dom 19.3.0, react-native 0.88.2, reanimated 4.7.1, worklets 0.13.0, gesture-handler ~3.3.0, screens ~4.31.0, safe-area-context ~5.11.1, `@expo/ui`, expo-image, expo-symbols, expo-glass-effect, and **react-native-web** with `web.output: "server"`.
- **Dev dependencies:** typescript ~6.0.3 and @types/react ~19.3.0. There is no ESLint config file; `expo lint` generates a flat `eslint.config.js` extending `eslint-config-expo` the first time it runs (https://docs.expo.dev/guides/using-eslint/).
- **tsconfig:** extends `expo/tsconfig.base` with `strict: true` and `@/*` → `./src/*` paths. It does not enable `noUncheckedIndexedAccess` or similar stricter flags.
- **app.json:** `experiments: { typedRoutes: true, reactCompiler: true }`, the `expo-router` and `expo-splash-screen` plugins, and routes in `src/app`.
- **Agent files:** AGENTS.md is generated unless you pass `--no-agents-md`; it points to the docs for your SDK version. SDK 56 added AGENTS.md and CLAUDE.md. Sources: https://docs.expo.dev/more/create-expo/ and https://expo.dev/changelog/sdk-56
- **Package managers:** with pnpm the default is `nodeLinker: hoisted`; isolated installs have been supported since SDK 54. Yarn Berry uses `node-modules` because PnP doesn't work.
- **No Prettier, Biome or oxlint.** Prettier is a documented optional add-on.

## 8. Monorepos

- "Expo has first-class support for monorepos" (Bun, npm, pnpm, Yarn). Metro is configured automatically from SDK 52 on. Put apps in `apps/`. Source: https://docs.expo.dev/guides/monorepos/
- Isolated installs have been supported since SDK 54, but some libraries still fail; the fallback is `nodeLinker: hoisted`. Autolinking module resolution is automatic in monorepos from SDK 55.
- Hard limits: "Duplicate React Native versions in a single monorepo are not supported"; duplicate React versions in one app cause runtime errors.

## Recommendation for our stack (Expo + Firebase, iOS + Android, agent-owned)

1. **Pin SDK 58**, or whichever SDK is `latest` when you scaffold; the skill should resolve it at run time rather than hard-code it. Scaffold with `npx create-expo-app@latest --template default@sdk-58`, then remove the web pieces: `react-native-web`, `react-dom`, the `web` block in app.json, and the `web` script. Set `platforms: ["ios","android"]`.
2. **Use development builds only.** Never rely on Expo Go, because RN Firebase needs native code. Add `expo-dev-client` and build locally or on EAS.
3. **Use CNG.** Gitignore `/ios` and `/android` and make every native change through app config and config plugins. Use `expo-build-properties` for native knobs.
4. **Keep the template's React Compiler and typed routes on.** Treat them as stable despite the `experiments` namespace.
5. **Accept the New Architecture and Hermes V1 as givens.** Check that each third-party native library supports the New Architecture before adding it.
6. **Tighten TypeScript beyond the template.** Add `noUncheckedIndexedAccess`, `exactOptionalPropertyTypes` and the like. Linting is a separate ticket; the template only gives you `eslint-config-expo`.
7. **Monorepo:** use pnpm workspaces with apps in `apps/`. Start with `nodeLinker: hoisted` unless every native dependency is confirmed to work with isolated installs, and enforce a single React and RN version.

### Caveats
- SDK 59 is on the npm `next` tag. Re-check its status before you finalise the spec, and design the skill to follow `latest` instead of a hard-coded number.
- Stay away from features marked experimental, alpha or beta: Expo Modules 2.0, SPM autolinking, the Noxcturnal transformer, `@expo/agent-cli`, the Router `PerformanceObserver`, and `expo-app-intents`.
- Hermes V1 and reanimated or worklets had regressions in 2026. Pin `expo` patch versions via `npx expo install --fix` and run `npx expo-doctor` in CI.
- I took some page facts from fetched summaries of the official docs, which were modified in November 2026. The version numbers come from npm and the template tarball directly.
