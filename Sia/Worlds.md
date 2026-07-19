# Worlds (`Sia/Worlds`)

`Worlds` is the root module of the ECS: it defines `World`, the object that owns every `IEntityHost` (one per component-set archetype), the addon registry (world-scoped singleton services), and the `WorldDispatcher` that all entity events and commands flow through. Everything else in the pipeline — `Entity`, `IEntityHost`, `System`, `Query` — exists to be *reached through* a `World`; this module is where those pieces are wired together and exposed as a single coherent API.

The module also owns the **Command** contracts (`ICommand`, `IPureCommand<TComponent>`, `IPropertyCommand<TValue>`, `IReconstructableCommand<TSelf>`). These interfaces, together with `World.Execute`, are what the `[Sia]` source generator (see `Sia.CodeGenerators`) targets when it turns a component property into a generated `SetXxx` command and a `View` accessor struct. Since there are no XML doc comments anywhere in this codebase, this file — and the generator's actual emitted-code shape verified against `Sia.CodeGenerators/SiaPropertyGenerator.cs` — is the documentation for that wiring.

Finally, `SubWorld` shows how a second, independent `World` can be nested under a parent one (e.g. to decouple a render thread's entity views from a simulation thread) purely by composition — a sub-world is a plain `World` holding an addon that points back at its parent, not a specialized subclass.

## Files

| File | Responsibility |
|---|---|
| `Sia/Worlds/World.cs` | Core `World` class: lifecycle, `Dispatcher` property, `Send`/`Execute` (the command-dispatch entry points). |
| `Sia/Worlds/World.Addon.cs` | `World` partial: the addon registry (`AcquireAddon`, `AddAddon`, `GetAddon`, `RemoveAddon`, `Addons`). |
| `Sia/Worlds/World.Host.cs` | `World` partial: the `IEntityHost` registry (`AddHost`, `AcquireHost`, `TryGetHost`, `ReleaseHost`, `ClearHosts`/`ClearEmptyHosts`). |
| `Sia/Worlds/World.Query.cs` | `World` partial: ad-hoc `Query(...)` iteration and the cached, self-updating `EntityQuery` type. |
| `Sia/Worlds/WorldDispatcher.cs` | `WorldDispatcher`, the `Entity`-keyed event/command pub-sub engine for a `World`. |
| `Sia/Worlds/WorldEntityHost.cs` | `WorldEntityHost<TEntity, TInnerHost>`, a decorator that wraps a raw `IEntityHost` and fires `WorldEvents`/dispatcher events around every mutation. |
| `Sia/Worlds/WorldEvents.cs` | The built-in `Add`/`Remove`/`Add<T>`/`Set<T>`/`Remove<T>` singleton event types sent automatically by `WorldEntityHost`. |
| `Sia/Worlds/SubWorld.cs` | `SubWorld`, `SubWorldContext`, `SubWorldAddon` — a nested, independent `World` with a back-reference to its parent. |
| `Sia/Worlds/Interfaces/IAddon.cs` | Contract for world-scoped singleton services. |
| `Sia/Worlds/Interfaces/ICommand.cs` | `ICommand` / `ICommand<TComponent>` — the base command contracts executed by `World.Execute`. |
| `Sia/Worlds/Interfaces/IPureCommand.cs` | `IPureCommand<TComponent>` — a command that mutates a component by pure ref-in/ref-out logic, no world/entity lookups needed. |
| `Sia/Worlds/Interfaces/IPropertyCommand.cs` | `IPropertyCommand<TValue>` — tags a command as "sets one named property to `Value`", reflection-free. |
| `Sia/Worlds/Interfaces/IReconstructableCommand.cs` | `IReconstructableCommand<TSelf>` — lets generic code rebuild a "set to current value" command from a live entity. |
| `Sia/Worlds/TypeIndexers/WorldAddonIndexer.cs` | Static generic `int` index cache assigning every `IAddon` type a process-wide slot number. |
| `Sia/Worlds/TypeIndexers/WorldEntityHostIndexer.cs` | Same pattern for `IEntityHost` types (i.e. archetypes). |
| `Sia/Worlds/Auxiliary/WorldHostUtils.cs` | Internal `IGenericTypeHandler` structs used by `WorldEntityHost` to fan out per-component `Add<T>`/`Set<T>`/`Remove<T>` events over an `IHList`. |
| `Sia/Worlds/Extensions/EntityWorldContextExtensions.cs` | `Entity.Send`/`Entity.Execute` sugar that resolves `World.Current` from thread-local `Context<World>`. |
| `Sia/Worlds/Extensions/WorldCommonHostExtensions.cs` | `World.Create(...)` convenience methods backed by the built-in array-based hosts. |

## Key Types

#### `World`
`public sealed class World : IReactiveEntityQuery, IEventSender` — the root object of the ECS. It is split into four partial-class files by concern (this is a deliberate convention worth following for any future partial: core / Addon / Host / Query, one file each), but is documented here as one type.

*From `World.cs` (core):*
- `static World Current` — resolves the ambient `World` from thread-local `Context<World>` (throws if none is set); this is what the `Entity.Execute`/`Entity.Send` extensions and generated `View` structs fall back to when no explicit `World` is passed.
- `WorldDispatcher Dispatcher { get; }` — the event/command bus for this world; created in the constructor.
- `int Count`, `int Version` — live entity count and a host-registry structural-change counter. **Known defect:** clearing or disposing hosts does not reset `Count`, so it is not reliable after `ClearHosts()` or `Dispose()`.
- `event Action<World>? OnDisposed`.
- `void Send<TEvent>(Entity target, in TEvent e) where TEvent : IEvent` — forwards straight to `Dispatcher.Send`.
- `void Execute<TCommand>(Entity target, in TCommand command) where TCommand : ICommand` — calls `command.Execute(this, target)` (the mutation) then `Dispatcher.Send(target, command)` (the event) in that order. This is the single entry point used by hand-written `ICommand`s such as `entity.Execute(new Health.Damage(10))`.
- `void Execute<TComponent, TCommand>(Entity target, ref TComponent component, in TCommand command) where TCommand : ICommand<TComponent>` — same contract, but takes an already-resolved `ref TComponent` so the command can mutate it directly (`command.Execute(this, target, ref component)`) without a second `entity.Get<TComponent>()` lookup, then dispatches the event. This overload is what the generator emits for immutable-container item commands (`AddItem`/`SetItem`/`RemoveItem` on `List`/`Dictionary`/`Queue`/`Stack`/`HashSet`-typed `[Sia]` properties) — see **Design Notes** for why the plain property setter does *not* go through this overload.
- `Dispose()` — clears hosts, attempts to clear addons, and fires `OnDisposed`. Dispose explicitly on the owning thread. **Known defect:** the finalizer takes the same managed path, including callbacks. `ClearAddons()` can leave addons behind at this commit, as described below.

Mutation and dispatch are not transactional. If command execution throws, its command event is not sent. If a dispatcher listener throws after mutation, the mutation remains and later listeners may not run. The same rule applies to structural host operations: storage can already have changed when an `Add`/`Set`/`Remove` listener aborts the wrapper method. Design commands to validate before writing, and handle listener failures at an application boundary.

*From `World.Addon.cs`:*
- `IEnumerable<IAddon> Addons { get; }`, `event Action<IAddon>? OnAddonCreated`, `event Action<IAddon>? OnAddonRemoved`. **Known defect:** `Addons` does not advance its index over a `null` slot and can loop forever after a lower-index addon has been removed. Avoid this property at this snapshot.
- `TAddon AcquireAddon<TAddon>() where TAddon : class, IAddon, new()` — get-or-create; returns the existing instance if present.
- `TAddon AddAddon<TAddon>() where TAddon : class, IAddon, new()` — throws `Exception` if the addon already exists.
- `bool RemoveAddon<TAddon>()`, `TAddon GetAddon<TAddon>()`, `bool TryGetAddon<TAddon>(out TAddon)`, `IEnumerable<TAddon> GetAddons<TAddon>()`, `void ClearAddons()`. **Known defects:** `GetAddons<TAddon>()` can yield the exact-slot instance twice; `ClearAddons()` decrements the loop bound while iterating and can clear only part of the registry. Prefer exact-type `GetAddon`/`TryGetAddon`/`RemoveAddon`, track owned addon types, and remove each explicitly.
- Backing store: `private readonly IAddon?[] _addons = new IAddon?[2048]` indexed by `WorldAddonIndexer<TAddon>.Index` — see **Design Notes** for the implications of that index being a *process-wide* static counter.

*From `World.Host.cs`:*
- `IReadOnlyList<IReactiveEntityHost> Hosts { get; }` backed by `private readonly SparseSet<IReactiveEntityHost> _hosts`.
- `event Action<IReactiveEntityHost>? OnEntityHostAdded`, `event Action<IReactiveEntityHost>? OnEntityHostRemoved` — fired by every host-registry mutation; this is what `EntityQuery` subscribes to in order to stay live (see `World.Query.cs` below).
- `WorldEntityHost<TEntity, THost> AddHost<TEntity, THost>()` (throws `ArgumentException` if the archetype already has a host) and `AcquireHost<TEntity, THost>()` (get-or-create) — both wrap a fresh `THost` (e.g. `ArrayEntityHost<TEntity>`) in a `WorldEntityHost<TEntity, THost>` and key it by `WorldEntityHostIndexer<WorldEntityHost<TEntity, THost>>.Index`.
- `THost UnsafeAddRawHost<THost>(THost host) where THost : IReactiveEntityHost` — registers an already-constructed host without wrapping it; used internally by `WorldEntityHost.GetSiblingHost` when it needs to materialize a host for a *different* archetype on the fly.
- `bool ReleaseHost<THost>()`, `bool TryGetHost<THost>(out THost)`, `bool TryGetHost<TEntity, THost>(out WorldEntityHost<TEntity, THost>)`, `bool ConainsHost<THost>()` (sic — typo preserved from source), `void ClearHosts()`, `int ClearEmptyHosts()` (removes and disposes every host whose `Count == 0`, returns how many were removed).
- Every add/remove bumps `Version`.

*From `World.Query.cs`:*
- `void Query<TTypeUnion>(EntityHandler handler) where TTypeUnion : ITypeUnion, new()` and `void Query(IEntityMatcher matcher, EntityHandler handler)` — one-shot iteration over matching hosts, not cached. The matcher-taking overload can reuse a caller-owned matcher; the generic overload constructs a union and matcher and should not be described as allocation-free.
- `void Query<TData>(IEntityMatcher matcher, in TData data, EntityHandler<TData> handler)` — same, but threads a `TData` through to avoid closure allocation.
- `IReactiveEntityQuery Query<TTypeUnion>()` / `IReactiveEntityQuery Query(IEntityMatcher matcher)` — returns a **cached, live** query object. Passing `Matchers.Any` returns `World` itself (which already implements `IReactiveEntityQuery`); otherwise it looks up (or creates) a `World.EntityQuery` keyed by the `IEntityMatcher` in `_queries`.
- `World.EntityQuery` subscribes to host add/remove events and tracks matching hosts. Initial hosts do not increment its `Version`; later membership changes do. `Dispose()` unsubscribes and removes the entry from `World._queries`, but leaves the exposed host list populated while nulling `World` and `Matcher`. The returned object is shared by matcher equality, so disposing it invalidates every holder of that cached instance. Establish one owner, or treat world queries as world-lifetime objects at this snapshot.

#### `WorldDispatcher`
`public sealed class WorldDispatcher : Dispatcher<IEvent>` — i.e. `Dispatcher<Entity, Entity, IEvent>` (see `Sia/Entities/Types.cs`: `Dispatcher<TEvent> : Dispatcher<Entity, Entity, TEvent>`, `Dispatcher : Dispatcher<IEvent>`). One instance per `World`, created in the `World` constructor and exposed as `World.Dispatcher`. Adds nothing beyond a back-reference `World World { get; }`; all pub/sub behavior (per-type listeners, per-entity listeners, global listeners, safe-removal-during-send guards) lives in the generic `Dispatcher<TTarget,TKey,TEvent>` base (`Sia/Events/Dispatcher.cs`, documented in `Events.md`). Every `ICommand` is also an `IEvent`, so `Dispatcher.Send(target, command)` is how command execution becomes observable.

#### `WorldEntityHost<TEntity, TInnerHost>`
`public sealed class WorldEntityHost<TEntity, TInnerHost>(World world, TInnerHost innerHost) : IEntityHost<TEntity>, IReactiveEntityHost`. This is a **decorator**: `TInnerHost` (e.g. `ArrayEntityHost<TEntity>`, `UnmanagedArrayEntityHost<TEntity>`) does the actual storage; `WorldEntityHost` wraps every mutating call and injects `WorldDispatcher` events around it, plus maintains `World.Count`:

| Method | Storage delegate | Events fired (in order) |
|---|---|---|
| `Create()` / `Create(in TEntity initial)` | `InnerHost.Create(initial)` | `WorldEvents.Add.Instance`, then `WorldEvents.Add<T>`/`Set<T>` for every component type `T` in `TEntity` (via `TEntity.HandleTypes`) |
| `Release(Entity)` | `InnerHost.Release(entity)` (called last) | `WorldEvents.Remove<T>` for every `T` in `TEntity`, then `WorldEvents.Remove.Instance`, then `dispatcher.UnlistenAll(entity)` |
| `Add<TComponent>(Entity, in TComponent)` | `InnerHost.Add` | `WorldEvents.Add<TComponent>`, `WorldEvents.Set<TComponent>` |
| `AddMany<TList>(Entity, in TList)` | `InnerHost.AddMany` | `Add<T>`/`Set<T>` per type in `TList` |
| `Set<TComponent>(Entity, in TComponent)` | `InnerHost.Set` | `WorldEvents.Set<TComponent>` |
| `Remove<TComponent>(Entity, out bool success)` | `InnerHost.Remove` | `WorldEvents.Remove<TComponent>` (only if `success`) |
| `RemoveMany<TList>(Entity)` | `InnerHost.RemoveMany` | `Remove<T>` per type in `TList` that the entity's *previous* `EntityDescriptor` actually had |

Other members (`GetEntity`, `GetRef`, `GetByteRef`, `GetHList`, `Box`, `MoveIn`/`MoveOut`, `UnsafeGetEntitySpan`, iteration) pass straight through to `InnerHost` with no event overhead. `GetSiblingHost<UEntity>()` is how a host for one archetype finds/creates the host for a related archetype (e.g. "this entity's set plus one more component type"): it delegates to `InnerHost.GetSiblingHostType`, and the handler (`SiblingInnerHostGetter<UEntity>`) either finds an existing `WorldEntityHost<UEntity, UInnerHost>` via `World.TryGetHost` or registers a brand-new one via `World.UnsafeAddRawHost`. `SiblingInnerHostGetter` is another instance of the `T*` out-parameter idiom behind `DynBundle`'s `BundleImplCreator` (see [`Components.md`](./Components.md)): the concrete `UInnerHost` type only becomes known inside the generic `Handle<UInnerHost>()` callback, so the resolved host escapes back to `GetSiblingHost` by being written through a stack pointer (`IEntityHost<UEntity>* host`, guarded by the same `CS8500` pragma) rather than as a return value — the same synchronous, single-stack-frame safety contract applies. `GetSiblingHostType` itself is **not supported** on `WorldEntityHost` (throws `NotSupportedException`) — only the world-aware `GetSiblingHost<UEntity>()` works, because resolving a sibling requires access to `World`, which the plain `IEntityHost` contract doesn't carry.

All hot-path methods carry `[MethodImpl(MethodImplOptions.AggressiveInlining)]`.

**Known defect:** the default array host's single-component `Add<TComponent>` moves the entity into its sibling host before moving it out of the old host; the subsequent compaction can overwrite the moved entity's `Slot`. `WorldEntityHost.Add` delegates to that path. Prefer creating the full initial `HList`, or use `AddMany`/a generated bundle for structural additions. `Set` on a missing component reaches the same unsafe path in the inner host and only reports a `Set<TComponent>` world event.

#### `WorldEvents`
`public static class WorldEvents` — a namespace-like holder for the built-in structural events, each a `SingletonEvent<TSelf>` (a stateless event with one lazily initialized `TSelf.Instance`; reusing that instance avoids a per-send allocation; see `Events.md`):
- `Add`, `Remove` — fired once per entity, on creation/release, regardless of its component set.
- `Add<TComponent>`, `Set<TComponent>`, `Remove<TComponent>` — fired once per component type whenever that component is added, written, or removed (including as part of whole-entity create/release). Note that `Add<TComponent>` is always immediately followed by `Set<TComponent>` for the same component (both on initial `Create`/`AddMany` and on `Add`) — systems that only care about "value changed, including on first add" should listen for `Set<TComponent>` rather than both.

A reactive system can subscribe to these transitions with an event union such as `EventUnion.Of<WorldEvents.Add<Health>, Transform.SetPosition>()`.

#### `SubWorld` / `SubWorldContext` / `SubWorldAddon`
`SubWorld` is **not** a scoped view into its parent's entities — it is a second, fully independent `World`, related to the parent only by a back-pointer stored in an addon:
- `SubWorld(World parent)` creates an independent world and installs `SubWorldContext.Parent`.
- `void Tick(SystemStage stage)` scopes the sub-world as `World.Current` while calling `stage.Tick`. **Precondition:** create the stage from `subWorld.World`; the method does not verify `stage.World`, so passing a parent-world stage creates an ambient/explicit-world mismatch.
- `Dispose()` disposes the wrapped world. Dispose explicitly; the finalizer also enters managed world/addon callbacks and is not a safe lifetime mechanism.
- `SubWorldAddon : IAddon, IDisposable` attaches one `SubWorld` to a parent `World`'s addon lifecycle: `OnInitialize` creates `new SubWorld(world)`, while `OnUninitialize` and `Dispose` dispose it. Acquire it with `mainWorld.AcquireAddon<SubWorldAddon>()`, then access `addon.SubWorld`.

Because the two `World`s are independent, nothing here copies entity data between them; cross-world "extract" systems (see `Systems.md`'s `ExtractSystemBase`, used in `Example9_SubWorld.cs`) are what actually reads one world's components while iterating another's query — the `Worlds` module only supplies the `Parent` back-reference and the `Context<World>` scoping for `Tick`.

#### `IAddon`
```csharp
public interface IAddon
{
    void OnInitialize(World world)
    {
    }

    void OnUninitialize(World world)
    {
    }
}
```
The contract for a **world-scoped singleton service** — exactly one instance of a given concrete `IAddon` type per `World` (contrast with components, which are **per-entity data** stored in host memory; an addon is closer to a DI-container singleton keyed by its own type). Both members have default implementations. The `new()` constraint means an addon is constructed and then initialized via `OnInitialize`. The slot is assigned only *after* `OnInitialize` returns; re-entering `AcquireAddon<TAddon>()` for that same type from the hook can create a second instance. Do not recursively acquire the type being initialized.

#### `ICommand` / `ICommand<TComponent>`
```csharp
public interface ICommand : IEvent
{
    void Execute(World world, Entity target);
}

public interface ICommand<TComponent> : ICommand
{
    void Execute(World world, Entity target, ref TComponent component);
}
```
The base contracts consumed by `World.Execute`. `ICommand` extends `IEvent`, which is what makes `Dispatcher.Send(target, command)` legal — every command doubles as its own event payload, so subscribing to `Health.Damage` (say) via `Dispatcher.Listen<Health.Damage>(...)` observes exactly the commands that were executed, with their field values intact. `ICommand<TComponent>` adds an overload that takes the component by `ref`, letting the caller (typically `World.Execute<TComponent,TCommand>`) avoid a redundant `entity.Get<TComponent>()` when it already holds the ref.

#### `IPureCommand<TComponent>`
```csharp
public interface IPureCommand<TComponent> : ICommand<TComponent>
{
    void Execute(ref TComponent component);
}
```
A command whose mutation logic needs *only* the component value — no `World`, no `Entity`, no other component. This is the shape the generator emits for every `SetXxx` command: its `ICommand`/`ICommand<TComponent>` overloads both just look up (or accept) the component and forward to `Execute(ref TComponent component) => component.Xxx = Value;`. Splitting this out as its own interface lets generic infrastructure (e.g. undo/redo, batched replays) invoke the pure mutation directly against a detached component value, without needing a live `World`/`Entity` pair.

#### `IPropertyCommand<out TValue>`
```csharp
public interface IPropertyCommand<out TValue> : ICommand
{
    static abstract string PropertyName { get; }
    TValue Value { get; }
}
```
Tags a command as "this command sets one named property to `Value`" in a reflection-free, type-safe way: `PropertyName` is a `static abstract` (so it's resolvable from the type alone, without an instance) and `Value` is an instance member. Every generated `SetXxx` command implements this. Generic code that wants to enumerate "what properties changed and to what" (diffing, logging, network replication) can constrain on `IPropertyCommand<TValue>` and read both without knowing the concrete command type.

#### `IReconstructableCommand<out TCommand>`
```csharp
public interface IReconstructableCommand<out TCommand> : ICommand
{
    static abstract TCommand ReconstructFromCurrentState(Entity entity);
}
```
Lets generic code turn a live entity's *current* property value back into the command that would set it to that value — e.g. `SetPosition.ReconstructFromCurrentState(entity)` returns `new SetPosition(entity.Get<Transform>().Position)`. Generated `SetXxx` commands implement this by reading `entity.Get<TComponent>().PropertyName`. Combined with `IPropertyCommand`, this is enough machinery for generic systems (state sync, snapshotting, undo) to capture "the command that would reproduce this property's current value" for any `[Sia]`-annotated property without any component-specific code.

## Minor Types

- **`WorldAddonIndexer<T> where T : IAddon`** / **`WorldEntityHostIndexer<T> where T : IEntityHost`** (`Sia/Worlds/TypeIndexers/`) — the same static-generic-cache pattern used elsewhere in the codebase (compare `EventTypeIndexer<T>` in `Events.md`): a `private static class ...Shared` holds one `Interlocked.Increment`-driven counter, and `...Indexer<T>.Index` is a `static readonly int` computed once per closed generic `T` via the CLR's per-generic-instantiation static field initialization. This gives O(1) array-indexed lookup (`_addons[Index]`, `_hosts` keyed by `Index`) instead of a dictionary keyed by `Type`. **The counter is process-wide**, not per-`World` — see **Design Notes**.
- **`WorldHostUtils`** (`Sia/Worlds/Auxiliary/WorldHostUtils.cs`, `internal`) — three `IGenericTypeHandler` structs (`EntityAddEventSender`, `EntityRemoveEventSender`, `ExEntityRemoveEventSender`) that `WorldEntityHost` passes to `IHList.HandleTypes`/`TList.HandleTypes` to fan the per-component `Add<T>`/`Set<T>`/`Remove<T>` events out over every type in an `IHList` without reflection. `ExEntityRemoveEventSender` additionally checks `prevDesc.Offsets.ContainsKey(typeof(T))` so that `RemoveMany<TList>` only fires `Remove<T>` for types the entity actually had.
- **`EntityWorldContextExtensions`** (`Sia/Worlds/Extensions/EntityWorldContextExtensions.cs`) — `Entity.Send<TEvent>(in TEvent)`, `Entity.Execute<TCommand>(in TCommand)`, `Entity.Execute<TComponent,TCommand>(ref TComponent, in TCommand)`: thin sugar that resolves `World.Current` and forwards. This is what lets example/system code write `entity.Execute(new Health.Damage(10))` without threading a `World` reference through.
- **`WorldCommonHostExtensions`** (`Sia/Worlds/Extensions/WorldCommonHostExtensions.cs`) — `World.GetArrayHost<TEntity>()` / `World.GetUnmanagedArrayHost<TEntity>()` (both `AcquireHost` under the hood) and the `World.Create()` / `World.Create<TEntity>(in TEntity)` / `World.CreateUnmanaged(...)` convenience overloads backed by `ArrayEntityHost<TEntity>` / `UnmanagedArrayEntityHost<TEntity>` respectively (both types live in the Entities module).

## Usage

```csharp
using System.Numerics;
using Sia;

// [Sia] on a partial record struct's properties makes Sia.CodeGenerators emit,
// for each property: a SetXxx command (IReconstructableCommand<SetXxx>,
// IPureCommand<Transform>, IPropertyCommand<Vector2>) and a partial `View`
// ref struct with a matching property.
public partial record struct Transform(
    [Sia] Vector2 Position,
    [Sia] float Angle);

public partial record struct Health([Sia] float Value)
{
    // A hand-written ICommand for a mutation that isn't a single property set.
    // Its Execute goes through the generated View, so the resulting SetValue
    // event still fires alongside the Damage event itself.
    public readonly record struct Damage(float Amount) : ICommand
    {
        public void Execute(World world, Entity target)
            => new View(target, world).Value -= Amount;
    }
}

// A world-scoped singleton service — one instance per World, not per entity.
public sealed class GameClock : IAddon
{
    public float Time { get; private set; }

    public void Advance(float dt) => Time += dt;

    void IAddon.OnInitialize(World world)
    {
    }

    void IAddon.OnUninitialize(World world)
    {
    }
}
```

With those project-level types defined, application code can own the world explicitly:

```csharp
using System;
using System.Numerics;
using Sia;

using var world = new World();
var clock = world.AcquireAddon<GameClock>();

var player = world.Create(HList.From(
    new Transform { Position = Vector2.Zero, Angle = 0f },
    new Health(100)));

// Listen for the generated Set command as an event, and for the built-in
// structural events. Listener delegates return `true` to unsubscribe
// themselves, `false` to keep listening.
world.Dispatcher.Listen<Transform.SetPosition>((Entity entity, in Transform.SetPosition command) => {
    Console.WriteLine($"{entity} moved to {command.Value}");
    return false;
});
world.Dispatcher.Listen<WorldEvents.Add<Health>>((Entity entity, in WorldEvents.Add<Health> _) => {
    Console.WriteLine($"{entity} gained a Health component");
    return false;
});

// Mutating via a generated View: the setter both writes the field and sends
// the SetPosition event (inlined by the generator, not via World.Execute —
// see Design Notes).
var view = new Transform.View(player, world);
view.Position = new Vector2(1, 2);

// Mutating via a hand-written ICommand: World.Execute<TCommand> runs
// command.Execute(world, target) (the mutation, itself routed through the
// View setter above) *and* Dispatcher.Send(target, command) (the Damage
// event itself) — both effects of one call.
world.Execute(player, new Health.Damage(10));

clock.Advance(1f / 60f);
player.Destroy();
```

## Design Notes

- **File-per-concern partials.** `World` is one `sealed partial class` spread across `World.cs` (core lifecycle + `Send`/`Execute`), `World.Addon.cs`, `World.Host.cs`, and `World.Query.cs`. There is no technical requirement for the split — it's a maintainability convention (one file per orthogonal responsibility) worth preserving if `World` grows further.
- **Two different "mutate + dispatch" paths, and they are not the same call.** The generator's plain property setter (`GenerateViewProperty` in `SiaPropertyGenerator.cs`) does **not** call `World.Execute`; it inlines the two steps itself: `_component.Xxx = value;` followed by `_world.Dispatcher.Send(entity, new SetXxx(value));`. `World.Execute<TComponent,TCommand>` (which calls `command.Execute(this, target, ref component)` *then* `Dispatcher.Send`) is instead what the generator emits for immutable-container item commands (`AddItem`/`SetItem`/`RemoveItem` view methods) and what `Entity.Execute<TComponent,TCommand>` exposes for hand-written `ICommand<TComponent>`s. Both paths end up sending the same kind of event, but only the container-item path and hand-written-command path literally go through `World.Execute` — a straightforward property set through `View` bypasses it for one fewer indirection. Don't assume every generated setter is traceable through `World.Execute`; check whether the property is a plain value or a container item.
- **Commands are events.** `ICommand : IEvent` means every `SetXxx`/hand-written command is itself dispatched through `WorldDispatcher.Send`, so `Dispatcher.Listen<SomeCommand>(...)` observes exactly the executed commands (with field values). This is also why executing a hand-written `ICommand` whose body itself calls a generated `View` setter (like `Health.Damage` above) produces *two* events per call — the inner `SetValue` from the `View` setter, and the outer `Damage` from `World.Execute` — by design, not duplication.
- **Listener return value is inverted from common intuition.** In `Dispatcher<TTarget,TKey,TEvent>.Send` (base of `WorldDispatcher`), a listener returning `true` means "remove me now"; `false` means "keep listening". Also note `Dispatcher.Unlisten*`/`Clear` throw `InvalidOperationException` if called while a `Send` is in progress (`GuardNotSending`) — don't unsubscribe from inside a listener except by returning `true`.
- **Addon/host type indices are process-wide, not per-`World`.** `WorldAddonIndexer<T>.Index` and `WorldEntityHostIndexer<T>.Index` are backed by a single `static` `Interlocked.Increment` counter shared by *every* `World` instance in the process — the first time any `World` touches `WorldAddonIndexer<TAddon>`, that type permanently claims the next global slot number, and every other `World`'s `_addons` array reserves (but may leave `null`) that same slot. This makes lookup O(1) at the cost of a hard cap: `_addons` is a fixed `IAddon?[2048]`, so a process that defines more than 2048 distinct `IAddon` types across its whole lifetime (not per-`World` — cumulative) will index out of bounds. `_hosts` (a `SparseSet`) doesn't share this fixed-size constraint, but the index numbering is still global.
- **Addon enumeration and bulk cleanup are unsafe at this snapshot.** `Addons` can hang on a hole, `GetAddons<TAddon>` can duplicate the exact instance, and `ClearAddons` can stop early. Keep addon ownership explicit and remove known types individually. Because `World.Dispose` calls `ClearAddons`, an addon that owns external resources should also be disposed explicitly by its application owner rather than relying solely on world cleanup.
- **`WorldEntityHost` is a pure decorator.** All storage (`Create`, `Add`, `Set`, `Remove`, slot layout) is delegated to `InnerHost`; `WorldEntityHost` itself holds no entity data, only the event-firing wrapper logic plus `World`/`Count`/`Version` bookkeeping. This is why archetypes are keyed by the *wrapper* type (`WorldEntityHostIndexer<WorldEntityHost<TEntity, THost>>`), not by `THost` directly — swapping the wrapped host implementation (e.g. array-based vs. unmanaged-array-based) for the same `TEntity` produces a distinct registry slot.
- **Entity create/release fire a predictable, ordered event cascade.** `Create` sends `WorldEvents.Add` first, then `Add<T>`/`Set<T>` for each component type. `Release` sends `Remove<T>` for each type first, then `WorldEvents.Remove`, then `dispatcher.UnlistenAll(entity)` — so a listener on `WorldEvents.Remove` can still safely assume per-component listeners haven't been torn down yet, but code should not try to re-listen for that entity's events afterward.
- **Host registration callbacks are re-entrancy-sensitive.** `AddHost`/`AcquireHost` invoke `OnEntityHostAdded` before assigning the newly constructed host into the sparse-set value slot. Re-entering exact-type host lookup/acquisition from that callback can observe the placeholder, and an exception can leave a registered null value. Use the callback's `host` argument directly and defer registry operations until registration returns.
- **`SubWorld` is composition, not isolation-with-shared-state.** It is a second, fully separate `World` (own hosts, own dispatcher, own addons); the only link back is the `SubWorldContext` addon's `Parent` reference and the `Context<World>` scoping that `Tick` performs. No entity or component data crosses between parent and sub-world automatically — that's the job of extraction systems in the `Systems` module (`ExtractSystemBase`), not anything in `Worlds`.
- **Cached queries require ownership discipline.** Equal matchers return the same query instance, not independent scopes. Do not put an arbitrarily obtained query in `using`: disposing it can break systems or other consumers holding the same instance. The world does not explicitly dispose or clear `_queries` during `Dispose`. A query is normally rooted by that dictionary, so its finalizer is not a dependable cleanup strategy; if an application chooses to dispose cached queries, one designated owner must do so after all users have stopped.
- **Prefer explicit world flow.** `Entity.Send`, `Entity.Execute`, and generated views without a `World` depend on `Context<World>`. This is valid inside a known `Context<World>.With(...)`/`SubWorld.Tick(...)` scope, but service code, tests, async continuations, and examples should pass `world` explicitly (`world.Execute(entity, command)` and `new Component.View(entity, world)`).

## See Also

- [`./Entities.md`](./Entities.md) — `Entity`, `IEntityHost`, `EntityDescriptor`, and the array/unmanaged-array host implementations that `WorldEntityHost` wraps.
- [`./Events.md`](./Events.md) — the generic `Dispatcher<TTarget,TKey,TEvent>`, `IEvent`, `SingletonEvent<T>`, and `EventTypeIndexer<T>` that `WorldDispatcher` and `WorldEvents` build on.
- [`./Auxiliary.md`](./Auxiliary.md) — `IHList`, `HList.From`, the generic-handler interfaces (`IGenericTypeHandler` etc.), `Context<T>`, and `SparseSet<T>`, all used throughout this module to avoid reflection and boxing.
- [`./Systems.md`](./Systems.md) — `SystemBase`, `SystemChain`, `SystemStage`, and `ExtractSystemBase`, which drive `World`/`SubWorld` ticking and cross-world data extraction.
- [`./Components.md`](./Components.md) — how `[Sia]`-annotated `partial record struct` components relate to the generated `SetXxx` commands and `View` structs documented here.
- [`Sia.CodeGenerators`](../Sia.CodeGenerators/README.md) — the incremental generator (`SiaPropertyGenerator`) that actually emits the `SetXxx` commands and `View` structs described in this document's Command/View section.
