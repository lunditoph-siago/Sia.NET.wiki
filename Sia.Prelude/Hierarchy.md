# `Hierarchy<TTag>`

Source: `Reactors/Hierarchy/Hierarchy.cs`, `Reactors/Hierarchy/Node.cs`.

`Hierarchy<TTag>` maintains roots, parent/child sets, and inherited enabled state for entities carrying `Node<TTag>`. The tag is a type-level discriminator, so one entity can participate in several independent hierarchies.

## `Node<TTag>`

The component contains:

- generated observable `Parent` and `IsSelfEnabled` properties;
- `Children`, exposed as `IReadOnlySet<Entity>`;
- `IsEnabled`, the effective value after parent inheritance;
- `OnIsEnabledChanged`, `ChildAdded`, and `ChildRemoved` events.

Internal fields store the previous parent, effective enabled state, and a pooled mutable child set.

## Setup

```csharp
public sealed class SceneTree
{
}
```

```csharp
using var world = new World();
var hierarchy = world.AcquireAddon<Hierarchy<SceneTree>>();

var root = world.Create(HList.From(new Node<SceneTree>()));
var child = world.Create(HList.From(new Node<SceneTree>()));

world.Execute(child, new Node<SceneTree>.SetParent(root));
```

The hierarchy adds parentless nodes to `Root`. Setting `Parent` removes the entity from its previous root/parent, adds it to the new parent's child set, and sends child membership events.

## Enabled-State Propagation

Effective state is:

```text
node.IsEnabled = node.IsSelfEnabled && parent.IsEnabled
```

Changing `IsSelfEnabled` or `Parent` recalculates the node and recursively recalculates descendants. `OnIsEnabledChanged` is sent only when the effective value changes.

```csharp
world.Execute(root,
    new Node<SceneTree>.SetIsSelfEnabled(false));
```

## Required Application Validation

The reactor does not validate:

- self-parenting;
- parenting to a descendant;
- a dead or pooled parent handle;
- a parent from another world;
- a parent missing `Node<TTag>`.

Invalid graphs can cause missing-component failures or unbounded recursion. Validate every `SetParent` command before execution.

## Destruction

The built-in removal path enumerates the live child set while `child.Destroy()` removes children from that same set. Destroying a non-leaf node can therefore throw `InvalidOperationException`.

Copy children and destroy leaves first:

```csharp
private static void DestroySubtree<TTag>(Entity entity)
{
    var children = entity.Get<Node<TTag>>().Children.ToArray();
    foreach (var child in children) {
        DestroySubtree<TTag>(child);
    }
    entity.Destroy();
}
```

## Lifetime and Concurrency

- Treat the hierarchy as a world-lifetime addon.
- Send generated parent/enabled commands; direct writes bypass reactor listeners.
- Keep hierarchy mutation on one serialized world thread.
- Avoid unrelated archetype moves while nodes are held in root/child hash sets.
- Do not retain child/root handles after their entities are destroyed.
