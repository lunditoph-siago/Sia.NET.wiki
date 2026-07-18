# Code Generators

`Sia.CodeGenerators` is an analyzer project that removes repetitive component code. Reference it with `OutputItemType="Analyzer"` and `ReferenceOutputAssembly="false"`.

| Attribute | Generates |
|---|---|
| `[Sia]` | A `SetXxx` command/event and a writable component `View` property. |
| `[SiaBundle]` | `IStaticBundle` conversion for a fixed component group. |
| `[SiaEvents]` | An `IEventUnion` from nested event types. |
| `[SiaTemplate]` | A component, constructor, reset command, property commands, and view from a template type. |

## Observable properties

```csharp
public partial record struct Health([Sia] float Value);

var health = new Health.View(entity, world);
health.Value = 80;
```

The view assignment updates storage and sends `Health.SetValue`. A direct `ref` write remains silent.

## Requirements

- Components using `[Sia]` must be writable partial structs or record structs.
- Required containing types must also be `partial`.
- Bundle members need unique component types.
- `[SiaEvents]` needs at least one public concrete nested `IEvent`.
- Keep generated shapes at namespace scope or only one containing type deep.
- Avoid expression-bodied or `init`-only `[Sia]` properties, indexers, duplicate names, and generic nested events at commit `2490804`.

Use non-empty mutable templates. Immutable or empty templates omit a required method in this snapshot.

Never edit `.g.cs` output. If generation fails, inspect the emitted file and fix the annotated source.
