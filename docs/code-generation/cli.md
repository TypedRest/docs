# Command-line tool

The `typedrest-codegen` tool writes the generated client to disk, as C#, Java, Kotlin, Rust or TypeScript files.

## Installation

=== ".NET tool"

    With the [.NET SDK](https://dotnet.microsoft.com/download) installed, run the [`typedrest-codegen`](https://www.nuget.org/packages/typedrest-codegen/) package directly:

    ```bash
    dnx typedrest-codegen generate -f myapi.yml -o myclient/ -s MyService --generate-interfaces --generate-dtos
    ```

    or install it as a global tool, which puts `typedrest-codegen` on your `PATH`:

    ```bash
    dotnet tool install -g typedrest-codegen
    ```

    To pin the version in a repository and be able to run it as `dotnet typedrest-codegen`:

    ```bash
    dotnet new tool-manifest   # if the repository has none yet
    dotnet tool install typedrest-codegen
    ```

    After a fresh checkout, run `dotnet tool restore` before using it.

=== "npm"

    With [Node.js](https://nodejs.org/) 18 or later installed, run the [`@typedrest/code-generation`](https://www.npmjs.com/package/@typedrest/code-generation) package directly:

    ```bash
    npx @typedrest/code-generation generate -l typescript -f myapi.yml -o src/myclient/ -s MyService --generate-dtos
    ```

    Without a version, `npx` runs the latest release. For reproducible builds outside an npm project (e.g. in a Gradle task), pin one: `npx @typedrest/code-generation@<version> ...`.

    You can also install it globally, which puts `typedrest-codegen` on your `PATH`:

    ```bash
    npm install -g @typedrest/code-generation
    ```

    or add it to your project as a dev dependency, which pins the version and puts `typedrest-codegen` on the `PATH` of your npm scripts:

    ```bash
    npm install --save-dev @typedrest/code-generation
    ```

    The package contains a self-contained executable, so it does not need .NET.

=== "Executable"

    Download a self-contained executable for Windows, Linux or macOS from the [GitHub releases](https://github.com/TypedRest/CodeGeneration/releases). It needs no runtime at all.

The commands on this page call the tool `typedrest-codegen`. Depending on how you got it, that is `dnx typedrest-codegen`, `dotnet typedrest-codegen` or `npx @typedrest/code-generation`.

!!! tip "Using the source generator?"
    C# projects that use the [source generator](source-generator.md) need the command-line tool only for [inspecting the inferred structure](#inspecting-the-inferred-structure). Run it with `dnx` or `npx` instead of adding it to the repository.

## Generating a client

=== "C#"

    ```bash
    typedrest-codegen generate -f myapi.yml -o myclient/ -s MyService --generate-interfaces --generate-dtos
    ```

    The generated code derives from the [`TypedRest`](https://www.nuget.org/packages/TypedRest/) NuGet package, so run `dotnet add package TypedRest` in the consuming project.

    Add [`TypedRest.Reactive`](https://www.nuget.org/packages/TypedRest.Reactive/) if the document asks for any [polling or streaming](custom-code.md) endpoints.

    Add [`TypedRest.SystemTextJson`](https://www.nuget.org/packages/TypedRest.SystemTextJson/) if you set the serializer to `system-text-json`.

=== "Java"

    ```bash
    typedrest-codegen generate -l java -f myapi.yml -o src/main/java/ -s MyService -n com.mycompany.myservice --generate-dtos
    ```

    The generated code derives from [TypedRest for the JVM](https://github.com/TypedRest/TypedRest-Java), so add the `net.typedrest:typedrest` and `net.typedrest:typedrest-serializers-jackson` dependencies to the consuming project.

    Generated Java DTOs are JavaBeans with private fields, public getters and setters, a no-argument constructor and one that sets all fields. They are placed in a `dtos` subpackage of the endpoints unless you choose another one with `--dto-namespace`.

    Generated Java DTOs carry JSpecify `@Nullable` annotations for optional properties, so that Kotlin consumers get real null safety instead of platform types. Add `org.jspecify:jspecify`, or turn the annotations off.

    Add `net.typedrest:typedrest-reactive` if the document asks for any [polling or streaming](custom-code.md) endpoints.

    !!! tip
        Prefer generating Kotlin if you can: TypedRest for the JVM is written in Kotlin, so that is the lower-friction direction. Use Java when your own source is Java.

=== "Kotlin"

    ```bash
    typedrest-codegen generate -l kotlin -f myapi.yml -o src/main/kotlin/ -s MyService -n com.mycompany.myservice --generate-dtos
    ```

    The generated code derives from [TypedRest for the JVM](https://github.com/TypedRest/TypedRest-Java), so add the `net.typedrest:typedrest` dependency to the consuming project.

    Generating Kotlin DTOs for the default `kotlinx` serializer needs both the `kotlin("plugin.serialization")` Gradle plugin **and** an explicit `org.jetbrains.kotlinx:kotlinx-serialization-json` dependency. TypedRest depends on it only as `implementation`, so it does not reach your compile classpath, and the plugin adds the compiler plugin but no dependency. Without it the generated `@Serializable` annotations do not resolve.

    Add `net.typedrest:typedrest-reactive` if the document asks for any [polling or streaming](custom-code.md) endpoints.

=== "Rust"

    ```bash
    typedrest-codegen generate -l rust -f myapi.yml -o src/my_service/ -s MyService --generate-dtos
    ```

    The output directory is a module. Add it to your crate with `mod my_service;`. If you use `cargo fmt`, put `#[rustfmt::skip]` in front of it.

    The generated code uses [TypedRest for Rust](https://github.com/TypedRest/TypedRest-Rust) and [serde](https://serde.rs/), so add them to the consuming crate:

    ```bash
    cargo add typedrest
    cargo add serde --features derive
    ```

    Depending on the document, the generated DTOs also need `chrono` and `uuid` (both with their `serde` feature) for date and UUID properties, and `serde_json` for [untyped JSON values](dto.md#serializers).

    Upload endpoints with a form field need the `multipart` feature of `typedrest`.

=== "TypeScript"

    ```bash
    typedrest-codegen generate -l typescript -f myapi.yml -o src/myclient/ -s MyService --generate-dtos
    ```

    The generated code imports from the [`typedrest`](https://www.npmjs.com/package/typedrest) package, so run `npm install typedrest` in the consuming project.

    If you installed the tool as a dev dependency, put the command in a `"generate"` script in your `package.json`.

`--file`, `--output` and `--service-name` are required; the language defaults to C#. Everything else (the namespaces, interfaces, DTOs, [serializer](dto.md#serializers) and C# language version) is optional, and a few options only apply to one language. See the [full reference](#option-reference) below.

Unlike the [source generator](source-generator.md), interfaces and DTOs are opt-in here. Generated endpoints reference the DTO types by name, so without `--generate-dtos` you have to [provide those types yourself](dto.md#bringing-your-own-dtos).

`--generate-interfaces` has no effect for TypeScript, which is structurally typed and whose TypedRest endpoints have no interfaces. It has no effect for Rust either, whose TypedRest endpoints have no traits describing them.

On the JVM it also changes the generated names: the interface takes the plain name and the class beside it gets the `Impl` suffix. Without it there is no interface and the class keeps the plain name.

```kotlin
// --generate-interfaces
interface ContactElementEndpoint : ElementEndpoint<Contact> { val note: ElementEndpoint<Note> }
open class ContactElementEndpointImpl(...) : ElementEndpointImpl<Contact>(...), ContactElementEndpoint

// without it
open class ContactElementEndpoint(...) : ElementEndpointImpl<Contact>(...)
```

Each generated type gets a file of its own. For TypeScript that means one module per type plus an `index.ts` re-exporting all of them; for Rust it means one private module per type plus a `mod.rs` in each directory re-exporting them; for Kotlin and Java it means a directory tree matching the package, so `--output` is the source root (`src/main/kotlin/`) rather than the package directory.

## Inspecting the inferred structure

The `pattern` command runs only the inference step and writes the result back into an OpenAPI document as an `x-typedrest` extension:

```bash
typedrest-codegen pattern -f myapi.yml -o myapi-annotated.yml
```

Without `-o`/`--output` it overwrites the input file. The spec version and format of the output default to those of the input.

This is useful for two things: seeing what the tool inferred before generating any code, and hand-editing the result. When a document already contains an `x-typedrest` extension, `generate` uses it as-is instead of re-running the inference. See [Custom code](custom-code.md).

## Option reference

**[Command-line option reference](https://github.com/TypedRest/CodeGeneration/blob/master/src/TypedRest.CodeGeneration.Cli/README.md)**

You can also run `typedrest-codegen help generate` or `typedrest-codegen help pattern`.

## See also

- [Source generator](source-generator.md): the same generator, running during compilation (C# only)
- [Custom code](custom-code.md): for APIs the pattern inference does not cover
