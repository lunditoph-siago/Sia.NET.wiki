# Serialization (`Sia/Serialization`)

This module serializes the hosts, entities, and components held by a `World` and reconstructs compatible runtime state. The format is a snapshot-specific binary representation, not a durable or versioned storage contract: it embeds assembly-qualified type names and has the failure and reference-order limitations documented below.

It exists as its own module because save/load is fundamentally a **cold path**: unlike the rest of Sia, which is written to avoid reflection, boxing, and allocation on every frame, this code is allowed to use `Type.GetType`, `Activator.CreateInstance`, `MethodInfo.MakeGenericMethod`, string parsing, and `Dictionary<TKey,TValue>` freely, because it runs once per save or load call rather than once per entity per frame.

The module is a three-layer contract, thinnest at the bottom:

- **`IWorldSerializer`** — serializes/deserializes an entire `World`.
- **`IHostHeaderSerializer`** — serializes/deserializes the archetype metadata (which component types, in what order, and which concrete host type) that precedes each host's entity block.
- **`IComponentSerializer`** — encodes/decodes a single value (a component, or an `EntityId`) to/from a byte buffer.

`BinaryWorldSerializer<THostHeaderSerializer, TComponentSerializer>` composes the three layers into one concrete pipeline, and `BinaryWorldSerializer` pins it to the two implementations shipped in this folder: `ReflectionHostHeaderSerializer` and `MemoryPackComponentSerializer`.

## Files

| File | Responsibility |
|---|---|
| `Interfaces/IWorldSerializer.cs` | Top-level static-abstract contract: serialize/deserialize an entire `World`. |
| `Interfaces/IHostHeaderSerializer.cs` | Static-abstract contract: serialize/deserialize one host's archetype metadata. |
| `Interfaces/IComponentSerializer.cs` | Instance contract: encode/decode a single component (or `EntityId`) value. |
| `ReflectionHostHeaderSerializer.cs` | Reflection-based `IHostHeaderSerializer`: encodes component types + host type as delimited text, reconstructs the host at load time. |
| `EntityRefField.cs` | Small record struct pairing a raw memory address with an `EntityId`. |
| `Binary/BinaryWorldSerializer.cs` | Concrete `IWorldSerializer`: walks every host/entity in a `World`, driving the header and component serializers to produce/consume the binary stream. |
| `Binary/MemoryPackComponentSerializer.cs` | `IComponentSerializer` built on MemoryPack; also owns the `Entity` ↔ `EntityId` reference-resolution formatter. |

## Key Types

#### `IWorldSerializer`
```csharp
public interface IWorldSerializer
{
    static abstract void Serialize<TBufferWriter>(ref TBufferWriter writer, World world)
        where TBufferWriter : IBufferWriter<byte>;
    static abstract void Deserialize(ref ReadOnlySequence<byte> buffer, World world);
}
```
- Uses C# *static abstract interface members* rather than instance methods: a caller picks the concrete pipeline via a generic type parameter (`TWorldSerializer : IWorldSerializer`) instead of paying for virtual dispatch, matching the rest of the codebase's "generic over virtual" style even though this is a cold path.
- Generic over `IBufferWriter<byte>` on write and `ReadOnlySequence<byte>` on read, so callers can plug in `ArrayBufferWriter<byte>`, a pipe writer, or any other BCL buffer abstraction.
- Implemented by `BinaryWorldSerializer<,>`.

#### `IHostHeaderSerializer`
```csharp
public interface IHostHeaderSerializer
{
    static abstract void Serialize<TBufferWriter>(ref TBufferWriter writer, IEntityHost host)
        where TBufferWriter : IBufferWriter<byte>;
    static abstract IEntityHost? Deserialize(ref ReadOnlySequence<byte> buffer, World world);
}
```
- One header is written per non-empty host (archetype), immediately before that host's entity payload.
- `Deserialize` doubles as the stream's end-of-data sentinel: `BinaryWorldSerializer.Deserialize` loops calling this until it returns `null`, meaning "no more host blocks in the buffer."
- Implemented by `ReflectionHostHeaderSerializer`.

#### `IComponentSerializer`
```csharp
public interface IComponentSerializer : IDisposable
{
    bool Serialize<TBufferWriter, TComponent>(ref TBufferWriter writer, in TComponent component)
        where TBufferWriter : IBufferWriter<byte>;
    bool Deserialize<TComponent>(
        ref ReadOnlySequence<byte> buffer, ref TComponent component, Dictionary<EntityId, Entity> entityMap);
}
```
- An *instance* contract (not static-abstract), because implementations carry mutable, poolable writer/reader state — hence `IDisposable`.
- The same generic method is used for real components **and** for `EntityId` itself: `BinaryWorldSerializer` serializes/deserializes each entity's id through this exact API, so entity identity has no special wire format of its own.
- `Deserialize` always takes the `entityMap` (`old EntityId` → live `Entity`) so that any `Entity`-valued field inside a component can be resolved against entities already recreated in this load call — see `MemoryPackComponentSerializer.EntityFormatter` below.
- Implemented by `MemoryPackComponentSerializer`.

