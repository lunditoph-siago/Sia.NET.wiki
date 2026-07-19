# Systems (`Sia/Systems`)

The Systems module is where simulation/game logic actually runs. A `World` owns entities and components, but it is passive — something has to decide, once per frame, which entities to look at and what to do with them. That "something" is an `ISystem`: a unit of logic with an optional `Matcher` (which entities it cares about), an optional `Trigger`/`Filter` (which events make it reactive instead of polling), and an `Execute(World, IEntityQuery)` method that does the work.

Systems are composed, not executed directly. `SystemChain` is an immutable builder that lists system types/factories in order; calling `.CreateStage(world)` compiles a chain into a `SystemStage`, which is the actual runtime object — it instantiates every system, wires up `IEntityQuery`s (plain or reactive) via `World.Query`/`WorldDispatcher`, and exposes a single `Tick()` that walks the whole tree (including nested `Children` chains) and fires each system's `Execute`. Several base classes (`SystemBase`, `ParallelSystemBase<...>`, `EventSystemBase` and friends, `AddonSystemBase`, `ExtractSystemBase`, `FSystem`) sit on top of `ISystem` to cover common shapes of logic — plain iteration, parallel slicing over an `IRunner`, event-log processing, addon ownership, and cross-`SubWorld` extraction — so most consumers never implement `ISystem` from scratch.

This module depends on `Matchers`/`IEntityQuery` (Entities), `IEventUnion`/`WorldEvents` (Events), and `IRunner`/`RunnerBarrier` (Runners) but does not belong to any of them — it is the composition layer that turns those primitives into "things that run every tick."

## Files

| File | Responsibility |
|---|---|
| `Sia/Systems/Interfaces/ISystem.cs` | The system contract: `Matcher`/`Trigger`/`Filter`/`Children` plus `Initialize`/`Uninitialize`/`Execute` |
| `Sia/Systems/SystemBase.cs` | Minimal `ISystem` implementation with settable properties and no-op virtual lifecycle methods; base class for hand-written systems |
| `Sia/Systems/SystemChain.cs` | Immutable (`ImmutableList`-backed) ordered builder of system factories; compiles to a `SystemStage` via `CreateStage` |
| `Sia/Systems/SystemStage.cs` | Runtime scheduler: instantiates systems, builds plain or reactive `IEntityQuery`s per system, and runs them from `Tick()` |
| `Sia/Systems/FSystem.cs` | Functional/lambda system wrappers (`FSystem`, `FSystem<T1..T6>`, `FSystemWithEntity<T1..T6>`, `FSystemWithRunner`, `FSystemWithBarrier`) plus the `SystemChain.Add(handler, ...)` overloads that back them |
| `Sia/Systems/AddonSystemBase.cs` | Base for systems that add one or more `IAddon`s to the `World` and must remove them again on `Uninitialize` |
| `Sia/Systems/EventSystemBase.cs` | Event systems that buffer raw events and dispatch-time/stored snapshots between ticks. |
| `Sia/Systems/ExtractSystemBase.cs` | Base for systems (typically inside a `SubWorld`) that read a query over a *parent* `World` each tick via `SubWorldContext` |
| `Sia/Systems/ParallelSystemBase.cs` | `ParallelSystemBase<C1..C6>` — convenience bases that run `query.ForSlice` over 1–6 ref components on an `IRunner`, waiting on a `RunnerBarrier` |
| `Sia/Systems/Exceptions/SystemException.cs` | Generic exception type for the module (currently unused by any code in this folder) |
| `Sia/Systems/Exceptions/InvalidSystemConfigurationException.cs` | Thrown by `SystemStage` when a system is wired up in a way that cannot be scheduled (e.g. a reactive system with no usable trigger types) |
| `Sia/Systems/Exceptions/InvalidSystemDependencyException.cs` | Reserved exception type for system-dependency errors (currently unused by any code in this folder) |
| `Sia/Systems/Exceptions/SystemAlreadyRegisteredException.cs` | Reserved exception type for duplicate-registration errors (currently unused by any code in this folder) |

