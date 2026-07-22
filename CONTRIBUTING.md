# Contributing to Sia.NET

## File Format

- UTF-8, LF, final newline, no trailing whitespace.
- Four-space C# indentation; no tabs.
- `using` directives before a file-scoped namespace.
- Group `System`, third-party, and project namespaces with blank lines.
- Prefer one public top-level type per file.
- Split large partial types by concern.

```csharp
using System.Runtime.CompilerServices;

using CommunityToolkit.HighPerformance;

namespace Sia;
```

## Braces and Line Breaks

- Types/methods/constructors/local functions: opening brace on next line.
- Control flow: K&R opening brace.
- `else` follows the closing brace.
- `catch`/`finally` start on the next line.
- Always use braces.
- Block-lambda brace stays after `=>`.
- Use expression bodies only for clear single-line expressions.
- Indent wrapped parameters one level; do not align by columns.

## Naming

| Element | Form |
|---|---|
| Namespace/type/member | `PascalCase` |
| Interface | `IPascalCase` |
| Private/internal field | `_camelCase` |
| Public static/constant | `PascalCase` |
| Parameter/local | `camelCase` |
| Generic role | `TComponent`, `TEvent`, `TRunner` |
| Arity generic | `T1` … `TN` |
| Delegate | `*Handler`, `*Filter`, `*Recorder` |
| Exception | `*Exception` |
| Utility | `*Utils` |
| Generated setter | `SetXxx` |

## Language and Types

- Runtime: C# 14/.NET 10. Generator: `netstandard2.0`.
- Nullable reference types enabled.
- Use `null!` only for proven callback initialization order.
- Use `var` when the type is apparent; spell it when it communicates a contract.
- Prefer collection expressions when the target type is clear.
- Use record structs for immutable value-equality commands/events.
- Apply `readonly` only when all state and behavior are logically immutable.
- Seal classes not designed for inheritance.
- Declare accessibility explicitly.

## Components and Commands

```csharp
public partial record struct Health([Sia] float Value);
```

- Use `[Sia]` only for observable mutation.
- Prefer explicit-world views/commands.
- Direct component writes are allowed only when silent mutation is intended.
- Hand-written commands should be `readonly record struct` values.
- Use `ICommand<T>`/`IPureCommand<T>` when an existing component ref is enough.
- Keep mutation in one command overload and delegate other overloads to it.
- `World.Execute` sends the command once after mutation; it does not synthesize a
  generated property command.

## Abstraction Selection

| Requirement | API |
|---|---|
| Fixed-type callback | Component delegate |
| Callee-selected generic callback | Generic-handler struct |
| Heterogeneous values | `IHList` |
| Type collection | `TypeUnion<T...>` |
| Host predicate | `IEntityMatcher` |
| Ordered systems | `SystemChain` |
| Dependency-ordered frame | `Scheduler` |
| One slice operation | `FSystem` |
| Stateful/lifecycle system | `SystemBase` subclass |
| Reducer-derived ECS tree | `Sia.Reactive` |
| Read-only loop data | `in TData` and static lambda |
| Closed-type cache | Static generic holder |

Use constrained handler structs only when the callback method must itself be
generic. Do not replace fixed-type delegates with handlers.

Hot callbacks must not capture closures:

```csharp
query.ForSlice(deltaTime,
    static (in float dt, ref Position position, ref Velocity velocity) =>
        position.Value += velocity.Value * dt);
```

## Entity and Query Safety

- Check `Contains<T>` before `Get<T>` unless the matcher proves membership.
- Never cache `Entity.Slot` across structural changes.
- Treat destroyed handles as permanently invalid.
- Do not structurally mutate the iterated host/query.
- Defer structural changes until after iteration.
- Debug version guards are diagnostics only.
- Resolve offsets once per host/range.
- Branch on storage kind outside the entity loop.
- `Entity` identity survives migration, not serialization/reload.
- `World.Query(matcher)` may return a shared cached query; define a disposal owner.
- Keep a canonical type order for `TypeUnion` equality/cache keys.
- Avoid `Matchers.Any.With(...)` and multi-type leaf `Not`; see
  [Entities](Sia/Entities.md).

## Concurrency and Runners

