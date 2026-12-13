# Strict TypeScript + lint + format for an Expo/React Native + Firebase Cloud Functions monorepo

- **Date:** 2026-12-13
- **Scope:** the skill that scaffolds Expo (iOS + Android only, no web) + Firebase Cloud Functions (Node) monorepos. An AI agent owns the code long-term and a human reviews it.
- **Method:** primary sources only: official docs, repos, changelogs, and the authors' own writing. Adoption numbers come from the GitHub API (`gh api repos/...`, `gh release list`) and the npm registry/downloads API. They were collected on 2026-12-13, and npm weekly downloads cover 2026-12-06 to 2026-12-12. Each claim carries a link. Where something is uncertain or inferred, the text says so.

## Question

What is the maintained, widely adopted state of the art for strict TS + lint + format in an Expo/React Native + Node (Cloud Functions) monorepo? Compare oxlint (including cloudflare/oxlint-config and type-aware linting via tsgolint/tsrs), typescript-eslint `strict-type-checked`, and Biome, plus Prettier vs oxfmt vs Biome's formatter. Cover the strictest useful tsconfig flags, React/RN/hooks rule coverage, speed, and adoption.

## TL;DR recommendation for our stack

1. **TypeScript 7.0.2 (stable, 2026-07-08) for `tsc --noEmit`.** Use one shared strict base: Matt Pocock's cheat-sheet flags plus `exactOptionalPropertyTypes`, `noPropertyAccessFromIndexSignature`, `erasableSyntaxOnly`, `noFallthroughCasesInSwitch`, `noImplicitReturns`, `noUnusedLocals` and `noUnusedParameters`. The app extends `expo/tsconfig.base` and the base. Functions extend the base with `module: NodeNext`. Expo's base sets nothing that conflicts with these flags (see below).
2. **Lint: Oxlint 1.97 + `@cloudflare/oxlint-config` 0.3.0, with type-aware linting on.** That preset is `@nkzw/oxlint-config` 4.2.1 plus Cloudflare's type-safety and promise rules. All rules are errors, and unused disable directives are also errors. It turns on Oxlint's native React plugin, which now includes the React Compiler rule set. Its type-aware backend is **`tsrs`** (Rust port of TS 7.1, currently `7.1.0-rc.4`). `oxlint-tsgolint` (stable since 2026-07-22) is the conservative fallback.
3. **Format: oxfmt 0.82.** It is Prettier-compatible: it passes 100% of Prettier's JS/TS conformance tests and is about 79-95x faster on real repos. It has built-in import sorting and `package.json` sorting. **Caveat:** it is still 0.x, announced as "beta". Prettier 3.10.2 is the safe fallback, and the switch is one command each way (`oxfmt --migrate prettier`).
4. **Add a few gap-fillers through Oxlint JS plugins:** `eslint-plugin-expo` (env-var rules) and, optionally, selected `eslint-plugin-react-native` rules. JS plugins are alpha and their compatibility with these two plugins is **unverified**.
5. **Keep a separate `tsc --noEmit` per package as the source of truth.** Oxlint's `--type-check` only checks files Oxlint lints. tsrs is also pre-stable, so a conformance bug in it must not be able to hide a type error.

**Caveats.** The recommended stack is young:
- `@cloudflare/oxlint-config` is 0.x with 487 stars.
- tsrs was created in Oct 2026 and is an RC.
- oxfmt is 0.x.
- Oxlint JS plugins are alpha.

Its momentum is real, though. Weekly npm downloads are about 60M for oxlint, 37M for oxfmt, 25M for oxlint-tsgolint and 16M for tsrs. Cloudflare owns VoidZero, the Oxc maintainers. The conservative alternative is **ESLint 9 + typescript-eslint `strict-type-checked` + `eslint-config-expo` + Prettier**. It is the most mature option and has the biggest ecosystem, but it is about 50-100x slower. typescript-eslint officially supports only TS `<6.1`, with TS 7.1 behind an `EXPERIMENTAL_backend` flag. `eslint-config-expo` caps ESLint at `<10`. **Biome is not recommended:** its type-aware rules and React Compiler rule are all still nursery (experimental), and it uses its own type inference rather than the TypeScript checker.

## 1. tsconfig strictness

### Flags