#### `ReflectionHostHeaderSerializer`
`sealed class` satisfying `IHostHeaderSerializer`'s static-abstract members. Its wire format is delimiter-separated UTF-16 text (`Dividor = ";"`), two fields per host:

1. **Component list** — `'|'`-joined `AssemblyQualifiedName` of every type in `host.Descriptor.Components`, in descriptor order.
2. **Host-type token** — one of three forms, chosen to keep common cases compact:
   - `$A` / `$U` — alias for the two built-in storage hosts (`ArrayEntityHost<>`, `UnmanagedArrayEntityHost<>`) when the host is a `WorldEntityHost<TEntity, TInnerHost>` wrapping one of them (`s_hostAlias` / `s_aliasHostTypes`).
   - `$` + assembly-qualified inner-host type name (entity type substituted with the placeholder `%1`) for any other `WorldEntityHost<TEntity, TInnerHost>`.
   - The host's own assembly-qualified type name (again with `%1` substitution) as a fallback for hosts that aren't `WorldEntityHost<,>` at all.

  Substituting the entity type with `%1` avoids duplicating the (already-serialized) component-derived type name inside the host-type string, and it's reinstated with a plain string replace on load.

- `GenerateHListType(string[] components)` rebuilds the `AssemblyQualifiedName` of the closed `Sia.HList<T1, HList<T2, …, EmptyHList>>` chain from the flat component-type-name list, so `Type.GetType(...)` can resolve the exact `IHList` archetype type.
- `Deserialize` resolves the entity (`IHList`) type, resolves the (possibly generic) host type, then calls the generic `AcquireHost<THost>` via `MethodInfo.MakeGenericMethod(...).Invoke(...)` — reflection is required here because the concrete `THost` isn't known until the type name is parsed at runtime. `AcquireHost<THost>` is get-or-create: reuse via `world.TryGetHost<THost>`, otherwise `Activator.CreateInstance(typeof(THost), world)` + `world.UnsafeAddRawHost(...)`.
- All of this — `Type.GetType`, `Activator.CreateInstance`, `MakeGenericMethod`/`Invoke` — runs at most once per **host** (archetype) per save/load call, never per entity or per component, which is why the reflection cost is acceptable despite the rest of Sia avoiding it.
- Trade-off: because the format persists full assembly-qualified names, renaming or moving a component/host type breaks older saved files; there is no schema-versioning or migration mechanism in this class.

#### `EntityRefField`
```csharp
public record struct EntityRefField(nint Address, EntityId Id);
```
A minimal data holder pairing a raw memory address (`nint`) with an `EntityId`. Based on its shape, it reads as scaffolding for representing an entity-reference *field* living inside unmanaged component memory — the address for fast in-place access, the id for resolving/remapping the reference across a save/load boundary, the same way `MemoryPackComponentSerializer.EntityFormatter` already resolves managed `Entity` fields. However, as of this snapshot it has **no other references anywhere in the codebase** (no serializer, code generator, or component uses it) — it is currently unused/inert rather than part of the active pipeline.

#### `BinaryWorldSerializer<THostHeaderSerializer, TComponentSerializer>`
The composition root, implementing `IWorldSerializer` by statically pinning a header-serializer and a component-serializer strategy (`THostHeaderSerializer : IHostHeaderSerializer`, `TComponentSerializer : IComponentSerializer, new()`), so the whole read/write pipeline is resolved at compile time with no per-component virtual dispatch.

- Nested `EntitySerializationHandler<TBufferWriter>` / `EntityDeserializationHandler` are `unsafe` ref structs implementing `IRefGenericHandler<IHList>`. Paired with `Entity.GetHList(handler)`, they walk an entity's `IHList` chain head/tail-recursively (the same double-dispatch pattern `EntityDescriptor` uses to compute byte offsets), invoking `TComponentSerializer.Serialize`/`Deserialize` once per component field.
- **`Serialize<TBufferWriter>(ref TBufferWriter writer, World world)`**: for each non-empty host in `world.Hosts` (`host.Count == 0` hosts are skipped entirely): write the archetype header via `THostHeaderSerializer`; write `host.Count` as a plain big-endian `int32` (`BinaryPrimitives.WriteInt32BigEndian`, *not* routed through `TComponentSerializer`); write every entity's `Id` through `TComponentSerializer`; then walk every entity's `IHList` to write its components.
- **`Deserialize(ref ReadOnlySequence<byte> buffer, World world)`**: loops reading one host block at a time until `THostHeaderSerializer.Deserialize` returns `null`. For each block: read the big-endian entity count; call `host.Create()` that many times, reading each serialized `EntityId` and recording `entityMap[oldId] = newEntity` for every entity in the block *before* any component data in that block is read; then walk each new entity's `IHList` to deserialize its components (which may resolve `Entity`-valued fields via `entityMap`).
- The non-generic `BinaryWorldSerializer` class is simply `BinaryWorldSerializer<ReflectionHostHeaderSerializer, MemoryPackComponentSerializer>` — the ready-to-use default pipeline.
- The on-wire layout has no self-describing framing beyond the header/count/ids/components ordering above — `Serialize` and `Deserialize` must stay in lockstep field-for-field.

