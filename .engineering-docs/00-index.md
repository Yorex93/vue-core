# Engineering Docs Index — Vue 3 Core (`vuejs/core` @ v3.5.38)

## What this is

This folder is a self-contained curriculum for understanding the Vue 3 core monorepo deeply enough to **reimplement it in another language**. It starts with a top-down architecture analysis (`01-architecture.md`), then drills into the 14 technical concepts the codebase genuinely depends on — one document per concept, each explaining the idea from first principles, how *this* codebase implements it (with file/line citations), the failure modes a reimplementation hits, a curated reading list, and an isolated toy example. Read `01` first for the map; use the concept docs as deep-dives, in roughly the order below; use this index as the study plan.

## Document map

| File | Topic | One-line summary |
|---|---|---|
| [01-architecture.md](01-architecture.md) | Architecture analysis | System overview, structure, data models, algorithms, tradeoffs, and portability for the whole monorepo. |
| [02-concept-proxy-based-reactive-tracking.md](02-concept-proxy-based-reactive-tracking.md) | Proxy reactivity | ES `Proxy` traps + track/trigger give transparent, deep dependency tracking without manual subscriptions. |
| [03-concept-dependency-graph-dep-link-subscriber.md](03-concept-dependency-graph-dep-link-subscriber.md) | Dep/Link/Subscriber graph | The 3.5 intrusive doubly-linked-list dependency graph with O(1) edge insertion/removal. |
| [04-concept-version-numbers-and-dirty-checking.md](04-concept-version-numbers-and-dirty-checking.md) | Version dirty-checking | Integer-version comparison + `globalVersion` fast-path make staleness checks nearly free. |
| [05-concept-lazy-computed-evaluation.md](05-concept-lazy-computed-evaluation.md) | Lazy computeds | Pull-based, memoised derivation that recomputes only on read after a dependency changes. |
| [06-concept-batching-and-the-scheduler.md](06-concept-batching-and-the-scheduler.md) | Batching & scheduler | Two-level batching + microtask job queue collapse many mutations into one ordered DOM flush. |
| [07-concept-virtual-dom-and-the-vnode-model.md](07-concept-virtual-dom-and-the-vnode-model.md) | Virtual DOM / VNode | The VNode object model, shapeFlags, and the `el` link tying virtual nodes to real DOM. |
| [08-concept-diffing-and-longest-increasing-subsequence.md](08-concept-diffing-and-longest-increasing-subsequence.md) | Diffing & LIS | The five-step keyed children diff and the O(n log n) LIS that minimises DOM moves. |
| [09-concept-patch-flags-block-trees-and-static-hoisting.md](09-concept-patch-flags-block-trees-and-static-hoisting.md) | Patch flags & blocks | Compiler hints make update cost proportional to dynamic bindings, not template size. |
| [10-concept-compiler-pipeline-parse-transform-generate.md](10-concept-compiler-pipeline-parse-transform-generate.md) | Compiler pipeline | The three-stage template compiler and its visitor-style transform plugin architecture. |
| [11-concept-component-instance-and-lifecycle.md](11-concept-component-instance-and-lifecycle.md) | Component lifecycle | The instance record and the render-effect seam joining reactivity, scheduling, and patching. |
| [12-concept-renderer-abstraction-dependency-injection.md](12-concept-renderer-abstraction-dependency-injection.md) | Renderer abstraction | Injected `RendererOptions` keep the diff engine platform-agnostic (DOM, test, SSR, custom). |
| [13-concept-effect-scopes.md](13-concept-effect-scopes.md) | Effect scopes | Grouped, hierarchical disposal of effects that makes component unmount leak-free. |
| [14-concept-build-time-feature-flags-and-tree-shaking.md](14-concept-build-time-feature-flags-and-tree-shaking.md) | Flags & tree-shaking | Build-time constants + pure annotations strip unused code from production bundles. |
| [15-concept-bitfield-flags.md](15-concept-bitfield-flags.md) | Bitfield flags | Packing many booleans into one integer for cheap single-op checks on hot paths. |

## Learning roadmap

