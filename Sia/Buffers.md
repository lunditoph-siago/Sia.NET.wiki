# Buffers (`Sia/Buffers`)

The Buffers module defines `IBuffer<T>`, the minimal growable-storage abstraction that backs every "array of structs" `IEntityHost` in Sia, plus its two concrete implementations: `ArrayBuffer<T>` (managed-heap `T[]`) and `UnmanagedArrayBuffer<T>` (native-heap block obtained via `Marshal.AllocHGlobal`). Both implementations expose the same tiny surface — `ref`-return indexed access, a settable `Count` that grows the backing store on demand, and a zero-copy `Span<T>` view — so that `BufferEntityHost<TEntity, TBuffer>` (see `Sia/Entities/Hosts/BufferEntityHost.cs`) can be written once and generic over which kind of memory an archetype's component tuple lives in.

This sits directly under the `IEntityHost` layer in the pipeline: a `World` owns one `IEntityHost` per archetype, each archetype host owns one `IBuffer<TEntity>` (where `TEntity` is the archetype's closed `IHList` struct type), and each buffer owns one contiguous slot array with one slot per live entity of that archetype. Splitting this out as its own module keeps the "how do I grow a contiguous block of `T` and hand out `ref T` into it" concern completely decoupled from entity/slot bookkeeping, component offset math, and event dispatch, which all live one layer up in `Sia/Entities`.

## Files

| File | Responsibility |
|---|---|
| `Sia/Buffers/Interfaces/IBuffer.cs` | Declares the `IBuffer<T>` contract: capacity/count, `ref`-return indexers, span view, disposal. |
| `Sia/Buffers/ArrayBuffer.cs` | `IBuffer<T>` implementation backed by a managed `T[]`, resized via `Array.Resize`. |
| `Sia/Buffers/UnmanagedArrayBuffer.cs` | `IBuffer<T>` implementation backed by an unmanaged native block, manually resized via `Marshal.AllocHGlobal`/`FreeHGlobal`. |

## Key Types

#### `IBuffer<T>`
The storage contract every entity host buffer implements.

- `bool IsManaged { get; }` — `true` for heap-backed (`ArrayBuffer<T>`), `false` for native-backed (`UnmanagedArrayBuffer<T>`) implementations. It is a pure introspection flag: neither implementation nor `BufferEntityHost` reads it back anywhere in this codebase today.
- `int Capacity { get; }` — both shipped implementations always return `int.MaxValue`; it is not a reflection of the true physical allocation size (see Design Notes).
- `int Count { get; set; }` — the logical number of live slots. Setting it past the current physical allocation triggers a grow-and-copy; setting it to a smaller or equal value is a cheap field write with no shrink/compaction.
- `ref T GetRef(int index)` — indexed access as a `ref T`, letting callers mutate a slot's component data in place without copying.
- `ref T GetRefOrNullRef(int index)` — same, but returns `Unsafe.NullRef<T>()` instead of throwing when `index` is out of range; callers are expected to test with `Unsafe.IsNullRef` before dereferencing.
- `Span<T> AsSpan()` — a zero-copy view over the buffer for bulk operations (e.g. `MemoryMarshal.Cast` to bytes in `BufferEntityHost.Bytes`).
- Extends `IDisposable` so `BufferEntityHost.Dispose()` can release the backing store polymorphically regardless of which implementation is in use.

The interface does not validate `Count >= 0`, `initialCapacity >= 0`, or overflow during doubling/byte-size multiplication. Treat non-negative, realistically sized values as caller preconditions.

#### `ArrayBuffer<T>`
Managed-array-backed `IBuffer<T>`, the default/safe choice — works for any `T`, including archetypes whose component tuple holds managed references.

- Sealed class; primary constructor `ArrayBuffer(int initialCapacity)`, plus a parameterless overload that starts at capacity 0.
- Backing field `private T[] _array`; `Count`'s setter calls `Array.Resize(ref _array, CalculateArraySize(value))` only when the new value exceeds `_array.Length`. It is declared with C#'s `field` keyword directly on the auto-property, so the grow check lives inline in the setter with no separate backing property.
- `GetRef(int index)` is plain `ref _array[index]` — the CLR's normal array bounds check applies (throws `IndexOutOfRangeException`), checked against the *physical* array length, not `Count`.
- `GetRefOrNullRef(int index)` explicitly bounds-checks against `_array.Length` (again the physical length, not `Count`) before returning `ref _array[index]`, or `Unsafe.NullRef<T>()` otherwise.
- `AsSpan()` returns `_array` in full — i.e. the whole physical backing array, which after growth can be larger than `Count`.
- `Dispose()` is a no-op (managed memory is reclaimed by the GC normally); it exists only to satisfy `IBuffer<T>` uniformly.

#### `UnmanagedArrayBuffer<T>`
Native-heap-backed `IBuffer<T>` for archetypes whose component tuple is safe to store off the GC heap.

- Sealed class; same constructor shape as `ArrayBuffer<T>` (`UnmanagedArrayBuffer(int initialCapacity)` plus a parameterless overload).
- Backing state is `private int _length` (physical capacity in elements) and `private IntPtr _mem`, initially allocated with `Marshal.AllocHGlobal(initialCapacity * Unsafe.SizeOf<T>())`.
- `Count`'s setter, on growth, allocates a new native block sized to `CalculateArraySize(value) * Unsafe.SizeOf<T>()`, copies the live elements from the old block (`AsSpan().CopyTo(...)`, still bounded by the *old* `Count` at the time of the call) into the front of the new block, frees the old block with `Marshal.FreeHGlobal`, and swaps `_mem` to point at the new one.
- `GetRef(int index)` builds a `Span<T>((void*)_mem, Count)` and indexes into it, so out-of-range access throws via the span's own bounds check — bounded by the *logical* `Count`, unlike `ArrayBuffer<T>.GetRef`.
- `GetRefOrNullRef(int index)` bounds-checks against `Count` (again the logical count, not `_length`) and, if in range, dereferences directly through `((T*)_mem)[index]` rather than constructing a `Span<T>`.
- `AsSpan()` returns `new Span<T>((void*)_mem, Count)` — bounded to the logical count, unlike `ArrayBuffer<T>.AsSpan()` which exposes the full physical array (see Design Notes).
- `Dispose()` frees `_mem` and sets it to `IntPtr.Zero` (a second dispose is a no-op). It does not reset `Count`/`_length` or guard later access; the buffer is unusable after disposal, and a later ref/span operation can target a null native address.
- The file has no `where T : unmanaged` constraint and opens with `#pragma warning disable CS8500` (suppressing the compiler's "takes the address of / gets the size of a managed type" warning) so that raw pointer operations compile for any `T`. This does not make reference-containing `T` safe.

## Usage

```csharp
using System;
using System.Runtime.CompilerServices;

using Sia;

// Low-level: constructing and growing a buffer directly.
IBuffer<int> buffer = new ArrayBuffer<int>(initialCapacity: 4);
buffer.Count = 10;              // grows the backing T[] to the next power of two >= 10
buffer.GetRef(0) = 42;          // in-place mutation via ref return

ref var maybe = ref buffer.GetRefOrNullRef(999);
if (!Unsafe.IsNullRef(ref maybe)) {
    // index was in range; safe to use `maybe`
}

Span<int> view = buffer.AsSpan();
buffer.Dispose();

// The native-backed twin has the identical surface.
using IBuffer<int> native = new UnmanagedArrayBuffer<int>(initialCapacity: 4);
native.Count = 10;
native.GetRef(0) = 42;
```

```csharp
// Real-world usage: entity hosts pick a buffer implementation per archetype.
// (Full detail on IEntityHost/BufferEntityHost lives in ./Entities.md.)
using Sia;

// TEntity here is a closed IHList archetype struct, e.g. HList<Position, HList<Velocity, EmptyHList>>.
using var managedHost = new ArrayEntityHost<MyArchetype>(initialCapacity: 0);
using var unmanagedHost = new UnmanagedArrayEntityHost<MyArchetype>(initialCapacity: 0);

// Both wrap BufferEntityHost<TEntity, TBuffer> around the matching IBuffer<TEntity>:
//   ArrayEntityHost<T>      -> BufferEntityHost<T, ArrayBuffer<T>>
//   UnmanagedArrayEntityHost<T> -> BufferEntityHost<T, UnmanagedArrayBuffer<T>>
```

## Design Notes

- **Growth strategy is identical and simple in both implementations**: `CalculateArraySize` starts at 8 and doubles until it reaches or exceeds the requested capacity — classic amortized-O(1) power-of-two growth, with an `AggressiveInlining` hint on the helper. Neither buffer ever shrinks its physical allocation; lowering `Count` is a plain field write. This matches the swap-remove pattern used by `BufferEntityHost.MoveOut` (copy the last live slot over the removed one, then decrement `Count`), so freed slots are simply left stale until overwritten by a future grow-in-place write.
- **`Capacity` is a sentinel, not a real size.** Both implementations hard-code `Capacity => int.MaxValue`; it communicates "effectively unbounded" to callers (e.g. `BufferEntityHost.Capacity`), not the current physical allocation. The true physical size lives only in each implementation's private state (`_array.Length` / `_length`) and is not exposed on the interface.
- **The two implementations disagree on which bound `GetRef`/`GetRefOrNullRef`/`AsSpan` check against.** `ArrayBuffer<T>` checks/exposes the *physical* array length (which can exceed `Count` after growth, so `AsSpan()` can return trailing stale/default elements beyond the logical count). `UnmanagedArrayBuffer<T>` checks/exposes the *logical* `Count` in all three members. Code that treats the two implementations interchangeably through `IBuffer<T>` should not rely on `AsSpan().Length == Count`, since that only holds for the unmanaged variant.
- **Precondition — `UnmanagedArrayBuffer<T>` requires an unmanaged/reference-free layout.** The generic constraint does not enforce it. An `IHList` is not automatically safe merely because it is a struct: a component such as `string`, `Entity`, or any reference-containing struct makes the enclosing archetype reference-containing. Storing it in native memory places GC references outside tracked managed storage.
- **Precondition — capacities/counts are non-negative and must not overflow.** Negative initial capacity fails differently between implementations, a negative `Count` is accepted as logical state, and repeated doubling or `initialCapacity * Unsafe.SizeOf<T>()` can overflow.
- **Neither implementation is thread-safe.** `Count`'s setter mutates shared backing state (array swap or pointer swap) with no locking, matching the rest of Sia's single-writer-per-host assumptions.
- **Disposed behavior differs.** `ArrayBuffer<T>.Dispose()` is a no-op and the managed array remains accessible. `UnmanagedArrayBuffer<T>.Dispose()` frees native memory but leaves logical size fields intact and does not throw `ObjectDisposedException`; any later access is invalid. Owners must stop exposing the buffer before disposal.
- Both property setters use the C# `field` contextual keyword directly in the `Count` auto-property's setter body, keeping the "grow before storing" logic co-located with the property instead of split into a separate backing field and method.

## See Also

- [`./Entities.md`](./Entities.md) — `IEntityHost`, `BufferEntityHost<TEntity, TBuffer>`, `ArrayEntityHost`/`UnmanagedArrayEntityHost`, and how slots/entities map onto buffer indices.
- [`./Auxiliary.md`](./Auxiliary.md) — `IHList`, the compile-time archetype structure used as the `T` in `IBuffer<T>` for entity hosts.
- [`./Components.md`](./Components.md) — component definitions and layout that ultimately determine what an archetype `IHList` (and thus a buffer slot) contains.
- [`./Worlds.md`](./Worlds.md) — `World`'s ownership of `IEntityHost` instances, one level above the buffers documented here.
