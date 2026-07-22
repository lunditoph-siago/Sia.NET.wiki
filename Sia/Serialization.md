# Serialization

## Source Files

| Path | Scope |
|---|---|
| `Sia/Serialization/Interfaces/IWorldSerializer.cs` | World serializer contract |
| `Sia/Serialization/Interfaces/IHostHeaderSerializer.cs` | Host-header contract |
| `Sia/Serialization/Interfaces/IComponentSerializer.cs` | Component serializer contract |
| `Sia/Serialization/Binary/BinaryWorldSerializer.cs` | Binary world pipeline |
| `Sia/Serialization/Binary/MemoryPackComponentSerializer.cs` | Component encoding and entity references |
| `Sia/Serialization/ReflectionHostHeaderSerializer.cs` | Reflection host headers |
| `Sia/Serialization/EntityRefField.cs` | Reserved reference field value |

Namespaces: `Sia.Serialization`, `Sia.Serialization.Binary`.

The built-in format is implementation-specific and unversioned.

## Contracts

```csharp
public interface IWorldSerializer
{
    static abstract void Serialize<TBufferWriter>(
        ref TBufferWriter writer, World world)
        where TBufferWriter : IBufferWriter<byte>;

    static abstract void Deserialize(
        ref ReadOnlySequence<byte> buffer, World world);
}
```

```csharp
public interface IHostHeaderSerializer
{
    static abstract void Serialize<TBufferWriter>(
        ref TBufferWriter writer, IEntityHost host)
        where TBufferWriter : IBufferWriter<byte>;

    static abstract IEntityHost? Deserialize(
        ref ReadOnlySequence<byte> buffer, World world);
}
```

```csharp
public interface IComponentSerializer : IDisposable
{
    bool Serialize<TBufferWriter,TComponent>(
        ref TBufferWriter writer, in TComponent component)
        where TBufferWriter : IBufferWriter<byte>;

    bool Deserialize<TComponent>(
        ref ReadOnlySequence<byte> buffer,
        ref TComponent component,
        Dictionary<EntityId,Entity> entityMap);
}
```

Default pipeline:

```text
BinaryWorldSerializer
  = BinaryWorldSerializer<ReflectionHostHeaderSerializer,
                          MemoryPackComponentSerializer>
```

## Wire Layout

For each non-empty host:

1. reflection header;
2. big-endian entity count;
3. serialized entity ids;
4. component values in HList order.

The header stores component and host assembly-qualified names. `$A` and `$U`
alias built-in managed/unmanaged world hosts. A missing header terminates input.

Renaming/moving types breaks compatibility. There is no schema version or
migration API.

## Entity References

`MemoryPackComponentSerializer` registers separate formatters for `Entity` and
`Entity?`:

- values serialize as `EntityId.Value`;
- non-nullable unresolved ids deserialize to `default(Entity)`;
- nullable zero/unresolved ids deserialize to `null`;
- resolved ids use the current load's `EntityId -> Entity` map.

All entities in the current host block are mapped before its components load.
References to later host blocks are unresolved. Runtime ids are newly allocated;
serialized ids are not restored.

`EntityRefField` is currently unused.

## Usage

```csharp
var writer = new ArrayBufferWriter<byte>();
BinaryWorldSerializer.Serialize(ref writer, world);

var input = new ReadOnlySequence<byte>(writer.WrittenMemory);
using var loaded = new World();
BinaryWorldSerializer.Deserialize(ref input, loaded);
```

## Constraints

- Save/load requires a quiescent world.
- Load appends to the destination; use a new world.
- Install reactors/listeners only after loading. Creation events observe default
  component values before deserialization writes final values.
- Empty hosts are skipped. Componentless entities do not round-trip correctly.
- Forward references to later archetypes do not resolve.
- Component serializer failures return `false`, but the binary handlers ignore
  the result; partial output/state is possible and there is no rollback.
- Truncated headers/counts can be treated as normal completion.
- Entity counts and ids are not bounded or validated; do not pass untrusted data.
- Require an external version, length, size limit, integrity check, and complete
  input-consumption check.
- The default struct component serializer is copied into handlers; rented state
  from the copy is not reliably disposed.
- Reusing one `MemoryPackComponentSerializer` with another entity map can leak
  the prior reader state; dispose between maps.
- Entity formatter registration is process-global.

See [Entities](Entities.md) and [Worlds](Worlds.md).
