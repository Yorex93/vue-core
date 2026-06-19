# 01 — Architecture Analysis: Vue 3 Core (`vuejs/core`)

> Repository: `vuejs/core` @ `v3.5.38` (branch `main`, commit `325eb1d9a`)
> This document analyses the source as it exists on disk. Line numbers are accurate as of this checkout; treat them as anchors, not contracts — they drift across versions.

---

## 1.1 System Overview

### What problem does this solve?

Vue is a **progressive JavaScript framework for building user interfaces**. The core problem it solves is the *synchronisation problem*: keeping a tree of DOM nodes consistent with an ever-changing application state, **without** the developer manually issuing DOM mutations. The developer declares *what* the UI should look like as a function of state; Vue figures out *how* to mutate the DOM to get there efficiently.

This monorepo (`vuejs/core`) is the implementation of the framework itself — not an application built with it. It decomposes into three cooperating subsystems:

1. **Reactivity** (`packages/reactivity`) — tracks reads and writes to application state so that "what depends on what" is known automatically. This is the dependency-tracking engine.
2. **Runtime** (`packages/runtime-core`, `packages/runtime-dom`) — owns the virtual DOM, the diff/patch algorithm, the component lifecycle, and the scheduler that batches updates. This is the engine that turns reactive state changes into DOM mutations.
3. **Compiler** (`packages/compiler-core`, `-dom`, `-sfc`, `-ssr`) — an ahead-of-time optimising compiler that turns template syntax (`<div>{{ msg }}</div>`) into JavaScript render functions, annotated with optimisation hints (patch flags, block trees, static hoisting) that let the runtime skip work.

### Core responsibilities and boundaries

| Responsibility | Owner |
|---|---|
| Track state reads/writes | `@vue/reactivity` |
| Schedule & batch re-renders | `runtime-core/scheduler.ts` |
| Virtual DOM diff/patch | `runtime-core/renderer.ts` |
| Component lifecycle & instances | `runtime-core/component.ts` |
| Platform DOM operations | `runtime-dom/nodeOps.ts`, `modules/*` |
| Template → render function | `compiler-core` + `compiler-dom` |
| `.vue` SFC handling | `compiler-sfc` |
| String rendering for SSR | `server-renderer` + `compiler-ssr` |

### What is deliberately absent (delegated to caller/infrastructure)

- **Routing, state-management stores, data-fetching** — these are sibling libraries (`vue-router`, `pinia`), not in this repo. Vue core is intentionally a *rendering + reactivity* core.
- **Platform DOM specifics are abstracted out of the core renderer.** `runtime-core` never touches `document`. All DOM operations are injected through the `RendererOptions` interface (`renderer.ts:113-150`). This is what makes `runtime-test` and custom renderers possible.
- **Bundling/module-resolution** is delegated to the consumer's bundler (Vite/webpack/Rollup). The build emits multiple formats and lets feature flags be resolved by the bundler (`__VUE_OPTIONS_API__` etc.).
- **No async runtime/event loop of its own** — it piggybacks on the host's microtask queue (`Promise.resolve().then`) for scheduling (`scheduler.ts`).

---

## 1.2 Repository Structure & Key Paths

