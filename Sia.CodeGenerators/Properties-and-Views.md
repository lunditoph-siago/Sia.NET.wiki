# `[Sia]` Properties and Views

## Source Files

| Path | Scope |
|---|---|
| `Sia.CodeGenerators/SiaPropertyGenerator.cs` | Command/view analysis and emission |
| `Sia.CodeGenerators/SiaPropertyGenerator.Attributes.cs` | `[Sia]` declaration |

Generates observable component mutation commands and a stack-only component view.

## Options

| Option | Default | Output |
|---|---:|---|
| `NoCommands` | `false` | Suppress all commands and the member's `View` property |
| `InjectContext` | `false` | Emit context save/restore wrapper |
| `GenerateSetCommand` | `true` | `SetXxx` and the member's view property; `false` omits both, not just the setter |
| `GenerateAddItemCommand` | `true` | Add/enqueue/push item command |
| `GenerateSetItemCommand` | `true` | Indexed/keyed replacement command |
| `GenerateRemoveItemCommand` | `true` | Removal command |
| `Item` | `null` | Item-command member name |

## Setter and View

```csharp
namespace Example;

public partial record struct Health([Sia] float Value);

var view = new Health.View(entity, world);
view.Value = 75;
```

Generated `Health.SetValue` implements:

```csharp
IReconstructableCommand<Health.SetValue>
IPureCommand<Health>
IPropertyCommand<float>
```

The view setter assigns the field and sends `Health.SetValue`. Direct reference
mutation is silent:

```csharp
entity.Get<Health>().Value = 75; // no event
```

Do not retain a view across archetype migration or entity destruction.

## Immutable Collections

```csharp
public partial record struct Inventory(
    [Sia(Item = "Item")]
    ImmutableList<Item> Items);
```

| Container | Commands |
|---|---|
| `ImmutableDictionary<TKey,TValue>` | add, set, remove by key |
| `ImmutableList<T>` / `ImmutableArray<T>` | add, set by index, remove by value |
| `ImmutableHashSet<T>` | add, remove |
| `ImmutableQueue<T>` | enqueue |
| `ImmutableStack<T>` | push |

Item-view methods call `World.Execute`, so the command is dispatched after
mutation.

## Constraints

- Immediate component and containing types must be partial.
- Supported members: non-static settable property, non-static non-readonly field,
  or primary-constructor parameter on a non-readonly record struct.
- `init` and expression-bodied properties are unsupported.
- Immutable-container detection uses recognized concrete `Immutable*` names.
- Generated names must not collide with existing members.
- `InjectContext = true` does not assign the target entity to
  `Context<Entity>.Current`; establish an explicit context scope when required.

Listeners return `true` to unsubscribe:

```csharp
world.Dispatcher.Listen<Health.SetValue>(
    static (entity, in Health.SetValue command) => false);
```
