# Contributing to Sia.NET

This guide defines the required style for new code, examples, and documentation based on commit `2490804`. The snapshot predates a repository-local `.editorconfig` and contains inconsistent namespace/using order, static-field names, braces, and helper suffixes. Those inconsistencies are recorded at the end; they are not competing styles to copy.

The rules optimize for four properties: obvious ownership, explicit lifetime/context, allocation-aware functional composition, and mechanically reviewable formatting.

## 1. Required File Format

- UTF-8, LF line endings, final newline, no trailing whitespace.
- Four spaces per C# indentation level; never tabs.
- Put `using` directives before a file-scoped namespace.
- Put `System` namespaces first, then third-party namespaces, then project namespaces, with a blank line between groups.
- Prefer one public top-level type per file. Keep inseparable arity families or a contract plus tiny default implementations together.
- Split large partial types by concern: `World.Host.cs`, `World.Query.cs`, `EntityQueryExtensions.Record.cs`.

Canonical layout:

```csharp
using System.Runtime.CompilerServices;

using CommunityToolkit.HighPerformance;

namespace Sia;

public sealed class Example
{
    // Members.
}
```

The `2490804` source more often places a file-scoped `namespace` before `using` directives. Do not reproduce that pattern in new code; four existing files already use the conventional outside-namespace placement, and the strict standard selects one order.

## 2. Braces and Line Breaking

- Types, methods, constructors, and local functions use an opening brace on the next line.
- Control-flow blocks use K&R braces: `if (...) {`, `for (...) {`, `lock (...) {`.
- `else` stays on the closing-brace line.
- `catch` and `finally` start on the next line.
- Always use braces, including one-line control-flow bodies.
- Block lambdas keep the opening brace on the same line as `=>`.
- Expression-bodied members are allowed only when the complete expression fits clearly on one line.
- Break long parameter lists one parameter group per line; align continuation indentation by one level, not by visual columns.

```csharp
public void Execute(World world, IEntityQuery query)
{
    if (query.Count == 0) {
        return;
    } else {
        Run(query);
    }
}

public void Dispose()
{
    try {
        Release();
    }
    catch (Exception exception) {
        Log(exception);
    }
    finally {
        _disposed = true;
    }
}
```

## 3. Naming

| Element | Rule | Example |
|---|---|---|
| Namespace, type, public/internal member | `PascalCase` | `EntityDescriptor`, `GetOffset` |
| Interface | `I` + `PascalCase` | `IEntityHost` |
| Private/internal field, including static | `_camelCase` | `_eventCaches`, `_index` |
| Public static/constant field | `PascalCase` | `Empty`, `Default` |
| Parameter/local | `camelCase` | `entityMap`, `requiredCapacity` |
| Generic role | descriptive `T...` | `TComponent`, `TEvent`, `TRunner` |
| Arity-family generic | `T1` through `TN` | `TypeUnion<T1, T2>` |
| Delegate | noun + `Handler`, `Filter`, or `Recorder` | `ComponentHandler` |
| Exception | problem + `Exception` | `ComponentNotFoundException` |
| Utility type | noun + `Utils` | `BufferUtils` |
| Generated property command | `Set` + member name | `SetValue` |
| Generated container command | operation + item name | `AddTag`, `RemoveTag` |

Do not abbreviate an established domain term inconsistently. `Sid<TId>` is an existing public name; a new general identifier API should spell out its intended meaning in documentation.

## 4. Language and Type Design

- Target C# 14 and .NET 10 for runtime projects; keep the generator compatible with `netstandard2.0`.
- Enable nullable reference types. Do not use `null!` to hide an unproven lifecycle; confine it to framework callbacks where initialization order is externally guaranteed and documented.
- Use `var` for locals when the type is apparent or unimportant. Spell the type when it communicates a contract or prevents overload ambiguity.
- Prefer collection expressions (`[]`, `[.. values]`) where the target type is clear.
- Prefer primary constructors for small state carriers, but use a normal constructor when validation, ordering, or ownership needs explanation.
- Use `record struct` for immutable command/event values with meaningful value equality.
- Use `readonly struct`/`readonly record struct` only when every field and operation is logically immutable.
- Seal concrete classes not designed for inheritance. Keep extension points (`SystemBase`, host bases) unsealed.
- Require explicit accessibility on declarations.
- Default interface implementations are acceptable for genuinely optional hooks, as in `IAddon`.

## 5. Components, Commands, and Views

### Component authoring

