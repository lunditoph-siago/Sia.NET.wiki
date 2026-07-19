# Auxiliary (`Sia/Auxiliary`)

Auxiliary is Sia's foundation layer: primitives that other modules build on but that do not belong to one domain concept. Nothing here knows about `World`, `Entity`, or `IEntityHost`; it supplies the vocabulary used for allocation-conscious, mostly reflection-free hot paths.

Three ideas dominate the folder. `IHList` is a compile-time heterogeneous linked list: an entity's component set is a closed `HList<T1, HList<T2, ...>>` type, and other modules walk it through generic-handler interfaces. These handlers express a callback whose method remains generic over a type selected by the callee; constrained struct use can avoid boxing and gives the JIT a specialization opportunity. `ITypeUnion`/`TypeUnion<T1..T16>` represents type collections for matchers and event unions. `TypeIndexer<T>` demonstrates the static-generic-cache idiom reused by event and component indexers.

## Files

| File | Responsibility |
|---|---|
| `Sia/Auxiliary/BlockingQueue.cs` | Concurrent FIFO operations with blocking `Dequeue`; completion has race and wake-up limitations |
| `Sia/Auxiliary/BufferUtils.cs` | Static helper for growing a `MemoryOwner<T>` buffer (currently unreferenced elsewhere in the codebase — see Design Notes) |
| `Sia/Auxiliary/Context.cs` | `[ThreadStatic]` ambient-value slot per type, keyed by `T` |
| `Sia/Auxiliary/GenericHandlers.cs` | Zero-allocation "generic visitor" interface family used to pass generic callbacks without `Func<T>`/boxing |
| `Sia/Auxiliary/HList.cs` | `IHList` heterogeneous cons-list, its `EmptyHList`/`HList<THead,TTail>` implementations, and `HList.From`/`Cons` factories |
| `Sia/Auxiliary/Interfaces/ITypeUnion.cs` | `ITypeUnion` / `IStaticTypeUnion` contracts for immutable type-set values |
| `Sia/Auxiliary/SparseSet.cs` | Paged sparse-set `IDictionary<int,T>` implementation for dense iteration over sparse integer keys |
| `Sia/Auxiliary/TypeIndexer.cs` | `TypeIndexer<T>` — the canonical static-generic-cache O(1) type-index idiom |
| `Sia/Auxiliary/TypeUnion.cs` | `TypeUnion` (runtime list) and arity-generated `TypeUnion<T1..T16>` (compile-time) implementations of `ITypeUnion` |

## Key Types

#### `IHList` / `EmptyHList` / `HList<THead, TTail>`
`IHList` is a structural, compile-time heterogeneous linked list ("HList" / cons-list). Every entity archetype in Sia *is* a closed `IHList` generic instantiation — e.g. an entity with `Position` and `Velocity` is the type `HList<Position, HList<Velocity, EmptyHList>>`. Because the shape is fully generic, walking it never requires reflection, boxing, or a `foreach` over `object[]`.

- `EmptyHList` — the terminator; a zero-size `struct` implementing every `IHList` member as a no-op.
- `HList<THead, TTail>` — `THead Head` + `TTail Tail` fields (`TTail : struct, IHList`), i.e. one cons cell. Constructed via primary constructor `HList(in THead head, in TTail tail)`.
- Core traversal members on `IHList`:
  | Member | Purpose |
  |---|---|
  | `Handle<THandler>(in THandler)` where `THandler : IHListHandler` | Visits `(Head, Tail)` as a pair in one call |
  | `HandleHead<THandler>(in THandler)` where `THandler : IGenericHandler` | Visits `Head` only, by value |
  | `HandleHeadRef<THandler>(ref THandler)` where `THandler : IRefGenericHandler` | Visits `Head` only, by `ref` (in-place mutation) |
  | `HandleTail<THandler>(in THandler)` where `THandler : IGenericHandler<IHList>` | Visits `Tail` (the rest of the list) as an `IHList` |
  | `HandleTailRef<THandler>(ref THandler)` where `THandler : IRefGenericHandler<IHList>` | Visits `Tail` by `ref` |
  | `Filter<TPredicate, THandler>(in TPredicate, in THandler)` | Builds a new `IHList` containing only elements where `predicate.Predicate(head)` is true, then passes it to `handler.Handle` |
  | `Concat<THList, THandler>(in THList, in THandler)` | Appends `list` to the end of this list, passes the result to `handler.Handle` |
  | `Remove<TValue, THandler>(TypeProxy<TValue>, in THandler)` | Removes the first element whose *type* is `TValue`; returns `false`/leaves list untouched if not found |
  | `Remove<TValue, THandler>(in TValue, in THandler)` where `TValue : IEquatable<TValue>` | Removes the first element equal (by `IEquatable`) to `value` |
  | `static virtual HandleTypes<THandler>(in THandler)` where `THandler : IGenericTypeHandler` | Static-abstract traversal over element *types* only (no instances needed) — used when only `Type` metadata matters, e.g. building an `EntityDescriptor` |