## Key Types

#### `ISystem`
The contract every system implements:

- `SystemChain? Children` — a nested chain of sub-systems compiled into its own `SystemStage` and ticked alongside (or instead of) this system.
- `IEntityMatcher? Matcher` — which entities' archetypes this system's query includes. `null` or `Matchers.None` means the system has no query of its own (only useful if it has `Children`).
- `IEventUnion? Trigger` / `IEventUnion? Filter` — if either is non-null, the system becomes *reactive*: it only runs when at least one `Trigger` event type fired on an entity in `Matcher` since the last tick, and `Filter` event types drop an entity out of that tick's collected set.
- `Initialize(World)` / `Uninitialize(World)` — lifecycle hooks called once when the owning `SystemStage` is created/disposed.
- `Execute(World, IEntityQuery)` — the per-tick logic; the `IEntityQuery` passed in is whatever `SystemStage` built for this system (a plain `world.Query(matcher)`, the `World` itself for `Matchers.Any`, or a reactive query).

#### `SystemBase`
The default `ISystem` implementation almost every hand-written system derives from. Takes `matcher`/`trigger`/`filter`/`children` as constructor parameters (all optional, `init`-settable), and provides `virtual` no-op `Initialize`/`Uninitialize`/`Execute` so subclasses override only what they need. A secondary constructor `SystemBase(SystemChain? children)` lets a "grouping" system be declared with only `Children` and no `Matcher` (see the `HealthSystems`/`GameplaySystems` pattern below).

#### `SystemChain`
An immutable, persistent (`record`, backed by `ImmutableList<Entry>`) ordered list of `(Type, Func<ISystem> Creator)` entries. Every mutating method returns a *new* `SystemChain`, leaving the original untouched — chains can be freely shared, extended in different directions, or reused as templates.

- `SystemChain.Empty` — the canonical starting point.
- `.Add<TSystem>()` — adds a parameterless system type (`new TSystem()`).
- `.Add<TSystem>(Func<TSystem> creator)` — adds a system built by a custom factory (e.g. one capturing constructor arguments).
- `.Concat(SystemChain)` — appends another chain's entries.
- `.Remove<TSystem>()` — removes the first entry of that type (no-op if absent).
- `.RemoveAll<TSystem>()` — removes every entry of that type.
- `.CreateStage(World world)` — instantiates every entry's system (calling each `Creator()` in order) and returns a new `SystemStage` bound to `world`.

Because `Entries` holds *factories*, not instances, the same `SystemChain` can be turned into independent `SystemStage`s (and thus independent system instances) for multiple `World`s.

#### `SystemStage`
The compiled, runtime scheduler produced by `SystemChain.CreateStage`. Construction instantiates every system and creates its action, query, reactive subscriptions, and child stage first; only after every entry has been constructed does it call the parent stage's `Initialize` methods in chain order. A child stage is constructed and initialized while its parent entry's action is being created, so child initialization can precede initialization of systems in the parent stage. Do not use initialization order as a dependency mechanism. `Tick()` invokes the combined action array in order.

`CreateSystemAction` decides, per system, what its per-tick action looks like:

- **No matcher / `Matchers.None`, no children** → no action at all (skipped from the tick loop entirely).
- **No matcher / `Matchers.None`, with children** → the action is just the children's own compiled `Tick`.
- **Matcher present, no `Trigger`/`Filter`** → a *plain* system. If `Matcher == Matchers.Any` the query passed to `Execute` is the `World` itself; otherwise it is the shared query returned by `world.Query(matcher)`. The stage does not dispose this cached query.
- **Matcher present, `Trigger` and/or `Filter` set** → a *reactive* system. `SystemStage` computes the effective trigger type set (trigger types minus filter types) and throws `InvalidSystemConfigurationException` if that set is empty. Consequently, a filter without a trigger is invalid. The internal `ReactiveQuery` collects affected entities into per-host `CollectedEntityHost`s. During `Execute`, collection is frozen; events raised then are **discarded for this reactive query**, not deferred. The collection is then cleared. **Known defect:** this sequence has no `try/finally`; an exception from the system leaves the query frozen and uncleared. As an add-only fast path, entities are collected through host-creation callbacks without dispatcher subscriptions; setup also feeds all existing matching entities through that callback, so the first tick includes them.
- If a system has **both** a query action and `Children`, the compiled action runs the system's own action first, then the children's combined action.

