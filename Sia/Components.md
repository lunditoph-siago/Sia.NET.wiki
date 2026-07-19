# Components (`Sia/Components`)

This module is the vocabulary layer between raw entity memory and the rest of the framework. It defines typed offsets, fixed-shape component delegates, bundles, generator-facing construction contracts, and `RequireSystemAttribute<TSystem>`. Constrained generic callers can avoid boxing at relevant boundaries; virtual-dispatch and inlining outcomes are runtime-dependent.

In the World → Entity → Host → Component → System pipeline, this module is the glue the other layers reach for: `EntityDescriptor` (Entities module) hands out `ComponentOffset<T>` values computed once per archetype; `EntityHostExtensions.ForSlice`/`Record` (also Entities) use those offsets together with the `ComponentHandler`/`ComponentFilter`/`ComponentRecorder` delegate families to iterate components of a whole host without allocating a closure per component or boxing a value-type component; `Entity.AddBundle`/`RemoveBundle` and the `[SiaBundle]` source generator build on `IBundle`/`IStaticBundle`; and `[SiaTemplate]`-generated components implement `IGeneratedByTemplate` so the event/system layer (`TemplateEventSystemBase`, Systems module) can construct and replay them without reflection.

It exists as its own module because these types are genuinely cross-cutting — `ComponentOffset<T>` is used by both the Entities module (descriptor/offset resolution) and by iteration extension methods; `IBundle`/`DynBundle` are used by both `Entity` and by user/content code; none of them belong to a single owning type.

## Files

| File | Responsibility |
|---|---|
| `Sia/Components/Attributes/RequireSystemAttribute.cs` | `RequireSystemAttribute<TSystem>` — declarative marker on a component struct expressing "this component depends on `TSystem`" |
| `Sia/Components/ComponentOffset.cs` | `ComponentOffset<T>` — a byte offset into an entity's memory block, with `Get` accessors that turn it into a `ref T` via `Unsafe` pointer arithmetic |
| `Sia/Components/Delegates/ComponentFilter.cs` | `ComponentFilter<C1..C6>` / `DataComponentFilter<TData, C1..C6>` — boxing-free predicate delegates over 1–6 component refs |
| `Sia/Components/Delegates/ComponentHandler.cs` | `ComponentHandler<C1..C6>` and `Data…`/`…WithEntity`/`Data…WithEntity` variants — boxing-free action delegates over 1–6 component refs |
| `Sia/Components/Delegates/ComponentRecorder.cs` | `ComponentRecorder<C1..C6, TResult>` and `Data…`/`…WithEntity` variants — boxing-free delegates that read 1–6 component refs and produce an `out TResult` |
| `Sia/Components/DynBundle.cs` | `DynBundle` — runtime-composable `IBundle` implementation; builds an `IHList` of unknown-at-compile-time shape immutably, without boxing each intermediate cons cell |
| `Sia/Components/Interfaces/IBundle.cs` | `IBundle` / `IStaticBundle` — abstraction for "a set of components convertible to/from an `IHList`" |
| `Sia/Components/Interfaces/IConstructable.cs` | `IConstructable<TComponent, TTemplate>` — static-abstract factory contract: build a component from a template value |
| `Sia/Components/Interfaces/IGeneratedByTemplate.cs` | `IGeneratedByTemplate<TComponent, TTemplate>` — extends `IConstructable`, adds `HandleCommandTypes` so generic code can enumerate a `[SiaTemplate]` component's generated commands |

## Key Types

#### `ComponentOffset<T>`
`readonly record struct ComponentOffset<T>(nint Value)`. Wraps a byte offset — computed once per archetype by `EntityDescriptor<TEntity>` (Entities module) — into an entity's fixed-size memory block.

- `ref T Get<TEntity>(ref TEntity byteRef)` — reinterprets the bytes at `byteRef + Value` as `ref T` via `Unsafe.AddByteOffset` + `Unsafe.As`. `[AggressiveInlining]`.
- `ref T Get<TEntity>(ref TEntity byteRef, nint additionalOffset)` — same, plus an extra offset added on top of `Value`. This overload is what lets `EntityHostExtensions.ForSlice` stride across a contiguous array of same-archetype entities (`ISequentialEntityHost.Bytes`) using `offset = row * entitySize` without re-resolving the component's offset per row.
- Implicitly convertible to/from `nint`, so it round-trips transparently through `EntityDescriptor.OffsetSlots` (an `ImmutableArray<nint>`) and `EntityDescriptor.GetOffset<TComponent>()`.
- No bounds checking and no runtime type tag at the offset site — correctness depends entirely on `Value` having been computed for the same archetype layout that `byteRef` points into. It's a plain value-type wrapper around an `nint`, so it can be captured by value into generic handler structs at effectively zero cost.

