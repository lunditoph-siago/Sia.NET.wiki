# `Sia.Reactive`

## Source Files

| Path | Scope |
|---|---|
| `Sia.Prelude/Reactive/Reactive.cs` | Node factories |
| `Sia.Prelude/Reactive/ReactiveComponent.cs` | Component delegate/spec |
| `Sia.Prelude/Reactive/Hooks.cs` | `UseState`/`UseRef`/`UseEffect` hook API |
| `Sia.Prelude/Reactive/HooksExtensions.cs` | `UseQuery` matcher-level add/remove hook |
| `Sia.Prelude/Reactive/ReactiveMount.cs`, `Sia.Prelude/Reactive/ReactiveNode.cs` | Mount, `World.Mount`/`FlushReactive` extensions, and erased node APIs |
| `Sia.Prelude/Reactive/Runtime/*` | Cells, expansion, reconciliation, graph state |
| `Sia.Prelude/Reactive/Specs/*` | Spec and state APIs |
| `Sia.Prelude/Reactive/Terms/*` | Built-in term implementations |
| `Sia.Prelude/Reactive/Scheduling/ScheduleRegistry.cs` | Scheduler bridge |

Hooks-driven reconciliation of ECS outputs, effects, event bindings, contexts,
and scheduled systems.

## Component

```csharp
public readonly record struct CounterProps(int Initial);
public readonly record struct CounterValue(int Value);

public static ReactiveNode Render(in CounterProps props, ref Hooks hooks)
{
    var count = hooks.UseState(props.Initial);
    return Reactive.Entity(HList.From(new CounterValue(count.Value)));
}

var mount = world.Mount(Render, new CounterProps(1));
mount.GetState<int>().Set(2);
world.FlushReactive();
```

`[ReactiveComponent]` can generate a cached `Definition` from a static
`Render` method; see
[Generated Reactive Components](../Sia.CodeGenerators/Reactive-Components.md).

`ReactiveComponent<TProps>` is `delegate ReactiveNode(in TProps props, ref
Hooks hooks)`. `Hooks.UseState`/`UseEffect` must be called unconditionally, in
the same order and with the same type, on every render. Use static nested
callbacks; captured delegate identity and mutable ambient state are not valid
component inputs.

As a nested node, `Reactive.Component<TProps>(render, in props)` wraps a
render delegate as a child term.

## Mount API

`ReactiveMount<TProps>` exposes:

| Member | Behavior |
|---|---|
| `IsMounted`, `Props` | Current root state |
| `Update(props)` | Replace props and mark dirty |
| `Invalidate()` | Force expansion |
| `Unmount()` | Remove owned outputs, effects, bindings, and systems |
| `GetState<T>(index)` | Read/set a hook state cell by declaration order |

Initial `Mount` flushes immediately. Later `Update`/state changes are
reconciled by `FlushReactive()` or scheduler flush points. Using an unmounted
handle throws `ObjectDisposedException`.

## Node Factories

| Factory | Contract |
|---|---|
| `None` | Empty term |
| `Group` | Ordered group, arity 1–16 |
| `Entity` | Owned output entity with fixed HList shape |
| `When` / `Either` | Conditional branch |
| `ForEach` | Keyed child reconciliation |
| `Provide` / `Use<T>` | Typed context |
| `On<TEvent,TCapture>` | Target event to a captured void action |
| `Effect` | Deferred dependency-keyed resource effect |
| `Schedule` / `System<T>` | Dynamic scheduler entry |
| `Component` | Nested functional component |

The lower-level `Term` API exposes typed equivalents for custom specs.

## Low-Level Specs

| API | Contract |
|---|---|
| `ISpec<TSelf,TState,TTree>` | Static initial-state and expansion contract |
| `Spec.Of(props, expand)` | Stateless delegate-backed spec |
| `ITerm<TSelf>` | Static slot count, mount, and reconcile contract |
| `Term.Lift(spec)` | Lift a spec into a term |
| `ExpandContext` | `UseState` and nearest-context lookup during expansion |
| `StateRef<TState>` | Read/set/notify a spec's primary state |
| `State<T>` | Read/set/notify a hook state cell |
| `MountHandle<TSpec>` | Low-level mount props, identity, update, invalidation, and unmount |

`Reconciler.Mount` returns a `MountHandle<TSpec>`. `Flush` drains newly claimed
cells, dirty roots, and deferred effects; `EnqueueDirty` and
`GetSchedules<TLabel>` support custom runtime/scheduler integration.
`GraphContext` is the term-implementation cursor for allocating, advancing,
remounting, and destroying graph slots.

## Output Entities

`Reactive.Entity` creates a normal world entity. Reconciliation requires an
unchanged HList shape and updates changed values through `Entity.Set`. Removing
the term or unmounting destroys the entity.

`Reactive.On` must be inside an entity term. It registers a target listener
after reconciliation and removes it during cleanup.