Components are value types. The standard generated-property shape is:

```csharp
public partial record struct Health([Sia] float Value);
```

Use `[Sia]` only when an observable setter command is part of the public behavior. Leave derived caches and reactor-owned bookkeeping unannotated.

### Observable mutation

Use an explicit world by default:

```csharp
new Health.View(entity, world).Value = 90;
world.Execute(entity, new Damage(10));
```

Use `entity.Execute(...)` or `new Health.View(entity)` only inside a visible `Context<World>.With(...)` scope or another entry point that establishes `Context<World>.Current`. Ambient context is thread-static and does not flow automatically to tasks or runner workers.

Direct component writes are allowed for deliberately silent/internal mutation:

```csharp
ref var health = ref entity.Get<Health>();
health.Value = 90; // No Health.SetValue event.
```

The comment is mandatory when bypassing an event is non-obvious.

### Hand-written commands

- Use `readonly record struct`.
- Choose `ICommand<TComponent>`/`IPureCommand<TComponent>` when the operation can work on an existing component reference.
- Keep mutation in one implementation and delegate overloads to it.
- Document whether the command body emits nested generated events.

```csharp
public readonly record struct Damage(float Amount) : ICommand<Health>
{
    public void Execute(World world, Entity target)
        => Execute(world, target, ref target.Get<Health>());

    public void Execute(World world, Entity target, ref Health health)
        => health.Value -= Amount;
}
```

Calling `world.Execute(entity, ref health, command)` dispatches `Damage` once after the mutation. It does not automatically dispatch `Health.SetValue` unless the command uses the generated view.

## 6. Functional and Higher-Order Patterns

### Choose the smallest correct abstraction

| Need | Pattern |
|---|---|
| Fixed-type callback | A named Sia delegate such as `ComponentHandler<C1, C2>` |
| Callback generic over a type selected by the callee | A small struct implementing the appropriate generic-handler interface |
| Compile-time heterogeneous values | `IHList`/`HList<,>` |
| Small compile-time type set | `TypeUnion<T1,...,TN>`; read the equality limitation in [`Sia/Auxiliary.md`](Sia/Auxiliary.md) |
| Host predicate composition | `IEntityMatcher` plus `And`, `Or`, `Not`, `With`, `Without` |
| Reusable ordered system composition | Immutable `SystemChain` |
| Small per-entity system | `FSystem`/`SystemChain.Add(ComponentHandler<...>)` |
| Stateful lifecycle or non-iteration logic | A named `SystemBase` subclass |
| Captured read-only loop data | `in TData` plus a `static` lambda |
| Per-closed-type cache | A static generic holder |

### Generic handlers

C# cannot express a delegate whose invocation itself remains generic over a type chosen inside the callee. Use the existing handler interfaces for that case:

```csharp
private readonly struct TypePrinter : IGenericTypeHandler
{
    public void Handle<T>()
        => Console.WriteLine(typeof(T));
}
```

Pass handler structs through constrained generic parameters by `in` or `ref`. This avoids boxing at the intended call sites and gives the JIT an opportunity to specialize; do not claim devirtualization or inlining without measurement.

Do not replace an ordinary fixed-type lambda with a generic handler merely for style. The handler pattern exists to express a generic method callback, not to make every callback a struct.

### Functional systems

Use the lambda-backed form when the whole system is one component-slice operation:

```csharp
var movement = SystemChain.Empty.Add(
    static (ref Position position, ref Velocity velocity) =>
        position.Value += velocity.Value);
```

Use a class when any of these apply:

- constructor or mutable system state;
- lifecycle hooks;
- several ordered passes;
- deferred structural changes;
- error policy or metrics;
- cross-world extraction;
- logic that does not reduce to one query slice.

### Matcher composition

`With` and `Without` take an `ITypeUnion`, not generic type arguments:

```csharp
var matcher = Matchers.Of<Position, Velocity>()
    .Without(new TypeUnion(typeof(Disabled), typeof(Paused)));
```

Keep a canonical type order because `TypeUnion` equality is not reliably order-independent at this commit.

Avoid the snapshot's incorrect algebraic folds:

```csharp
// Do not use Not(Matchers.Of<A, B>()): it currently means "has neither."
var missingEither = Matchers.Exclude<A>().Or(Matchers.Exclude<B>());

// Do not use Matchers.Any.With(...): it currently drops the requirement.
var requiresBoth = Matchers.Of<A, B>();
```

### Static lambdas and explicit state

