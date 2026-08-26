# Common Reactor APIs

## Source Files

| Path | Scope |
|---|---|
| `Sia.Prelude/Reactors/Common/ReactorBase.cs` | Reactor lifecycle and subscriptions |
| `Sia.Prelude/Reactors/Common/QuerySubscription.cs` | Matcher-level host/entity add-remove watch |
| `Sia.Prelude/Reactors/Common/Components/Sid.cs` | Observable identifier component |

Namespace: `Sia.Reactors`.

## `ReactorBase`

`ReactorBase : IAddon` stores its owning `World`. Protected `Listen` overloads
support global, typed, void-returning, and target-specific listeners. Registered
unlisten operations run during `OnUninitialize`.

Derived lifecycle overrides must call the base implementation exactly once.

## `ReactorBase<TTypeUnion>`

The generic base creates a matcher from `TTypeUnion`, obtains the world's
reactive query, and wraps it in a `QuerySubscription` that calls
`OnEntityAdded`/`OnEntityRemoved`. Disposing the subscription on
uninitialization detaches every host/entity listener and disposes the query.

`World.Query` caches equal matchers. Do not share this owned query with another
consumer that disposes it independently.

## `QuerySubscription`

`QuerySubscription(IReactiveEntityQuery query, EntityHandler onAdded,
EntityHandler onRemoved)` is the reusable matcher-level watch: it subscribes to
`query.OnEntityHostAdded`, and for every host (existing or newly added) attaches
`OnEntityCreated`/`OnEntityReleased` and replays already-present entities as
adds. `Dispose()` detaches everything and disposes the query.

`ReactorBase<TTypeUnion>` and `AggregatorBase<TId>` both build one from their
own query instead of hand-rolling the host/entity bookkeeping. `Sia.Reactive`'s
`Hooks.UseQuery<TTypeUnion,TCapture>` ([Reactive](Reactive.md)) builds one too,
so a declarative hooks component gets the exact same matcher-level add/remove
semantics as an imperative `ReactorBase<TTypeUnion>` subclass — both are thin
frontends over one core.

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
