# Entities (`Sia/Entities`)

This module defines entity handles, archetype hosts, component layouts, matchers, queries, and bulk iteration. Its constrained generics and direct refs are designed to reduce reflection, boxing, and repeated lookup on hot paths; exact JIT dispatch/inlining behavior is runtime-dependent.

Entity memory is owned by a host, component lookup can use a cached array index, and iteration extensions are emitted per arity. A delegate is supplied once per operation rather than once per entity; use a `static` lambda when the call must avoid a compiler-generated closure object.

## Files

| File | Responsibility |
|---|---|
| `Auxiliary/EntityExceptionHelper.cs` | `[DoesNotReturn]` throw helpers for "component already exists" / "component not found", kept out of hot-path methods so they can be inlined and the throw is a call, not inline code. |
| `Delegates/EntityHandler.cs` | `EntityHandler[<TData>]` / `SimpleEntityHandler[<TData>]` — per-entity callback delegate shapes used by `ForEach`. |
| `Delegates/EntityHostRangeHandler.cs` | `EntityHostRangeHandler[<TData>]` — the `(host, from, to)` callback shape used by `Handle`, the innermost primitive all iteration extensions funnel through. |
| `Delegates/EntityRecorder.cs` | `EntityRecorder<TResult>` / `EntityRecorder<TData,TResult>` — `(entity) -> out result` callback shape used by `Record`. |
| `Entity.cs` | The pooled `Entity` record: `Id`/`Host`/`Slot`, component get/add/set/remove, bundle add/remove, `AsSpan()`. |
| `EntityDescriptor.cs` | `ComponentInfo`, the static per-archetype `EntityDescriptor<TEntity>` offset table, `EntityIndexer<TEntity,TComponent>`, and the non-generic `EntityDescriptor` facade (`EntityDescriptor.Get<TEntity>()`). |
| `EntityId.cs` | `EntityId` record struct — process-wide id assigned once to each pooled `Entity` object. |
| `EntityMap.cs` | `EntityMap<TValue>` / `EntityMap` — thin `Dictionary<Entity, TValue>` subclasses. |
| `EntityUtility.cs` | `EntityUtility.CheckComponent<...>` guard helpers that throw if a required component is absent from an entity/archetype. |
| `Exceptions/ComponentConflictException.cs` | Thrown when adding a component that already exists (or removing/looking-up logic hits a conflicting state). |
| `Exceptions/ComponentNotFoundException.cs` | Thrown when a required component is missing. |
| `Exceptions/EntityException.cs` | Base exception type for the Entities module. |
| `Extensions/EntityExtensionsCommon.cs` | Internal shared unsafe "boxcar" structs (`EntityRecordData<...>`, `CompRecordData<...>`, `DataCompRecordData<...>`, ...) and `GuardSpanLength`/`GuardVersion` used by every arity-generated extension file. |
| `Extensions/EntityHostExtensions.cs` | `IEntityHost.GetEnumerator()`/`Enumerator`, `GetBytes(slot)`. |
| `Extensions/EntityHostExtensions.ForEach.cs` | `ForEach` (entity-object iteration) and `ForSlice` (direct-ref-to-component-memory iteration) arity families over a single `IEntityHost`. |
| `Extensions/EntityHostExtensions.Handle.cs` | `Handle` — dispatches a `[0,Count)` range (or sub-ranges, via `TRunner`) to an `EntityHostRangeHandler` for a single host. The primitive `ForEach`/`ForSlice` are built on. |
| `Extensions/EntityHostExtensions.Record.cs` | `Record`/`RecordSlices` arity families — like `ForEach`/`ForSlice` but each invocation also writes a result into a caller-supplied `Span<TResult>` at a thread-safe interlocked index. |
| `Extensions/EntityQueryExtensions.cs` | `IEntityQuery.GetEnumerator()`/`Enumerator`, which walks entities across every host in `query.Hosts`. |
| `Extensions/EntityQueryExtensions.ForEach.cs` | `ForEach`/`ForSlice` arity families over an `IEntityQuery` (many hosts) — bodies are identical to the host versions, only `Handle` differs. |
| `Extensions/EntityQueryExtensions.Handle.cs` | `Handle` + `FindHost` — maps a flat `[from,to)` index range over `query.Count` back onto per-host sub-ranges. |
| `Extensions/EntityQueryExtensions.Record.cs` | `Record`/`RecordSlices` arity families over an `IEntityQuery`. |
| `Hosts/BufferEntityHost.cs` | `BufferEntityHost<TEntity>` (factory) and `BufferEntityHost<TEntity,TBuffer>` — the concrete `IEntityHost<TEntity>` + `ISequentialEntityHost` implementation backed by any `IBuffer<TEntity>`. |
| `Hosts/BufferEntityHosts/ArrayEntityHost.cs` | `ArrayEntityHost<TEntity>` — `BufferEntityHost` over a managed `ArrayBuffer<TEntity>`. |
| `Hosts/BufferEntityHosts/UnmanagedArrayEntityHost.cs` | `BufferEntityHost` over native component storage; valid only for reference-free archetypes. |
| `Interfaces/IEntityHost.cs` | `IEntityHost`, `IEntityHost<TEntity>`, `IReactiveEntityHost` — the core host contract. |
| `Interfaces/IEntityMatcher.cs` | `IEntityMatcher` — single-method `bool Match(IEntityHost host)` contract. |
| `Interfaces/IEntityQuery.cs` | `IEntityQuery`, `IReactiveEntityQuery` — a read-only view over a set of hosts (usually all hosts matching a `IEntityMatcher`, built/owned elsewhere in `World`). |
| `Interfaces/ISequentialEntityHost.cs` | `ISequentialEntityHost` — marker adding `Span<byte> Bytes`, the contiguous-memory fast path for `ForSlice`. |
| `Matchers.cs` | `Matchers` static class: `Of`/`Exclude`/`From`/`FromExclusive`/`And`/`Or`/`Not`/`With`/`Without` combinators plus the private algebraic `IEntityMatcher` record hierarchy. |
| `TypeIndexers/InternalEntityComponentIndexer.cs` | `InternalEntityComponentIndexer<TEntity,TComponent>` — process-wide monotonic per-`(TEntity,TComponent)` integer index, the backing mechanism for `EntityDescriptor.GetOffset<T>()`'s O(1) array lookup. |
| `Types.cs` | Entity-specialized aliases of the generic Events-module types: `Dispatcher<TEvent>`, `Dispatcher`, `EventChannel[<TEvent>]`, `EventQueue[<TEvent>]`, `IEventSender[<TEvent>]`, `IEventListener`. |

