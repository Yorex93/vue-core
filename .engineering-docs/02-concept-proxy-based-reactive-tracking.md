# Proxy-based Reactive Tracking

## Where this appears in the codebase

- `packages/reactivity/src/reactive.ts` — `reactive()`, `shallowReactive()`, `readonly()`, `shallowReadonly()`, and the factory `createReactiveObject` (`:262-306`). The four proxy caches (`reactiveMap`, `shallowReactiveMap`, `readonlyMap`, `shallowReadonlyMap`) at `:26-34`.
- `packages/reactivity/src/baseHandlers.ts` — Proxy traps for plain objects and arrays: the `get` trap (`BaseReactiveHandler`, `:49-135`), `set` (`:142-192`), `deleteProperty` (`:194-205`), `has` (`:207-213`), `ownKeys` (`:215-222`).
- `packages/reactivity/src/collectionHandlers.ts` — separate trap set for `Map`/`Set`/`WeakMap`/`WeakSet` via `createInstrumentations` (`:96-268`), because you cannot proxy collection internal-slot methods the same way.
- `packages/reactivity/src/constants.ts` — `ReactiveFlags` sentinel keys (`__v_isReactive`, `__v_raw`, `__v_isReadonly`, `__v_isShallow`, `__v_skip`) and the `TrackOpTypes`/`TriggerOpTypes` enums.
- The bridge into tracking: every `get`-like trap calls `track()` and every `set`-like trap calls `trigger()` (defined in `dep.ts`).

## Concept explained from first principles

A program's UI is a function of its state. The hard part is *knowing when state changed and what depended on it* — without making the developer wire up subscriptions by hand.

A **Proxy** is a JavaScript object that wraps a target object and lets you intercept the fundamental operations performed on it: property reads (`get`), writes (`set`), `in` checks (`has`), deletions (`deleteProperty`), key enumeration (`ownKeys`). Each interception is a *trap*.

Vue exploits this: when you write `const state = reactive({ count: 0 })`, `state` is a Proxy. Reading `state.count` runs the `get` trap, which does two things: returns the value **and** records "the currently-running computation depends on `state.count`" (this is *track*). Writing `state.count = 1` runs the `set` trap, which sets the value **and** notifies every computation that previously read it (*trigger*).

Because the Proxy is transparent — `state.count` looks like ordinary property access — the developer writes normal code and dependency tracking happens invisibly. This is the core difference from explicit-subscription models (RxJS, Redux) where you must manually declare dependencies.

Deep reactivity falls out naturally: when the `get` trap returns a value that is itself an object, it wraps *that* in a reactive proxy on the way out (`baseHandlers.ts:126-131`). So `state.nested.deep` is reactive all the way down, created lazily on access.

## Mental model

Think of a reactive object as a **building with motion sensors on every door** (each property). Walking through a door (reading a property) silently logs *who* walked through (the active effect). Renovating a room (writing a property) pages everyone whose log entry mentions that door. Nobody has to sign a guestbook — the sensors do it automatically. The Proxy is the sensor layer; `track`/`trigger` are the logging and paging systems.

## How this codebase implements it

- **One proxy per target, cached.** `createReactiveObject` (`reactive.ts:262-306`) first checks `ReactiveFlags.RAW` to avoid re-proxying a proxy, then consults the per-type `WeakMap` cache so the *same* target always yields the *same* proxy (identity stability — critical for `===` comparisons and the `targetMap` keying). `WeakMap` lets the original object be GC'd.
- **Two handler families.** Plain objects/arrays use `baseHandlers.ts`; collections use `collectionHandlers.ts`. The split exists because `Map.prototype.get` accesses an internal slot that throws if `this` is a raw Proxy — so collections are handled by *replacing the methods* with instrumented versions (`collectionHandlers.ts:96-268`) rather than trapping property access.
- **Readonly and shallow variants** are the same machinery with different traps: readonly's `set` warns and no-ops; shallow's `get` skips the deep-wrap-on-return step.
- **Sentinel keys.** Asking `proxy.__v_isReactive` is intercepted by the `get` trap (`baseHandlers.ts:56-85`) and answered without tracking — metadata exfiltration without polluting user keys.
- **Ref auto-unwrap.** The `get` trap unwraps refs found as properties (`:120-124`) so `state.someRef` returns the value, not the ref — an ergonomic choice that *only* applies inside reactive objects.

