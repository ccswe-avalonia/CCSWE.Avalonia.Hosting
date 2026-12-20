# C# and test conventions

Microsoft's [C# coding conventions](https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/coding-style/coding-conventions), with the choices below. Match the surrounding file where it's consistent. The repository's own rules win where they differ.

## Code

- **Layout:** four spaces, Allman braces, one statement per line, one blank line between members. Always use braces, even for a single line.
- **Names:** `_camelCase` for private fields. Two-letter acronyms are uppercase (`IO`, `UI`), longer ones PascalCase (`Http`, `Json`).
- **Files:** one type per file, named after the type; a partial class is `{Class}.{Part}.cs`. File-scoped namespaces that follow the folders. `using` order: `System`, third-party, project; global ones in the project's `Usings.cs`.
- **Member order:** constants and `static readonly` fields, instance fields, constructors, events, properties, methods, then nested types. Alphabetical within each group, whatever the access modifier.
- **Access:** always explicit, and `internal` unless it's meant to be public. `[PublicAPI]` marks API that is meant to be public; `[ExcludeFromCodeCoverage]` marks bootstrappers and other composition-only types.
- **Style:** `var` where the type can be inferred, `string` rather than `String`, interpolation over concatenation, `nameof()` over string literals, expression bodies for single-line members, collection expressions.
- **Async:** `async`/`await`; never block on a task with `.Result` or `.Wait()`.
- **Nullability:** on everywhere. Respect the annotations rather than silencing them with `!`.
- **Lookups:** a `static readonly` set or dictionary that never changes is a `FrozenSet` or `FrozenDictionary`.
- **Text:** parse, slice and build with `ReadOnlySpan<char>` and `Span<T>` instead of `Substring`, `Split` or intermediate arrays.
- **Logging:** new log calls are `[LoggerMessage]` partial methods. No secrets or personal data in logs.
- **XML docs:** on public and internal members where the project sets `GenerateDocumentationFile`; elsewhere only where they help. `<inheritdoc />` when the interface's text is enough.
- **Shared code:** one implementation per rule. Extend the existing helper, style or test fake instead of writing a second one.
- **Language:** American English in code, comments, strings and docs.

## Packages

Versions are central, in `src/Directory.Packages.props`. A project's `<PackageReference>` has no `Version`.

## Tests

NUnit, with Moq for mocks. Test projects are `<Project>.UnitTests`, in `src/` beside the project they test.

```csharp
[SuppressMessage("ReSharper", "InconsistentNaming")]
public class SomeServiceTests // not sealed: the nested classes inherit it
{
    public class When_GetAsync_Is_Called : SomeServiceTests
    {
        [Test]
        public async Task It_returns_the_cached_value() { … }
    }
}
```

- A nested class per method or scenario (`When_…`), and test names that say what happens (`It_…`, lowercase after `It_`). Setup the nested classes share goes in the outer class.
- Separate arrange, act and assert with blank lines, not comments.
- Prefer `ReturnsAsync` and `ThrowsAsync`. Check logging with a fake logger, not a mocked `ILogger`.
- A test asserts behavior that would fail if the code were wrong.
- Every test project references `NUnit.Analyzers` with `PrivateAssets="all"`.