Hot iteration code must not capture a closure:

```csharp
query.ForSlice(deltaTime,
    static (in float dt, ref Position position, ref Velocity velocity) =>
        position.Value += velocity.Value * dt);
```

If state is mutable, pass a dedicated reference object intentionally and document synchronization. `in` makes the reference/struct parameter read-only; it does not make the referenced object immutable.

## 7. Entity and Query Safety

- Call `Contains<T>()` before `Get<T>()` when membership is not implied by the matcher.
- Never cache `Entity.Slot` across create, destroy, add, or remove operations.
- Do not retain an `Entity` after `Destroy`; pooled objects can be reused.
- Prefer creating the complete initial `HList`; for later additions use `AddMany`/bundles rather than the defective single-component `Add` path at this snapshot.
- Do not structurally mutate the host/query being iterated. Collect intended changes and apply them after iteration.
- Do not move entities between archetypes while reactive systems are observing them; host move notifications do not update reactive per-host bookkeeping correctly.
- Debug-only version guards are diagnostics, not a Release safety mechanism.
- Resolve all component offsets once per host/range, then iterate.
- Branch on sequential versus non-sequential storage outside the entity loop.
- Treat an `Entity` hash code as unstable across host/slot changes; prefer `EntityId` only for a single live lifetime, or an application-owned ID for persistence.
- `World.Query(matcher)` returns a cached shared instance. Do not use an arbitrary returned query as a private `using` scope; designate ownership before disposing it.

Deferred structural change pattern:

```csharp
var toDestroy = new List<Entity>();

query.ForSlice(toDestroy,
    static (in List<Entity> pending, Entity entity, ref Health health) => {
        if (health.Value <= 0) {
            pending.Add(entity);
        }
    });

foreach (var entity in toDestroy) {
    entity.Destroy();
}
```

Do not use this exact list from parallel iteration without synchronization or per-worker buffers.

## 8. Concurrency and Runners

- State explicitly whether an API is single-threaded, multi-producer, multi-consumer, or externally synchronized.
- Ordinary `List<T>`, `Dictionary<TKey,TValue>`, `HashSet<T>`, and mutable entities are not made thread-safe by an atomic swap flag.
- Require positive `DegreeOfParallelism` and positive direct group `taskCount`.
- Use `RunnerBarrier` whenever the caller depends on completion or exceptions.
- Treat no-barrier `ParallelRunner.Run` as fire-and-forget; the next system/action may start first.
- Never dispose a runner while producers can still enqueue work.
- Keep each parallel slice independent, or synchronize shared writes explicitly.
- Do not assume thread-static `Context<T>` is present on runner workers.

## 9. Error Handling, Disposal, and Re-entrancy

- Validate public arguments at the boundary, including capacity, index, count, and required type membership.
- Use a module-specific exception only when a real hierarchy exists. At `2490804`, the system exception classes all derive directly from `System.Exception`; `SystemException` is not their base.
- Use `Try...` for expected absence and exceptions for invariant violations.
- Do not catch all exceptions merely to turn unsafe memory access into optional access in new APIs; test the precondition first.
- Disposal must be idempotent, release owned resources, unsubscribe handlers, and leave the object observably unusable or harmless.
- Dispose in reverse ownership/construction order unless a documented dependency requires otherwise.
- Do not run arbitrary user cleanup from a finalizer. Finalizers should release only unmanaged resources through a safe handle or equivalent.
- At this snapshot, explicitly remove known addon types and dispose their external resources; `World.ClearAddons`/`World.Dispose` can leave addons behind.
- Protect state restoration with `try/finally`:

```csharp
reactiveQuery.Frozen = true;
try {
    system.Execute(world, reactiveQuery);
}
finally {
    reactiveQuery.ClearCollected();
    reactiveQuery.Frozen = false;
}
```

- Model dispatcher re-entrancy with a depth counter or explicit queue, not a single Boolean that nested calls can reset.

## 10. Unsafe and Performance-Sensitive Code

- Confine `unsafe` code to storage, offset, serialization, or generator plumbing with a documented invariant.
- Add `where T : unmanaged` when native memory truly requires it. If compatibility prevents the constraint, validate and document the precondition.
- Never hold a raw pointer to a managed reference across an operation that may allocate unless the storage is correctly pinned/tracked.
- `AggressiveInlining` is reserved for small hot forwarders; it is a hint, not a guarantee.
- `in` is not automatically faster for every struct. Use it for semantic read-only intent or measured copy reduction.
- Pool only after measuring meaningful allocation churn, and define reset, ownership, shutdown, and stale-reference behavior first.
- Prefer immutable/frozen collections for read-mostly finalized data, but do not describe construction as allocation-free.
- Performance claims in documentation must say whether they are structural (for example, “no closure object is generated by a static lambda”) or measured (include benchmark configuration).

