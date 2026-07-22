# Generated System Descriptors

## Source Files

| Path | Scope |
|---|---|
| `Sia.CodeGenerators/SiaSystemGenerator.cs` | Descriptor analysis and provider emission |
| `Sia.CodeGenerators/SiaSystemGenerator.Attributes.cs` | System ordering attributes |

Ordering attributes generate an assembly-level `ISystemDescriptorProvider`.

```csharp
namespace Example;

public sealed class SimulationSet : ISystemSet;

[SiaSystem]
[SiaInSet<SimulationSet>]
[SiaAfter<InputSystem>]
[SiaBefore<RenderSystem>]
public sealed partial class PhysicsSystem : SystemBase
{
}
```

| Attribute | Descriptor operation |
|---|---|
| `[SiaSystem]` | Enable descriptor generation |
| `[SiaInSet<TSet>]` | `InSet(SystemSetLabel.For<TSet>())` |
| `[SiaBefore<TSystem>]` | `Before(SystemId.For<TSystem>())` |
| `[SiaAfter<TSystem>]` | `After(SystemId.For<TSystem>())` |
| `[SiaBeforeSet<TSet>]` | `Before(SystemSetLabel.For<TSet>())` |
| `[SiaAfterSet<TSet>]` | `After(SystemSetLabel.For<TSet>())` |

Generated output contains a provider lookup and an assembly
`SiaSystemDescriptorProvider` attribute. `SystemChain.Add<TSystem>()` resolves the
descriptor; `Planner` applies it.

## Planning Rules

- Missing target systems or sets create no edge.
- Duplicate ids all participate in dependencies targeting that id.
- Cycles throw `SystemCycleException` with the closed cycle path.
- Chain-level `Configure` can add or replace constraints.
- Functional-system ids are configured in the chain, not through attributes.

## Constraints

- `[SiaSystem]` target must be a class implementing `ISystem`; otherwise
  `SIA001` is reported.
- Set types must implement `ISystemSet`.
- Ordering attributes allow multiple instances.

See [Systems and Scheduling](../Sia/Systems.md).
