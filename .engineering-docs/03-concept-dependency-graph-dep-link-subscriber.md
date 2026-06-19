# Dependency Graph: Dep / Link / Subscriber (Intrusive Doubly-Linked Lists)

## Where this appears in the codebase

- `packages/reactivity/src/dep.ts` — `class Link` (`:32-62`), `class Dep` (`:67-205`), the `targetMap` registry (`:234-240`), `Dep.track()` (`:108-165`), `Dep.notify()` (`:173-204`), `addSub` helper (`:207-232`).
- `packages/reactivity/src/effect.ts` — the `Subscriber` interface (`:58-83`), `class ReactiveEffect` (`:87-228`) which implements it, `prepareDeps`/`cleanupDeps` (`:312-351`), and `removeSub`/`removeDep` link-surgery helpers.
- `packages/reactivity/src/computed.ts` — `ComputedRefImpl` (`:47-154`) is *also* a `Subscriber` (it depends on things) *and* owns a `Dep` (things depend on it) — the dual nature that makes the graph bipartite-with-bridges.

## Concept explained from first principles

The reactive system must answer two questions fast: (a) *given a changed property, who must re-run?* and (b) *given an effect about to re-run, what does it currently depend on (so stale deps can be dropped)?* That is a **many-to-many relationship**: one property has many subscribers; one subscriber reads many properties.

The naive model (Vue pre-3.5, and the toy in `02-concept`) stores `dep = Set<effect>` and `effect.deps = Set<dep>`. It works but allocates Sets, and every effect run rebuilds them, churning the garbage collector.

The 3.5 model represents each *edge* of the relationship as a first-class object: a **`Link`**. A `Link` connects exactly one `Dep` to exactly one `Subscriber`. The trick is that the same `Link` object is simultaneously a node in **two** linked lists:

- The **dep's subscriber list** (threaded by `nextSub`/`prevSub`): all subscribers of this one dep.
- The **subscriber's dependency list** (threaded by `nextDep`/`prevDep`): all deps this one subscriber reads.

This is an **intrusive doubly-linked list**: the list pointers live *inside* the edge node, not in a separate container. Because it's doubly-linked, removing an edge from both lists is O(1) — no scanning, no Set rehash. Because links are reused across runs (cached on `dep.activeLink`), steady-state re-runs allocate nothing.

## Mental model

Picture a **switchboard with patch cables**. Each `Dep` is a jack on the left wall (a reactive property). Each `Subscriber` is a jack on the right wall (an effect/computed). A `Link` is one **patch cable** plugged into both. Now: every cable plugged into a given left-jack is clipped together top-to-bottom in a vertical bundle (the dep's `subs` list); every cable plugged into a given right-jack is clipped together in its own bundle (the subscriber's `deps` list). Each cable belongs to two bundles at once. To unplug a cable you just unclip it from both bundles — instant, no searching the whole board.

## How this codebase implements it

- **`Link` fields** (`dep.ts:32-62`): `sub`, `dep`, `version` (for dirty-check, see `04-concept`), the four list pointers `nextDep/prevDep/nextSub/prevSub`, and `prevActiveLink` (saves the prior `dep.activeLink` so reuse is reentrancy-safe).
- **Link reuse, not recreation.** `Dep.track()` (`:108-165`) checks `dep.activeLink`: if a link to the *current* subscriber already exists it is reused (and moved to the tail to preserve access order, `:134-150`); only otherwise is a new `Link` allocated (`:113-126`). This is the allocation win.
- **Mark-and-sweep per run.** Before an effect runs, `prepareDeps` (`effect.ts:312-322`) walks its dep list and sets every `link.version = -1` (sentinel: "not seen yet this run") and installs each link as its dep's `activeLink`. During the run, accessed deps get their link's version refreshed. After the run, `cleanupDeps` (`:324-351`) walks the list **in reverse** and unplugs any link still at version `-1` — those deps were not read this time and must be dropped. This is how `v-if` branches correctly stop depending on no-longer-read state.
- **Reverse notification.** `Dep.notify()` (`:173-204`) iterates `subs` from the tail backward inside a `startBatch`/`endBatch` pair, so re-runs are deferred and de-duplicated (see `05-concept`).
- **Computed as bridge.** When a computed's dep is triggered, `notify` also propagates to the computed's *own* dep (`:198`), so chains `ref → computed → computed → effect` flow correctly.

