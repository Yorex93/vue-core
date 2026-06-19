# Component Instance & Lifecycle

## Where this appears in the codebase

- `packages/runtime-core/src/component.ts` — `ComponentInternalInstance` interface (`:326-608`); `createComponentInstance()` (`:614-716`); `setupComponent()` (`:809-827`); `setupStatefulComponent()` (`:829-927`); `handleSetupResult()` (`:929-967`); `finishComponentSetup()`.
- `packages/runtime-core/src/renderer.ts` — `mountComponent`, `updateComponent`, and **`setupRenderEffect()`** / `componentUpdateFn` (`:1306-1614`): wires the render effect, mount vs update branches, lifecycle-hook invocation.
- `packages/runtime-core/src/componentRenderUtils.ts` — `renderComponentRoot()` (`:52-275`), `shouldUpdateComponent()` (`:371-437`).
- `packages/runtime-core/src/apiLifecycle.ts` — `onMounted`/`onUpdated`/… registration; `packages/runtime-core/src/componentPublicInstance.ts` — the public `this` proxy; `componentOptions.ts` — Options API merge.

## Concept explained from first principles

A "component" is a reusable unit that owns: some state, a way to render that state to vnodes, and hooks that fire at well-defined moments (created, mounted, updated, unmounted). The framework needs a long-lived record to hold all of this across re-renders — the **component instance**.

The lifecycle is the choreography of that record:

1. **Create** — allocate the instance, link it to its parent and the app context, assign a unique id.
2. **Setup** — initialise props and slots, then run the user's `setup()` (Composition API) and/or apply options (`data`/`methods`/`computed` — Options API). The return value becomes the render context.
3. **Render effect** — wrap the render function in a `ReactiveEffect` so that any reactive state it reads will, when changed, re-run the render (via the scheduler, `06-concept`).
4. **Mount** — run the render to get a vnode subtree, patch it into the DOM, fire `beforeMount`/`mounted`.
5. **Update** — on a reactive change, the scheduler re-invokes the render effect: render a new subtree, diff against the old, fire `beforeUpdate`/`updated`.
6. **Unmount** — tear down the subtree, stop the effect scope (`12-concept`), fire `beforeUnmount`/`unmounted`.

The crucial connection: the *render itself* is the reactive effect. Reading `state.count` during render registers a dependency; mutating it later re-runs render. There is no manual "re-render" call.

## Mental model

A component instance is an **employee's personnel file**. Hiring (create) opens the file with an ID and a manager (parent). Onboarding (setup) fills in their role, tools, and standing instructions. Their *job* (render) is performed while subscribed to a set of memos (reactive deps); whenever a relevant memo changes, HR schedules them to redo the job (the render effect + scheduler). Performance reviews at fixed milestones are the lifecycle hooks. Termination (unmount) closes the file and cancels all their memo subscriptions so they stop being paged.

## How this codebase implements it

- **The instance** (`component.ts:326-608`) is a large record: identity (`uid`, `type`, `parent`, `root`, `appContext`), render plumbing (`vnode`, `subTree`, `next`, `render`, `effect`, `update`, `job`), state (`props`, `attrs`, `slots`, `setupState`, `data`, `ctx`), and lifecycle-hook arrays (`bm`,`m`,`bu`,`u`,`bum`,`um`,`a`,`da`, `:519-579`). It is **not** the public `this` — that's a `Proxy` over `ctx` (`componentPublicInstance.ts`) that resolves lookups across setupState/data/props/global properties.
- **`createComponentInstance`** (`:614-716`) allocates and inherits `appContext` from parent/vnode, sets `root`, binds `emit`.
- **`setupComponent` → `setupStatefulComponent`** (`:809-927`): initialise props/slots; create the public proxy; **pause reactive tracking** while calling `setup()` (so setup's own reads don't leak into a render dep); build `SetupContext` lazily (only if `setup.length > 1`); detect async setup (returns a Promise → integrates with Suspense). `handleSetupResult` (`:929-967`) routes a returned function to `instance.render` or a returned object (wrapped in `proxyRefs` so template refs auto-unwrap) to `instance.setupState`.
- **`setupRenderEffect`** (`renderer.ts:1306-1614`) is the heart. It builds `componentUpdateFn` (the mount/update branches), then:
  ```
  const effect = new ReactiveEffect(componentUpdateFn)
  instance.update = effect.run.bind(effect)
  instance.job = effect.runIfDirty.bind(effect); job.id = instance.uid
  effect.scheduler = () => queueJob(job)
  instance.update()   // first run = mount
  ```
  This is the seam joining reactivity (`ReactiveEffect`), scheduling (`queueJob`, `06-concept`), and rendering (`patch`).
