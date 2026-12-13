# Agent-friendly codebase principles: Lauren Tan, Dex Horthy, Matt Pocock

- **Date:** 2026-12-13 (all sources accessed this day)
- **Issue:** MarkOel3/home#2
- **Question:** What do Lauren Tan, Dex Horthy and Matt Pocock say makes a codebase good for AI agents to own long term? This feeds the spec for a skill that scaffolds Expo + Firebase (iOS + Android only) monorepos that an agent owns and a human reviews.
- **Method:** Primary sources only: the authors' repos, gists, write-ups, skills and conference talk transcripts (ai.engineer transcript API). Third-party summaries such as poteto.fyi, the pstack forks, and blog recaps were used only to find primary sources, and nothing here is cited from them.

## TL;DR

All three authors make the same core point: **the codebase is the agent's largest input, so its quality sets the quality of the output.** Agents copy whatever patterns already exist. That includes slop, workarounds and deprecated code, so entropy compounds. The shared prescription:

1. **Push every repeated correction into deterministic checks** (types, lint rules, dependency-graph rules, tests) instead of prose in AGENTS.md or comments. Tan: "every time we correct our agents, it turns into one of these deterministic checks". The No AI Slop manifesto #21: "Anything a linter, type checker, or automated check can catch, we let it catch." Pocock's `/retro`: a mechanical violation "gets a deterministic check, full stop".
2. **Give agents fast, honest feedback loops**: strict static types, behavior-level tests at deep-module interfaces, and runtime verification (drive the real app and capture evidence). Watch for checks that lie: tautological tests, mock drift, structure-sensitive tests.
3. **Use deep modules with enforced boundaries** (small interfaces, implementation hidden, imports policed by tooling) so tests stay at seams and agents navigate by progressive disclosure.
4. **Protect human attention.** Humans review the high-leverage artifacts (research, plan, interfaces, verification evidence, one-way-door changes). Diffs stay small, and the review stack (checks, then agent review, then human) is layered. Dex's 2026 position is still "read the dang code", at least some of it.
5. **Subtract and delete.** Migrate callers and delete legacy APIs, keep almost no comments, and never leave a workaround for the next agent to copy.

---

## 1. Dex Horthy (HumanLayer)

### 1.1 No AI Slop manifesto (gist, AIE Code Summit 2026)