- Document whether an API is single-threaded, multi-producer, multi-consumer, or
  externally synchronized.
- Require positive parallelism and direct group task counts.
- Use `RunnerBarrier` for completion or exception observation.
- No-barrier parallel runs are fire-and-forget.
- Do not dispose runners with active producers/work.
- Parallel slices require independent rows or explicit synchronization.
- Thread-static `Context<T>` does not flow to workers.

## Errors and Lifecycle

- Validate public capacity/index/count/type-membership inputs.
- Use `Try*` for expected absence and exceptions for invariant violations.
- Disposal must be idempotent and release owned resources/listeners.
- Dispose in reverse construction order.
- Finalizers release unmanaged resources only; do not invoke user cleanup.
- Restore mutable state in `finally`.
- Use a depth counter or queue for re-entrant dispatch state.
- Continue independent cleanup after a failure and aggregate later errors when
  partial cleanup would leak resources.

## Unsafe and Performance Code

- Restrict `unsafe` code to storage, offsets, serialization, or generator glue.
- Enforce `where T : unmanaged` for native storage where possible; otherwise
  document and validate the precondition.
- Do not retain unpinned managed pointers across allocation points.
- Reserve `AggressiveInlining` for small hot forwarders.
- Pool only with explicit reset, ownership, shutdown, and stale-reference rules.
- Label performance claims as structural or include benchmark configuration.

## Generator Rules

- Annotated and reproduced containing declarations must be `partial`.
- Place generated targets in a named namespace.
- Add a compile fixture for each attribute combination.
- `[Sia]`: writable, non-static member.
- `[SiaBundle]`: public instance members with unique component types.
- `[SiaEvents]`: at least one public concrete non-generic nested `IEvent`.
- `[SiaTemplate]`: use non-empty mutable templates unless supplying missing
  static contracts manually.
- `[SiaSystem]`: class implementing `ISystem`.
- `[ReactiveComponent]`: static partial class; readonly record-struct props/state;
  record message; static nested callbacks.
- Pure reactive functions use props or `Reactive.Provide/Use`, not `Context<T>`.
- Avoid unsupported indexers, duplicate/hidden names, invalid generated names,
  and nesting deeper than one containing type.
- Do not rely on `[Sia(InjectContext = true)]` to assign the current entity.
- Never edit `.g.cs` output.

## Events and Serialization

- Higher-order control events define vocabulary; listeners implement policy.
- `HOEvents.Revert<T>` is not currently sendable as `IEvent`.
- Commands and structural mutations are not transactions.
- Use `EventQueue` for multi-producer handoff; serialize channel/history/dispatcher
  and reactor access.
- Serialize only a quiescent world.
- Load into a new observer-free world, validate complete input and invariants,
  then publish it.
- Wrap `BinaryWorldSerializer` with version, length, size, integrity, and migration
  policy.

## Documentation

- English for committed API documentation and comments.
- State API, behavior, preconditions, ownership, ordering, exceptions, and current
  limitations.
- Omit background explanation and implementation details that do not affect use,
  correctness, extension, or compatibility.
- Prefer explicit-world examples; show the complete ambient context when used.
- Do not claim safety, zero allocation, order independence, or thread safety
  without satisfying the complete claim.

## Tests

- Add a regression before removing a documented defect.
- Cover empty, one, many, missing, duplicate, boundary, malformed, disposed,
  re-entrant, and concurrent cases separately.
- Range tests assert exactly-once visits across multiple hosts.
- Entity pool tests force state reuse and verify stale generations.
- Concurrency tests use multiple producers/consumers and bounded completion.
- Generator tests assert diagnostics and emitted contracts.
- Test Debug and Release when behavior depends on a Debug-only guard.

## Existing Naming/Style Deviations

| Existing code | New code standard |
|---|---|
| Namespace-before-using files | `using` before namespace |
| Private static `_name`/`s_name` mix | `_camelCase` |
| `BufferUtils`/`WorldHostUtils`/`EntityUtility` | `*Utils` |
| Inconsistent parallel callback names | One name across arities |
| Unconstrained native buffer type | Enforce unmanaged requirement |

Behavioral defects belong in the affected module reference, not in this table.
