# Auxiliary

## Source Files

| Path | Scope |
|---|---|
| `Sia/Auxiliary/HList.cs` | HList values, factories, and traversal |
| `Sia/Auxiliary/GenericHandlers.cs` | Generic handler contracts |
| `Sia/Auxiliary/TypeUnion.cs` | Runtime and generic type unions |
| `Sia/Auxiliary/Interfaces/ITypeUnion.cs` | Type-union interfaces |
| `Sia/Auxiliary/TypeIndexer.cs` | Process-local type indexes |
| `Sia/Auxiliary/SparseSet.cs` | Paged sparse set |
| `Sia/Auxiliary/BlockingQueue.cs` | Blocking producer/consumer queue |
| `Sia/Auxiliary/Context.cs` | Thread-static context |
| `Sia/Auxiliary/BufferUtils.cs` | `MemoryOwner<T>` expansion helper |
| `Sia/Auxiliary/Outcome.cs` | Internal result-type helper (`internal`) |

Namespace: `Sia`.

## `IHList`

Archetype value type:

```csharp
var value = HList.From(new Position(), new Velocity());
// HList<Position, HList<Velocity, EmptyHList>>
```

Types:

- `EmptyHList`: terminator;
- `HList<THead,TTail>`: `Head` plus `Tail`;
- `TypeProxy<T>`: type-selected operation marker;
- `HList.From<T1..T10>` and `HList.Cons` factories.

Operations:

| Member | Result |
|---|---|
| `Handle`, `HandleHead`, `HandleTail` | Read-only generic traversal |
| `HandleHeadRef`, `HandleTailRef` | Mutable generic traversal |
| `HandleTypes` | Static type traversal |
| `Filter` | Filtered HList passed to a handler |
| `Concat` | Concatenated HList passed to a handler |
| `Remove(TypeProxy<T>)` | Remove first matching type |
| `Remove(value)` | Remove first equal value |

## Generic Handlers

| Interface | Callback |
|---|---|
| `IHListHandler` | `Handle<THead,TTail>(in THead,in TTail)` |
| `IGenericHandler` | `Handle<T>(in T)` |
| `IGenericHandler<TBase>` | `Handle<T>(in T) where T : TBase` |
| `IGenericStructHandler<TBase>` | Value-type constrained handler |
| `IGenericTypeHandler` | `Handle<T>()` |
| `IGenericTypeHandler<TBase>` | Type handler constrained to `TBase` |
| `IGenericStructTypeHandler<TBase>` | Value-type constrained type handler |
| `IGenericConcreteTypeHandler<TBase>` | Type handler requiring `new()` |
| `IRefGenericHandler` | `Handle<T>(ref T)` |
| `IRefGenericHandler<TBase>` | `Handle<T>(ref T) where T : TBase` |
| `IGenericPredicate` | `Predicate<T>(in T)` |
| `IGenericPredicate<TBase>` | `Predicate<T>(in T) where T : TBase` |

Use handler structs through constrained generic parameters. Fixed-type callbacks
should use ordinary delegates.

## Type Unions

`ITypeUnion` exposes `Types`, `TypeSet`, `Merge`, equality, and hash state.
Implementations:

- `TypeUnion`: runtime type collection;
- `TypeUnion<T1..T16>`: closed generic type collection;
- `StaticTypeUnionBase` / `IStaticTypeUnion`: generic-union base and static cached mirrors;
- `TypeUnionHelper`: public sorting, hashing, and equality helpers.

Constraints:

- equality is positional and hash-gated, not mathematical set equality;
- arities 7, 11, and 14 retain declaration order;
- the hash-only sort comparer can collapse distinct types with colliding hashes.

Use canonical type ordering for equality/cache keys. Use `TypeSet` for membership.

## Type Indexers

`TypeIndexer<T>.Index` assigns a process-local integer on first access. Values are
stable only within the process and index space; do not persist them.

`EventTypeIndexer<TEvent>` and `InternalComponentIndexer<TComponent>` use separate
counters.

## `SparseSet<T>`

Paged `IDictionary<int,T>` with dense value storage and swap-remove deletion.

Key APIs:

- indexer, `Add`, `Remove`, `ContainsKey`, `TryGetValue`, `Clear`;
- `GetValueRefOrNullRef` and `GetOrAddValueRef`;
- `KeySpan`, `ValueSpan`, `UnsafeRawKeys`, `UnsafeRawValues`.

Constraints:

- keys must be non-negative and `pageSize` positive;
- removal changes iteration order;
- `UnsafeRawKeys` and `UnsafeRawValues` must remain parallel.

## `BlockingQueue<T>`

`ConcurrentQueue<T>` plus blocking `Dequeue`.

- `Enqueue` rejects completed queues;
- `Dequeue` blocks until data or completion;
- `Complete` is idempotent and wakes every waiter, not just one;
- completion stops `Dequeue` once queued items are drained;
- racing `Enqueue` with `Complete` is unsupported;
- safe with multiple concurrent consumers, e.g. `ActorRuntime`'s worker pool.

## `Context<T>`

`Context<T>.Current` uses `[ThreadStatic]` storage. `World` does not use it —
an entity resolves its world from `entity.Host.World` instead (see
[Worlds](Worlds.md#entity-world-ownership)). A typical use is per-thread state
for a custom `ParallelRunner`:

```csharp
Context<ConnectionSlot>.Current = new ConnectionSlot(id);
```

`With` restores the previous value in `finally`. Values do not flow to worker
threads or async continuations. `Context.Get<T>()` throws `NotSupportedException`
when no value is set.

## `BufferUtils`

`BufferUtils.Expand<T>` allocates a double-sized `MemoryOwner<T>` and copies the
old contents. The caller must dispose the old owner. No current runtime path uses
this helper.

See [Buffers](Buffers.md), [Entities](Entities.md), and [Events](Events.md).
