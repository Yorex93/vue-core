# Effect Scopes & Lifecycle-Bound Cleanup

## Where this appears in the codebase

- `packages/reactivity/src/effectScope.ts` — `class EffectScope` (`:6-192`): `effects` array (`:18`), `cleanups` (`:22`), `parent`/`scopes` (`:31/36`), `run()` (`:103-115`), `pause`/`resume` (`:68-101`), `stop()` (`:159-191`); the module-global `activeEffectScope` (`:4`); `effectScope()`, `getCurrentScope()`, `onScopeDispose()` exports.
- `packages/reactivity/src/effect.ts` — `ReactiveEffect` registers itself with the active scope on creation (`:117`), and `scope.on()/off()` toggling is used by the renderer.
- `packages/runtime-core/src/renderer.ts` — `setupRenderEffect` creates the render effect inside the component's scope (`instance.scope.on()/off()` around `:1589-1614`); unmounting calls `scope.stop()`.
- `packages/runtime-core/src/component.ts` — each instance owns an `EffectScope` so all effects/watchers created in `setup()` are tracked and disposed together.

## Concept explained from first principles

Reactive effects (render effects, `watch`, `watchEffect`, computeds) subscribe to dependencies. A subscription is a live edge in the dependency graph (`03-concept`); if it's never removed, the dep keeps a reference to the subscriber and keeps notifying it — a **memory leak** and wasted work. So every effect needs to be *stopped* at the right time.

Stopping them one-by-one is error-prone: a component's `setup()` may create dozens of effects, and you'd have to track every handle. The **EffectScope** solves this by grouping: open a scope, create effects inside it (they auto-register), and later `stop()` the scope once — it stops every effect it captured and runs registered cleanup callbacks. Scopes nest (a child scope created inside a parent registers with the parent and is stopped when the parent stops), so disposal is hierarchical and automatic.

This is the reactivity-layer mechanism that makes component unmount clean: a component owns a scope; unmounting stops it; all `watch`/`computed`/render effects created during `setup()` die together. It also enables *standalone* reactive code (outside components) to manage its own lifetime.

## Mental model

An EffectScope is a **project workspace with a master power switch**. Every tool you plug in while working in that workspace (effects) is registered to its circuit. Sub-projects get their own sub-panels wired into the main one. When the project ends you don't unplug each tool individually — you flip the master switch (`stop()`), and everything on that circuit, including sub-panels, powers down and any "on shutdown, do X" notes (`onScopeDispose`) execute. No tool is left silently drawing power (leaking).

## How this codebase implements it

- **Auto-registration.** `activeEffectScope` is a module global. Creating a `ReactiveEffect` (`effect.ts:117`) or calling `effectScope()` while a scope is active registers the new effect/child-scope into the active scope's `effects`/`scopes` arrays. No manual bookkeeping by the user.
- **`run(fn)`** (`effectScope.ts:103-115`) sets `activeEffectScope = this`, runs `fn` (during which effects register), then restores the previous scope — a stack discipline.
- **`stop()`** (`:159-191`) is the teardown: stop all `effects`, run all `cleanups` (e.g. `onScopeDispose` callbacks), recursively `stop()` child `scopes`, and detach from the parent via an O(1) swap-remove (`:181-187`).
- **Detached scopes.** `effectScope(true)` creates a scope that does *not* register with its parent — useful for effects that must outlive the creating component (e.g. a global store). The default is attached, so component-created scopes nest correctly.
- **Pause/resume** (`:68-101`) recursively pause/resume a scope's effects (used by `KeepAlive` to freeze deactivated components without destroying them).
- **Component integration.** `createComponentInstance` gives each instance a scope; `setupRenderEffect` toggles it on/off around effect creation so the render effect and every `setup()`-created effect belong to that instance's scope. Unmount → `scope.stop()` → no leaks.