## Key Types

#### `EntityId`
```csharp
public record struct EntityId(int Value)
```
`EntityId.Create()` returns `new(Interlocked.Increment(ref s_acc))`, so newly allocated **pooled objects** receive distinct counter values. `Entity.Id` is initialized only when the object pool creates an `Entity`; checking the same object out again after `Destroy()` reuses its existing ID. It is therefore not a unique logical-lifetime identifier.

#### `Entity`
```csharp
[MemoryPackable(GenerateType.NoGenerate)]
public partial record Entity
```
A pooled `record` (via `Microsoft.Extensions.ObjectPool`, `Entity.Pool`) that is the handle applications hold. Its private constructor and pool mean entities are never `new`'d directly by user code — hosts obtain instances from `Entity.Pool.Get()` and return them via `Entity.Pool.Return()` on `Release`.

| Member | Notes |
|---|---|
| `Id` (`EntityId`) | Assigned once when the pooled object is constructed; reused with that object across later checkouts. |
| `Host` (`IEntityHost`, internal setter) | The archetype host currently storing this entity's components. |
| `Slot` (`int`, internal setter) | Index into `Host` where this entity's data lives; mutated by the host on every archetype move / swap-remove. |
| `Boxed` | `Host.Box(Slot)` — boxes the entire component tuple; escape hatch, not a hot-path member. |
| `IsValid` | `Host != null`. |
| `Descriptor` | `Host.Descriptor`, forwards to the owning host's `EntityDescriptor`. |
| `Contains<TComponent>()` / `Contains(Type)` | O(1) descriptor lookup. |
| `Get<TComponent>()` / `GetOrNullRef<TComponent>()` | Returns a component ref via byte offset. `Get<T>` requires membership. `GetOrNullRef` converts exceptions from offset resolution onward into `Unsafe.NullRef<TComponent>()`, but `Host.GetByteRef(Slot)` runs before its `try`, so invalid host/slot failures can still escape. |
| `Add<TComponent>()` / `Add(in TComponent)` / `AddMany<TList>(in TList)` / `AddBundle<TBundle>(in TBundle)` | Delegate to `Host.Add`/`Host.AddMany`; `AddBundle` unpacks an `IBundle` to its `IHList` via a private `BundleAdder : IGenericStructHandler<IHList>`. |
| `Set<TComponent>(in TComponent)` | Delegates to `Host.Set` (direct write, bypasses eventing — see [`CONTRIBUTING.md`](../CONTRIBUTING.md)). |
| `Remove<TComponent>()` / `RemoveMany<TList>()` / `RemoveBundle<TBundle>(...)` | Mirror the Add family; `RemoveBundle<TBundle>()` (no instance) requires `TBundle : IStaticBundle` and drives a `BundleRemover : IGenericStructTypeHandler<IHList>`. |
| `GetHList<THandler>(in THandler)` | Visits the entity's full `IHList` in place via `Host.GetHList`, `THandler : IRefGenericHandler<IHList>`. |
| `AsSpan()` | `Host.GetBytes(Slot)` — raw byte view over the entity's whole component block. |
| `Destroy()` | `Host.Release(this)`. |

