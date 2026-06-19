# Batching & the Microtask Scheduler

## Where this appears in the codebase

- `packages/reactivity/src/effect.ts` — the reactivity-layer batch: `batch()` (`:251-260`), `startBatch()` (`:265-267`), `endBatch()` (`:273-310`), `batchDepth`/`batchedSub`/`batchedComputed` globals (`:247-249`).
- `packages/runtime-core/src/scheduler.ts` — the runtime-layer queue: `queueJob()` (`:99-117`), `findInsertionIndex()` binary search (`:78-97`), `flushJobs()` (`:214-268`), `queuePostFlushCb()` (`:125-140`), `flushPreFlushCbs()` (`:142-171`), `flushPostFlushCbs()` (`:173-209`), `nextTick()` (`:56-67`), `SchedulerJobFlags` (`:5-25`).
- `packages/runtime-core/src/renderer.ts` — the bridge: `setupRenderEffect` sets `effect.scheduler = () => queueJob(job)` (`:1589-1614`), so a reactive change *queues* a render rather than running it synchronously.

## Concept explained from first principles

If every state mutation synchronously re-rendered, then `count++; name = 'x'; items.push(y)` would trigger three full re-renders, and a parent + child both changing would render the child twice. Both are wasteful. The fix is **batching**: collect all the work triggered within a tick, de-duplicate it, order it, and run it *once* at a controlled flush point.

Vue batches at **two levels**:

1. **Reactivity batch (`effect.ts`)** — a `batchDepth` counter. Notifications between `startBatch()` and `endBatch()` are buffered into a queue; a subscriber is flagged `NOTIFIED` so it's enqueued at most once. The outermost `endBatch()` drains the queue. This guarantees "one mutation burst → one notification per subscriber."

2. **Scheduler queue (`scheduler.ts`)** — render effects don't run on notify; their `scheduler` enqueues a *job*. Jobs are kept sorted by `id` and flushed asynchronously on the **microtask queue** (`Promise.resolve().then(flushJobs)`). De-duplication (a job already `QUEUED` isn't re-added) + sorting (parent before child) means each component renders at most once per flush, in the right order.

"Microtask" matters: a microtask runs after the current synchronous JS finishes but *before* the browser paints or handles the next event. So all synchronous mutations in an event handler collapse into a single pre-paint flush — the user never sees an intermediate frame. `await nextTick()` resolves *after* that flush, which is how you read updated DOM.

## Mental model

The scheduler is a **restaurant kitchen with a single ticket rail**. Waiters (reactive triggers) clip order tickets onto the rail (`queueJob`). Duplicate tickets for the same table are ignored (dedup by `QUEUED` flag). The chef doesn't cook on every clip — he waits until the current rush of waiters stops (end of the synchronous turn), then cooks **all** tickets in table-number order (sorted by `id`, parents first), once each. Appetisers go out before mains (pre-flush watchers), and the bill comes after the meal (post-flush / `mounted`,`updated`). `nextTick()` is you asking "tell me when this round of cooking is done."

## How this codebase implements it

- **Two-counter batch.** `startBatch`/`endBatch` nest via `batchDepth`; only depth-0 `endBatch` drains. It drains **computeds first** (`:278-286`) then effects (`:290-306`), so computeds are marked stale before dependent effects run. Errors are caught per-subscriber and rethrown at the end so one bad effect doesn't strand the queue.
- **Sorted insertion.** `queueJob` uses `findInsertionIndex` (binary search, O(log n)) to keep `queue` ordered by `job.id`. `id` is the component `uid` (`renderer.ts` sets `job.id = instance.uid`), and `uid` is monotonic by creation, so **parents always precede children** — a parent update that re-renders a child means the child's own queued job is skipped/harmless.
- **Three sub-phases per flush** (`flushJobs`, `:214-268`): (1) pre-flush callbacks (`flush:'pre'` watchers, `PRE` flag) run before component updates; (2) the main job loop runs component render jobs in id order; (3) `flushPostFlushCbs` runs `mounted`/`updated`/`flush:'post'` watchers, deduped and id-sorted.
- **Recursion control.** `ALLOW_RECURSE` flag lets a job re-queue itself (needed for some watchers); `checkRecursiveUpdates` (dev) aborts infinite loops; `DISPOSED` jobs (unmounted components) are skipped.
- **`nextTick`** (`:56-67`) returns the current flush promise (or a resolved one), optionally chaining a callback — the public fence.
- **The bridge.** `effect.scheduler = () => queueJob(job)` (`renderer.ts:1597`) is the one line that converts "reactivity says re-run" into "scheduler says re-render later."

