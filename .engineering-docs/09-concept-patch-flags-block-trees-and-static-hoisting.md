# Patch Flags, Block Trees & Static Hoisting

## Where this appears in the codebase

- `packages/shared/src/patchFlags.ts` — the `PatchFlags` enum (`TEXT=1`, `CLASS=1<<1`, `STYLE=1<<2`, `PROPS=1<<3`, `FULL_PROPS=1<<4`, `STABLE_FRAGMENT`, `KEYED_FRAGMENT`, `DYNAMIC_SLOTS`, `CACHED=-1`, `BAIL=-2`, …).
- `packages/runtime-core/src/vnode.ts` — block-tree machinery: `openBlock()`/`closeBlock()` (`:284-291`), `setupBlock()` (`:324-336`), `createBlock`/`createElementBlock`, and the `currentBlock` stack that collects `dynamicChildren` (vnodes are pushed when `patchFlag > 0`, `createBaseVNode:516-532`).
- `packages/runtime-core/src/renderer.ts` — `patchElement` branches on patch-flag bits (CLASS `:914-918`, STYLE `:922-924`, PROPS `:932-944`, TEXT `:949-953`); `patchBlockChildren` (`:968`) iterates only `dynamicChildren`.
- `packages/compiler-core/src/transforms/transformElement.ts` — sets `patchFlag` on each `VNodeCall`; `transforms/cacheStatic.ts` — static hoisting/caching and the `ConstantTypes` hierarchy; `compiler-dom/src/transforms/stringifyStatic.ts` — collapses static runs into one HTML string.

## Concept explained from first principles

A pure runtime VDOM must, on every update, walk the *entire* new tree and compare it to the old — even though most of any real template is static (`<div class="card">`, labels, layout). That's wasted work proportional to template size, not to what actually changed.

But Vue *compiles* templates ahead of time, so the compiler already **knows** at build time which bindings are dynamic and which are constant. It encodes that knowledge into the generated render function in three forms:

1. **Patch flags** — a bitfield on each dynamic vnode saying *exactly what can change*: just text? just class? a known set of props? At update time the renderer reads the flag and patches *only* those aspects, skipping full prop diffing. `flag & PatchFlags.TEXT` → update text content and nothing else.

2. **Block tree** — instead of diffing the recursive tree, the compiler wraps a stable-structure region in a "block" that collects all dynamic descendants into a **flat array** (`dynamicChildren`). At update time the renderer iterates this flat list directly, skipping every static node in between. The tree diff becomes a flat-array diff of length = number of dynamic nodes, regardless of how deep/large the static scaffolding is.

3. **Static hoisting** — constant vnodes (no bindings at all) are created **once** at module scope, outside the render function, and reused on every render. They're never re-created and never diffed (`PatchFlags.CACHED`). Adjacent static elements can be further **stringified** into a single `innerHTML` blob.

Together these turn "diff cost ∝ template size" into "diff cost ∝ number of dynamic bindings."

## Mental model

Think of a **printed form letter**. A naive system re-types the whole letter for each recipient. Vue's compiler instead pre-prints the entire static letter once (static hoisting) and marks the few fill-in blanks — name, date, amount — with sticky tabs (patch flags), then keeps a **single index card listing only the blanks** (the block's `dynamicChildren`). To produce the next letter you ignore the printed body entirely and fill in only the tabbed blanks from the index card. The amount of work depends on the number of blanks, not the length of the letter.

## How this codebase implements it

- **Compiler annotates.** During transform, `transformElement` computes each element's `patchFlag` from its bindings (dynamic class → `CLASS`, `{{x}}` → `TEXT`, etc.) and emits it as the 4th argument to `createElementVNode`/`createBlock`.
- **Block capture at runtime.** `openBlock()` pushes a fresh `currentBlock` array; every `createBaseVNode` with `patchFlag > 0` pushes itself onto it (`vnode.ts:516-532`); `setupBlock`/`createBlock` snapshots that array onto the block vnode's `dynamicChildren` and pops the stack. So a block vnode carries a flat list of its dynamic descendants.
- **Fast patch path.** When `patchElement` sees `n1.dynamicChildren`, it calls `patchBlockChildren` (`renderer.ts:968`) — a flat loop over `dynamicChildren`, patching each against its old counterpart by index (structure is stable, so index alignment is valid). Static siblings are never visited.
- **Flag-directed prop patch.** With a non-zero `patchFlag`, `patchElement` patches only the flagged aspects (`:903-957`) instead of full prop diffing. `FULL_PROPS` (dynamic key) forces full diff; `BAIL` (`-2`) opts out of optimisation entirely (hand-written render functions).
- **Hoisting/caching.** `cacheStatic.ts` classifies nodes via `ConstantTypes` (NOT_CONSTANT → CAN_SKIP_PATCH → CAN_CACHE → CAN_STRINGIFY) and hoists `CAN_CACHE`+ nodes to module scope; `stringifyStatic` (compiler-dom, non-browser) turns big static runs into one string + `insertStaticContent`.
- **Fragment flags.** `STABLE_FRAGMENT`/`KEYED_FRAGMENT`/`UNKEYED_FRAGMENT` tell the renderer how to treat `v-for` output (stable structure → block fast path; keyed → full keyed diff per `08-concept`).