- `Filter`/`Concat`/`Remove` all thread an accumulator handler (`TailConcater<THandler>`, a private nested struct) down the recursion so a brand-new `HList` type is assembled purely through generic instantiation — no intermediate list/array allocation.
- `TypeProxy<T>` is a zero-size marker struct (`public static TypeProxy<T> _ => default;`) used only to select the type-based `Remove` overload without needing an actual `T` instance.
- `HList` (static class) provides ergonomic construction: `HList.From<T1>(...)` through `HList.From<T1..T10>(...)` build a right-nested `HList<T1, HList<T2, ...>>` terminated by `EmptyHList`, and `HList.Cons<THead,TTail>(head, tail)` prepends one element. All are `[MethodImpl(AggressiveInlining)]`.
- Because every `IHList` operation is generic over the handler type, constrained call sites give the JIT an opportunity to specialize the walk for a fixed archetype. Devirtualization and inlining are runtime decisions, not guarantees. `EntityDescriptor<TEntity>` computes and caches offsets once per closed archetype type.

#### Generic handler interfaces (`GenericHandlers.cs`)
A family of single-method interfaces for callbacks whose invocation must itself remain generic over the visited type. Callers commonly use a struct and constrained generic parameter to avoid boxing at that boundary. An ordinary fixed-type delegate does not inherently box a value-type argument, and specialization/inlining remain JIT choices.

| Interface | Signature | Use case |
|---|---|---|
| `IGenericHandler` | `void Handle<T>(in T value)` | Visit any value, read-only |
| `IGenericHandler<in TBase>` | `void Handle<T>(in T value) where T : TBase` | Same, constrained to a base type/interface (e.g. `IHList`) |
| `IGenericStructHandler<in TBase>` | `void Handle<T>(in T value) where T : struct, TBase` | Same, constrained to value types (used for `IHList` results, which are always structs) |
| `IGenericTypeHandler` / `IGenericTypeHandler<in TBase>` | `void Handle<T>()` | Visit a *type*, no instance — used by `IHList.HandleTypes` |
| `IGenericStructTypeHandler<in TBase>` | `void Handle<T>() where T : struct, TBase` | Type-only visit constrained to structs |
| `IGenericConcreteTypeHandler<in TBase>` | `void Handle<T>() where T : TBase, new()` | Type-only visit requiring a public parameterless constructor |
| `IRefGenericHandler` / `IRefGenericHandler<in TBase>` | `void Handle<T>(ref T value)` | Visit with **mutable** access, e.g. writing into an entity's component memory in place |
| `IGenericPredicate` / `IGenericPredicate<in TBase>` | `bool Predicate<T>(in T value)` | Generic boolean test, e.g. `IHList.Filter`'s predicate parameter |

