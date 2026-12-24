# DTOs

Endpoints describe *where* to send requests. The data transfer objects (DTOs) describe *what* is sent and received (request and response bodies).

The code generator can [produce these](#generated-dtos) types from the schemas in the OpenAPI document, or you can [bring your own](#bringing-your-own-dtos): hand-written ones, ones shared with the service, or ones produced by a different generator.

## Generated DTOs

DTO generation is on by default for the [source generator](source-generator.md) (`GenerateDtos`) and opt-in for the [command-line tool](cli.md) (`--generate-dtos`).

It produces one type for every schema in the document's `components`, whether an endpoint uses it or not, plus one for every request or response body defined inline. Each language gets the idiomatic shape:

| Schema   | C#                              | Java                           | Kotlin       | Rust                        | TypeScript                           |
| -------- | ------------------------------- | ------------------------------ | ------------ | --------------------------- | ------------------------------------ |
| `object` | `partial class` with properties | class with getters and setters | `data class` | `struct` with public fields | `interface`                          |
| `enum`   | `enum`                          | `enum`                         | `enum class` | `enum`                      | union of literals, e.g. `'a' \| 'b'` |

Properties map to the closest built-in type: strings, numbers and booleans to the language's own; `format`s such as `date-time` or `uuid` to the matching date and ID types (from the `chrono` and `uuid` crates in Rust, except in TypeScript, where they stay `string`); arrays to lists; and `additionalProperties` to dictionaries or maps. A schema with no usable type information becomes an untyped JSON value (see [Serializers](#serializers)).

Properties listed under `required` are non-nullable; all others are nullable. Kotlin and C# (11 or later) also make you set required properties when constructing the type, and Java marks optional properties with JSpecify `@Nullable` so that Kotlin callers keep null safety. In Rust, optional properties are wrapped in an `Option`. Structs derive `Default` unless they have a required enum, so you can fill in the remaining fields with `..Default::default()`.

### Naming

- DTO types are named after the schemas in `components`, converted to `PascalCase`.
- Request and response bodies defined inline rather than in `components` get types named after their endpoint. Inline schemas nested in them get the property name appended.
- DTOs go into a namespace (C#), package (Kotlin/Java), module (Rust) or directory (TypeScript) of their own, set with `DtoNamespace` or `--dto-namespace`. It defaults to the endpoint namespace in C#, a `dtos` subpackage on the JVM, a `dtos` module in Rust and a `dtos` directory in TypeScript.

DTO members follow the language's conventions, with the original name kept in a serializer annotation, e.g. `[JsonProperty("first_name")] public string FirstName`. TypeScript is the exception: members keep the exact name used on the wire, because TypedRest for TypeScript deserializes with `JSON.parse()` and so has no way to map a property to a differently named field.

### Schema composition

`allOf` combines the properties of all its entries into one type. A `$ref` entry becomes a base type where the language allows it: the first one is the base class in C#, and every one is extended by the interface in TypeScript. Java, Kotlin and Rust flatten all entries into the type instead, so every property is still present but the inheritance relationship is lost.

`oneOf` and `anyOf` have no portable equivalent across the target languages, so the variants are merged into a single type holding the properties of every variant:

- A property is only required if every variant requires it.
- Inline enums declared by several variants are merged into one enum with the values of all of them.
- A `discriminator` property becomes a required enum of the values it may take: the keys of its `mapping`, plus the component names of any variants the mapping does not cover.
- A property the type declares itself, or through `allOf`, may be narrowed down by the variants, e.g. a plain `string` by an `enum`.

Some idioms are recognized rather than merged:

- A `oneOf`/`anyOf` with a single `$ref` or primitive entry plus `{type: 'null'}`, e.g. `anyOf: [{$ref: '#/components/schemas/Status'}, {type: 'null'}]`, is a nullable `Status`.
- An `allOf` with a single `$ref` and nothing else is that reference, typically used to attach a `description` to it.
- A `oneOf`/`anyOf` of primitives only, e.g. `oneOf: [{type: string}, {type: integer}]`, becomes an untyped JSON value.

Not every union can be merged faithfully. In those cases the generator reports a warning and carries on:

| Code      | Cause                                                                       | Result                                      |
| --------- | --------------------------------------------------------------------------- | ------------------------------------------- |
| `TRCG100` | The variants declare the same property with different types.               | The property becomes an untyped JSON value. |
| `TRCG106` | Some variants are not objects, e.g. `oneOf: [{$ref: Pet}, {type: string}]`. | Those variants are left out of the type.    |

The [command-line tool](cli.md) prints these warnings. The [source generator](source-generator.md) reports them as compiler warnings; add their codes to `<NoWarn>` if the result is acceptable for your API.

If a merged type is not good enough for a particular schema, consider [bringing your own DTOs](#bringing-your-own-dtos).

### Serializers

Generated DTOs have to be annotated for whichever [serializer](../serializers/json.md) the endpoint uses at runtime, so the generator takes a serializer option (`Serializer` or `--serializer`):

| Language   | Values                           | Default      |
| ---------- | -------------------------------- | ------------ |
| C#         | `newtonsoft`, `system-text-json` | `newtonsoft` |
| Kotlin     | `kotlinx`, `jackson`, `moshi`    | `kotlinx`    |
| Java       | `jackson`, `moshi`               | `jackson`    |
| Rust       | *(none, always serde)*           |              |
| TypeScript | *(none)*                         |              |

Each default matches what the corresponding TypedRest port uses out of the box, so most projects never set this.

**The choice has to match your runtime configuration.** The serializers read entirely different attributes, so a DTO annotated for one silently falls back to its member names under the other, changing the wire format without any error. The generated entry endpoint constructor takes care of this by configuring the matching serializer, so you only need to think about it when you [write that constructor yourself](custom-code.md).

**Java cannot use `kotlinx`.** kotlinx.serialization generates its serializers with a Kotlin compiler plugin and cannot handle a class written in Java, so the tool rejects the combination.

The serializer also decides what an untyped JSON value is: `JToken`/`JObject` (Newtonsoft.Json) or `JsonNode`/`JsonObject` (System.Text.Json) in C#, `JsonElement` with kotlinx.serialization or `Object`/`Any` with the other JVM serializers, `serde_json::Value` in Rust and `unknown` in TypeScript.

### Extending generated DTOs

Generated DTOs are overwritten whenever they are regenerated, so do not edit them. Add to them instead:

=== "C#"

    Generated DTO classes are `partial`, so you can add members, interfaces or `Equals`/`GetHashCode` in a file of your own. Generated enums cannot be partial.

    ```csharp
    namespace MyCompany.MyService;

    public partial class Contact
    {
        public override string ToString() => Name;
    }
    ```

=== "Java"

    Generated classes cannot be extended in place. Put helpers in a separate utility class.

=== "Kotlin"

    Use extension functions and properties:

    ```kotlin
    val Contact.displayName get() = "$firstName $lastName"
    ```

=== "Rust"

    Add an `impl` block for the generated type anywhere else in the same crate:

    ```rust
    impl Contact {
        pub fn display_name(&self) -> String {
            format!("{} {}", self.first_name, self.last_name)
        }
    }
    ```

=== "TypeScript"

    Generated DTOs are interfaces, so they carry no behavior. Use plain functions that take the interface as a parameter.

## Bringing your own DTOs

Generating DTOs is optional. You may prefer your own types when:

- the client and service share a DTO library, so both are compiled against the same types,
- the DTOs need behavior, validation or base types that the document cannot describe,
- another generator already produces the models, e.g. for a different part of your application, or
- the generated types are not good enough, e.g. for a complex `oneOf`.

The generated endpoints do not care where the DTOs come from. They **reference the DTO types by name**, so whatever you provide has to be found under the name and in the location the generator would have used.

### How to connect them

1. Turn off DTO generation: `GenerateDtos="false"` for the source generator, or leave out `--generate-dtos` for the command-line tool.
2. Point the DTO namespace, package or directory at your types with `DtoNamespace` or `--dto-namespace`.
3. Make sure every schema the endpoints use has a type of the matching name there. The name is the schema's key in `components`, converted to `PascalCase` (see [Naming](#naming)).

=== "C#"

    With DTOs in a shared project or NuGet package, e.g. in the namespace `MyCompany.MyService.Model`:

    ```xml
    <ItemGroup>
      <TypedRestOpenApi Include="myapi.yml" ServiceName="MyService" Namespace="MyCompany.MyService"
                        GenerateDtos="false" DtoNamespace="MyCompany.MyService.Model" />
    </ItemGroup>
    ```

    or with the command-line tool:

    ```bash
    typedrest-codegen generate -f myapi.yml -o myclient/ -s MyService -n MyCompany.MyService --dto-namespace MyCompany.MyService.Model
    ```

=== "Java"

    ```bash
    typedrest-codegen generate -l java -f myapi.yml -o src/main/java/ -s MyService -n com.mycompany.myservice --dto-namespace com.mycompany.myservice.model
    ```

=== "Kotlin"

    ```bash
    typedrest-codegen generate -l kotlin -f myapi.yml -o src/main/kotlin/ -s MyService -n com.mycompany.myservice --dto-namespace com.mycompany.myservice.model
    ```

=== "Rust"

    Without generated DTOs, `--dto-namespace` is the path of a module or the name of a crate providing them:

    ```bash
    typedrest-codegen generate -l rust -f myapi.yml -o src/my_service/ -s MyService --dto-namespace crate::model
    ```

=== "TypeScript"

    ```bash
    typedrest-codegen generate -l typescript -f myapi.yml -o src/myclient/ -s MyService --dto-namespace model
    ```

    The generated endpoints import each DTO from a module of its own, e.g. `import { Contact } from "./model/Contact"`. Provide those modules, or re-export your types from them:

    ```typescript
    // src/myclient/model/Contact.ts
    export type { Contact } from "@mycompany/myservice-model";
    ```

### What your DTOs need

**Matching names for inline bodies.** Request and response bodies defined inline have no schema name, so without generated DTOs the endpoints type them as untyped JSON values. To use your own type instead, move the schema into `components` under the name of your type, or point the endpoint's `schema` at an existing component in the [`x-typedrest` extension](custom-code.md#1-annotate-the-document).

**The right serializer.** Your DTOs are (de)serialized by the serializer the entry endpoint is configured with. Annotate them for that serializer, and make sure the [generated entry constructor](#serializers) picks the same one, or [write your own](custom-code.md). For example, Kotlin types used with the default `kotlinx` serializer must be `@Serializable`, and Rust types must implement serde's `Serialize` and `Deserialize`. In TypeScript, DTOs must be plain data types (interfaces or type aliases), since responses are parsed with `JSON.parse()` and cast.

**A key for collections.** A [collection endpoint](../endpoints/generic/collection.md) needs to find the ID of a newly created element when the server sends no `Location` header: `[Key]` attribute on a property in C#, a public `getId()` method on the JVM, an `id` property in TypeScript. In Rust, call `with_id()` on the collection, e.g. `client.contacts().with_id(|x| x.id.clone())`. The generated code only does this for you if it also generates the DTOs.

### Sharing DTOs with the service

If you write the service as well as the client, the most robust setup is a DTO library that both reference. The service publishes an OpenAPI document describing those types, and the generator builds only the endpoints, reusing the shared types instead of generating copies.

!!! note
    The [.NET sample](https://github.com/TypedRest/Sample-DotNet) has all the pieces: a `Dto` project with the `Contact` and `Note` classes, a `Service` that references it and writes its OpenAPI document to `AddressBook.json` on every build (via `Microsoft.Extensions.ApiDescription.Server`), and a client project that generates from that file.

### DTOs from another generator

Any tool that turns OpenAPI schemas into plain data types can provide the DTOs, as long as the result meets the requirements above. Run it on the same document so the type names line up, and have it emit only models, not a client of its own.

Check two things in particular:

- **Naming.** Different generators normalize schema names differently, e.g. for `kebab-case` or dotted keys. If names diverge, rename the schemas in the document, or bridge the gap with aliases or re-exports in the DTO namespace.
- **Annotations.** Configure the other generator for the same serializer that the TypedRest entry endpoint uses.

=== "C#"

    [NSwag](https://github.com/RicoSuter/NSwag) can emit DTO classes without a client:

    ```bash
    nswag openapi2csclient /input:myapi.yml /output:Model.cs /namespace:MyCompany.MyService.Model /GenerateClientClasses:false /GenerateExceptionClasses:false /JsonLibrary:NewtonsoftJson
    ```

    Use `/JsonLibrary:SystemTextJson` together with `Serializer="system-text-json"` (or `--serializer system-text-json`).

=== "Java"

    [OpenAPI Generator](https://openapi-generator.tech/docs/generators/java) can be configured to emit only the models:

    ```bash
    openapi-generator-cli generate -g java -i myapi.yml -o build/generated --global-property models,modelDocs=false,modelTests=false --model-package com.mycompany.myservice.model --additional-properties serializationLibrary=jackson,openApiNullable=false
    ```

=== "Kotlin"

    [OpenAPI Generator](https://openapi-generator.tech/docs/generators/java) can be configured to emit only the models:

    ```bash
    openapi-generator-cli generate -g kotlin -i myapi.yml -o build/generated --global-property models,modelDocs=false,modelTests=false --model-package com.mycompany.myservice.model --additional-properties serializationLibrary=kotlinx_serialization
    ```

    The generator defaults to Moshi, while TypedRest defaults to kotlinx.serialization, so set `serializationLibrary` explicitly to whichever serializer your entry endpoint uses.

=== "TypeScript"

    [openapi-typescript](https://openapi-ts.dev/) emits all schemas into a single file of types:

    ```bash
    npx openapi-typescript myapi.yml -o src/schema.d.ts
    ```

    Bridge it with an alias module per DTO in the DTO directory:

    ```typescript
    // src/myclient/model/Contact.ts
    import type { components } from "../../schema";
    export type Contact = components["schemas"]["Contact"];
    ```

## See also

- [JSON serializers](../serializers/json.md)
- [Custom code](custom-code.md)
