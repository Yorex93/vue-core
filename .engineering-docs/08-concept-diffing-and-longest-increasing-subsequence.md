# Diffing & Longest Increasing Subsequence (LIS)

## Where this appears in the codebase

- `packages/runtime-core/src/renderer.ts` — `patch()` dispatcher (`:379-496`); `patchChildren` (the children-diff router); `patchUnkeyedChildren` (`:1737-1794`); **`patchKeyedChildren`** (`:1797-2039`) — the five-step keyed diff; **`getSequence(arr)`** (`:2559-2598`) — the LIS computation; `move()` for repositioning nodes; `patchElement` (`:827-965`).

## Concept explained from first principles

When a list of child vnodes changes, the renderer must transform the old list into the new one using the fewest DOM operations. DOM moves/inserts/removes are expensive (layout, reflow), so minimising them matters.

The easy cases are common: items appended, prepended, or edited in place. A good diff handles those in **O(n)** by matching a common prefix and suffix first. The hard case is **reordering** — the same items in a different order, e.g. `[A,B,C,D]` → `[D,A,B,C]`. Here you want to move as few nodes as possible.

Key insight: if items keep their *relative order*, they don't need to move — only items that break the order do. Finding the largest set of items already in the correct relative order is exactly the **Longest Increasing Subsequence** problem. Map each new-list position to its index in the old list; the LIS of that index array is the set of nodes that can **stay put**. Everything else gets moved (or mounted). For `[D,A,B,C]` the LIS is `A,B,C` (3 nodes stay), so only `D` moves — one operation instead of four.

LIS in **O(n log n)** uses patience sorting: maintain `result` = indices of the current best increasing subsequence; for each element, binary-search where it fits, extend or replace, and keep a predecessor array `p` to reconstruct the actual sequence at the end.

`key`s are what make this possible: they identify "the same logical item" across renders so old and new can be paired. Without keys, the diff degrades to positional matching.

## Mental model

Imagine **renumbering seats in a theatre row**. People (keyed nodes) are already seated; you have a new seating chart. Asking everyone to stand and re-sit is chaos. Instead you find the **longest run of people already sitting in the correct left-to-right order** — they don't move at all. Only the few people out of order get up and squeeze into their new spots, using the seated people as fixed landmarks. LIS finds that longest already-correct run; the rest is minimal shuffling.

## How this codebase implements it

The five steps of `patchKeyedChildren` (`renderer.ts:1797-2039`):

1. **Sync from start** (`:1813-1837`): walk both lists from index 0, patching nodes with the same type+key, stop at first mismatch. Handles "edit head / append after."
2. **Sync from end** (`:1839-1864`): walk both from the end inward, same logic. Handles "edit tail / prepend before." Steps 1-2 together resolve the overwhelmingly common cases in pure O(n).
3. **Mount remaining new** (`:1866-1894`): if the old list is exhausted but new nodes remain, mount them at the right anchor.
4. **Unmount remaining old** (`:1896-1908`): if new is exhausted but old remains, remove them.
5. **Unknown middle** (`:1910-2038`): the genuine reorder. Build `keyToNewIndexMap` (key → new index) for O(1) lookup. Walk the old middle, for each old node find its new index, patch it, and record `newIndexToOldIndexMap[newIndex] = oldIndex + 1` (0 means "no old node → must mount"). Track `moved` (set when a new index is smaller than the running max — order broke). If `moved`, call `getSequence(newIndexToOldIndexMap)` to get the LIS. Then iterate the new middle **backwards** (so already-placed later siblings anchor earlier insertions): mount where the map is 0, otherwise `move()` only if the position is *not* in the LIS.

`getSequence` (`:2559-2598`) is the textbook O(n log n) patience-sort LIS with a predecessor array for backtracking. It skips `0` entries (those are mounts, not movable old nodes).

`patchUnkeyedChildren` (`:1737-1794`) is the cheap fallback: patch the common length pairwise, then mount or unmount the tail difference — no LIS, because without keys there's no reliable pairing.