All hot accessors (`Contains`, `Get`, `GetOrNullRef`) are `[MethodImpl(AggressiveInlining)]`. Every mutator (`Add`/`Set`/`Remove`/...) returns `this`/the entity for fluent chaining.

`IsValid` checks only `Host != null`. It does not detect a disposed host, and a retained pooled reference becomes "valid" again when the object is reused for another logical entity. It is not a stale-handle proof.

#### `EntityDescriptor<TEntity>` / `EntityDescriptor` / `ComponentInfo` / `EntityIndexer<TEntity,TComponent>`
```csharp
public record struct ComponentInfo(Type Type, IntPtr Offset, int TypeIndex);

public static class EntityDescriptor<TEntity> where TEntity : struct, IHList
{
    public static readonly ImmutableArray<ComponentInfo> Components;
    public static readonly FrozenDictionary<Type, IntPtr> Offsets;
    public static readonly ImmutableArray<nint> OffsetSlots;
}
```
`EntityDescriptor<TEntity>`'s static constructor walks a `default(TEntity)` via a private `OffsetRecorder : IRefGenericHandler<IHList>` (recursing head/tail through the `IHList` cons chain), computing each component field's byte offset from the entity struct's base address with `Unsafe.AsPointer`. For each head component it also forces `InternalEntityComponentIndexer<TEntity, T>.Index` to allocate — this seeds `OffsetSlots`, an array indexed by that global per-`(TEntity,TComponent)` integer, so a later `GetOffset<T>()` is a plain array read, not a dictionary lookup. `Offsets` (a `FrozenDictionary<Type, IntPtr>`) is the `Type`-keyed alternative used by matchers and by `EntityIndexer<TEntity,TComponent>`.

The non-generic `EntityDescriptor` (a `record`, obtained only via `EntityDescriptor.Get<TEntity>()`) is the type actually stored on `Entity`/`IEntityHost` — it erases `TEntity` so `Entity`/`IEntityHost` (non-generic) can hold a descriptor without knowing the archetype at compile time, while still resolving offsets in O(1) through a private `IFieldIndexGetter`/`FieldIndexGetter<TEntity>` closure that calls back into `InternalEntityComponentIndexer<TEntity,TComponent>.Index`.

- `GetOffset<TComponent>()` indexes `OffsetSlots` directly. If `TComponent` is absent, the lazily assigned index is outside the array and the call throws; it does **not** return `-1`.
- `Contains<TComponent>()` is `GetIndex<TComponent>() < OffsetSlots.Length`.
- `EntityIndexer<TEntity, TComponent>.Offset` is a second, simpler flavor of the same static-generic-cache idiom: a `readonly struct` whose single static field does one `Offsets.TryGetValue` per closed `(TEntity,TComponent)` pair, cached forever. `BufferEntityHost<TEntity,TBuffer>` uses this form directly (`Add`/`Set`/`Remove`) because it already knows `TEntity` at compile time and doesn't need the type-erased `EntityDescriptor` facade.

#### `EntityMap<TValue>` / `EntityMap`
```csharp
public class EntityMap<TValue> : Dictionary<Entity, TValue>;
public class EntityMap : EntityMap<Entity>;
```
Plain `Dictionary` subclasses keyed by `Entity`. `Entity` is a non-positional record with generated equality over its instance fields/properties, including `Id`, `Host`, and `Slot`. `Host`/`Slot` change during archetype moves, so a key's hash can change while it is stored. These maps are unsafe as long-lived indexes across structural mutation; prefer an application-owned stable key.

#### `IEntityHost` / `IEntityHost<TEntity>` / `IReactiveEntityHost`
```csharp
public interface IEntityHost : IEnumerable<Entity>, IDisposable
{
    event Action<IEntityHost>? OnDisposed;
    Type EntityType { get; }
    EntityDescriptor Descriptor { get; }
    int Capacity { get; }
    int Count { get; }
    int Version { get; }

    Entity Create();
    void Release(Entity entity);
    void MoveOut(Entity entity);
    Entity GetEntity(int slot);
    ref byte GetByteRef(int slot);
    void GetHList<THandler>(int slot, in THandler handler) where THandler : IRefGenericHandler<IHList>;
    void Add<TComponent>(Entity entity, in TComponent initial);
    void AddMany<TList>(Entity entity, in TList list) where TList : struct, IHList;
    void Set<TComponent>(Entity entity, in TComponent value);
    void Remove<TComponent>(Entity entity, out bool success);
    void RemoveMany<TList>(Entity entity) where TList : struct, IHList;
    object Box(int slot);
    IEntityHost<UEntity> GetSiblingHost<UEntity>() where UEntity : struct, IHList;
    void GetSiblingHostType<UEntity>(IGenericConcreteTypeHandler<IEntityHost<UEntity>> hostTypeHandler) where UEntity : struct, IHList;
    Span<Entity> UnsafeGetEntitySpan();
}
```
One `IEntityHost` instance = one archetype's storage. `EntityType` is the closed `IHList` type; `Descriptor` is that archetype's `EntityDescriptor`; `Version` increments on every structural mutation (`MoveIn`/`MoveOut`) and is used by `Enumerator`s and the iteration extensions (`GuardVersion`) to detect "collection modified during iteration." `GetSiblingHost<UEntity>`/`GetSiblingHostType<UEntity>` resolve the host for a *different* archetype reached by adding/removing a component from this one (used when `Add`/`Remove` moves an entity to a new archetype); `BufferEntityHost` itself throws `NotSupportedException` from `GetSiblingHost` — a `World`-level host wrapper is expected to supply the real cross-archetype lookup (see `Worlds.md`).

