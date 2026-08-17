# Worlds

## Source Files

| Path | Scope |
|---|---|
| `Sia/Worlds/World.cs` | World lifecycle, commands, actor binding |
| `Sia/Worlds/World.Host.cs` | Host registry |
| `Sia/Worlds/World.Query.cs` | Immediate and cached queries |
| `Sia/Worlds/World.Addon.cs` | Addon lifecycle |
| `Sia/Worlds/WorldContext.cs` | World + cancellation token passed through systems |
| `Sia/Worlds/WorldDispatcher.cs` | Entity-targeted dispatcher |
| `Sia/Worlds/WorldEntity.cs` | `World` + `Entity` handle pair |
| `Sia/Worlds/WorldEntityHost.cs` | World-aware host wrapper |
| `Sia/Worlds/WorldEvents.cs` | Lifecycle event types |
| `Sia/Worlds/WorldSnapshot.cs` | Immutable published snapshot for extract systems |
| `Sia/Worlds/SubWorld.cs` | Parent/child world context |
| `Sia/Worlds/Actor/WorldActor.cs` | Single-writer mailbox bound to one world |
| `Sia/Worlds/Actor/ActorRuntime.cs` | Shared worker pool for pooled actors |
| `Sia/Worlds/Actor/IWorldMessage.cs` | Mailbox message contracts and built-in messages |
| `Sia/Worlds/Commands/WorldCommandQueue.cs` | Lock-free cross-thread command queue |
| `Sia/Worlds/Interfaces/*` | Addon, command, and world-entity contracts |
| `Sia/Worlds/Extensions/WorldCommonHostExtensions.cs` | `Create`/`CreateUnmanaged` factories |
| `Sia/Worlds/Extensions/EntityWorldContextExtensions.cs` | `Entity.Send`/`Execute` helpers |
| `Sia/Worlds/Extensions/EntityWorldOwner.cs` | Resolves a world from an entity's host |
| `Sia/Worlds/Auxiliary/WorldHostUtils.cs` | Host-lookup helpers |
| `Sia/Worlds/TypeIndexers/WorldAddonIndexer.cs` | Addon slot indexing |
| `Sia/Worlds/TypeIndexers/WorldEntityHostIndexer.cs` | Host slot indexing |

`World` owns hosts, dispatcher, cached queries, addons, the entity-state pool,
and an optional bound `WorldActor`. It also implements the `Matchers.Any` query.

## Lifecycle

```csharp
using var world = new World();
var entity = world.Create(HList.From(new Position(), new Velocity()));
```

| Member | Contract |
|---|---|
| `Dispatcher` | `WorldDispatcher` |
| `Commands` | `IWorldCommandQueue` for cross-thread deferred commands |
| `Actor` | Bound `WorldActor`, or `null` |
| `Hosts` | Registered archetype hosts |
| `Queries` | Cached matcher queries |
| `Addons` | Initialized addons |
| `Count` | Live count during normal create/destroy |
| `Version` | Host-registry version |
| `IsDisposed`, `OnDisposed` | Lifecycle state/callback |

Disposal is idempotent. Cleanup continues after individual failures and reports
later failures through aggregation. Dispose explicitly; the finalizer can invoke
managed callbacks on its thread.

`ClearHosts()` and disposal do not reset/decrement `Count`; do not use `Count`
after bulk host cleanup.

