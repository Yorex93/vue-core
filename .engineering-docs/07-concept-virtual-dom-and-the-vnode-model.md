# Virtual DOM & the VNode Model

## Where this appears in the codebase

- `packages/runtime-core/src/vnode.ts` — the `VNode` interface (`:161-258`); `createVNode`/`_createVNode` (`:544-645`); the low-level `createBaseVNode` (`:456-540`); `normalizeVNode` (`:788-808`); `cloneVNode` (`:654-739`); `normalizeChildren`; the special type symbols (`Text`, `Comment`, `Fragment`, `Static`); block-tree helpers `openBlock`/`closeBlock`/`setupBlock` (`:284-336`).
- `packages/shared/src/shapeFlags.ts` — `ShapeFlags` (vnode type/children bitfield).
- `packages/shared/src/patchFlags.ts` — `PatchFlags` (see `09-concept`).
- `packages/runtime-core/src/renderer.ts` — `patch()` (`:379-496`) consumes vnodes; `mountElement` (`:654-754`); `el` is the live host node a vnode points to.

## Concept explained from first principles

Directly mutating the DOM is expensive and error-prone, and re-creating the whole DOM on every state change is catastrophically slow. A **virtual DOM** is the middle path: keep a lightweight, plain-JavaScript description of *what the DOM should be*, and on each update produce a new description, diff it against the old one, and apply only the differences.

A **VNode** ("virtual node") is one node in that description — an object like `{ type: 'div', props: { id: 'app' }, children: [...] }`. It is cheap to allocate and compare. The tree of VNodes mirrors the tree of real DOM nodes (or component instances).

A VNode carries three categories of information:
1. **Identity & content** — `type` (tag string, component object, or symbol), `props`, `key`, `children`.
2. **A link to reality** — `el`, the actual host DOM node once mounted. This is how the diff knows which real node to mutate.
3. **Optimisation metadata** — `shapeFlag` (what *kind* of node and children this is, as a bitfield) and `patchFlag` (what the compiler proved *can* change). These let the renderer skip work (see `09-concept`).

The render function (hand-written or compiler-generated) returns a VNode tree. The renderer's job is to reconcile the new tree with the old.

## Mental model

A VNode tree is an **architect's blueprint**, and the real DOM is the **constructed building**. You don't demolish and rebuild to move a wall — you draw a new blueprint, the foreman compares it to the old blueprint, and crews only touch what changed. `el` is the surveyor's pin tying each blueprint room to its physical room. `shapeFlag`/`patchFlag` are margin notes from the architect: "this wall is load-bearing and fixed" (static) vs "this partition may move" (dynamic) — so the foreman doesn't even re-measure the fixed walls.

## How this codebase implements it

- **`createVNode` is the public factory** (`vnode.ts:544-645`): handles `null`→Comment, clones if passed an existing vnode, normalises `class`/`style`, computes the `shapeFlag` from the `type` (element string vs stateful/functional component vs Teleport/Suspense), then delegates to `createBaseVNode` (`:456-540`) which builds the literal and normalises children.
- **`shapeFlag` encodes two things at once**: the node kind (`ELEMENT`, `STATEFUL_COMPONENT`, `FUNCTIONAL_COMPONENT`, `TELEPORT`, `SUSPENSE`) **and** the children shape (`TEXT_CHILDREN`, `ARRAY_CHILDREN`, `SLOTS_CHILDREN`), OR'd together. `patch` dispatches on it (`renderer.ts:379-496`).
- **Children normalisation** turns the messy reality (string, array, slot object, null) into a canonical form and sets the corresponding children `ShapeFlags` bit, so the renderer can branch cheaply.
- **Special type symbols** — `Text`, `Comment`, `Fragment` (multiple roots / `v-for`), `Static` (hoisted raw HTML) — are unique JS symbols so the renderer can `===`-match them without string collisions.
- **`el` mutation in place.** Mounting sets `vnode.el = hostCreateElement(...)`; patching copies `n2.el = n1.el` and mutates it. The vnode is the bookkeeping; the DOM is the effect.
- **Blocks.** `openBlock()`/`createBlock` collect dynamic descendants into `vnode.dynamicChildren` (see `09-concept`) — the same VNode model, with a fast-path index attached.

