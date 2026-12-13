# Research: Crash reporting and structured logging for Expo + RNFB + Cloud Functions (as of 2026-12-13)

Question: what is the maintained, widely adopted way to get crash reporting and structured logging in an Expo SDK 58 app (RN 0.88, New Architecture mandatory, CNG, dev builds, EAS Build/Update) that uses React Native Firebase v27, ships iOS + Android only from a pnpm/Turborepo monorepo, and runs Cloud Functions (Node 24, bundled with tsdown, deployed by firebase-tools)? Covers Crashlytics vs Sentry for the app, logging conventions and error reporting in Cloud Functions, and an app-side logger convention. Analytics and push are out of scope.

## Answer / Recommendation

- **App crash reporting: pick Sentry (`@sentry/react-native`, 8.39.0).** The deciding reason is JS symbolication. Sentry gives readable Hermes JS stack traces for both EAS Build binaries (automatic upload) and **EAS Update / OTA bundles** (one command after `eas update`). Crashlytics cannot symbolicate JS at all. RNFB maintainers say "Firebase itself doesn't support deobfuscation of JS stacktraces" ([invertase/react-native-firebase#9038](https://github.com/invertase/react-native-firebase/issues/9038), closed 2026-06-11). In an Expo app most crashes are JS crashes, and with OTA updates the bundle running in the field changes without a new binary.
- **Cloud Functions: use `firebase-functions/logger`, and lean on Cloud Error Reporting. Don't add Sentry to Functions at first.** The logger already writes structured JSON with `severity`. It auto-attaches `logging.googleapis.com/trace` when a trace header is present ([src/logger/index.ts](https://github.com/firebase/firebase-functions/blob/master/src/logger/index.ts), firebase-functions 7.4.0). `logger.error(msg, err)` "will report errors to both Cloud Logging and Error Reporting" ([Firebase docs](https://firebase.google.com/docs/functions/reporting-errors)). Agents can read logs through the Firebase MCP server's `functions_get_logs` tool.
- **App logging: a thin `log` module** wrapping `console` in dev. In prod it writes `Sentry.logger.*` or breadcrumbs and routes `log.error(err)` to `Sentry.captureException`. Nothing else in the codebase imports Sentry directly.
- **Agent readability favours Sentry.** The hosted MCP server (`https://mcp.sentry.dev/mcp`, OAuth) and `sentry` CLI 4.8.0 (`sentry issue list`, JSON output, `sentry mcp` stdio) are both included on the free Developer plan. The REST API is not ([pricing](https://sentry.io/pricing/)). Firebase's MCP server has 8 `crashlytics_*` tools too, but the JS frames it would return are minified.
- **Caveats:**
  - The Sentry free tier is 5k errors/month, one user, 30-day retention. Team is $26-29/mo.
  - Crashlytics is free with no quota for mobile ([Firebase pricing](https://firebase.google.com/pricing)).
  - Sentry needs one org-level secret (`SENTRY_AUTH_TOKEN`) per EAS environment.
  - Crashlytics remains a reasonable *secondary* native-crash signal if you already ship RNFB, but running both doubles crash handlers. Pick one (see Open questions).

## 1. Crashlytics vs Sentry for the app

### Comparison

| Concern | `@react-native-firebase/crashlytics` 27.2.0 | `@sentry/react-native` 8.39.0 |
|---|---|---|
| Expo config plugin | Yes (`@react-native-firebase/crashlytics`). On Android it "covers only steps 2 and 3", and the NDK symbol block needs a custom plugin ([RNFB android-setup](https://rnfirebase.io/crashlytics/android-setup)) | Yes (`@sentry/react-native/expo` / `withSentry`), plus the Metro wrapper `getSentryExpoConfig` ([Sentry Expo](https://docs.sentry.io/platforms/react-native/manual-setup/expo/), updated 2026-12-11) |
| New Architecture | Required from RNFB v26 ([RNFB usage](https://rnfirebase.io/crashlytics/usage)). v27.0.0 (2026-10-19) supports the Expo 58 scene lifecycle | Supported. Releases 8.35-8.37 (Nov 2026) fix New Arch on RN 0.88/0.89 ([releases](https://github.com/getsentry/sentry-react-native/releases)) |
| JS stack traces (Hermes) | Recorded but **not symbolicated**. Firebase has no JS source-map support. Manual `metro-symbolicate` is the only route ([#9038](https://github.com/invertase/react-native-firebase/issues/9038)) | Symbolicated via Debug IDs; auto-upload for release builds. Hermes is supported ([source maps](https://docs.sentry.io/platforms/react-native/sourcemaps/)) |
| EAS Update / OTA bundles | No symbolication | `eas update ... && npx @sentry/expo-upload-sourcemaps dist`. "Uploaded source maps have no associated releases ... updates can apply to multiple releases" ([Sentry Expo source maps](https://docs.sentry.io/platforms/react-native/sourcemaps/uploading/expo/), 2026-09-14) |
| dSYM (iOS) | Run-script phase added by the RNFB plugin. Fixes in v26.2.0 and v27.1.0-27.1.1 for SPM-only Firebase 13 ([RNFB releases](https://github.com/invertase/react-native-firebase/releases)) | The Expo plugin adds an "Upload Debug Symbols to Sentry" phase (SPM fix in 8.32.0) |
| Android mapping (R8 is on by default since SDK 58) | Crashlytics Gradle plugin auto-uploads mapping files ([Firebase deobfuscation](https://firebase.google.com/docs/crashlytics/android/get-deobfuscated-reports)). NDK symbols are off by default | Sentry Android Gradle Plugin via the Expo plugin |
| Release health | Crash-free users in the console | Sessions are on by default; crash-free rate per release/dist ([releases](https://docs.sentry.io/platforms/react-native/configuration/releases/)) |
| OTA context | None | Expo Updates integration: update id/group tags, spans, emergency-launch alerts. The Expo dashboard shows Sentry issues per update group ([Expo guide](https://docs.expo.dev/guides/using-sentry/), 2026-12-08) |
| Structured logs | `crashlytics().log()` strings attached to the next crash | `Sentry.logger.{trace..fatal}` with `enableLogs` (SDK >= 7.0.0), 5 GB/month free ([logs](https://docs.sentry.io/platforms/react-native/logs/)) |
| Agent access | Firebase MCP (`npx -y firebase-tools@latest mcp`): `crashlytics_get_issue`, `crashlytics_list_events`, `crashlytics_batch_get_events`, `crashlytics_get_report`, `crashlytics_update_issue`, notes tools ([Firebase MCP](https://firebase.google.com/docs/ai-assistance/mcp-server)). BigQuery export (daily batch; streaming needs Blaze) ([BQ export](https://firebase.google.com/docs/crashlytics/bigquery-export)) | Hosted MCP `https://mcp.sentry.dev/mcp/{org}/{project}` (OAuth). Local `sentry mcp` stdio ([mcp.sentry.dev](https://mcp.sentry.dev/)). `sentry` CLI 4.8.0: `issue list`, `issue explain` (Seer), JSON output ([cli.sentry.dev](https://cli.sentry.dev/)) |
| Cost | No cost for mobile on Spark and Blaze ([Firebase pricing](https://firebase.google.com/pricing)) | Developer (free): 5k errors, 5M spans, 50 replays, 5 GB logs, 1 user, 30-day lookback; CLI + MCP yes, API no. Team $29/mo ($26 annual) ([pricing](https://sentry.io/pricing/)) |
| Environments | One Firebase project per `APP_VARIANT` separates data naturally | One Sentry project, `environment: APP_VARIANT`; EAS env vars per environment. Must set `SENTRY_AUTH_TOKEN` "for every environment your profiles use" |

### Crashlytics findings

- Install the config plugin. The Android plugin "covers only steps 2 and 3". The optional NDK `nativeSymbolUploadEnabled` block needs a custom config plugin, because `android/` "is regenerated by `npx expo prebuild --clean` and by EAS Build". Source: https://rnfirebase.io/crashlytics/android-setup
- `recordError(crashlytics, error, jsErrorName?)` records non-fatals with a JS stack trace. Unhandled promise rejections are recorded as non-fatals only when `__DEV__` is false. Collection is off in debug unless `crashlytics_debug_enabled` is set. Source: https://rnfirebase.io/crashlytics/usage
- With handler chaining on (the default), "in release mode you will see a second native crash in the Crashlytics console with no javascript stack trace". Source: same page.
- JS stacks are not deobfuscated: "Firebase itself doesn't support deobfuscation of JS stacktraces ... You can manually deobfuscate by keeping your own sourcemaps ... and using metro-symbolicate." Maintainer @mikehardy: "there is no technical ability to do this". Source: https://github.com/invertase/react-native-firebase/issues/9038 (opened 2026-06-04, closed 2026-06-11)
- RNFB v27 (2026-10-19) ships an SPM-only iOS Firebase 13, Android BoM 35, and minSdk 24, and removes `ios.disableSPM`. Latest is v27.2.0 (2026-11-25). Sources: https://github.com/invertase/react-native-firebase/releases and https://github.com/invertase/react-native-firebase/blob/main/docs/migrating-to-v27.mdx
- Firebase's own Crashlytics get-started docs list Apple, Android, Web, Flutter, Unity and NDK. React Native is not listed, so RN support is community-owned by Invertase. Source: https://firebase.google.com/docs/crashlytics/get-started

### Sentry findings

- Expo's official guide recommends `npx sentry@latest wizard reactNative` (wizard >= 4.6). On EAS, "Ensure that `SENTRY_AUTH_TOKEN` is set ... Sentry will automatically upload source maps". For updates: `eas update --branch <branch> && npx sentry-expo-upload-sourcemaps dist`. Source: https://docs.expo.dev/guides/using-sentry/ (modified 2026-12-08)
- Requires Expo SDK 50+. Wrap the root with `Sentry.wrap`. `getSentryExpoConfig` assigns Debug IDs. Store the token with `eas env:set --name SENTRY_AUTH_TOKEN --visibility sensitive`; `secret` visibility can't be pulled for local uploads. Source: https://docs.sentry.io/platforms/react-native/manual-setup/expo/
- From `@sentry/react-native` 8.9.0 the upload is the separate `@sentry/expo-upload-sourcemaps` package. Source: https://docs.sentry.io/platforms/react-native/sourcemaps/uploading/expo/
- Releases 8.31-8.39 (Oct-Dec 2026; 8.39.0 published 2026-12-10 per npm):
  - Expo Router 58 support (8.33.0).
  - Touch breadcrumbs restored on New Arch RN 0.88 (8.35.0).
  - Uncaught render errors captured as fatal on RN 0.78+ (8.37.0).
  - A Hermes sampler crash on New Arch fixed (8.38.0).
  - Sentry CLI v4 is opt-in via `SENTRY_CLI_V4=1` and becomes the default in the next major (8.39.0). v4 "sends usage and error telemetry" (opt out with `SENTRY_CLI_NO_TELEMETRY=1`).
  Source: https://github.com/getsentry/sentry-react-native/releases
- If you set a custom `release`/`dist`, "the automatic source maps upload script will no longer work", so keep the defaults. Source: https://docs.sentry.io/platforms/react-native/configuration/releases/

## 2. Logging in Cloud Functions

### firebase-functions/logger (firebase-functions 7.4.0 latest; 7.4.1-rc.0 next)

- Severity mapping: `debug`→DEBUG, `log`/`info`→INFO, `warn`→WARNING, `error`→ERROR. `write()` covers CRITICAL/ALERT/EMERGENCY. "Structured data can be attached to a log as the last argument." Source: https://firebase.google.com/docs/functions/writing-and-viewing-logs
- From the source code:
  - A trailing plain object is spread into the entry, so it lands in `jsonPayload`.
  - ERROR logs without an `Error` arg get a synthetic stack in `message`, which makes Error Reporting pick them up.
  - `write()` adds `logging.googleapis.com/trace = projects/$GCLOUD_PROJECT/traces/<id>` when `X-Cloud-Trace-Context` or `traceparent` was seen.
  - Entries go to stdout/stderr as single-line JSON.
  Sources: https://github.com/firebase/firebase-functions/blob/master/src/logger/index.ts and https://github.com/firebase/firebase-functions/blob/master/src/common/trace.ts
- Execution IDs: functions deployed with firebase-tools >= 13.33.0 get `labels.execution_id` per request, which matters because 2nd-gen functions run requests concurrently. Source: https://firebase.google.com/docs/functions/writing-and-viewing-logs
- `firebase-functions/logger/compat` maps `console.warn` to **ERROR**, not WARNING. Don't use compat. Use the logger directly. Source: same page.
- 7.4.1-rc.0: "Malformed requests to callable, task queue and auth blocking functions are no longer logged at error severity." Source: https://github.com/firebase/firebase-functions/releases
- Cloud Logging special JSON keys: `severity`, `message`, `logging.googleapis.com/trace|spanId|trace_sampled`, `logging.googleapis.com/labels`, `httpRequest`, `logging.googleapis.com/sourceLocation`. "Any remaining keys stay in `jsonPayload`", and this applies to Cloud Run functions. Source: https://docs.cloud.google.com/logging/docs/structured-logging

### Field convention (recommended)

Use a fixed `message` string, so logs are greppable and identical across occurrences, plus a flat context object:

- `event`: a stable dotted name (`order.payment_failed`).
- `uid`: if there is an authenticated caller.
- Domain ids: `orderId`, etc.
- `durationMs`.
- `appVersion` / `appVariant`: passed from the client for callables.

Put the `Error` as an argument to `logger.error`. Never log tokens or PII. Cloud Logging keys are case-sensitive in queries, so pick camelCase and enforce it with a typed wrapper. Query examples: `severity>=ERROR`, `jsonPayload.event="order.payment_failed"`, `labels.execution_id="..."`. Source: https://docs.cloud.google.com/logging/docs/view/logging-query-language

### Error Reporting

- "Uncaught exceptions produced by your function will appear in Error Reporting". `logger.error` reports "to both Cloud Logging and Error Reporting". Pass the `Error` as the second argument. Source: https://firebase.google.com/docs/functions/reporting-errors
- Error Reporting picks up entries whose `jsonPayload` `stack_trace`, `exception` or `message` holds a supported-language stack trace, or that carry `@type ...ReportedErrorEvent`. Source: https://docs.cloud.google.com/error-reporting/docs/formatting-error-messages
- Agent access: Firebase MCP `functions_get_logs` ("Retrieve and filter Cloud Functions log entries from Google Cloud Logging"), `firebase functions:log --only <fn>`, or `gcloud logging read`. Sources: https://firebase.google.com/docs/ai-assistance/mcp-server and https://firebase.google.com/docs/functions/writing-and-viewing-logs

### Sentry for Functions

- `@sentry/google-cloud-serverless` (latest 11.27.0 on npm, 2026-12-11) provides `wrapHttpFunction`, `wrapEventFunction` and `wrapCloudEventFunction`, plus `Sentry.logger` and source maps via `npx @sentry/wizard@latest -i sourcemaps`. Source: https://docs.sentry.io/platforms/javascript/guides/gcp-functions/ (updated 2026-11-20)
- **Verdict: not worth it initially.**
  - Error Reporting plus structured logs is free with no SDK.
  - It is reachable by agents through Firebase MCP.
  - The Sentry wrappers target raw GCF signatures, not `onCall`/`onDocumentWritten` from `firebase-functions/v2`. Wiring those is your own glue (inference; no Sentry doc covers firebase-functions v2 triggers).
  - Revisit if you want one inbox for app and backend errors, or distributed traces from the app into callables.

## 3. App-side logging convention

- A single `src/lib/log.ts` exporting `log.debug|info|warn|error(message, context?)` and `log.exception(err, context?)`.
  - **Dev** (`__DEV__`): forward to `console.*`. Metro symbolicates, and Sentry skips uploads in debug builds anyway ([Sentry source maps](https://docs.sentry.io/platforms/react-native/sourcemaps/)).
  - **Prod**: `debug` is dropped. `info`/`warn` go to `Sentry.logger.info|warn` (with `enableLogs: true`) or `Sentry.addBreadcrumb`. `error`/`exception` go to `Sentry.captureException` with context as tags/extra. Attribute values must be string, number or boolean ([Sentry logs](https://docs.sentry.io/platforms/react-native/logs/)).
  - Filter PII in `beforeSendLog`/`beforeSend`.
- `Sentry.init` lives in one module and reads DSN, `environment` (= `APP_VARIANT`) and `enabled` (false in dev) from `expo-constants`/env. Nothing account-specific is hardcoded; DSN and org/project come from env or app config.
- Enforce the boundary with lint: `no-console` everywhere except `log.ts`, and `no-restricted-imports` of `@sentry/react-native` outside `log.ts`/`sentry.ts`.
- If you keep Crashlytics instead, the same module maps to `crashlytics().log()` and `recordError()` ([RNFB usage](https://rnfirebase.io/crashlytics/usage)).

## Open questions / caveats

- **Running both Crashlytics and Sentry.** Both install global JS and native crash handlers. RNFB chains to the previous handler by default (`crashlytics_javascript_exception_handler_chaining_enabled`), but the interaction with Sentry wasn't verified in a primary source. The default is to not install `@react-native-firebase/crashlytics`.
- **Cloud Logging and Error Reporting pricing.** The observability pricing page could not be read by the fetcher. The commonly cited 50 GiB/project/month free ingestion and $0.50/GiB were **not verified** for this note. Firebase's pricing page only links out ([firebase.google.com/pricing](https://firebase.google.com/pricing)).
- **Stack traces from a tsdown bundle.** Readable stack traces in Error Reporting need source maps emitted by tsdown and Node source-map support (`--enable-source-maps` / `NODE_OPTIONS`) on the deployed runtime. Whether firebase-tools deploys honor that wasn't verified (inference).
- **Sentry plan limits.** On the free plan the REST API and third-party integrations, such as the Expo dashboard link, may need Team. CLI and MCP are on free ([pricing](https://sentry.io/pricing/)). Expo's dashboard integration needs Sentry owner/manager/admin.
- **Sentry CLI v4.** It becomes the default in the next `@sentry/react-native` major. It needs Node >= 22.15 (or `@sentry/cli-sqlite-wasm`), uploads in the foreground (longer Xcode builds) and sends telemetry.
- **Separate Sentry projects per environment** are an alternative to `environment` tags; the docs don't prescribe one. The recommendation is one project with `environment`, to keep quotas and the MCP scope simple.
- **Firebase MCP Crashlytics tools** are still evolving: firebase-tools has a `preview` tag `15.37.1-feat-crashlytics-mcp-phase2a.0`, and latest is 15.39.0.

## Sources

- https://docs.expo.dev/guides/using-sentry/ (2026-12-08)
- https://docs.expo.dev/guides/using-firebase/ (2026-11-02)
- https://docs.expo.dev/eas-update/debug/ (2026-12-04)
- https://docs.sentry.io/platforms/react-native/manual-setup/expo/ (2026-12-11)
- https://docs.sentry.io/platforms/react-native/sourcemaps/uploading/expo/ (2026-09-14)
- https://docs.sentry.io/platforms/react-native/sourcemaps/ (2026-06-30)
- https://docs.sentry.io/platforms/react-native/logs/ (2026-06-30)
- https://docs.sentry.io/platforms/react-native/configuration/releases/ (2026-07-31)
- https://docs.sentry.io/platforms/react-native/configuration/environments/ (2026-07-01)
- https://docs.sentry.io/platforms/javascript/guides/gcp-functions/ (2026-11-20)
- https://mcp.sentry.dev/
- https://cli.sentry.dev/
- https://sentry.io/pricing/
- https://github.com/getsentry/sentry-react-native/releases
- https://rnfirebase.io/crashlytics/usage
- https://rnfirebase.io/crashlytics/android-setup
- https://github.com/invertase/react-native-firebase/releases
- https://github.com/invertase/react-native-firebase/blob/main/docs/migrating-to-v27.mdx
- https://github.com/invertase/react-native-firebase/issues/9038
- https://firebase.google.com/docs/crashlytics/get-started
- https://firebase.google.com/docs/crashlytics/android/get-deobfuscated-reports
- https://firebase.google.com/docs/crashlytics/bigquery-export
- https://firebase.google.com/docs/ai-assistance/mcp-server
- https://firebase.google.com/docs/functions/writing-and-viewing-logs
- https://firebase.google.com/docs/functions/reporting-errors
- https://firebase.google.com/pricing
- https://github.com/firebase/firebase-functions/releases
- https://github.com/firebase/firebase-functions/blob/master/src/logger/index.ts
- https://github.com/firebase/firebase-functions/blob/master/src/common/trace.ts
- https://docs.cloud.google.com/logging/docs/structured-logging
- https://docs.cloud.google.com/logging/docs/view/logging-query-language
- https://docs.cloud.google.com/error-reporting/docs/formatting-error-messages
- npm dist-tags checked 2026-12-13: `@react-native-firebase/crashlytics` 27.2.0, `@sentry/react-native` 8.39.0, `@sentry/google-cloud-serverless` 11.27.0, `firebase-functions` 7.4.0 (next 7.4.1-rc.0), `firebase-tools` 15.39.0, `sentry` / `@sentry/cli` / `@sentry/mcp-server` 4.8.0, `expo` 58.1.3.
