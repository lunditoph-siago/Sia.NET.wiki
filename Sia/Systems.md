# Systems and Scheduling

## Source Files

| Path | Scope |
|---|---|
| `Sia/Systems/Interfaces/ISystem.cs` | System contract |
| `Sia/Systems/SystemBase.cs`, `Sia/Systems/AddonSystemBase.cs` | Base systems |
| `Sia/Systems/SystemChain.cs` | Immutable system composition |
| `Sia/Systems/Planner.cs`, `Sia/Systems/DependencyGraph.cs` | Dependency planning |
| `Sia/Systems/ExecutionPlan.cs`, `Sia/Systems/SystemStage.cs` | Runtime execution/lifecycle |
| `Sia/Systems/SchedulingModel.cs`, `Sia/Systems/Schedule.cs`, `Sia/Systems/Scheduler.cs` | Schedule model and execution |
| `Sia/Systems/FSystem.cs`, `Sia/Systems/ParallelSystemBase.cs` | Functional and parallel systems |
| `Sia/Systems/EventSystemBase.cs` | Event-oriented bases |
| `Sia/Systems/ExtractSystemBase.cs`, `Sia/Systems/SnapshotExtractSystem.cs` | Extraction APIs |
| `Sia/Systems/Interfaces/IScheduleEntry.cs`, `Sia/Systems/Interfaces/IScheduleSource.cs` | Scheduler registration contracts |
| `Sia/Systems/ScheduleRegistration.cs` | Idempotent registration handle |
| `Sia/Systems/Exceptions/*` | System/schedule exception types |

## `ISystem`

```csharp
public interface ISystem
{
    SystemChain? Children { get; }
    IEntityMatcher? Matcher { get; }
    IEventUnion? Trigger { get; }
    IEventUnion? Filter { get; }

    void Initialize(World world);
    void Uninitialize(World world);
    void Execute(WorldContext context, IEntityQuery query);
}
```