- **`componentUpdateFn`** branches on `instance.isMounted`: mount path renders + patches + queues `mounted` as a *post-flush* callback (so it fires after the DOM exists); update path renders a new subtree, patches old→new, queues `updated`.
- **`renderComponentRoot`** (`componentRenderUtils.ts:52`) runs the render function with error handling and applies attribute fallthrough; **`shouldUpdateComponent`** (`:371`) uses patch flags to skip child re-renders when props are provably unchanged.

**Tradeoffs:** one instance shape must serve both Options and Composition APIs — internal merge complexity. Pausing tracking during setup, lazy `SetupContext`, and async-setup/Suspense integration are all subtle. The payoff is a uniform, reactive, hook-driven component model.

## What goes wrong in a rewrite

- **Re-running `setup()` on every update** → it must run **once** at creation; only the *render* re-runs. Conflating them recreates all state every render.
- **Not pausing tracking during setup** → setup's incidental reactive reads become render dependencies, causing spurious re-renders.
- **Firing `mounted` synchronously during render** → the DOM isn't patched yet; `mounted` must be a post-flush callback (`06-concept`).
- **Render not wrapped in a reactive effect** → reactivity can't trigger re-renders; you'd need manual invalidation.
- **`job.id` not set to `uid`** → loses parent-before-child flush ordering (`06-concept`), causing double renders.
- **Not stopping the effect scope on unmount** → effects/watchers created in setup leak and keep firing (`12-concept`).
- **Public `this` exposing the raw instance** → users mutate internal fields; the proxy indirection is a deliberate boundary.

## Canonical reading list

- **Vue.js guide — "Lifecycle Hooks" + "Composition API: setup()"** (vuejs.org). The user-facing contract this code implements; read both pages and the lifecycle diagram.
- **Vue.js guide — "Reactivity in Depth: how a component re-renders"** (the render-effect section). Directly describes `setupRenderEffect`.
- **"Build your own Vue 3" style walkthroughs — e.g. the "mini-vue" project (cuixiaorui/mini-vue) on GitHub.** Read its `component.ts`/`renderer.ts` — a teaching-sized reimplementation of exactly this instance+effect wiring.
- **React docs — "Render and Commit" + "State as a Snapshot"** (react.dev). Cross-framework: the mount/commit split and "render is a function of state" mental model transfer cleanly.
- **Vue 3 source: `renderer.ts:1306-1614` (`setupRenderEffect`/`componentUpdateFn`).** Read this once in full — it is the single most important function for understanding the lifecycle.

## Toy example

```js
// A minimal component instance + render effect + lifecycle, isolated.
let activeInstance = null
const hooks = { mounted: [], updated: [] }

// stand-ins for reactivity + scheduler (see concepts 02-06)
function effect(fn, scheduler) { const run = () => { fn() }; run.scheduler = scheduler; return run }
const postQueue = []
const flushPost = () => { postQueue.splice(0).forEach(f => f()) }

function onMounted(fn) { activeInstance.bm = activeInstance.bm || []; hooks.mounted.push(fn) }

function createInstance(component, props) {
  return { uid: createInstance.n = (createInstance.n || 0) + 1,
           component, props, isMounted: false, subTree: null, update: null }
}

function mountComponent(component, props, container) {
  const instance = createInstance(component, props)
  // --- setup runs ONCE ---
  activeInstance = instance
  const setupResult = component.setup ? component.setup(props) : {}
  instance.render = component.render || setupResult.render
  instance.state = setupResult
  activeInstance = null

  // --- render wrapped in a reactive effect (re-runs on state change) ---
  const componentUpdateFn = () => {
    if (!instance.isMounted) {
      instance.subTree = instance.render(instance.state)
      container.value = instance.subTree              // "patch" into container
      instance.isMounted = true
      hooks.mounted.forEach(h => postQueue.push(h))   // mounted = POST-flush
    } else {
      const next = instance.render(instance.state)
      console.log('patch', instance.subTree, '->', next)  // diff old->new
      instance.subTree = next
      hooks.updated.forEach(h => h())
    }
  }
  instance.update = effect(componentUpdateFn, () => queueJobStub(instance.update))
  instance.update()      // first run = mount
  flushPost()            // fire mounted after "DOM" exists
  return instance
}

const queued = new Set()
function queueJobStub(job) { if (!queued.has(job)) { queued.add(job); Promise.resolve().then(() => { queued.delete(job); job() }) } }

// demo
const container = { value: null }
const Counter = {
  setup() { const state = { count: 0, render: null }; return state },
  render: s => `<span>${s.count}</span>`,
}
const inst = mountComponent(Counter, {}, container)   // mounts, then logs mounted hooks
```

The real implementation adds props/slots init, the public `this` proxy, Options-API merge, Suspense/async setup, attribute fallthrough, `shouldUpdateComponent`, and proper effect-scope teardown.
