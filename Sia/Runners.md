# Runners (`Sia/Runners`)

The Runners module answers a single question for the rest of the ECS: given "do this unit of work `N` times, indexed `[0, N)`," *how* should that work actually execute — inline on the calling thread, or spread across a pool of worker threads? Every iteration entry point in `Sia/Entities/Extensions` (`IEntityQuery.ForEach`, `ForSlice`, `Handle`, and their `EntityHostExtensions` counterparts) is generic over `TRunner : IRunner` and delegates the *scheduling* decision entirely to this module, while it keeps ownership of the *what* (which components to touch, at which memory offsets).

This split exists because the same host/query iteration code needs to serve two very different execution profiles — a single-threaded game update loop and a data-parallel bulk transform over thousands of entities — without duplicating the range-walking logic in `EntityQueryExtensions.Handle` (which translates a single flattened `[0, count)` index range into per-`IEntityHost` `(host, from, to)` calls) for each profile. `IRunner` is the seam: it receives a partition count and a delegate, and decides how many times, and on which thread(s), that delegate is invoked. `RunnerBarrier` is the completion primitive that lets a caller block until a parallel dispatch finishes and lets a worker thread propagate an exception back to that caller.

Action jobs and barrier instances are pooled on the normal synchronized paths. Group runs without a barrier allocate fresh jobs because there is no completion point at which to return a shared job array safely.

## Files

| File | Responsibility |
|---|---|
| `Sia/Runners/Interfaces/IRunner.cs` | Defines the `IRunner` scheduling contract: four `Run` overloads covering single-action and range-partitioned "group" dispatch, with or without captured data |
| `Sia/Runners/Interfaces/IJob.cs` | `IJob`: the minimal unit a runner hands to a worker — `Invoke()` plus an optional `Barrier` for completion signaling |
| `Sia/Runners/RunnerActions.cs` | Delegate types (`InAction<TData>`, `GroupAction`, `GroupAction<TData>`) used as the `action` parameter across every `IRunner.Run` overload |
| `Sia/Runners/RunnerBarrier.cs` | Pooled wrapper around `System.Threading.Barrier` (or a spin-wait fallback under `BROWSER`) used to wait for a parallel dispatch to finish, run deferred cleanup callbacks, and propagate worker exceptions to the waiting thread |
| `Sia/Runners/CurrentThreadRunner.cs` | `IRunner` that executes everything synchronously, inline, on the calling thread — no threads, no pooling |
| `Sia/Runners/ParallelRunner.cs` | `IRunner` that fans work out across a fixed pool of dedicated long-running worker threads via a blocking job queue, using object-pooled `IJob` implementations |

## Key Types

#### `IRunner`
`IDisposable` interface with four `Run` overloads:

| Overload | Purpose |
|---|---|
| `Run(Action action, RunnerBarrier? barrier = null)` | Run a single parameterless action once |
| `Run<TData>(in TData data, InAction<TData> action, RunnerBarrier? barrier = null)` | Run a single action once, with captured data passed by `in` (avoids a closure allocation) |
| `Run(int taskCount, GroupAction action, RunnerBarrier? barrier = null)` | Partition `[0, taskCount)` into one or more contiguous, non-overlapping `(from, to)` ranges and invoke `action` once per partition |
| `Run<TData>(int taskCount, in TData data, GroupAction<TData> action, RunnerBarrier? barrier = null)` | Same partitioning, with captured data |

The `taskCount`-based overloads are what `EntityQueryExtensions.Handle` uses: it flattens a query's matched hosts into a single logical `[0, count)` index space and asks the runner to partition that space. The runner has no knowledge of what the indices mean — that translation back into `(IEntityHost host, int from, int to)` calls happens entirely inside the `Handle` delegate passed as `action`.

The optional `barrier` is how a caller waits for `ParallelRunner` work and observes a worker exception. With `ParallelRunner`, `null` is fire-and-forget. `CurrentThreadRunner` is synchronous regardless and ignores the barrier.

**Preconditions:** `ParallelRunner` group runs require `taskCount > 0`, and construction requires `degreeOfParallelism > 0`. Zero later divides by zero or creates no workers; a negative constructor value makes the `for (i != DegreeOfParallelism)` loop effectively non-terminating. Entity helpers return early for an empty host/query, but direct callers must validate. `CurrentThreadRunner` does invoke a `(0, 0)` range for zero.

