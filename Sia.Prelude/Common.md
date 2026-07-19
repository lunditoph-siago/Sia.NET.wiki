# Common Reactor Infrastructure

Source: `Reactors/Common/ReactorBase.cs`, `Reactors/Common/Components/Sid.cs`.

## `ReactorBase`

`ReactorBase` implements `IAddon` and stores its owning `World`. Protected `Listen` overloads register:

- an `IEventListener<Entity>` globally;
- a typed `WorldDispatcher.Listener<TEvent>`;
- a void-returning “forever” listener wrapped to return `false`;
- a per-target `IEventListener<Entity>`.

Each helper also records a matching unlisten closure. `OnInitialize` assigns the world; the non-generic `OnUninitialize` invokes and clears those closures.

Derived reactors should call the base lifecycle methods exactly once and should not retain a world after uninitialization.

## `ReactorBase<TTypeUnion>`

The generic base adds entity membership observation:

1. construct a matcher from `TTypeUnion`;
2. obtain the world's cached reactive query;
3. subscribe to matching host additions;
4. subscribe to each host's create/release callbacks;
5. replay entities already present in those hosts;
6. call `OnEntityAdded` / `OnEntityRemoved` in the derived reactor.

This replay means a reactor acquired after entity creation still indexes existing matching entities.

### Cleanup Defect

`ReactorBase<TTypeUnion>.OnUninitialize` calls `base.OnInitialize(world)` instead of `base.OnUninitialize(world)`. Dispatcher listeners recorded by `Listen` remain registered. The method also disposes a cached world query that may be shared by another consumer.

Treat generic reactors as world-lifetime objects at this commit. Do not remove and re-add them expecting a clean subscription state.

## `Sid<TId>`

`Sid<TId>` is the shared identifier component for Mapper and Aggregator:

```csharp
var id = Guid.NewGuid();
var entity = world.Create(HList.From(Sid.From(id)));
```

`TId` must be non-null. Mapper and Aggregator additionally require `IEquatable<TId>`.

The generated `Sid<TId>.SetValue` setter records the old value in `Previous` before assigning the new value. Reactors listen to that command to remove the old mapping/group and add the new one.

Change the id through an explicit world command:

```csharp
world.Execute(entity, new Sid<Guid>.SetValue(newId));
```

`entity.SetSid(newId)` is shorthand using `World.Current`. It is valid only inside a known ambient world scope.

A direct reference write does not send `SetValue` and leaves the reactor index stale.

## Concurrency and Entity Identity

Reactors execute synchronously on the thread that sends the event or performs the structural operation. Their `Dictionary`, `HashSet`, and pool stacks have no synchronization.

Internal sets also use `Entity` as a key. Entity equality/hash includes mutable host and slot state, and entity objects are pooled. Avoid archetype moves while an entity is indexed, and never retain destroyed entity handles.
