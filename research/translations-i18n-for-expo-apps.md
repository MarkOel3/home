# Research: Translations (i18n) for Expo apps (as of 2026-12-13)

Ticket: MarkOel3/home#22 (parent map #1). Question: what is the maintained, widely adopted way to translate an Expo SDK 58 app (iOS + Android)? Compare i18next/react-i18next, Lingui and others, used with expo-localization. Cover type-safe keys, missing-key detection, plurals and formatting (Intl on Hermes), extraction workflow, React Compiler compatibility, how agents work with it, and whether Cloud Functions text should be translated.

Scope (user, 2026-12-13): translations go into the scaffold now. Push notifications are out of scope.

## TL;DR

- **Recommendation: i18next 27 + react-i18next 18 + i18next-cli, with expo-localization for the device locale.** Use keyed JSON catalogs in a shared workspace package, generated types (`i18next-cli types`), and the four i18next-cli CI checks (`status`, `lint`, `extract --ci`, `types --ci`). Polyfill `Intl.PluralRules`.
- **Why not Lingui (runner-up):** it's a good library, but it relies on a Babel macro that has to sit before the React Compiler plugin. Its source-string message IDs are also less agent-friendly than explicit keys. It has about 1/10 of i18next's adoption.
- **Hermes still lacks `Intl.PluralRules`**, so both libraries need a polyfill. Hermes does have `NumberFormat`, `DateTimeFormat` and `Collator`, with per-platform gaps.
- **Cloud Functions:** prefer returning codes and structured data that the app translates. Where the server has to produce human text (email, for example), run i18next in Node over the same shared catalogs, keyed by a `locale` field stored on the user doc.

## 1. Locale detection: expo-localization (no choice to make)

- `expo-localization` ~58.0.5 is the SDK 58 version. It supplies `getLocales()`, `getCalendars()` and the `useLocales()` / `useCalendars()` hooks. It pairs with "react-i18next, react-intl, lingui-js" rather than replacing them. Source: https://docs.expo.dev/versions/latest/sdk/localization/ ; npm `expo-localization@58.0.5`, modified 2026-12-10.
- Config plugin: `supportedLocales` (`ios` / `android` arrays) enables per-app language selection in OS settings. `supportsRTL` defaults to true in SDK 58+. Android does not restart the app on a language change, so re-read the locale on `AppState` foreground; iOS restarts the app. Source: https://docs.expo.dev/guides/localization/ (modified 2026-11-02).
- App-name and permission strings are localized via `ios.infoPlist.CFBundleAllowMixedLocalizations` and the `locales` JSON map in app config, written to InfoPlist.strings / Android resources at prebuild. Source: same guide.
- Expo's guide uses `i18n-js` as its minimal example. It lists Lingui ("mature ... first-class React support"), fbtee, React i18next ("stable, well-maintained") and Intlayer as options and doesn't pick one. Source: same guide.

## 2. Library comparison

Adoption is npm weekly downloads for 2026-12-06..12 (api.npmjs.org). Versions are npm latest as of 2026-12-13.

| | i18next + react-i18next | Lingui | react-intl (FormatJS) | i18n-js | Intlayer |
|---|---|---|---|---|---|
| Version | i18next 27.2.12 (2026-12-11), react-i18next 18.0.3 (2026-11-19), i18next-cli 1.98.0 | 6.13.0 (2026-12-11); v6.0 2026-04-22 | 12.2.3 | 4.5.4 | 9.11.0 |
| Weekly downloads | 40.8M / 29.9M | 3.2M | 5.7M | 1.0M | 0.15M |
| Message style | Explicit keys, JSON (ICU/MF2 optional) | Source strings in code via macros (or explicit IDs), PO/JSON catalogs | ICU messages, explicit IDs | Keys, JSON | Per-component dictionaries |
| Typed keys | Yes, generated (`i18next-cli types`) or `as const`; placeholders checked (`strictInterpolationChecks` default true) | Opt-in `Register` augmentation for message IDs | Partial | No | Yes |
| Missing-translation CI | `i18next-cli status` exits non-zero | CLI verifies all messages translated | Via formatjs CLI | No | Own extractor |
| Hardcoded-string lint | `i18next-cli lint` (JSX text/attrs, errors exit non-zero) | `eslint-plugin-lingui` `no-unlocalized-strings` (works as an Oxlint JS plugin) | `eslint-plugin-formatjs` | No | Own |
| Build step | None | Babel macro (must precede React Compiler), Metro transformer for .po | Optional | None | Compiler |
| Node/server use | First class (same core) | Macros need a build, or the experimental runtime macro (2026-10-16) | Yes (`@formatjs/intl`) | Yes | Yes |

