# `[SiaTemplate]`

## Source Files

| Path | Scope |
|---|---|
| `Sia.CodeGenerators/SiaTemplateGenerator.cs` | Template analysis and emission |
| `Sia.CodeGenerators/SiaTemplateGenerator.Attributes.cs` | Template attributes |

Generates a component record from a `class` or `struct` template (including
`record class`/`record struct`).

```csharp
namespace Example;

[SiaTemplate(nameof(Position))]
public record PositionTemplate(float X, float Y);
```

For a non-empty mutable template, generated `Position` includes:

- positional properties;
- constructor from `PositionTemplate`;
- static `Construct`;
- `Reset(PositionTemplate) : ICommand`;
- property/item commands and `View`;
- `HandleCommandTypes`;
- `IGeneratedByTemplate<Position, PositionTemplate>`.

`HandleCommandTypes` enumerates generated `ICommand<Position>` types. `Reset`
implements plain `ICommand` and is not included.

```csharp
var entity = world.Create(HList.From(
    new Position(new PositionTemplate(1, 2))));

new Position.View(entity, world).X = 10;
world.Execute(entity, new Position.Reset(new PositionTemplate(0, 0)));
```

Use `[SiaIgnore]` to exclude a member. Use `[Sia(...)]` on retained members to
configure setter and immutable-container item commands.

## Constraints

- Public, non-static, non-ignored members are selected.
- Containing declarations reproduced by generated output must be `partial`;
  unlike `[SiaBundle]`/`[SiaEvents]`, the generator does not check this itself,
  so a non-`partial` container surfaces as a plain `CS0260` compiler error.
- Generated identifiers must be valid and unique.
- Prefer namespace-scope templates with simple member shapes.
- Nesting deeper than one containing type, indexers, duplicate/hidden members,
  and punctuated or keyword component names are unsupported.
- `Immutable = true` and zero-property mutable templates omit the required
  `HandleCommandTypes`; supply it manually or avoid those shapes.

See [Properties and Views](Properties-and-Views.md).
