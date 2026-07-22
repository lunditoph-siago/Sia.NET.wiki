# `[SiaBundle]`

## Source Files

| Path | Scope |
|---|---|
| `Sia.CodeGenerators/SiaBundleGenerator.cs` | Bundle analysis and emission |
| `Sia.CodeGenerators/SiaBundleGenerator.Attributes.cs` | `[SiaBundle]` declaration |

Generates an `IStaticBundle` from public instance fields and properties.

```csharp
namespace Example;

[SiaBundle]
public partial record struct TransformBundle(
    Position Position,
    Rotation Rotation,
    Scale Scale);
```

Generated members:

- `Baked`: nested `HList` containing selected members;
- `ToHList<THandler>`;
- `HandleHListType<THandler>`;
- `StaticHandleHListType<THandler>`.

The example's HList type is:

```csharp
HList<Position, HList<Rotation, HList<Scale, EmptyHList>>>
```

```csharp
var entity = world.Create().AddBundle(new TransformBundle(
    new Position(),
    new Rotation(),
    new Scale()));
```

## Constraints

- Target: partial `struct` or `record struct`.
- Selected component types should be unique; the generator does not check this
  and emits an unchecked `HList` for duplicate types.
- Avoid indexers, hidden members, inherited duplicate names, and nesting deeper
  than one containing type.
- Containing declarations reproduced by generated output must be `partial`.
- Invalid shapes may surface as compiler errors instead of generator diagnostics.
- Use `DynBundle` for runtime-selected shapes. Removing an absent type from
  `DynBundle` currently returns an unusable bundle.

See [Components](../Sia/Components.md).