**Tradeoffs:** asynchronous updates create the "DOM not updated yet" surprise (mitigated by `nextTick`). Ordering rules add real complexity. The benefit is enormous: O(unique components) renders per tick instead of O(mutations).

## What goes wrong in a rewrite

- **Synchronous re-render on trigger** → quadratic re-renders, visible flicker, double-rendered children.
- **No dedup** → the same component renders N times for N mutations.
- **Wrong ordering** (child before parent) → child renders with stale props, then again after the parent — wasted work and possible transient wrong UI.
- **Using a macrotask (`setTimeout`)** instead of a microtask → an extra paint frame slips in; updates feel laggy and `nextTick` semantics break.
- **Draining computeds after effects** → effects read stale computed values within the same flush (see `05-concept`).
- **No recursion guard** → a watcher that mutates its own source hangs the tab.
- **Forgetting the post-flush phase** → `mounted`/`updated` hooks fire before the DOM is actually patched.

## Canonical reading list

- **Jake Archibald — "Tasks, microtasks, queues and schedules"** (jakearchibald.com/2015/tasks-microtasks-queues-and-schedules/). The definitive explainer for *why* Vue flushes on the microtask queue and what "before paint" means. Read in full.
- **HTML Living Standard — §8.1.7 "Event loops" / "microtask queue"** (html.spec.whatwg.org). Reference-grade; read the "perform a microtask checkpoint" algorithm.
- **Vue.js guide — "Nexttick" / "Reactivity Fundamentals: DOM update timing"** (vuejs.org). The user-facing contract this scheduler provides.
- **React docs — "Queueing a Series of State Updates" + the historical "automatic batching" RFC.** Read to contrast: React batches too but with a different (fiber/lane) model; the comparison sharpens understanding of trade-offs.
- **"Operating System Concepts" (Silberschatz) — CPU scheduling chapter**, sections on priority + run-to-completion. The job-queue/priority mental model transfers; skim the priority-scheduling section.

## Toy example

```js
// Microtask-batched, deduped, id-sorted job scheduler — isolated.
const queue = []
let isFlushing = false
const resolved = Promise.resolve()

function queueJob(job) {
  if (job.queued) return                 // DEDUP
  job.queued = true
  // sorted insert by id (parents before children) — linear here for clarity
  let i = queue.findIndex(j => (j.id ?? Infinity) > (job.id ?? Infinity))
  if (i < 0) queue.push(job); else queue.splice(i, 0, job)
  if (!isFlushing) { isFlushing = true; resolved.then(flushJobs) }  // schedule ONCE
}

const postCbs = []
function queuePostFlushCb(cb) { postCbs.push(cb) }

function flushJobs() {
  for (let i = 0; i < queue.length; i++) {
    const job = queue[i]
    job.queued = false
    try { job() } catch (e) { console.error(e) }   // one bad job doesn't strand the rest
  }
  queue.length = 0
  const posts = postCbs.splice(0).sort((a, b) => (a.id ?? 0) - (b.id ?? 0))
  posts.forEach(cb => cb())                          // mounted/updated phase
  isFlushing = false
}

function nextTick(fn) { return fn ? resolved.then(fn) : resolved }

// demo
const render = id => { const f = () => console.log('render', id); f.id = id; return f }
const parent = render(1), child = render(2)
queueJob(child); queueJob(parent); queueJob(child)   // child queued twice -> once
queuePostFlushCb(() => console.log('mounted hooks'))
console.log('sync code done')
nextTick(() => console.log('DOM is now updated'))
// Output order: "sync code done" -> render 1 -> render 2 -> mounted hooks -> DOM is now updated
```

The real scheduler adds pre-flush watchers, `ALLOW_RECURSE`/`DISPOSED`/`PRE` flags, binary-search insertion, recursive-update detection, and the two-level reactivity batch upstream of it.