**Tradeoffs:** the code is genuinely hard to read — pointer surgery, sentinel versions, two lists per node. The maintainers traded readability for measurably lower GC pressure and faster steady-state updates. This is the most subtle file set in the repo.

## What goes wrong in a rewrite

- **Single-list thinking.** If you only keep the dep→subs list and rebuild subscriber→deps each run, you lose O(1) cleanup and reintroduce allocation churn — you've rebuilt Vue 3.0, not 3.5.
- **Forgetting `prevActiveLink`** → reentrancy bugs: a computed read *inside* an effect run clobbers the outer `activeLink` and corrupts the lists.
- **Cleanup direction.** Sweeping forward while removing nodes invalidates your traversal pointer; the code sweeps from the tail for a reason (`:324-351`).
- **Not moving reused links to the tail** → access-order drift, which (combined with the version scheme) can cause stale links to survive a sweep.
- **Memory leaks.** If `stop()`/`removeSub` doesn't unplug from *both* lists, the dep retains a dead subscriber forever — the classic listener leak.

## Canonical reading list

- **"Introduction to Algorithms" (CLRS), 3rd/4th ed., Cormen et al. — §10.2 "Linked Lists."** Read the doubly-linked-list operations (insert/delete) and note O(1) deletion with a node handle — exactly what `Link` exploits.
- **Vue 3.5 release notes / RFC discussion — "Reactivity optimizations"**, on the vuejs/core GitHub (search PR #10397 "perf(reactivity): use doubly-linked list"). Read the PR description: the maintainers explain the Set→linked-list motivation directly.
- **"Crafting Interpreters", Robert Nystrom — "Garbage Collection" chapter** (craftinginterpreters.com, free). Read for *why* allocation churn and GC pressure matter enough to justify intrusive lists.
- **preactjs/preact signals or maverick-js/signals source** — read the `Node`/link structures; the same intrusive-list pattern recurs across modern signal libraries, which validates the design.
- **Wikipedia: "Intrusive linked list"** plus the Linux kernel `list.h` doc — the canonical real-world example of nodes carrying their own pointers.

## Toy example

```js
// Intrusive bipartite dependency graph in isolation.
// A Link is a node in BOTH the dep.subs list and the sub.deps list.

class Link {
  constructor(sub, dep) {
    this.sub = sub; this.dep = dep
    this.nextDep = this.prevDep = null   // position in sub's dependency list
    this.nextSub = this.prevSub = null   // position in dep's subscriber list
  }
}

class Dep {
  constructor() { this.subs = null /* tail */; this.activeLink = null }
  track(sub) {
    let link = this.activeLink
    if (!link || link.sub !== sub) {
      link = this.activeLink = new Link(sub, this)
      // push into dep's subscriber list (at tail)
      link.prevSub = this.subs
      if (this.subs) this.subs.nextSub = link
      this.subs = link
      // push into sub's dependency list (at tail)
      link.prevDep = sub.depsTail
      if (sub.depsTail) sub.depsTail.nextDep = link
      else sub.deps = link
      sub.depsTail = link
    }
    return link
  }
  notify() { for (let l = this.subs; l; l = l.prevSub) l.sub.run() } // reverse walk
}

class Subscriber {
  constructor(fn) { this.fn = fn; this.deps = this.depsTail = null }
  run() { this.fn() }
  stop() {                                 // O(1) unplug from BOTH lists
    for (let l = this.deps; l; l = l.nextDep) {
      if (l.prevSub) l.prevSub.nextSub = l.nextSub
      if (l.nextSub) l.nextSub.prevSub = l.prevSub
      if (l.dep.subs === l) l.dep.subs = l.prevSub
      if (l.dep.activeLink === l) l.dep.activeLink = null
    }
    this.deps = this.depsTail = null
  }
}

// demo
const price = new Dep(), qty = new Dep()
const total = new Subscriber(() => console.log('recompute total'))
price.track(total); qty.track(total)   // total depends on both
price.notify()                          // -> "recompute total"
total.stop()                            // unplug all edges in O(1) each
price.notify()                          // (silence)
```

The real `Link` adds `version` (`04-concept`), `prevActiveLink` for reentrancy, and the `prepareDeps`/`cleanupDeps` mark-and-sweep that prunes deps no longer read.