`SystemStage` owns reactive subscriptions and child stages. `Dispose()` calls `Uninitialize` on every system in creation order and then disposes its per-entry resource. Always dispose the stage explicitly. **Known defect:** the finalizer calls the same managed user hooks and disposals on the finalizer thread; this is not a safe substitute for deterministic disposal.

Disposal is not exception-resilient: one throwing `Uninitialize`/resource dispose stops cleanup of later entries and leaves `IsDisposed` false. `Tick()` also has no disposed guard. Keep cleanup hooks non-throwing, contain/report their errors internally, and never tick after disposal. Constructor failure after partial child/query setup is likewise not rolled back.

#### `AddonSystemBase`
For systems that need to install a `World` addon (`IAddon`) as part of their setup and guarantee it's torn down when the system is. `AddAddon<TAddon>(World)` calls `world.AddAddon<TAddon>()` and records a matching `world.RemoveAddon<TAddon>()` remover; `Uninitialize` runs all recorded removers. Note `Uninitialize` is `override` but not `sealed` — a further-derived class overriding `Uninitialize` must call `base.Uninitialize(world)` to still get addon cleanup.

#### `EventSystemBase`
A `SystemBase(Matchers.Any, ...)` that buffers raw events between ticks. Call `RecordEvent<TEvent>()` (or `RecordEvents<TEventUnion>()`) during `Initialize`; the listener returns `false` and appends `(entity, cache, index)` to double buffers. `Execute` swaps the buffers, replays every event through `HandleEvent`, routes per-event exceptions to `HandleException`, and clears the processed buffer. The buffers and dictionaries are ordinary unsynchronized collections: dispatch and `Tick` must not race. A buffered `Entity` is a reference to a pooled mutable object, so destroying and reusing it before the next tick can make a recorded event appear to target a later logical entity. Process promptly and include stable identity in the event payload when identity matters.

#### `SnapshotEventSystemBase<TSnapshot>`
Like `EventSystemBase`, but each recorded event is paired with a stored `TSnapshot`. The dispatcher calls the listener after the event has already been sent; `Snapshot` therefore observes dispatch-time current state, not a guaranteed pre-command state. On the first event for an entity, that current snapshot becomes both the stored state and the value delivered to `HandleEvent`. Only later events can deliver the preceding stored snapshot. `RecordRemovalEvent` removes and delivers the last stored value, if one exists. `RecordFor<TComponent>()` wires add, set, and remove world events. The dictionary is keyed by mutable, pooled `Entity` instances, so the identity caveat above also applies.

`Snapshot` runs synchronously inside the event listener and is not protected by `HandleException`; an exception there escapes the originating `Send`/command. Only exceptions from buffered `HandleEvent` calls are routed to `HandleException`.

#### `ComponentEventSystemBase<TComponent, TSnapshot>` / `ComponentEventSystemBase<TComponent>`
Thin specializations of `SnapshotEventSystemBase<TSnapshot>`: `Initialize` calls `RecordFor<TComponent>()`. The single-type form snapshots `entity.Get<TComponent>()` at dispatch time. Do not label that value "before the first change"; the timing rules above still apply.

#### `TemplateEventSystemBase<TComponent, TTemplate, TSnapshot>` / `TemplateEventSystemBase<TComponent, TTemplate>`
For `[SiaTemplate]` components, `Initialize` enumerates `TComponent.HandleCommandTypes` and records generated setter commands. Use this only for those commands; it does not automatically turn arbitrary component replacement into a template command. **Known defect:** at this commit the three-parameter type inherits `ComponentEventSystemBase<TSnapshot>`, not `SnapshotEventSystemBase<TSnapshot>`. Its base initialization therefore also records world add/set/remove events for the *snapshot type*. The two-parameter form inherits that behavior with `TComponent?`. Treat the extra subscriptions as snapshot behavior until the implementation is corrected.