| Flag | In `strict`? | Matt Pocock cheat sheet / `@total-typescript/tsconfig` | Recommend | Notes |
|---|---|---|---|---|
| `strict` | — | yes | **on** | Default is `true` in TS 7.0 ([TS 7.0 announcement](https://devblogs.microsoft.com/typescript/announcing-typescript-7-0/)). Expo templates set it explicitly ([template tsconfig](https://github.com/expo/expo/blob/main/templates/expo-template-default/tsconfig.json)). |
| `noUncheckedIndexedAccess` | no | yes ("should *really* be included in `strict`") | **on** | [cheat sheet](https://www.totaltypescript.com/tsconfig-cheat-sheet) |
| `noImplicitOverride` | no | yes (added 2024-04-23) | **on** | Mostly irrelevant to function components, but free. |
| `verbatimModuleSyntax` | no | yes ("forces you to use `import type`") | **on** | Pairs with the oxlint `typescript/consistent-type-imports` rule that Cloudflare enables. **Gotcha:** in a CommonJS-emitting package (Functions without `"type": "module"`), ESM `import` syntax is an error. Make `functions/` ESM (`"type": "module"`, `module: NodeNext`). See [tsconfig reference](https://www.typescriptlang.org/tsconfig/#verbatimModuleSyntax). |
| `isolatedModules` | no | yes | **on** | Implied by `verbatimModuleSyntax`. Babel/Metro transpile per file anyway. |
| `moduleDetection: "force"` | no | yes | **on** | Expo base already sets it. |
| `exactOptionalPropertyTypes` | no | **not mentioned** | **on (with caveat)** | Makes `prop?: T` stop accepting an explicit `undefined` ([tsconfig reference](https://www.typescriptlang.org/tsconfig/#exactOptionalPropertyTypes)). Strongest correctness payoff for Firestore document shapes (absent field vs `undefined`). **Uncertainty:** friction with some third-party RN component prop types is likely. `skipLibCheck` does not exempt your *call sites*. Measure on the scaffold before committing. |
| `noPropertyAccessFromIndexSignature` | no | not mentioned | **on** | Signals intent: `obj.key` only for declared keys ([tsconfig reference](https://www.typescriptlang.org/tsconfig/#noPropertyAccessFromIndexSignature)). If `typescript/dot-notation` is enabled, set `allowIndexSignaturePropertyAccess: false` so the two don't fight. That option name comes from typescript-eslint and is assumed to carry over to oxlint, which says its rules "support the same options as their typescript-eslint equivalents" ([type-aware docs](https://oxc.rs/docs/guide/usage/linter/type-aware.html)). |
| `erasableSyntaxOnly` | no | not in the cheat sheet (only teased in a separate article) | **on** | Bans enums, namespaces and parameter properties. Keeps code runnable under Node type-stripping and reduces "clever" TS that agents copy. Not required by Babel/Metro. Inference: no conflict with Expo, because it only affects your own sources. |
| `noFallthroughCasesInSwitch`, `noImplicitReturns` | no | no | **on** | Firebase's own Functions template already sets `noImplicitReturns` ([firebase-tools template](https://github.com/firebase/firebase-tools/blob/main/templates/init/functions/typescript/tsconfig.json)). |
| `noUnusedLocals`, `noUnusedParameters` | no | no | **on** | nkzw's preset deliberately prefers TS's `noUnusedLocals` over the slower `no-unused-vars` lint ([nkzw README](https://github.com/nkzw-tech/oxlint-config)). |
| `noUncheckedSideEffectImports` | no | no | default **on** in TS 7 | [TS 7.0 announcement](https://devblogs.microsoft.com/typescript/announcing-typescript-7-0/) |
| `allowUnreachableCode: false`, `allowUnusedLabels: false` | no | no | **on** | Cheap. |
| `skipLibCheck` | — | yes | **on** | Expo base and cheat sheet both set it. |

### `expo/tsconfig.base` compatibility

The current Expo base (main, SDK 59 cycle) sets ([source](https://github.com/expo/expo/blob/main/packages/expo/tsconfig.base.json)):
- `allowJs`, `esModuleInterop`, `jsx: react-jsx`
- `lib: ["DOM","ESNext"]`, `target: ESNext`
- `module: preserve`, `moduleResolution: bundler`, `customConditions: ["react-native"]`, `moduleDetection: force`
- `noEmit`, `resolveJsonModule`, `skipLibCheck`

It sets **no strictness flags and nothing that conflicts with the flags above**, so all of them can be layered on top. `module: preserve` + `noEmit` is exactly Pocock's "not transpiling with TypeScript" branch ([cheat sheet](https://www.totaltypescript.com/tsconfig-cheat-sheet)).

Two TS 7 gotchas:
- **`baseUrl` is a hard error in TS 7** ([TS 7.0 announcement](https://devblogs.microsoft.com/typescript/announcing-typescript-7-0/)), yet the Expo TypeScript guide still shows `"baseUrl": "."` in its path-alias example ([docs source](https://github.com/expo/expo/blob/main/docs/pages/guides/typescript.mdx)). The default template uses `paths` **without** `baseUrl`, which is what to copy.
- **TS 7 defaults `types` to `[]`** ([announcement](https://devblogs.microsoft.com/typescript/announcing-typescript-7-0/)). The Expo template already sets `"types": ["expo/types"]`. Functions need `"types": ["node"]` explicitly.

Expo still pins `typescript: ~6.0.3` in the default template ([template package.json](https://github.com/expo/expo/blob/main/templates/expo-template-default/package.json)). Expo tooling has added TS 7.1 support for transpiling TS modules (`@expo/require-utils` changelog: "Support TypeScript 7.1 for transpiling TS modules", [changelog](https://github.com/expo/expo/blob/main/packages/@expo/require-utils/CHANGELOG.md)). **Uncertainty:** I found no Expo statement that the SDK officially supports TS 7 for type-checking. In practice `tsc` is only a type-checker here, because Metro/Babel do the transpiling.

`lib` includes `DOM` in the Expo base. For a no-web app you could override it to `["ESNext"]`, but RN's globals (fetch, FormData...) come partly from DOM-ish typings. **Open question:** verify that `@types/react-native`/RN's bundled types cover them before dropping `DOM`.

### `@total-typescript/tsconfig`

Matt Pocock's package (v1.0.4, last published 2024-05-14, 1.2k stars, ~110k weekly downloads) bakes in `strict`, `noUncheckedIndexedAccess`, `noImplicitOverride`, `verbatimModuleSyntax`, `isolatedModules`, `moduleDetection: force`, `target: es2022` and either `module: preserve` + `noEmit` (bundler) or `module: NodeNext` (tsc) ([repo](https://github.com/total-typescript/tsconfig)). It is good, but it has seen no release since 2024 and lacks the extra flags above. **Recommendation:** don't depend on it. Inline the same flags in a repo-owned `tsconfig.base.json`, so the agent can read every flag in one file.

### TS 7 / tsgo / tsrs status

- **TypeScript 7.0** (Go native port, "tsgo") shipped on **2026-07-08** as `typescript@7.0.2`. `npm i -D typescript` now gives the native `tsc` ([announcement](https://devblogs.microsoft.com/typescript/announcing-typescript-7-0/)). The staging repo `microsoft/typescript-go` is now archived ([GitHub](https://github.com/microsoft/typescript-go)).
  - **7.0 ships no API.** Tools needing the old API use `@typescript/typescript6` aliases.
  - TS 7.1 Beta (2026-10-20) adds a new API (`typescript/sync`, `typescript/async`, …) ([7.1 beta post](https://devblogs.microsoft.com/typescript/announcing-typescript-7-1-beta/)).
  - **TS 7.1.1 RC** was released on 2026-12-04 ([GitHub releases](https://github.com/microsoft/TypeScript/releases)).
- **tsrs** is a Rust port of the TS 7 checker. It was announced by Cloudflare and VoidZero on 2026-10-20, built by Max Schwenk (Owner.com), and is incubated in Oxc. "We are ***not*** forking TypeScript." The post calls it experimental ([Cloudflare blog](https://blog.cloudflare.com/typescript-rust-port/)). It aims for "100% conformance" against TS 7.1; current version 7.1.0-rc.4, 2026-12-12 ([tsrs README](https://github.com/oxc-project/tsrs)). **Recommendation:** use tsrs only as the lint backend. Keep `typescript` (tsc 7.0.2) as the authoritative type-checker until tsrs is stable.

## 2. Linters comparison

| | **Oxlint + @cloudflare/oxlint-config** | **ESLint + typescript-eslint strict-type-checked (+ eslint-config-expo)** | **Biome lint** |
|---|---|---|---|
| Version / date | oxlint 1.97.0 (2026-12-07); preset 0.3.0 (2026-12-12) | eslint 10.17.0 (2026-12-11); typescript-eslint 8.75.0 (2026-12-07); eslint-config-expo 58.0.4 (2026-09-29) | @biomejs/biome 2.6.11 (2026-12-12) |
| Type-aware engine | Real TS checker via tsgolint (TS 7.0 Go) or tsrs (TS 7.1 Rust). 60/62 of typescript-eslint's type-aware rules ([docs](https://oxc.rs/docs/guide/usage/linter/type-aware.html)). Stable since 2026-07-22 ([blog](https://oxc.rs/blog/2026-07-22-type-aware-linting-stable)). | Real TS checker (TS 6 API). Officially supports TS `>=4.8.4 <6.1.0` ([docs](https://typescript-eslint.io/users/dependency-versions/)). TS 7.1 via `projectService.EXPERIMENTAL_backend` since 8.73.0 ([release](https://github.com/typescript-eslint/typescript-eslint/releases/tag/v8.73.0)). Open issues include a tsrs backend request (#13169) and tsgo backend crashes (#13303) ([issues](https://github.com/typescript-eslint/typescript-eslint/issues?q=is%3Aissue+typescript+7+tsgo)). | Biome's own type inference, not tsc. Rules like `noFloatingPromises` and `noMisusedPromises` are **nursery** ("experimental and the behavior can change at any time") ([rule page](https://biomejs.dev/linter/rules/no-floating-promises/), [domains](https://biomejs.dev/linter/domains/)). |
| Strict preset | Cloudflare preset: every enabled rule is an error, category defaults off. Turns on `no-floating-promises`, `no-misused-promises`, all `no-unsafe-*`, `no-unsafe-type-assertion`, `no-non-null-assertion`, `switch-exhaustiveness-check`, `consistent-type-imports`, `only-throw-error`, `unbound-method`, `eqeqeq`, and bans `@ts-ignore` ([README](https://github.com/cloudflare/oxlint-config), [index.js](https://github.com/cloudflare/oxlint-config/blob/main/index.js)). nkzw base adds `reportUnusedDisableDirectives: 'error'`, `typeAware` and `typeCheck` ([nkzw index.js](https://github.com/nkzw-tech/oxlint-config/blob/main/index.js)). | `strict-type-checked` = recommended + recommended-type-checked + strict + more. **Not semver-stable**: rules can change outside majors ([configs](https://typescript-eslint.io/users/configs/)). `eslint-config-expo` itself is lax: mostly `warn`, no type-aware rules ([source](https://github.com/expo/expo/blob/main/packages/eslint-config-expo/flat/utils/typescript.js)). | `recommended` plus domains auto-enabled from package.json ([linter docs](https://biomejs.dev/linter/)). No curated "strict" preset found. |
| React / hooks / Compiler | Native `react` plugin, including `rules-of-hooks`, `exhaustive-deps` and 22 React Compiler-powered rules (since 2026-08-18) ([blog](https://oxc.rs/blog/2026-08-18-react-compiler-support)). | `eslint-plugin-react-hooks` 7.x, whose `recommended` includes the compiler rules ([react.dev](https://react.dev/reference/eslint-plugin-react-hooks)). `eslint-plugin-react`. | `useExhaustiveDependencies` and `useHookAtTopLevel` (recommended); `useReactCompiler` is **nursery** ([domains](https://biomejs.dev/linter/domains/)). |
| RN / Expo specific | None native. Use JS plugins (alpha), ESLint v9 plugin API ([docs](https://oxc.rs/docs/guide/usage/linter/js-plugins.html)). | `eslint-plugin-expo` (in eslint-config-expo); `eslint-plugin-react-native` (in `@react-native/eslint-config`). | None found. |
| Plugin story | JS plugins (alpha); no type-aware JS-plugin rules yet ([docs](https://oxc.rs/docs/guide/usage/linter/js-plugins.html)). | Full ecosystem. | GritQL plugins; JS plugins "developer preview" in v2.6 ([blog index](https://biomejs.dev/blog/)). |
| Gotchas | Type-aware linting in monorepos needs dependent packages' `.d.ts` built first. Legacy tsconfig options (e.g. `baseUrl`) are unsupported ([docs](https://oxc.rs/docs/guide/usage/linter/type-aware.html)). Preset needs Node 22.18+ or 24+ to load `oxlint.config.ts` ([README](https://github.com/cloudflare/oxlint-config)). | `eslint-config-expo@59` peer `eslint >=8.10 <10` ([package.json](https://github.com/expo/expo/blob/main/packages/eslint-config-expo/package.json)), so you are stuck on ESLint 9 while ESLint 10.17 is current. `@react-native/eslint-config` peer `eslint ^8 \|\| ^9` ([package.json](https://github.com/facebook/react-native/blob/main/packages/eslint-config-react-native/package.json)). | Type-aware rules require a whole-project scan ([linter docs](https://biomejs.dev/linter/)). |

### cloudflare/oxlint-config details (user-flagged candidate)

- A thin layer over `@nkzw/oxlint-config` 4.2.1 (Christoph Nakazawa). It adds type-safety, promise-handling and type-only-import rules ([README](https://github.com/cloudflare/oxlint-config)).
- nkzw's philosophy matches agent-owned code: "**Error, Never Warn**: Warnings are noise and get ignored". Slow rules are avoided, and subjective style rules are disabled ([nkzw README](https://github.com/nkzw-tech/oxlint-config)).
- The preset reports TS compiler errors alongside lint (`options.typeCheck`). `typeCheck: false` keeps a separate tsc CI step while still running type-aware rules ([README](https://github.com/cloudflare/oxlint-config)).
- It ships an agent skill, `skills/migrate-oxlint-config/SKILL.md`, in the npm package. The skill enables rules one commit at a time ([README](https://github.com/cloudflare/oxlint-config)).
- The React note is relevant to RN: set `typescript/no-misused-promises` `checksVoidReturn: { attributes: false }` in a JSX override for async `onPress` handlers ([README](https://github.com/cloudflare/oxlint-config)).
- It sets `env` to browser + node globals (inherited from nkzw). RN's `__DEV__` global is **not** included. That matters only if type-check is off, because `no-undef` is off for TS files in nkzw. Inference from [nkzw index.js](https://github.com/nkzw-tech/oxlint-config/blob/main/index.js).
- Maturity: v0.3.0, 487 stars, ~633k weekly downloads. The underlying nkzw preset has ~754k weekly downloads.

## 3. Formatter comparison

| | **oxfmt** | **Prettier** | **Biome format** |
|---|---|---|---|
| Version / date | 0.82.0 (2026-12-07) | 3.10.2 (2026-12-03) | 2.6.11 (2026-12-12) |
| Status | Beta since 2026-02-24 ([blog](https://oxc.rs/blog/2026-02-24-oxfmt-beta)); still 0.x | Stable, the reference | Stable |
| Prettier compatibility | "passes 100% of Prettier's JavaScript and TypeScript conformance tests" ([beta blog](https://oxc.rs/blog/2026-02-24-oxfmt-beta)). Default `printWidth` is 100 vs Prettier's 80; no Prettier plugins; no `experimentalTernaries` ([unsupported features](https://oxc.rs/docs/guide/usage/formatter/unsupported-features.html)) | — | "matches Prettier's output in about 97% of cases" ([docs](https://biomejs.dev/formatter/)) |
| Speed (vendor benchmark, 2026-12-09) | React repo (outline, 2,686 files): **293 ms** vs Prettier 23.09 s (78.7x). vscode monorepo: 3.47 s vs 328.9 s (94.7x). Pre-commit (5 files): 29 ms vs 268 ms ([bench-formatter](https://github.com/oxc-project/bench-formatter)) | baseline | Oxc claims oxfmt is "approximately ... 2x faster than Biome" ([docs](https://oxc.rs/docs/guide/usage/formatter.html)); vendor claim |
| Built-ins | Import sorting, Tailwind class sorting, `package.json` sorting (on by default), embedded CSS-in-JS; JSON/YAML/TOML/MD/etc. ([docs](https://oxc.rs/docs/guide/usage/formatter.html)) | via plugins | import sorting via assist |
| Migration | `oxfmt --migrate prettier` / `--migrate biome` | — | `biome migrate prettier` |

**Pick oxfmt.** It belongs to the same toolchain and maintainer as Oxlint, needs one config, and is fast enough for "format after every agent edit". Its output is Prettier's, so reverting is cheap. Caveats: it is 0.x, so pin the exact version, and `printWidth` defaults to 100.

## 4. React / React Native / hooks coverage matrix

| Concern | Oxlint (native) | ESLint ecosystem | Biome |
|---|---|---|---|
| `rules-of-hooks` | yes (`react/rules-of-hooks`) | yes (react-hooks 7.1.1) | yes (`useHookAtTopLevel`) |
| `exhaustive-deps` | yes (`react/exhaustive-deps`) | yes | yes (`useExhaustiveDependencies`) |
| React Compiler rules (purity, refs, immutability, set-state-in-effect, set-state-in-render, static-components, preserve-manual-memoization, incompatible-library, use-memo, error-boundaries, globals, unsupported-syntax…) | **yes**, 22 rules in categories aligned to the upstream presets; `config` and `gating` not implemented ([blog](https://oxc.rs/blog/2026-08-18-react-compiler-support)) | yes, in `eslint-plugin-react-hooks` `recommended` ([react.dev](https://react.dev/reference/eslint-plugin-react-hooks)) | one nursery rule, `useReactCompiler` |
| eslint-plugin-react core (jsx-key, no-children-prop, no-unstable-nested-components, …) | mostly native ([rule list](https://github.com/oxc-project/website/tree/main/src/docs/guide/usage/linter/rules/react)) | yes (7.37.5, last release 2025-04-03) | partial |
| RN-specific (no-unused-styles, no-raw-text, no-inline-styles, split-platform-components) | no native rules; possible via JS plugin (**unverified**) | `eslint-plugin-react-native` 5.0.0, last release 2024-12-30. README: "development activity is low" ([repo](https://github.com/Intellicode/eslint-plugin-react-native)) | none |
| Expo-specific (`expo/no-dynamic-env-var`, `expo/no-env-var-destructuring`, `expo/use-dom-exports`) | no native rules; possible via JS plugin `eslint-plugin-expo` (**unverified**) | yes, in `eslint-config-expo` ([source](https://github.com/expo/expo/blob/main/packages/eslint-config-expo/flat/utils/expo.js)) | none |
| Promise safety in handlers (`no-floating-promises`, `no-misused-promises`) | yes (type-aware) | yes (type-aware) | nursery |

Expo's own config gives only `react` recommended + `react-hooks` recommended + 3 expo rules + a lax TS set, mostly `warn` ([eslint-config-expo source](https://github.com/expo/expo/tree/main/packages/eslint-config-expo/flat)). The Oxlint + Cloudflare setup is a strict superset for TS/React, except for the 3 Expo rules.

## 5. Speed

All numbers are vendor benchmarks.
- **Oxlint vs ESLint:** "50x - 100x faster than ESLint depending on the number of CPU cores"; "~2x faster than Biome". On VS Code: oxlint 0.50 s vs ESLint 31.0 s on an M2 Max ([bench-linter](https://github.com/oxc-project/bench-linter)).
- **Type-aware tsgolint vs typescript-eslint:** 12-18x on vscode, TypeScript, typeorm and vue ([tsgolint README](https://github.com/oxc-project/tsgolint)).
- **tsrs backend:** "up to 5× the speed of tsgolint", "up to 98× faster" than typescript-eslint, and lint + typecheck together "up to 122× faster" than typescript-eslint + tsc ([oxc blog 2026-11-17](https://oxc.rs/blog/2026-11-17-faster-type-aware-linting-with-tsrs)).
- **TS 7 vs 6:** typically 8-12x faster builds ([TS 7.0 announcement](https://devblogs.microsoft.com/typescript/announcing-typescript-7-0/)). 7.1 beta is 13-47% faster than 7.0 on the sample repos ([7.1 beta post](https://devblogs.microsoft.com/typescript/announcing-typescript-7-1-beta/)).
- **Formatter:** see section 3.

Why it matters here: the agent runs lint + typecheck after every edit. Sub-second runs make the rules usable as a tight feedback loop instead of a CI afterthought.

## 6. Adoption / maintenance

Collected on 2026-12-13. Downloads are npm last-week (2026-12-06 to 2026-12-12).

| Package | Latest (date) | npm weekly | GitHub repo (stars, last push) |
|---|---|---|---|
| oxlint | 1.97.0 (2026-12-07) | 60.4M | oxc-project/oxc (23.9k, 2026-12-13) |
| oxfmt | 0.82.0 (2026-12-07) | 37.4M | (same monorepo) |
| oxlint-tsgolint | 7.0.2009 (2026-11-26) | 25.3M | oxc-project/tsgolint (1.5k, 2026-12-12) |
| tsrs | 7.1.0-rc.4 (2026-12-12) | 15.7M | oxc-project/tsrs (3.7k, created 2026-10-01) |
| @cloudflare/oxlint-config | 0.3.0 (2026-12-12) | 0.63M | cloudflare/oxlint-config (487, 2026-12-12) |
| @nkzw/oxlint-config | 4.2.1 (dependency of above) | 0.75M | nkzw-tech/oxlint-config (283, 2026-12-12) |
| eslint | 10.17.0 (2026-12-11) | 224.8M | eslint/eslint (27.7k) |
| typescript-eslint | 8.75.0 (2026-12-07) | 127.7M (`@typescript-eslint/eslint-plugin` 188.3M) | typescript-eslint/typescript-eslint (16.5k) |
| @biomejs/biome | 2.6.11 (2026-12-12) | 32.3M | biomejs/biome (26.4k) |
| prettier | 3.10.2 (2026-12-03) | 207.4M | prettier/prettier (52.8k) |
| eslint-config-expo | 58.0.4 (2026-09-29; 59.0.0 on main) | 4.1M | expo/expo (54.1k) |
| eslint-plugin-react-hooks | 7.1.1 (2026-04-17) | 124.5M | facebook/react |
| eslint-plugin-react | 7.37.5 (2025-04-03) | 82.8M | jsx-eslint/eslint-plugin-react (9.3k) |
| eslint-plugin-react-native | 5.0.0 (2024-12-30) | 3.0M | Intellicode/eslint-plugin-react-native (763, last push 2024-12-30; low activity per README) |
| @react-native/eslint-config | 0.89.0 (2026-12-09) | 1.3M | facebook/react-native |
| @total-typescript/tsconfig | 1.0.4 (2024-05-14) | 0.11M | total-typescript/tsconfig (1.2k, last push 2026-05-21) |
| typescript | 7.0.2 (2026-07-08); 7.1.1 RC 2026-12-04 | 485.4M | microsoft/TypeScript (112k) |

Sources: `gh api repos/<owner>/<repo>`, `gh release list`, `https://registry.npmjs.org/<pkg>`, `https://api.npmjs.org/downloads/point/last-week/<pkg>`.

Maintenance signals:
- Oxc ships weekly. Its docs say "VoidZero is now part of Cloudflare, and the same team continues to maintain Oxc" ([oxfmt docs](https://oxc.rs/docs/guide/usage/formatter.html)).
- typescript-eslint ships weekly on Mondays.
- Biome ships patches about every 1-2 weeks.

## 7. Dex Horthy "No AI Slop" manifesto: relevance

The manifesto was written by the AIE Code Summit 2026 speakers and attendees. Dex Horthy and Lauren Tan are signatories and Lauren Tan is a credited contributor ([gist](https://gist.github.com/dexhorthy/4cc96f01be5b1208519e75dad250a948)). Clauses that bear directly on this choice:

- **#21:** "When a mistake shows up twice, we scale ourselves and our team by improving the system and its guardrails. **Anything a linter, type checker, or automated check can catch, we let it catch.**" This is the mandate for maximal strictness. It also argues for errors-only presets (nkzw's "Error, Never Warn").
- **#18:** "Agent reviews, linters, and verifiers are useful but not sufficient." Strict tooling doesn't replace the human review of plans and designs.
- **#6:** slop "proliferates when we repeatedly work around problems instead of solving them correctly". Hence: ban `@ts-ignore`, require descriptions on `@ts-expect-error`, make unused disable directives an error (all in the Cloudflare/nkzw preset), and ban `no-unsafe-type-assertion` and `no-non-null-assertion` workarounds.
- **#8:** "Slop compounds. The more slop sits in ... code, the more of it the next agent reads and copies." Hence `erasableSyntaxOnly` and a small, consistent rule surface.
- **#5 and #10:** the reviewer's time is the scarce resource. A deterministic formatter plus import and `package.json` sorting remove diff noise.

Related, but not primary for this doc: Lauren Tan (`@poteto`) argues on X that moving prose (comments, AGENTS.md rules) "into deterministic lint rules, better API design/types, is far more effective, enforceable, and token efficient" ([X post](https://x.com/poteto/status/2110214216783401042), found via search and not fetched directly; **treat the wording as unverified**). That supports encoding project conventions as custom Oxlint JS-plugin rules rather than CLAUDE.md prose.

## 8. Recommendation details: config sketch

The versions below are current as of 2026-12-13. Pin them exactly, and let the agent bump them deliberately.

```text
/package.json                (pnpm workspace root; devDeps: oxlint, tsrs, @cloudflare/oxlint-config, oxfmt, typescript)
/tsconfig.base.json          (shared strictness; no module/lib choices)
/oxlint.config.ts            (single root lint config; type-aware on)
/.oxfmtrc.json
/apps/mobile/tsconfig.json   (extends expo/tsconfig.base + ../../tsconfig.base.json)
/functions/tsconfig.json     (extends ../tsconfig.base.json; NodeNext; emits to lib/)
```

`tsconfig.base.json`:

```jsonc
{
  "compilerOptions": {
    "strict": true,
    "noUncheckedIndexedAccess": true,
    "exactOptionalPropertyTypes": true,
    "noPropertyAccessFromIndexSignature": true,
    "noImplicitOverride": true,
    "noImplicitReturns": true,
    "noFallthroughCasesInSwitch": true,
    "noUnusedLocals": true,
    "noUnusedParameters": true,
    "allowUnreachableCode": false,
    "allowUnusedLabels": false,
    "verbatimModuleSyntax": true,
    "isolatedModules": true,
    "erasableSyntaxOnly": true,
    "moduleDetection": "force",
    "skipLibCheck": true
  }
}
```

`apps/mobile/tsconfig.json` (TS 5.0+ supports array `extends`; later entries win):

```jsonc
{
  "extends": ["expo/tsconfig.base", "../../tsconfig.base.json"],
  "compilerOptions": {
    "types": ["expo/types"],
    "paths": { "@/*": ["./src/*"] }   // no baseUrl: hard error in TS 7
  },
  "include": ["**/*.ts", "**/*.tsx", ".expo/types/**/*.ts", "expo-env.d.ts"]
}
```

`functions/tsconfig.json` (`functions/package.json` has `"type": "module"`):

```jsonc
{
  "extends": "../tsconfig.base.json",
  "compilerOptions": {
    "module": "NodeNext",
    "target": "es2023",
    "lib": ["es2023"],
    "types": ["node"],
    "rootDir": "src",
    "outDir": "lib",
    "sourceMap": true
  },
  "include": ["src"]
}
```

Choose `target` to match the Functions Node runtime. Firebase's template defaults to `es2017` ([template](https://github.com/firebase/firebase-tools/blob/main/templates/init/functions/typescript/tsconfig.json)).

`oxlint.config.ts`:

```ts
import cloudflare from '@cloudflare/oxlint-config';
import { defineConfig } from 'oxlint';

export default defineConfig({
  extends: [cloudflare],
  env: cloudflare.env,
  ignorePatterns: [...cloudflare.ignorePatterns, '**/lib/**', '**/.expo/**', '**/android/**', '**/ios/**'],
  // typeCheck: false -> keep "tsc --noEmit" per package as the authoritative check (see caveats)
  options: { typeAware: true, typeCheck: false },
  globals: { __DEV__: 'readonly' },
  jsPlugins: ['eslint-plugin-expo' /* , 'eslint-plugin-react-native' (optional, unverified under oxlint) */],
  rules: {
    'expo/no-dynamic-env-var': 'error',
    'expo/no-env-var-destructuring': 'error',
  },
  overrides: [
    {
      files: ['apps/mobile/**/*.tsx'],
      rules: { 'typescript/no-misused-promises': ['error', { checksVoidReturn: { attributes: false } }] },
    },
    {
      files: ['functions/**', 'scripts/**', '**/*.config.{js,ts}'],
      rules: { 'no-console': 'off' }, // or route Functions logs through firebase-functions/logger and keep no-console
    },
  ],
});
```

CI and agent loop:

```sh
oxfmt --check && oxlint && pnpm -r exec tsc --noEmit
```

In dev, the same commands run after every edit. All three are sub-second to a few seconds at scaffold size, per the vendor benchmarks above.

**Fallbacks:**
- If tsrs misbehaves: `pnpm rm tsrs && pnpm add -D oxlint-tsgolint`. Oxlint uses whichever backend is installed ([type-aware docs](https://oxc.rs/docs/guide/usage/linter/type-aware.html)).
- If oxfmt misbehaves: `prettier` 3.10.2 with `printWidth: 100` to avoid a reformat diff.
- If Oxlint as a whole is rejected: ESLint 9 + `typescript-eslint` `strictTypeChecked` + `stylisticTypeChecked` + `eslint-config-expo/flat` + `eslint-plugin-react-hooks` `recommended`, with all `warn` promoted to `error`.

## 9. Open questions

1. **`exactOptionalPropertyTypes` friction** with Expo Router, React Navigation, Reanimated and other RN library prop types at call sites. Run it on the actual scaffold before locking it in. Fallback: keep it in `functions/` and shared domain packages only.
2. **Do `eslint-plugin-expo` and `eslint-plugin-react-native` work under Oxlint JS plugins (alpha)?** Neither is on Oxc's tested list ([js-plugins docs](https://oxc.rs/docs/guide/usage/linter/js-plugins.html)). Verify both. If either fails, write the 2-3 needed rules as local JS-plugin rules.
3. **tsrs stability.** It is RC against TS 7.1 RC. When TS 7.1 and tsrs 7.1.0 go stable (expected soon per the 7.1 beta post), revisit `typeCheck: true` to drop the separate tsc pass.
4. **Expo + TS 7.** The template still pins TS ~6.0.3. Confirm `expo-router` typed routes and `npx expo customize` behave with `typescript@7`. Also decide whether to drop `DOM` from `lib` for a no-web app.
5. **Monorepo type-aware linting.** Oxlint requires built `.d.ts` from dependent packages ([docs](https://oxc.rs/docs/guide/usage/linter/type-aware.html)). Decide between project references + `tsc -b` and source-level `paths`/workspace `exports` with `customConditions`.
6. **Functions runtime and ESM.** Confirm the current Cloud Functions Node runtime and ESM support to set `target`, `lib` and `"type": "module"`. Not verified from Firebase docs in this pass.
7. **Matt Pocock's current stance.** `@total-typescript/tsconfig` hasn't had a release since 2024, and I found no Pocock writing on Oxlint vs typescript-eslint in this pass.

## 10. Sources

- cloudflare/oxlint-config: https://github.com/cloudflare/oxlint-config (README, index.js, package.json)
- nkzw-tech/oxlint-config: https://github.com/nkzw-tech/oxlint-config
- No AI Slop manifesto: https://gist.github.com/dexhorthy/4cc96f01be5b1208519e75dad250a948
- Oxlint type-aware docs: https://oxc.rs/docs/guide/usage/linter/type-aware.html
- Type-aware linting stable (2026-07-22): https://oxc.rs/blog/2026-07-22-type-aware-linting-stable
- Faster type-aware linting with tsrs (2026-11-17): https://oxc.rs/blog/2026-11-17-faster-type-aware-linting-with-tsrs
- React Compiler support in Oxlint (2026-08-18): https://oxc.rs/blog/2026-08-18-react-compiler-support
- Oxlint JS plugins: https://oxc.rs/docs/guide/usage/linter/js-plugins.html
- Oxfmt docs / beta / unsupported: https://oxc.rs/docs/guide/usage/formatter.html, https://oxc.rs/blog/2026-02-24-oxfmt-beta, https://oxc.rs/docs/guide/usage/formatter/unsupported-features.html
- Oxc website source (docs and blog markdown): https://github.com/oxc-project/website
- tsgolint: https://github.com/oxc-project/tsgolint
- tsrs: https://github.com/oxc-project/tsrs; Cloudflare announcement: https://blog.cloudflare.com/typescript-rust-port/
- Benchmarks: https://github.com/oxc-project/bench-linter, https://github.com/oxc-project/bench-formatter
- TypeScript 7.0: https://devblogs.microsoft.com/typescript/announcing-typescript-7-0/
- TypeScript 7.1 beta: https://devblogs.microsoft.com/typescript/announcing-typescript-7-1-beta/
- TSConfig reference: https://www.typescriptlang.org/tsconfig/
- TSConfig cheat sheet: https://www.totaltypescript.com/tsconfig-cheat-sheet; package: https://github.com/total-typescript/tsconfig
- typescript-eslint configs: https://typescript-eslint.io/users/configs/; dependency versions: https://typescript-eslint.io/users/dependency-versions/; releases: https://github.com/typescript-eslint/typescript-eslint/releases
- Biome: https://biomejs.dev/linter/, https://biomejs.dev/linter/domains/, https://biomejs.dev/linter/rules/no-floating-promises/, https://biomejs.dev/formatter/, https://biomejs.dev/blog/
- eslint-plugin-react-hooks: https://react.dev/reference/eslint-plugin-react-hooks
- Expo: https://github.com/expo/expo/blob/main/packages/expo/tsconfig.base.json, https://github.com/expo/expo/tree/main/packages/eslint-config-expo, https://github.com/expo/expo/blob/main/docs/pages/guides/typescript.mdx, https://github.com/expo/expo/blob/main/docs/pages/guides/using-eslint.mdx, https://github.com/expo/expo/blob/main/packages/@expo/require-utils/CHANGELOG.md
- React Native ESLint config: https://github.com/facebook/react-native/tree/main/packages/eslint-config-react-native
- eslint-plugin-react-native: https://github.com/Intellicode/eslint-plugin-react-native
- Firebase Functions TS: https://firebase.google.com/docs/functions/typescript; template: https://github.com/firebase/firebase-tools/tree/main/templates/init/functions/typescript
- npm registry / downloads API: https://registry.npmjs.org/, https://api.npmjs.org/downloads/point/last-week/
