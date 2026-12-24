# Custom serializers

If none of the [built-in serializers](index.md) fits your needs, you can implement your own.

## Implement the interface

Implement the platform's `Serializer` interface or trait (or appropriate base type):

=== "C#"

    TypedRest uses `MediaTypeFormatter` from the `System.Net.Http.Formatting` family. Derive from `MediaTypeFormatter` (or one of its specializations) and override the read/write methods.

    ```csharp
    using System.Net.Http.Formatting;

    public class MySerializer : MediaTypeFormatter
    {
        public MySerializer()
        {
            SupportedMediaTypes.Add(new("application/my-format"));
        }

        public override bool CanReadType(Type type) => true;
        public override bool CanWriteType(Type type) => true;

        // Override ReadFromStreamAsync and WriteToStreamAsync to implement
        // custom (de)serialization logic.
    }
    ```

=== "Java"

    Implement the `net.typedrest.serializers.Serializer` interface, or derive from `AbstractJsonSerializer`/`AbstractXmlSerializer` for JSON-/XML-based formats:

    ```java
    import net.typedrest.serializers.Serializer;
    import okhttp3.MediaType;
    import okhttp3.RequestBody;
    import okhttp3.ResponseBody;
    import java.lang.reflect.Type;
    import java.util.List;

    public class MySerializer implements Serializer {
        private static final MediaType MEDIA_TYPE = MediaType.get("application/my-format");

        @Override
        public List<MediaType> getSupportedMediaTypes() {
            return List.of(MEDIA_TYPE);
        }

        @Override
        public <T> RequestBody serialize(T entity, Type type) {
            // Custom serialization logic
            return RequestBody.create(toBytes(entity, type), MEDIA_TYPE);
        }

        @Override
        public <T> T deserialize(ResponseBody body, Type type) {
            // Custom deserialization logic
            return fromBytes(body.bytes(), type);
        }
    }
    ```

    The `type` is either a plain `Class` or a generic type such as `List<Contact>` (a `ParameterizedType`). Lists of entities are passed as `List<T>`, so you do not need to override `serializeList()` and `deserializeList()`.

=== "Kotlin"

    Implement the `net.typedrest.serializers.Serializer` interface, or derive from `AbstractJsonSerializer`/`AbstractXmlSerializer` for JSON-/XML-based formats:

    ```kotlin
    import net.typedrest.serializers.Serializer
    import okhttp3.MediaType
    import okhttp3.MediaType.Companion.toMediaType
    import okhttp3.RequestBody
    import okhttp3.RequestBody.Companion.toRequestBody
    import okhttp3.ResponseBody
    import java.lang.reflect.Type

    class MySerializer : Serializer {
        private val mediaType = "application/my-format".toMediaType()

        override val supportedMediaTypes: List<MediaType> = listOf(mediaType)

        override fun <T> serialize(entity: T, type: Type): RequestBody =
            toBytes(entity, type).toRequestBody(mediaType)

        override fun <T> deserialize(body: ResponseBody, type: Type): T? =
            fromBytes(body.bytes(), type)
    }
    ```

    The `type` is either a plain `Class` or a generic type such as `List<Contact>` (a `ParameterizedType`). Lists of entities are passed as `List<T>`, so you do not need to override `serializeList()` and `deserializeList()`.

=== "Rust"

    Implement the `Serializer` trait. It works with any format that has a [serde](https://serde.rs/) implementation, using [erased-serde](https://docs.rs/erased-serde) to pass entities of any type:

    ```rust
    use typedrest::{BoxError, Serializer, bytes::Bytes, erased_serde, mime::Mime, serializers::Visit};

    struct MySerializer {
        media_types: Vec<Mime>,
    }

    impl Default for MySerializer {
        fn default() -> Self {
            Self { media_types: vec!["application/my-format".parse().unwrap()] }
        }
    }

    impl Serializer for MySerializer {
        fn supported_media_types(&self) -> &[Mime] {
            &self.media_types
        }

        fn serialize(&self, value: &dyn erased_serde::Serialize) -> Result<Bytes, BoxError> {
            // Custom serialization logic
            Ok(serde_json::to_vec(value)?.into())
        }

        fn deserialize(&self, body: &[u8], visit: Visit<'_>) -> Result<(), BoxError> {
            // Custom deserialization logic
            let mut deserializer = serde_json::Deserializer::from_slice(body);
            visit(&mut <dyn erased_serde::Deserializer>::erase(&mut deserializer))?;
            Ok(())
        }
    }
    ```

    Also override `serialize_list()` and `deserialize_list()` if the format needs a wrapper around top-level lists, like XML does.

=== "TypeScript"

    Implement the `Serializer` interface:

    ```typescript
    import { Serializer } from "typedrest/serializers";

    class MySerializer implements Serializer {
        readonly supportedMediaTypes = ["application/my-format"];

        serialize<T>(entity: T): string {
            // Custom serialization logic
            return JSON.stringify(entity);
        }

        deserialize<T>(text: string): T {
            // Custom deserialization logic
            return JSON.parse(text) as T;
        }
    }
    ```

## Content negotiation

The supported media types list the MIME types this serializer can handle. TypedRest uses this information to:

- Set the `Content-Type` header when sending requests.
- Set the `Accept` header when receiving responses.
- Pick the right serializer for a response based on its `Content-Type` header (when multiple serializers are configured).

The first entry in the list is used as the default for outgoing requests.

## Register the serializer

Pass an instance of your serializer to the [entry endpoint](../endpoints/entry.md) constructor or builder:

=== "C#"

    ```csharp
    var endpoint = new EntryEndpoint(
        new Uri("http://example.com/"),
        serializer: new MySerializer());
    ```

=== "Java"

    ```java
    EntryEndpoint endpoint = new EntryEndpoint(
        URI.create("http://example.com/"),
        (HttpCredentials) null,
        new MySerializer());
    ```

=== "Kotlin"

    ```kotlin
    val endpoint = EntryEndpoint(
        URI.create("http://example.com/"),
        serializer = MySerializer())
    ```

=== "Rust"

    ```rust
    let endpoint = EntryEndpoint::builder("http://example.com/")
        .serializer(MySerializer::default())
        .build()?;
    ```

    You can call `serializer()` multiple times. The first serializer is used for sending. When receiving, the serializer is picked based on the `Content-Type` header.

=== "TypeScript"

    ```typescript
    const endpoint = new EntryEndpoint(
        new URL("http://example.com/"),
        new MySerializer());
    ```

All child endpoints created from this entry endpoint automatically inherit the serializer.
