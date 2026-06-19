# Renderer Abstraction via Dependency Injection (RendererOptions / nodeOps)

## Where this appears in the codebase

- `packages/runtime-core/src/renderer.ts` — the `RendererOptions` interface (`:113-150`); `createRenderer()` (`:318-323`); **`baseCreateRenderer(options)`** (`:335-2465`) — the giant closure over the injected `options`, exposing `render`/`hydrate`/`createApp`. Every internal function (`patch`, `mountElement`, etc.) calls host ops like `hostCreateElement`, destructured from `options`.
- `packages/runtime-dom/src/nodeOps.ts` — the **DOM** implementation of `RendererOptions` (`createElement`, `insert`, `remove`, `setText`, `parentNode`, …).
- `packages/runtime-dom/src/index.ts` — assembles `{ ...nodeOps, patchProp }` and calls `createRenderer` to make the renderer users actually get.
- `packages/runtime-dom/src/patchProp.ts` + `modules/` (class, style, events, props, attrs) — the DOM prop-patching half of the options.
- `packages/runtime-test/src/nodeOps.ts` — a **test** implementation that records operations on plain JS objects instead of touching a DOM.

## Concept explained from first principles

The diffing, scheduling, and component-lifecycle logic (`07`–`11`) is platform-agnostic: it reasons about a *tree of nodes* and issues abstract commands — "create a node", "insert this before that", "set this text". Only the *last mile* — actually creating a `<div>` or appending a child — is platform-specific.

The clean design is **dependency inversion**: `runtime-core` depends on an *interface* (`RendererOptions`) describing those last-mile operations, not on the DOM. A concrete platform (`runtime-dom`, `runtime-test`, a canvas/native renderer) *provides* an implementation, injected when the renderer is created. The core never imports `document`.

This is what lets the same diff engine drive a browser DOM, a server string buffer, a test harness recording op-logs, or third-party renderers (native mobile, WebGL, terminal). The renderer is a **factory parameterised by its node operations**.

## Mental model

`runtime-core` is a **general contractor** who knows how to read blueprints and coordinate a build (the diff/patch logic), but owns no tools. `RendererOptions` is the **standard tool interface** ("a thing that can cut", "a thing that can fasten"). On a real job site you hand the contractor a DOM toolbox (`runtime-dom`); in a training simulation you hand them a toolbox that just *logs* each action (`runtime-test`); on a different planet you hand them a native-UI toolbox. The contractor's process is identical — only the toolbox changes. Injecting the toolbox at hire time is the dependency injection.

## How this codebase implements it

- **The interface** (`renderer.ts:113-150`) is small and imperative: `insert`, `remove`, `createElement`, `createText`, `createComment`, `setText`, `setElementText`, `parentNode`, `nextSibling`, `patchProp`, plus optional `setScopeId`/`insertStaticContent`. That's the entire platform contract.
- **Factory closure.** `baseCreateRenderer(options)` (`:335`) destructures the options into `hostInsert`, `hostCreateElement`, … and defines *all* rendering functions inside the closure so they capture those host ops. This is the structural pattern of the whole runtime (see `01-architecture.md §1.14`). `createRenderer` (`:318`) is the thin public entry.
- **DOM impl.** `runtime-dom/nodeOps.ts` maps each op to a DOM call (`createElement` → `document.createElement`, handling SVG/MathML namespaces and `is`), and `patchProp.ts` dispatches props to specialised modules (class/style/events/props/attrs) — the messy, platform-specific part deliberately quarantined here.
- **Test impl.** `runtime-test/nodeOps.ts` implements the *same* interface against plain objects, recording `NodeOpTypes` (CREATE/INSERT/REMOVE/SET_TEXT/…). This makes `runtime-core` testable with zero DOM and with op-level assertions — and is the living proof the abstraction holds (`01-architecture.md §1.11`).
- **Hydration variant.** `createHydrationRenderer` supplies extra options to adopt existing server-rendered DOM rather than create it — same core, different last mile.

**Tradeoffs:** the indirection means the core can't use DOM-specific shortcuts and must express everything through the interface; the interface is a contract that all renderers must satisfy exactly. The payoff is enormous reach: custom renderers, SSR, and a frictionless test backend, all sharing one battle-tested diff engine.