#### `ComponentHandler<C1..C6>` / `ComponentFilter<C1..C6>` / `ComponentRecorder<C1..C6, TResult>`
Three parallel delegate families, each arity-overloaded from 1 to 6 type parameters, each with up to four shape variants:

- plain — e.g. `void ComponentHandler<C1>(ref C1 c1)` — visits 1–6 components by ref.
- `Data…` — prefixed with `in TData data` — threads extra read-only user data through without a closure allocation.
- `…WithEntity` — prefixed with `Entity entity` — also exposes the owning `Entity`.
- `Data…WithEntity` — both of the above.

The three families differ only in what the delegate *returns*: `ComponentFilter<...>` returns `bool` (a predicate — keep/skip this row), `ComponentHandler<...>` returns `void` (a side-effecting visit), and `ComponentRecorder<...,TResult>` adds a trailing `out TResult result` (read the components, produce a value — used to fill a `Span<TResult>` while iterating; see `EntityHostExtensions.Record.cs` / `EntityQueryExtensions.Record.cs` in the Entities module). `ComponentFilter` only comes in the plain/`Data` shapes (no `WithEntity` variants); `ComponentHandler` and `ComponentRecorder` have all four.

These delegates are the callback shape accepted by the `ForSlice`/`Record`/… extension methods on `IEntityHost`/`IEntityQuery` (Entities module), which resolve each `Cn`'s `ComponentOffset<Cn>` once via `EntityDescriptor.GetOffset<Cn>()` and then call the delegate once per entity row with `ref` accesses computed through that offset — no `Action<T>`/`Func<T>` boxing of value-type components, and no virtual/interface dispatch per entity. Arity stops at 6 (`C1`..`C6`) consistently across all three families and across the `ForSlice`/`Record` extension overloads that consume them — this is this codebase's chosen ceiling for "operate on N components of one entity at once" (compare `HList.From` in the Auxiliary module, which goes up to 10-tuples for a different purpose — building an `IHList`, not visiting one).

#### `IBundle` / `IStaticBundle`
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
- `ToHList` hands the bundle's structural `IHList` *value* to a caller-supplied `IGenericStructHandler<IHList>` (Auxiliary module) instead of returning it — `IHList` implementations are structs, and an interface method cannot return "some struct type decided by the implementer" without boxing it into the return slot, so the visitor pattern is used to keep the value unboxed all the way to the handler's `Handle<T>(in T value)` call site.
- `HandleHListType` is the type-only counterpart — it only tells the handler *which* component types the bundle contains (`Handle<T>()`, no value), for callers (e.g. `Entity.RemoveBundle`) that need to strip components by type and never touch their runtime values.
- `IStaticBundle` adds a **static-abstract** `StaticHandleHListType`, letting a source-generated `[SiaBundle]` type expose its component-type list from a static/generic context with no instance in hand — this is what lets `Entity.RemoveBundle<TBundle>()` (no bundle value, only a type argument) work: `TBundle.StaticHandleHListType(...)`.
- `DynBundle` implements `IBundle` but *not* `IStaticBundle` (its shape isn't known statically — it's built at runtime), so `Entity.RemoveBundle<TBundle>(in TBundle bundle)` has a separate overload constrained to plain `IBundle` that calls the instance method `bundle.HandleHListType(...)` instead.

#### `DynBundle`
`public record DynBundle : IBundle` — the runtime/dynamic counterpart to a source-generated `[SiaBundle]` record. It lets calling code assemble an arbitrary set of components (e.g. combine several sub-bundles, or add components one at a time based on data-driven/scripted logic) without a source-generated bundle type existing for that exact combination.

**The problem it solves.** The "shape" of an accumulating component set is an `IHList` closed generic type (`HList<A, HList<B, EmptyHList>>`, etc.) that changes with every `Add`/`AddBundle`/`Remove` call and isn't known until that call actually executes. `IHList` implementations are structs so constrained generic operations can specialize over the shape without boxing the list node; `DynBundle` versions themselves still allocate wrapper objects. `DynBundle` cannot hold "the current `IHList`" as a single typed field — the field's static type would have to be whatever the *final* shape turns out to be, decided at a call site nobody has reached yet.

**The shape.** `DynBundle` resolves this with one level of indirection through a private, non-generic interface:

