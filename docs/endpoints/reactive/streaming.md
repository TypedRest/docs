# Streaming endpoint

Endpoint for a stream of entities using a persistent HTTP connection. The entities the server writes into the open response body are split on a configurable separator, `\n` by default, as in newline-delimited JSON. If the server speaks the Server-Sent Events protocol instead, use the [SSE endpoint](sse.md).

Unlike the SSE endpoint, this has no event types, event IDs or automatic reconnecting. Proxies and load balancers may buffer responses or close idle connections, so disable response buffering for the stream on the server side.

!!! note
    For .NET, use the [TypedRest.Reactive](https://www.nuget.org/packages/TypedRest.Reactive/) NuGet package.  
    For Java/Kotlin, use the [typedrest-reactive](https://central.sonatype.com/artifact/net.typedrest/typedrest-reactive) Maven artifact.  
    For Rust, reactive endpoints are part of the main `typedrest` crate and provide `Stream`s via `stream()` instead of observables.  
    For TypeScript, reactive endpoints are part of the main `typedrest` package and provide `AsyncIterable`s via `stream()` instead of observables.

| Method     | Input | Result        | HTTP Verb | Description                    |
| ---------- | ----- | ------------- | --------- | ------------------------------ |
| Get stream | -     | Entity stream | `GET`     | Provides a stream of entities. |

## Usage

=== "C#"

    ```csharp
    var events = new StreamingEndpoint<Event>(client, "events");

    // Subscribe to the stream
    IObservable<Event> stream = events.GetObservable();
    stream.Subscribe(x => Console.WriteLine($"Event: {x.Type} - {x.Message}"));
    ```

=== "Java"

    ```java
    StreamingEndpoint<Event> events = new StreamingEndpointImpl<>(client, "events", Event.class, "\n");

    // Subscribe to the stream
    Observable<Event> stream = events.getObservable();
    stream.subscribe(x -> System.out.println("Event: " + x.getType() + " - " + x.getMessage()));
    ```

=== "Kotlin"

    ```kotlin
    val events = StreamingEndpointImpl<Event>(client, "events")

    // Subscribe to the stream
    val stream = events.getObservable()
    stream.subscribe { x -> println("Event: ${x.type} - ${x.message}") }
    ```

=== "Rust"

    ```rust
    use futures_util::TryStreamExt;
    use std::pin::pin;

    let events = StreamingEndpoint::<Event>::new(&client, "events");

    // Consume the stream
    let mut stream = pin!(events.stream());
    while let Some(x) = stream.try_next().await? {
        println!("Event: {} - {}", x.r#type, x.message);
    }
    ```

    Use `with_separator()` if the server does not delimit entities with `\n`:

    ```rust
    let events = StreamingEndpoint::<Event>::new(&client, "events").with_separator("\r\n");
    ```

=== "TypeScript"

    ```typescript
    const events = new StreamingEndpoint<Event>(client, "events");

    // Consume the stream
    for await (const x of events.stream()) {
        console.log(`Event: ${x.type} - ${x.message}`);
    }
    ```

    Pass a different separator as the third constructor argument if the server does not delimit entities with `\n`:

    ```typescript
    const events = new StreamingEndpoint<Event>(client, "events", "\r\n");
    ```