## 11. Source Generator Boundary

- Every annotated type and every containing type emitted as `partial` must be declared `partial` by the user.
- Compile a minimal fixture for each new attribute combination.
- `[Sia]` members must be writable and non-static.
- `[SiaBundle]` members must be public instance fields/properties and must not repeat a component type.
- `[SiaEvents]` needs at least one public, non-abstract nested `IEvent` at this snapshot.
- `[SiaTemplate]` should be non-empty and mutable (`Immutable = false`) at this snapshot.
- Avoid indexers, duplicate hidden/inherited names, invalid component-name strings, and nesting deeper than one containing type until diagnostics/tests exist.
- Do not rely on `InjectContext = true`; establish `Context<Entity>` explicitly.
- Generated files may use block namespaces and fully qualified names. Hand-written code still follows this guide.
- Never edit emitted `.g.cs` output. Change the annotated source or generator and add a generator fixture.

## 12. Events and Persistence Boundaries

- Treat `Cancel`, `Pause`, `Resume`, and `Revert` as vocabulary. Write and test the listener/system that gives each control event semantics.
- The built-in `HOEvents.Revert<T>` is not sendable at this snapshot because its implemented interface does not derive from `IEvent`; use an explicit application event implementing both interfaces.
- Commands and world structural mutations are not transactions. Validate first; if dispatch fails after mutation, reconcile or fail the containing operation explicitly.
- Use `EventQueue` for multi-producer hand-off to one consumer. Keep `EventChannel`, histories, dispatch, and reactors externally serialized.
- Serialize only while the world is quiescent. Load into a fresh world with no reactors/listeners, validate full input consumption and graph invariants, then publish the world.
- Put a version, length, size limits, integrity/authenticity check, and migration policy around `BinaryWorldSerializer`; its inner format is not an untrusted durable protocol.

## 13. Documentation and Example Style

- English only for committed API documentation and code comments, unless a localization tree is introduced.
- Lead with behavior and preconditions; explain internals only when they affect correctness or extension work.
- Every code block must declare or clearly name omitted prerequisites.
- Prefer explicit-world examples. If ambient context is intentional, show the scope.
- Mark silent mutation, thread ownership, disposal ownership, ordering, and exception behavior.
- State important preconditions and current limitations next to the API or example they affect.
- Do not use “safe,” “zero-allocation,” “order-independent,” or “thread-safe” without satisfying the whole claim.

## 14. Test Standard

- Add a regression test before removing a known-defect warning.
- Test empty, one, many, missing, duplicate, boundary, malformed, disposed, re-entrant, and concurrent cases separately.
- Range tests must assert every element is visited exactly once across several hosts.
- Pool tests must force reuse and exercise stale handles.
- Concurrency tests need multiple producers/consumers and bounded completion.
- Generator tests must assert compilation diagnostics and relevant emitted members, not only runtime use of one happy-path fixture.
- Run both Debug and Release when correctness currently depends on a `[Conditional("DEBUG")]` guard.

## 15. Snapshot Deviations to Standardize

| Deviation in `2490804` | Standard for new code |
|---|---|
| Most files put file-scoped `namespace` before `using`; four put `using` first. | `using` first, file-scoped namespace second. |
| Private static fields use both `_name` and `s_name`. | `_camelCase` for private/internal fields. |
| `BufferUtils`/`WorldHostUtils` versus `EntityUtility`. | `Utils`. |
| Several exception classes are siblings despite a `SystemException` type. | Create and actually use a module base, or keep independent types and do not imply a hierarchy. |
| `ParallelSystemBase` method names differ by arity (`HandleSlice` versus `OnExecute`). | Choose one callback name for the full family. |
| `UnmanagedArrayBuffer<T>` lacks an `unmanaged` constraint. | Enforce the native-memory requirement. |
| Context-dependent examples omit the scope because `ExampleRunner` sets it globally. | Show explicit `World` or the complete context scope. |
| Generated and hand-written namespace/brace styles differ. | Generated style is generator-owned; hand-written style follows this guide. |

Behavioral limitations belong in the affected module reference and must not be normalized as style.
