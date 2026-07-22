# Buffers

## Source Files

| Path | Scope |
|---|---|
| `Sia/Buffers/Interfaces/IBuffer.cs` | Buffer contract |
| `Sia/Buffers/ArrayBuffer.cs` | Managed implementation |
| `Sia/Buffers/UnmanagedArrayBuffer.cs` | Native implementation |

## `IBuffer<T>`

| Member | Contract |
|---|---|
| `IsManaged` | Backing storage classification |
| `Capacity` | Currently always `int.MaxValue` |
| `Count` | Logical count; growth occurs on increase |
| `GetRef(index)` | Mutable element reference |
| `GetRefOrNullRef(index)` | Element or `Unsafe.NullRef<T>()` |
| `AsSpan()` | Backing span |
| `Dispose()` | Release owned storage |

Callers must keep counts/capacities non-negative and below allocation-overflow
limits; implementations do not validate these preconditions consistently.
Implementations are not thread-safe.

## `ArrayBuffer<T>`

- Managed `T[]` storage.
- Growth starts at 8 and doubles; storage never shrinks.
- `GetRef` and `GetRefOrNullRef` check physical array length.
- `AsSpan()` exposes physical array length, which can exceed `Count`.
- `Dispose()` is a no-op.

## `UnmanagedArrayBuffer<T>`

- Native storage allocated with `Marshal.AllocHGlobal`.
- Growth starts at 8 and doubles; storage never shrinks.
- `GetRef`, `GetRefOrNullRef`, and `AsSpan()` use logical `Count`.
- `Dispose()` frees the pointer but does not reset `Count`/physical-length state
  or guard subsequent access.
- The API does not enforce `where T : unmanaged`; `T` must be reference-free.

## Example

```csharp
using IBuffer<int> buffer = new ArrayBuffer<int>(4);
buffer.Count = 10;
buffer.GetRef(0) = 42;

ref var value = ref buffer.GetRefOrNullRef(9);
if (!Unsafe.IsNullRef(ref value)) {
    Console.WriteLine(value);
}
```

## Host Mapping

| Host | Buffer |
|---|---|
| `ArrayEntityHost<TEntity>` | `ArrayBuffer<TEntity>` |
| `UnmanagedArrayEntityHost<TEntity>` | `UnmanagedArrayBuffer<TEntity>` |

Do not depend on `AsSpan().Length == Count` through `IBuffer<T>`; the two
implementations differ. Stop all access before disposing native storage.

See [Entities](Entities.md).