```csharp
private interface IBundleImpl : IBundle
{
    void Add<T, THandler>(in T component, in THandler handler)
        where THandler : IGenericStructHandler<IHList>;
    void Concat<THList, THandler>(in THList list, in THandler handler)
        where THList : struct, IHList
        where THandler : IGenericStructHandler<IHList>;
    bool Remove<TValue, THandler>(TypeProxy<TValue> proxy, in THandler handler)
        where THandler : IGenericStructHandler<IHList>;
    bool Remove<TValue, THandler>(in TValue value, in THandler handler)
        where TValue : IEquatable<TValue>
        where THandler : IGenericStructHandler<IHList>;
}

private class BundleImpl<THList>(in THList list) : IBundleImpl
    where THList : struct, IHList
{
    private readonly THList _list = list;
    // Add/Concat/Remove all forward to _list's own structural methods
    // (HList.Cons / IHList.Concat / IHList.Remove) and pass the *result*
    // — a different concrete IHList type — into the supplied handler.
}
```
`_bundleImpl` (the only field on `DynBundle`) is always an `IBundleImpl` reference to a `BundleImpl<THList>` class closed over the current list shape. Each successful structural operation allocates a new implementation object; this is a heap allocation, not value-type boxing. The `IHList` value itself reaches the continuation through a constrained generic parameter.

**Producing the next `IBundleImpl` — the `unsafe` pointer-swap.** Something still has to take that continuation-supplied, only-known-through-a-generic-parameter `IHList` value and turn it into the *next* `DynBundle`'s `_bundleImpl`. That's the job of a handful of tiny private `IGenericStructHandler<IHList>` / `IGenericTypeHandler` structs, all guarded by `#pragma warning disable CS8500` (taking the address of / a pointer to a managed type):

- `BundleImplCreator(IBundleImpl* result) : IGenericStructHandler<IHList>` — `Handle<T>(in T value) => *result = new BundleImpl<T>(value)`. The universal "box whatever `IHList` struct you were handed into a fresh `BundleImpl<T>`, and write the resulting reference out through a pointer" primitive. Every mutating `DynBundle` method ends by constructing one of these over `&impl` (a local `IBundleImpl?` variable) and reading `impl` back out afterwards — it's how a value of a type decided entirely inside a generic callback escapes back to ordinary calling code without making `IBundleImpl` itself generic.
- `BundleAdder(IBundleImpl impl, IBundleImpl* result) : IGenericStructHandler<IHList>` — `Handle<T>(in T value) => impl.Concat(value, new BundleImplCreator(result))`. Given another bundle's `IHList` value, concatenates it onto `impl`'s current list and captures the combined result through `result`. Used by `AddBundle` and by the `params IBundle[]`/`IEnumerable<IBundle>` constructors (which fold every input bundle into the accumulator this way, one `BundleAdder` per source bundle).
- `TypeRemover<TList>(IBundleImpl* impl) : IGenericTypeHandler` — `Handle<T>() => (*impl).Remove(TypeProxy<T>._, new BundleImplCreator(impl))`. A type-only visitor: given nothing but a type argument `T`, removes that one component type from `*impl`, then immediately overwrites `*impl` with the post-removal result via `BundleImplCreator`. Note it reads and writes through the *same* pointer — successive calls compose.
- `HListRemover<TList>(IBundleImpl* result) : IGenericStructHandler<IHList>` — `Handle<T>(in T value) => TList.HandleTypes(new TypeRemover<T>(result))`. Bridges "I have a value-level `IHList`" to "I need to walk a type-level list of types-to-remove": it calls the static `IHList.HandleTypes` on `TList` (the *target* shape whose member types should all be removed), which invokes `Handle<EachType>()` once per type in `TList`. Because that inner `TypeRemover` reads/writes through the same `result` pointer on every call, `RemoveMany<TList>()` removes each of `TList`'s component types one at a time, folding left-to-right through the same memory slot rather than threading an explicit return value.

**Public surface** (every mutator returns a *new* `DynBundle`; `_bundleImpl` on `this` is never touched — `DynBundle` behaves as an immutable value despite the mutable-looking fluent API):

| Member | Effect |
|---|---|
| `DynBundle()` | Starts from `BundleImpl<EmptyHList>(EmptyHList.Default)` |
| `DynBundle(params IBundle[])` / `DynBundle(IEnumerable<IBundle>)` | Folds each input bundle's `IHList` into an initially-empty accumulator via `BundleAdder` |
| `Add<TComponent>()` / `Add<TComponent>(in TComponent initial)` | Conses a new component onto the front (`HList.Cons`) |
| `AddMany<THList>(in THList list)` | Concatenates an already-built `IHList` (e.g. from `HList.From(...)`) |
| `AddBundle<TBundle>(in TBundle other)` | Concatenates another bundle's (any `IBundle`, including another `DynBundle` or a `[SiaBundle]` type) full component set |
| `Remove<TComponent>()` | Removes by type, via `IHList.Remove(TypeProxy<TComponent>._, ...)` |
| `RemoveMany<TList>()` | Removes every component type present in another `IHList` shape `TList`, one type at a time |
| `ToHList` / `HandleHListType` | `IBundle` implementation, forwarded to `_bundleImpl` |

