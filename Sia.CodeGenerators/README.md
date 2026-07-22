# Sia.CodeGenerators Reference

Target: `netstandard2.0`. Language: C# 14. Package type: Roslyn analyzer.

```shell
dotnet add package Sia.CodeGenerators
```

## Generated APIs

| Input | Output | Reference |
|---|---|---|
| `[Sia]` | Setter/item commands and component view | [Properties and Views](Properties-and-Views.md) |
| `[SiaBundle]` | `IStaticBundle` implementation | [Bundles](Bundles.md) |
| `[SiaEvents]` | `IEventUnion<TSelf>` implementation | [Event Unions](Event-Unions.md) |
| `[SiaTemplate]` | Component construction, commands, view | [Templates](Templates.md) |
| `[SiaSystem]` | Assembly system descriptor provider | [System Descriptors](System-Descriptors.md) |
| `[ReactiveComponent]` | Cached reactive `Definition` | [Reactive Components](Reactive-Components.md) |
| `Reactive.Group` / `Term.Group` | Typed group arities 1–16 | [Reactive Components](Reactive-Components.md) |

## Diagnostics

| ID | Condition |
|---|---|
| `SIA001` | `[SiaSystem]` target does not implement `ISystem` |
| `SIA100` | Reactive container is not a static partial class |
| `SIA101` | Missing or invalid `InitialState`, `Reduce`, or `Render` |
| `SIA102` | Invalid props/state/message record shape |
| `SIA103` | Nested reactive callback is not static |
| `SIA104` | Pure reactive function accesses `Context<T>` |
| `SIA105` | `Reactive.On` message is incompatible with the reducer |

## Constraints

- Annotated targets and reproduced containing declarations must be `partial`.
- Place generated targets in a named namespace; older generators produce invalid
  hint names for global-namespace declarations.
- Generated identifiers must not collide with declared members.
- Older generators report some invalid shapes as C# compilation errors instead
  of analyzer diagnostics.
- Do not edit `.g.cs` output.
- The generator assembly must not reference the Sia runtime.

For missing output, build the smallest containing project and inspect analyzer,
compiler, and emitted-file diagnostics.

See [CONTRIBUTING](../CONTRIBUTING.md).