```
core/
├── packages/                      # published packages
│   ├── shared/                    # @vue/shared — zero-dep utilities & flag enums
│   │   └── src/
│   │       ├── general.ts         # isObject, camelize, hasChanged, extend, NOOP …
│   │       ├── shapeFlags.ts      # ShapeFlags enum (vnode type bits)
│   │       ├── patchFlags.ts      # PatchFlags enum (compiler→runtime optimisation hints)
│   │       └── slotFlags.ts       # SlotFlags enum
│   ├── reactivity/                # @vue/reactivity — standalone reactive system
│   │   └── src/
│   │       ├── dep.ts             # Dep, Link, targetMap, track/trigger, globalVersion
│   │       ├── effect.ts          # ReactiveEffect, batching, prepareDeps/cleanupDeps
│   │       ├── reactive.ts        # reactive(), proxy caches, createReactiveObject
│   │       ├── baseHandlers.ts    # Proxy traps for objects/arrays
│   │       ├── collectionHandlers.ts # Proxy traps for Map/Set/WeakMap/WeakSet
│   │       ├── ref.ts             # RefImpl, ref(), shallowRef(), customRef()
│   │       ├── computed.ts        # ComputedRefImpl
│   │       └── effectScope.ts     # EffectScope
│   ├── runtime-core/              # @vue/runtime-core — platform-agnostic runtime
│   │   └── src/
│   │       ├── renderer.ts        # ★ 2632 LOC — createRenderer, patch, diff, getSequence
│   │       ├── vnode.ts           # VNode shape, createVNode, block tree
│   │       ├── component.ts       # ComponentInternalInstance, setup
│   │       ├── componentRenderUtils.ts # renderComponentRoot, shouldUpdateComponent
│   │       ├── scheduler.ts       # job queue, flushJobs, nextTick
│   │       ├── apiCreateApp.ts    # createApp, app context
│   │       ├── apiWatch.ts        # watch / watchEffect
│   │       ├── apiLifecycle.ts    # onMounted etc.
│   │       └── components/        # KeepAlive, Teleport, Suspense, BaseTransition
│   ├── runtime-dom/               # @vue/runtime-dom — browser bindings
│   │   └── src/
│   │       ├── index.ts           # the actual createApp users call
│   │       ├── nodeOps.ts         # DOM implementation of RendererOptions
│   │       ├── patchProp.ts       # prop/attr dispatch
│   │       └── modules/           # class, style, events, props, attrs
│   ├── runtime-test/              # test renderer (records ops on JS objects)
│   ├── compiler-core/             # @vue/compiler-core — template → render fn
│   │   └── src/
│   │       ├── compile.ts         # baseCompile pipeline
│   │       ├── tokenizer.ts       # state-machine tokenizer
│   │       ├── parser.ts          # AST construction
│   │       ├── ast.ts             # NodeTypes & AST node interfaces
│   │       ├── transform.ts       # transform driver + context
│   │       ├── codegen.ts         # AST → JS source string
│   │       └── transforms/        # vIf, vFor, vOn, vBind, vSlot, transformElement…
│   ├── compiler-dom/              # DOM-specific transforms (v-html, v-model, v-show)
│   ├── compiler-ssr/              # SSR codegen (emits string-concatenation)
│   ├── compiler-sfc/              # .vue parser + <script setup> compiler
│   ├── server-renderer/           # renderToString & streaming
│   ├── vue/                       # ★ the "full build" facade users install
│   └── vue-compat/                # Vue 2 migration build
├── packages-private/              # not published
│   ├── sfc-playground/            # play.vuejs.org
│   ├── template-explorer/         # compiler output explorer
│   ├── dts-test/  dts-built-test/ # type-level tests
│   └── benchmark/                 # perf benchmarks
├── scripts/                       # build.js, dev.js, release.js, aliases.js, inline-enums.js
├── rollup.config.js               # production build config (7 output formats)
├── rollup.dts.config.js           # type-declaration bundling
├── vitest.config.ts               # test projects (unit, e2e, e2e-browser)
└── pnpm-workspace.yaml            # monorepo wiring + dependency catalog
```

### Entry points

- **For users:** `packages/vue/src/index.ts` — the full build, re-exports `runtime-dom` + the runtime compiler.
- **For the runtime:** `runtime-dom/src/index.ts` `createApp` → `apiCreateApp.ts` `createAppAPI` → `renderer.ts` `baseCreateRenderer`.
- **For the compiler:** `compiler-dom/src/index.ts` `compile()` → `compiler-core/src/compile.ts` `baseCompile()`.

### Configuration flow

Build-time configuration is a set of **global constants** (`packages/global.d.ts:1-17`): `__DEV__`, `__BROWSER__`, `__SSR__`, `__FEATURE_OPTIONS_API__`, etc. These are *string-replaced* at build time by Rollup (`rollup.config.js:170-217` `resolveDefine()`), enabling dead-code elimination. There is no runtime config file; the "configuration" is the chosen build format plus bundler-injected feature flags.

---

## 1.3 Data Modelling

Vue's "domain entities" are runtime data structures, not database rows. Three families dominate.

### 1.3a Reactivity graph: `Dep` ⇄ `Link` ⇄ `Subscriber`

This is the most important data model in the codebase. It is a **bipartite, doubly-linked graph** introduced in the 3.5 rewrite.