**Tradeoffs:** Proxy requires a modern engine (no IE11 — the explicit Vue 2 → 3 break). Collection handling is a whole parallel implementation. Array methods that read indices + length (`includes`, `indexOf`) need special instrumentation to track correctly. The reward is that deep, transparent reactivity needs no compiler and no `.value` ceremony for objects.

## What goes wrong in a rewrite

- **Forgetting proxy identity caching** → two proxies for one object → `state.a === state.a` becomes false, and dependency tracking fragments across duplicate `Dep`s, so updates silently fail to fire.
- **Re-proxying proxies** → infinite nesting / lost `RAW`. You must short-circuit when the target is already reactive.
- **Tracking metadata reads** (`__v_raw`, `__v_isReactive`) → spurious dependencies and infinite loops.
- **Naively proxying collections** → `Map.prototype.get` throws on the proxy. If your target language lacks Proxy entirely (most do), you cannot port this transparently at all — you must fall back to *explicit* reactivity (signals with `.get()/.set()`), which changes the whole authoring ergonomics. This is the #1 portability trap (see `01-architecture.md §1.13`).
- **Wrapping on write instead of on read** → eager deep conversion of huge trees, killing performance; Vue wraps lazily on read.

## Canonical reading list

- **MDN Web Docs — "Proxy" and "Reflect"**, developer.mozilla.org. Read the full `Proxy` handler-traps table and the `Reflect.get/set` reference. This is the literal API the code uses; understand why traps use `Reflect` to preserve correct `receiver` semantics.
- **Vue.js official guide — "Reactivity in Depth"**, vuejs.org/guide/extras/reactivity-in-depth. Read the whole page; it is the maintainers' own conceptual model of this file set.
- **"You Don't Know JS Yet: Objects & Classes" (2nd ed.), Kyle Simpson** — chapter on property access and `[[Get]]`/`[[Set]]` semantics. Free on GitHub (getify/You-Dont-Know-JS). Read to understand what a Proxy is *intercepting*.
- **ECMAScript spec, §10.5 "Proxy Object Internal Methods and Internal Slots"** (tc39.es/ecma262). Reference-grade; read §10.5.1 `[[Get]]` and §10.5.9 `[[Set]]` for the invariants a conforming Proxy must uphold.
- **Vue 3 source deep-dive: "Vue Mastery — Vue 3 Reactivity"** video/article series. Specifically the `track`/`trigger`/`reactive` episodes.

## Toy example

```js
// A 40-line reactive() in isolation — no Vue, no deep wrapping, no collections.
let activeEffect = null
const targetMap = new WeakMap()        // target -> (key -> Set<effect>)

function track(target, key) {
  if (!activeEffect) return
  let depsMap = targetMap.get(target)
  if (!depsMap) targetMap.set(target, (depsMap = new Map()))
  let dep = depsMap.get(key)
  if (!dep) depsMap.set(key, (dep = new Set()))
  dep.add(activeEffect)               // "this effect read this key"
}

function trigger(target, key) {
  const depsMap = targetMap.get(target)
  const dep = depsMap && depsMap.get(key)
  if (dep) dep.forEach(effect => effect())   // re-run everyone who read it
}

const proxyCache = new WeakMap()
function reactive(target) {
  if (proxyCache.has(target)) return proxyCache.get(target)  // identity caching
  const proxy = new Proxy(target, {
    get(obj, key, receiver) {
      const res = Reflect.get(obj, key, receiver)
      track(obj, key)
      return typeof res === 'object' && res !== null ? reactive(res) : res // deep, lazy
    },
    set(obj, key, value, receiver) {
      const had = Reflect.has(obj, key)
      const old = obj[key]
      const ok = Reflect.set(obj, key, value, receiver)
      if (!had || old !== value) trigger(obj, key)   // only notify on real change
      return ok
    },
  })
  proxyCache.set(target, proxy)
  return proxy
}

function effect(fn) { activeEffect = fn; fn(); activeEffect = null }

// --- demo ---
const state = reactive({ count: 0 })
effect(() => console.log('count is', state.count))  // logs "count is 0", registers dep
state.count++                                        // logs "count is 1"
```

This is conceptually `reactive()` minus the doubly-linked-list optimisation (see `03-concept`), the version system (`04-concept`), readonly/shallow variants, and collection support.
