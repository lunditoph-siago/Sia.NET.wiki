# `[SiaTemplate]` Components

Source: `SiaTemplateGenerator.cs`, `SiaTemplateGenerator.Attributes.cs`.

`[SiaTemplate]` generates a component record from a separate class, struct, or record used as a template. `[SiaIgnore]` excludes individual members.

## Declaration

```csharp
[SiaTemplate(nameof(Position))]
public record PositionTemplate(float X, float Y);
```

The attribute's required string is the generated component name. The template itself does not need to be partial.

The generator collects public, non-static, non-ignored members. Unlike direct `[Sia]` generation, template members receive property commands by default; `[Sia]` on a template member customizes or suppresses those commands.

## Generated Component

For a normal non-empty mutable template, the generated `partial record struct Position` includes:

- positional component properties corresponding to template members;
- `Position(PositionTemplate template)`;
- static `Construct(template, out component)`;
- nested `Reset(PositionTemplate Value) : ICommand`;
- per-property `SetXxx` commands and `View` properties;
- immutable-container item commands where configured;
- `HandleCommandTypes`, enumerating generated `ICommand<Position>` types.

`Reset` reconstructs and replaces the complete component. It implements plain `ICommand`, so it is not included in `HandleCommandTypes`. Property setter and enabled container item commands implement `ICommand<TComponent>` and are included.

## Generic Construction

Generated components implement:

```csharp
IGeneratedByTemplate<TComponent, TTemplate>
```

which extends the static construction contract. Generic systems such as `TemplateEventSystemBase` use `HandleCommandTypes` to subscribe to generated mutation commands without assembly reflection.

## Ignoring and Configuring Members

Exclude a public template member:

```csharp
[SiaTemplate(nameof(Character))]
public record CharacterTemplate(
    string Name,
    int Health,
    [property: SiaIgnore] string EditorNote);
```

Apply `[Sia(...)]` to a retained member to change command flags or enable immutable-container item commands. Members without `[Sia]` still receive ordinary setter generation in a mutable template.

## Immutable Option

`[SiaTemplate("Name", Immutable = true)]` stops generation after the construction surface. At commit `2490804`, this also omits `HandleCommandTypes` even though `IGeneratedByTemplate` requires it. A zero-property mutable template reaches the same missing-member problem.

Unless a hand-written partial supplies the required static method, use a non-empty mutable template.

## Naming and Nesting

Generated file names use the namespace, containing types, and generated component name. Generic constraints from the template are reproduced on the component where supported.

Important boundaries:

- nesting deeper than one containing type is emitted in the wrong order;
- generated identifiers are not comprehensively sanitized;
- duplicate/hidden members and indexers can produce invalid source;
- component-name strings that are keywords or punctuated identifiers are unsafe;
- readonly/immutable member combinations need compile fixtures for the exact shape.

Prefer namespace-scope templates with simple unique public members.

## Complete Usage Pattern

```csharp
[SiaTemplate(nameof(Position))]
public record PositionTemplate(int X, int Y);
```

With generated output available:

```csharp
var entity = world.Create(HList.From(
    new Position(new PositionTemplate(1, 2))));

var view = new Position.View(entity, world);
view.X = 10;

world.Execute(entity, new Position.Reset(
    new PositionTemplate(0, 0)));
```

The view assignment sends `Position.SetX`. The reset call sends `Position.Reset` after replacing the component.