The fastest route to a working reimplementation follows the **dependency order** of the system itself (see `01-architecture.md §1.13`): shared utilities → reactivity → virtual DOM + renderer → component model → scheduler → compiler → build tooling. Within that, concepts are grouped into five themes below, ordered most-foundational to most-advanced for this codebase. "Essential" = on the critical path to a minimal working reimplementation; "Supplementary" = deepens understanding or covers an optional/optimisation feature.

### Theme 1 — Reactivity foundations (concepts 02, 03, 04, 05, 13)

*Illuminates:* `packages/reactivity/*` and `01-architecture.md §1.3a, §1.4b`. This is the part you must build first and get exactly right; everything else consumes it.

| Resource | Concept | Part of codebase | Time | Priority |
|---|---|---|---|---|
| MDN "Proxy" & "Reflect" reference | 02 | `baseHandlers.ts`, `reactive.ts` | 2 h | Essential |
| Vue guide "Reactivity in Depth" | 02, 04, 05 | reactivity pkg | 2 h | Essential |
| `dep.ts:34-54` version-protocol comment | 04 | `dep.ts`, `effect.ts` | 1 h | Essential |
| vuejs/core PR #10397 (linked-list reactivity) | 03 | `dep.ts`, `effect.ts` | 2 h | Essential |
| CLRS §10.2 "Linked Lists" | 03 | `Link`/`Dep` | 1.5 h | Essential |
| SolidJS docs: reactivity + `createMemo` | 04, 05 | `computed.ts` | 1.5 h | Supplementary |
| Knockout "pure computed observables" | 05 | `computed.ts` | 0.5 h | Supplementary |
| Vue RFC #41 "Effect Scope" | 13 | `effectScope.ts` | 1 h | Essential |
| cppreference RAII / ownership primer | 13 | `effectScope.ts` | 0.5 h | Supplementary |
| Bainomugisha et al., "A Survey on Reactive Programming" §3 | 04 | dirty-check correctness | 2 h | Supplementary |

### Theme 2 — Rendering & the virtual DOM (concepts 07, 08, 12)

*Illuminates:* `runtime-core/renderer.ts`, `vnode.ts`, `runtime-dom`, `runtime-test`, and `01-architecture.md §1.4a, §1.5`.

| Resource | Concept | Part of codebase | Time | Priority |
|---|---|---|---|---|
| Jason Yu "Building a Virtual DOM from scratch" | 07 | `vnode.ts` | 1 h | Essential |
| snabbdom source (`vnode.ts`, `init.ts`) | 07, 08 | VNode + diff lineage | 2 h | Essential |
| React legacy "Reconciliation" page | 07, 08 | diff heuristics, keys | 1 h | Essential |
| Wikipedia "Longest Increasing Subsequence" (O(n log n)) | 08 | `getSequence` (`renderer.ts:2559`) | 1.5 h | Essential |
| CLRS / "Grokking Algorithms" DP chapter | 08 | LIS | 2 h | Supplementary |
| Inferno keyed-diff write-ups (Gannaway) | 08 | `patchKeyedChildren` | 1 h | Supplementary |
| GoF Strategy + Abstract Factory | 12 | `createRenderer` | 1 h | Essential |
| R.C. Martin, Dependency Inversion Principle | 12 | `RendererOptions` | 0.5 h | Essential |
| Vue "Custom Renderer API" + a custom renderer (tres/termui) | 12 | renderer abstraction | 1 h | Supplementary |

### Theme 3 — Component model & scheduling (concepts 06, 11)

*Illuminates:* `component.ts`, `setupRenderEffect`/`componentUpdateFn` (`renderer.ts:1306-1614`), `scheduler.ts`, and `01-architecture.md §1.5, §1.9`.