## What goes wrong in a rewrite

- **Importing platform APIs into the core** → you've welded the engine to the DOM; SSR/test/custom renderers become impossible and you'll duplicate the diff logic per platform.
- **An over-large or leaky interface** (e.g. exposing `innerHTML` semantics in core) → platforms that can't honour it break; keep the contract minimal and imperative.
- **Globals instead of injection** (a module-level `document` reference) → can't run two renderers, can't test in isolation, can't SSR.
- **Forgetting `parentNode`/`nextSibling`/anchors** → the diff can't compute insertion points; these "navigation" ops are as essential as create/insert.
- **Baking prop-patching into core** → class/style/event quirks are deeply platform-specific; Vue keeps `patchProp` *in the options* so core stays clean.
- **Assuming synchronous DOM existence** → a string/stream renderer has no live tree to read back; core must not depend on reading rendered output.

## Canonical reading list

- **"Design Patterns: Elements of Reusable Object-Oriented Software" (GoF) — Strategy and Abstract Factory patterns.** `RendererOptions` + `createRenderer` is Strategy-as-factory; read both pattern entries.
- **"Agile Software Development: Principles, Patterns, and Practices", Robert C. Martin — the Dependency Inversion Principle chapter.** The exact principle at work; the canonical statement of "depend on abstractions."
- **Vue.js guide — "Custom Renderer API" / `createRenderer`** (vuejs.org, and the `@vue/runtime-core` README). Shows the interface as a public extension point.
- **Real custom renderers as case studies:** **`vue-termui`** (terminal), **`troisjs`/`tresjs`** (Three.js/WebGL), and **`react-native`'s** host-config (the same idea in React, react-reconciler `HostConfig`). Read one `HostConfig`/nodeOps to see the pattern's generality.
- **Vue 3 source: `runtime-core/src/renderer.ts:113-150` (the interface) and `runtime-test/src/nodeOps.ts`.** Read them side by side — interface vs a trivial implementation — to see the seam crisply.

## Toy example

```js
// Platform-agnostic mini-renderer + two injected backends. Isolated.

// --- the abstract engine: knows trees, owns no platform ---
function createRenderer(options) {
  const { createElement, createText, insert, setText } = options   // INJECTED ops
  function mount(vnode, container) {
    if (vnode.type === 'text') {
      vnode.el = createText(vnode.value)
    } else {
      const el = (vnode.el = createElement(vnode.tag))
      ;(vnode.children || []).forEach(child => mount(child, el))
    }
    insert(vnode.el, container)
  }
  return { render: (vnode, container) => mount(vnode, container) }
}

// --- Backend A: real DOM (last mile only) ---
const domOps = {
  createElement: tag => document.createElement(tag),
  createText: txt => document.createTextNode(txt),
  insert: (el, parent) => parent.appendChild(el),
  setText: (el, txt) => (el.nodeValue = txt),
}

// --- Backend B: test recorder (same interface, no DOM) ---
const log = []
let id = 0
const testOps = {
  createElement: tag => ({ id: ++id, tag, children: [] }),
  createText: txt => ({ id: ++id, text: txt }),
  insert: (el, parent) => { log.push(['insert', el.id, '->', parent.id ?? 'root']); (parent.children ||= []).push(el) },
  setText: (el, txt) => { log.push(['setText', el.id, txt]); el.text = txt },
}

const tree = { tag: 'div', children: [ { tag: 'span', children: [ { type: 'text', value: 'hi' } ] } ] }

// same engine, different toolbox:
const testRenderer = createRenderer(testOps)
const root = { id: 0, children: [] }
testRenderer.render(tree, root)
console.log(log)   // [['insert', 1...], ...] — assert on operations, zero DOM

// const domRenderer = createRenderer(domOps)
// domRenderer.render(tree, document.body)   // identical logic, real DOM
```

The real `baseCreateRenderer` injects ~12 ops, closes the entire diff/patch/component machinery over them, and ships DOM, test, hydration, and SSR backends against the one interface.