Source: [gist 4cc96f01…](https://gist.github.com/dexhorthy/4cc96f01be5b1208519e75dad250a948), "Written by the speakers and attendees of AIE Code Summit 2026". Dex Horthy is the first signatory. **Lauren Tan is credited as a contributor and is the fifth signatory.** At access time the gist listed 1869 signatures.

- Values: **Outcomes** over output, **Understanding** over speed, **Our own thinking** over a model's first draft, **Better work** over easier work, **Improving the system** over patching the output.
- Points that bear on codebases:
  - #5: Slop is asymmetric. "The cost of producing a thousand-line PR … is approaching zero, while the cost of reviewing it remains constant."
  - #6: "slop proliferates when we repeatedly work around problems instead of solving them correctly. It comes from tools that lean HEAVILY toward adding rather than subtracting."
  - #8: "Slop compounds. The more slop sits in our knowledge base, in chat, in code, the more of it the next agent reads and copies."
  - #12: "optimize systems, tools, and products for efficient elicitation of human intent and for efficient human understanding."
  - #17–18: There is always alpha in reviewing *something*: a plan, design or result. "Agent reviews, linters, and verifiers are useful but not sufficient."
  - **#21:** "When a mistake shows up twice, we scale ourselves and our team by improving the system and its guardrails. Anything a linter, type checker, or automated check can catch, we let it catch."

### 1.2 12-Factor Agents

Source: [humanlayer/12-factor-agents README](https://github.com/humanlayer/12-factor-agents). These factors are about *building* LLM applications, not about codebases agents maintain, so only some carry over:

- [Factor 3, Own your context window](https://github.com/humanlayer/12-factor-agents/blob/main/content/factor-03-own-your-context-window.md): "Everything is context engineering. LLMs are stateless functions … To get the best outputs, you need to give them the best inputs." For a codebase this means the repo, its docs and its tool output *are* the context.
- [Factor 9, Compact errors into context window](https://github.com/humanlayer/12-factor-agents/blob/main/content/factor-09-compact-errors.md): agents self-heal from error messages, and you should cap retries (~3). This argues for **error messages written for agents**: actionable lint and type messages.
- [Factor 10, Small, focused agents](https://github.com/humanlayer/12-factor-agents/blob/main/content/factor-10-small-focused-agents.md): "As context grows, LLMs are more likely to get lost". Aim for 3–10, maybe 20, steps. In practice: small tasks and small diffs.
- Factors 1/4/8/12 (tools as structured output, own your control flow, stateless reducer) apply only if the app itself ships agent features. That is out of scope here.

### 1.3 Research → Plan → Implement, and context engineering

Source: [ace-fca.md, "Getting AI to Work in Complex Codebases"](https://github.com/humanlayer/advanced-context-engineering-for-coding-agents/blob/main/ace-fca.md), based on a YC talk on 2025-08-20.

- "Frequent intentional compaction": design the whole workflow around context management and keep utilization at **40–60%**. Distill search, code-flow, edit and log noise into structured artifacts (research doc, plan).
- Leverage hierarchy: "A bad line of code is… a bad line of code. But a bad line of a **plan** could lead to hundreds of bad lines of code. And a bad line of **research** … could land you with thousands." Humans should review research and plans first.
- Code review is mainly for **mental alignment**. Any process must "keep team members on the same page" and "enable team members to quickly learn about unfamiliar parts of the codebase".
- HumanLayer's `.claude/commands` were **removed from humanlayer/humanlayer HEAD in commit d8197bab (2026-10-22)**. The last version before that ([77c7fe99, 2025-11-12](https://github.com/humanlayer/humanlayer/tree/77c7fe99ee2b5016f897437ef70c9726efc86092/.claude/commands)) holds `research_codebase.md`, `create_plan.md`, `implement_plan.md`, `validate_plan.md`, `create_handoff.md` and others. What they show:
  - research_codebase: "YOUR ONLY JOB IS TO DOCUMENT AND EXPLAIN THE CODEBASE AS IT EXISTS TODAY". This is a pure map with no critique, done by parallel sub-agents.
  - create_plan: each phase splits **Automated Verification** (`make migrate`, `make test-component`, `npm run typecheck`, `make lint`, `make test-integration`) from **Manual Verification** steps. The agent pauses for a human after automated checks pass.
  - implement_plan: one phase at a time, run the success criteria ("usually `make check test` covers everything"), and on any plan/reality mismatch, stop and report Expected/Found/Why.
  - **Implication: a codebase needs one canonical, scriptable check command** that plans can cite.
- At HEAD, HumanLayer's own repo enforces this with Claude Code hooks instead of commands: [`.claude/hooks/stop-checks.sh`](https://github.com/humanlayer/humanlayer/blob/main/.claude/hooks/stop-checks.sh) runs quality checks plus `turbo run typecheck` on every Stop and blocks on failure. [`block-test-output-filtering.sh`](https://github.com/humanlayer/humanlayer/blob/main/.claude/hooks/block-test-output-filtering.sh) refuses to let agents pipe `test`/`typecheck`/`oxlint`/`oxfmt` output through `head`/`grep`/`tail`. (This also shows HumanLayer uses **oxlint/oxfmt**, which is relevant to the lint ticket.)

### 1.4 "Why Software Factories Fail" (2026)

Source: [wsff.md](https://github.com/humanlayer/advanced-context-engineering-for-coding-agents/blob/main/wsff.md), the write-up of the AIE World's Fair 2026 keynote. It argues that "no amount of harness engineering or loopsmaxxing can solve what is fundamentally a model-training issue". Closing advice: "1. Learn the constraints … 2. Optimize systems within the arena of these constraints 3. Seek leverage 4. **Read the dang code**." It aims for "2-3x faster, safely" rather than 10–100x. It cites Matt Pocock: "codebases are falling apart faster than they ever have before" (that video was not checked).

## 2. Matt Pocock (Total TypeScript / AI Hero)

### 2.1 TypeScript strictness

- [TSConfig Cheat Sheet](https://www.totaltypescript.com/tsconfig-cheat-sheet) (changelog last dated 2024-04-23) and its package [`@total-typescript/tsconfig`](https://github.com/total-typescript/tsconfig) (npm **1.0.4**, published 2024-05-14). The [`bundler/no-dom`](https://github.com/total-typescript/tsconfig/blob/main/bundler/no-dom.json) preset sets:
  - base options: `esModuleInterop`, `skipLibCheck`, `target: es2022`, `allowJs`, `resolveJsonModule`, `moduleDetection: force`, `isolatedModules`, `verbatimModuleSyntax`
  - strictness: **`strict`, `noUncheckedIndexedAccess`, `noImplicitOverride`**
  - `module: preserve` and `noEmit`
- The README says framework-specific options (and `jsx`) are not covered.
- [ts-reset](https://www.totaltypescript.com/ts-reset) (npm `@total-typescript/ts-reset` **0.6.1**, last modified 2024-09-02): `JSON.parse` and `.json()` return `unknown`, `.filter(Boolean)` narrows, and there are safer `localStorage`/`sessionStorage` types. It is "designed to be used in application code, not library code" because it changes global types.
- Caveat: both packages are stable but have not been released since 2024. They do not meet our "maintained" bar as dependencies. Copying their flags into our own base tsconfig is safer than `extends`-ing them.

### 2.2 Feedback loops

- [mattpocock/skills README](https://github.com/mattpocock/skills), failure mode #3 "The Code Doesn't Work": "Without feedback on how the code it produces actually runs, the agent will be flying blind … You need the usual tranche of feedback loops: **static types, browser access, and automated tests**." It calls red-green-refactor critical. For a mobile app, "browser access" becomes simulator/device driving.
- [`/tdd` skill](https://github.com/mattpocock/skills/blob/main/skills/engineering/tdd/SKILL.md): test behavior through public interfaces, test **only at pre-agreed seams**, use vertical slices (tracer bullets), and avoid these anti-patterns: implementation-coupled, **tautological**, **mock drift** and horizontal slicing.
- [`/setup-pre-commit`](https://github.com/mattpocock/skills/blob/main/skills/misc/setup-pre-commit/SKILL.md): Husky, lint-staged (Prettier), typecheck and test on pre-commit.
- [`/retro`](https://github.com/mattpocock/skills/blob/main/skills/engineering/retro/SKILL.md): "A repo with no guardrail (no pre-commit hook and no CI job running its lint/typecheck/test command) is itself a finding". A mechanical violation "gets a deterministic check, full stop". `CODING_STANDARDS.md` is reserved for judgement calls.
- Talk ["Fixing the PR Bottleneck"](https://ai.engineer/talks/LlgiOCmFG_w-fixing-pr-bottleneck) (AI Engineer Paris 2026; [video](https://www.youtube.com/watch?v=LlgiOCmFG_w); transcript read):
  - The talk is built around three **brakes**: automated checks, then automated review, then human review. "Checks are cheap … you're probably not using enough of them".
  - "Checks can lie": tautological tests, tests that read source text, and mocks that cannot fail.
  - "Don't put coding standards in your implementer agents". Put them in a coding-standards file that a separate reviewer sub-agent reads. The reviewer **commits fixes** instead of leaving comments.
  - PRs are classified as one-way or two-way doors, with blast radius stated. "Code is the environment your agent operates in … bad code … is going to beget more bad code."
- [AI Hero, "How To Make Codebases AI Agents Love"](https://www.aihero.dev/how-to-make-codebases-ai-agents-love) (updatedAt 2026-02-26): "Your codebase, way more than your prompt or your AGENTS.md file, is the biggest influence on AI's output." It names three problems: poor feedback loops, hard-to-navigate code, and developer burnout from patching the gaps.

### 2.3 Deep modules

- [`/codebase-design`](https://github.com/mattpocock/skills/blob/main/skills/engineering/codebase-design/SKILL.md) defines the vocabulary: **module, interface, depth, seam, adapter, leverage, locality**. Its key rules:
  - "The interface is the test surface."
  - **Deletion test**: delete the module, and if the complexity just vanishes, it was a pass-through.
  - "One adapter means a hypothetical seam. Two adapters means a real one."
  - Accept dependencies instead of creating them, and return results instead of producing side effects.
- [DEEPENING.md](https://github.com/mattpocock/skills/blob/main/skills/engineering/codebase-design/DEEPENING.md) sorts dependencies into four categories: in-process; local-substitutable (e.g. a local emulator → *Firebase Emulator Suite* is our analogue; this mapping is mine); remote-but-owned (ports and adapters); and true external (mock at an injected port).
- In-progress [`/setup-ts-deep-modules`](https://github.com/mattpocock/skills/blob/main/skills/in-progress/setup-ts-deep-modules/SKILL.md) uses **dependency-cruiser** with four `error` rules:
  1. outside code imports only a package's root entry-point files
  2. files inside a package may import each other freely
  3. tests import only entry points
  4. no cycles
- It also prefers entry points over a barrel file, wires `lint:boundaries` into the same umbrella command as typecheck, and proves the rules catch a violation. It is marked in-progress, so it is not yet stable.
- AI Hero article: "grey box modules". The human owns the interface, AI owns the implementation, and tests lock the behavior. Give each module its own folder with a public interface ("progressive disclosure of complexity"). [`/improve-codebase-architecture`](https://github.com/mattpocock/skills/blob/main/skills/engineering/improve-codebase-architecture/SKILL.md) surveys a codebase for deepening opportunities; the README suggests running it "every few days".

### 2.4 Skills, shared language, process

- The repo has **346k stars** and was pushed 2026-12-13. Skills are "small, easy to adapt, and composable".
- Shared domain language lives in `GLOSSARY.md` (renamed from `CONTEXT.md`), and ADRs record decisions (`/domain-modeling`, `/grill-with-docs`).
- The process is `/to-spec` → `/to-tickets` (tracer-bullet tickets) → `/implement` (TDD at agreed seams, then `/code-review` on two axes: Standards and Spec).
- The in-progress [`/software-factory`](https://github.com/mattpocock/skills/blob/main/skills/in-progress/software-factory/SKILL.md) warns: "Accelerators without brakes make a slop cannon". Its advice is to start slow with human review on every PR and cap loops at a few tries before a human.

## 3. Lauren Tan (@poteto)

**Affiliation note:** her GitHub bio reads "Software Engineer @xai-org & @react compiler core team", and her orgs include `xai-org`, `anysphere` (Cursor) and `reactjs`. The pstack README says she ships "at Cursor". Her AIE Code Summit 2026 talk says she works "on Grok Bot at SpaceX AI". The issue's "works at Meta" is out of date. She *previously* worked at Meta and Netflix (pstack README).

### 3.1 Talk: "All Code Is Slop (Except Mine)" (AIE Code Summit 2026)

[Talk page](https://ai.engineer/talks/O_zcc6Xl12g-all-code-is-slop-except-mine) · [video](https://www.youtube.com/watch?v=O_zcc6Xl12g) · I read the full transcript from the ai.engineer transcript API. Quotes are lightly cleaned from the auto-transcript.

- **Trust pyramid**, in order of effort: (1) code itself (API design, architecture, refactoring), (2) lint rules, type systems, compilers, tests (both deterministic), (3) verification (runtime and formal), (4) "a little bit of prose" (rules, skills, AGENTS.md).
- "Your codebase is one of the largest inputs … whenever you're correcting your agent, think about how you can make that a deterministic check instead of adding another line to your rules or your AGENTS.md."
- **Codebase as garden**: "any workarounds, anti-patterns, deprecated code … it's now likely to be just copied by the next agent since it looks like the established pattern." Keep it "as pristine as possible so that agents are always copying the good stuff."
- "Anything that requires nuance to use well often leads to slop." They **banned `useEffect` in product code** with lint, which "categorically eliminated" the problem.
- **Context through directory structure**: top-level `electron-renderer` / `electron-main` dirs, with cross-imports banned by a dependency-graph analyzer and lint.
- **"Ban 99% of comments."** Comments go stale, give agents "an escape hatch to justify not doing the right thing", and "are not enforceable". Guidance moves into **lint error messages that tell the agent to fix the root cause**.
- **Verification**: runtime verification skills with a **feature map** (a user-facing sitemap of features) and reusable custom CLIs/drivers, plus TLA+, Lean and property-based UI testing (Bombadil). Code review "has now really shrunk into looking at verification artifacts" (videos, screenshots, diagrams). Most tokens go to verification.
- Results she reports: about 11,000 production PRs in a month for the team and about a 0.5% revert rate. "If your inner coding loop produces slop, then automating that loop just produces more slop." Fix the codebase first, automate later.

### 3.2 pstack (her skills plugin, in cursor/plugins)

Source: [cursor/plugins/pstack](https://github.com/cursor/plugins/tree/main/pstack). The recent commits to `pstack/` are authored by `poteto` (latest 2026-12-04). The [README](https://github.com/cursor/plugins/blob/main/pstack/README.md) says: "if you want to go fast, go deep first … pstack helps you write less, but higher quality code." It ships **24 principles** as skills ([guide](https://github.com/cursor/plugins/blob/main/pstack/docs/guide/08-principles.md)). The ones most relevant to codebase shape:

- [Type System Discipline](https://github.com/cursor/plugins/blob/main/pstack/skills/principle-type-system-discipline/SKILL.md):
  - "Make the compiler reject impossible states, mismatched primitives, and unhandled variants."
  - **Brand semantic primitives.**
  - "External data is untyped until parsed" (JSON, RPC, config, env, **database rows**).
  - Derive types from authoritative schemas.
- [Encode Lessons in Structure](https://github.com/cursor/plugins/blob/main/pstack/skills/principle-encode-lessons-in-structure/SKILL.md): "If the fix is structural, only use the structural fix. The instruction is the symptom."
- [Test Behavior, Not Implementation](https://github.com/cursor/plugins/blob/main/pstack/skills/principle-test-behavior-not-implementation/SKILL.md): run two imagined edits. If you break the behavior, the test must fail. If you change only the internals, the test must pass.
- [Prove It Works](https://github.com/cursor/plugins/blob/main/pstack/skills/principle-prove-it-works/SKILL.md): "Proxies (file mtimes, self-reports, cached output, 'it compiles') do not count."
- [Model the Domain](https://github.com/cursor/plugins/blob/main/pstack/skills/principle-model-the-domain/SKILL.md): state machines and discriminated unions instead of scattered booleans.
- [Minimize Reader Load](https://github.com/cursor/plugins/blob/main/pstack/skills/principle-minimize-reader-load/SKILL.md): collapse one-caller wrappers. "Can a new reader answer 'where does X come from?' … in under 30 seconds?"
- [Laziness Protocol](https://github.com/cursor/plugins/blob/main/pstack/skills/principle-laziness-protocol/SKILL.md): "Minimize the diff."
- [Sequence Verifiable Units](https://github.com/cursor/plugins/blob/main/pstack/skills/principle-sequence-verifiable-units/SKILL.md): each commit lands on its own, failing test first.
- [Build the Lever](https://github.com/cursor/plugins/blob/main/pstack/skills/principle-build-the-lever/SKILL.md): codemods and scripts a reviewer can rerun.
- Also: Boundary Discipline, Migrate Callers Then Delete Legacy APIs, Subtract Before You Add.
- Related skills: `/no-comments` (a "Comment Sicko" agent that deletes comments and turns claimed constraints into types, tests or lint) and [`/create-verification-skill`](https://github.com/cursor/plugins/blob/main/pstack/skills/create-verification-skill/SKILL.md), which generates a project-local skill to Launch, Doctor, Drive and capture evidence, explicitly including mobile apps.

### 3.3 Earlier repos

- [poteto/brainmaxxing](https://github.com/poteto/brainmaxxing) (2026-02) carries 16 earlier versions of the same principles, e.g. [boundary-discipline](https://github.com/poteto/brainmaxxing/blob/main/brain/principles/boundary-discipline.md): validate at boundaries, trust types inside, business logic in pure functions. [foundational-thinking](https://github.com/poteto/brainmaxxing/blob/main/brain/principles/foundational-thinking.md): "CI, linting, testing infra, shared types are scaffold … Keep commits small and single-purpose".
- [poteto/verification-skill-example](https://github.com/poteto/verification-skill-example) (2026-07) explains "Why not a wiki?": "Agents pay for every token they reread." A feature map is scoped, actionable, sweepable and "maintained as code. Drift gets fixed in the same PR."
- [poteto/noodle](https://github.com/poteto/noodle) (skill-based orchestration, Go) has a single `pnpm check` ("lint + test + vet").

---

## 4. Distilled principles (checklist for later tickets)

Each principle gives a statement, why it matters, a **check** for our Expo + Firebase monorepo, and sources. Tags show which ticket owns it: [lint] [arch] [tests] [agent].

1. **The codebase is the prompt: keep it pristine.** [arch]
   - *Why:* agents copy existing patterns, and slop compounds.
   - *Check:* the scaffold ships with no TODO workarounds, no deprecated APIs and no dead code. Dead-code detection (e.g. knip) runs in CI. Every template file is an exemplar worth copying.
   - *Sources:* Tan talk; manifesto #8; Pocock PR-bottleneck talk; AI Hero article.

2. **Every repeated correction becomes a deterministic check, not prose.** [lint][agent]
   - *Why:* instructions are ignored and checks are reproducible.
   - *Check:* the repo has a documented "correction → lint rule / type / test" path (e.g. a `/retro`-style skill). AGENTS.md stays short, and each rule in it must be impossible to lint.
   - *Sources:* manifesto #21; Tan talk; pstack Encode Lessons in Structure; Pocock `/retro`.

3. **One canonical check command, run identically by agent, hook and CI.** [agent]
   - *Why:* plans and agents need a single success criterion.
   - *Check:* the root `check` script (turbo) runs format check, lint, typecheck, boundaries and tests. A pre-commit hook and CI both call it. An agent Stop hook blocks on failure, and check output may not be piped through `head`/`grep`.
   - *Sources:* HumanLayer create_plan / implement_plan, stop-checks.sh, block-test-output-filtering.sh; Pocock `/setup-pre-commit`, `/retro`; noodle `pnpm check`.

4. **Maximum TypeScript strictness.** [lint]
   - *Why:* types are the fastest feedback loop and they document module interfaces.
   - *Check:* the shared base tsconfig has `strict`, `noUncheckedIndexedAccess`, `noImplicitOverride`, `verbatimModuleSyntax`, `isolatedModules` and `moduleDetection: force`, merged onto `expo/tsconfig.base` in the app. Typecheck runs per workspace. Escape hatches (`any`, `as`, `@ts-ignore`, non-null `!`) are banned by lint. Further flags such as `exactOptionalPropertyTypes` are my suggestion, not sourced from these authors.
   - *Sources:* TS cheat sheet; @total-typescript/tsconfig; pstack Type System Discipline.

5. **External data is `unknown` until parsed at the boundary.** [arch][lint]
   - *Why:* validate once, then trust the types inside.
   - *Check:* Firestore reads go through typed converters backed by schema parse functions. Cloud Function inputs, env/config, deep links, push payloads and `AsyncStorage` are parsed by schemas. ts-reset (or equivalent lint) makes `JSON.parse` and `.json()` return `unknown`. Types derive from schemas rather than being hand-written in parallel.
   - *Sources:* pstack Type System Discipline; brainmaxxing Boundary Discipline; ts-reset docs.

6. **Make illegal states unrepresentable; model the domain.** [arch]
   - *Why:* it removes whole branches of bugs that agents would otherwise patch one at a time.
   - *Check:* discriminated unions or state machines replace parallel booleans. Exhaustiveness is enforced (lint `switch-exhaustiveness-check` or a `never` assertion). IDs are branded (`UserId`, `ClubId`).
   - *Sources:* pstack Model the Domain, Type System Discipline.

7. **Deep modules with enforced entry points.** [arch][lint]
   - *Why:* this gives callers leverage and maintainers locality, and tests can't reach into internals.
   - *Check:* each `packages/*` (and each feature folder) exposes only root entry files. dependency-cruiser (or an equivalent oxlint/ESLint import rule) forbids deep imports and cycles, as a `lint:boundaries` step inside `check`. No catch-all barrels.
   - *Sources:* Pocock `/codebase-design`, `/setup-ts-deep-modules`, AI Hero article.

8. **Directory structure carries architectural context, and the graph enforces it.** [arch]
   - *Why:* agents infer rules from layout, and the analyzer makes those rules binding.
   - *Check:* separate trees for app UI, domain logic and Firebase I/O (e.g. `apps/mobile`, `packages/domain` with no Firebase or RN imports, `packages/firebase-*` adapters, `functions/`). Forbidden-dependency rules cover each, e.g. domain must not import `firebase/*` or `react-native`.
   - *Sources:* Tan talk (electron-main/renderer); Pocock DEEPENING.

9. **Ban nuance-heavy APIs in product code; allow them only inside framework wrappers.** [lint]
   - *Why:* "anything that requires nuance to use well often leads to slop."
   - *Check:* lint bans `useEffect` and imperative timers (`setTimeout`, `requestAnimationFrame`) in feature code, with an allow-list for wrapper packages. Lint messages explain the root-cause fix.
   - *Sources:* Tan talk.

10. **Lint and type error messages are written for agents.** [lint]
    - *Why:* errors go straight into context, and a good message enables self-healing.
    - *Check:* every custom rule's message names the correct alternative. Retries are capped (a loop stops after a few tries and goes to a human).
    - *Sources:* Tan talk; 12-factor Factor 9; Pocock `/software-factory`.

11. **(Almost) no comments; encode constraints instead.** [lint][agent]
    - *Why:* comments go stale, can't be enforced, and become excuses for not doing the right thing.
    - *Check:* lint or review flags explanatory and "do not remove" comments, and `eslint-disable`/`@ts-expect-error` need a ticket reference or are banned. Constraints live in types, tests or lint.
    - *Sources:* Tan talk; pstack `/no-comments`.

12. **Tests assert behavior at agreed seams, and must be able to fail.** [tests]
    - *Why:* green CI can lie.
    - *Check:* tests import only module entry points. There are no tautological constant tests and no source-text tests. Mocks exist only at true-external ports. Firebase-touching modules test against the **Firebase Emulator Suite** (local-substitutable) rather than hand mocks. Use red-green TDD in vertical slices. Mutation testing (e.g. Stryker on the domain package) is optional and my suggestion: Dex's wsff only links mutation testing.
    - *Sources:* Pocock `/tdd`, PR-bottleneck talk, DEEPENING; pstack Test Behavior Not Implementation.

13. **Agents can run and drive the real app and capture evidence.** [tests][agent]
    - *Why:* "Prove it works". Most verification tokens go here, and reviewers look at artifacts.
    - *Check:* there is a project-local verification skill with Launch (iOS simulator + Android emulator + Firebase emulators), Doctor, Drive (e.g. Maestro flows, a candidate for the tests ticket) and Evidence (screenshots or video attached to PRs), plus a **feature map** of user-reachable features kept up to date in the same PR.
    - *Sources:* Tan talk; pstack `/create-verification-skill`, Prove It Works; verification-skill-example; Pocock README ("browser access").

14. **Small, verifiable units: small diffs, one purpose per commit and PR.** [agent]
    - *Why:* review cost is constant per line (manifesto #5), and context degrades with size (Factor 10).
    - *Check:* tickets are tracer-bullet slices. Each commit passes `check`. A PR-size budget warns above N changed lines (exempting codegen and lockfiles).
    - *Sources:* pstack Sequence Verifiable Units, Laziness Protocol; 12-factor Factor 10; brainmaxxing Foundational Thinking; Pocock `/to-tickets`.

15. **Humans review the highest-leverage artifacts: research, plan, interfaces, evidence, one-way doors.** [agent]
    - *Why:* a bad plan line becomes hundreds of bad code lines, and human attention is the scarce resource.
    - *Check:* the agent workflow writes research and plan docs before code. The PR template states one-way vs two-way door and blast radius, and links evidence. Firestore rules, indexes, schema migrations, auth and anything sending user notifications are labeled one-way and always human-reviewed.
    - *Sources:* ace-fca; manifesto #12, #17–18; Pocock PR-bottleneck talk and `/pr`; wsff ("Read the dang code").

16. **Layered brakes: checks, then a separate reviewer agent with coding standards, then a human.** [agent]
    - *Why:* the implementer's context is already overloaded, and a fresh reviewer catches lies in the checks.
    - *Check:* `CODING_STANDARDS.md` holds judgement calls only and is read by the review agent, not loaded into AGENTS.md. The reviewer commits fixes. Automation triggers are added one at a time.
    - *Sources:* Pocock PR-bottleneck talk, `/code-review`, `/software-factory`; Tan talk ("fix the process before automating it").

17. **Shared domain language and recorded decisions.** [agent][arch]
    - *Why:* agents use 20 words where 1 will do, and without ADRs agents re-propose rejected designs.
    - *Check:* a `GLOSSARY.md` and an `docs/adr/` directory are scaffolded. Module and type names match glossary terms.
    - *Sources:* Pocock README #2, `/domain-modeling`, `/improve-codebase-architecture`.

18. **Guard the context window: short steering files and progressive disclosure.** [agent]
    - *Why:* context is finite, and every token must earn its place.
    - *Check:* AGENTS.md/CLAUDE.md are short navigation pointers. Detail lives in skills and per-module docs loaded on demand. Check output is concise by default with full logs available.
    - *Sources:* ace-fca (40–60% utilization); 12-factor Factor 3; brainmaxxing guard-the-context-window; verification-skill-example; Pocock AI Hero article.

19. **Subtract before you add; migrate callers and delete legacy APIs in the same change.** [arch]
    - *Why:* dual paths are copied by agents, and append-only codebases rot.
    - *Check:* no `legacy`/`v2` parallel APIs survive a PR. Deprecations come with a lint rule that bans new uses, plus a codemod.
    - *Sources:* manifesto #6; pstack Subtract Before You Add, Migrate Callers Then Delete Legacy APIs, Build the Lever.

20. **Keep the architecture honest on a schedule.** [arch][agent]
    - *Why:* agents accelerate entropy.
    - *Check:* a periodic architecture survey (`/improve-codebase-architecture`-style) and retros turn findings into checks.
    - *Sources:* Pocock README #4, `/retro`; Tan talk.

## 5. Recommendation for our stack

- **Spec principles 2, 3, 4, 7, 12, 13 and 15 as non-negotiable scaffold output.** These are where all three authors agree most strongly.
- **TS:** keep a repo-owned `tsconfig.base.json` that copies the Total TypeScript base and strictness flags and layers them over `expo/tsconfig.base` for the app and over a Node config for `functions/`. Add `ts-reset` in app code only (not in shared libraries).
- **Boundaries:** use dependency-cruiser, following Pocock's setup skill, unless the lint ticket finds oxlint import rules sufficient. Domain packages must not import Firebase or React Native.
- **Lint (separate ticket):** cloudflare/oxlint-config ("Shared Oxlint rules for Cloudflare JavaScript and TypeScript projects", 487 stars, pushed 2026-12-12) fits principles 2, 9, 10 and 11, because it is fast enough to run on every agent Stop hook. HumanLayer already runs oxlint/oxfmt in its agent hooks. Evaluate whether it supports the custom rules we need (ban `useEffect` in feature code, ban timers, comment policy) before relying on it.
- **Tests:** Firebase Emulator Suite for integration at seams, a unit runner for the pure domain, and Maestro (to verify in the tests ticket) for device-level evidence, all wired into a project-local verification skill and feature map.
- **Agent layer:** a short AGENTS.md (navigation only), `CODING_STANDARDS.md` for the reviewer, `GLOSSARY.md`, ADRs, a Stop hook running `check`, a PR template with door/blast-radius/evidence fields, and an RPI-style flow (or Pocock's to-spec → to-tickets → implement → code-review).

## 6. Caveats and open questions

- **These authors write about workflow and principles, not Expo or Firebase specifically.** Every "Check" line applying them to our stack is my inference, not their claim.
- **Is the "no human reads code" end state the goal?** Tan reports that most product code at her team no longer needs deep human review because the foundations are strong. Dex (wsff, 2026) argues we must still read at least some code, and the manifesto agrees (#17–18). The spec should pick a review policy explicitly. Suggestion: always human-review one-way doors and interfaces, and sample the rest.
- **Lauren Tan's X and Bluesky posts were not verified.** I couldn't read X or Bluesky directly, and poteto.fyi is an unofficial third-party compilation. I found no "noahs-ark" blog. Her gists from 2026-05 are PR screenshots or demos with no prose on agents. Her views here come from the talk transcript, pstack (cursor/plugins) and her own repos.
- **Talk quotes come from auto-generated transcripts**, lightly cleaned (e.g. "Graphbot"/"Grok Bot", "lit rules"→"lint rules"). Reported numbers (3,000 or 11,000 PRs a month, 0.5% reverts) are her claims and were not independently checked.
- **HumanLayer `.claude/commands` no longer exist at HEAD** (removed 2026-10-22). They were cited at commit 77c7fe99.
- **Some Pocock skills are in-progress** (`setup-ts-deep-modules`, `software-factory`) and may change. Pin by SHA if we vendor them.
- **@total-typescript/tsconfig and ts-reset haven't been released since 2024.** Copy the flags instead of depending on the packages, or accept that risk.
- **Not opened:** Matt Pocock's "codebases falling apart" video (cited by Dex), "9 Ways AI Coding Has Rewired My Brain", the AI Hero Day 4 "Feedback Loops" workshop (paywalled), and Dex's "No Vibes Allowed" and "Everything We Got Wrong About RPI" talks.

## 7. Sources (all accessed 2026-12-13)

**Dex Horthy / HumanLayer**
- No AI Slop manifesto gist: https://gist.github.com/dexhorthy/4cc96f01be5b1208519e75dad250a948
- 12-Factor Agents README: https://github.com/humanlayer/12-factor-agents
  - Factor 3: …/content/factor-03-own-your-context-window.md
  - Factor 9: …/content/factor-09-compact-errors.md
  - Factor 10: …/content/factor-10-small-focused-agents.md
- ace-fca.md: https://github.com/humanlayer/advanced-context-engineering-for-coding-agents/blob/main/ace-fca.md
- wsff.md: https://github.com/humanlayer/advanced-context-engineering-for-coding-agents/blob/main/wsff.md
- HumanLayer `.claude/commands` @77c7fe99: https://github.com/humanlayer/humanlayer/tree/77c7fe99ee2b5016f897437ef70c9726efc86092/.claude/commands (create_plan.md, implement_plan.md, research_codebase.md)
- HumanLayer `.claude/hooks` (HEAD): https://github.com/humanlayer/humanlayer/tree/main/.claude/hooks

**Matt Pocock**
- mattpocock/skills README: https://github.com/mattpocock/skills
- Engineering skills: codebase-design, DEEPENING.md, tdd, retro, improve-codebase-architecture under https://github.com/mattpocock/skills/tree/main/skills/engineering
- In-progress skills: setup-ts-deep-modules, software-factory under https://github.com/mattpocock/skills/tree/main/skills/in-progress
- setup-pre-commit: https://github.com/mattpocock/skills/tree/main/skills/misc/setup-pre-commit
- TSConfig Cheat Sheet: https://www.totaltypescript.com/tsconfig-cheat-sheet
- @total-typescript/tsconfig (1.0.4): https://github.com/total-typescript/tsconfig
- ts-reset (0.6.1): https://github.com/total-typescript/ts-reset and https://www.totaltypescript.com/ts-reset
- AI Hero, How To Make Codebases AI Agents Love: https://www.aihero.dev/how-to-make-codebases-ai-agents-love
- Fixing the PR Bottleneck (AIE Paris 2026), transcript via ai.engineer: https://ai.engineer/talks/LlgiOCmFG_w-fixing-pr-bottleneck

**Lauren Tan**
- All Code Is Slop (Except Mine) (AIE Code Summit 2026), transcript via ai.engineer: https://ai.engineer/talks/O_zcc6Xl12g-all-code-is-slop-except-mine
- pstack: https://github.com/cursor/plugins/tree/main/pstack (README, docs/guide/08-principles.md, skills/principle-*, no-comments, create-verification-skill)
- brainmaxxing: https://github.com/poteto/brainmaxxing
- verification-skill-example: https://github.com/poteto/verification-skill-example
- noodle: https://github.com/poteto/noodle
- how: https://github.com/poteto/how
- GitHub profile: https://github.com/poteto

**Other**
- cloudflare/oxlint-config: https://github.com/cloudflare/oxlint-config