| Resource | Concept | Part of codebase | Time | Priority |
|---|---|---|---|---|
| Jake Archibald "Tasks, microtasks, queues" | 06 | `scheduler.ts` | 1 h | Essential |
| Vue guide "nextTick" / DOM update timing | 06 | `scheduler.ts` | 0.5 h | Essential |
| HTML spec §8.1.7 event loops / microtask checkpoint | 06 | `queueFlush` | 1 h | Supplementary |
| React "Render and Commit" / "State as a Snapshot" | 11 | render effect | 1 h | Essential |
| Vue guide "Lifecycle Hooks" + "setup()" | 11 | `component.ts` | 1 h | Essential |
| mini-vue (cuixiaorui) `component.ts`/`renderer.ts` | 11 | instance+effect wiring | 2 h | Essential |
| Silberschatz OS scheduling chapter (priority) | 06 | job ordering | 1 h | Supplementary |

### Theme 4 — The compiler & its optimisations (concepts 09, 10)

*Illuminates:* `compiler-core/*`, `compiler-dom/*`, `compiler-sfc/*`, `compiler-ssr/*`, and `01-architecture.md §1.4d, §1.7`.

| Resource | Concept | Part of codebase | Time | Priority |
|---|---|---|---|---|
| "The Super Tiny Compiler" (Jamie Kyle) | 10 | `compile.ts` pipeline | 1.5 h | Essential |
| "Crafting Interpreters" — Scanning, Representing Code | 10 | `tokenizer.ts`, `ast.ts` | 4 h | Essential |
| Babel plugin handbook (visitor/enter/exit) | 10 | `transform.ts` | 1.5 h | Essential |
| Vue Template Explorer (hands-on) | 09, 10 | transform/codegen output | 1.5 h | Essential |
| Vue guide "Rendering Mechanism / Compiler-Informed VDOM" | 09 | patch flags, blocks | 1 h | Essential |
| `shared/src/patchFlags.ts` flag comments | 09 | runtime fast paths | 0.5 h | Essential |
| Dragon Book Ch. 2 & 5 (syntax-directed translation) | 10 | transform/codegen | 4 h | Supplementary |
| Evan You "Compiler-Informed VDOM" talk | 09 | block tree rationale | 0.5 h | Supplementary |

### Theme 5 — Build, packaging & cross-cutting idioms (concepts 14, 15)

*Illuminates:* `rollup.config.js`, `scripts/*`, `global.d.ts`, `shared/src/*Flags.ts`, and `01-architecture.md §1.2, §1.13b, §1.14`.

| Resource | Concept | Part of codebase | Time | Priority |
|---|---|---|---|---|
| Rollup "Tree-shaking" + `moduleSideEffects` docs | 14 | `rollup.config.js` | 1 h | Essential |
| webpack "Tree Shaking" / `sideEffects` field | 14 | build matrix | 0.5 h | Supplementary |
| Rich Harris "tree-shaking vs dead code elimination" | 14 | flag-driven DCE | 0.5 h | Essential |
| Vue "Conditional Feature Flags" (bundler) docs | 14 | `__VUE_*` flags | 0.5 h | Essential |
| MDN "Bitwise operators" (+32-bit coercion note) | 15 | all `*Flags` enums | 0.5 h | Essential |
| "Hacker's Delight" Ch. 2 | 15 | bit idioms | 1.5 h | Supplementary |
| CS:APP §2.1 (bit-vector as set) | 15 | `ShapeFlags` | 1 h | Supplementary |

## Week-by-week study plan (6-month window)

Assumes ~6–8 focused hours/week. Each week pairs reading with a **spike** (a throwaway prototype) that validates a section of `01-architecture.md`. The spikes accumulate into a runnable mini-framework by month 5.

**Weeks 1–2 — Proxy reactivity (concepts 02).** Read MDN Proxy/Reflect + "Reactivity in Depth." *Spike:* build the `reactive()`/`track`/`trigger` toy from `02-concept`, extended to arrays. *Validates:* `§1.3a`. *Done when:* nested objects are reactive, a logged effect re-runs on mutation, and identity caching holds (`r(o) === r(o)`).

**Weeks 3–4 — Dependency graph + versions (concepts 03, 04).** Read CLRS §10.2, PR #10397, the `dep.ts:34-54` comment. *Spike:* replace your toy's Set-based deps with intrusive `Link` doubly-linked lists; add `version`/`globalVersion` dirty-checking. *Validates:* `§1.4b`. *Done when:* removing an effect is O(1) from both lists, and a dirty-check is a pure integer compare with a working global fast-path.