Note that `IBundleImpl`/`IHList` also expose a *by-value* `Remove<TValue, THandler>(in TValue value, ...)` (removes only if the stored component equals `value`, via `IEquatable<TValue>`), but `DynBundle`'s public API never surfaces it — only the type-based `Remove`/`RemoveMany` are exposed publicly.

**Known defect:** `DynBundle.Remove<TComponent>()` assumes the component exists. If it does not, the callback that initializes the next implementation is never invoked, and the returned bundle contains a null implementation that fails on its next operation. Track the shape or remove only a known-present type.

#### `IConstructable<TComponent, TTemplate>`
```csharp
public interface IConstructable<TComponent, in TTemplate>
{
    static abstract void Construct(TTemplate template, out TComponent component);
}
```
A static-interface factory contract (requires the `static abstract` member feature): given a "template" value, populate `component`. The `[SiaTemplate]` generator emits this method verbatim as `component = new(template)` (see `Sia.CodeGenerators/SiaTemplateGenerator.cs`, `GenerateConstructMethod`), relying on a matching generated `TComponent(TTemplate template)` constructor that copies the template's fields into the component's positional properties. Its purpose is to let generic code that only knows `TComponent`/`TTemplate` as type parameters construct instances without reflection or an `Activator.CreateInstance` call.

#### `IGeneratedByTemplate<TComponent, TTemplate>`
```csharp
public interface IGeneratedByTemplate<TComponent, in TTemplate>
    : IConstructable<TComponent, TTemplate>
{
    static abstract void HandleCommandTypes(IGenericTypeHandler<ICommand<TComponent>> handler);
}
```
Implemented by `[SiaTemplate]` output (and available for manual implementation). `HandleCommandTypes` walks the generated commands that implement `ICommand<TComponent>`: property setters and enabled immutable-container item commands. The generated `Reset` implements plain `ICommand`, so it is **not** included. Empty/immutable template limitations are documented in [`Sia.CodeGenerators/Templates.md`](../Sia.CodeGenerators/Templates.md).

The sole consumer in this codebase is `TemplateEventSystemBase<TComponent, TTemplate, TSnapshot>` (Sia/Systems/EventSystemBase.cs), which constrains `TComponent : IGeneratedByTemplate<TComponent, TTemplate>` and, in `Initialize`, calls `TComponent.HandleCommandTypes(new CommandRecorder(this))` to auto-subscribe to every generated command as a replayable, snapshotted event — this is how the event-recording system layer discovers "which commands mutate this component" without a manual registry or reflection over the assembly.

## Minor Types

