# Sia.CodeGenerators Reference

`Sia.CodeGenerators` is a `netstandard2.0` Roslyn incremental-generator project. It emits the repetitive glue required by Sia's command, view, bundle, event-union, and template contracts.

The core `Sia` project defines those contracts but does not reference the generator. A consuming project references it as an analyzer:

```xml
<ProjectReference Include="..\Sia.CodeGenerators\Sia.CodeGenerators.csproj"
                  OutputItemType="Analyzer"
                  ReferenceOutputAssembly="false" />
```

## Feature Index

| Attribute | Detailed reference | Generated surface |
|---|---|---|
| `[Sia]` | [Properties and Views](Properties-and-Views.md) | `SetXxx` commands, component views, and immutable-container item commands. |
| `[SiaBundle]` | [Bundles](Bundles.md) | `IStaticBundle` and a baked `HList` component group. |
| `[SiaEvents]` | [Event Unions](Event-Unions.md) | `IEventUnion` over supported nested event types. |
| `[SiaTemplate]`, `[SiaIgnore]` | [Templates](Templates.md) | A component record, constructor, reset command, property commands, view, and command-type enumeration. |

## Source Layout

| Source file | Responsibility |
|---|---|
| `Common.cs` | Symbol/property metadata, type rendering, namespace/containing-type emission, and indentation helpers. |
| `Compatibility.cs` | Compiler attribute polyfills required by the `netstandard2.0` analyzer target. |
| `SiaPropertyGenerator*.cs` | Emits `[Sia]`, setter commands, views, and immutable-container commands. |
| `SiaBundleGenerator*.cs` | Emits `[SiaBundle]` and `IStaticBundle` implementations. |
| `SiaEventsGenerator*.cs` | Emits `[SiaEvents]` and event-type traversal. |
| `SiaTemplateGenerator*.cs` | Emits `[SiaTemplate]`, `[SiaIgnore]`, and complete component records. |

Each generator uses `ForAttributeWithMetadataName`, projects syntax/symbol data into immutable records, and registers source output. The generated attribute declarations are added during post-initialization, so consumers do not define the attributes themselves.

Emission in `Common.cs` uses an RAII-style scope pattern worth preserving: `GenerateInNamespace`, `GenerateInPartialTypes`, and each generator's `GenerateIn*Type` helper write the opening declaration plus `{`, increment the `IndentedTextWriter` indent, and return an `EnclosingDisposable` whose `Dispose` writes the matching `}` (once per nesting level — `GenerateInPartialTypes` counts the whole containing-type chain into a single disposable) and un-indents. Generator code therefore nests C# `using` blocks that structurally mirror the emitted code's nesting, making unbalanced braces unrepresentable; `SiaTemplateGenerator` asserts `source.Indent == 0` after the outermost scope closes. The global-namespace and zero-parent cases return a shared `EmptyDisposable.Instance` so callers never branch.

## Shared Generation Rules

- Keep annotated types at namespace scope or one containing type deep at this commit.
- Any containing declaration reproduced by a generator must be compatible with a generated `partial` declaration.
- Use valid, non-colliding C# identifiers for components, members, container item names, and generated type names.
- Generated output targets Sia contracts through fully qualified names where practical.
- Never edit `.g.cs` output. Change the annotated source or the generator.

## Generated Files

Property generation produces one file per annotated member. Bundles, event unions, and templates produce one file per annotated type. File names include the namespace and containing types to reduce collisions.

When a generated member is missing:

1. Build the smallest project containing the annotated declaration.
2. Inspect compiler and generator diagnostics.
3. Inspect the emitted `.g.cs` file under the intermediate build directory.
4. Confirm the member shape and every containing `partial` declaration.
5. Add a compile-time regression fixture before changing a generator.

## Known Boundaries at `2490804`

The generators do not provide purpose-built diagnostics for every rejected or malformed shape. Expression-bodied properties, `init`-only members, indexers, duplicate members/types, generic nested events, deep containing-type chains, empty templates, and some immutable-template configurations can fail through a generator exception or downstream compiler error. Each feature page lists the relevant safe subset.

See [`../CONTRIBUTING.md`](../CONTRIBUTING.md) for hand-written code conventions. Generated formatting remains generator-owned.
