# Bitfield Flags as a Design Idiom

## Where this appears in the codebase

- `packages/shared/src/shapeFlags.ts` — `ShapeFlags` (vnode kind + children shape).
- `packages/shared/src/patchFlags.ts` — `PatchFlags` (compiler→runtime change hints; see `09-concept`).
- `packages/shared/src/slotFlags.ts` — `SlotFlags` (`STABLE`/`DYNAMIC`/`FORWARDED`).
- `packages/reactivity/src/effect.ts` — `EffectFlags` (`:41-53`): `ACTIVE`, `RUNNING`, `TRACKING`, `NOTIFIED`, `DIRTY`, `ALLOW_RECURSE`, `PAUSED`, `EVALUATED`.
- `packages/runtime-core/src/scheduler.ts` — `SchedulerJobFlags` (`:5-25`): `QUEUED`, `PRE`, `ALLOW_RECURSE`, `DISPOSED`.
- Consumed pervasively: `renderer.ts` `patch` dispatch (`vnode.shapeFlag & ShapeFlags.COMPONENT`), `patchElement` (`patchFlag & PatchFlags.TEXT`), effect state machine (`flags & EffectFlags.RUNNING`).

## Concept explained from first principles

An object often has many independent boolean attributes. A vnode is *an element OR a component*, *with text OR array OR slot children*; an effect is *active*, *running*, *tracking*, *dirty*, *notified*… Representing each as a separate boolean field costs one property (and often 4–8 bytes + property-map overhead) each, and checking several means several property reads.

A **bitfield** packs many booleans into the bits of a single integer. Assign each flag a distinct power of two (`1`, `1<<1`, `1<<2`, …) so it owns one bit. Then:
- **Set** a flag: `flags |= FLAG`.
- **Clear** a flag: `flags &= ~FLAG`.
- **Test** a flag: `flags & FLAG` (non-zero if set).
- **Combine** flags: `A | B` is "A and B"; testing `flags & (A | B)` asks "either A or B".

One integer holds up to 31 independent booleans (JS bitwise ops are 32-bit signed; one bit reserved for sign — which is also why Vue uses *negative* sentinels like `PatchFlags.CACHED = -1`, `BAIL = -2` deliberately outside the positive-bit space). Tests become single machine-friendly bitwise ANDs, and dispatch (`switch (true) { case flags & X: }`) is branch-cheap.

Because the values are powers of two, you can also encode "is this an element-or-component?" as a precomposed mask (`ShapeFlags.COMPONENT = STATEFUL_COMPONENT | FUNCTIONAL_COMPONENT`) and test it in one operation.

## Mental model

A bitfield is a **row of light switches on one panel**, where the panel's state is a single number you read by which switches are up. Instead of carrying a clipboard with twenty yes/no checkboxes (twenty fields), you glance at the panel's binary readout. Flipping switch #5 doesn't disturb the others (`|=`/`&=~` are surgical). Asking "is the kitchen *or* the hall light on?" is one look at a two-switch mask, not two separate trips. The whole panel is one integer you pass around cheaply.

## How this codebase implements it

- **One bit per concept, powers of two.** Each enum assigns `1 << n`. `ShapeFlags` interleaves *node kind* (`ELEMENT=1`, `STATEFUL_COMPONENT=1<<2`, `TELEPORT=1<<6`, `SUSPENSE=1<<7`) with *children shape* (`TEXT_CHILDREN=1<<3`, `ARRAY_CHILDREN=1<<4`, `SLOTS_CHILDREN=1<<5`) in one integer, so a vnode's `shapeFlag` answers both questions.
- **Precomposed masks.** `ShapeFlags.COMPONENT = STATEFUL_COMPONENT | FUNCTIONAL_COMPONENT` lets `patch` ask "is this any kind of component?" in one AND.
- **State machines as flags.** `EffectFlags` turns the effect's lifecycle into bit transitions: `prepareDeps`/`run` set `RUNNING`, the batch system sets `NOTIFIED`, dirty-checks read `DIRTY`, computeds set `EVALUATED`. The whole effect status is one integer mutated with `|=`/`&=~` (`effect.ts:41-53` and throughout).
- **Scheduler jobs** carry `SchedulerJobFlags` (`QUEUED` prevents double-enqueue, `PRE` orders pre-flush, `DISPOSED` skips unmounted jobs, `ALLOW_RECURSE` permits self-requeue) — all on one `job.flags` integer (`scheduler.ts:5-25`).
- **Negative sentinels.** `PatchFlags.CACHED=-1`/`BAIL=-2` live outside the positive bit-space precisely so `patchFlag > 0` cleanly means "has dynamic bits worth checking," while negatives mean "special, don't treat as a bitmask."
- **Enum inlining.** `scripts/inline-enums.js` replaces these `const enum` members with their literal numbers at build time, so there's no runtime enum object — the flags cost nothing but the integer.

