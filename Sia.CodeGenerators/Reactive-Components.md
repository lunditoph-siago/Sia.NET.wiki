# Generated Reactive Components

## Source Files

| Path | Scope |
|---|---|
| `Sia.CodeGenerators/SiaReactiveGenerator.cs` | Component analysis, diagnostics, and `Definition` |
| `Sia.CodeGenerators/SiaReactiveArityGenerator.cs` | Group arities 1–16 |

`[ReactiveComponent]` validates an extension-based reducer contract and emits a
cached `ReactiveComponent<TProps,TState,TMessage> Definition`.

```csharp
namespace Example;

[ReactiveComponent]
public static partial class Counter
{
    extension(scoped in CounterProps props)
    {
        public CounterState InitialState => new(props.Initial);

        public ReactiveNode Render(scoped in CounterState state)
            => Reactive.Entity(HList.From(new CounterValue(state.Value)));
    }

    extension(scoped in CounterState state)
    {
        public CounterState Reduce(scoped in Add message)
            => state with { Value = state.Value + message.Amount };
    }
}

var mount = world.Mount(Counter.Definition, new CounterProps(0));
```

## Contract

- container: `static partial class`;
- props/state: `readonly record struct`;
- message: record type;
- one public `InitialState` extension property on props;
- one public `Reduce(message)` extension on state returning the same state type;
- one public `Render(state)` extension on props returning `ReactiveNode`.

The extension receiver and the `Reduce`/`Render` parameter must each be marked
`scoped in`; omitting either modifier fails validation (`SIA101`) as if the
member were missing.

Nested reactive callbacks must be static. Generated pure functions must not read
ambient `Context<T>`. `Reactive.On<TEvent,TMessage>` messages must be assignable
to the reducer message type.

## Diagnostics

| ID | Condition |
|---|---|
| `SIA100` | Invalid container |
| `SIA101` | Invalid or missing contract member |
| `SIA102` | Invalid model shape |
| `SIA103` | Non-static nested callback |
| `SIA104` | Ambient context access |
| `SIA105` | Incompatible event message |

`SiaReactiveArityGenerator` emits `Group<T1..T16>`, `Term.Group`, and
`Reactive.Group` into `Sia.Prelude`. `Group` preserves order; use `ForEach` when
keys must preserve child state across reorder.

See [Reactive Composition](../Sia.Prelude/Reactive.md).