#### `IJob`
```csharp
public interface IJob
{
    RunnerBarrier? Barrier { get; }
    void Invoke();
}
```
The atomic unit a runner's worker loop executes. `Invoke()` performs the work; the associated `Barrier`, if any, is what the worker signals (or reports an exception to) once `Invoke()` finishes or throws. `ParallelRunner` is the only implementer in this module; `CurrentThreadRunner` never materializes `IJob` instances since it runs everything inline without a job queue.

#### `CurrentThreadRunner`
Sealed, single instance exposed as `CurrentThreadRunner.Instance` (private constructor). Every `Run` overload calls the action directly and synchronously:

- `Run(Action, barrier)` → `action()`
- `Run<TData>(in data, InAction<TData>, barrier)` → `action(data)`
- `Run(taskCount, GroupAction, barrier)` → `action((0, taskCount))` — the "partitioning" collapses to a single range covering the entire span, since there is only one thread of execution
- `Run<TData>(taskCount, in data, GroupAction<TData>, barrier)` → `action(data, (0, taskCount))`

It **ignores `barrier` entirely**. If the barrier had no other participants, `WaitAndReturn()` completes because `Wait()` adds/signals the waiting participant. Do not expect `CurrentThreadRunner` to signal a participant registered on its behalf.

#### `ParallelRunner`
Not sealed, implements `IRunner`. Owns a fixed pool of dedicated OS threads and a blocking job queue.

- `Default` — a `static readonly` instance sized to `Environment.ProcessorCount`; the shared runner behind every `*OnParallel` extension method in `EntityQueryExtensions`/`EntityHostExtensions`.
- `DegreeOfParallelism` — number of worker threads; set once in the constructor.
- Construction starts `DegreeOfParallelism` `Task.Factory.StartNew` calls with `TaskCreationOptions.LongRunning` (dedicated OS threads, not thread-pool threads), each running `RunWorkerThread`, which names the thread `"ParallelRunner Worker {id}"` and loops `while (jobs.Dequeue(out var job))`, invoking each job and routing any exception either to `job.Barrier.Throw(e)` (if a barrier is attached) or to `Console.Error` (if not — silent-by-log failure for unbarriered work).
- The job queue is a `BlockingQueue<IJob>` gated by one `AutoResetEvent`. `Complete()` wakes at most one blocked waiter per signal, so several idle workers are not all guaranteed to exit.
- `Dispose()` calls `_jobs.Complete()` but does not join worker tasks. Once completed, `Dequeue` returns `false` without draining queued jobs, so pending work can be abandoned while a currently running job continues. The finalizer does the same. Wait for every submitted barrier before disposing; shutdown is still not proof that every idle worker terminated.

**Job model (private nested types, all `JobBase : IJob, IResettable`):**

- `ActionJob` / `ActionJob<TData>` — back the single-action overloads and are drawn from static process-wide pools shared across runner instances. On success they signal and return themselves regardless of whether a barrier exists. **Known limitation:** `Invoke` has no `finally`; when the action throws, the worker reports/logs it but that job is not returned to its pool.
- `GroupActionJob` / `GroupActionJob<TData>` — back the `taskCount`-partitioned overloads; each carries a `Range` `(int, int)` in addition to the action/data. Pooling is **conditional on `barrier` being non-null**: with a barrier, jobs are drawn from a whole-array pool (`JobArrayPolicy<TJob>`, sized to `DegreeOfParallelism`, one instance-level pool per `ParallelRunner` for `GroupActionJob`, and one per `TData` type for `GroupActionJob<TData>`) and the array's return-to-pool is registered as a *barrier callback* (`barrier.AddCallback(...)`) so it fires once every partition has signaled. Without a barrier there is no synchronization point at which a safe "everyone is done" return can happen, so `ParallelRunner` deliberately allocates fresh, unpooled job objects for that case instead.
- `JobArrayPolicy<TJob>.Return` is registered via `Unsafe.As<Action<object?>>(callback)`, reinterpreting a strongly typed array delegate. The callback is invoked only with the exact array object supplied as its user data; do not generalize this unsafe delegate cast to arbitrary signatures.

