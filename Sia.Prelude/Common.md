# Common Reactor APIs

## Source Files

| Path | Scope |
|---|---|
| `Sia.Prelude/Reactors/Common/ReactorBase.cs` | Reactor lifecycle and subscriptions |
| `Sia.Prelude/Reactors/Common/Components/Sid.cs` | Observable identifier component |

Namespace: `Sia.Reactors`.

## `ReactorBase`

`ReactorBase : IAddon` stores its owning `World`. Protected `Listen` overloads
support global, typed, void-returning, and target-specific listeners. Registered
unlisten operations run during `OnUninitialize`.

Derived lifecycle overrides must call the base implementation exactly once.

## `ReactorBase<TTypeUnion>`

The generic base:

- creates a matcher from `TTypeUnion`;
- obtains the world's reactive query;
- observes matching host add/remove and entity create/release;
- replays existing entities;
- calls `OnEntityAdded` and `OnEntityRemoved`;
- detaches listeners and disposes its query on uninitialization.

`World.Query` caches equal matchers. Do not share this owned query with another
consumer that disposes it independently.

## `Sid<TId>`

```csharp
var entity = world.Create(HList.From(Sid.From(id)));
world.Execute(entity, new Sid<Guid>.SetValue(newId));
```

`SetValue` copies the old key to `Previous`, assigns `Value`, then dispatches the
command. Direct `ref` mutation leaves reactor indexes stale.

`entity.SetSid(id)` resolves its world from `entity.Host.World`; it throws if
the entity was never attached to a world. Prefer explicit `world.Execute` when
you already hold the world reference.

## Constraints

- Reactor callbacks execute synchronously on the mutating thread.
- Reactor collections are not synchronized.
- `Entity` equality remains stable across archetype migration.
- Stored destroyed entities are invalid and must be removed through lifecycle
  callbacks.
