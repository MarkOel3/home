# Styling and component library options for Expo SDK 58

Research for [#15](https://github.com/MarkOel3/home/issues/15), parent map [#1](https://github.com/MarkOel3/home/issues/1). Researched 2026-12-13.

**Question.** Which styling and UI component options are maintained and widely adopted for an Expo SDK 58 app (iOS + Android, New Architecture, React Compiler on)? For each option: compatibility, typing, adoption and maintenance, how easy it is to swap or remove, and how well agents work with it.

**Constraint from the user (2026-12-13).** The scaffold should not ship components or colors that every new app would have to throw away. Choosing one default component library is fine, and so is leaving the choice to the user.

## TL;DR

- **Styling: Uniwind 1.x (free, MIT) with Tailwind CSS v4.** It is the only stable Tailwind v4 binding for React Native. Expo's docs name it next to NativeWind, it gets about 7.1M npm downloads a month, and Jacek Pudysz (the Unistyles author) maintains it. NativeWind v5 is still an RC that its own docs call "not intended for production use", and NativeWind v4 is stuck on Tailwind 3.
- **Components: ship none by default.** Scaffold only the Uniwind wiring and a minimal set of semantic theme tokens. When a feature needs a component, the agent adds it from **React Native Reusables** (shadcn-style copy-paste, with a Uniwind registry). The copied code lives in the repo, so nothing has to be thrown away. A packaged library (HeroUI Native) can be a documented opt-in.
- **Runner-up for strict typing: Unistyles 3.** Its StyleSheet API is fully typed and it ships its own agent skills, but it has far fewer component ecosystems built on it.
- **Not recommended as the default:**
  - Tamagui: a heavy, compiler-centric framework that is hard to remove.
  - gluestack: its docs are NativeWind-oriented and several components are alpha.
  - React Native Paper: it locks the look to Material Design, and 6.x is an alpha.
  - Restyle: little activity.
  - Plain StyleSheet: always available as an escape hatch, but it has no tokens or theming.

## Comparison (npm data as of 2026-12-13)

| Option | Latest stable | Monthly npm downloads | Status and compatibility | Typing | How easy to remove | Agent support |
|---|---|---|---|---|---|---|
| **Uniwind** (`uniwind`) | 1.14.1 (2026-12-07); 1.0.0 on 2025-11-04 | 7.11M | Peers RN >=0.81, React >=19, Tailwind >=4. Build-time styles. Pro (paid, C++ engine) demo runs on SDK 58 / RN 0.88.1 | `className` on every RN component; a generated `.d.ts` (needs Metro to run) | Medium: the classNames spread through the JSX | `llms.txt` and `llms-full.txt`; huge Tailwind training data |
| **NativeWind v4** | 4.2.7 | 11.7M | Stable, but on Tailwind 3 (`tailwindcss >3.3`) | Declaration merging | Medium | Mature docs |
| **NativeWind v5** | 5.0.0-rc.2 (2026-11-30) | (same package) | RC: "not intended for production use". Tested on Expo 57 / RN 0.86, not 58. Pins tailwind 4.1.12 and lightningcss 1.30.1 | `react-native-css/types` | Medium | `/v5/llms.txt` |
| **Unistyles 3** | 3.9.1 (2026-12-08) | 1.87M | Needs RN >=0.85, New Arch, Expo SDK 56+, dev builds only; nitro-modules >=0.37.1 for 3.4+. React Compiler: "No additional configuration" on Expo | Fully typed TS StyleSheet, themes and breakpoints | Easy-ish: same `StyleSheet.create` shape as RN | `llms.txt`; ships Claude Code skills (`npx skills add jpudysz/react-native-unistyles`) |
| **Tamagui** | 3.3.3 (2026-11-13); v3 on 2026-10-10, v2 on 2026-05-23 | 1.40M | Two majors in 2026. Own optimizing compiler | Typed tokens and variants | Hard: its own primitives (`View`/`Text` from tamagui), config, provider, compiler | `v3.tamagui.dev/llms.txt`, "copy agent setup" |
| **React Native Reusables** | CLI `@react-native-reusables/cli` 0.7.1 | n/a (copy-paste); `@rn-primitives/slot` 4.7M | shadcn/ui port. Registries for both `nativewind` and `uniwind` (47 entries each). `minimal-uniwind` template | TS source you own | Easy: it is your own code; delete the files | shadcn conventions are widely known; CLI uses the shadcn CLI |
| **HeroUI Native** | 1.1.2 (2026-12-07); 1.0.0 on 2026-03-21 | 1.94M | npm dependency on Uniwind. Peers reanimated ^4.1.1, worklets, gesture-handler, svg, tailwind-variants | "Fully typed" | Medium: imported from a package | MCP server `@heroui/native-mcp` |
| **gluestack-ui v5** | `@gluestack-ui/core` 5.0.18 | 0.71M | Copy-paste; docs name NativeWind as the engine. Several components alpha. `react-native-web` is a peer | TS | Easy (copy-paste) | `llms.txt` |
| **React Native Paper** | 5.15.5; 6.0.0-alpha.5 | 2.67M | 6.x preview needs New Arch, Expo SDK 56+, reanimated >=4.3. 491 open issues | TS | Hard: Material look, `PaperProvider` | No llms.txt found |
| **Restyle** (Shopify) | 2.4.5 | 1.04M | Last push 2026-09-29 | Strongly typed theme | Medium | Little |
| **@expo/ui** | 58.1.2 (in the template) | 31.0M (template dependency) | SwiftUI and Jetpack Compose wrappers; `Host` required; layout differs per platform | TS | n/a: a native-control layer, not a design system | Expo `.md` docs |
| **Plain StyleSheet** | RN 0.88 | n/a | Always works | Typed style objects | n/a | Universal |

## Findings

### Expo's own position
- Expo has no styling page that recommends a library. Its Tailwind guide (modified 2026-12-13) says standard Tailwind is web-only and that "for universal support, use a library such as NativeWind or Uniwind." Source: https://docs.expo.dev/guides/tailwind.md
- The SDK 58 default template already includes `@expo/ui` (see [#3 findings](https://github.com/MarkOel3/home/issues/3)).
  - `@expo/ui` wraps SwiftUI and Jetpack Compose. Every component sits inside a `Host`, and layout uses `HStack`/`VStack` on iOS and `Row`/`Column` on Android.
  - It is good for platform-native controls such as pickers, switches and menus. It is not a design system to style screens with.
  - Source: https://docs.expo.dev/versions/latest/sdk/ui/

### Tailwind bindings: Uniwind vs NativeWind
**NativeWind**
- `latest` is 4.2.7, the Tailwind 3 line. v5 is on the `rc` tag at 5.0.0-rc.2 (2026-11-30). Source: npm registry.
- The v5 docs carry the banner "pre-release version ... not intended for production use".
- Its installation page targets Expo 57.0.22 / RN 0.86.3. It needs exact pins (`tailwindcss@4.1.12`, `lightningcss` 1.30.1 via overrides) and drops the v4 `cssInterop`/`remapProps` APIs.
- Sources: https://www.nativewind.dev/v5 , https://www.nativewind.dev/v5/getting-started/installation

**Uniwind**
- Stable since 1.0.0 (2025-11-04). It releases often (1.12 to 1.14.1 between Sep and Dec 2026), "only supports Tailwind 4", and computes styles at build time.
- Setup: `withUniwindConfig` wraps `metro.config` as the outermost wrapper, and `global.css` imports `tailwindcss` and `uniwind`.
- Types are generated into a `dtsFile`, and "You need to run metro server to generate typings". So commit the generated file, or generate it in CI before `tsc`.
- The changelog fixed `useUniwind` when React Compiler compiles Uniwind's source, for example in a workspace-linked setup. That matters in our monorepo.
- Uniwind Pro is a paid, drop-in upgrade with the same API, built on the Unistyles C++ engine. The free version is MIT.
- Sources: https://docs.uniwind.dev/quickstart , https://docs.uniwind.dev/faq , https://docs.uniwind.dev/llms-full.txt , https://github.com/uni-stack/uniwind
- Maintainers on npm: jpudysz and brentlok (the same author as Unistyles).

**Downloads:** NativeWind 11.7M a month (mostly v4 and existing apps) vs Uniwind 7.1M. HeroUI Native and React Native Reusables (`minimal-uniwind` template, `--styling-library uniwind`) both build on Uniwind.

### Unistyles 3
- Requirements: RN 0.85+ with the New Architecture, React 19+, Expo SDK 56+, dev builds only. It depends on `react-native-nitro-modules` (0.37.2).
- It works with React Compiler on Expo with no extra configuration.
- Its API is `StyleSheet.create` with typed themes, breakpoints and variants, and it adds no wrapper components. That makes it the most type-strict option: wrong tokens are compile errors, not silent string typos.
- Agent support: it ships agent skills and `llms-small.txt` / `llms-full.txt`.
- Sources: https://github.com/jpudysz/react-native-unistyles , https://unistyl.es/llms.txt , https://unistyl.es/llms-full.txt
- Downside: the shadcn-style and HeroUI component ecosystems target Tailwind, so with Unistyles we would write components ourselves.

### Tamagui
- v2 (2026-05-23) and v3 (2026-10-10) both shipped in 2026. Its own optimizing compiler (`@tamagui/static`) is separate from React Compiler.
- Tamagui replaces the primitives (`View`/`Text` from `tamagui`) and requires a config and a provider. Removing it means a rewrite.
- Source: https://tamagui.dev/docs/intro/introduction

### Component libraries
**React Native Reusables**
- A shadcn/ui port. `npx @react-native-reusables/cli@latest add button` copies source into `components/ui`.
- `--styling-library nativewind|uniwind`; templates are `minimal`, `minimal-uniwind` and `clerk-auth`. It uses the shadcn CLI under the hood and has a `doctor` command.
- It is built on `@rn-primitives/*` (4.7M downloads a month for `slot`).
- Sources: https://github.com/founded-labs/react-native-reusables (`apps/docs/content/docs/cli.mdx`)

**HeroUI Native**
- Apache-2.0, at 1.1.2. It is an npm package on Uniwind with a long peer list (reanimated, worklets, gesture-handler, svg, tailwind-variants, tailwind-merge).
- New components come only from the core team. It has an MCP server.
- Sources: https://heroui.com/docs/native/getting-started/quick-start , https://github.com/heroui-inc/heroui-native

**gluestack-ui v5**
- Copy-paste ("not a pre-packaged dependency"). Its docs name NativeWind, and many components are marked alpha.
- `@gluestack-ui/core` lists `react-native-web` as a peer, which is noise for a native-only app.
- Source: https://gluestack.io/ui/docs/home/overview/introduction

**React Native Paper**
- 5.x is stable. 6.x is a preview ("APIs can still change") that needs Expo SDK 56+ and Reanimated >=4.3.
- It is Material Design. With 491 open issues, it is the least agent- and brand-neutral option.
- Sources: http://oss.callstack.com/react-native-paper/ , https://oss.callstack.com/react-native-paper/6.x/docs/guides/getting-started

## Recommendation for the skill

1. **Styling engine: Uniwind (free) + Tailwind v4, pinned exactly.** Put these steps in the deterministic scaffold script:
   - Install `uniwind` and `tailwindcss`.
   - Wrap `metro.config.js` with `withUniwindConfig` as the outermost wrapper.
   - Create `src/global.css` and import it in the root `_layout.tsx`.
   - Commit the generated `uniwind-types.d.ts`.
2. **Theme: a minimal set of semantic tokens only.** Use the shadcn variable names (`background`, `foreground`, `primary`, `muted`, `border`, `destructive`, ...) in `global.css` with neutral values, light and dark. Ship no brand palette, so each app sets its own values instead of deleting ours.
3. **Components: none pre-installed.** AGENTS.md should tell the agent to:
   - add primitives with `npx @react-native-reusables/cli@latest add <name> --styling-library uniwind`;
   - treat the copied files as owned code;
   - use `@expo/ui` for platform-native controls.
   The skill can ask the user once whether to opt into HeroUI Native instead.
4. **Guardrails:**
   - Use `cn()` (`clsx` + `tailwind-merge`) and `tailwind-variants` for variants, so classNames are not concatenated by hand.
   - Ban inline style objects except for dynamic values.
   - Keep raw hex colors out of components. Only tokens are allowed, enforced by lint or a grep check.

### Caveats
- **Tailwind class strings are not type-checked.** A typo is a silent no-op. Unistyles is stricter on this axis. If strictness has to win over ecosystem size, choose Unistyles 3 and write components by hand.
- **NativeWind v5 may go stable soon.** If it does before the spec is locked, re-compare. RNR supports both engines, so switching engines later mostly means changing the Metro config, `global.css` and the types file.
- **Uniwind is effectively a two-maintainer project** with a paid Pro tier. Its open-core economics are a risk, but the free version is MIT and has a large user base.
- **Not verified here:**
  - That free Uniwind 1.14.x was tested on SDK 58 / RN 0.88. Only the Pro demo states SDK 58; the peers allow RN >=0.81.
  - Uniwind behaviour with pnpm isolated installs in our Turborepo layout.
  - RNR component compatibility with React Compiler.
  Smoke-test all three in the first scaffold run.