**Partitioning scheme** (both `taskCount` overloads): `degreeOfParallelism = Math.Min(taskCount, DegreeOfParallelism)` (never spins up more partitions than there is work), then `div = taskCount / degreeOfParallelism`, `remaining = taskCount % degreeOfParallelism`; the first `remaining` partitions get `div + 1` items and the rest get `div`, producing contiguous `(start, end)` ranges that exactly tile `[0, taskCount)` with a size difference of at most one item between partitions. With a barrier, `barrier.AddParticipants(degreeOfParallelism)` is called once — one participant per *partition*, not per element.

#### `RunnerBarrier`
Sealed class, private constructor — the only way to obtain one is `RunnerBarrier.Get()`, which draws from an internal static `DefaultObjectPool<RunnerBarrier>`.

- `Raw` — the underlying `System.Threading.Barrier` (non-`BROWSER` builds), created with zero initial participants. Under `#if BROWSER`, there is no `Raw`; instead a `volatile int _remaining` counter mutated with `Interlocked` stands in, since WASM builds cannot rely on the same blocking primitives.
- `ParticipantCount` — current outstanding-signal count (`Raw.ParticipantCount`, or `_remaining` under `BROWSER`).
- `AddParticipants(int)` / `RemoveParticipants(int)` / `Signal()` (= `RemoveParticipants(1)`) — thread-safe registration/completion primitives; callers register participants *before* calling `Wait`, and worker jobs call `Signal()` (or `Throw`) exactly once when they finish.
- `AddCallback(Action<object?> callback, object? userData = null)` — registers a deferred callback to run once `Wait()`'s synchronization phase completes; capped at 32 entries (`_callbacks` is a fixed-size array; a 33rd `AddCallback` throws `InvalidOperationException`). `ParallelRunner` uses this to return a pooled job array to its pool only after every partition sharing that barrier has signaled. **Not thread-safe** — only the single dispatching thread is expected to call `AddCallback` (during `Run`, before any job can reach `Wait`); worker threads only ever call `Signal`/`Throw`, which are safe.
- `Throw(Exception e)` — called by a worker's catch handler instead of `Signal()`. Records `Exception` and still calls `RemoveParticipants(1)`, so a failing job still counts as "done" and does not deadlock the waiter; the exception is not thrown on the worker thread, only stashed for the waiter to re-raise.
- `Wait()` — non-`BROWSER`: calls `AddParticipants(1)` for itself, then `Raw.SignalAndWait()`, i.e. the waiting thread registers as one more participant and blocks until every participant (workers + itself) has signaled. `BROWSER`: busy-spins (`SpinWait`) until `_remaining` reaches zero instead. Either way, once the phase completes, `Wait()` runs every registered callback in order, then clears the callback array (`_callbackCount = 0`) in a `finally` — and finally re-throws the stashed `Exception` (if any) on the calling thread. Note `Exception` itself is *not* cleared by `Wait()`; it is only reset when the barrier is returned to the pool (see below), so `WaitAndReturn` is the safe way to consume a barrier exactly once.
- `WaitAndReturn()` — calls `Wait()` then, in a `finally`, returns the barrier to the static pool regardless of whether `Wait()` threw. This is the standard call pattern: `Get()` → one or more `IRunner.Run(..., barrier)` calls → `WaitAndReturn()`.
- Pool reset (`PoolPolicy.Return`): zeroes any leftover `ParticipantCount` and clears `Exception` before the barrier is handed out again via a future `Get()`.

## Minor Types

`Sia/Runners/RunnerActions.cs` defines the three delegate shapes used across every `IRunner.Run` overload:

```csharp
public delegate void InAction<TData>(in TData data);
public delegate void GroupAction((int, int) range);
public delegate void GroupAction<TData>(in TData data, (int, int) range);
```

`(int, int) range` is always an exclusive `(from, to)` pair. These exist (rather than `Action<T>`/`Func`) so hot iteration call sites can pass `static` lambdas with `in`-by-reference data, avoiding both boxing and per-call closure allocation.

## Usage

