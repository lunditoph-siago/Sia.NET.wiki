# `Mapper<TId>`

## Source Files

| Path | Scope |
|---|---|
| `Sia.Prelude/Reactors/Mapper/Mapper.cs` | `Sid<TId>` to entity index |

`Mapper<TId> : ReactorBase<TypeUnion<Sid<TId>>>, IReadOnlyDictionary<TId, Entity>`
maintains one current entity per `Sid<TId>.Value`. `TId` must implement
`IEquatable<TId>` and be non-nullable.

```csharp
var mapper = world.AcquireAddon<Mapper<Guid>>();
var id = Guid.NewGuid();
var entity = world.Create(HList.From(Sid.From(id)));

if (mapper.TryGetValue(id, out var resolved)) {
    Console.WriteLine(entity == resolved);
}

world.Execute(entity, new Sid<Guid>.SetValue(Guid.NewGuid()));
```

## Behavior

- Initialization indexes existing matching entities.
- Create/release callbacks maintain later membership.
- `Sid<TId>.SetValue` removes `Previous` and inserts `Value`.
- Duplicate keys use last-added/last-rekeyed wins semantics.
- Removal deletes a key only when its current value is the released entity.

## Constraints

- Key uniqueness is not enforced.
- Direct `Sid<TId>` reference mutation does not update the mapper.
- Updates must be externally serialized.
- Addon removal detaches listeners and disposes the owned query.
- Validate `Entity.IsValid` when retaining resolved handles.