`TEvent` is any `IEvent`, so `Reactive.On` reaches every event vocabulary in
the ECS uniformly: `WorldEvents.Add<T>`/`Set<T>`/`Remove<T>` (fired by
`Entity.Set`/entity creation), `[Sia]`-generated property commands
(`IPropertyCommand<T> : ICommand : IEvent`, fired by `world.Execute`), and
custom domain events sent by a `ReactorBase` subclass through `World.Send`
(e.g. `Hierarchy<TTag>`'s `Node<TTag>.OnIsEnabledChanged`). This is the same
`IEvent`/`WorldDispatcher` plumbing `ReactorBase.Listen`
([Common](Common.md)) uses — no separate bridging is needed to consume a
`ReactorBase`-driven event from a hooks component, or vice versa.

```csharp
Reactive.Entity(
    HList.From(new Button(label)),
    Reactive.On<Click, State<int>>(
        count,
        static (in Click _, in State<int> count) => count.Update(v => v + 1)))
```

## Keyed Children

```csharp
var rows = Reactive.ForEach(
    static (in Row row) =>
        Reactive.Entity(HList.From(new RowView(row.Text))),
    (items[0].Id, items[0]),
    (items[1].Id, items[1]));
```

Keys must be unique per expansion. Existing keys preserve child state across
reorder; missing keys unmount.

## Context and State

`Reactive.Provide<TContext,TChildren>(value, children)` provides a typed scope.
`Reactive.Use<TContext,TTerm>(render)`, `ExpandContext.Use<T>()` and
`hooks.UseContext<T>()` read the nearest provider and track its changes;
missing providers throw `InvalidOperationException`.

`hooks.UseContextOrDefault<T>(fallback)` returns the fallback (default: `default`)
when no provider exists; otherwise it reads and tracks the nearest provider.
Hooks context types must be structs. Context reads consume no state slots and
are separate from thread-static `Sia.Context<T>`.

Custom specs use `ExpandContext.UseState<TState>()` or `UseState(initial)`.
State hooks must retain count, order, and type across expansions.
State mutation during the same spec's expansion throws.

## Effects

- `Term.Effect(IEffect<TSelf>)`: synchronous `Mount`, `Reconcile`, `Unmount`.
- `Reactive.Effect(dependencies, setup, cleanup)`: cleanup/setup queued at the
  end of the flush; changed dependencies clean the prior resource first.

Queued cleanup drains after reconciliation failure. A failed synchronous
`IEffect<TSelf>.Mount` still attempts `Unmount`; cleanup must be idempotent
and tolerate partial initialization.

`Flush` drains dirty cells, rebuilds and effects within the same call, including
work triggered by effects. If work remains after `Reconciler.MaxFlushPasses`
passes (default `100`), it throws `InvalidOperationException`.

## Reactor Interop

`hooks.World` is the owning world. Use
`hooks.UseQuery<TTypeUnion,TCapture>(capture, onAdded, onRemoved)` to watch
matching entities ([subscription behavior](Common.md#querysubscription)):

```csharp
public readonly record struct EnemyTracker(HashSet<Entity> Alive);

public static ReactiveNode Render(in Unit _, ref Hooks hooks)
{
    var alive = hooks.UseRef(static () => new HashSet<Entity>());
    hooks.UseQuery<TypeUnion<Enemy>, EnemyTracker>(
        new EnemyTracker(alive.Value),
        static (Entity e, in EnemyTracker t) => t.Alive.Add(e),
        static (Entity e, in EnemyTracker t) => t.Alive.Remove(e));
    return Reactive.None;
}
```

The subscription mounts once through `UseEffect`, replays existing entities
and detaches on unmount.
Each render refreshes the capture/callbacks without rescanning the query.

Use `world.AcquireAddon<TReactor>()` to access reactors directly.
Addons are world-scoped singletons, not hook-owned resources.

## Dynamic Systems

`Reactive.System<TSystem>()` requires an enclosing `Reactive.Schedule(label, ...)`.
Each schedule subtree registers an `IScheduleEntry`; system stages follow normal
`Planner` ordering and lifecycle.
Systems initialize during a flushed rebuild, after planning. Failure disposes
new stages and leaves the rebuild queued for retry.

```csharp
public readonly record struct GameplaySchedule;

var node = Reactive.Schedule(
    default(GameplaySchedule),
    Reactive.Group(
        Reactive.System<InputSystem>(),
        Reactive.System<MovementSystem>()));
```

The marker type maps to a `ScheduleLabel` using its assembly-qualified name,
falling back to `FullName` then `Name` when unavailable.
`Reconciler` registers as an `IScheduleSource`; `Scheduler.Tick()` flushes at
frame start and before each schedule.

## Lifecycle and Constraints

- Internal graph hosts do not contribute to `World.Count`; output entities do.
- Unmount runs child cleanup in reverse order.
- Removing `Reconciler` unmounts all roots and unregisters scheduler state.
- Expansion failure leaves the mount usable.
- After reconciliation failure, explicitly update or invalidate the affected
  mount before retrying its expansion.
- Props/state require stable equality and immutable semantics.
- Generated pure callbacks cannot access ambient `Sia.Context<T>`
  ([Auxiliary](../Sia/Auxiliary.md)); pass values through props or
  `Provide`/`Use` instead.
- Reconciliation and flush are single-threaded.
- Cross-thread state changes require a serialized queue.
- Unmount roots whose lifetime is shorter than the world.
- Cell expansion and teardown are iterative, not call-stack recursive: a
  newly discovered cell (Component/Lift/ForEach-item mount, or a
  shape-changed remount) is only claimed during its parent's expansion and
  is expanded later by `Flush`'s own loop, and `DestroyCell`/`DestroySlot`
  walk an explicit worklist. Tree depth is therefore independent of
  available stack space.

See [Systems and Scheduling](../Sia/Systems.md).
