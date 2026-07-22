# Worlds

## Source Files

| Path | Scope |
|---|---|
| `Sia/Worlds/World.cs` | World lifecycle and commands |
| `Sia/Worlds/World.Host.cs` | Host registry |
| `Sia/Worlds/World.Query.cs` | Immediate and cached queries |
| `Sia/Worlds/World.Addon.cs` | Addon lifecycle |
| `Sia/Worlds/WorldDispatcher.cs` | Entity-targeted dispatcher |
| `Sia/Worlds/WorldEntityHost.cs` | World-aware host wrapper |
| `Sia/Worlds/WorldEvents.cs` | Lifecycle event types |
| `Sia/Worlds/SubWorld.cs` | Parent/child world context |
| `Sia/Worlds/Interfaces/*` | Addon and command contracts |
| `Sia/Worlds/Extensions/WorldCommonHostExtensions.cs` | `Create`/`CreateUnmanaged` factories |
| `Sia/Worlds/Extensions/EntityWorldContextExtensions.cs` | `Entity.Execute` world-context helpers |
| `Sia/Worlds/Auxiliary/WorldHostUtils.cs` | Host-lookup helpers |
| `Sia/Worlds/TypeIndexers/WorldAddonIndexer.cs` | Addon slot indexing |
| `Sia/Worlds/TypeIndexers/WorldEntityHostIndexer.cs` | Host slot indexing |

`World` owns hosts, dispatcher, cached queries, addons, and the entity-state pool.
It also implements the `Matchers.Any` query.

## Lifecycle

```csharp
using var world = new World();
var entity = world.Create(HList.From(new Position(), new Velocity()));
```

| Member | Contract |
|---|---|
| `Dispatcher` | `WorldDispatcher` |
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

## Hosts and Creation

```csharp
var managed = world.Create(HList.From(new Position(), new Health()));
var native = world.CreateUnmanaged(HList.From(new Position(), new Velocity()));
```

Only use unmanaged creation for a reference-free HList.

Host APIs:

- `AddHost`, `AcquireHost`;
- `TryGetHost`, `ConainsHost`;
- `ReleaseHost`;
- `UnsafeAddRawHost`;
- `ClearEmptyHosts`, `ClearHosts`.

World hosts use the world's entity-state pool and create sibling hosts during
archetype migration.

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

## Ambient Context

`World.Current` reads thread-static `Context<World>`.

```csharp
Context<World>.With(world, () =>
    entity.Execute(new Health.SetValue(50)));
```

Context does not flow to worker threads or async continuations. Reading
`World.Current` outside a `Context<World>.With` scope throws
`NotSupportedException`. Prefer explicit world parameters.

## Addons

```csharp
var clock = world.AcquireAddon<GameClock>();
```

`IAddon` defines `OnInitialize(World)` and `OnUninitialize(World)` with default
empty implementations.

| API | Contract |
|---|---|
| `AcquireAddon<T>` | Get exact slot or create/initialize |
| `AddAddon<T>` | Require exact slot to be empty |
| `GetAddon<T>`, `TryGetAddon<T>` | Exact slot, then assignable search |
| `GetAddons<T>` | Enumerate assignable addons once |
| `RemoveAddon<T>` | Detach before cleanup |
| `ClearAddons` | Detach all, then attempt every cleanup |

Creation events run after successful initialization. Removal events run after
uninitialization is attempted. Cleanup failures are aggregated. The addon table
has 2048 fixed process-indexed slots.

## Queries

`World.Query(matcher)` returns the world for `Matchers.Any`; otherwise it returns
a cached reactive query. `Query<TTypeUnion>()` builds the matcher from a type
union and goes through the same cache. The `Query(matcher, handler)`,
`Query<TTypeUnion>(handler)`, and `Query<TData>(matcher, in data, handler)`
callback overloads scan hosts directly and are not cached. `Count` sums matching
hosts. `Version` tracks host-set changes and disposal, not entity mutations.

Disposing a cached query removes it from the cache and can affect another holder.
Cached queries have a finalizer, but deterministic disposal is required when
listener detachment timing matters. Use callback overloads for one-shot scans.

## `SubWorld`

```csharp
using var subWorld = new SubWorld(parentWorld);
using var stage = childChain.CreateStage(subWorld.World);
subWorld.Tick(stage);
```

`SubWorld` installs `SubWorldContext.Parent` and establishes its world as
`World.Current` during `Tick`. `Tick` does not validate `stage.World`.
`SubWorldAddon` adds ownership through the addon lifecycle.

## Concurrency

- World, hosts, addons, queries, and dispatcher require serialized lifecycle and
  structural mutation.
- Entity generation safety does not make component data thread-safe.
- Do not structurally mutate a host during iteration.
- Queue parallel results for a serialized world phase.
- Dispose stages before their world.

See [Entities](Entities.md), [Events](Events.md), and [Systems](Systems.md).