`WorldContext` (`World World`, `CancellationToken Cancellation`) replaces the
bare `World` parameter; see [Worlds](Worlds.md#world-context).

Configuration:

| Matcher/events | Execution |
|---|---|
| `null` or `Matchers.None` | No self action; children still run |
| matcher without trigger/filter | Full query each tick |
| matcher with trigger/filter | Reactive collected query |
| `Matchers.Any` | World query |

Children execute after the parent action.

`AddonSystemBase.AddAddon<T>(world)` installs a world addon and records one
type-based remover. `Uninitialize` removes every addon installed through that
helper.

```csharp
public sealed class MovementSystem()
    : SystemBase(Matchers.Of<Position, Velocity>())
{
    public override void Execute(WorldContext context, IEntityQuery query)
        => query.ForSlice(static (
            ref Position position,
            ref Velocity velocity) => {
            position.Value += velocity.Value;
        });
}
```

## `SystemChain`

Immutable operations:

- `Add`, `Concat`;
- `Remove`, `RemoveAll`;
- `Configure`;
- `Plan`, `CreateStage`.

```csharp
var chain = SystemChain.Empty
    .Add<InputSystem>()
    .Add<MovementSystem>()
    .Add<RenderSystem>();

using var stage = chain.CreateStage(world);
stage.Tick();
```

Duplicate ids are allowed; dependencies targeting an id apply to every matching
entry. Assign explicit `SystemId` values to functional systems when delegate ids
can collide.

| Identifier | Construction |
|---|---|
| `SystemId` | `For<TSystem>()`, `ForType(Type)`, `Func(name)`, `ForDelegate(delegate)` |
| `SystemSetLabel` | `new(name)`, `For<TSet>()` |
| `ScheduleLabel` | `new(name)` |

## Dependency Planning

`SystemDescriptor` supports `InSet`, `Before`, `After`, `BeforeSet`, and
`AfterSet`.

`RunsBefore` and `RunsAfter` store `SystemDependencyTarget` values; `Kind`
distinguishes a `SystemId` target from a `SystemSetLabel` target.

```csharp
public sealed class SimulationSet : ISystemSet;

var chain = SystemChain.Empty
    .Add<PhysicsSystem>()
    .Add<IntegrateSystem>()
    .Configure<PhysicsSystem>(d => d.InSet<SimulationSet>())
    .Configure<IntegrateSystem>(d => d.After<PhysicsSystem>());
```

`Planner` performs a stable topological sort. Missing targets create no edge.
Cycles throw `SystemCycleException` with the closed path. `[SiaSystem]` attributes
can supply assembly-generated descriptors.

`SystemDescriptorProvider.GetOrDefault(Type)` resolves assembly providers and
caches provider instances. `SiaSystemDescriptorProviderAttribute` registers a
provider at assembly scope.

## `SystemStage`

Stage construction creates entry resources, composes the combined tick
delegate, then initializes systems in entry order.

Lifecycle guarantees:

- construction/initialization failure unwinds completed work in reverse order;
- normal disposal uninitializes systems and disposes resources in reverse order;
- cleanup continues after failures; later failures are aggregated;
- `Tick` after disposal throws `ObjectDisposedException`;
- stages have no finalizer and require deterministic disposal.

## Reactive Systems

A reactive system has a matcher and at least one trigger type remaining after
filtering.

```csharp
public sealed class HealthChangedSystem() : SystemBase(
    Matchers.Of<Health>(),
    trigger: EventUnion.Of<Health.SetValue>(),
    filter: EventUnion.Of<WorldEvents.Remove<Health>>())
{
    public override void Execute(WorldContext context, IEntityQuery query)
    {
        foreach (var entity in query) {
            Console.WriteLine(entity.Get<Health>().Value);
        }
    }
}
```

Behavior:

- collected entities are deduplicated by `EntityId`;
- triggers add only entities whose current host matches;
- filters remove collected entities;
- `WorldEvents.Add` replays existing matching entities and observes creation;
- triggers raised during the system's own execution are ignored for that pass;
- add-optimization and filter operations are deferred while executing;
- collected state clears in `finally`;
- entity release removes the handle immediately;
- child chains still execute when the collected query is empty.

Invalid trigger/filter configuration throws
`InvalidSystemConfigurationException`. Do not structurally mutate a host while
slicing its reactive query; collect changes and apply them afterward.

## Functional and Parallel Systems

`FSystem.From` and `SystemChain.Add(handler, ...)` support 1–6 component refs,
with optional `Entity`:

```csharp
var chain = SystemChain.Empty.Add(
    static (ref Position position, ref Velocity velocity) =>
        position.Value += velocity.Value);
```

Default execution uses `CurrentThreadRunner`. `WithRunner(ParallelRunner.Default)`
is asynchronous unless followed by `WithBarrier()`.

`WithMatcher` combines the inferred component matcher with another matcher.

`ParallelSystemBase<C1..C6>` schedules slices and waits on a pooled barrier. Its
default matcher includes every component at all arities. Parallel callbacks must
not perform unsynchronized world/dispatcher structural mutation.

## Event Systems

- `EventSystemBase`: buffer selected events for the next `Execute`;
- `SnapshotEventSystemBase<TSnapshot>`: add per-entity snapshots;
- `ComponentEventSystemBase`: component add/set/remove events;
- `TemplateEventSystemBase`: generated template command types.

Register with `RecordEvent<T>()` or `RecordEvents<TUnion>()` during
initialization. Each recorded event replay wraps `HandleEvent` in a try/catch
that forwards to the overridable `HandleException<TEvent>(entity, in event,
exception)`, which defaults to `Console.Error.WriteLine`. Dispatch and stage
ticks must not race.

## Extraction

`ExtractSystemBase` selects `SubWorldContext.Parent` in a sub-world, otherwise
the current world. `null`/`Matchers.Any` uses that world directly; another
matcher creates an owned cached query.

`SnapshotExtractSystem<TExtract>` requires subclasses to implement
`ExtractMatcher` and `Extract(Entity)`. Calling `RunExtract()` — not
`Execute`, which only calls `Render(Data)` — queries `ExtractMatcher`, fills a
reusable unmanaged `TExtract[]`, and updates `Data`; call it before the tick
that should observe fresh values.

`ExtractChannel<T>` is a bounded channel for unmanaged values with `TryWrite`,
`TryRead`, and `Drain`.

## Scheduler

```csharp
var scheduler = world.AcquireAddon<Scheduler>()
    .UseCorePipeline();

scheduler.ConfigureSchedule(
    CoreSchedules.Update,
    schedule => schedule
        .Add<InputSystem>()
        .Add<MovementSystem>());

scheduler.TickSchedule(CoreSchedules.Startup);
scheduler.Tick();
```

Core order:

```text
First -> PreUpdate -> Update -> PostUpdate -> Last
Startup (manual)
```

`Schedule` is immutable and supports `Add`, `Configure`, `Before`, `After`, and
`AsManual`. Definition changes dispose built stages and invalidate the plan.
Cycles throw `ScheduleCycleException`.

`RegisterEntry(label, entry)` runs external entries after the schedule stage.
`entry` implements `IScheduleEntry` (`OnAttached(scheduler, label)`,
`Tick(WorldContext context)`, `OnDetached(scheduler, label)`, the attach/detach
hooks defaulting to no-ops).
`RegisterSource(source)` adds frame/schedule lifecycle callbacks via
`IScheduleSource` (`OnAttached(scheduler)`, `OnBeginTick()`,
`OnBeforeSchedule(label)`, `OnDetached(scheduler)`). Both return an idempotent
`ScheduleRegistration` exposing `IsAttached`. Failed `OnAttached` callbacks roll
back the registration.

Constraints:

- manual schedules run only through `TickSchedule`;
- `Tick()` calls source `OnBeginTick` once and `OnBeforeSchedule` for every
  planned label, including manual labels;
- `TickSchedule(label)` calls `OnBeforeSchedule(label)` but not `OnBeginTick`;
- schedule definitions may change while idle or in `OnBeginTick`;
- do not mutate schedules from `OnBeforeSchedule` or during execution;
- ticks cannot nest or start from lifecycle callbacks;
- scheduler disposal during tick/lifecycle is rejected;
- a duplicate source instance is rejected scheduler-wide; a duplicate entry
  instance is rejected only within the same `ScheduleLabel` and may still be
  registered under a different label.

`Sia.Reactive.Reconciler` registers as a source and adds dynamic entries.

Both `SystemStage.Tick` and `Scheduler.Tick`/`TickSchedule` drain and apply
`World.Commands` once, after everything in that tick has run — see
[Worlds](Worlds.md#command-queue). A `WorldActor` bound to the world can post a
tick instead of the calling thread ticking directly:
`actor.PostTick(stage)` for a raw `SystemStage`, or
`actor.PostTickSchedule(scheduler, label?)` for a `Scheduler`
(omit `label` to call `Tick()` instead of `TickSchedule(label)`). See
[Worlds](Worlds.md#actors).

## Exceptions

| Type | Condition |
|---|---|
| `InvalidSystemConfigurationException` | Invalid trigger/filter configuration |
| `InvalidSystemDependencyException` | Base for dependency graph errors |
| `SystemCycleException` | System dependency cycle; exposes `Cycle` |
| `ScheduleCycleException` | Schedule dependency cycle; exposes `Cycle` |
| `SystemAlreadyRegisteredException`, `SystemException` | Defined but never thrown; the duplicate-registration cases above raise plain `InvalidOperationException` |

See [Runners](Runners.md), [Worlds](Worlds.md), and
[Reactive](../Sia.Prelude/Reactive.md).
