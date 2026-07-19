# `[Sia]` Properties and Views

Source: `SiaPropertyGenerator.cs`, `SiaPropertyGenerator.Attributes.cs`.

`[Sia]` turns one writable component member into an observable property API. It can also generate mutation commands for supported immutable collections.

## Attribute Options

| Option | Default | Effect |
|---|---:|---|
| `NoCommands` | `false` | Suppresses all command generation for the member. |
| `InjectContext` | `false` | Adds context save/restore code; see the limitation below. |
| `GenerateSetCommand` | `true` | Emits `SetXxx` and a writable view property. |
| `GenerateAddItemCommand` | `true` | Emits supported add/enqueue/push item commands. |
| `GenerateSetItemCommand` | `true` | Emits supported indexed/keyed replacement commands. |
| `GenerateRemoveItemCommand` | `true` | Emits supported removal commands. |
| `Item` | `null` | Names immutable-container item commands; item commands require a value. |

## Eligible Members

The immediate component type must be a `partial struct` or `partial record struct`. Every containing type must also be `partial`.

Supported member shapes are:

- a non-static property with an ordinary `set` accessor;
- a non-static, non-readonly field;
- a primary-constructor parameter on a non-readonly record struct.

Use a block property or a primary-constructor property. At this commit, an expression-bodied property can cause a null-access failure in the predicate, and `init` is not recognized as writable.

## Generated Setter Command

Given:

```csharp
public partial record struct Health([Sia] float Value);
```

the generator emits a nested command equivalent in contract to:

```csharp
public readonly record struct SetValue(float Value)
    : IReconstructableCommand<SetValue>,
      IPureCommand<Health>,
      IPropertyCommand<float>;
```

The real output includes:

- `static string PropertyName => "Value"`;
- `ReconstructFromCurrentState(Entity)`;
- `Execute(World, Entity)`;
- `Execute(World, Entity, ref Health)`;
- `Execute(ref Health)`.

The pure overload changes the component reference directly. `World.Execute` is responsible for sending the command after its execution when the world command path is used.

## Generated View

The generator emits a nested `ref partial struct View` that stores:

- the target entity;
- the owning world;
- a reference to the component in host memory.

Use an explicit world outside a known ambient scope:

```csharp
var view = new Health.View(entity, world);
view.Value = 75;
```

The generated setter performs two steps inline:

1. assign `_component.Value = value`;
2. call `_world.Dispatcher.Send(entity, new SetValue(value))`.

It does not call `SetValue.Execute` or route an ordinary property setter through `World.Execute`. A direct component reference write remains silent:

```csharp
ref var health = ref entity.Get<Health>();
health.Value = 75; // No Health.SetValue event.
```

Views are stack-only and refer to the entity's current host storage. Do not retain one across an archetype move or entity destruction.

## Immutable-Container Commands

Set `Item` to generate item-level commands for recognized `System.Collections.Immutable` types:

```csharp
public partial record struct Inventory(
    [Sia(Item = "Item")]
    ImmutableList<Item> Items);
```

| Container | Generated operations |
|---|---|
| `ImmutableDictionary<TKey,TValue>` | `AddItem`, `SetItem`, `RemoveItem` by key. |
| `ImmutableList<T>` / `ImmutableArray<T>` | `AddItem`, indexed `SetItem`, value `RemoveItem`. |
| `ImmutableHashSet<T>` | `AddItem`, `RemoveItem`. |
| `ImmutableQueue<T>` | `EnqueueItem`. |
| `ImmutableStack<T>` | `PushItem`. |

Each item command implements `ICommand<TComponent>`. Its generated view method calls `World.Execute(entity, ref component, command)`, so mutation and event dispatch go through the command path.

The container detector is textual and recognizes the expected `Immutable*` type names. Unsupported immutable abstractions do not receive item commands.

## Event Observation

Generated setter and item commands are also events. A listener can subscribe to one concrete command:

```csharp
world.Dispatcher.Listen<Health.SetValue>(
    static (Entity entity, in Health.SetValue command) => {
        Console.WriteLine($"{entity.Id}: {command.Value}");
        return false;
    });
```

Returning `false` keeps the listener; returning `true` removes it.

## Context-Injection Limitation

`InjectContext = true` saves and restores `Context<Entity>.Current`, but the generated wrapper never assigns the target entity as the current value. The ref overload used by generated container view methods also omits the wrapper. Do not rely on this option to establish entity context; create an explicit `Context<Entity>.With(target, ...)` scope in application orchestration when required.

## Authoring Checklist

- Make the component and containing types `partial`.
- Use ordinary writable, non-static members.
- Pass the world explicitly to the view.
- Decide whether silent direct writes or observable view/command writes are intended.
- Avoid item names that collide with existing or generated members.
- Compile a fixture for every new immutable-container command combination.
