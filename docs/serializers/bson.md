# BSON

BSON (Binary JSON) serialization is available in the .NET and Rust implementations of TypedRest.

=== "C#"

    The BSON serializer provides efficient binary serialization using [Newtonsoft.Json](https://www.newtonsoft.com/json)'s BSON support:

    ```csharp
    var endpoint = new EntryEndpoint(
        new Uri("http://example.com/"),
        serializer: new BsonSerializer());
    ```

    The BSON serializer uses the same Newtonsoft.Json settings as the default JSON serializer:

    - Camel-case property naming
    - String enums with camel-case naming
    - Null values are not serialized
    - Automatic type name handling

=== "Rust"

    Enable the `bson` feature of `typedrest`. The serializer uses the [bson](https://docs.rs/bson) crate:

    ```bash
    cargo add typedrest --features bson
    ```

    ```rust
    let endpoint = EntryEndpoint::builder("http://example.com/")
        .serializer(BsonSerializer::default())
        .build()?;
    ```

    BSON only allows documents at the top level. Lists of entities are therefore sent as documents with the indexes as keys, which is also how BSON represents nested arrays.

## Content type

The serializer handles the `application/bson` content type.
