# Reactive endpoints

Reactive endpoints turn repeated or long-running HTTP requests into a stream of entities, so you get notified of changes instead of reading a resource once.

- [Polling endpoint](polling.md) - poll a resource for state changes
- [Streaming Collection endpoint](streaming-collection.md) - follow a collection that is only ever appended to
- [SSE endpoint](sse.md) - receive events pushed by the server as Server-Sent Events
- [Streaming endpoint](streaming.md) - receive entities the server writes into a persistent connection

!!! note "Packages"
    For .NET, add the [TypedRest.Reactive](https://www.nuget.org/packages/TypedRest.Reactive/) NuGet package. For Java/Kotlin, add the [typedrest-reactive](https://central.sonatype.com/artifact/net.typedrest/typedrest-reactive) Maven artifact. In Rust, reactive endpoints are part of the main `typedrest` crate (the `reactive` feature, enabled by default). In TypeScript, reactive endpoints are part of the main `typedrest` package.

## Streams

.NET and Java/Kotlin provide streams as [ReactiveX](https://reactivex.io/) observables via `GetObservable()`/`getObservable()`. Rust provides them as [`Stream`](https://docs.rs/futures-core/latest/futures_core/stream/trait.Stream.html)s via `stream()`. Use the [futures-util](https://docs.rs/futures-util) crate to consume them. TypeScript provides them as async iterables via `stream()`.

Nothing is sent until you subscribe to the observable or start iterating.

## Stopping a stream

=== "C#"

    Dispose the subscription. This cancels the request or the wait between polls.

    ```csharp
    using var subscription = events.GetObservable()
        .Subscribe(x => Console.WriteLine(x.Type));

    // ...

    subscription.Dispose();
    ```

=== "Java"

    Dispose the subscription:

    ```java
    Disposable subscription = events.getObservable()
        .subscribe(x -> System.out.println(x.getType()));

    // ...

    subscription.dispose();
    ```

=== "Kotlin"

    Dispose the subscription:

    ```kotlin
    val subscription = events.getObservable()
        .subscribe { println(it.type) }

    // ...

    subscription.dispose()
    ```

=== "Rust"

    `break` out of the loop or drop the stream. This cancels the request or the wait between polls. To stop a stream from somewhere else, combine it with a future that signals the end, using `take_until()` from [futures-util](https://docs.rs/futures-util):

    ```rust
    use futures_util::{StreamExt, TryStreamExt};
    use std::pin::pin;

    let timeout = tokio::time::sleep(Duration::from_secs(60));

    let mut stream = pin!(events.stream().take_until(timeout));
    while let Some(x) = stream.try_next().await? {
        println!("{}", x.r#type);
    }
    ```

    A stream also ends after the first error it returns.

=== "TypeScript"

    `break` out of the loop. To stop a stream from somewhere else, pass an `AbortSignal` to `stream()`. For a streaming collection, the signal is the second argument, after the start index:

    ```typescript
    const controller = new AbortController();
    setTimeout(() => controller.abort(), 60_000);

    for await (const x of events.stream(controller.signal)) {
        console.log(x.type);
    }
    ```

    Aborting ends the loop normally rather than throwing. A polling endpoint is the exception while a request is in flight: aborting it then throws the `AbortError` from `fetch`.

## Choosing an endpoint

|                         | Polling                         | Streaming collection           | SSE                            | Streaming                      |
| ----------------------- | ------------------------------- | ------------------------------ | ------------------------------ | ------------------------------ |
| **Delivers**            | changed states of one resource  | new elements of a collection   | events                         | entities                       |
| **Transport**           | repeated `GET`                  | repeated `GET` with `Range`    | one long-lived `GET`           | one long-lived `GET`           |
| **Server requirements** | none                            | range requests                 | SSE output                     | line-separated output          |
| **Delay**               | up to one polling interval      | up to one polling interval     | immediate                      | immediate                      |
| **Resuming**            | not needed                      | by start index                 | by `Last-Event-ID`             | not supported                  |
| **Good for**            | job status, slow-changing state | logs, feeds, message histories | notifications, live dashboards | simple feeds you don't control |

As a rule of thumb: use polling if you cannot change the server, a streaming collection if the data is a list that only grows and clients need to catch up on what they missed, and SSE if updates must arrive immediately.

Long-lived connections need some care in your infrastructure: proxies and load balancers may close idle connections or buffer responses. The SSE endpoint reconnects for you, but disable response buffering on the server side for streamed responses such as `text/event-stream`.

The [Live updates](../../tutorials/live-updates.md) tutorial uses polling, a streaming collection and SSE for different parts of one API.
