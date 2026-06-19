# Build-time Feature Flags & Tree-Shaking

## Where this appears in the codebase

- `packages/global.d.ts` — declares the compile-time constants (`:1-17`): `__DEV__`, `__TEST__`, `__BROWSER__`, `__GLOBAL__`, `__ESM_BUNDLER__`, `__ESM_BROWSER__`, `__CJS__`, `__SSR__`, `__VERSION__`, `__COMPAT__`, and the `__FEATURE_*` flags (`OPTIONS_API`, `PROD_DEVTOOLS`, `SUSPENSE`, `PROD_HYDRATION_MISMATCH_DETAILS`).
- `rollup.config.js` — `resolveDefine()` (`:170-217`) computes the string-replacement map per build format; `/*@__PURE__*/` annotation injection (`:225-231`); `treeshake: { moduleSideEffects: false }` (`:349-351`); the seven output formats (`:58-88`).
- `scripts/build.js` — orchestrates per-format production builds; `scripts/inline-enums.js` — rewrites `const enum`s into inlined literals to shrink output.
- `vitest.config.ts` — sets all flags `true` for tests (`:6-20`).
- Used **everywhere** in source as `if (__DEV__) { warn(...) }`, `if (__FEATURE_OPTIONS_API__) { applyOptions(...) }`, `if (__SSR__) { ... }`.

## Concept explained from first principles

A framework ships many features not every app uses: dev-only warnings, the Options API, SSR hydration code, compat shims, devtools hooks. If all of it lived in every production bundle, apps would pay (in bytes and parse time) for code they never run.

The solution is **dead-code elimination driven by build-time constants**. Instead of reading config at runtime (`if (config.dev)`), the code branches on *global identifiers* (`if (__DEV__)`) that have **no runtime existence**. At build time, the bundler textually replaces each identifier with a literal — `__DEV__` → `false` for production. Now `if (false) { warn(...) }` is provably unreachable, and a minifier deletes the branch entirely. The warning code, and anything only it referenced, vanishes from the output. Zero runtime cost, zero bytes.

**Tree-shaking** is the complementary mechanism: with ES modules and a promise that modules have **no side effects** (`moduleSideEffects: false`), the bundler can drop any *exported* function that the app never imports. Combined with `/*@__PURE__*/` annotations — which tell the minifier "this function call has no side effects, so if its result is unused, delete the call" — even top-level initialiser calls can be eliminated.

Together: feature flags strip *branches*; tree-shaking strips *unused exports*; pure annotations strip *unused calls*. The result is that a Vue app importing only what it uses pays only for what it uses.

## Mental model

Think of shipping a car with **every optional feature pre-installed but behind toggle switches wired at the factory**. For the economy trim, the factory hard-wires the "heated seats" switch to OFF (`__DEV__ = false`) — and because the wire is now permanently dead, the assembly line simply *doesn't install the heated-seat hardware at all* (dead-code elimination). Tree-shaking is the parallel rule: any part not connected to the drivetrain you actually ordered (your imports) is left off the truck. You receive a car with exactly the mass of the features you chose.

## How this codebase implements it

- **Declared, not defined.** `global.d.ts` declares the flags as ambient globals so TypeScript type-checks `if (__DEV__)`, but they never exist at runtime — the bundler must replace them. (Running unbuilt source would throw "`__DEV__` is not defined"; tests inject them via `vitest.config.ts`.)
- **Per-format resolution.** `resolveDefine()` (`rollup.config.js:170-217`) computes different replacements per build: e.g. `__SSR__` is `true` for all non-global builds; `__FEATURE_OPTIONS_API__` for *bundler* builds is left as the consumer-overridable `__VUE_OPTIONS_API__` (so app authors can strip the Options API via their bundler), while for browser/global builds it's hard-set.
- **Consumer-facing flags.** The `esm-bundler` build deliberately emits `__VUE_OPTIONS_API__` / `__VUE_PROD_DEVTOOLS__` / `__VUE_PROD_HYDRATION_MISMATCH_DETAILS__` as *unresolved* globals, documented for app bundlers (Vite sets sensible defaults) — pushing the final strip decision to the app build.
- **Pure annotations** (`:225-231`) prepend `/*@__PURE__*/` to calls like `createCompilerError(` in production browser builds so the minifier can drop them when unused.
- **`moduleSideEffects: false`** (`:349-351`) is the global promise that enables aggressive export elimination — the reason `import { ref } from 'vue'` doesn't drag in the compiler.
- **Enum inlining.** `scripts/inline-enums.js` converts `const enum` members to literal values at build time, so `ShapeFlags.ELEMENT` becomes `1` with no runtime enum object — smaller and faster.
- **Seven formats** (`:58-88`) — `global`/`esm-browser`/`esm-bundler`/`cjs` + `-runtime` variants — each with appropriate flags baked, so a `<script>` user, a Vite user, and a Node SSR user each get a tailored build.

