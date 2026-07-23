# `Sia.Reactive`

## Source Files

| Path | Scope |
|---|---|
| `Sia.Prelude/Reactive/Reactive.cs` | Public factories and world extensions |
| `Sia.Prelude/Reactive/ReactiveComponent.cs` | Component delegates/definition |
| `Sia.Prelude/Reactive/ReactiveMount.cs`, `Sia.Prelude/Reactive/ReactiveNode.cs` | Mount and erased node APIs |
| `Sia.Prelude/Reactive/Runtime/*` | Cells, expansion, reconciliation, graph state |
| `Sia.Prelude/Reactive/Specs/*` | Spec and state APIs |
| `Sia.Prelude/Reactive/Terms/*` | Built-in term implementations |
| `Sia.Prelude/Reactive/Scheduling/ScheduleRegistry.cs` | Scheduler bridge |

Reducer-driven reconciliation of ECS outputs, effects, event bindings, contexts,
and scheduled systems.

## Component

```csharp
public readonly record struct CounterProps(int Initial);
public readonly record struct CounterState(int Value);
public readonly record struct Increment(int Amount);

var counter = Reactive.Component<CounterProps, CounterState, Increment>(
    static (in CounterProps props) => new(props.Initial),
    static (in CounterState state, in Increment message) =>
        state with { Value = state.Value + message.Amount },
    static (in CounterProps props, in CounterState state) =>
        Reactive.Entity(HList.From(new CounterValue(state.Value))));

var mount = world.Mount(counter, new CounterProps(1));
mount.Dispatch(new Increment(2));
world.FlushReactive();
```

`[ReactiveComponent]` can generate a cached `Definition`; see
[Generated Reactive Components](../Sia.CodeGenerators/Reactive-Components.md).

Use static callbacks. Captured delegate identity and mutable ambient state are
not valid component inputs.

As a nested node, `Reactive.Component<TProps,TState,TMessage>(component, in
props)` wraps an existing `ReactiveComponent` definition, while the overload
`Reactive.Component<TProps,TState,TMessage>(initial, reduce, render, in
props)` builds the node directly from inline callbacks, caching the
underlying `ReactiveComponent` by delegate reference equality.

## Mount API

`ReactiveMount<TProps,TState,TMessage>` exposes:

| Member | Behavior |
|---|---|
| `IsMounted`, `Props`, `State` | Current root state |
| `Update(props)` | Replace props and mark dirty |
| `Dispatch(message)` | Run reducer; mark dirty when state changes |
| `Invalidate()` | Force expansion |
| `Unmount()` | Remove owned outputs, effects, bindings, and systems |

Initial `Mount` flushes immediately. Later `Dispatch`/`Update` operations are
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
| `On<TEvent,TMessage>` | Target event to reducer message |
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

`Reactive.On` must be inside an entity term and reducer scope. It registers a
target listener after reconciliation and removes it during cleanup.

```csharp
Reactive.Entity(
    HList.From(new Button(label)),
    Reactive.On<Click, Increment>(
        static (in Click _) => new Increment(1)))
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

`Reactive.Provide<TContext,TChildren>(value, children)` establishes a typed
scope around a child node. `Reactive.Use<TContext,TTerm>(render)` renders
`render` with the nearest `TContext` value resolved through
`ExpandContext.Use<TCtx>()`, which walks the enclosing scopes, records an
invalidation dependency, and throws `InvalidOperationException` when no
provider is found.

Custom specs use `ExpandContext.UseState<TState>()` or `UseState(initial)`.
Hook-style state calls must retain count, order, and type across expansions.
State mutation during the same spec's expansion throws.

## Effects

- `Term.Effect(IEffect<TSelf>)`: synchronous `Mount`, `Reconcile`, `Unmount`.
- `Reactive.Effect(dependencies, setup, cleanup)`: cleanup/setup queued at the
  end of the flush; changed dependencies clean the prior resource first.

Queued cleanup still drains after reconciliation failure. Effect callbacks must
not unmount the root currently being reconciled.

`Flush` settles to a fixpoint: if a deferred effect (or a state change it
triggers) produces further dirty cells, rebuild work, or effects, `Flush`
loops and drains those too, within the same call, until a pass produces
nothing new. `Reconciler.MaxFlushPasses` (default `100`) bounds this to fail
fast with a catchable `InvalidOperationException` if effects keep
retriggering each other indefinitely, instead of looping forever.

## Dynamic Systems

`Reactive.System<TSystem>()` requires an enclosing `Reactive.Schedule(label, ...)`.
Each schedule subtree registers an `IScheduleEntry`; system stages follow normal
`Planner` ordering and lifecycle.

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
- Reducer failure leaves the mount usable.
- After reconciliation failure, explicitly update or invalidate the affected
  mount before retrying its expansion.
- Props/state require stable equality and immutable semantics.
- Generated pure callbacks cannot access ambient `Sia.Context<T>`
  ([Auxiliary](../Sia/Auxiliary.md)); pass values through props or
  `Provide`/`Use` instead.
- Reconciliation and flush are single-threaded.
- Cross-thread messages require a serialized queue.
- Unmount roots whose lifetime is shorter than the world.
- Cell expansion and teardown are iterative, not call-stack recursive: a
  newly discovered cell (Component/Lift/ForEach-item mount, or a
  shape-changed remount) is only claimed during its parent's expansion and
  is expanded later by `Flush`'s own loop, and `DestroyCell`/`DestroySlot`
  walk an explicit worklist. Tree depth is therefore independent of
  available stack space. `Reconciler.MaxExpansionDepth` (default `10000`)
  is a plain guard against a runaway/unbounded recursive component, checked
  against each cell's own tree depth at claim time, not a stack-safety
  valve.

See [Systems and Scheduling](../Sia/Systems.md).