#### `MemoryPackComponentSerializer`
A `struct` implementing `IComponentSerializer` on top of MemoryPack's low-level writer/reader APIs (`MemoryPackWriter<TBufferWriter>`, `MemoryPackReader`).

- **State**: `MemoryPackWriterOptionalState`/`MemoryPackReaderOptionalState` are rented lazily and reused by one serializer instance until `Dispose()`. **Known defect:** the binary serializer copies the default struct serializer into its nested component handler. State rented by that copy is not disposed when the outer serializer is disposed, so the claim that all pooled state is returned is false for the default pipeline.
- **`Serialize<TBufferWriter, TComponent>`** calls MemoryPack and returns `false` on `MemoryPackSerializationException`. A failure may occur after bytes have been written; there is no rollback.
- **`Deserialize<TComponent>`** configures a reader with the current entity map, reads a value, and advances the input only on success. It returns `false` on `MemoryPackSerializationException`; the binary caller ignores this and continues, so the unread failing bytes can be interpreted as later fields.
- **`EntityFormatter : MemoryPackFormatter<Entity>`** (private nested class, registered once via `MemoryPackFormatterProvider.Register(new EntityFormatter())` in the static constructor) is the actual `Entity` ↔ `EntityId` reference-resolution mechanism:
  - Serialize writes `value.Id.Value` (an `int`), or `0` for a `null` entity.
  - Deserialize reads that `int`; `0` maps to `null`; otherwise it looks up `new EntityId(id)` in the `entityMap` pulled from `reader.Options.ServiceProvider`, and yields `null` if the id isn't (yet) present.
  - `DeserializerServiceProvider.GetService(Type)` always returns `null` — the type doesn't implement real dependency injection, it's only used as a typed carrier so `EntityFormatter` can retrieve `.EntityMap` via a direct cast (`(DeserializerServiceProvider)reader.Options.ServiceProvider!`). `ServiceProvider` is repurposed purely as ambient context-passing.

## Usage

```csharp
using System.Buffers;
using Sia.Serialization;
using Sia.Serialization.Binary;

// --- Save a world to a byte array ---
using var world = new World();
// ... create entities/components in `world` ...

var bufferWriter = new ArrayBufferWriter<byte>();
BinaryWorldSerializer.Serialize(ref bufferWriter, world);
byte[] saved = bufferWriter.WrittenSpan.ToArray();

// --- Load it back into a fresh world ---
using var loadedWorld = new World();
var sequence = new ReadOnlySequence<byte>(saved);
BinaryWorldSerializer.Deserialize(ref sequence, loadedWorld);

// --- Generic helper using the static-abstract IWorldSerializer contract ---
// (lets callers swap in a different IHostHeaderSerializer/IComponentSerializer pair
// by changing only the generic argument, with no virtual dispatch involved)
static byte[] SaveWith<TWorldSerializer>(World world)
    where TWorldSerializer : IWorldSerializer
{
    var writer = new ArrayBufferWriter<byte>();
    TWorldSerializer.Serialize(ref writer, world);
    return writer.WrittenSpan.ToArray();
}

byte[] snapshot = SaveWith<BinaryWorldSerializer>(world);
```

## Design Notes