Sources:
- i18next typed keys: https://www.i18next.com/overview/typescript
- Selector API: https://www.i18next.com/typescript/selector-api
- i18next CLI CI checks: https://www.i18next.com/cli/guides/ci-and-watch
- `status`: https://www.i18next.com/cli/commands/status
- `lint`: https://www.i18next.com/cli/commands/lint
- Lingui React Native: https://lingui.dev/tutorials/react-native
- Lingui typed IDs: https://lingui.dev/guides/typed-message-ids
- Lingui installation and React Compiler ordering: https://lingui.dev/installation
- eslint-plugin-lingui: https://github.com/lingui/eslint-plugin
- Lingui blog: https://lingui.dev/blog
- Expo guide: https://docs.expo.dev/guides/localization/

Dropped:
- **i18n-js**: no types, plurals or extraction tooling.
- **typesafe-i18n**: last published 2026-02, low adoption.
- **Intlayer**: young, low adoption.
- **fbtee**: niche.
- **react-intl**: viable, but less strict tooling for RN than i18next-cli, and no reason to prefer it.

## 3. Type-safe keys and missing-key detection (i18next)

- Compile time: `npx i18next-cli types` generates `resources.d.ts` + `i18next.d.ts` from the source-language JSON. "A typo or a missing value for a placeholder fails at compile time, and your editor completes the keys." Requires TS 5+ (peer range ^5 || ^6 || ^7) and `strict`. Source: https://www.i18next.com/overview/typescript
- Optional selector API (`enableSelector: true | 'optimize' | 'strict'`): `t($ => $.button.save)` gives go-to-definition on keys. Source: https://www.i18next.com/typescript/selector-api
- CI (each check exits non-zero), source https://www.i18next.com/cli/guides/ci-and-watch :
  - `i18next-cli status`: a missing translation in any language. Since 1.96.0 it also fails on an unknown locale, an unused namespace or an unparseable file. `status.checkIdentical: 'error'` fails on values left identical to the primary language. `--unused` fails on dead keys.
  - `i18next-cli lint`: user-facing JSX text or attributes not wrapped in `t()`/`<Trans>`, and placeholder mismatches. Set `lint.checkConcatenation: 'error'`.
  - `i18next-cli extract --ci`: catalogs out of date with the code.
  - `i18next-cli types --ci`: generated types out of date.
- Lint gap: `eslint-plugin-i18next` (6.1.5, `no-literal-string`) is ESLint-only. Prefer `i18next-cli lint`, which needs no ESLint and so fits the Oxlint decision from #5.

## 4. Plurals and formatting on Hermes

- Hermes implements `Intl.Collator`, `NumberFormat`, `DateTimeFormat`, `getCanonicalLocales` and the `toLocale*` methods on top of platform ICU/Foundation. It does not bundle ICU, so results can differ between iOS, Android and Android versions. Platform gaps: iOS NumberFormat has no compact notation and no `signDisplay`; Android lacks `dayPeriod` and `fractionalSecondDigits`. Source: https://github.com/facebook/hermes/blob/main/doc/IntlAPIs.md
- **`Intl.PluralRules` is not implemented.** The Hermes issue facebook/hermes#1462 "Intl.PluralRules support" was still open on 2026-12-13. i18next's RN page: "Hermes, the JavaScript engine of React Native and Expo, does not implement it". Install `intl-pluralrules` and import it before i18next. Without it, "only `_one` and `_other` resolve". Sources: https://www.i18next.com/react/react-native , https://www.i18next.com/translation-function/plurals
  - Caveat: `intl-pluralrules` (2.0.1) was last published 2023-07. The actively maintained alternative is `@formatjs/intl-pluralrules` 7.2.1 (2026-12-04), which Lingui recommends with `/polyfill-force` plus `@formatjs/intl-locale`. Source: https://lingui.dev/tutorials/react-native . The scaffold should pick `@formatjs/intl-pluralrules` and load only its shipped locales' data.