**Tradeoffs:** source is littered with `if (__DEV__)` and the build matrix is complex (7 formats × dev/prod × flags). Unbuilt source isn't directly runnable. But the payoff — production bundles that contain *none* of the dev warnings, unused APIs, or optional features — is central to Vue's small footprint.

## What goes wrong in a rewrite

- **Runtime config instead of build constants** (`if (config.__DEV__)`) → the dead code *stays in the bundle*; you ship all warnings/features to production. The whole point is that the check is statically `false`.
- **Side-effectful module top-levels** → `moduleSideEffects: false` becomes a lie; the bundler keeps modules it could have dropped, or (worse) drops modules whose side effects you actually needed.
- **Missing `/*@__PURE__*/` on initialiser calls** → top-level `const x = makeThing()` is retained even when `x` is tree-shaken, because the minifier can't prove `makeThing()` is safe to drop.
- **Forgetting to inject flags in the test/dev environment** → `__DEV__ is not defined` ReferenceErrors. (Vitest config exists precisely to supply them.)
- **Hard-coding consumer flags** that should be consumer-overridable → app authors lose the ability to strip the Options API / devtools, inflating their bundles.
- **Leaving `const enum` un-inlined across module boundaries** under `isolatedModules` → broken or bloated output.

## Canonical reading list

- **Rollup documentation — "Tree-shaking" and the `treeshake` / `moduleSideEffects` options** (rollupjs.org). Read the tree-shaking guide and the `output.../#pure` annotation notes — this is the exact tooling Vue uses.
- **"Tree-shaking" — MDN + the webpack "Tree Shaking" guide** (webpack.js.org/guides/tree-shaking). The `sideEffects` package.json field section explains the contract from the consumer side.
- **Rich Harris — "Tree-shaking versus dead code elimination"** (blog post / "Rethinking reactivity" adjacent writing). The clearest articulation of the difference between the two, which this concept relies on.
- **Vue.js guide — "Optimizations" + the docs on `__VUE_OPTIONS_API__` / feature flags for bundlers** (vuejs.org, "Conditional Feature Flags"). The consumer-facing half of this design.
- **`@vue/babel-plugin-jsx` / terser docs on `/*@__PURE__*/`** (terser "Annotations" section). Read what the pure annotation actually licenses the minifier to do.

## Toy example

```js
// Demonstrating build-time dead-code elimination conceptually.
// SOURCE (what you write) — __DEV__ is a global with no runtime value:
function reactiveSet(obj, key, val) {
  obj[key] = val
  if (__DEV__) {
    // expensive validation + helpful warnings, dozens of lines...
    if (typeof key === 'symbol') console.warn('[warn] symbol key on reactive set:', key)
    validateInvariants(obj)
  }
  trigger(obj, key)
}

// ---- BUILD STEP 1: define-replace __DEV__ -> false (production) ----
// (Rollup @rollup/plugin-replace / esbuild `define`)
function reactiveSet_afterReplace(obj, key, val) {
  obj[key] = val
  if (false) {                       // statically unreachable
    if (typeof key === 'symbol') console.warn(/*...*/)
    validateInvariants(obj)
  }
  trigger(obj, key)
}

// ---- BUILD STEP 2: minifier deletes the dead branch ----
function reactiveSet_final(obj, key, val) {
  obj[key] = val
  trigger(obj, key)
}
// `validateInvariants` is now referenced by nobody -> tree-shaken away entirely.
// Production bundle contains ZERO of the dev warning code.

// Pure-annotation example: lets the minifier drop an unused top-level call.
const policy = /*@__PURE__*/ createTrustedTypesPolicy()  // dropped if `policy` unused

// What you must NOT do (runtime config keeps the dead code in the bundle):
function bad(obj, key, val) {
  if (config.dev) { /* this code SHIPS to production, just doesn't run */ }
}
```

The real system applies this across 7 build formats with per-format flag maps, consumer-overridable flags, `/*@__PURE__*/` injection, `moduleSideEffects:false`, and const-enum inlining.
