# `Hierarchy<TTag>`

## Source Files

| Path | Scope |
|---|---|
| `Sia.Prelude/Reactors/Hierarchy/Hierarchy.cs` | Hierarchy reactor |
| `Sia.Prelude/Reactors/Hierarchy/Node.cs` | Node component and events |

Maintains parent/child sets and inherited enabled state for `Node<TTag>`
entities. `Hierarchy<TTag>.Root` exposes the current `IReadOnlySet<Entity>` of
parentless nodes.

`Node<TTag>` exposes `Parent`, `Children`, `IsSelfEnabled`, `IsEnabled`,
`OnIsEnabledChanged`, `ChildAdded`, and `ChildRemoved`, plus a
`Node(Entity? parent)` constructor for creating an entity already linked to a
parent.

```csharp
public sealed class SceneTree;

var hierarchy = world.AcquireAddon<Hierarchy<SceneTree>>();
var root = world.Create(HList.From(new Node<SceneTree>()));
var child = world.Create(HList.From(new Node<SceneTree>()));

world.Execute(child, new Node<SceneTree>.SetParent(root));
world.Execute(root, new Node<SceneTree>.SetIsSelfEnabled(false));
```

Effective state:

```text
IsEnabled = IsSelfEnabled && Parent.IsEnabled
```

Changes propagate recursively. `OnIsEnabledChanged` is sent only when the
effective value changes.

## Required Validation

Validate before `SetParent`:

- parent is valid and belongs to the same world;
- parent contains `Node<TTag>`;
- parent is not the node itself or a descendant.

The reactor does not enforce these invariants.

A node created with `Parent` already set is linked to that parent, but its
inherited enabled state is not recomputed during creation. Issue `SetParent` or
`SetIsSelfEnabled` after creation when the parent may be disabled.

## Destruction Constraint

Destroying a non-leaf can modify the child set during enumeration. Destroy a
snapshot from leaves upward:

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

Use generated commands for parent/enabled mutation. Keep hierarchy mutation on
one serialized world thread. Addon removal detaches owned listeners and queries.