- `Intl.RelativeTimeFormat` is also missing (facebook/hermes#1539, open). Polyfill it only if an app needs it.
- i18next plurals: `key_one` / `key_other` (+ `_zero`, `_two`, `_few`, `_many` per CLDR), with `count`. `extract` writes the forms each language needs. Ordinals use `ordinal: true`. Source: https://www.i18next.com/translation-function/plurals
- Formatting: i18next's built-in `{{val, number}}` / datetime / currency use `Intl`. Since the hooks re-render on language change, prefer these formatters, or direct `Intl.*` with the active locale, over ad hoc formatting.

## 5. React Compiler compatibility

- **react-i18next**: `useTranslation` "renders [the component] again when the language changes", which is ordinary hook state and compatible with the compiler. A rules-of-hooks violation (conditional inner hooks before init) was fixed in v16.3.2 (react-i18next#1863, closed 2025-11). Using bundled resources means synchronous init, so nothing suspends (`useSuspense` defaults to true). Sources: https://www.i18next.com/react/latest/usetranslation-hook , https://www.i18next.com/react/react-native , https://github.com/i18next/react-i18next/issues/1863
- **Lingui**: v6 fixed i18n reference stability under the compiler (lingui/js-lingui#2343, closed 2026-12-10). The macro plugin must still come **before** the React Compiler Babel plugin, and SWC setups "may not work correctly". Expo owns the Babel config through `babel-preset-expo`, so this is an ordering constraint the scaffold would have to get right. Sources: https://lingui.dev/installation , https://github.com/lingui/js-lingui/issues/2343

## 6. Agents and workflow

- Explicit, descriptive keys (`settings.profile.title`) in one JSON file per language are easy for an agent to grep, rename (`i18next-cli rename-key`) and verify. The i18next docs have a "with your agent" section recommending descriptive keys and a pre-build `status` check. Source: https://www.i18next.com/with-your-agent/client-changes-texts
- Feedback loop: compile errors (typed keys and placeholders), plus `lint` / `status` / `extract --ci` / `types --ci` in `pnpm check` and CI. The agent cannot ship a hardcoded string, a missing translation or a stale catalog. That fits the "turn corrections into checks" principle from #2.
- The agent adds keys to the source language. It fills the other languages itself or leaves them for the human; `status` then fails until they're present, and `checkIdentical: 'error'` stops untranslated copy-paste.
- Note: i18next docs and the i18next-cli README promote Locize (the maintainers' paid TMS). It isn't needed: files in the repo are the source of truth.

## 7. Cloud Functions-generated text

- Push notifications are out of scope. For the rest:
  1. **Default: don't translate on the server.** Functions and Firestore return stable codes and structured data (`{ code: 'order.shipped', params: {...} }`, `HttpsError` details). The app maps them to typed keys. One catalog, one place to check.
  2. **When the server must render text** (email, documents shared outside the app): store the user's `locale` (from `getLocales()[0].languageTag`, normalised to a supported language) on the user doc. Use i18next in Node (same core, no React) with `getFixedT(locale)` over the same shared catalog package, or a server namespace in it. The `status` and `types` checks cover it too. The Node 24 runtime ships full ICU, so no polyfill is needed there.
- Lingui on the server would need its macro build or the experimental runtime macro (blog, 2026-10-16), which is another point for i18next.

## 8. Proposed scaffold shape

- `packages/i18n`: `locales/{lng}/{ns}.json`, `i18next.config.ts`, generated `i18next.d.ts`, and a typed `createI18n(lng)` used by the app and by Functions.
- App: `import '@formatjs/intl-pluralrules/polyfill-force'` (plus locale data) before i18next init. Bundled resources give synchronous init. `lng` comes from expo-localization and is refreshed on `AppState` active (Android). `expo-localization` plugin with `supportedLocales`. Two starter languages (en + one more) so plurals and the checks are exercised from day one.
- CI and `pnpm check`: `i18next-cli types --ci && i18next-cli extract --ci && i18next-cli lint && i18next-cli status`.

## Open points and caveats

- Check `Intl.PluralRules` on the actual SDK 58 Hermes (V1) build at scaffold time. If Hermes ships it later, drop the polyfill.
- `i18next-cli lint` only checks JSX text and attributes. Strings in non-JSX code (`Alert.alert('...')`) aren't caught, so cover them by convention and review.
- In-app language switching (as opposed to the OS per-app language setting) is per-app work. Lingui's docs advise against runtime switching on mobile.
- i18next-cli has a fast release cadence (1.98.0). Pin it exactly, as with other tooling.