#### `RequireSystemAttribute<TSystem>`
```csharp
[AttributeUsage(AttributeTargets.Struct, Inherited = false, AllowMultiple = true)]
public sealed class RequireSystemAttribute<TSystem> : Attribute
    where TSystem : ISystem;
```
A generic attribute (requires C# 11+ generic attributes) applied to a component `struct`, declaring "this component's correct behavior depends on `TSystem` being registered/scheduled in the world." `AllowMultiple = true` lets one component declare several system dependencies by stacking `[RequireSystem<A>, RequireSystem<B>]`. As of this snapshot, a repository-wide search finds no reader of this attribute anywhere in `Sia`/`Sia.CodeGenerators` — it is purely declarative metadata with no generator- or runtime-level enforcement yet; treat it as a documentation contract a maintainer can query via reflection if tooling for it is added later, not as something the framework currently validates.

## Usage

```csharp
using System.Numerics;
using Sia;

public partial record struct Position([Sia] Vector3 Value);
public partial record struct Rotation([Sia] Quaternion Value);
public partial record struct Scale([Sia] Vector3 Value);
public partial record struct HP([Sia] int Value);

[SiaBundle]
public partial record struct Transform(Position Position, Rotation Rotation, Scale Scale);

// RequireSystem<T> is declarative at this snapshot; it does not register the system.
[RequireSystem<PhysicsSystem>]
public partial record struct RigidBody([Sia] float Mass);

public sealed class PhysicsSystem : SystemBase
{
}
```

With those project-level types defined, runtime composition can stay in an entry-point file:

```csharp
using System.Numerics;
using Sia;

using var world = new World();

// Compose components at runtime when the exact bundle shape is data-driven.
var bundle = new DynBundle()
    .Add(new HP(100))
    .AddBundle(new Transform(
        new Position(Vector3.Zero),
        new Rotation(Quaternion.Identity),
        new Scale(Vector3.One)));

var entity = world.Create().AddBundle(bundle);

// DynBundle is immutable: bundle remains unchanged.
var withoutHp = bundle.Remove<HP>();

var entity2 = world.Create().AddBundle(withoutHp);
entity2.RemoveBundle<Transform>();

// ForSlice resolves ComponentOffset<T> once for this host, then visits by reference.
IEntityHost host = entity.Host;
host.ForSlice(static (ref Position pos, ref HP hp) => {
    if (hp.Value <= 0) {
        pos.Value = Vector3.Zero;
    }
});
```

## Design Notes

- **`DynBundle` trades runtime shape flexibility for allocation.** Every successful `Add`/`Remove`/`AddBundle` produces a new `BundleImpl<T>` class instance. Components remain fields of an `IHList` struct rather than individual `object` entries, but the bundle version itself is heap allocated.
- **The `IBundleImpl*` pointer trick** lets a generic visitor write the newly closed `BundleImpl<T>` into a caller local. Its correctness relies on a synchronous, single-threaded call chain confined to one stack frame; it must never cross `await`, capture, or concurrent access. It remains unsafe code involving a pointer to a managed-reference location, not a generally reusable safety pattern.
- **`TypeRemover`/`HListRemover` fold through the same pointer slot**: `RemoveMany<TList>()` doesn't collect intermediate results — each `TypeRemover.Handle<T>()` call reads `*impl`, removes one type, and writes the new `BundleImpl<...>` back into `*impl` before the next call runs, so a sequence of removals (one per type in `TList`) composes left-to-right through a single memory location instead of threading an explicit accumulator.
- **Every `DynBundle` mutator returns a new instance.** `_bundleImpl` on `this` is never mutated in place; this matches the value semantics of the underlying `IHList` cons-list itself (`HList.Cons` never mutates its tail, it wraps it) and of `DynBundle` being declared as a `record`.
- **Bundle component types must be unique.** Neither `DynBundle` nor `[SiaBundle]` diagnoses duplicate component types at construction/generation time. A duplicate can fail later when `EntityDescriptor<TEntity>` builds the destination archetype.
- **`ComponentOffset<T>` has no safety net.** It performs raw `Unsafe.AddByteOffset`/`Unsafe.As` with no bounds or type checking; correctness depends entirely on the offset having been resolved from the *same* `EntityDescriptor`/archetype as the memory it's applied to. This is intentional — offsets are resolved once per archetype (not per entity) specifically so the per-entity hot path pays only for pointer arithmetic.
- **Delegate/handler arity stops at 6** (`C1`..`C6`) across `ComponentHandler`, `ComponentFilter`, and `ComponentRecorder` alike — a fixed ceiling shared with the `ForSlice`/`Record` extension method overloads that consume them (Entities module). Different from, e.g., `HList.From`'s 10-tuple ceiling in the Auxiliary module, which solves a different problem (building an `IHList` from loose values, not visiting an existing one).
- **`RequireSystemAttribute<TSystem>` is unenforced in this snapshot.** Don't assume the framework validates or orders systems based on it as of this commit — it's forward-looking, declarative-only metadata.

## See Also

- [Entities.md](./Entities.md) — `IEntityHost`, `EntityDescriptor`, and the `ForSlice`/`Record` extensions that consume `ComponentOffset<T>` and the `ComponentHandler`/`ComponentFilter`/`ComponentRecorder` delegates; `Entity.Add`/`AddBundle`/`RemoveBundle`
- [Auxiliary.md](./Auxiliary.md) — `IHList`/`HList<THead,TTail>`/`EmptyHList` and the `IGenericHandler`/`IGenericStructHandler`/`IGenericTypeHandler` visitor interfaces that `IBundle` and `DynBundle` are built entirely out of
- [Worlds.md](./Worlds.md) — `World.Create` and how a freshly created entity ends up in the host whose archetype matches a bundle's `IHList`
- [Systems.md](./Systems.md) — `TemplateEventSystemBase`, the consumer of `IGeneratedByTemplate.HandleCommandTypes`
- [Events.md](./Events.md) — `ICommand`/`IEvent`, the types enumerated via `IGeneratedByTemplate.HandleCommandTypes`
- [Sia.CodeGenerators](../Sia.CodeGenerators/README.md) — the `[SiaTemplate]`/`[SiaBundle]` source generator that emits `IGeneratedByTemplate` implementations and `IStaticBundle`-conforming bundle types
