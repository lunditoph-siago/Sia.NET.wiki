# Sia.NET Reference

Runtime targets: `net10.0`, `net10.0-browser`. Generator target:
`netstandard2.0` with C# 14.

## Packages

| Package | Scope |
|---|---|
| `Sia` | ECS runtime, events, systems, scheduling, runners, serialization |
| `Sia.CodeGenerators` | `[Sia]`, bundles, templates, event unions, system descriptors, reactive components |
| `Sia.Prelude` | Reactors and `Sia.Reactive` |

```shell
dotnet add package Sia
dotnet add package Sia.CodeGenerators
dotnet add package Sia.Prelude
```

For a project reference to the generator:

```xml
<ProjectReference Include="..\Sia.CodeGenerators\Sia.CodeGenerators.csproj"
                  OutputItemType="Analyzer"
                  ReferenceOutputAssembly="false" />
```

## Minimal Example

```csharp
using Sia;

namespace Example;

public partial record struct Position([Sia] float X, [Sia] float Y);
public readonly record struct Velocity(float X, float Y);

using var world = new World();
var entity = world.Create(HList.From(
    new Position(0, 0),
    new Velocity(2, 1)));

using var stage = SystemChain.Empty
    .Add((ref Position position, ref Velocity velocity) => {
        position.X += velocity.X;
        position.Y += velocity.Y;
    })
    .CreateStage(world);

stage.Tick();
new Position.View(entity, world).X = 10;
entity.Destroy();
```

Direct `ref` writes do not dispatch events. Generated views and `World.Execute`
do. A destroyed `Entity` remains invalid after internal state reuse.

## Reference Index

| Area | Reference |
|---|---|
| Core index | [Sia](Sia/README.md) |
| Auxiliary primitives | [Auxiliary](Sia/Auxiliary.md) |
| Buffers | [Buffers](Sia/Buffers.md) |
| Components | [Components](Sia/Components.md) |
| Entities and queries | [Entities](Sia/Entities.md) |
| Events | [Events](Sia/Events.md) |
| Runners | [Runners](Sia/Runners.md) |
| Serialization | [Serialization](Sia/Serialization.md) |
| Systems and scheduling | [Systems](Sia/Systems.md) |
| Worlds | [Worlds](Sia/Worlds.md) |
| Generators | [Sia.CodeGenerators](Sia.CodeGenerators/README.md) |
| Prelude | [Sia.Prelude](Sia.Prelude/README.md) |
| Contribution rules | [CONTRIBUTING](CONTRIBUTING.md) |