**Tradeoffs:** the global `activeEffectScope` is implicit state (you must understand "where am I running?" to know what scope captures an effect) — a source of confusion for `watch` created in async callbacks (which run *outside* the scope and so won't be auto-disposed). The benefit is that the overwhelmingly common case (effects in `setup()`) needs zero manual cleanup.

## What goes wrong in a rewrite

- **No grouping mechanism** → every `watch`/`computed` in a component must be manually stopped on unmount; miss one and it leaks + keeps firing on dead state.
- **Forgetting to restore the previous scope** in `run()` → effects created later register into the wrong (or no) scope.
- **Not recursing into child scopes on stop** → nested scopes (and their effects) survive their parent → leak.
- **Auto-registering detached scopes** → effects meant to outlive the component get killed on unmount (e.g. a global store stops working after the first component using it unmounts).
- **Capturing effects created in async callbacks** as if they were synchronous → the scope is no longer active when the callback runs, so the effect isn't captured; a rewrite must document that `watch` in a `setTimeout`/`await` won't auto-dispose (Vue warns about this).
- **O(n) parent detachment** instead of swap-remove → quadratic teardown for many sibling scopes.

## Canonical reading list

- **Vue.js API reference — "Reactivity Advanced: `effectScope()`, `getCurrentScope()`, `onScopeDispose()`"** (vuejs.org/api/reactivity-advanced). The public contract and the canonical "extract reusable composable that cleans up after itself" example.
- **Vue RFC — "Reactivity Effect Scope" (vuejs/rfcs #41).** The design rationale: why grouping was added and the problems it solves. Read the motivation + detailed-design sections.
- **"Effective TypeScript / JavaScript" + general resource-management literature — RAII (Resource Acquisition Is Initialization), C++.** `effectScope` is RAII for subscriptions; read any RAII primer (e.g. cppreference RAII page) to see the pattern's lineage.
- **SolidJS docs — `createRoot` / `getOwner` / `onCleanup`** (docs.solidjs.com). Solid's ownership tree is the same idea (a disposal hierarchy); reading it cross-validates the design.
- **Vue 3 source: `reactivity/src/effectScope.ts` (whole file, ~190 lines).** Short and readable — read it top to bottom; it's the clearest single concept file in the reactivity package.

## Toy example

```js
// Hierarchical effect scope with auto-registration + one-call teardown. Isolated.
let activeScope = null

class EffectScope {
  constructor(detached = false) {
    this.effects = []; this.cleanups = []; this.scopes = []; this.active = true
    if (!detached && activeScope) activeScope.scopes.push(this)   // nest under parent
  }
  run(fn) {
    const prev = activeScope; activeScope = this
    try { return fn() } finally { activeScope = prev }            // restore (stack discipline)
  }
  stop() {
    if (!this.active) return
    this.effects.forEach(e => e.stop())                          // stop captured effects
    this.cleanups.forEach(c => c())                              // onScopeDispose callbacks
    this.scopes.forEach(s => s.stop())                           // recurse into children
    this.active = false
  }
}

function effectScope(detached) { return new EffectScope(detached) }
function onScopeDispose(fn) { activeScope && activeScope.cleanups.push(fn) }

// effects auto-register with the active scope
class Effect {
  constructor(fn) { this.fn = fn; this.live = true; if (activeScope) activeScope.effects.push(this); fn() }
  stop() { this.live = false; console.log('effect stopped') }
}
function watchEffect(fn) { return new Effect(fn) }

// demo
const scope = effectScope()
scope.run(() => {
  watchEffect(() => console.log('A running'))     // captured
  watchEffect(() => console.log('B running'))     // captured
  onScopeDispose(() => console.log('cleanup ran'))
  const child = effectScope()
  child.run(() => watchEffect(() => console.log('child C running'))) // nested
})
// ... later, e.g. on component unmount:
scope.stop()
// => "effect stopped" x2  -> "cleanup ran" -> child's "effect stopped"
//    (everything torn down with ONE call; nothing left subscribed)
```

The real `EffectScope` adds pause/resume (for KeepAlive), detached scopes, O(1) parent detachment, and tight integration with the component instance and render effect.