- **Layered composition, no virtual dispatch**: `IWorldSerializer` → `IHostHeaderSerializer` → `IComponentSerializer` are wired together entirely through generic type parameters (`BinaryWorldSerializer<THostHeaderSerializer, TComponentSerializer>`) and static-abstract interface members, so the whole pipeline is resolved at compile time even though it's a cold path — consistent with the rest of Sia's generics-over-virtuals philosophy.
- **Entity identity travels through the component channel**: `EntityId` has no dedicated wire format — `BinaryWorldSerializer` serializes/deserializes it with the exact same `IComponentSerializer.Serialize<TBufferWriter, TComponent>`/`Deserialize<TComponent>` calls used for ordinary components.
- **Forward-reference limitation**: `entityMap` is populated block-by-block — all entities in a host block get their ids registered *before* that block's component data is read, but entities belonging to a *later* host block in the stream are not yet in the map. An `Entity`-valued component field that references an entity serialized later in the file resolves to `null` on load, not the correct entity. Ordering entities/hosts so references only point "backward" (or to earlier/same-block entities) is required for correct round-tripping.
- **Runtime ids are remapped, not restored**: loading calls `host.Create()`, so each entity retains its newly allocated `Id`. The serialized id is used only as a key in the temporary reference map. Never expect a loaded entity's `Id` to equal its saved id.
- **Silent component-level failures and no transaction**: `MemoryPackComponentSerializer.Serialize`/`Deserialize` return `false`, but both binary handlers discard the result. Serialization can leave partial bytes in the destination. Deserialization can leave newly created entities and partially assigned components in the destination; there is no rollback or exception reporting for these failures. Validate with an application-level envelope/checksum and load into a fresh world that can be discarded on failure.
- **Truncation can look like normal completion**: a missing header delimiter makes `ReflectionHostHeaderSerializer.Deserialize` return `null`, the same sentinel used for clean end-of-stream. A missing entity count also breaks the loop without reporting failure. Require complete consumption of the `ReadOnlySequence<byte>` and an external length/version envelope if corruption detection matters.
- **Empty archetypes do not round-trip**: empty hosts are skipped, and a non-empty `EmptyHList` host serializes an empty component-name field. Deserialization splits that field into one empty name and constructs an invalid HList type name. Do not serialize componentless entities with this formatter at this commit.
- **Load appends to the destination**: host acquisition reuses compatible hosts and creates additional entities. Deserializing into a non-empty world does not replace its contents. Load into a new world, then swap ownership only after application-level validation.
- **Creation events precede component loading**: `host.Create()` on a world host dispatches entity/component add/set events for default values before deserialization overwrites component memory silently. Reactors or listeners already installed on the destination can index the defaults and never observe the loaded values. Deserialize into a fresh observer-free world, validate it, then install systems/addons/listeners.
- **Input is trusted**: negative, duplicate, and excessively large entity counts/ids are not validated. Duplicate serialized ids overwrite entries in the temporary map, and a large count can allocate/create unbounded state. Do not deserialize untrusted bytes without an authenticated envelope and explicit size limits.
- **Concurrent mutation is unsupported**: neither save nor load snapshots/locks the world. Stop structural changes and component writes for the duration.
- **`ServiceProvider` as a context bag**: `MemoryPackComponentSerializer` stashes the live `entityMap` in `MemoryPackSerializerOptions.ServiceProvider` and retrieves it via a direct cast in `EntityFormatter`, rather than through `IServiceProvider.GetService` — a deliberate repurposing of that hook as ambient state, not real DI.
- **Reflection is confined and bounded**: all `Type.GetType`/`Activator.CreateInstance`/`MakeGenericMethod` calls live in `ReflectionHostHeaderSerializer` and run once per host (archetype) per save/load call, never per entity or per component — the actual per-entity/per-component hot loop in `BinaryWorldSerializer` only calls the statically-typed `IComponentSerializer` methods.
- **No schema versioning**: `ReflectionHostHeaderSerializer` persists full `AssemblyQualifiedName`s for both component and host types; renaming or moving a type breaks previously saved data, and there is no migration facility anywhere in this module.
- **Entity formatter registration is process-global**: the static constructor registers an `Entity` formatter with MemoryPack's global provider. Applications that also configure an `Entity` formatter must resolve that ownership before touching `MemoryPackComponentSerializer`.
- **Direct serializer reuse has another state leak**: if one `MemoryPackComponentSerializer` instance is asked to deserialize with a different `entityMap`, it rents a replacement reader state without disposing the previous state. The binary pipeline uses one map per call, but custom callers must dispose between maps.
- **Empty hosts are never persisted**: `BinaryWorldSerializer.Serialize` skips any host with `Count == 0`, so an archetype that currently has no live entities (but might have reactive subscribers, for example) isn't recreated on load — only hosts with entities in them round-trip.
- **`EntityRefField` is currently dead code**: it's defined but has zero references elsewhere in the codebase as of this snapshot; treat it as reserved/future scaffolding, not part of the working serialization surface.

## See Also

- [Entities](./Entities.md) — `Entity`, `EntityId`, `IEntityHost`, `EntityDescriptor`: the runtime state this module reads from and reconstructs into.
- [Worlds](./Worlds.md) — `World.Hosts`, `TryGetHost`/`UnsafeAddRawHost`, which `ReflectionHostHeaderSerializer` and `BinaryWorldSerializer` drive directly.
- [Components](./Components.md) — component conventions and generated component commands.
- [Auxiliary](./Auxiliary.md) — `IHList`, per-type layout traversal, and the `IRefGenericHandler` double-dispatch interfaces used by the serializers.
- [Sia.CodeGenerators](../Sia.CodeGenerators/README.md) — source generators that produce the `IHList` component boilerplate this module's reflection-based type reconstruction depends on.
