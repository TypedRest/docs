# SSE endpoint

Endpoint for a stream of entities using [Server-Sent Events](https://developer.mozilla.org/docs/Web/API/Server-sent_events) (SSE).

!!! note
    For .NET, use the [TypedRest.Reactive](https://www.nuget.org/packages/TypedRest.Reactive/) NuGet package.  
    For Java/Kotlin, use the [typedrest-reactive](https://central.sonatype.com/artifact/net.typedrest/typedrest-reactive) Maven artifact.  
    For Rust, reactive endpoints are part of the main `typedrest` crate and provide `Stream`s via `stream()` instead of observables.  
    For TypeScript, reactive endpoints are part of the main `typedrest` package and provide `AsyncIterable`s via `stream()` instead of observables.

| Method     | Input | Result        | HTTP Verb | Description                    |
| ---------- | ----- | ------------- | --------- | ------------------------------ |
| Get stream | -     | Entity stream | `GET`     | Provides a stream of entities. |

The request is sent with `Accept: text/event-stream`. The `data:` field of each event is deserialized as an entity. Unlike the [Streaming endpoint](streaming.md), which simply splits the response body on a separator, this understands the SSE wire format, so it can also make use of the event type, id and reconnection interval the server sends along.

## Usage

=== "C#"

    ```csharp
    var events = new SseStreamingEndpoint<Event>(client, "events");

    // Subscribe to the stream
    IObservable<Event> stream = events.GetObservable();
    stream.Subscribe(x => Console.WriteLine($"Event: {x.Type} - {x.Message}"));
    ```

=== "Java"

    ```java
    StreamingEndpoint<Event> events = new SseStreamingEndpointImpl<>(client, "events", Event.class, null); // all event types

    // Subscribe to the stream
    Observable<Event> stream = events.getObservable();
    stream.subscribe(x -> System.out.println("Event: " + x.getType() + " - " + x.getMessage()));
    ```

=== "Kotlin"

    ```kotlin
    val events = SseStreamingEndpointImpl<Event>(client, "events")

    // Subscribe to the stream
    val stream = events.getObservable()
    stream.subscribe { x -> println("Event: ${x.type} - ${x.message}") }
    ```

=== "Rust"

    ```rust
    use futures_util::TryStreamExt;
    use std::pin::pin;

    let events = SseStreamingEndpoint::<Event>::new(&client, "events");

    // Consume the stream
    let mut stream = pin!(events.stream());
    while let Some(x) = stream.try_next().await? {
        println!("Event: {} - {}", x.r#type, x.message);
    }
    ```

=== "TypeScript"

    ```typescript
    const events = new SseStreamingEndpoint<Event>(client, "events");

    // Consume the stream
    for await (const x of events.stream()) {
        console.log(`Event: ${x.type} - ${x.message}`);
    }
    ```

## Event types

A server can label events with an `event:` field to send more than one kind of message over a single stream. Pass an event type to the constructor (or to `with_event_type()` in Rust) to receive only those events; all others are ignored. Leave it unset to receive every event, whatever its type.

=== "C#"

    ```csharp
    var updates = new SseStreamingEndpoint<Job>(client, "jobs/events", eventType: "update");
    ```

=== "Java"

    ```java
    StreamingEndpoint<Job> updates = new SseStreamingEndpointImpl<>(client, "jobs/events", Job.class, "update");
    ```

=== "Kotlin"

    ```kotlin
    val updates = SseStreamingEndpointImpl<Job>(client, "jobs/events", eventType = "update")
    ```

=== "Rust"

    ```rust
    let updates = SseStreamingEndpoint::<Job>::new(&client, "jobs/events").with_event_type("update");
    ```

=== "TypeScript"

    ```typescript
    const updates = new SseStreamingEndpoint<Job>(client, "jobs/events", "update");
    ```

## Reconnecting

Long-lived streams can get interrupted. By default the endpoint reconnects on its own after a dropped connection, a transient transport error or a `5xx` response, without the consumer seeing anything.

Two SSE fields steer this. A `retry:` field tells the client how long to wait before reconnecting; until the server sends one, the endpoint waits three seconds. An `id:` field is remembered and sent back as a `Last-Event-ID` header on the next attempt, so a server that supports it can resume where the stream left off rather than starting over.

To end a stream for good, respond with `204 No Content`. The stream then completes instead of reconnecting.

Turn reconnecting off to have connection failures surface as errors instead:

=== "C#"

    ```csharp
    var events = new SseStreamingEndpoint<Event>(client, "events")
    {
        AutoReconnect = false
    };
    ```

=== "Java"

    ```java
    SseStreamingEndpointImpl<Event> events = new SseStreamingEndpointImpl<>(client, "events", Event.class, null);
    events.setAutoReconnect(false);
    ```

=== "Kotlin"

    ```kotlin
    val events = SseStreamingEndpointImpl<Event>(client, "events")
        .apply { autoReconnect = false }
    ```

=== "Rust"

    ```rust
    let events = SseStreamingEndpoint::<Event>::new(&client, "events").with_auto_reconnect(false);
    ```

=== "TypeScript"

    ```typescript
    const events = new SseStreamingEndpoint<Event>(client, "events");
    events.autoReconnect = false;
    ```

## Server requirements

The server responds with `Content-Type: text/event-stream` and writes events into the open response as they happen:

```
id: 17
event: updated
data: {"type":"updated","contact":{"id":"1337","name":"Smith"}}

```

Proxies and load balancers may buffer responses or close idle connections. Disable response buffering for `text/event-stream` on the server side; the endpoint takes care of reconnecting.