If a `WorldActor` is bound and has not completed, `Dispose()` throws
`InvalidOperationException` instead of racing the actor's owner thread. Use
`WorldActor.CompleteAndDispose(timeout)` to drain the actor and dispose the
world in one step. The finalizer path degrades to a leak instead of throwing
or corrupting host buffers. See [Actors](#actors).

`Spawn()` and `Spawn<TEntity>(initial)` are `Create` variants that return a
`WorldEntity` (the world paired with the created entity) instead of a bare
`Entity`.

## Hosts and Creation

```csharp
var managed = world.Create(HList.From(new Position(), new Health()));
var native = world.CreateUnmanaged(HList.From(new Position(), new Velocity()));
```

Only use unmanaged creation for a reference-free HList.

Host APIs:

- `AddHost`, `AcquireHost`;
- `TryGetHost`, `ContainsHost`;
- `ReleaseHost` (releases every entity in the host before disposing it);
- `UnsafeAddRawHost`;
- `ClearEmptyHosts`, `ClearHosts`.

World hosts use the world's entity-state pool and create sibling hosts during
archetype migration. `IEntityHost.World` exposes the owning world (`null` if
the host was never attached to one); `EntityWorldOwner` uses it to resolve an
entity's world without ambient state.

## World Events

World-aware hosts send:

- `WorldEvents.Add`, `WorldEvents.Remove`;
- `WorldEvents.Add<T>`, `Set<T>`, `Remove<T>`.

Creation sends entity add, then `Add<T>` and `Set<T>` for every component.
Destruction sends component removes, entity remove, removes target listeners,
then releases the entity. A structural add sends `Add<T>` followed by `Set<T>`;
structural events observe the destination host after migration.

## Commands

```csharp
public readonly record struct Damage(float Amount) : ICommand<Health>
{
    public void Execute(World world, Entity target, ref Health health)
        => health.Value -= Amount;
}

ref var health = ref entity.Get<Health>();
world.Execute(entity, ref health, new Damage(10));
```

Contracts: `ICommand`, `ICommand<T>`, `IPureCommand<T>`,
`IPropertyCommand<TValue>`, `IReconstructableCommand<TCommand>`.
`World.Execute` mutates first and dispatches once. Direct `ref` writes are silent.

`Send`, `Execute`, and every `WorldEntityHost` structural mutation call
`EnsureOwnerThread()` first: if the world is bound to a `WorldActor`, only that
actor's owner thread may call them directly. They also reject an entity that
belongs to a different world (`ArgumentException`). See [Actors](#actors) for
how another thread schedules a mutation instead.

## Entity World Ownership

An entity does not carry ambient state. `EntityWorldOwner.TryGet`/`Require`
resolve the owning world from `entity.Host.World`, and the `Entity.Send`/
`Execute` extension methods use it internally:

```csharp
entity.Execute(new Health.SetValue(50));
```

`WorldEntity` (`World` + `Entity`) is a small handle you can pass around
instead of re-resolving the owner every call:

```csharp
var handle = world.Spawn(HList.From(new Health(100)));
handle.Set(new Health(80)).Send(new Damaged());
```

`Execute<TEvent>`, `Send`, and structural mutation on `WorldEntity` all still
go through the underlying `World`, so the same owner-thread and cross-world
checks apply.

## Addons

```csharp
var clock = world.AcquireAddon<GameClock>();
```

`IAddon` defines `OnInitialize(World)` and `OnUninitialize(World)` with default
empty implementations.

| API | Contract |
|---|---|
| `AcquireAddon<T>` | Get exact slot or create/initialize |
| `AddAddon<T>` | Require exact slot to be empty, constructing via `new()` |
| `AddAddon<T>(instance)` | Same, registering an already-constructed instance |
| `GetAddon<T>`, `TryGetAddon<T>` | Exact slot, then assignable search |
| `GetAddons<T>` | Enumerate assignable addons once |
| `RemoveAddon<T>` | Detach before cleanup |
| `ClearAddons` | Detach all, then attempt every cleanup |

Creation events run after successful initialization. Removal events run after
uninitialization is attempted. Cleanup failures are aggregated. The addon table
has 2048 fixed process-indexed slots.

`IWorldSource` (`World Source { get; }`) is a capability addons can implement
to expose another world they wrap or extract from; `SubWorldContext` is the
built-in implementation. `ExtractSystemBase` and `SnapshotExtractSystem<T>`
look up `IWorldSource` (falling back to the current world) instead of a
concrete `SubWorldContext` type.

## Queries

`World.Query(matcher)` returns a cached `AnyQuery` wrapper for `Matchers.Any`
(disposing it does not dispose the world) or a cached reactive query for any
other matcher. `Query<TTypeUnion>()` builds the matcher from a type union and
goes through the same cache. The `Query(matcher, handler)`,
`Query<TTypeUnion>(handler)`, and `Query<TData>(matcher, in data, handler)`
callback overloads scan hosts directly and are not cached; prefer
`world.Query(matcher).ForEach(handler)` for the same one-shot scan with
caching. `Count` sums matching hosts. `Version` tracks host-set changes and
disposal, not entity mutations.

Disposing a cached query removes it from the cache and can affect another
holder. Cached queries have a finalizer, but deterministic disposal is
required when listener detachment timing matters.

## `SubWorld`

```csharp
using var subWorld = new SubWorld(parentWorld);
using var stage = childChain.CreateStage(subWorld.World);
subWorld.Tick(stage);
```

`SubWorld` installs a `SubWorldContext` (`IAddon`, `IWorldSource`) on its
world with an immutable `Parent` reference set at construction. `Tick`
validates `stage.World == this.World` (`ArgumentException` otherwise) and
throws `ObjectDisposedException` if the sub-world is already disposed; it no
longer relies on ambient context. `SubWorldAddon` adds ownership through the
addon lifecycle (`parent.AcquireAddon<SubWorldAddon>().SubWorld`).

If a `WorldActor` is bound to the sub-world, `Dispose()` drains it via
`CompleteAndDispose` (bounded by the `actorDrainTimeout` constructor
parameter, or `SubWorld.DefaultActorDrainTimeout`) before disposing the
world, instead of racing it.

## World Context

`WorldContext` (`World World`, `CancellationToken Cancellation`) is threaded
through every system and schedule entry instead of a bare `World`:

```csharp
public sealed class MovementSystem() : SystemBase(Matchers.Of<Position, Velocity>())
{
    public override void Execute(WorldContext context, IEntityQuery query)
        => query.ForSlice(static (ref Position position, ref Velocity velocity) => {
            position.Value += velocity.Value;
        });
}
```

`context.World` is the same instance passed to `SystemStage.Tick`/
`Scheduler.Tick`; `context.Cancellation` flows from whichever `Tick` call, or
`WorldActor` message, produced the context. See [Systems](Systems.md).

## Command Queue

`World.Commands` (`IWorldCommandQueue`) is a lock-free `ConcurrentQueue`-backed
queue any thread can push `CommandRequest`s into. `SystemStage.Tick` and
`Scheduler.Tick`/`TickSchedule` drain and apply it once, after every system in
that tick has run:

```csharp
world.Commands.Enqueue(new CommandRequest(target, new Damage(10)));
```

Commands enqueued this way apply in FIFO order relative to each other, but
with no ordering guarantee relative to messages posted to a `WorldActor`
mailbox on the same world — use `WorldActor.Post` instead when you need a
command to interleave in a specific order with other posted work.

## Actors

A `WorldActor` binds to exactly one `World` (`world.BindActor` is
one-shot) and becomes the only thread allowed to call `Send`/`Execute`/
structural mutation on it directly; every other thread posts work into its
mailbox instead.

```csharp
using var actor = new WorldActor(world);
var ownerThread = Task.Run(() => actor.Run());

actor.Post(new CommandRequest(target, new Damage(10)));
actor.Post(target, new SomeEvent());
actor.PostTick(stage);
actor.PostTickSchedule(scheduler, CoreSchedules.Update);

actor.CompleteAndDispose(TimeSpan.FromSeconds(5));
ownerThread.Wait();
```

| API | Contract |
|---|---|
| `Post(IWorldMessage)` | Enqueue any message |
| `Post(CommandRequest)`, `Post<TEvent>(entity, event)` | Enqueue a command/event message |
| `PostTick(SystemStage)` | Enqueue a `TickMessage`; exposes `Completion` if constructed directly |
| `PostTickSchedule(Scheduler, label?)` | Enqueue a `SchedulerTickMessage`; ticks the whole scheduler if `label` is omitted |
| `Complete()` | Stop accepting new work from other threads; drains what is already queued |
| `Run(cancellation)` | Drive the mailbox on the calling thread until completed |
| `WaitUntilRunning`, `WaitForCompletion` | Bounded waits on actor state |
| `ThrowIfFailed` | Rethrows a message's unhandled exception, if any |
| `CompleteAndDispose(timeout)` | `Complete` + wait + `ThrowIfFailed` + `World.Dispose()` |

Messages run strictly in post order. `IAsyncWorldMessage`/
`IBlockingWorldMessage` suspend the actor without blocking whichever thread is
driving it — an async message awaits without occupying a runtime worker, and
a blocking message runs on `ActorRuntime`'s separate blocking-worker pool. Any
unhandled exception from a message stops the actor (`Failure`/`ThrowIfFailed`);
there is no restart/supervision policy yet.

`ActorRuntime` is an optional shared worker pool: `runtime.CreateActor(world)`
returns a `WorldActor` scheduled onto the pool instead of a dedicated thread,
processing up to `batchSize` messages per turn before yielding the worker to
another ready actor. `Dispose()`/`Dispose(timeout)` joins every worker thread
before returning.

## Concurrency

- World, hosts, addons, queries, and dispatcher require serialized lifecycle
  and structural mutation; a bound `WorldActor` enforces this at runtime via
  `EnsureOwnerThread()`.
- Entity generation safety does not make component data thread-safe.
- Do not structurally mutate a host during iteration.
- Queue parallel results for a serialized world phase, or post them through a
  `WorldActor`/`World.Commands`.
- Dispose stages before their world; dispose a bound actor (or call
  `CompleteAndDispose`) before disposing its world.

See [Entities](Entities.md), [Events](Events.md), and [Systems](Systems.md).
