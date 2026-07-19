# `[SiaBundle]` Bundles

Source: `SiaBundleGenerator.cs`, `SiaBundleGenerator.Attributes.cs`.

`[SiaBundle]` turns a fixed group of component values into an `IStaticBundle`. It is useful when the same component combination is created or added repeatedly.

## Declaration

```csharp
[SiaBundle]
public partial record struct TransformBundle(
    Position Position,
    Rotation Rotation,
    Scale Scale);
```

The target must be a partial `struct` or `record struct`. The generator collects public instance fields and properties, including eligible inherited members, in the order returned by its member traversal.

## Generated Contract

The generated partial implements `IStaticBundle` and adds:

- `Baked`, a nested `HList` value containing every selected member;
- `ToHList<THandler>`, which supplies that value to a generic struct handler;
- `HandleHListType<THandler>`, which supplies only the baked list type;
- `StaticHandleHListType<THandler>`, the static form of type traversal.

For the example above, the baked type is equivalent to:

```csharp
HList<Position, HList<Rotation, HList<Scale, EmptyHList>>>
```

The generator never builds this nested shape recursively: `GenerateHListType`/`GenerateHListValue` write one `HList<Ti, ` (or `new(memberi, `) prefix per component in a flat loop, terminate with `EmptyHList`/`EmptyHList.Default`, and close the entire nest at once with `new string('>', n)` / `new string(')', n)` — the emitted text mirrors the cons-list recursion with no recursive emission code and no intermediate syntax tree.

Application code can add the generated bundle through the entity bundle extensions:

```csharp
var transform = new TransformBundle(
    new Position(),
    new Rotation(),
    new Scale());

var entity = world.Create().AddBundle(transform);
```

## Static Versus Dynamic Bundles

Use `[SiaBundle]` when the component combination is known at compile time and reused. Use `DynBundle` when the combination is selected from runtime data.

`DynBundle` allocates a new wrapper for every successful mutation and has a snapshot defect when removing an absent type. A generated static bundle avoids runtime shape discovery and exposes its list type to generic code.

## Preconditions and Unsupported Shapes

- Every selected member must represent a unique component type. Duplicate component types can fail later during descriptor/archetype construction.
- Avoid indexers; the generator treats members as ordinary readable values and does not emit a dedicated diagnostic.
- Avoid hidden or inherited duplicate names.
- Keep the bundle at namespace scope or one containing type deep.
- Make every containing declaration compatible with the generated partial chain.

The generator currently reports many invalid shapes as downstream compiler failures rather than targeted diagnostics. Add compile-time fixtures for duplicate, inherited, and nested bundle scenarios when extending it.
