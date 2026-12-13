# Testing stack for Expo + Firebase

Research for [issue #6](https://github.com/MarkOel3/home/issues/6) (parent map #1). Researched 2026-12-13. Versions are the npm `latest` dist-tag on that date.

## Question

What is the current recommended testing stack for an Expo + Firebase (iOS + Android, no web) monorepo? Covers Jest (jest-expo) vs Vitest for React Native, React Native Testing Library, security rules testing against emulators, Cloud Functions testing, and E2E (Maestro vs Detox), including CI and how fast the feedback loop is for an agent.

## Recommendation

| Layer | Tool | Version (2026-12-13) | Runs in CI as |
|---|---|---|---|
| App unit/component tests | Jest 30 + `jest-expo` preset | jest 30.5.2, jest-expo 58.0.16 | `jest` on Linux, no device |
| Component queries/interaction | `@testing-library/react-native` (RNTL) + `userEvent` | 14.1.1 | same |
| Navigation tests | `expo-router/testing-library` (`renderRouter`) | ships with expo-router, needs RNTL >= 14 | same |
| Firestore/Storage rules | `@firebase/rules-unit-testing` against the emulators | 6.0.0 (peer `firebase` ^13) | `firebase emulators:exec --only firestore,storage,auth "<test cmd>"` |
| Cloud Functions | `firebase-functions-test` (wrap triggers/callables) + emulators for integration | 4.0.0 (Node >= 22) | same `emulators:exec` job |
| Node-only packages (functions, rules tests, shared domain logic) | Vitest *or* Jest (see trade-off below) | vitest 5.1.2 | plain Node job |
| E2E | Maestro flows in `.maestro/` | Maestro CLI 2.13.0 (2026-11-27) | EAS Workflows `maestro` job, or Maestro CLI on a self-managed runner |

Opinionated defaults for the scaffold:

1. **Jest for the Expo app is not optional.** Vitest has no maintained React Native story; Expo, RNTL and Expo Router all document and test against Jest only.
2. **Test behaviour through RNTL, not snapshots.** `react-test-renderer` is dead for React 19+, and Expo itself recommends E2E over snapshot tests for UI.
3. **Rules tests are mandatory and run against the emulator**, with `demo-*` project IDs so nothing can hit production.
4. **Functions: prefer emulator-backed integration tests** over `firebase-functions-test` offline mode (Firebase calls offline mode "generally not recommended" for Firestore/RTDB functions). Keep handler logic in pure functions that unit-test without Firebase at all.
5. **Maestro over Detox for E2E.** It is what Expo documents and runs natively in EAS Workflows, needs no app-side code, and works on EAS builds. Use `testID`s as selectors.
6. **Agent feedback loop tiers:** typecheck + lint + Jest/Vitest with `--changedSince=origin/main` on every change (seconds); emulator suite for rules/functions per PR (tens of seconds to minutes, JVM start-up dominates); Maestro E2E per PR or nightly on built binaries (many minutes, macOS workers for iOS).

### Runner choice for Node-only workspaces (open trade-off)

- **One runner (Jest everywhere):** one config style, one mental model for the agent, `firebase-functions-test` examples are Jest/Mocha. Cost: slower startup and Jest's ESM/TS transform friction in Node packages.
- **Split (Jest in `apps/mobile`, Vitest in Node packages):** fast native-ESM/TS runs and Matt Pocock-style Vitest ergonomics where they work. Cost: two runners, two config/matcher dialects. `firebase-functions-test` 4.0.0 made `jest` an optional peer (release notes, 2026-12-11) and its README says "With your testing framework of choice", so Vitest is workable but not an officially shown path.

Leaning: **Jest everywhere** for the first version of the scaffold (consistency beats speed for an agent-owned repo; one dialect of mocks and matchers). Revisit if Node test runs become a bottleneck.

## Findings

### Jest + jest-expo

- `jest-expo` is "a Jest preset that mocks the native part of the Expo SDK". Install with `npx expo install jest-expo jest @types/jest --dev` and set `"preset": "jest-expo"`. [Expo: Unit testing with Jest](https://docs.expo.dev/develop/unit-testing/) (modified 2026-11-30)
- "In SDK 58 and later, `jest-expo` requires Jest 30." (same page). jest-expo 58.0.16 peers: `jest ^29 || ^30`, `@react-native/jest-preset ^0.88.1`. [npm registry](https://registry.npmjs.org/jest-expo/latest)
- "`react-test-renderer` does not support React 19 and above" — remove it and use RNTL. (Expo unit testing page)
- For UI, "we recommend end-to-end tests instead of snapshot unit tests", pointing to Maestro on Expo Workflows. (same page)
- ESM / native packages may need `transformIgnorePatterns` changes (npm, pnpm and Bun variants documented). Relevant for Firebase packages in a pnpm monorepo. (same page)
- Speed knobs the docs show: watch mode, `--coverage=false`, `--changedSince=origin/main`. No benchmarks are published.

### Vitest for React Native

- The only RN integration, `vitest-react-native` (vitest-community), is labelled "still WIP"; its latest npm release is 0.1.5 from 2024-01-30. [repo](https://github.com/vitest-community/vitest-react-native), [npm](https://registry.npmjs.org/vitest-react-native)
- RNTL: "It is tested to work with Jest"; it "officially supports running with the React Native Jest preset". [RNTL intro](https://oss.callstack.com/react-native-testing-library/docs/start/intro)
- Conclusion: not viable for the app package. Vitest 5.1.2 is fine for pure Node/TS packages.

### React Native Testing Library

- v14.x is current (14.1.1, 2026-12-01). Peers: `react >= 19`, `react-native >= 0.78`, `jest >= 29`, `test-renderer ^1.0.0` (its own renderer replacing react-test-renderer). [npm](https://registry.npmjs.org/@testing-library/react-native/latest)
- Runs "React Native runtime simulation on top of Test Renderer"; API: `render`, `screen`, queries, `userEvent.setup()` with `await user.press(...)`. Docs include an "LLM Guidelines" page, useful to link from the scaffold's agent instructions. [RNTL intro](https://oss.callstack.com/react-native-testing-library/docs/start/intro)
- Caveat: RNTL says Jest Expo "might work but [is] not officially supported". Expo does document and support the combination from its side.

### Expo Router testing

- `expo-router/testing-library` gives `renderRouter` (in-memory routes, `initialUrl` for deep links) and matchers `toHavePathname`, `toHaveSegments`, `toHaveSearchParams`, etc. "requires `@testing-library/react-native` version 14 or newer" on SDK 58+. [Expo Router testing](https://docs.expo.dev/router/reference/testing/) (modified 2026-10-16)
- Tests must not live under `app/`: "All files inside your **app** directory must be either routes or layout files."

### Security rules (Firestore / Storage)

- Use the v9 modular API of `@firebase/rules-unit-testing`: `initializeTestEnvironment`, `authenticatedContext`/`unauthenticatedContext`, `withSecurityRulesDisabled` for seeding, `assertSucceeds`/`assertFails`. "The v9 Rules Unit Testing library is always aware of the emulators and never touches your production resources." [Firebase: Build unit tests](https://firebase.google.com/docs/rules/unit-tests)
- "The emulators persist data between test invocations on a single emulator run" — call `clearFirestore()` / `clearStorage()` between tests.
- Current package 6.0.0 (2026-10-07), peer `firebase ^13` (firebase 13.5.0 is latest). Runner-agnostic (plain promises), so works with Jest or Vitest.

### Cloud Functions

- `firebase-functions-test` offers online mode (real test project + service account) and offline mode (stub everything). Offline is "generally not recommended if you have Cloud Firestore or Realtime Database functions." [Firebase: Unit testing of Cloud Functions](https://firebase.google.com/docs/functions/unit-testing)
- v4.0.0 (2026-12-11): Node >= 22, jest now optional peer, `mockConfig()` throws under firebase-functions v7+ (`functions.config()` removed — use `firebase-functions/params`), typed v2 callables (`WrappedV2CallableFunction<T, Return>`), firebase-admin v14 support. [release notes](https://github.com/firebase/firebase-functions-test/releases/tag/v4.0.0)
- Better than online mode for us: run the Functions emulator with a `demo-*` project ("We recommend you use demo projects wherever possible") so no credentials are needed in CI. Emulator limits: no retries, no memory/CPU limits, no IAM, simplified task-queue dispatch, execution time differs from production; the Functions emulator is marked beta. [Firebase: Connect to the Cloud Functions emulator](https://firebase.google.com/docs/emulator-suite/connect_functions)
- In CI, missing secrets fail ("the emulator might fail to access secret values due to permission restrictions") — commit a `.secret.local` with fake values for tests.

### Emulators in CI

- "`firebase emulators:exec` method is generally more appropriate for continuous integration workflows" — starts emulators, runs a script, stops them. Use `--only`, cache `~/.cache/firebase/emulators/`. Needs Java JDK 11+ (Firestore/RTDB/Storage emulators run on the JVM), Node 16+. No login needed except for Hosting. [Firebase: Install and configure the Emulator Suite](https://firebase.google.com/docs/emulator-suite/install_and_configure)
- firebase-tools 15.39.0 (2026-12-10).
- For E2E against emulators from a device: Android emulator reaches host at `10.0.2.2` and needs cleartext allowed (API 28+). (connect_functions page)

### E2E: Maestro vs Detox

**Maestro**
- Expo's official E2E guide is Maestro on EAS Workflows: `.maestro/` flows, an `e2e-test` build profile, a `build` job feeding a `maestro` job, triggerable on `pull_request`. [Expo: E2E tests on EAS Workflows](https://docs.expo.dev/eas/workflows/examples/e2e-tests/) (modified 2026-12-08)
- EAS caveats: "Maestro tests are in alpha"; Android emulator jobs need `linux-*-nested-virtualization` workers, iOS simulator jobs need `macos-*`; supports `shards`, `retries`, `retry_failed_only`, `record_screen`, tags; scheduled workflows are paid-plan only; Maestro Cloud needs its own paid plan. [Expo Workflows syntax](https://docs.expo.dev/eas/workflows/syntax/) (modified 2026-12-11)
- "Maestro tests the final bundled binary" — no app-side dependency; "Full compatibility with Expo Go, development builds, and EAS Workflows"; prefer `testID` over visible text. [Maestro: React Native](https://docs.maestro.dev/platform-support/react-native)
- Active: CLI 2.13.0 (2026-11-27), 2.12.x in Oct/Nov. [releases](https://github.com/mobile-dev-inc/maestro/releases)

**Detox**
- Gray-box framework that syncs with app internals to reduce flakiness. Docs say nothing about Expo; requires native project changes (prebuild + config plugin) and a Jest-based runner. [Detox getting started](https://wix.github.io/Detox/docs/introduction/getting-started)
- Release cadence has slowed: latest GitHub release 20.51.3 (2026-05-30), npm 20.51.4 (2026-06-16); nothing since. [releases](https://github.com/wix/Detox/releases)
- Verdict: Detox only if we hit flakiness Maestro cannot handle; not the default.

## Agent feedback loop

| Tier | Command | Needs | Typical speed |
|---|---|---|---|
| Inner loop | `jest --changedSince=origin/main` / `vitest related` | Node only | seconds |
| Backend | `firebase emulators:exec --only auth,firestore,storage,functions "pnpm test:rules && pnpm test:functions"` | Node 22+, JDK | emulator boot adds tens of seconds |
| E2E | EAS Workflow `build` -> `maestro` | EAS build, macOS/Linux-nested-virt workers | many minutes (native build dominates); run on PR label or nightly |

Speed figures are qualitative: none of the official sources publish benchmarks.

## Caveats / open questions

- Choice of Firebase client SDK (Firebase JS SDK vs React Native Firebase, 27.2.0) changes how app-side Firebase is mocked in Jest; RNFB needs native-module mocks. Decide in the Firebase SDK ticket.
- Maestro on EAS is alpha and E2E costs EAS/macOS minutes; budget accordingly or run Maestro on GitHub Actions with self-built binaries.
- RNTL lists jest-expo as not officially supported (works in practice and is Expo's documented path).
- Functions emulator is beta.
