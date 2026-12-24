# Serializers

Serializers control how entities are serialized when sending requests and deserialized when receiving responses.

TypedRest provides serializers for various transport formats:

| Format          | C#/.NET  | Java/Kotlin | Rust           | TypeScript |
| --------------- | -------- | ----------- | -------------- | ---------- |
| [JSON](json.md) | Built-in | Built-in    | Built-in       | Built-in   |
| [XML](xml.md)   | Built-in | Add-on      | `xml` feature  | -          |
| [BSON](bson.md) | Built-in | -           | `bson` feature | -          |

You can also create and use [custom serializers](custom.md).

## Inheritance

When creating [endpoints](../endpoints/index.md), the serializer is automatically inherited from the parent (referrer) endpoint:

=== "C#"

    ```csharp
    var client = new EntryEndpoint(
        new Uri("http://example.com/"),
        serializer: new SystemTextJsonSerializer());

    var contacts = new CollectionEndpoint<Contact>(client, relativeUri: "./contacts");
    // contacts uses the same SystemTextJsonSerializer
    ```

=== "Rust"

    ```rust
    let client = EntryEndpoint::builder("http://example.com/").serializer(XmlSerializer::default()).build()?;

    let contacts: CollectionEndpoint<Contact> = CollectionEndpoint::new(&client, "./contacts");
    // contacts uses the same XmlSerializer
    ```

=== "TypeScript"

    ```typescript
    const client = new EntryEndpoint(
        new URL("http://example.com/"),
        new CustomSerializer());

    const contacts = new CollectionEndpoint<Contact>(client, "./contacts");
    // contacts.serializer is automatically set to the same CustomSerializer
    ```

This inheritance ensures consistent serialization behavior across your entire endpoint hierarchy.