Assume an owning `World world` and `Position`/`Velocity` component structs. The cached query remains world-owned; the dedicated runner and its barrier have explicit lifetimes:

```csharp
using System;

using Sia;

// Sequential (default) iteration — runs inline on the calling thread.
world.Query<TypeUnion<Position, Velocity>>()
    .ForEach(static entity => {
        // entity work here
    });

// Parallel iteration using the shared ParallelRunner.Default
// (Environment.ProcessorCount workers), operating directly on component slices.
world.Query<TypeUnion<Position, Velocity>>()
    .ForSliceOnParallel<Position, Velocity>(
        static (ref Position pos, ref Velocity vel) => {
            pos.Value += vel.Value;
        });

// Driving IRunner directly: partition 1000 units of work across a
// dedicated 4-worker ParallelRunner and block until every partition finishes.
using var runner = new ParallelRunner(degreeOfParallelism: 4);
var barrier = RunnerBarrier.Get();

runner.Run(1000, "batch-1", static (in string label, (int, int) range) => {
    var (from, to) = range;
    for (var i = from; i != to; ++i) {
        Console.WriteLine($"{label}: processing item {i}");
    }
}, barrier);

barrier.WaitAndReturn(); // blocks until all registered partitions signal
```

## Design Notes

- `IRunner` only ever sees a flattened `[0, taskCount)` index space; it has no idea what the indices represent. All domain-specific translation (index → `IEntityHost` + slot range) lives in `EntityQueryExtensions.Handle`, not here — this module is a pure scheduling primitive.
- `CurrentThreadRunner` never touches barrier participant bookkeeping. It works with a fresh zero-participant barrier, but it does not satisfy a participant the caller added for the inline operation.
- Simple (non-group) `ParallelRunner` jobs return to a static process-wide pool after successful invocation, independent of whether a barrier was supplied; throwing actions skip that return. Group jobs are pooled only when a barrier is supplied.
- Generic per-`TData` pools (`s_genericActionJobPools`, `_genericGroupActionJobArrPools`) are keyed by `typeof(TData)` in a `ConcurrentDictionary`; the first call for a given closed generic type pays a one-time pool-creation cost.
- `barrier.AddParticipants(degreeOfParallelism)` registers one participant per *partition*, not per work item — a 1000-item job split across 4 workers registers 4 participants, each signaled once its whole range finishes.
- Exceptions thrown inside a job are caught by the worker. With a barrier, one shared `Exception` property is written and rethrown by the waiter; simultaneous failures race and only one value is ultimately observed. Without a barrier, exceptions are written to `Console.Error` and otherwise swallowed.
- `RunnerBarrier.AddCallback` is capped at 32 entries and is not thread-safe by design: only the dispatching thread is expected to call it (during `Run`, before jobs can reach completion); this matches how `ParallelRunner` uses it (one callback per group `Run` call sharing that barrier).
- `#if BROWSER` swaps `System.Threading.Barrier` for a manual `Interlocked`-counted spin-wait throughout `RunnerBarrier`, since WASM builds can't rely on the same OS blocking primitives.
- The remainder-spreading partition scheme (`i < remaining ? div + 1 : div`) keeps chunk sizes within 1 of each other with no dynamic work-stealing — good for uniform-cost per-item work, less ideal if individual items have wildly varying cost.
- `ParallelRunner` starts long-running worker tasks, but `Dispose()` neither drains pending jobs, joins running workers, nor guarantees that completion wakes every idle worker. Use a long-lived owner, wait all barriers, stop producers, then dispose once.

## See Also

- [Entities](./Entities.md) — `IEntityQuery`/`IEntityHost` `ForEach`/`ForSlice`/`Handle` extension methods are the primary consumers of `IRunner`, translating flattened index ranges into per-host component access.
- [Auxiliary](./Auxiliary.md) — `BlockingQueue<T>`, `ParallelRunner`'s job queue, lives here, alongside the generic-handler visitor interfaces used elsewhere in the codebase.
- [Systems](./Systems.md) — per-frame system scheduling ultimately funnels through `ForEach`/`ForEachOnParallel` and thus through this module's runners.
- [Worlds](./Worlds.md) — `World` owns the `IEntityHost` collection that queries iterate via runners.