#### `ExtractSystemBase` / `ExtractQuery`
For systems in a `SubWorld` that read a parent-world query. `Initialize` resolves `SubWorldContext.Parent`, obtains either the parent `World` or `parentWorld.Query(extractMatcher)`, and wraps it in a no-op-dispose `ExtractQuery`. `Execute` forwards both local and parent queries to the three-argument abstract overload. **Ownership caveat:** `Uninitialize` disposes a non-world parent query even though `World.Query` caches and shares it by matcher equality. That can invalidate other consumers. Use a matcher/query reserved for the extract system, or change ownership before sharing it.

#### `ParallelSystemBase<C1>` … `ParallelSystemBase<C1..C6>`
Six generic-arity base classes for parallel component iteration. `Runner` is selected by the constructor and exposed as a get-only property. A supplied matcher must include every component dereferenced by the handler. **Known defect:** the six-component overload's default matcher includes only `C1` through `C5`; pass `Matchers.Of<C1, C2, C3, C4, C5, C6>()` explicitly.

```csharp
var barrier = RunnerBarrier.Get();
query.ForSlice<IRunner, C1, C2, ...>(OnExecute /* or HandleSlice for the 1-type overload */, Runner, barrier);
barrier.WaitAndReturn();
```

Subclasses implement `HandleSlice(ref C1 c1)` (one type) or `OnExecute(ref C1 c1, ref C2 c2, ...)` (two through six types). The implementation obtains a pooled barrier, schedules slices, and waits. See [`Runners.md`](./Runners.md) for runner constraints and exception behavior.

#### `FSystem` and the functional-system family
`FSystem` is the base for **lambda-backed systems** — what powers the `chain.Add((ref Health health) => ...)` idiom seen throughout example code, without requiring a hand-written `SystemBase` subclass per behavior. It wraps a `QueryHandler` delegate (`void QueryHandler(IEntityQuery query, IRunner runner, RunnerBarrier? barrier)`) and calls it from `Execute` against `CurrentThreadRunner.Instance` (i.e. sequential, no parallelism) with a `null` barrier by default.

- `FSystem.From<T1..T6>(ComponentHandler<T1..T6> handler, matcher?, trigger?, filter?)` and the `...WithEntity` overloads (`ComponentHandlerWithEntity<T1..T6>`, which also receives the `Entity`) are the factory methods that build a `QueryHandler` closing over `query.ForSlice(handler, runner, barrier)` and construct the generic `FSystem<T1..T6>` / `FSystemWithEntity<T1..T6>` subclasses, defaulting `Matcher` to `Matchers.Of<T1..T6>()`.
- `FSystemSystemChainExtensions` supplies the `SystemChain.Add(handler, matcher?, trigger?, filter?)` overloads (for both `ComponentHandler<...>` and `ComponentHandlerWithEntity<...>` shapes, arities 1–6) that most code actually calls — each just does `chain.Add(() => FSystem.From(handler, matcher, trigger, filter))`. This is the mechanism behind the README's `.Add((ref Health health) => Console.WriteLine(...), trigger: EventUnion.Of<Health.Damage>())` style.
- `FSystem.WithMatcher(IEntityMatcher)` returns a new `FSystem` with `Matcher.And(matcher)` — narrowing (not replacing) the existing matcher.
- `FSystem.WithRunner(IRunner)` returns an `FSystemWithRunner` and supplies no barrier. With `CurrentThreadRunner` this remains synchronous; with `ParallelRunner` it is fire-and-forget. `.WithBarrier()` returns `FSystemWithBarrier`, which obtains and waits on a pooled barrier so the next system does not start before scheduled slices complete.

#### Minor Types: Exceptions
Four `[Serializable]` exception classes, each with the standard `()` / `(string)` / `(string, Exception)` constructor triples, and each inheriting **directly from `System.Exception`** (they do not form a hierarchy with each other despite living in the same folder):