**Weeks 5–6 — Computeds + effect scopes (concepts 05, 13).** Read SolidJS `createMemo`, Knockout pure computeds, RFC #41. *Spike:* lazy memoised `computed` (recompute only on read after change) + an `effectScope` that disposes all captured effects in one call. *Validates:* `§1.3 (computed), §1.9`. *Done when:* an unread computed never runs, chained computeds resolve correctly, and `scope.stop()` leaves zero live subscriptions.

**Weeks 7–9 — Virtual DOM + non-keyed diff (concept 07, half of 12).** Read the Jason Yu talk, snabbdom, GoF Strategy. *Spike:* a VNode model + `h()` + a `createRenderer(options)` factory with a **test (op-logging) backend**; mount + patch with prefix/suffix diffing for unkeyed children. *Validates:* `§1.4a (steps 1–4), §1.5`. *Done when:* the same render code drives both a DOM backend and your op-log backend with identical logic.

**Weeks 10–11 — Keyed diff + LIS (concept 08).** Read the LIS algorithm + Inferno write-ups. *Spike:* implement `getSequence` and the five-step keyed diff; assert minimal moves on reorder cases (`[A,B,C,D]→[D,A,B,C]` = 1 move). *Validates:* `§1.4a (step 5)`. *Done when:* your move count matches the LIS-optimal count on randomised shuffles.

**Weeks 12–14 — Component model + scheduler (concepts 11, 06).** Read mini-vue, Jake Archibald, React "Render and Commit." *Spike:* a component instance with `setup()` run once, a render wrapped in your reactive effect, a microtask scheduler with dedup + parent-before-child ordering + post-flush hooks, and `nextTick`. *Validates:* `§1.5, §1.9`. *Done when:* mutating state re-renders exactly once per tick in parent→child order, `mounted` fires after patch, and `await nextTick()` sees updated output.

**Weeks 15–16 — Consolidation spike.** No new concept. Integrate weeks 1–14 into one mini-framework rendering a small reactive app (a keyed to-do list) end-to-end against a real DOM backend. *Validates:* the whole runtime half of `§1.5`. *Done when:* add/remove/reorder/edit all work with minimal DOM ops and no leaks after unmount.

**Weeks 17–20 — Compiler pipeline (concept 10).** Read "Crafting Interpreters" (Scanning, Representing Code), "Super Tiny Compiler," Babel handbook. *Spike:* parse → transform → generate for a template subset (text, interpolation, one element, `v-if`, `v-for`); emit a render function string and `eval` it into your runtime. *Validates:* `§1.4d (compiler), and the compiler half of §1.1`. *Done when:* a compiled template renders through your week-15 runtime.

**Weeks 21–22 — Compiler optimisations (concept 09).** Use the Template Explorer; read "Compiler-Informed VDOM" + `patchFlags.ts`. *Spike:* add patch flags + a block tree (`dynamicChildren`) to your codegen, and make your renderer take the flat fast-path. *Validates:* `§1.7`. *Done when:* updating a large mostly-static template only visits the dynamic nodes (measure: visited-node count ≪ total).

**Weeks 23–24 — Build idioms + write-up (concepts 14, 15).** Read Rollup tree-shaking, Rich Harris's DCE post, MDN bitwise, "Hacker's Delight" Ch. 2. *Spike:* convert your framework's enums to bitfields; add a `__DEV__` define + a bundler config proving dev warnings vanish from the prod build. *Validates:* `§1.2, §1.13b, §1.14`. *Done when:* your production bundle contains none of your dev-only warning strings, and flag checks are single bitwise ANDs.

**Final check (end of month 6):** you can stand up `01-architecture.md` section by section against your own reimplementation and explain every divergence (especially the Proxy → explicit-signals substitution required in most non-JS targets, `§1.13`). If you can re-derive the LIS diff, the version-based dirty-check, and the compiler→runtime patch-flag contract from memory, you understand this codebase well enough to port it.
