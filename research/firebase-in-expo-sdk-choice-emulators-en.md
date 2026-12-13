# Firebase in Expo (iOS + Android): SDK choice, emulators, environments, typed Firestore

Researched 2026-12-13. Versions from `npm view` on that date unless stated otherwise.

## Question

For a skill that scaffolds Expo + Firebase monorepos (iOS + Android only, no web; app + Cloud Functions + shared types), which we want strict, maintained and widely adopted:

1. React Native Firebase (`@react-native-firebase/*`, "RNFB") or the Firebase JS SDK (`firebase`)?
2. How to wire the Auth, Firestore, Functions and Storage emulators from the iOS simulator, the Android emulator and physical devices.
3. How to run dev, staging and prod Firebase projects (google-services files, `APP_VARIANT`, EAS environments, `.firebaserc`).
4. Which typed Firestore patterns to use (`withConverter`, shared zod schemas, Timestamps).

## TL;DR: what to use in our stack

- **Use React Native Firebase v27 (modular API only) in the app, `firebase-admin` + `firebase-functions` in the backend, and zod v4 in a shared package.** Don't use the JS SDK in the app.
  - RNFB uses the native SDKs, so it covers Crashlytics, Analytics, App Check (App Attest / Play Integrity) and Messaging.
  - RNFB gets native on-disk Firestore offline persistence by default, and native Auth persistence with no setup.
  - The JS SDK on React Native has no disk persistence for Firestore (only memory), needs AsyncStorage glue for Auth, and lacks Crashlytics and Analytics.
- **Pinned versions as of 2026-12-13:**
  - `@react-native-firebase/*` 27.2.0, with Firebase iOS 13.x through SPM and Android BoM 35.x
  - `expo` 58.1.3 (SDK 58, React Native 0.88, React 19.3)
  - `expo-build-properties` 58.0.12
  - `firebase` (JS) 13.5.0
  - `firebase-tools` 15.39.0
  - `firebase-functions` 7.4.0
  - `firebase-admin` 14.6.0
  - `zod` 4.6.7
- **Required build settings:**
  - Use a development build (`expo-dev-client`). RNFB can't run in Expo Go.
  - Set `expo-build-properties` to `ios.useFrameworks: "dynamic"`. **Do not use `"static"`.** That advice is outdated for v27, which is SPM-only.
  - The New Architecture is mandatory, both in RNFB v26+ and in Expo SDK 55+.