`IEntityHost<TEntity> : IEntityHost` adds the strongly-typed `Create(in TEntity initial)`, `MoveIn(Entity, in TEntity)`, and `GetRef(int slot) : ref TEntity`.

`IReactiveEntityHost : IEntityHost` adds `OnEntityCreated`/`OnEntityReleased` events (`EntityHandler?`) for hosts that need to notify observers of entity lifecycle — consumed by the Events/reactive machinery, not implemented in this module.

#### `ISequentialEntityHost`
```csharp
public interface ISequentialEntityHost : IEntityHost
{
    Span<byte> Bytes { get; }
}
```
A marker interface a host implements when its entities are laid out contiguously in memory (slot `i`'s bytes start at `Bytes[i * Descriptor.MemorySize]`). `BufferEntityHost<TEntity,TBuffer>` always implements it. Every `ForSlice`/`RecordSlices` overload branches on `host is ISequentialEntityHost`: when true it takes one `ref Bytes[0]` and computes `i * size` offsets directly (no per-slot indirection); when false it falls back to `host.GetByteRef(i)` per slot. In practice every shipped host is sequential, so the non-sequential branch exists for hosts outside this module's control (e.g. hand-written or future sparse hosts) rather than being exercised by `BufferEntityHost`.

#### `IEntityQuery` / `IReactiveEntityQuery`
```csharp
public interface IEntityQuery : IDisposable
{
    int Count { get; }       // default impl sums Hosts[i].Count
    int Version { get; }
    IReadOnlyList<IEntityHost> Hosts { get; }
}

public interface IReactiveEntityQuery : IEntityQuery
{
    new IReadOnlyList<IReactiveEntityHost> Hosts { get; }
    event Action<IReactiveEntityHost>? OnEntityHostAdded;
    event Action<IReactiveEntityHost>? OnEntityHostRemoved;
}
```
A read-only, possibly multi-host view — typically "every host in the `World` whose `Descriptor` satisfies some `IEntityMatcher`." This module defines the contract and the iteration/enumeration extensions over it; building/maintaining the actual `Hosts` list from a `World` + `IEntityMatcher` is `World`'s responsibility (`Worlds.md`). `IReactiveEntityQuery` additionally tracks host set membership changes live.

#### `IEntityMatcher` / `Matchers`
```csharp
public interface IEntityMatcher
{
    bool Match(IEntityHost host);
}
```
`Matchers` is a combinator library over `IEntityMatcher`, built on `ITypeUnion`/`TypeUnion<T1..T16>` (see `Auxiliary.md`):

- **Leaves**: `Matchers.Any`/`Matchers.None` (constant true/false); `Of<T1..T16>()` → `InclusiveMatcher` (host must contain all listed types); `Exclude<T1..T16>()` → `ExclusiveMatcher` (host must contain none); `From<TTypeUnion>()`/`FromExclusive<TTypeUnion>()` build the same from an existing `ITypeUnion`; extension methods `ITypeUnion.ToMatcher()`/`.ToExclusiveMatcher()` are shorthand for the same.
- **Combinators**: `And`/`Or` always wrap in `AndMatcher`/`OrMatcher` (no simplification — evaluation is just `Left.Match(host) && Right.Match(host)` / `||`).
- **`Not`, `With`, `Without`** are algebraic: instead of always wrapping in a generic `NotMatcher`/`WithMatcher`/`WithoutMatcher`, each is a `switch` expression over the matcher's runtime type that folds into a flatter, equivalent form when possible:
  - `Not(NotMatcher m)` → `m.Inner` (double negation cancels).
  - `Not(InclusiveMatcher m)` → `ExclusiveMatcher(m.Types)` and vice versa.
  - `Not(Any)` → `None`, `Not(None)` → `Any`.
  - Anything else falls through to `new NotMatcher(inner)`.
  - `With(left, right)` merges `right`'s types into an existing `InclusiveMatcher`/`WithMatcher`'s type set (via `ITypeUnion.Merge`) instead of nesting a new nesting level; applied to an `ExclusiveMatcher` it upgrades to `InclusiveAndExclusiveMatcher`; applied to `WithoutMatcher`/`WithAndWithoutMatcher` it merges into the "with" side while preserving the "without" side.
  - `Without(left, right)` is the mirror image, merging into the "without" side.
  - This keeps a chain like `Matchers.Of<A>().With<B>().With<C>().Without<D>()` flatter than repeated wrappers.
- **Known matcher defects:** inclusive and exclusive matchers are logical negations only for one type. For two or more types, `Not(Matchers.Of<A, B>())` should mean "missing A or B," but the implementation requires both to be absent. The reverse conversion has the dual error. Also, `Matchers.Any.With(types)` returns `Matchers.Any` and drops the added requirement. Avoid `Not` over multi-type inclusive/exclusive leaves and do not call `With` on `Matchers.Any`; express those predicates with explicit `And`/`Or` leaves instead.
- **Private record hierarchy**: `AnyMatcher`, `NoneMatcher`, `InclusiveMatcher(ITypeUnion Types)`, `ExclusiveMatcher(ITypeUnion Types)`, `InclusiveAndExclusiveMatcher(ITypeUnion InclusiveTypes, ITypeUnion ExclusiveTypes)`, `NotMatcher(IEntityMatcher Inner)`, `AndMatcher`/`OrMatcher(IEntityMatcher Left, Right)`, `WithMatcher(IEntityMatcher Left, ITypeUnion Right)`, `WithoutMatcher(IEntityMatcher Left, ITypeUnion Right)`, `WithAndWithoutMatcher(IEntityMatcher Inner, ITypeUnion WithTypes, ITypeUnion WithoutTypes)`. All are `record`s (structural equality, useful for caching/deduplicating matcher instances) and all `Match` implementations simply walk `host.Descriptor.Offsets.ContainsKey(...)` per required/forbidden type — `Match` is O(number of types in the matcher), never O(entities).

#### `BufferEntityHost<TEntity>` / `BufferEntityHost<TEntity, TBuffer>`
```csharp
public static class BufferEntityHost<TEntity> where TEntity : struct, IHList
{
    public static BufferEntityHost<TEntity, TBuffer> Create<TBuffer>(TBuffer buffer) where TBuffer : IBuffer<TEntity>;
}

public class BufferEntityHost<TEntity, TBuffer>(TBuffer buffer)
    : IEntityHost<TEntity>, ISequentialEntityHost
    where TEntity : struct, IHList
    where TBuffer : IBuffer<TEntity>
```
The concrete, general-purpose `IEntityHost` implementation. It delegates raw storage to any `IBuffer<TEntity>` (`Buffer` property — see `Buffers.md` for `ArrayBuffer<T>`/`UnmanagedArrayBuffer<T>`) and layers ECS semantics on top:

- `Bytes` reinterprets the buffer's `Span<TEntity>` as `Span<byte>` via `MemoryMarshal.Cast`, satisfying `ISequentialEntityHost`.
- `Create`/`Release` get/return an `Entity` from `Entity.Pool` and call `MoveIn`/`MoveOut`.
- `MoveIn(entity, data)` appends to the buffer (`Buffer.Count++`), stores `data` at the new slot, and stamps `entity.Host`/`entity.Slot`. `MoveOut(entity)` is a **swap-remove**: the last slot's data and its owning `Entity`'s `.Slot` are relocated into the freed slot, then the buffer shrinks by one — O(1), no shifting, but slot indices for the *previously-last* entity change.
- `Add<TComponent>`/`AddMany<TList>`/`RemoveMany<TList>` change the archetype. **Known defect:** the single-component `Add` path calls sibling `MoveIn` before old-host `MoveOut`, so the mutable `Entity.Slot` may already name the new host when the old host removes a slot. `AddMany` and removal capture the old host and move out first. At this commit, create the complete `HList` initially or prefer the bundle/`AddMany` path.
- `GetSiblingHost`/`GetSiblingHostType` on the base class throw `NotSupportedException` — see `IEntityHost` above; overridden concretely only enough to expose `hostTypeHandler.Handle<ArrayEntityHost<UEntity>>()` / `...<UnmanagedArrayEntityHost<UEntity>>()` for the *type*, not the actual sibling-instance lookup (which needs a registry, i.e. `World`).
- `Box(slot)` returns `Buffer.GetRef(slot)` boxed to `object` — the mechanism behind `Entity.Boxed`.
- `Dispose()` disposes only the backing buffer, invokes `OnDisposed`, and suppresses finalization. It does not release/pool the entities, clear `_entities`, or null each entity's `Host`; owners must stop all access and release entities before disposing a raw host. `World.ClearHosts` does not currently satisfy that stronger cleanup contract.

`ArrayEntityHost<TEntity>` and `UnmanagedArrayEntityHost<TEntity>` (Minor Types below) are the two shipped closures of this generic host over `ArrayBuffer<TEntity>`/`UnmanagedArrayBuffer<TEntity>` respectively; both are documented at the storage level in `Buffers.md`.

#### `EntityHostExtensions` / `EntityQueryExtensions` — `Handle`, `ForEach`, `ForSlice`, `Record`/`RecordSlices`
These two static classes provide the entire public iteration surface over, respectively, a single `IEntityHost` and a multi-host `IEntityQuery`. Every member is arity-generated (1 to **6** component type parameters, `C1..C6`) and comes in three call-style tiers layered on top of each other:

1. **`Handle`** is intended to translate runner ranges into `(host, from, to)` callbacks. Host-level handling is straightforward. Query-level handling has snapshot defects: the no-data overload computes the remaining/end values incorrectly, and the data overload used by higher-level helpers retains the first host's version after crossing a boundary. Treat direct query `Handle` and multi-host iteration as requiring a regression test for the exact layout.
   ```csharp
   public static void Handle<TRunner>(
       this IEntityHost host, EntityHostRangeHandler handler, TRunner runner, RunnerBarrier? barrier)
       where TRunner : IRunner
   ```
   After each sub-range runs, `GuardVersion` (a `[Conditional("DEBUG")]` check) compares versions. The check is absent in Release and, on the multi-host data path, can compare the wrong saved version after changing hosts.

2. **`ForEach`** hands the caller an `Entity` reference per slot (`handler(host.GetEntity(i))`). It does not box the entity; it adds the host lookup and exposes the full entity API.
   ```csharp
   public static void ForEach<TRunner>(
       this IEntityHost host, EntityHandler handler, TRunner runner, RunnerBarrier? barrier)
       where TRunner : IRunner;
   ```

3. **`ForSlice`** hands the caller direct `ref C1, ref C2, ...` references straight into component memory — no `Entity` involved unless you use the `...WithEntity` overload family. Internally it always branches on `host is ISequentialEntityHost`:
   - **Sequential path**: take `ref seqHost.Bytes[0]` once, then for each slot `i` compute `nint offset = i * size` and call `c1Offset.Get(ref memRef, offset)` (`ComponentOffset<T>.Get`, `Sia/Components/ComponentOffset.cs`) — pure pointer arithmetic, no per-slot host call.
   - **Fallback path**: call `host.GetByteRef(i)` per slot and offset from that. Exists for any future/external non-sequential `IEntityHost`; not exercised by `BufferEntityHost`.
   ```csharp
   public static void ForSlice<TRunner, C1, C2>(
       this IEntityHost host, ComponentHandler<C1, C2> handler, TRunner runner, RunnerBarrier? barrier)
       where TRunner : IRunner;
   ```
   `ForSlice` is overloaded across `ComponentHandler<C1..C6>`, `DataComponentHandler<TData,C1..C6>` (extra `in TData userData` threaded through, avoiding a closure allocation), and `...WithEntity` variants (`ComponentHandlerWithEntity<C1..C6>`, `DataComponentHandlerWithEntity<TData,C1..C6>`) that additionally pass the owning `Entity`.

4. **`Record`/`RecordSlices`** write each result into a caller-supplied `Span<TResult>` at an index claimed with `Interlocked.Increment`. Parallel writes use distinct positions, but result order follows worker completion rather than entity order. The implementation uses unconstrained raw pointers; use blittable/unmanaged result types unless the exact reference-containing case is proven safe.
   ```csharp
   public static void RecordSlices<TRunner, C1, C2, TResult>(
       this IEntityHost host, Span<TResult> span, ComponentRecorder<C1, C2, TResult> recorder,
       TRunner runner, RunnerBarrier? barrier) where TRunner : IRunner;
   ```
   `Record(host, span)` (no recorder) is a convenience overload using an internal `IdEntityRecorder` to simply collect the `Entity` at each slot into `span`.

Every one of the four families additionally exposes two convenience tiers that fix the `TRunner`, so callers rarely spell out `Handle`/`TRunner` directly:
- **`CurrentThreadRunner` tier** — plain overloads with no `runner`/`barrier` parameters (`host.ForEach(handler)`, `host.ForSlice(handler)`, ...), implemented as `... => host.ForEach(handler, CurrentThreadRunner.Instance, barrier: null)`.
- **`ParallelRunner` tier** — `...OnParallel` overloads (`ForEachOnParallel`, `ForSliceOnParallel`, `RecordOnParallel`, `RecordSlicesOnParallel`) that acquire a `RunnerBarrier.Get()`, run with `ParallelRunner.Default`, and `barrier.WaitAndReturn()` before returning — fully synchronous from the caller's point of view despite fanning out across threads internally.

`EntityQueryExtensions` additionally exposes its own `Enumerator`/`GetEnumerator()` (walks every host in `query.Hosts` in turn, re-checking `query.Version` and each host's `Version` on every `MoveNext`) mirroring `EntityHostExtensions.Enumerator` for a single host.

### Minor Types

| Type | Notes |
|---|---|
| `ArrayEntityHost<TEntity>` | `BufferEntityHost<TEntity, ArrayBuffer<TEntity>>`; managed-array storage. |
| `UnmanagedArrayEntityHost<TEntity>` | `BufferEntityHost<TEntity, UnmanagedArrayBuffer<TEntity>>`; native-memory storage, no GC scanning. |
| `EntityException` / `ComponentConflictException` / `ComponentNotFoundException` | Plain `[Serializable]` exception hierarchy (`EntityException` base) with the standard three constructors. |
| `EntityExceptionHelper` | `ThrowComponentExisted<T>()` / `ThrowComponentNotExisted<T>()` — `[DoesNotReturn]` throw sites factored out of hot paths (e.g. `BufferEntityHost.Add`). |
| `EntityUtility` | `CheckComponent<TComponent>(Entity)` / `CheckComponent<TEntity,TComponent>()` / `CheckComponent<TComponent>(EntityDescriptor)` — throw `InvalidDataException` if a required component is absent. |
| `EntityHandler[<TData>]`, `SimpleEntityHandler[<TData>]` | Delegate shapes for `ForEach`. |
| `EntityHostRangeHandler[<TData>]` | Delegate shape for `Handle`. |
| `EntityRecorder<TResult>` / `EntityRecorder<TData,TResult>` | Delegate shapes for `Record`. |
| `InternalEntityComponentIndexer<TEntity,TComponent>` | `internal static class` with one `static readonly int Index` field, assigned from a shared `Interlocked.Increment` counter (`InternalEntityComponentIndexerShared`) the first time that closed generic type is touched by the JIT/type-loader — this is the mechanism behind `EntityDescriptor<TEntity>.OffsetSlots`'s O(1) lookup. |
| `Types.cs` aliases | `Dispatcher<TEvent> : Dispatcher<Entity,Entity,TEvent>`, `Dispatcher : Dispatcher<IEvent>`, `EventChannel<TEvent>`/`EventChannel`, `EventQueue<TEvent>`/`EventQueue`, `IEventSender<TEvent>`/`IEventSender`, `IEventListener` — these close the generic `Sia/Events` types (documented in `Events.md`) over `Entity` as both target and key, so the rest of the Entities/Worlds code can write `Dispatcher<MyEvent>` instead of `Dispatcher<Entity,Entity,MyEvent>`. |

## Usage

Assume `Position`, `Velocity`, `Health`, and `Dead` are project component structs. The matched components are created together, and the later structural change uses `AddMany` before the query is acquired so the example avoids the defective single-component `Add` path:

```csharp
using System;

using Sia;

// Prefer a World so sibling archetype hosts can be resolved:
using var world = new World();
var entity = world.Create(HList.From(new Position(0, 0), new Velocity(1, 1)));

// Entity-level component access (Get returns a ref into host-owned memory):
ref var position = ref entity.Get<Position>();
position.X += 1; // Deliberately silent: no generated command event.

// At commit 2490804, prefer adding a known component list/bundle rather than
// the defective single-component Add path:
entity.AddMany(HList.From(new Health(100)));

// Building a matcher and iterating a query over every matching host:
var matcher = Matchers.Of<Position, Velocity>()
    .Without(new TypeUnion(typeof(Dead)));
IEntityQuery query = world.Query(matcher);

// Entity-object iteration:
query.ForEach(static entity => {
    ref var p = ref entity.Get<Position>();
    ref readonly var v = ref entity.Get<Velocity>();
    p.X += v.X;
    p.Y += v.Y;
});

// Direct-memory slice iteration — no Entity indirection, parallel-runnable:
query.ForSliceOnParallel(static (ref Position p, ref Velocity v) => {
    p.X += v.X;
    p.Y += v.Y;
});

// Recording a filtered snapshot of results into a caller-owned buffer:
var speeds = new float[query.Count];
query.RecordSlices(speeds.AsSpan(), static (ref Velocity v, out float speed) => {
    speed = MathF.Sqrt(v.X * v.X + v.Y * v.Y);
});
```

## Design Notes

- **Two O(1) offset-lookup idioms, not one.** `EntityDescriptor.GetOffset<T>()` (the type-erased, `Entity`/`IEntityHost`-facing path) resolves through `InternalEntityComponentIndexer<TEntity,TComponent>.Index` into an `ImmutableArray<nint>` — an array read. `EntityIndexer<TEntity,TComponent>.Offset` (used inside `BufferEntityHost<TEntity,TBuffer>`, which already knows `TEntity` statically) instead does one `FrozenDictionary<Type,IntPtr>` lookup, cached forever in a generic static field. Both avoid a per-call `Dictionary` hit; they exist as two idioms because one needs to work through type erasure and the other doesn't.
- **The `EntityDescriptor<TEntity>.OffsetSlots` array-index trick depends on construction order.** `InternalEntityComponentIndexer<TEntity,TComponent>.Index` is a global counter shared across `(TEntity,TComponent)` pairs. Descriptor construction claims indices for present components and sizes the array through the largest one. Later absent-type access normally receives an out-of-range index: `Contains<T>()` returns `false`, while `GetOffset<T>()` throws. The indexer is internal; new code should use the descriptor rather than depending on its ordering invariant.
- **`MoveOut` is swap-remove.** Removing/moving an entity swaps the last slot into the freed one and shrinks the buffer by one — O(1) but it silently changes the `Slot` of whichever entity previously occupied the last slot. Never cache a raw `int` slot across a structural mutation; always go back through `Entity.Slot`.
- **A pooled `Entity` is a mutable lifetime token, not a durable identity.** `Destroy` returns it to a pool without assigning a new `Id` on its next checkout. Any retained reference can silently begin referring to a later entity lifetime.
- **Record equality/hash are mutable.** `Host` and `Slot` participate in generated record equality. Do not keep entities in dictionaries/hash sets while moving them between archetypes; this caveat also affects internal structures that use `Entity` keys.
- **`GuardVersion` is DEBUG-only.** The "don't mutate a host while a `Handle`/`ForEach`/`ForSlice` callback is running" check is compiled out in Release (`[Conditional("DEBUG")]`) — it is a debugging aid, not a runtime safety net. Callbacks that call `Add`/`Remove`/`Create`/`Release` on the host they're iterating are undefined behavior in Release builds (may corrupt the swap-remove bookkeeping or read stale spans).
- **`ForSlice`'s `ISequentialEntityHost` branch is a real perf fork, not a formality.** The sequential path takes one array-bounds-checked reference (`ref Bytes[0]`) and then does pure `nint` arithmetic per slot; the fallback path re-derives a byte reference via a virtual `GetByteRef(i)` call every slot. Every shipped host (`ArrayEntityHost`, `UnmanagedArrayEntityHost`) is sequential, so in practice the fast path is always taken — the branch exists for hosts outside this module.
- **`Matchers`' `Not`/`With`/`Without` algebraic folding is about keeping the matcher tree flat, not about correctness** — the naive always-wrap version would be semantically equivalent, just deeper (and `Match` is O(matcher-tree-size) per host, so deep trees are pure waste since `Match` runs once per host, not once per entity).
- **`Record`/`RecordSlices` avoid output-slot collisions but do not preserve query order under parallel execution.** If stable ordering matters, record `(logicalIndex, value)` or partition output by the runner's range.
- **Missing component access is not a soft `-1` lookup.** `GetOffset<T>` indexes directly and can throw. `GetOrNullRef<T>` catches offset-stage failures broadly but does not catch its initial host byte-ref lookup; guard expected absence with `Contains<T>()`.

## See Also

- [Auxiliary.md](./Auxiliary.md) — `IHList`/`HList<THead,TTail>`, the generic-handler interfaces (`IGenericStructHandler<T>`, `IRefGenericHandler<T>`, `IGenericTypeHandler`, ...), and `ITypeUnion`/`TypeUnion<T1..T16>` that `Matchers` is built on.
- [Buffers.md](./Buffers.md) — `IBuffer<T>`, `ArrayBuffer<T>`, `UnmanagedArrayBuffer<T>`, the storage `BufferEntityHost` wraps.
- [Components.md](./Components.md) — `ComponentOffset<T>`, the `ComponentHandler`/`ComponentRecorder` delegate families `ForSlice`/`RecordSlices` are generic over.
- [Events.md](./Events.md) — the generic `Dispatcher`/`EventChannel`/`EventQueue` types that `Types.cs` specializes for `Entity`.
- [Runners.md](./Runners.md) — `IRunner`, `CurrentThreadRunner`, `ParallelRunner`, `RunnerBarrier`, the execution strategy every arity-generated extension method is parametric over.
- [Systems.md](./Systems.md) — consumes `IEntityQuery` and the `ForEach`/`ForSlice` extensions as the primary way system logic touches entities.
- [Worlds.md](./Worlds.md) — owns the `IEntityHost` collection per archetype and builds `IEntityQuery`/sibling-host resolution on top of `IEntityMatcher`.