- **`Dep`** (`reactivity/src/dep.ts:67`) — represents one reactive "cell" (a property of a reactive object, or a ref/computed's value). Fields: `version` (line 68, bumped on every change), `activeLink` (line 72, cached link to the currently-running subscriber), `subs`/`subsHead` (lines 77/83, tail/head of its subscriber list).
- **`Link`** (`dep.ts:32-62`) — the *edge* connecting one `Dep` to one `Subscriber`. Crucially it is a node in **two** intrusive doubly-linked lists simultaneously (lines 44-47): `nextDep`/`prevDep` thread it through the subscriber's dependency list, while `nextSub`/`prevSub` thread it through the dep's subscriber list. It carries a `version` (line 39) used for the dirty-check.
- **`Subscriber`** (`effect.ts:58-83`) — interface implemented by both `ReactiveEffect` and `ComputedRefImpl`. Owns `deps`/`depsTail` (head/tail of *its* dependency list).

The global registry tying it to user objects is `targetMap: WeakMap<object, Map<key, Dep>>` (`dep.ts:234-240`) — a three-level structure: object → property key → Dep. The `WeakMap` is what allows reactive objects to be garbage-collected.

### 1.3b VNode tree (the virtual DOM)

`VNode` (`vnode.ts:161-258`) is the in-memory wire format describing desired DOM. Key fields: `type`, `props`, `key`, `ref`, `children`, `el` (the *mounted* host node — the link between virtual and real), `shapeFlag` (a bitfield categorising the vnode, see `shapeFlags.ts`), `patchFlag` (compiler hint, see `patchFlags.ts`), and `dynamicChildren` (the **block tree** — a flat list of only the vnodes that can change).

State representation differs by stage:
- **In template (source):** text string.
- **In compiler:** AST (`ast.ts` `NodeTypes`).
- **In runtime (memory):** VNode objects.
- **On wire (SSR):** HTML strings (no vnodes survive serialisation — there is no client-recoverable vnode payload; hydration re-runs render and walks existing DOM).

### 1.3c Component instance

`ComponentInternalInstance` (`component.ts:326-608`) is the long-lived runtime record for a mounted component: `uid`, `type`, `vnode`/`subTree`/`next`, `props`/`attrs`/`slots`/`setupState`, the render `effect`, and lifecycle-hook arrays (`bm`, `m`, `bu`, `u`, `bum`, `um`…, lines 519-579). It is *not* the public `this` — that is a `Proxy` wrapping `instance.ctx`.

### Schema evolution / impedance mismatches

- **Options API ⇄ Composition API:** two authoring models normalised onto one instance. `applyOptions` (in `componentOptions.ts`) maps `data`/`methods`/`computed` onto the same instance that `setup()` populates — an internal impedance mismatch handled by merge logic.
- **Refs in templates auto-unwrap** but refs in raw JS do not — a deliberate ergonomic mismatch (`baseHandlers.ts` get-trap unwraps refs when accessed as reactive properties).
- **Props normalisation:** declared props can be array, object, or absent; all are normalised and *cached* per component in `AppContext.propsCache` (`apiCreateApp.ts:190`).

---

## 1.4 Core Algorithms & Data Structures

### 1.4a Longest Increasing Subsequence (LIS) — keyed list reconciliation

The crown-jewel algorithm. `getSequence(arr)` at **`renderer.ts:2559`** computes the longest increasing subsequence in **O(n log n)** via patience-sorting with binary search, plus a predecessor array `p` for backtracking. It is used inside `patchKeyedChildren` (`renderer.ts:1797`) to determine the *minimum set of DOM moves* needed to reorder keyed children: nodes already part of the LIS stay put; only nodes outside it are moved. This converts the naive O(n) move count into "move only what must move."

The five-step keyed diff (`patchKeyedChildren`, `renderer.ts:1797-2039`):
1. **Sync from start** (1813-1837) — patch matching prefix.
2. **Sync from end** (1839-1864) — patch matching suffix.
3. **Mount new** (1866-1894) — old exhausted, mount the remaining new nodes.
4. **Unmount old** (1896-1908) — new exhausted, remove remaining old nodes.
5. **Unknown middle** (1910-2038) — build `keyToNewIndexMap`, fill `newIndexToOldIndexMap`, detect `moved`, run `getSequence`, then walk **backwards** mounting/moving so that already-placed nodes serve as stable anchors.

Complexity: **O(n)** for the common prefix/suffix cases (steps 1-4), **O(n log n)** only when reordering is detected.

### 1.4b Doubly-linked dependency lists + version numbers

The reactivity dirty-check (`isDirty`, `effect.ts:353-370`) is O(deps) but each check is a single integer comparison (`link.dep.version !== link.version`). The 3.5 redesign replaced Set-based dep tracking with intrusive doubly-linked lists so that **adding and removing a dependency is O(1)** and requires no allocation churn (links are reused across runs via `activeLink`/`prevActiveLink`). The `prepareDeps`/`cleanupDeps` cycle (`effect.ts:312-351`) marks all links `version = -1` before a run, syncs accessed ones, and prunes the still-`-1` survivors afterward — a mark-and-sweep over the dep list.

The `globalVersion` counter (`dep.ts:19`, bumped on every trigger at `dep.ts:169`) gives computed a **global fast-path**: if nothing anywhere has changed since the computed was last evaluated, `refreshComputed` (`effect.ts:387-390`) returns immediately without walking any deps.

### 1.4c Binary-search job insertion (scheduler)

`queueJob` (`scheduler.ts:99`) keeps the job queue sorted by `id` using `findInsertionIndex` (`scheduler.ts:78-97`), a binary search — O(log n) insertion. Sorted order guarantees **parent components flush before children** (parents have smaller `uid`), which avoids redundant child renders when a parent update would re-render the child anyway.

### 1.4d Bitfield flags

`ShapeFlags`, `PatchFlags`, `SlotFlags`, `EffectFlags`, `SchedulerJobFlags` are all bitfields. Type checks become single bitwise-AND operations (`vnode.shapeFlag & ShapeFlags.COMPONENT`). This is both a space optimisation (one integer vs many booleans) and a speed optimisation (branch on a mask).

---

## 1.5 System & Component Design

### Component diagram (data flow)

```
        ┌─────────────────────────────────────────────────────────────┐
        │  Template (string)  ──compiler──▶  render(_ctx,_cache){…}     │
        └─────────────────────────────────────────────────────────────┘
                                       │ produces VNodes
                                       ▼
   ┌───────────────┐  track/trigger  ┌──────────────┐  queueJob   ┌────────────┐
   │  @vue/        │◀───────────────▶│ ReactiveEffect│────────────▶│ scheduler  │
   │  reactivity   │   (Dep/Link)    │ (render effect)│            │ (microtask)│
   └───────────────┘                 └──────┬───────┘             └─────┬──────┘
                                            │ componentUpdateFn          │ flushJobs
                                            ▼                            ▼
                                   ┌─────────────────────────────────────────┐
                                   │  renderer.ts  patch() / diff (LIS)       │
                                   └──────────────────┬──────────────────────┘
                                                      │ RendererOptions (nodeOps)
                                                      ▼
                            ┌──────────────┐   ┌──────────────┐   ┌──────────────┐
                            │ runtime-dom  │   │ runtime-test │   │ custom render │
                            └──────────────┘   └──────────────┘   └──────────────┘
```

### Concurrency model & synchronisation points

JavaScript is single-threaded; there are no threads or locks. "Concurrency" here means **temporal batching on the microtask queue**:

- A reactive write triggers an effect → the effect's `scheduler` calls `queueJob` (`renderer.ts:1597-1610` wires `effect.scheduler = () => queueJob(job)`).
- `queueFlush` schedules `flushJobs` once, via `Promise.resolve().then` (`scheduler.ts`). Many synchronous mutations collapse into a single flush.
- The **batch depth** counter (`effect.ts:247-310`, `startBatch`/`endBatch`) is the reactivity-layer synchronisation point: notifications are buffered until the outermost batch closes, so a subscriber is notified at most once per batch.

The two synchronisation "fences" are: (1) the batch depth in reactivity, (2) the microtask flush in the scheduler. `nextTick()` (`scheduler.ts:56-67`) is the public hook to await the fence.

### Request/job lifecycle (a render)

1. Reactive read during render registers a `Link` (`Dep.track`, `dep.ts:108`).
2. Reactive write bumps `Dep.version` + `globalVersion`, calls `Dep.notify` (`dep.ts:167-204`).
3. `notify` batches the subscriber; `endBatch` triggers it.
4. The render effect's scheduler enqueues the component job (`queueJob`).
5. `flushJobs` (`scheduler.ts:214`) runs jobs parent→child; pre-flush watchers first, post-flush callbacks (mounted/updated) after.
6. `componentUpdateFn` (`renderer.ts:1315`) re-renders the subtree and calls `patch(prevTree, nextTree)`.
7. `patch` diffs and issues `nodeOps` mutations.

### Decomposition style

**Layered + dependency-injected.** `shared` (leaf) → `reactivity` → `runtime-core` → `runtime-dom`. The compiler family is a parallel stack. The key inversion: `runtime-core` depends on an *interface* (`RendererOptions`), not a DOM, so platform code is injected at `createRenderer` time — a textbook dependency-inversion / strategy pattern.

---

## 1.6 External Dependencies & Integrations

Runtime dependencies are deliberately minimal. The published `vue` package's runtime depends only on its own `@vue/*` workspace packages.

| Dependency | Used by | Why / failure mode |
|---|---|---|
| `@babel/parser`, `@babel/types` | `compiler-sfc`, `compiler-core` (expression transform) | Parse JS expressions inside templates and `<script setup>`. Build/dev-time only; not in the runtime bundle. |
| `estree-walker` | compiler | Walk the Babel AST for identifier prefixing. |
| `magic-string` | `compiler-sfc` | Source-map-preserving string edits during SFC compile. |
| `source-map-js` | `codegen.ts` | Generate render-function source maps. |
| `entities` | `tokenizer.ts` | HTML entity decoding during parse. |
| `postcss` (+ selector/modules plugins) | `compiler-sfc` style compile | Scoped CSS, CSS modules. |

Integration boundaries are abstracted at three seams: (1) `RendererOptions` (DOM vs test vs custom), (2) the compiler's `NodeTransform`/`DirectiveTransform` plugin interfaces (`transform.ts:48-63`), and (3) feature-flag globals that let bundlers strip whole features. There are **no external network services**; failure modes are programming errors (caught and surfaced via `errorHandling.ts`), not I/O failures.

Why Babel over the TypeScript compiler or a hand-rolled JS parser: Babel offers a battle-tested, plugin-rich JS/TS/JSX parser that the SFC compiler needs for `<script setup>` macro analysis; rolling one would be enormous surface area for marginal gain. The *template* parser, by contrast, **is** hand-rolled (`tokenizer.ts`) because HTML parsing is performance-critical and Babel cannot parse templates.

---

## 1.7 Performance Characteristics

### Hot paths

1. **`patch()` / `patchKeyedChildren`** (`renderer.ts:379`, `:1797`) — runs on every update. Optimised by the **block tree**: `patchBlockChildren` (`renderer.ts:968`) iterates only `dynamicChildren` (vnodes with a non-zero `patchFlag`), skipping static subtrees entirely. This is the single biggest runtime win and is *enabled by the compiler*.
2. **Reactivity dirty-check** (`isDirty`, `effect.ts:353`) — runs whenever an effect might re-run. Optimised by version-number comparison + `globalVersion` short-circuit.
3. **`renderComponentRoot`** (`componentRenderUtils.ts:52`) — executes the user render function.

### Optimisation techniques baked in

- **Compiler-driven patch flags** — runtime trusts compiler hints to skip diffing (`patchElement`, `renderer.ts:903-957` branches on CLASS/STYLE/PROPS/TEXT bits).
- **Static hoisting & caching** (`transforms/cacheStatic.ts`) — constant vnodes created once at module scope, never re-created or diffed (`PatchFlags.CACHED = -1`).
- **Static stringification** (`compiler-dom/transforms/stringifyStatic.ts`) — runs of static elements become a single `innerHTML` string.
- **Cached string transforms** — `camelize`/`hyphenate`/`capitalize` memoise (`shared/general.ts:104-128`).
- **`shouldUpdateComponent`** (`componentRenderUtils.ts:371`) — skips child re-render when props provably unchanged.
- **`/*@__PURE__*/` annotations + `moduleSideEffects: false`** (`rollup.config.js:225-231, 349-351`) — enable bundler tree-shaking so unused features cost zero bytes.

### Scale assumptions

The design assumes **deep but not pathological** component trees and lists, in a single-threaded browser tab. The LIS algorithm assumes keyed lists are usually *mostly sorted* (common prefix/suffix steps handle the typical append/prepend case in O(n) before ever computing LIS). Reactivity assumes the dependency graph is sparse per-effect.

### Benchmarking/profiling tooling

`packages-private/benchmark/` plus `pnpm bench` / `bench-compare` (`package.json`) using `vitest bench`, with results written to `temp/bench.json`. There is also a `size` script suite measuring bundle size per build, and `__FEATURE_PROD_DEVTOOLS__` for production profiling hooks.

---

## 1.8 Observability & Operability

Vue is a library, not a service — "observability" means **developer-facing diagnostics**, not ops telemetry.

- **Logging:** `warn()` (`runtime-core/src/warning.ts`) emits component-stack-annotated warnings, gated entirely behind `__DEV__` so production bundles contain none. The compiler has a parallel `createCompilerError` system (`compiler-core/src/errors.ts`).
- **"Metrics":** `__FEATURE_PROD_DEVTOOLS__` and the devtools hook (`devtools.ts`) expose component timing and a component tree to the Vue Devtools browser extension. `app.config.performance` toggles `performance.mark/measure` instrumentation around render/patch.
- **Tracing:** dev-only `onTrack`/`onTrigger` effect hooks (`dep.ts:176-191`) let developers see exactly which dep caused a re-run.
- **Error propagation:** `callWithErrorHandling` / `callWithAsyncErrorHandling` (`errorHandling.ts`) funnel all user-code invocations through `handleError`, which walks the component parent chain calling `errorCaptured` hooks, finally hitting `app.config.errorHandler`. This is the framework's circuit for not letting one component's throw kill the whole app.
- **Health/admin endpoints:** none — N/A for a UI library.

**Operator (i.e. app-developer) watchlist:** recursive-update warnings (`flushJobs`/`checkRecursiveUpdates`), hydration-mismatch warnings (SSR), unhandled errors reaching `app.config.errorHandler`, and memory growth from un-stopped effects/watchers (the `EffectScope` is the mitigation).

---

## 1.9 Resilience & Error Handling

- **Error containment:** every user callback (lifecycle hooks, watchers, event handlers, render) is wrapped (`errorHandling.ts`). A throw in one component is caught and offered to ancestor `errorCaptured` hooks before reaching the global handler — partial failure does not necessarily tear down the whole tree.
- **Scheduler resilience:** `flushJobs` catches per-job errors and *continues* the queue (`scheduler.ts:238-242`), then surfaces them; the batch loop in `endBatch` similarly catches, continues, and rethrows at the end (`effect.ts:290-309`) so one bad subscriber doesn't strand the rest.
- **Recursion guard:** `checkRecursiveUpdates` (dev) detects infinite update loops (effect that triggers itself) and aborts with a warning rather than hanging.
- **No retries/timeouts/circuit-breakers/rate-limits** in the classic distributed-systems sense — there is no I/O to retry. The closest analogues are: `Suspense` (await async setup, show fallback) and async-component error/loading/timeout states (`defineAsyncComponent` supports `errorComponent`, `loadingComponent`, `timeout`).
- **Durable vs lossy:** nothing is persisted; all state is in-memory and lost on reload. SSR output (HTML string) is the only externally-durable artefact, and hydration is the recovery path — with hydration-mismatch detection to flag divergence.

---

## 1.10 Security Posture

- **AuthN/AuthZ:** none — out of scope for a rendering library.
- **Primary attack surface = XSS.** Vue escapes text interpolation by default (text vnodes set `textContent`, not `innerHTML`). The dangerous escape hatches are `v-html` (`compiler-dom/transforms/vHtml.ts` → `innerHTML`) and SSR string interpolation (`shared/escapeHtml.ts` is the guard). `v-html` content is the developer's responsibility; the framework does not sanitise.
- **Trusted Types:** `runtime-dom/nodeOps.ts:1-35` and `modules/props.ts` integrate with the browser Trusted Types API for CSP-compliant `innerHTML` assignment when a policy exists — a notable hardening.
- **Template injection:** compiling *user-supplied* templates at runtime (the full build's runtime compiler) is effectively `eval`; the docs warn against it. The recommended posture is compile-ahead-of-time (runtime-only build) so no user string reaches code generation.
- **`SECURITY.md`** documents the disclosure process. Under-hardened by nature: anything routed through `v-html`, dynamic `:href`/`:src`, or runtime template compilation.

---

## 1.11 Testing Strategy

Defined in `vitest.config.ts` (5 projects):

- **`unit`** (`:52-63`) — pure logic, threads pool, excludes DOM-needing packages.
- **`unit-jsdom`** (`:74-81`) — `vue`/`runtime-dom`/`vue-compat` under jsdom.
- **`unit-gc`** (`:65-72`) — server-renderer memory test with `--expose-gc` in a forked process.
- **`e2e`** (`:83-94`) — jsdom end-to-end.
- **`e2e-browser`** (`:96-113`) — real Chromium via Playwright, reserved for `Transition`/`TransitionGroup` (which need real CSS transitions).

**Test doubles:** the headline one is `packages/runtime-test` — a full alternate renderer (`nodeOps.ts`) that records operations (`NodeOpTypes`: CREATE/INSERT/REMOVE/SET_TEXT/PATCH) against plain JS objects, letting `runtime-core` be tested with **zero DOM** and with op-level assertions. This *is* the proof that the renderer is platform-agnostic.

**Type tests:** `packages-private/dts-test` and `dts-built-test` compile-check the public type surface — Vue's types are part of its contract, so they are tested as code.

All tests run with every feature flag `true` (`vitest.config.ts:6-20`).

**Notably untested / by-design gaps:** real-browser behaviour beyond transitions is approximated by jsdom; production-mode dead-code paths (`__DEV__ === false`) are largely exercised only indirectly; visual rendering is not asserted (op-logs and DOM structure stand in).

---

## 1.12 Architectural Tradeoffs & Design Decisions

**1. Compiler-informed runtime (block tree + patch flags).**
*Alternatives:* pure runtime VDOM (React-style, diff everything) or no-VDOM fine-grained (Svelte-style, compile to direct DOM ops).
*Chosen:* a hybrid — keep a VDOM for flexibility (render functions, JSX still work) but let the compiler annotate it so the runtime can skip the static majority.
*Cost:* two coupled subsystems that must agree on `PatchFlags`/`ShapeFlags` semantics; render functions written by hand (no compiler) forfeit the optimisation and hit the `BAIL` path. Significant complexity in `vnode.ts` block tracking + `transformElement`.

**2. Proxy-based reactivity (Vue 3) replacing `Object.defineProperty` (Vue 2).**
*Alternatives:* getter/setter defineProperty (Vue 2), signals as explicit `.value` everywhere (no deep reactivity), compiler-tracked dependencies.
*Chosen:* ES `Proxy` for transparent deep reactivity on objects/arrays/collections.
*Cost:* requires IE11-incompatible Proxy; the ref/reactive duality (`.value` vs transparent) is a persistent source of user confusion; collection types need a whole separate handler file (`collectionHandlers.ts`).

**3. The 3.5 doubly-linked-list reactivity rewrite.**
*Alternatives:* keep the Set-of-deps model from early Vue 3.
*Chosen:* intrusive doubly-linked `Link` nodes with version numbers and link reuse.
*Cost:* `dep.ts`/`effect.ts` are now subtle and hard to read (pointer surgery, `version = -1` sentinels, batch queues). The payoff is markedly less GC pressure and faster dirty-checks — a deliberate readability-for-speed trade.

**4. Microtask batching scheduler decoupled from reactivity.**
*Alternatives:* synchronous re-render on every state change; `requestAnimationFrame`-driven.
*Chosen:* dedup + sort jobs, flush once per microtask via `effect.scheduler` injection.
*Cost:* the "I changed state but the DOM isn't updated yet" surprise, solved by `nextTick`. Ordering rules (pre/post-flush, parent-before-child) add real complexity to `scheduler.ts`.

**5. Monorepo with many small published packages.**
*Alternatives:* one `vue` package.
*Chosen:* `@vue/reactivity`, `@vue/runtime-core`, etc. independently consumable.
*Cost:* build-orchestration complexity (`scripts/build.js`, 7 formats), workspace dependency management, and a facade package (`vue`) to reassemble the pieces — but it enables custom renderers and standalone reactivity.

**Signs of age/debt:** the Options API (`__FEATURE_OPTIONS_API__`) and `vue-compat` carry Vue 2 weight purely for migration. The `with(_ctx){}` codegen path in function-mode (`codegen.ts:338-340`) exists only for the CSP-unfriendly runtime-compile-in-browser case.

**What I'd change starting fresh:** lean harder toward compile-time (fewer runtime VDOM branches), unify ref/reactive ergonomics, and drop Options API from core.

---

## 1.13 Portability Assessment

If reimplementing in another language (e.g. Rust/Go/Swift for a native renderer):

**Language/runtime-specific pieces that won't port directly:**
- **`Proxy`** (`baseHandlers.ts`, `collectionHandlers.ts`) — JS-specific transparent interception. In a language without Proxy you must make reactivity *explicit* (signal types with `.get()`/`.set()`), like SolidJS or the Rust `leptos` model. This is the single biggest semantic gap.
- **Prototype/`with` codegen** (`codegen.ts`) — relies on JS scope semantics; a port emits idiomatic field access instead.
- **`WeakMap`/`WeakRef`** for `targetMap` GC behaviour — needs the target language's weak-reference story; otherwise reactive objects leak.
- **Microtask queue** (`Promise.resolve().then`) — replace with the host's event loop / run-loop.
- **Babel-based expression parsing** — replace with the target's JS parser or restrict template expression syntax.

**Implicit contracts to make explicit in a rewrite:**
- The compiler↔runtime `PatchFlags`/`ShapeFlags` contract (currently shared via `@vue/shared` enums) must become a versioned, documented protocol.
- "Refs auto-unwrap in templates but not in JS" — must be an explicit rule.
- Parent-before-child flush ordering by `uid` — make the ordering invariant explicit, not an emergent property of monotonic ids.

**Recommended incremental implementation order:**
1. `shared` flag enums + utilities (no dependencies).
2. **Reactivity** (`Dep`/`Link`/`effect`/`ref`/`computed`) — standalone, fully testable in isolation. *Build this first; everything depends on its semantics.*
3. **VNode + a trivial renderer** against a test/log backend (mirror `runtime-test`).
4. **Diff/patch** including `getSequence` LIS.
5. **Component instance + scheduler** (wire reactivity → render effect).
6. **Compiler** (parse → transform → codegen) — last, because the runtime must exist to be a compile target; start with an unoptimised codegen, add patch-flags/blocks/hoisting as optimisations.
7. Platform bindings (DOM) and SSR.

---

## 1.13b Infrastructure & Deployment

**This is a library, not a deployed service — there is no production infrastructure to document.** No Terraform, Helm, k8s manifests, or runtime Dockerfiles. The "deployment" is npm publication.

The meaningful "infra" is the **build & release pipeline**:
- **Build:** Rollup (`rollup.config.js`) emits 7 formats (`esm-bundler`, `esm-browser`, `cjs`, `global`, plus `-runtime` variants — see `rollup.config.js:58-88`). `scripts/build.js` parallelises across CPUs; `scripts/dev.js` uses esbuild for fast watch. `scripts/inline-enums.js` rewrites TS enums to literals to shrink bundles.
- **CI gates (`.github/workflows/test.yml`):** merges are gated on `unit-test` (Linux), `unit-test-windows` (compiler + server-renderer subset), `e2e-test` (incl. a tree-shaking-size verification), and `lint-and-test-dts` (ESLint + Prettier check + `tsc` + type tests). `ci.yml` additionally publishes per-PR continuous releases via `pkg-pr-new`.
- **Release (`scripts/release.js`):** version bump → build (with types) → publish all `@vue/*` packages, publishing `vue` **last** so internal deps resolve; resumable per the recent commit history.
- **Local dev:** `pnpm i` (pnpm enforced via `only-allow`), then `pnpm dev` / `pnpm dev-sfc` (SFC playground via Vite) / `pnpm test`. No docker-compose/devcontainer needed — it's a Node + pnpm toolchain.

What the pipeline reveals: the matrix (Windows + Linux, jsdom + real Chromium, type-level tests, bundle-size checks) signals that **cross-platform correctness, bundle size, and the public type contract are first-class release criteria** — appropriate for a library shipped to millions of downstream builds.

---

## 1.14 Notable Code Patterns & Idioms

- **Dependency injection via factory closure:** `baseCreateRenderer(options)` (`renderer.ts:335`) closes over injected `nodeOps`; every internal function is defined inside the closure. This is *the* structural pattern of the runtime.
- **Intrusive linked lists:** nodes (`Link`) carry their own list pointers rather than living in container structures — avoids allocation, enables O(1) splice.
- **Bitfield enums everywhere** (`ShapeFlags`, `PatchFlags`, `EffectFlags`, `SchedulerJobFlags`) — checked with `flag & MASK`.
- **Sentinel symbols as keys:** `ReactiveFlags` (`__v_isReactive`, `__v_raw`…) stash metadata on proxied objects without colliding with user keys.
- **`__DEV__`-gated everything:** dev-only warnings/checks are wrapped so they vanish in production via dead-code elimination — write `if (__DEV__) { ... }`, never a runtime config check.
- **Plugin transform pipeline:** the compiler's `NodeTransform`/`DirectiveTransform` (`transform.ts:48-63`) with enter/exit (post-order) callbacks (`traverseNode`, `transform.ts:425-486`) — a visitor pattern.
- **Caching via `WeakMap` keyed on the user object:** `targetMap`, proxy caches (`reactive.ts:26-34`), `optionsCache`/`propsCache`/`emitsCache` (`apiCreateApp.ts:185-195`).
- **Convention:** internal/private fields prefixed `_`; effects/instances carry `flags` integers; "host" prefix (`hostCreateElement`) marks injected platform ops.

**What TODO/FIXME reveal:** scattered `// TODO` markers cluster around compat-layer edge cases, SSR hydration corner cases, and Suspense — the genuinely hard, still-evolving areas. The Options API and `vue-compat` are explicitly framed as legacy-support surface, signalling the intended long-term direction is Composition-API + compile-time.

---

*End of Document 1.*
