# Lazy Computed Evaluation

## Where this appears in the codebase

- `packages/reactivity/src/computed.ts` — `class ComputedRefImpl` (`:47-154`): the `_value` cache (`:51`), its own `dep` (`:55`), its `deps`/`depsTail` as a `Subscriber` (`:70-74`), `flags` initialised `DIRTY` (`:78`), `globalVersion` cache (`:82`), the value getter (`:131-145`), the setter (`:147-153`).
- `packages/reactivity/src/effect.ts` — `refreshComputed()` (`:376-430`) is the evaluation engine; `EffectFlags.EVALUATED` (`:41-53`); `ComputedRefImpl.notify()` queues into the computed batch (`computed.ts:117-129`).
- `packages/reactivity/src/dep.ts` — `addSub` lazy-subscription logic (`:207-232`): a computed only subscribes to *its* deps once it gains its first subscriber.

## Concept explained from first principles

A computed value (`const full = computed(() => first.value + ' ' + last.value)`) is a *derived* value. Two naive strategies both waste work:

- **Eager**: recompute the moment any dependency changes. Wasteful if nobody is currently reading the computed (e.g. it's behind a hidden `v-if`).
- **Always-recompute-on-read**: recompute every time `.value` is read. Wasteful if dependencies haven't changed since last read.

The correct strategy is **lazy + memoised**: compute only when (a) someone actually reads `.value`, *and* (b) a dependency has changed since the last computation. Otherwise return the cached `_value`. This is "pull-based with caching."

Two flags drive it: `DIRTY` (a dependency changed; the cache is suspect) and the cached value itself. Reading clears dirtiness by recomputing; a dependency change *sets* dirtiness without computing. The genius is the deferral: a computed buried under ten layers of other computeds costs nothing until its value is finally pulled toward an effect that renders to screen.

A computed is therefore **both** a producer and a consumer: it is a `Subscriber` to its own dependencies (it reads `first`/`last`) and it owns a `Dep` so that effects can subscribe to *it*. This dual role is why `ComputedRefImpl` implements the `Subscriber` interface and also holds a `dep`.

## Mental model

A computed is a **lazy accountant**. You can pile invoices on their desk all day (dependency changes) — they don't add anything up. Only when the CEO walks in and asks "what's the total?" (a read) does the accountant check: *have any new invoices arrived since I last totalled?* If yes, they re-add and report; if no, they hand over the figure they already wrote down. And if the accountant has no boss at all (no subscribers), they don't even bother filing the invoices (lazy subscription).

## How this codebase implements it

- **Born dirty.** `flags` start as `DIRTY` (`computed.ts:78`) and `globalVersion` starts at `globalVersion - 1` (`:82`), guaranteeing the first read computes.
- **Read = `track` + `refreshComputed` + return cache.** The getter (`computed.ts:131-145`) tracks the read (so the *reader* depends on the computed), calls `refreshComputed(this)`, then returns `_value`.
- **`refreshComputed`** (`effect.ts:376-430`): global fast-path first (`:387-390`, see `04-concept`); else, if dirty/never-evaluated, run the getter inside `prepareDeps`/`cleanupDeps` (so the computed tracks *its* deps), and **only overwrite `_value` if it actually changed** (`:416`). Equal recomputation does not bump the computed's own `dep.version`, so downstream subscribers are *not* needlessly woken — a key correctness/perf detail.
- **Lazy subscription.** A computed doesn't subscribe to its own dependencies until it gains its first subscriber (`addSub`, `dep.ts:207-232`). When the last subscriber leaves, it can stop tracking. This means an unobserved computed holds no live dependencies — no leaks, no wasted notifications.
- **Separate batch lane.** `ComputedRefImpl.notify()` (`computed.ts:117-129`) marks itself dirty and enqueues into the *computed* batch queue, which `endBatch` drains *before* the effect queue (`effect.ts:278-286`) — so computeds are marked stale before effects that read them run.
- **Writable computeds.** The setter (`computed.ts:147-153`) invokes a user-supplied setter, or warns in dev if read-only.

**Tradeoffs:** laziness means a computed can hold a stale `_value` indefinitely while unread — fine, because it refreshes on read. But it complicates reasoning ("when does this run?") and demands the version machinery to be exactly right.

## What goes wrong in a rewrite

- **Eager recomputation on dependency change** → wasted work for off-screen/unread computeds; defeats the purpose.
- **Skipping memoisation** → re-running an expensive getter on every read; O(reads) instead of O(changes).
- **Always overwriting `_value`** even when the recomputed result equals the old one → you bump the computed's version and wake all downstream effects for nothing. Vue gates the write on `hasChanged` (`effect.ts:416`).
- **Eager subscription** (subscribing to deps at creation) → unread computeds keep their dependencies alive, leaking and receiving pointless notifications.
- **Wrong batch ordering** (draining computeds *after* effects) → an effect reads a computed that hasn't been marked dirty yet and sees a stale value within the same tick.
- **Not handling the writable/setter case** → `computed({get, set})` silently breaks.

## Canonical reading list

- **Vue.js guide — "Computed Properties"** (vuejs.org/guide/essentials/computed) and **"Reactivity in Depth"**. Read the computed-caching section: it states the lazy+memoised contract this file enforces.
- **SolidJS docs — `createMemo`** (docs.solidjs.com/reference/basic-reactivity/create-memo). Solid's memo is the direct analogue; read it to see lazy derivation in another framework's words.
- **"Functional Reactive Programming", Stephen Blackheath & Anthony Jones (Manning).** Chapter on "cells"/behaviours and the pull-vs-push distinction — computed is a pull-based cell.
- **Knockout.js documentation — "Computed Observables: pure computeds"** (knockoutjs.com). KO explicitly distinguishes eager vs "pure" (lazy) computeds; reading the pure-computed rationale mirrors Vue's design choice almost exactly.
- **Vue 3 source: `reactivity/src/computed.ts` + the `refreshComputed` function in `effect.ts:376-430`.** Read these two together — the getter and the refresh engine are two halves of one idea.

## Toy example

```js
// Lazy, memoised computed with dirty-flagging — isolated.
let activeSub = null
const DIRTY = 1

class Computed {
  constructor(getter) {
    this.getter = getter
    this.value = undefined
    this.flags = DIRTY          // born dirty
    this.subs = []              // who reads me
    this.deps = []              // what I read
  }
  // called by my dependencies when THEY change
  notify() {
    if (!(this.flags & DIRTY)) {
      this.flags |= DIRTY
      this.subs.forEach(s => s.notify && s.notify())  // propagate dirtiness, don't compute
    }
  }
  get value_() {
    if (activeSub) this.subs.push(activeSub)           // reader depends on me
    if (this.flags & DIRTY) {                          // recompute ONLY if dirty
      const prev = activeSub; activeSub = this; this.deps = []
      const next = this.getter()
      activeSub = prev
      this.flags &= ~DIRTY
      this.value = next                                // memoise
    }
    return this.value
  }
}

class Signal {
  constructor(v) { this.v = v; this.subs = [] }
  get() { if (activeSub) this.subs.push(activeSub); return this.v }
  set(v) { this.v = v; this.subs.forEach(s => s.notify && s.notify()) }
}

// demo
const first = new Signal('Ada'), last = new Signal('Lovelace')
const full = new Computed(() => {
  console.log('computing full name')
  return first.get() + ' ' + last.get()
})
console.log(full.value_)  // "computing full name"  "Ada Lovelace"
console.log(full.value_)  // "Ada Lovelace"          (cached, no recompute)
last.set('Byron')         // marks full DIRTY, does NOT compute
console.log(full.value_)  // "computing full name"  "Ada Byron"
```

The real version adds the `globalVersion` fast-path (`04-concept`), value-equality gating before bumping its own version, lazy subscription, and the dual batch queue.
