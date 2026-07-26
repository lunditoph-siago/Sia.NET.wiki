# Generated Reactive Components

## Source Files

| Path | Scope |
|---|---|
| `Sia.CodeGenerators/SiaReactiveGenerator.cs` | Component analysis, diagnostics, and `Definition` |
| `Sia.CodeGenerators/SiaReactiveArityGenerator.cs` | Group arities 1–16 |

`[ReactiveComponent]` validates a hooks-based render contract and emits a
cached `ReactiveComponent<TProps> Definition`.

```csharp
namespace Example;

[ReactiveComponent]
public static partial class Counter
{
    public static ReactiveNode Render(in CounterProps props, ref Hooks hooks)
    {
        var count = hooks.UseState(props.Initial);
        return Reactive.Entity(HList.From(new CounterValue(count.Value)));
    }
}

var mount = world.Mount(Counter.Definition, new CounterProps(0));
```

## Contract

- container: `static partial class`;
- props: `readonly record struct`;
- exactly one public static `Render(in props, ref Hooks)` returning `ReactiveNode`.

Nested callbacks passed to `Reactive.*`/`Hooks.*` parameters marked
`[NestedCallback]` must be static. `Render` must not read ambient `Context<T>`;
pass values through props or `Reactive.Provide`/`Use` instead.

## Diagnostics

| ID | Condition |
|---|---|
| `SIA100` | Invalid container |
| `SIA101` | Missing or invalid `Render` |
| `SIA102` | Invalid props shape |
| `SIA103` | Non-static nested callback |
| `SIA104` | `Render` accesses ambient `Context<T>` |

`SiaReactiveArityGenerator` emits `Group<T1..T16>`, `Term.Group`, and
`Reactive.Group` into `Sia.Prelude`. `Group` preserves order; use `ForEach` when
keys must preserve child state across reorder.

See [Reactive Composition](../Sia.Prelude/Reactive.md).