**Tradeoffs:** a VDOM costs memory (every node allocated twice — virtual + real) and diff time, which a no-VDOM compiler (Svelte) avoids. Vue keeps the VDOM for flexibility (render functions, JSX, dynamic component types) but claws back most of the cost via compiler hints — a deliberate hybrid (see `01-architecture.md §1.12`).

## What goes wrong in a rewrite

- **Treating VNodes as mutable/reusable.** A vnode represents one render; reusing the same vnode object in two places, or mutating a mounted vnode's `type`, corrupts the diff. (Vue clones when a vnode is reused — `cloneVNode`.)
- **Losing the `el` link.** If patching forgets `n2.el = n1.el`, the next diff has no handle to the real node and re-mounts everything.
- **Mis-normalising children.** If children-shape flags don't match the actual children form, the diff takes the wrong branch (e.g. treating an array as text) and silently drops nodes.
- **Skipping `key` semantics.** Without stable keys, list diffing (see `08-concept`) can't pair old/new nodes and falls back to index-matching, causing state-bleed between list items.
- **Conflating component vnodes with element vnodes.** Components need an instance + setup lifecycle; elements don't. The `shapeFlag` distinction must be honoured at `patch` dispatch.
- **Forgetting Fragment/Text symbols** → multi-root templates and bare text interpolation can't be represented.

## Canonical reading list

- **"Building a Simple Virtual DOM from Scratch", Jason Yu** (conference talk + repo, "JSConf"; search "Jason Yu virtual DOM"). The clearest from-scratch VDOM + diff walkthrough; ~30 min, build along.
- **Evan You — "Vue 3.0: A peek" / VueConf keynotes.** The original rationale for the compiler-informed VDOM hybrid. Watch the block-tree segment.
- **"Deep dive: How virtual DOM works" — React docs (legacy "Reconciliation" page, reactjs.org/docs/reconciliation.html).** Read the whole page; React's reconciliation heuristics (same-type assumption, keys) are shared by Vue and stated plainly here.
- **snabbdom source (github.com/snabbdom/snabbdom).** Vue 2's VDOM was snabbdom-derived; reading its ~300-line `init.ts` + `h.ts` is the canonical minimal VDOM. Read `vnode.ts` and `patch`/`patchVnode`.
- **Vue 3 source: `runtime-core/src/vnode.ts`** — read `_createVNode` and `createBaseVNode` top to bottom once.

## Toy example

```js
// A minimal VNode model + h() factory + shapeFlag, isolated (no diff here).
const ELEMENT = 1, TEXT_CHILDREN = 1 << 3, ARRAY_CHILDREN = 1 << 4
const Text = Symbol('Text'), Fragment = Symbol('Fragment')

function h(type, props = null, children = null) {
  let shapeFlag = typeof type === 'string' ? ELEMENT : 0
  if (typeof children === 'string') shapeFlag |= TEXT_CHILDREN
  else if (Array.isArray(children)) shapeFlag |= ARRAY_CHILDREN
  return {
    type, props,
    key: props && props.key != null ? props.key : null,
    children,
    el: null,           // link to real DOM, filled at mount
    shapeFlag,
  }
}

// mount a vnode into a real parent (browser) — shows the el linkage
function mount(vnode, parent) {
  if (vnode.type === Text) {
    vnode.el = document.createTextNode(vnode.children)
  } else {                                   // element
    const el = (vnode.el = document.createElement(vnode.type))
    for (const k in vnode.props) el.setAttribute(k, vnode.props[k])
    if (vnode.shapeFlag & TEXT_CHILDREN) el.textContent = vnode.children
    else if (vnode.shapeFlag & ARRAY_CHILDREN)
      vnode.children.forEach(child => mount(child, el))
  }
  parent.appendChild(vnode.el)
}

// demo (in a browser):
const tree = h('ul', { id: 'list' }, [
  h('li', { key: 'a' }, 'Apple'),
  h('li', { key: 'b' }, 'Banana'),
])
// mount(tree, document.body)  -> builds <ul id="list"><li>Apple</li><li>Banana</li></ul>
// tree.children[0].el now points at the live <li>
```

The real `createVNode` adds prop normalisation, component/Teleport/Suspense shape flags, ref handling, block-tree capture, and `patchFlag` annotation; diffing lives in `08-concept`.