**Tradeoffs:** this is the tight coupling between compiler and runtime — they must agree on every flag's meaning (a versioned contract). Hand-written render functions and dynamic key sets forgo the optimisation (`FULL_PROPS`/`BAIL`). The complexity lives in `transformElement` + the block stack, but the runtime payoff is dramatic.

## What goes wrong in a rewrite

- **Decoupling flag meanings** between compiler and runtime → wrong patches (e.g. runtime treats `1<<3` as STYLE while compiler meant PROPS). The enum *is* a wire protocol; version it.
- **Index-aligning `dynamicChildren` when structure isn't actually stable** → patches the wrong node. Blocks rely on the invariant that dynamic-descendant *count and order* are stable; `v-if`/`v-for` must each open their own block to preserve it.
- **Forgetting `BAIL`/`FULL_PROPS` escape hatches** → optimised path applied to render functions that don't satisfy its assumptions, dropping updates.
- **Hoisting non-constant nodes** → shared mutable vnode across renders → cross-render state bleed.
- **Not opening a block per `v-if` branch / `v-for`** → dynamic children from different structures collide in one flat list.
- **Treating patch flags as optional** in the runtime → you lose the entire performance thesis of Vue 3; you've built a generic VDOM.

## Canonical reading list

- **Vue.js guide — "Rendering Mechanism" → "Compiler-Informed Virtual DOM"** (vuejs.org/guide/extras/rendering-mechanism). The maintainers' own explanation of patch flags, block tree, and static hoisting. Read in full — it is the spec for this concept.
- **The Vue Template Explorer** (`packages-private/template-explorer`, or play.vuejs.org template explorer). *Use it*: paste a template, watch the generated render function and patch-flag comments. The single best way to internalise this.
- **Evan You — "Compiler-informed Virtual DOM" VueConf talk.** The origin story and benchmarks.
- **`packages/shared/src/patchFlags.ts`** — read every flag's doc comment; each explains the exact runtime behaviour it unlocks.
- **"Static Tree Hoisting" — Vue 2.6 → 3 compiler notes** and the **`cacheStatic.ts` `ConstantTypes` enum** comments. Read the four constant levels and what each enables.

## Toy example

```js
// Patch-flag-directed patching + a block's flat dynamicChildren — isolated.
const TEXT = 1, CLASS = 1 << 1, PROPS = 1 << 3

// "Compiled" render fn: static scaffolding + 2 dynamic nodes captured in a block.
function render(ctx) {
  const dynamicChildren = []
  const vnode = (tag, props, children, patchFlag) => {
    const n = { tag, props, children, patchFlag, el: null }
    if (patchFlag > 0) dynamicChildren.push(n)   // BLOCK CAPTURE
    return n
  }
  const tree = {
    tag: 'div', props: { class: 'card' },        // static wrapper, NOT captured
    children: [
      vnode('h1', null, 'Static Title', 0),       // patchFlag 0 -> static, not captured
      vnode('span', null, ctx.count, TEXT),        // dynamic text -> captured
      vnode('button', { class: ctx.cls }, 'Go', CLASS), // dynamic class -> captured
    ],
    patchFlag: 0,
  }
  tree.dynamicChildren = dynamicChildren           // flat list of only dynamic nodes
  return tree
}

// Update: diff ONLY dynamicChildren, and only the flagged aspect of each.
function patchBlock(oldTree, newTree) {
  const a = oldTree.dynamicChildren, b = newTree.dynamicChildren
  for (let i = 0; i < b.length; i++) {             // flat loop, ignores static <div>/<h1>
    const o = a[i], n = b[i]
    n.el = o.el
    if (n.patchFlag & TEXT && o.children !== n.children)
      console.log('update text ->', n.children)
    if (n.patchFlag & CLASS && o.props.class !== n.props.class)
      console.log('update class ->', n.props.class)
    // note: no full prop diff, no visit to the static <h1> or wrapper <div>
  }
}

const t1 = render({ count: 1, cls: 'a' })
const t2 = render({ count: 2, cls: 'b' })
patchBlock(t1, t2)
// => "update text -> 2"   "update class -> b"   (2 ops; static title never touched)
```

The real system generates these flags in `transformElement`, captures blocks via `openBlock`/`createBlock`, and adds hoisting + stringification on top.