**Tradeoffs:** bitfields are *opaque* — `shapeFlag === 6` is unreadable without the enum; debugging needs the names (Vue ships `PatchFlagNames` for devtools). You're capped at ~31 flags per integer. Mixing two orthogonal concerns (kind + children) in one field is dense. But the wins — memory, single-op tests, cheap masks, fast dispatch on the hottest paths — are exactly where a rendering engine needs them.

## What goes wrong in a rewrite

- **Using separate booleans / a Set of strings** on hot paths → more memory and multiple property reads per check; measurable in tight diff/effect loops.
- **Non-power-of-two values** → flags overlap bits and corrupt each other; `A | B` and `A & B` produce nonsense.
- **`==` instead of `&` for tests** → `flags == ShapeFlags.ELEMENT` is false whenever *any other* bit is also set; you must mask with `&`.
- **Exceeding 31 bits** in JS → bit 32 hits the sign bit and `1 << 31` goes negative; silent wraparound. (Vue reserves the negative space intentionally for sentinels.)
- **Treating negative sentinels as bitmasks** → `CACHED (-1)` has *all* bits set, so `(-1) & ANY_FLAG` is truthy for everything; the `patchFlag > 0` guard exists to prevent this.
- **Losing the names** → undebuggable; ship a number→name map for dev/devtools.
- **Forgetting to clear a flag** (`&= ~FLAG`) → stale state in the effect/job state machine, e.g. a job stuck `QUEUED` and never re-enqueued.

## Canonical reading list

- **"Hacker's Delight", Henry S. Warren Jr. (2nd ed.) — Ch. 2 "Basics" (bitwise tricks).** The canonical reference for bit manipulation; read the set/clear/test idioms.
- **MDN — "Bitwise operators" + "Bitwise AND/OR/NOT" + the note on 32-bit signed coercion** (developer.mozilla.org). Essential JS-specific detail: why `1 << 31` is negative and why ops are 32-bit.
- **"Computer Systems: A Programmer's Perspective" (CS:APP), Bryant & O'Hallaron — §2.1 "Information Storage" (bit-level representation) and the bit-vector/set examples.** Read the bit-vector-as-set section — `ShapeFlags` *is* a bit-vector set.
- **Vue 3 source: `packages/shared/src/shapeFlags.ts`, `patchFlags.ts`, `slotFlags.ts`, and `reactivity/src/effect.ts:41-53`.** Tiny files; read all four to see the idiom applied to four different domains.
- **"The Art of Computer Programming, Vol. 4A — Combinatorial Algorithms", Knuth — §7.1.3 "Bitwise tricks and techniques."** Deep reference if you want rigour; skim the masks/flags portions.

## Toy example

```js
// Bitfield flags from scratch: set / clear / test / combine. Isolated.
const ShapeFlags = {
  ELEMENT:              1,        // 0b00001
  FUNCTIONAL_COMPONENT: 1 << 1,   // 0b00010
  STATEFUL_COMPONENT:   1 << 2,   // 0b00100
  TEXT_CHILDREN:        1 << 3,   // 0b01000
  ARRAY_CHILDREN:       1 << 4,   // 0b10000
}
// precomposed mask: "any kind of component"
ShapeFlags.COMPONENT = ShapeFlags.STATEFUL_COMPONENT | ShapeFlags.FUNCTIONAL_COMPONENT

// build a vnode's flag: a stateful component with array children
let flag = 0
flag |= ShapeFlags.STATEFUL_COMPONENT          // SET
flag |= ShapeFlags.ARRAY_CHILDREN              // SET another
console.log(flag.toString(2).padStart(5, '0')) // "10100"

// TEST (always mask with &, never ==)
console.log(!!(flag & ShapeFlags.COMPONENT))      // true  (one op, checks 2 bits)
console.log(!!(flag & ShapeFlags.ARRAY_CHILDREN)) // true
console.log(!!(flag & ShapeFlags.ELEMENT))        // false

// dispatch on it (the renderer's patch())
function patch(flag) {
  if (flag & ShapeFlags.COMPONENT) return 'processComponent'
  if (flag & ShapeFlags.ELEMENT)   return 'processElement'
  return 'processText'
}
console.log(patch(flag))                          // "processComponent"

// CLEAR a flag (e.g. effect leaving RUNNING state)
flag &= ~ShapeFlags.ARRAY_CHILDREN
console.log(flag.toString(2).padStart(5, '0'))    // "00100"

// negative sentinel pitfall (why patchFlag > 0 guards exist):
const CACHED = -1
console.log(!!(CACHED & ShapeFlags.ELEMENT))      // true for EVERY flag -> must guard with > 0
```

Vue applies this exact idiom to `ShapeFlags`, `PatchFlags`, `SlotFlags`, `EffectFlags`, and `SchedulerJobFlags`, then inlines the enum members to literals at build time.
