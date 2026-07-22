# Runners

## Source Files

| Path | Scope |
|---|---|
| `Sia/Runners/Interfaces/IRunner.cs` | Runner contract |
| `Sia/Runners/Interfaces/IJob.cs` | Worker job contract |
| `Sia/Runners/CurrentThreadRunner.cs` | Synchronous runner |
| `Sia/Runners/ParallelRunner.cs` | Worker-pool runner |
| `Sia/Runners/RunnerBarrier.cs` | Completion/error barrier |
| `Sia/Runners/RunnerActions.cs` | Runner delegate types |

## `IRunner`

`IRunner : IDisposable`.

```csharp
void Run(Action action, RunnerBarrier? barrier = null);
void Run<TData>(in TData data, InAction<TData> action,
    RunnerBarrier? barrier = null);
void Run(int taskCount, GroupAction action,
    RunnerBarrier? barrier = null);
void Run<TData>(int taskCount, in TData data, GroupAction<TData> action,
    RunnerBarrier? barrier = null);
```

Group actions receive an exclusive `(from, to)` range.

`IJob` is the worker-queue contract: `Barrier` associates completion and
`Invoke()` runs the job. Custom runners may implement it; application jobs
normally use `IRunner.Run`.

## Implementations

### `CurrentThreadRunner`

- singleton: `CurrentThreadRunner.Instance`;
- executes synchronously on the caller thread;
- group calls receive one `(0, taskCount)` range;
- ignores the barrier.

### `ParallelRunner`

- fixed number of long-running worker threads;
- `Default` uses `Environment.ProcessorCount`;
- partitions work into contiguous ranges differing by at most one item;
- no barrier: fire-and-forget, exceptions go to `Console.Error`;
- with barrier: completion and one captured worker exception are reported to the
  waiter;
- group jobs are pooled only when a barrier provides a safe return point.

`degreeOfParallelism` and `taskCount` are not validated: a zero `taskCount`
divides by zero (`DivideByZeroException`) rather than being rejected up front.
Callers must keep both positive.

`Dispose()` completes the queue but does not drain jobs or join workers. Wait for
all submitted barriers, stop producers, then dispose.

## `RunnerBarrier`

Acquire with `RunnerBarrier.Get()`.

| Member | Contract |
|---|---|
| `AddParticipants`, `RemoveParticipants`, `Signal` | Participant count |
| `Throw(exception)` | Record failure and signal completion |
| `AddCallback` | Deferred callback; maximum 32; runs on the `Wait` caller |
| `Wait` | Wait, run callbacks, rethrow captured exception |
| `WaitAndReturn` | Wait and return to pool in `finally` |

Use one barrier for completion-dependent work:

```csharp
using var runner = new ParallelRunner(4);
var barrier = RunnerBarrier.Get();

runner.Run(1000, static range => {
    for (var i = range.Item1; i != range.Item2; ++i) {
        Process(i);
    }
}, barrier);

barrier.WaitAndReturn();
```

Multiple simultaneous worker failures race on one stored exception. The browser
target uses an `Interlocked` counter and spin wait instead of
`System.Threading.Barrier`.

## Constraints

- No-barrier parallel work can overlap the next system/action.
- Parallel slices must not perform unsynchronized structural or dispatcher
  mutation.
- `Context<T>` values do not flow to workers.
- `ParallelRunner` shutdown does not guarantee every idle worker wakes.

See [Entities](Entities.md) and [Systems](Systems.md).