| Type | Thrown by |
|---|---|
| `InvalidSystemConfigurationException` | `SystemStage.CreateSystemAction`, when a reactive system (`Trigger`/`Filter` set) ends up with zero effective trigger event types |
| `SystemException` | Not thrown anywhere in this module currently; a general-purpose base for consumer code |
| `InvalidSystemDependencyException` | Not thrown anywhere in this module currently; reserved for future dependency-ordering validation |
| `SystemAlreadyRegisteredException` | Not thrown anywhere in this module currently; reserved for future duplicate-registration checks |

## Usage

The system definitions below assume the generated `Health` and `Transform` components from the [`Worlds`](./Worlds.md#usage) example are in the project:

```csharp
using System;
using System.Collections.Generic;
using Sia;

// A hand-written system: runs every tick against entities with Health.
public sealed class DeathSystem() : SystemBase(Matchers.Of<Health>())
{
    private readonly List<Entity> _toDestroy = [];

    public override void Execute(World world, IEntityQuery query)
    {
        _toDestroy.Clear();
        query.ForSlice(_toDestroy,
            static (in List<Entity> pending, Entity entity, ref Health health) => {
                if (health.Value <= 0) {
                    pending.Add(entity);
                }
            });

        foreach (var entity in _toDestroy) {
            entity.Destroy();
        }
    }
}

// A reactive system: only runs for entities where Health was just added
// or Transform.SetPosition just fired, since the previous tick.
public sealed class LocationDamageSystem() : SystemBase(
    Matchers.Of<Transform, Health>(),
    EventUnion.Of<WorldEvents.Add<Health>, Transform.SetPosition>())
{
    public override void Execute(World world, IEntityQuery query)
    {
        foreach (var entity in query) {
            var pos = entity.Get<Transform>().Position;
            if (pos.X == 1 && pos.Y == 1) {
                world.Execute(entity, new Health.Damage(10));
            }
        }
    }
}

// Grouping systems with Children, and lambda ("functional") systems via FSystem.
public sealed class HealthSystems() : SystemBase(
    SystemChain.Empty
        .Add<DeathSystem>());

public sealed class MonitorSystems() : SystemBase(
    SystemChain.Empty
        .Add(static (ref Health health) => Console.WriteLine("Damage: HP " + health.Value),
            trigger: EventUnion.Of<Health.Damage>())
        .Add(static (ref Transform transform) => Console.WriteLine("Position: " + transform.Position)));
```

The application owns the world and disposes the stage after its last tick:

```csharp
using Sia;

using var world = new World();
using var stage = SystemChain.Empty
    .Add<HealthSystems>()
    .Add<LocationDamageSystem>()
    .Add<MonitorSystems>()
    .CreateStage(world);

stage.Tick();
```

## Design Notes

- `SystemChain` is a persistent data structure (`ImmutableList<Entry>` inside a `record`): every `.Add`/`.Remove`/`.Concat` returns a new chain and leaves the original alone. This makes chains safe to share as static templates and to reuse across multiple `World`s — `CreateStage` instantiates fresh system objects from the stored factories each time.
- A system only gets an `IEntityQuery` if it has a non-null, non-`Matchers.None` `Matcher`. A `Matcher`-less system with only `Children` exists purely to group/namespace a sub-chain (`SystemStage.Tick` for it is just its children's `Tick`).
- Reactive systems (`Trigger`/`Filter` set) pay for `ReactiveQuery` bookkeeping and usually dispatcher subscriptions per entity. They skip `Execute` when nothing was collected. The add-only/no-filter path avoids dispatcher subscriptions but still uses host lifecycle callbacks.
- **Reactive structural-move limitation:** host `OnEntityCreated`/`OnEntityReleased` events are not raised when an existing entity moves between archetypes. Listener/collected-host bookkeeping can therefore remain associated with the old host, and an entity that starts outside the matcher may not become subscribed merely by adding components. Create the complete component set before reactive observation and avoid later archetype changes on observed entities at this snapshot.
- **Reactive disposal leak:** `CollectedEntityHost` subscribes to `Host.OnEntityReleased` with an anonymous lambda that is never removed by `ReactiveQuery.Dispose`. Disposing a stage removes dispatcher and query subscriptions but can leave this host-held reference behind.
- A reactive query is `Frozen` during its own `Execute`: events raised by that system are ignored by its listeners and are not picked up on the next tick. Keep feedback for a later tick in an explicit queue or channel instead of relying on reactive collection.
- Functional systems and `ParallelSystemBase` use the same `ForSlice` machinery as direct queries. At this snapshot, saved-query iteration across multiple matching hosts has the version-tracking limitation documented in [`Entities.md`](./Entities.md); do not treat concurrent structural changes as supported.
- `EventSystemBase.Execute` always swaps its double buffers, even if nothing was recorded; `SnapshotEventSystemBase<TSnapshot>.Execute` short-circuits with an early `return` when `_eventsBack.Count == 0`. Don't assume the two behave identically when deciding whether to override `Execute` in a further subclass.
- `AddonSystemBase.Uninitialize` and `EventSystemBase`'s listener-unsubscribe logic are both `override`, not `sealed`. A subclass that overrides `Uninitialize` further must call `base.Uninitialize(world)` or it will silently leak addons / dispatcher subscriptions.
- `FSystem`'s default execution path (`CurrentThreadRunner.Instance`, no barrier) is intentionally the cheapest option — sequential, synchronous, no pooled `RunnerBarrier`. Reach for `.WithRunner(...)` / `.WithBarrier()` (or `ParallelSystemBase<...>`) only when a lambda body is actually worth parallelizing; the barrier variants block the calling thread until every slice completes before the next system in the chain runs.
- **Barrier-return limitation:** `ParallelSystemBase` and `FSystemWithBarrier` obtain a barrier and then wait/return it without an outer `try/finally`. A synchronous exception from a custom/current-thread runner or scheduling setup can skip `WaitAndReturn`. Prefer the tested parallel path with non-throwing setup, and fix the ownership pattern before using a synchronous throwing runner.
- Of the four exception types in `Exceptions/`, only `InvalidSystemConfigurationException` is actually thrown anywhere in the current codebase (by `SystemStage` for an ill-formed reactive system). `SystemException`, `InvalidSystemDependencyException`, and `SystemAlreadyRegisteredException` are defined but unused — treat their exact throw sites as not-yet-implemented rather than relying on them.
- None of the four exception types share a base class with each other beyond `System.Exception`, despite sitting in the same `Exceptions/` folder — don't `catch (SystemException)` expecting to also catch the other three.

## See Also

- [`./Entities.md`](./Entities.md) — `IEntityMatcher`, `IEntityQuery`, `ForEach`/`ForSlice`, and the `World.Query` machinery systems iterate over.
- [`./Events.md`](./Events.md) — `IEventUnion`, `EventUnion.Of<...>`, and `WorldEvents.Add`/`Set`/`Remove`, which drive `Trigger`/`Filter` and `EventSystemBase` recording.
- [`./Runners.md`](./Runners.md) — `IRunner`, `RunnerBarrier`, `CurrentThreadRunner`, and `ParallelRunner`, used by `ParallelSystemBase<...>` and the `FSystemWithRunner`/`FSystemWithBarrier` escalation.
- [`./Worlds.md`](./Worlds.md) — `World`, `WorldDispatcher`, `IAddon`, and `SubWorldContext`, which `AddonSystemBase` and `ExtractSystemBase` build on.
- [`./Components.md`](./Components.md) — `IGeneratedByTemplate`/`ICommand<TComponent>`, the generated setter commands `TemplateEventSystemBase` records against.
- [`Sia.CodeGenerators`](../Sia.CodeGenerators/README.md) — the `[SiaTemplate]`/`[Sia]` source generators that produce the commands and `View` types systems commonly call into from `Execute`.