All are implemented as `struct`s at call sites throughout `Entities`, `Components`, and `Events` (e.g. `EntityDescriptor`'s private `OffsetRecorder`/`HeadRecorder`) to keep the handler itself stack-allocated and the generic method fully inlinable.

#### `ITypeUnion` / `IStaticTypeUnion`
`ITypeUnion` is the abstract notion of an immutable collection of `Type`s used as a set by matchers and event unions. The interface exposes both a positional `Types` array and a membership `TypeSet`. At this commit, equality is **not reliably order-independent**; callers must use a canonical order (see Design Notes).

- `ITypeUnion : IEquatable<ITypeUnion>`
  - `ImmutableArray<Type> Types` — positional type list. Most implementations attempt hash-based sorting/deduplication, but arities 7, 11, and 14 retain declaration order and hash collisions can remove distinct types.
  - `FrozenSet<Type> TypeSet` — O(1) membership test.
  - `ITypeUnion Merge(ITypeUnion other)` — returns a new union containing the combined type set.
- `IStaticTypeUnion : ITypeUnion` adds `static virtual` mirrors (`StaticTypes`, `StaticHash`, `StaticTypeSet`) so implementers can expose the same data as compile-time-cached statics in addition to instance properties — this is what `TypeUnion<T1..T16>` implements.

#### `TypeUnion` / `TypeUnion<T1..T16>` / `TypeUnionHelper`
Two complementary implementations of `ITypeUnion`, plus the shared math both use.

- `TypeUnionHelper` (static) — `CreateSortedArray` deduplicates/sorts using a comparer that compares only `Type.GetHashCode`; `CalculateHash` combines elements in array order; `Equals` is hash-gated and then compares `Types` positionally. Hash collisions in the comparer can collapse distinct types.
- `TypeUnion : ITypeUnion` — a **runtime-constructed** union: `new TypeUnion(typeof(A), typeof(B), ...)` or from an `IEnumerable<Type>`. Types/hash are computed once in the constructor and cached in fields. Use this when the type set isn't known until runtime.
- `TypeUnion<T1>` ... `TypeUnion<T1, ..., T16>` — **compile-time-shaped** unions, one class per arity from 1 to 16. Static type data is cached per closed generic type, but APIs such as `Matchers.Of<T...>()` still construct matcher and union wrapper objects.
- Arity 7, 11, and 14 store declaration order instead of using `CreateSortedArray`. `TypeSet` membership remains set-like, but `Equals` is positional and hash-gated, so permutations and comparisons with sorted runtime unions can fail.

#### `TypeIndexer<T>` — the static-generic-cache idiom
```csharp
internal static class TypeIndexerShared
{
    private static int _index = -1;
    public static int GetNext() => Interlocked.Increment(ref _index);
}

public static class TypeIndexer<T>
{
    public static int Index { get; } = TypeIndexerShared.GetNext();
}
```
This is a **named idiom**, not just one utility class: a generic static class whose only member is a `static readonly`/get-only value computed once, the first time that *closed* generic type (`TypeIndexer<Foo>`) is touched by the CLR. Because each closed generic instantiation gets its own independently-initialized static field, `TypeIndexer<T>.Index` behaves like a `Dictionary<Type, int>` lookup keyed by `T`, but resolves at JIT/field-access time with no dictionary, no lock, and no boxing — just a per-`T` static field read. `TypeIndexerShared.GetNext()` hands out sequential indices via `Interlocked.Increment`, so indices are stable per-process but only assigned lazily, on first use, and are **not** deterministic across runs or reproducible from a type alone (no persistence).

The same shape is duplicated (not shared/generalized) at the point of use elsewhere in the codebase, each with its own private counter so index spaces don't collide across unrelated domains:
- `Events.EventTypeIndexer<T>` (`Sia/Events/EventTypeIndexer.cs`), constrained to `T : IEvent`, backing `Dispatcher<TTarget,TKey,TEvent>`'s per-event-type listener-list lookup.
- `Entities.InternalEntityComponentIndexer<TEntity, TComponent>` (`Sia/Entities/TypeIndexers/InternalEntityComponentIndexer.cs`), a *two*-parameter version keyed by the `(archetype, component)` pair, backing `EntityDescriptor<TEntity>`'s `OffsetSlots` array indexing.

When documenting those types elsewhere, describe them as "instances of the `TypeIndexer<T>` idiom" rather than re-deriving the mechanism.

#### `SparseSet<T>`
A paged sparse-set implementation of `IDictionary<int, T>` / `IReadOnlyDictionary<int, T>`, optimized for workloads with sparse, possibly-large integer keys (e.g. entity slot indices) that still need dense, cache-friendly iteration over the *values*.

- Backing storage: a dense `List<T> _dense` (actual values, packed), a parallel `List<int> _reverse` (dense-index → original key, for enumeration/removal), and `List<Page> _pages` where each `Page` is a `MemoryOwner<int>` of `PageSize` (default `256`) sparse-index → dense-index slots, lazily allocated and filled with `int.MaxValue` as a "not present" sentinel.
- Construction: `SparseSet(int pageSize = 256)`; `PageSize` is settable via `init`.
- Key members: `this[int index]` (get throws `KeyNotFoundException` if absent, set upserts), `Add`, `Remove` (both a `bool Remove(int)` and an out-value overload), `TryGetValue`, `ContainsKey`, `Clear`.
- Ref-returning fast paths avoid a second lookup: `ref T GetValueRefOrNullRef(int index)` (returns `Unsafe.NullRef<T>()` if absent — caller must check with `Unsafe.IsNullRef`) and `ref T GetOrAddValueRef(int index, out bool exists)`.
- Bulk/raw access for hot loops: `KeySpan` / `ValueSpan` (`ReadOnlySpan<int>` / `Span<T>` over the dense arrays) and `UnsafeRawKeys` / `UnsafeRawValues` (direct `List<T>` handles — mutate with care, they must stay parallel to each other).
- Removal is O(1): `RemoveValue` swaps the removed dense entry with the last dense entry (classic swap-remove), then patches the moved element's page slot to point at its new dense index.
- Each `Page` is itself ref-counted (`Page.Count`); when a page's last live entry is removed, its `MemoryOwner<int>` is disposed and the page reverts to `default` — pages are freed individually as regions of the key space empty out, not just at `Clear()`.

#### `BlockingQueue<T>`
A small producer/consumer queue built from `ConcurrentQueue<T>` and `AutoResetEvent`. Enqueue/dequeue use concurrent storage, but completion is not a fully synchronized multi-consumer lifecycle.

- `Enqueue(T item)` — throws `InvalidOperationException` if the queue `IsCompleted`; otherwise enqueues and pulses the event.
- `Dequeue(out T item)` — blocks (`AutoResetEvent.WaitOne()`) until an item is available or the queue is completed; returns `false` (with `item` defaulted) once completed and drained. Uses `[MaybeNullWhen(false)]`.
- `TryPeek(out T result)` — non-blocking peek, delegates straight to `ConcurrentQueue<T>.TryPeek`.
- `Complete()` — idempotent; sets `IsCompleted` and pulses one `AutoResetEvent` waiter. A single blocked consumer wakes and returns `false`; several blocked consumers are not all guaranteed to wake.
- `Enqueue` racing `Complete` is unsupported: the completion flag is checked separately from enqueueing, so an item can be accepted after completion and then remain undrained. Stop producers before completing.
- No `Count`/enumeration surface — this is intentionally a narrow blocking-channel primitive, not a general collection.

#### `Context<T>` / `Context`
An ambient-value slot, one per closed type `T`, backed by `[ThreadStatic]` storage — the same static-generic-cache shape as `TypeIndexer<T>`, but holding a mutable current *value* instead of a fixed index.

- `Context<T>.Current` — thread-local get/set property. `World.Current` (in the `Worlds` module) is implemented as `Context.Get<World>()`, i.e. `Context<World>.Current` with a `NotSupportedException` guard against no ambient world.
- `Context<T>.With(T value, Action action)` — scoped override: saves the previous value, sets `value`, runs `action`, and restores the previous value in a `finally` block even if `action` throws.
- `Context.Get<T>()` (non-generic companion class) — throws `NotSupportedException` when a reference/nullable current value is `null`. For a non-nullable value type, the thread-static default value is indistinguishable from an explicitly assigned value, so absence is not detectable.
- Because storage is `[ThreadStatic]`, each thread has its own independent current slot, so access to the slot itself is isolated without synchronization. This does not make a referenced mutable value thread-safe. A value set on one thread is invisible on another (including pooled/worker threads unless the ambient value is re-established there).

#### `BufferUtils`
A single static helper: `MemoryOwner<T> Expand<T>(MemoryOwner<T> owner)` allocates a new `MemoryOwner<T>` of double the input's length (`AllocationMode.Clear`), copies the old contents in, and returns the new owner (the caller is responsible for disposing the old one). `[MethodImpl(AggressiveInlining)]`. Despite the name suggesting it backs the `Buffers` module, a repo-wide search finds no call site anywhere else in the codebase at this commit — `ArrayBuffer<T>`/`UnmanagedArrayBuffer<T>` (see [`./Buffers.md`](./Buffers.md)) grow via their own `Array.Resize`/`Marshal`-based logic instead. Treat `BufferUtils.Expand` as dead/scaffolding code rather than a load-bearing dependency; verify with a fresh search before relying on it or removing it.

## Usage

```csharp
using System;

using Sia;

file static class AuxiliaryPatterns
{
    private readonly record struct Position(int X, int Y);
    private readonly record struct Velocity(int X, int Y);
    private readonly record struct Dead;

    private readonly struct PrintHandler : IGenericHandler
    {
        public void Handle<T>(in T value) => Console.WriteLine(value);
    }

    private readonly struct RecursivePrinter : IGenericHandler<IHList>
    {
        public void Handle<T>(in T value)
            where T : IHList
            => PrintAll(value);
    }

    public static void Run()
    {
        // The inferred type is HList<Position, HList<Velocity, EmptyHList>>.
        var archetype = HList.From(new Position(0, 0), new Velocity(1, 1));
        PrintAll(archetype);

        var withPositionAndVelocity = Matchers.Of<Position, Velocity>();
        var withoutDead = Matchers.Exclude<Dead>();
        var matcher = withPositionAndVelocity.And(withoutDead);
        Console.WriteLine(matcher);

        var positionSlot = TypeIndexer<Position>.Index;
        Console.WriteLine(positionSlot);

        using var world = new World();
        Context<World>.With(world, () => {
            var current = Context<World>.Current;
            Console.WriteLine(ReferenceEquals(world, current));
        });

        var slots = new SparseSet<string>(pageSize: 128);
        slots.Add(4096, "far-away entity");
        ref var slotRef = ref slots.GetOrAddValueRef(10, out var existed);
        slotRef = "near entity";
        Console.WriteLine(existed);

        foreach (var (key, value) in slots) {
            Console.WriteLine($"{key}: {value}");
        }
    }

    private static void PrintAll<TList>(in TList list)
        where TList : struct, IHList
    {
        list.HandleHead(new PrintHandler());
        list.HandleTail(new RecursivePrinter());
    }
}
```

`SparseSet<T>` requires `pageSize > 0` and non-negative keys; the constructor and public methods do not validate these preconditions consistently.

## Design Notes

- **Generic handlers express a generic callback without boxing the visited value at the interface boundary.** Constrained calls give the JIT an opportunity to specialize and inline. Devirtualization is an optimization, not a language guarantee; ordinary fixed-type delegates do not inherently box value types either.
- **`IHList` traversal is intended to be structural.** Hot callers use concrete constrained generic parameters (`where TEntity : struct, IHList`) rather than storing list nodes as `IHList` interface values.
- **`Filter`/`Concat`/`Remove` build new list *types* through generic recursion**, threading a `TailConcater<THandler>` accumulator down the call stack instead of building an intermediate array — the "result" only fully materializes as a new `HList<...>` generic instantiation at the base case.
- **The static-generic-cache idiom (`TypeIndexer<T>`) trades determinism for speed.** Indices are assigned lazily via `Interlocked.Increment` on first access to each closed generic type, so they are stable within a process but arbitrary across runs — never serialize a `TypeIndexer<T>.Index` value or assume a fixed mapping between types and indices.
- **`TypeUnion<T1..T16>` caches type metadata at class initialization**, but consumers can still allocate wrapper/matcher instances.
- **Known defect — equality is not a mathematical set equality.** Arity 7, 11, and 14 keep declaration order, `CalculateHash` is order-sensitive, and `Equals` compares array positions. The hash-only sort comparer can also treat distinct colliding types as duplicates. Use `TypeSet` only for membership and keep a canonical order for equality/keys.
- **`SparseSet<T>` removal is swap-remove (O(1), unordered).** Iteration order is *not* stable across removals — the element previously at the end of `_dense` gets moved into the removed slot's position.
- **`Context<T>.Current` is `[ThreadStatic]`.** Values set with `Context<T>.With(...)` or direct assignment are only visible on the thread that set them; code that hops threads (e.g. via `Task.Run` or a thread-pool continuation) must re-establish the ambient value explicitly.
- **`BlockingQueue<T>.Complete()` is one-way but only wakes one waiter per signal.** It is suitable for the tested single-consumer case, not a proven multi-consumer shutdown primitive.
- **`BufferUtils.Expand<T>` appears to be dead code.** A repo-wide search at this commit finds no call site anywhere outside its own declaration — `ArrayBuffer<T>`/`UnmanagedArrayBuffer<T>` (see [`./Buffers.md`](./Buffers.md)) each implement their own, unrelated growth logic. Don't assume it backs the `Buffers` module just because the names suggest it; re-verify with a fresh search before depending on it or deleting it.

## See Also

- [`./Entities.md`](./Entities.md) — `EntityDescriptor<TEntity>` walks `IHList` via `IRefGenericHandler<IHList>` to compute per-component byte offsets, and `Matchers` builds queries on top of `ITypeUnion`.
- [`./Components.md`](./Components.md) — component bundles (`IBundle`) and `DynBundle` also traverse `IHList` structures.
- [`./Events.md`](./Events.md) — `EventUnion` mirrors `TypeUnion<T1..T16>` for event-type sets, and `EventTypeIndexer<T>` reuses the `TypeIndexer<T>` idiom.
- [`./Buffers.md`](./Buffers.md) — the module `BufferUtils.Expand`'s name suggests it should back, though it currently doesn't (see Design Notes above); both modules solve "grow a buffer" independently.
- [`./Worlds.md`](./Worlds.md) — `World.Current` resolves through `Context.Get<World>()`, and `SubWorld` ticks use `Context<World>.With` to scope the ambient world.