- **Emulators:**
  - Read the host from `Constants.expoConfig.hostUri` (the dev machine's LAN IP). Fall back to `10.0.2.2` on the Android emulator and `127.0.0.1` on the iOS simulator.
  - Set `"host": "0.0.0.0"` for each emulator in `firebase.json` so physical devices can connect.
  - Call every `connect*Emulator` before the first use of each service, and only in dev builds.
  - Use a `demo-*` project ID locally and `--import`/`--export-on-exit` for seed data.
- **Environments:**
  - Use one Firebase project per environment, each with its own app registrations.
  - Use `app.config.ts` keyed on `APP_VARIANT`, with bundle IDs `com.x.app.dev`, `.preview` (staging) and `com.x.app`.
  - Store the google-services files as EAS **file** environment variables, read via `process.env.GOOGLE_SERVICES_JSON`.
  - Map EAS environments `development`, `preview` and `production` to Firebase aliases `dev`, `staging` and `prod` in `.firebaserc`. Use `functions/.env.<alias>` plus `defineSecret` for Functions config.
- **Typed Firestore:**
  - Define a zod schema for each collection in `packages/shared`.
  - Write a thin `FirestoreDataConverter<App, Db>` per SDK that calls `schema.parse` in `fromFirestore`. RNFB's modular types include `FirestoreDataConverter` with both generics and `withConverter`.
  - Keep Timestamps out of the shared schemas: either use a structural Timestamp schema, or convert to `Date` or epoch ms at the converter boundary.

**Caveats:**

- RNFB v27 is only about 2 months old (v27.0.0, 19 Oct 2026). Its SPM and dynamic-linkage path has had a run of fix releases (26.3.3, 27.0.0, 27.1.1).
  - If a third-party native pod breaks under dynamic frameworks, the RNFB docs offer no supported static fallback. The only fallback is staying on v26 with `disableSPM`. Treat this as a risk to check before we pin.
- The FAQ on EAS file environment variables shows only `android.googleServicesFile`. That `ios.googleServicesFile` works the same way is an inference.
- Custom EAS environment names such as "staging" require the Enterprise or Production plan. That is why we map staging to `preview`.

---

## 1. RNFB vs. the Firebase JS SDK

### Facts

| Topic | React Native Firebase | Firebase JS SDK (`firebase`) |
|---|---|---|
| Current version | 27.2.0 (25 Nov 2026), which bumps Android BoM 35.2.0 ([releases](https://github.com/invertase/react-native-firebase/releases)) | 13.5.0 (09 Dec 2026) ([releases](https://github.com/firebase/firebase-js-sdk/releases)) |
| Expo Go | Not supported; needs a dev build ([Expo guide](https://docs.expo.dev/guides/using-firebase/), [rnfirebase.io](https://rnfirebase.io/)) | Works in Expo Go ([Expo guide](https://docs.expo.dev/guides/using-firebase/)) |
| Native-only products | Crashlytics, Analytics, App Check native providers, Messaging (all are RNFB packages: [rnfirebase.io](https://rnfirebase.io/), [App Check](https://rnfirebase.io/app-check/usage)) | "does not support all services for mobile apps"; no Analytics, Crashlytics or Dynamic Links when used in Expo ([Expo guide](https://docs.expo.dev/guides/using-firebase/)) |
| New Architecture | Required since v26; every native package is a Codegen TurboModule ([migrating to v26](https://rnfirebase.io/migrating-to-v26)) | Pure JS |
| API style | Modular only. The namespaced API was deprecated with warnings in v22 ([v22](https://rnfirebase.io/migrating-to-v22)) and **removed in v26** ([v26](https://rnfirebase.io/migrating-to-v26)). It mirrors the JS SDK modular API. | Modular (v9+) ([Expo guide](https://docs.expo.dev/guides/using-firebase/)) |
| Firestore offline | On by default on native platforms ([RNFB Firestore](https://rnfirebase.io/firestore/usage)), matching the native SDKs ([Firebase offline docs](https://firebase.google.com/docs/firestore/manage-data/enable-offline)) | No IndexedDB on React Native, so the SDK falls back to a memory cache. Feature request [firebase-js-sdk#7947](https://github.com/firebase/firebase-js-sdk/issues/7947) has been open since Jan 2024, and a maintainer suggested using the native SDKs through a React Native wrapper. |
| Auth persistence | The native SDKs persist automatically. `setPersistence` throws, and the `initializeAuth` deps are ignored ([RNFB Auth](https://rnfirebase.io/auth/usage)). | You need `initializeAuth(app, { persistence: getReactNativePersistence(AsyncStorage) })` ([expo/fyi](https://github.com/expo/fyi/blob/main/firebase-js-auth-setup.md)). The function is exported from the auth package's React Native entry ([index.rn.ts](https://github.com/firebase/firebase-js-sdk/blob/main/packages/auth/index.rn.ts)), with optional peer `@react-native-async-storage/async-storage ^2.2.0 \|\| ^3.0.0` ([auth package.json](https://github.com/firebase/firebase-js-sdk/blob/main/packages/auth/package.json)). |
| Metro / ESM | Not applicable | Expo requires `firebase@12.0.0`+; "Versions before this version cause ES module resolution errors" ([Expo guide](https://docs.expo.dev/guides/using-firebase/)). A React Native entry point was added in 11.10.0 ([JS release notes](https://firebase.google.com/support/release-notes/js)). Older advice to add `cjs` to `sourceExts` appears obsolete; the current [Metro guide](https://docs.expo.dev/guides/customizing-metro/) doesn't mention it (**unverified** whether it's still needed). |

### RNFB v27 platform requirements ([rnfirebase.io](https://rnfirebase.io/), [migrating to v27](https://rnfirebase.io/migrating-to-v27))

- **Firebase iOS SDK:** 13, distributed **only via Swift Package Manager**. The CocoaPods path has been removed.
- **Frameworks:** they must be dynamic. Set `expo-build-properties` to `ios.useFrameworks: "dynamic"`. With `"static"` or `disableSPM: true`, "pod install and prebuild fail".
- **Toolchain and targets:**
  - Xcode 26.2 or later
  - iOS deployment target 15.0
  - Android `minSdk` 24
  - JDK 17 or later
  - Kotlin Gradle plugin 2.4.0 or later
- **Tested with:** Expo 58.0.0 and React Native 0.88.0-rc.3.
- **Config plugins:** list them in `plugins`, e.g. `@react-native-firebase/app`, `/auth`, `/crashlytics` and `/app-check`, plus `expo-build-properties`.
  - The Analytics plugin is required on Expo SDK 58+ for link attribution.
  - Set `expo.android.googleServicesFile` and `expo.ios.googleServicesFile`.
  - Run `npx expo prebuild --clean`.
- **Crashlytics:** crashes forced in `expo-dev-client` debug builds usually don't reach Crashlytics, so test with a release build.
- **Removed in v26:** the `firebase.<module>()` default export and the `Firebase*Types` namespaces.
- **No longer Promises in v26:** some sync APIs, e.g. `initializeFirestore`, `logEvent` and `initializeAppCheck`. Calling `.then()` on them throws ([v26](https://rnfirebase.io/migrating-to-v26)).
- **iOS Simulator push:** on the ARM64 simulator, registration for push is skipped, so test Messaging on a physical device ([v26](https://rnfirebase.io/migrating-to-v26)).

### Expo platform facts

- **Expo SDK 58** was released 15 Oct 2026 ([changelog](https://expo.dev/changelog)). It pairs with React Native 0.88 and React 19.3.0 ([SDK reference](https://docs.expo.dev/versions/latest/)).
- **New Architecture:** always on and cannot be disabled from SDK 55. `newArchEnabled` is ignored ([Expo New Architecture guide](https://docs.expo.dev/guides/new-architecture/)).
- **Development builds:** a dev build is "your own version of Expo Go", built with `expo-dev-client`. Rebuild only when native deps, the app config or the SDK change ([dev builds](https://docs.expo.dev/develop/development-builds/introduction/)).
- **`expo-build-properties`:** `ios.useFrameworks` accepts `'static' | 'dynamic'`. `ios.forceStaticLinking` can keep specific pods static ([build-properties](https://docs.expo.dev/versions/latest/sdk/build-properties/)).

### Recommendation and why

Use **RNFB**:

- It is the only option that gives us Crashlytics, Analytics, native App Check attestation, Messaging and a persistent Firestore cache on iOS and Android.
- We don't ship web, so the main advantages of the JS SDK (Expo Go, web parity) don't apply.
- Its modular API matches the JS SDK's signatures, so agent knowledge of the JS SDK carries over, as does shared code style with `firebase-admin`, which differs.

Scaffold-time rules:

- No need to set `globalThis.RNFB_MODULAR_DEPRECATION_STRICT_MODE` (a v22-era flag): the namespaced API is gone in v26+, so it has nothing to catch.
- Ban the `firebase` package in the app workspace with a lint rule, so the two SDKs are never mixed.

---

## 2. Emulators

### Defaults ([install & configure](https://firebase.google.com/docs/emulator-suite/install_and_configure))

- **Ports:**

  | Emulator | Port |
  |---|---|
  | Auth | 9099 |
  | Firestore | 8080 |
  | Functions | 5001 |
  | Storage | 9199 |
  | UI | 4000 |

- **Java:** the suite needs JDK 11+.
- **Seed data:** `--import=DIR` loads data, `--export-on-exit=DIR` saves it on shutdown, and `firebase emulators:export DIR` exports from a running suite.
- **CI:** `firebase emulators:exec` runs a script and then stops the emulators.

### Connect APIs (RNFB, the same names as the JS modular API)

| Service | Call | Source |
|---|---|---|
| Auth | `connectAuthEmulator(getAuth(), \`http://${host}:9099\`)` (takes a full URL) | [RNFB Auth](https://rnfirebase.io/auth/usage) |
| Firestore | `connectFirestoreEmulator(db, host, 8080)` before any read, write or listener; a second call is ignored | [RNFB Firestore](https://rnfirebase.io/firestore/usage) |
| Functions | `connectFunctionsEmulator(getFunctions(getApp(), region), host, 5001)` before any callable; pass the region if it isn't us-central1 | [RNFB Functions](https://rnfirebase.io/functions/usage) |
| Storage | `connectStorageEmulator(getStorage(), host, 9199)` | [RNFB Storage](https://rnfirebase.io/storage/usage) |

The Firebase JS docs show the same modular signatures:

- [Auth](https://firebase.google.com/docs/emulator-suite/connect_auth)
- [Firestore](https://firebase.google.com/docs/emulator-suite/connect_firestore)
- [Functions](https://firebase.google.com/docs/emulator-suite/connect_functions)
- [Storage](https://firebase.google.com/docs/emulator-suite/connect_storage)

### Host addresses

- **Android emulator:** `10.0.2.2` is the special alias for the host machine's localhost ([connect_and_prototype](https://firebase.google.com/docs/emulator-suite/connect_and_prototype)).
  - On Android, RNFB **rewrites `localhost` and `127.0.0.1` to `10.0.2.2`** for Firestore, Functions and Storage. Opt out with `android_bypass_emulator_url_remap: true` in RNFB's `firebase.json` ([RNFB Firestore](https://rnfirebase.io/firestore/usage), [Functions](https://rnfirebase.io/functions/usage), [Storage](https://rnfirebase.io/storage/usage)).
  - The Auth doc instead tells you to pass `10.0.2.2` explicitly ([RNFB Auth](https://rnfirebase.io/auth/usage)).
- **iOS simulator:** `127.0.0.1` (same RNFB docs).
- **Physical device:** use your machine's LAN IP ([RNFB Functions](https://rnfirebase.io/functions/usage), [Firestore](https://rnfirebase.io/firestore/usage)).
  - The emulators listen only on localhost by default.
  - For other devices, set `"host": "0.0.0.0"` in the emulator's `firebase.json` block. The official doc shows this for Hosting ([use_hosting](https://firebase.google.com/docs/emulator-suite/use_hosting)). That the same key works for each of auth, firestore, functions and storage is common practice but **unverified** in the official docs I read. Only do this on trusted networks.
- **Deriving the host from the dev server:** `Constants.expoConfig.hostUri` is the config served by the dev server and can be `null` ([expo-constants](https://docs.expo.dev/versions/latest/sdk/constants/)).
  - Parsing `hostUri.split(':')[0]` to get the LAN IP is a common pattern. The `host:port` format is **unverified** in the docs.
  - Recommended logic:
    1. If `hostUri` exists and isn't `localhost` or `127.0.0.1`, use its host (works on physical devices and simulators).
    2. Otherwise use `10.0.2.2` on Android and `127.0.0.1` on iOS.
- **Gate:** connect only when `__DEV__` and an explicit `EXPO_PUBLIC_USE_EMULATORS=1` are both set, so a dev build can still hit the real dev project.

### Cleartext and ATS

- **Android:** 9+ blocks cleartext HTTP by default, so a `network_security_config.xml` may be needed to reach the emulator ([connect_functions](https://firebase.google.com/docs/emulator-suite/connect_functions)).
  - `expo-build-properties` exposes `android.usesCleartextTraffic` (default `false` on Android 9+) ([build-properties](https://docs.expo.dev/versions/latest/sdk/build-properties/)).
  - Whether RN/Expo debug builds already allow cleartext (Metro uses HTTP) is **unverified**. Test this, and enable cleartext only in the development variant.
- **iOS:** the native Firebase docs disable SSL for the emulator host ([connect_firestore](https://firebase.google.com/docs/emulator-suite/connect_firestore)). Whether ATS blocks plain HTTP to a LAN IP in Expo dev builds is **unverified**. If it does, add `NSAppTransportSecurity` → `NSAllowsLocalNetworking` to the dev variant only.

### Project ID and seed data

- **Project ID:** cross-service triggers and Security Rules that depend on Auth need the project ID in client code to match the one the CLI uses ([connect_functions](https://firebase.google.com/docs/emulator-suite/connect_functions)).
- **`demo-*` projects:** using one (which never touches real resources) is established Firebase practice, but the pages I fetched didn't state it, so it is **unverified** here.
  - Recommendation: `firebase emulators:start --project demo-<app> --import=./emulator-seed --export-on-exit=./emulator-seed`.
  - Use a dedicated `demo` variant of the google-services files, or at least the same project ID.
- **`singleProjectMode`:** set `singleProjectMode: false` in `firebase.json` to suppress warnings about multiple project IDs ([install & configure](https://firebase.google.com/docs/emulator-suite/install_and_configure)).
- **Clearing Firestore:** send `DELETE http://localhost:8080/emulator/v1/projects/<id>/databases/(default)/documents` ([connect_firestore](https://firebase.google.com/docs/emulator-suite/connect_firestore)).
  - Native offline caches can diverge from cleared emulator data. Consider `initializeFirestore(app, { persistence: false })` when on emulators ([RNFB Firestore](https://rnfirebase.io/firestore/usage)).
- **Admin SDK / Functions:** emulator discovery uses environment variables, e.g. `FIREBASE_STORAGE_EMULATOR_HOST=127.0.0.1:9199` with no protocol ([connect_storage](https://firebase.google.com/docs/emulator-suite/connect_storage)).

---

## 3. Multiple environments

**Firebase side**

- Create one Firebase project per environment. Register iOS and Android apps in each with that variant's bundle ID, which gives each project its own `GoogleService-Info.plist` and `google-services.json`.
- **Aliases:** `firebase use --add` writes them to `.firebaserc`. Commit it for team repos. Override per command with `--project`, e.g. `firebase deploy --only functions --project=prod` ([CLI aliases](https://firebase.google.com/docs/cli#project_aliases)).
- **Partial deploys:** `--only functions,firestore,storage` (same source).
- **Functions config:**
  - `functions/.env` is shared, `.env.<projectId|alias>` is per project, and `.env.local` applies only in the emulator.
  - Use `defineString` and `defineSecret` (Secret Manager), and read params in `onInit()`, not at global scope.
  - `functions.config()` is deprecated, and new deploys using it fail after March 2027 ([config-env](https://firebase.google.com/docs/functions/config-env)).

**Expo side**

- **App variants:** `app.config.(js|ts)` reads `process.env.APP_VARIANT` and returns a different `name`, `ios.bundleIdentifier` and `android.package` (`.dev`, `.preview`, or none) ([variants tutorial](https://docs.expo.dev/tutorial/eas/multiple-app-variants/), [build-reference/variants](https://docs.expo.dev/build-reference/variants/)).
  - In `eas.json`, each build profile sets `env.APP_VARIANT`.
  - Locally, run `APP_VARIANT=development npx expo start`.
  - Switching variants for local builds needs `prebuild --clean` with the same `APP_VARIANT`.
  - New identifiers trigger new keystores and provisioning profiles.
- **EAS environments:**
  - The defaults are `development`, `preview` and `production`. Custom names need the Enterprise or Production plan.
  - Visibility is plain text, sensitive or secret.
  - The `environment` field on an `eas.json` build profile loads that environment's variables.
  - `eas env:pull` can't pull secrets.
  - Everything in client code is public ([EAS env vars](https://docs.expo.dev/eas/environment-variables/)).
- **File variables:**
  - Upload git-ignored `google-services.json` as a file variable. On the build runner it becomes a path, e.g. `GOOGLE_SERVICES_JSON=/path/...`.
  - Reference it as `android: { googleServicesFile: process.env.GOOGLE_SERVICES_JSON ?? './local/path' }` ([EAS env FAQ](https://docs.expo.dev/eas/environment-variables/faq/)).
  - Doing the same with `GOOGLE_SERVICE_INFO_PLIST` → `ios.googleServicesFile` is an inference (**unverified** example).

**Recommended layout**

| Environment | EAS environment / profile | `APP_VARIANT` | Bundle ID suffix | Firebase alias |
|---|---|---|---|---|
| Local | n/a | `development` | `.dev` | `demo-<app>` (emulators) or `dev` |
| Dev | `development` | `development` | `.dev` | `dev` |
| Staging | `preview` | `preview` | `.preview` | `staging` |
| Prod | `production` | unset / `production` | none | `prod` |

**Validation in `app.config.ts`:** parse `APP_VARIANT` and the file paths with zod, and fail the config evaluation on unknown values. This fits our strict, agent-owned stance; it is our design choice, not documented by Expo.

---

## 4. Typed Firestore

- **JS SDK converter:**
  - The signature is `FirestoreDataConverter<AppModelType, DbModelType extends DocumentData = DocumentData>`, with `fromFirestore(snapshot, options?)` and `toFirestore(WithFieldValue<App>)` or `toFirestore(PartialWithFieldValue<App>, SetOptions)`.
  - The docs show a `Post`/`PostDbModel` example that converts ms ↔ `Timestamp`. `updateDoc()` checks against `DbModelType` ([reference](https://firebase.google.com/docs/reference/js/firestore_.firestoredataconverter)).
- **RNFB:**
  - Its modular TypeScript declares `FirestoreDataConverter<AppModelType, DbModelType extends DocumentData = DocumentData>`, `WithFieldValue`, `PartialWithFieldValue` and `withConverter` on `Query`, `CollectionReference` and `DocumentReference` ([lib/types/firestore.ts](https://raw.githubusercontent.com/invertase/react-native-firebase/main/packages/firestore/lib/types/firestore.ts)).
  - At runtime, `withConverter` throws if either function is missing, and `null` removes the converter ([RNFB Firestore](https://rnfirebase.io/firestore/usage)).
- **Timestamps:** create client values with `Timestamp.now()`, `fromDate` or `fromMillis`, read them with `toDate()` or `toMillis()`, and use `serverTimestamp()` for server time ([RNFB Firestore](https://rnfirebase.io/firestore/usage)).
- **zod 4:**
  - Zod 4 is stable, and the latest is 4.6 (npm 4.6.7). It requires TypeScript 5.5+ and `"strict": true` ([zod.dev](https://zod.dev/)).
  - `z.codec(input, output, { decode, encode })` gives typed bidirectional transforms, e.g. ISO string ↔ `Date` ([codecs](https://zod.dev/codecs)). This suits Firestore Timestamp ↔ `Date`.

### Recommended pattern

1. In `packages/shared`, define each document schema with zod. Keep it SDK-agnostic, with no imports from `firebase`, RNFB or `firebase-admin`.
   - Represent stored timestamps structurally, e.g. `z.custom<{ toMillis(): number }>(v => typeof v?.toMillis === 'function')`, or as an app-level `Date` via a codec.
   - Do this because Timestamp classes differ across RNFB, the JS SDK and Admin.
2. Export `z.infer` types plus collection path helpers.
3. In the app, write `makeConverter(schema)` against RNFB types. `fromFirestore = s => schema.parse(s.data())`. Validating in `toFirestore` is optional, because `WithFieldValue` sentinels such as `serverTimestamp()` won't pass a strict schema.
4. In Functions, add a mirror converter for `firebase-admin`. That the Admin/`@google-cloud/firestore` `withConverter` has the same shape is **unverified** in this session.
5. Type callables in shared code: a request and response zod schema for each callable name. Wrap `httpsCallable` so it parses the response, because RNFB documents no generic parameters for `httpsCallable` ([RNFB Functions](https://rnfirebase.io/functions/usage)). Use the same schema in `onCall` to parse `request.data`.

**Alternatives:**

- Plain generics without runtime validation (`as` casts): this goes against strictness.
- Third-party typed wrappers: none verified here as widely adopted, so **unverified**.

---

## Sources

- **React Native Firebase:**
  - https://rnfirebase.io/
  - https://rnfirebase.io/migrating-to-v22
  - https://rnfirebase.io/migrating-to-v26
  - https://rnfirebase.io/migrating-to-v27
  - https://rnfirebase.io/firestore/usage
  - https://rnfirebase.io/auth/usage
  - https://rnfirebase.io/functions/usage
  - https://rnfirebase.io/storage/usage
  - https://rnfirebase.io/app-check/usage
  - https://rnfirebase.io/typescript
  - https://github.com/invertase/react-native-firebase/releases
  - https://raw.githubusercontent.com/invertase/react-native-firebase/main/packages/firestore/lib/types/firestore.ts
- **Firebase JS SDK:**
  - https://github.com/firebase/firebase-js-sdk/releases
  - https://github.com/firebase/firebase-js-sdk/blob/main/packages/auth/index.rn.ts
  - https://github.com/firebase/firebase-js-sdk/blob/main/packages/auth/package.json
  - https://github.com/firebase/firebase-js-sdk/issues/7947
  - https://firebase.google.com/support/release-notes/js
- **Firebase docs:**
  - https://firebase.google.com/docs/emulator-suite/install_and_configure
  - https://firebase.google.com/docs/emulator-suite/connect_and_prototype
  - https://firebase.google.com/docs/emulator-suite/connect_auth
  - https://firebase.google.com/docs/emulator-suite/connect_firestore
  - https://firebase.google.com/docs/emulator-suite/connect_functions
  - https://firebase.google.com/docs/emulator-suite/connect_storage
  - https://firebase.google.com/docs/emulator-suite/use_hosting
  - https://firebase.google.com/docs/cli#project_aliases
  - https://firebase.google.com/docs/functions/config-env
  - https://firebase.google.com/docs/firestore/manage-data/enable-offline
  - https://firebase.google.com/docs/auth/web/auth-state-persistence
  - https://firebase.google.com/docs/reference/js/firestore_.firestoredataconverter
- **Expo:**
  - https://docs.expo.dev/guides/using-firebase/
  - https://github.com/expo/fyi/blob/main/firebase-js-auth-setup.md
  - https://docs.expo.dev/guides/new-architecture/
  - https://docs.expo.dev/develop/development-builds/introduction/
  - https://docs.expo.dev/versions/latest/
  - https://docs.expo.dev/versions/latest/sdk/build-properties/
  - https://docs.expo.dev/versions/latest/sdk/constants/
  - https://docs.expo.dev/guides/customizing-metro/
  - https://docs.expo.dev/tutorial/eas/multiple-app-variants/
  - https://docs.expo.dev/build-reference/variants/
  - https://docs.expo.dev/eas/environment-variables/
  - https://docs.expo.dev/eas/environment-variables/faq/
  - https://expo.dev/changelog
- **zod:**
  - https://zod.dev/
  - https://zod.dev/codecs
- **npm registry** (`npm view <pkg> version`, run 2026-12-13): firebase, @react-native-firebase/app, expo, expo-build-properties, zod, firebase-tools, firebase-functions, firebase-admin, @react-native-async-storage/async-storage