**Tradeoffs:** the keyed algorithm is intricate and the source of subtle historical bugs, but it's near-optimal for real-world list edits. The backward iteration and the `+1` offset in the index map are easy to get wrong.

## What goes wrong in a rewrite

- **Skipping prefix/suffix sync** and going straight to LIS → you compute O(n log n) for the trivial append case and move nodes that didn't need moving.
- **Iterating the middle forward instead of backward** → inserted nodes lack a stable anchor (the next sibling may not be placed yet), producing wrong order.
- **Off-by-one in `newIndexToOldIndexMap`** — using `0` both as "no old node" and as a valid old index `0`. The `+1` offset is mandatory.
- **Computing LIS unconditionally** — wasteful when `moved` is false (no reordering happened).
- **Index-based keys (`:key="index"`)** — defeats pairing on insert/remove, causing component state and DOM to "bleed" between items. (A correctness footgun for *users*, but a rewrite must document why keys must be stable identities.)
- **Mishandling same-key-different-type** — must unmount+remount, not patch.

## Canonical reading list

- **"Introduction to Algorithms" (CLRS) — LIS / patience sorting**; and the classic write-up **"Longest Increasing Subsequence" on Wikipedia** (read the O(n log n) algorithm with the predecessor array — it matches `getSequence` almost line for line).
- **Vue 3 source: `renderer.ts:2559-2598`** with the original commit comment crediting the algorithm (the function references the standard patience-sort approach). Read it beside the Wikipedia pseudocode.
- **"React's diff algorithm" / "Inferno & the keyed diff"** — Dominic Gannaway's writings on Inferno's keyed reconciliation (the algorithm Vue 3's was influenced by). Search "Inferno keyed children diff". Read the prefix/suffix + LIS description.
- **snabbdom `updateChildren`** (github.com/snabbdom/snabbdom, `src/init.ts`) — the two-pointer keyed diff (without LIS) that Vue 2 used; read it to appreciate what LIS adds.
- **"Grokking Algorithms", Aditya Bhargava — chapter on dynamic programming** (Manning) — gentle on-ramp to LIS if CLRS is too dense.

## Toy example

```js
// O(n log n) Longest Increasing Subsequence with reconstruction (the heart of the keyed diff).
function getSequence(arr) {
  const p = arr.slice()          // predecessor indices
  const result = [0]
  for (let i = 1; i < arr.length; i++) {
    const arrI = arr[i]
    if (arrI === 0) continue                     // 0 = "must mount", skip
    const last = result[result.length - 1]
    if (arr[last] < arrI) { p[i] = last; result.push(i); continue }
    // binary search: leftmost result index whose value >= arrI
    let lo = 0, hi = result.length - 1
    while (lo < hi) { const mid = (lo + hi) >> 1; arr[result[mid]] < arrI ? lo = mid + 1 : hi = mid }
    if (arrI < arr[result[lo]]) { if (lo > 0) p[i] = result[lo - 1]; result[lo] = i }
  }
  // backtrack to materialise the actual subsequence of indices
  let u = result.length, v = result[u - 1]
  while (u-- > 0) { result[u] = v; v = p[v] }
  return result                  // indices into arr that form the LIS
}

// Using it to minimise moves: old=[A,B,C,D], new=[D,A,B,C]
// new->old index map (1-based, 0 = new node): D=4,A=1,B=2,C=3  => [4,1,2,3]
const map = [4, 1, 2, 3]
const keep = new Set(getSequence(map))   // indices in `new` that stay put
console.log('LIS indices to keep:', getSequence(map))  // [1,2,3]  (A,B,C stay)
for (let i = map.length - 1; i >= 0; i--) {            // walk backwards
  if (map[i] === 0) console.log('mount new at', i)
  else if (!keep.has(i)) console.log('MOVE node at new index', i)  // only D moves
}
// => "MOVE node at new index 0"  (just D) — one DOM move instead of four
```

The real `patchKeyedChildren` wraps this in the prefix/suffix sync, the `keyToNewIndexMap`, the `moved` short-circuit, and actual `patch`/`move`/`unmount` host operations.
