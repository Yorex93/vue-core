# Version Numbers & Dirty-Checking (globalVersion, link versions)

## Where this appears in the codebase

- `packages/reactivity/src/dep.ts` — `export let globalVersion = 0` (`:19`); `Dep.version` (`:68`); `Dep.trigger()` bumps both `this.version++` and `globalVersion++` (`:167-171`, increment at `:168-169`); `Link.version` (`:39`) and the versioning comment block (`:34-54`).
- `packages/reactivity/src/effect.ts` — `isDirty()` (`:353-370`) compares `link.dep.version !== link.version`; `refreshComputed()` (`:376-430`) with the global fast-path at `:387-390`.
- `packages/reactivity/src/computed.ts` — `ComputedRefImpl.globalVersion` cache (`:82`, initialised to `globalVersion - 1`) and the getter calling `refreshComputed` (`:131-145`).

## Concept explained from first principles

How does an effect decide whether it actually needs to re-run? The cheapest possible answer is a **monotonic counter comparison**.

Give every reactive cell (`Dep`) a `version` integer, starting at 0, incremented on every change. When a subscriber reads a dep, it records the dep's *current* version onto the connecting `Link` (`link.version = dep.version`). Later, to check "is this subscriber stale?", walk its links and compare: if any `link.version !== link.dep.version`, a dep changed since the last read → dirty → re-run. Otherwise, nothing it cares about moved → skip.

This converts dirty-checking from "did the value deep-equal change?" into a single integer compare per dependency — no value comparison, no deep traversal.

On top of that, Vue keeps a **`globalVersion`**: one counter bumped on *every* trigger anywhere in the application. A computed caches the `globalVersion` it last saw. If, when re-checked, the global counter hasn't moved, then *nothing in the entire app has changed*, so the computed cannot possibly be stale — it returns instantly without even walking its own dependency list. This is the lazy-computed fast path.

## Mental model

Think of a **library book with a "last revised" stamp** (the dep's `version`). When you photocopy a page you note the revision number on your copy (the `link.version`). To know if your copy is outdated you don't re-read the book — you just compare stamps. The `globalVersion` is the **library's master edit log**: if the whole library hasn't logged a single edit since you last checked, your copies are *all* guaranteed current and you can skip even looking at individual stamps.

## How this codebase implements it

- **Two-level versioning.** `Dep.version` is local (this cell changed); `globalVersion` is global (something, somewhere, changed). Both bump together in `Dep.trigger` (`dep.ts:167-171`).
- **Dirty-check** (`isDirty`, `effect.ts:353-370`): iterates the subscriber's deps; returns `true` on the first `link.dep.version !== link.version`. For deps that are *computed*, it first calls `refreshComputed` (because the computed might recompute to the same value and bump nothing, or recompute and bump) before comparing — chained computeds resolve correctly.
- **Global fast-path** (`refreshComputed`, `effect.ts:387-390`): `if (computed.globalVersion === globalVersion) return`. This is the single highest-leverage line for apps with many computeds: an untouched computed accessed repeatedly costs one integer compare.
- **Version sync on read.** After a computed refresh, the reading link's version is synced to the dep's version (`computed.ts:141-142`) so the next dirty-check sees them equal.
- **Sentinel `-1`.** During an effect run, `prepareDeps` sets `link.version = -1` (`effect.ts:312-322`) to mean "not yet re-read this run." This sentinel does double duty: it drives `cleanupDeps` pruning (see `03-concept`) *and* is distinct from any real version (which start at 0).

**Tradeoffs:** integer versions can in theory overflow, but at JS `Number` precision (2^53) this is a non-issue. The scheme assumes *every* mutation path bumps the version — miss one and you get a silent stale read, the nastiest class of reactivity bug. The benefit is that dirty-checking is essentially free.

## What goes wrong in a rewrite

- **Comparing values instead of versions** → you reintroduce deep-equality cost and lose the whole optimisation.
- **Forgetting to bump `globalVersion` on some mutation path** → computeds that read that path believe the world is unchanged and serve stale values. This is invisible in tests that only exercise the common path.
- **Not syncing `link.version` after a read** → the dep looks perpetually dirty, causing infinite or excessive re-runs.
- **Initialising the computed's cached `globalVersion` to the current value** instead of `globalVersion - 1` → the very first access wrongly takes the "nothing changed" fast path and never computes. The code deliberately initialises to `globalVersion - 1` (`computed.ts:82`) to force the first evaluation.
- **Reusing version `0` as a sentinel** instead of `-1` → collides with the legitimate initial version.

## Canonical reading list

- **"A Hundred Impossibilities" / Glitch-free propagation — Reactive programming literature.** Start with the **SolidJS docs, "Reactivity" + the "Memo" section** (docs.solidjs.com) — Solid uses an equivalent version/clock scheme; reading it cross-validates Vue's approach.
- **Paper: "A Survey on Reactive Programming", Bainomugisha et al., ACM Computing Surveys 2013.** Read §3 on "glitches" and propagation correctness — version numbers are one solution to the glitch problem.
- **MobX internals doc — "globalState.runId" / "derivation"** (the MobX source `core/derivation.ts`). MobX uses a near-identical observed-version comparison; reading it shows the pattern is industry-standard, not Vue-specific.
- **Vue 3 source comment block, `reactivity/src/dep.ts:34-54`** — the maintainers' own inline explanation of the version protocol. Read it directly; it is the authoritative spec for this file.
- **"Build Your Own React/Reactivity" — Ryan Carniato's "SolidJS under the hood" talks (YouTube).** Watch the memo/clock segment for the mental model.

## Toy example

```js
// Version-based dirty checking + a global fast-path, in isolation.
let globalVersion = 0
let activeSub = null

class Dep {
  constructor() { this.version = 0; this.subs = [] }
  track() {
    if (activeSub) {
      let link = activeSub.links.get(this)
      if (!link) activeSub.links.set(this, (link = { dep: this, version: -1 }))
      link.version = this.version          // sync on read
      this.subs.push(activeSub)
    }
  }
  trigger() { this.version++; globalVersion++ }  // both counters move
}

function isDirty(sub) {
  for (const link of sub.links.values())
    if (link.dep.version !== link.version) return true   // single int compare
  return false
}

class Computed {
  constructor(fn) {
    this.fn = fn; this.links = new Map()
    this.cachedGlobal = globalVersion - 1   // force first eval
    this.value = undefined; this.dep = new Dep()
  }
  get() {
    this.dep.track()
    if (this.cachedGlobal === globalVersion) return this.value  // GLOBAL FAST PATH
    this.cachedGlobal = globalVersion
    if (this.value === undefined || isDirty(this)) {
      const prev = activeSub; activeSub = this; this.links.clear()
      this.value = this.fn()
      activeSub = prev
    }
    return this.value
  }
}

// demo
const a = new Dep(); let raw = 2
const sq = new Computed(() => { a.track(); console.log('computing'); return raw * raw })
console.log(sq.get())   // "computing" 4   (first eval forced)
console.log(sq.get())   // 4               (global fast-path, no "computing")
raw = 3; a.trigger()    // bumps versions
console.log(sq.get())   // "computing" 9   (dirty -> recompute)
```

The real implementation interleaves this with the linked-list graph (`03-concept`) and the `-1` sentinel shared with dependency cleanup.
