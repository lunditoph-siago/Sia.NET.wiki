# Components

## Source Files

| Path | Scope |
|---|---|
| `Sia/Components/ComponentOffset.cs` | Typed byte offsets |
| `Sia/Components/Delegates/ComponentHandler.cs` | Component handlers |
| `Sia/Components/Delegates/ComponentFilter.cs` | Component filters |
| `Sia/Components/Delegates/ComponentRecorder.cs` | Component recorders |
| `Sia/Components/DynBundle.cs` | Runtime bundles |
| `Sia/Components/Interfaces/IBundle.cs` | Bundle contracts |
| `Sia/Components/Interfaces/IConstructable.cs` | Static construction contract |
| `Sia/Components/Interfaces/IGeneratedByTemplate.cs` | Generated-template contract |
| `Sia/Components/Interfaces/ISliceHandler.cs` | Struct-based slice handler contracts |
| `Sia/Components/Attributes/RequireSystemAttribute.cs` | System requirement metadata |

## `ComponentOffset<T>`

`readonly record struct ComponentOffset<T>(nint Value)` provides:

```csharp
ref T Get<TEntity>(ref TEntity byteRef);
ref T Get<TEntity>(ref TEntity byteRef, nint additionalOffset);
```

It has implicit conversions to/from `nint`. No bounds or type checks are
performed. Use an offset only with the archetype descriptor that produced it.

## Component Delegates

Arity: 1–6 components.

| Family | Result | Variants |
|---|---|---|
| `ComponentHandler<C...>` | `void` | plain, data, entity, data+entity |
| `ComponentFilter<C...>` | `bool` | plain, data |
| `ComponentRecorder<C...,TResult>` | `out TResult` | plain, data, entity, data+entity |

Component parameters are passed by `ref`; captured data by `in`. Host/query
iteration resolves offsets once per host.

## Bundles

```csharp
public interface IBundle
{
    void ToHList<THandler>(in THandler handler)
        where THandler : IGenericStructHandler<IHList>;

    void HandleHListType<THandler>(in THandler handler)
        where THandler : IGenericStructTypeHandler<IHList>;
}

public interface IStaticBundle : IBundle
{
    static abstract void StaticHandleHListType<THandler>(in THandler handler)
        where THandler : IGenericStructTypeHandler<IHList>;
}
```

`[SiaBundle]` generates `IStaticBundle`. `DynBundle` provides runtime composition:

```csharp
var bundle = new DynBundle()
    .Add(new Health(100))
    .AddBundle(new Transform(position, rotation, scale));

var entity = world.Create().AddBundle(bundle);
```

`DynBundle` methods return new instances:

- `Add<T>`, `AddMany<THList>`, `AddBundle<TBundle>`;
- `Remove<T>`, `RemoveMany<TList>`;
- parameterless constructor, and constructors from `IBundle[]` or
  `IEnumerable<IBundle>`.

Constraints:

- every successful structural operation allocates a new internal wrapper;
- component types must be unique;
- removing an absent type produces an unusable `DynBundle`.

## Template Contracts

```csharp
public interface IConstructable<TComponent, in TTemplate>
{
    static abstract void Construct(TTemplate template, out TComponent component);
}

public interface IGeneratedByTemplate<TComponent, in TTemplate>
    : IConstructable<TComponent, TTemplate>
{
    static abstract void HandleCommandTypes(
        IGenericTypeHandler<ICommand<TComponent>> handler);
}
```

`[SiaTemplate]` implements these contracts. `HandleCommandTypes` includes
generated component commands but not the plain `Reset : ICommand` command.

## `ISliceHandler`

```csharp
public interface ISliceHandler<C1>
{
    void Handle(ref C1 c1);
}
```

Defined for arity 1–6 (`ISliceHandler<C1>` .. `ISliceHandler<C1,...,C6>`).
`IEntityQuery.ForSlice<...,THandler>(ref THandler handler)` (arity 1–4) takes
one of these as a zero-allocation alternative to a delegate; see
[Iteration](Entities.md#iteration).

## `RequireSystemAttribute<TSystem>`

Declarative component metadata only. The runtime and generators do not register,
validate, or order systems from this attribute. Use `SystemDescriptor` or
`[SiaSystem]` ordering attributes.

See [Entities](Entities.md), [Systems](Systems.md), and
[Generators](../Sia.CodeGenerators/README.md).
