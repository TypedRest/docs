# Intercepting requests

Endpoint methods send HTTP requests for you, so you never see the requests or the responses behind them. That becomes a challenge when you need to:

- add a header to a single call, such as a correlation ID,
- log the raw responses, for example for an audit log, or
- refresh an expired OAuth token and retry.

Endpoint methods have no parameters for this. Instead, you add an **interceptor** to the entry endpoint's HTTP client. An interceptor sees each request before it is sent and each response before TypedRest processes it. Each language has its own kind of interceptor:

| Language      | Interceptor                |
|---------------|----------------------------|
| C#            | `DelegatingHandler`        |
| Java / Kotlin | OkHttp `Interceptor`       |
| Rust          | `HttpClient` implementation |
| TypeScript    | `DelegatingHttpClient`     |

This tutorial shows two interceptors:

- [Per-call headers](#per-call-headers) uses the **request context** interceptor built into TypedRest.
- [Capture responses](#capture-responses) shows how to write your **own interceptor**.

The [authentication tutorial](authentication.md#oauth-20-tokens-that-expire) shows a third one, which refreshes OAuth tokens.

## Per-call headers

Endpoint methods have no parameter for HTTP headers. You can set [default headers](../endpoints/entry.md#http-client) on the HTTP client, but those apply to every request. Some headers belong to a single call, though, such as a correlation ID taken from the incoming request in a web service, or an idempotency key.

The request context covers these. You register its interceptor on the HTTP client once. Then you set a context around one or more calls, and the interceptor adds the context's headers to every request sent while it is active.

!!! tip "Distributed tracing"
    For W3C Trace Context (`traceparent`), you may not need a request context at all. In .NET, `HttpClient` sends `traceparent` for the current `Activity`, and TypedRest starts an `Activity` for each endpoint call (source name `TypedRest`). On the JVM and in TypeScript, the OpenTelemetry instrumentation for OkHttp and `fetch` does the same. In Rust, use [reqwest-tracing](https://docs.rs/reqwest-tracing) with the `middleware` feature of `typedrest`. Use a request context for headers that tracing does not cover.

### Register the request context interceptor

=== "C#"

    Wrap the `HttpClient`'s handler in a `RequestContextHandler`:

    ```csharp
    var client = new AddressBookClient(
        new HttpClient(new RequestContextHandler(new HttpClientHandler())) { BaseAddress = new Uri("https://example.com/api/") });
    ```

    With [dependency injection](dependency-injection.md), call `.AddRequestContext()` instead:

    ```csharp
    builder.Services.AddTypedRest<AddressBookClient>(new Uri("https://example.com/api/"))
        .AddRequestContext();
    ```

=== "Java"

    Add a `RequestContextInterceptor` to the `OkHttpClient`:

    ```java
    OkHttpClient httpClient = new OkHttpClient.Builder()
        .addInterceptor(new RequestContextInterceptor())
        .build();
    AddressBookClient client = new AddressBookClient(URI.create("https://example.com/api/"), httpClient);
    ```

=== "Kotlin"

    `withRequestContext()` returns a copy of an `OkHttpClient` with a `RequestContextInterceptor` added:

    ```kotlin
    val client = AddressBookClient(URI.create("https://example.com/api/"), OkHttpClient().withRequestContext())
    ```

=== "Rust"

    Wrap the HTTP client in a `RequestContextHttpClient`:

    ```rust
    use typedrest::{EntryEndpoint, RequestContextHttpClient, reqwest};

    let client: AddressBookClient = EntryEndpoint::builder("https://example.com/api/")
        .http_client(RequestContextHttpClient::new(reqwest::Client::new()))
        .build()?
        .into();
    ```

    This requires your client to implement `From<EntryEndpoint>`, as shown in [Authentication](authentication.md#http-basic-authentication).

=== "TypeScript"

    Wrap the HTTP client in a `RequestContextHttpClient`. It needs a place to look up the current context, which depends on where your code runs.

    On servers (Node.js, Bun, Deno, Cloudflare Workers with Node.js compatibility), use `asyncLocalRequestContext`, which is based on `AsyncLocalStorage`:

    ```typescript
    import { RequestContextHttpClient } from "typedrest/http";
    import { asyncLocalRequestContext } from "typedrest/node";

    // The HTTP client is the fifth argument of the entry endpoint constructor
    const client = new AddressBookClient(
        new URL("https://example.com/api/"), undefined, undefined, undefined,
        new RequestContextHttpClient(asyncLocalRequestContext));
    ```

    `typedrest/node` is a separate entry point, so browser bundles do not pull in `node:async_hooks`.

    Browsers have no equivalent of `AsyncLocalStorage` yet, so they cannot carry a context across `await`. Use `FixedRequestContextStorage` instead, which applies the same context to every request of one HTTP client. Create a client for each context, for example for each user action:

    ```typescript
    import { FixedRequestContextStorage, RequestContextHttpClient } from "typedrest/http";

    function clientFor(correlationId: string) {
        return new AddressBookClient(
            new URL("https://example.com/api/"), undefined, undefined, undefined,
            new RequestContextHttpClient(new FixedRequestContextStorage({ headers: { "X-Correlation-Id": correlationId } })));
    }
    ```

    Creating endpoints sends no requests, but each client has its own caches for links and [ETags](concurrency.md). Reuse a client for as long as its context stays the same. In browsers, skip the next step: the context is already set.

### Set a context for a call

=== "C#"

    `RequestContext.Begin()` makes a context current until the returned scope is disposed:

    ```csharp
    using (RequestContext.Begin(new() { Headers = { ["X-Correlation-Id"] = correlationId } }))
    {
        var contact = await client.Contacts["1337"].ReadAsync();
        await client.Contacts["1337"].Note.SetAsync(new Note { Content = "Call back on Monday" });
    }
    ```

    The context is stored in an `AsyncLocal`, so it flows across `await` and into tasks started inside the scope. That includes requests TypedRest sends in the background, such as lazy link lookups and reconnects of [Server-Sent Events](../endpoints/reactive/sse.md).

=== "Java"

    `RequestContext.use()` makes a context current while a `Callable` runs:

    ```java
    Contact contact = RequestContext.use(
        new RequestContext(Map.of("X-Correlation-Id", correlationId)),
        () -> client.getContacts().get("1337").read());
    ```

    The context is stored in a `ThreadLocal`, so it applies only to requests sent on the thread that called `use()`.

    !!! warning "Reactive endpoints"
        The endpoints in `typedrest-reactive` (polling, streaming, Server-Sent Events) send their requests on RxJava's I/O scheduler, so they do not see the context.

=== "Kotlin"

    `RequestContext.use()` makes a context current while a block runs:

    ```kotlin
    val contact = RequestContext.use(RequestContext(headers = mapOf("X-Correlation-Id" to correlationId))) {
        client.contacts["1337"].read()
    }
    ```

    The context is stored in a `ThreadLocal`, so it applies only to requests sent on the thread that called `use()`.

    !!! warning "Reactive endpoints and coroutines"
        The endpoints in `typedrest-reactive` (polling, streaming, Server-Sent Events) send their requests on RxJava's I/O scheduler, so they do not see the context.

        In coroutines, call `use()` inside the coroutine, around the TypedRest calls, rather than around code that switches dispatchers. TypedRest's endpoint methods are blocking and the block passed to `use()` cannot suspend, so the context then stays on one thread.

=== "Rust"

    `RequestContext::scope()` makes a context current while a future runs:

    ```rust
    use typedrest::{RequestContext, reqwest::header::HeaderValue};

    let contact = RequestContext::new()
        .with_header("X-Correlation-Id", HeaderValue::from_str(correlation_id)?)
        .scope(async { client.contacts().get("1337")?.read().await })
        .await?;
    ```

    The context is stored in a Tokio task-local, so it applies to all requests sent while the future runs.

    !!! warning "Streams and spawned tasks"
        [Reactive endpoints](../endpoints/reactive/index.md) send their requests when their stream is consumed. Consume the stream inside the future you pass to `scope()`, rather than returning it from there.

        Tasks started with `tokio::spawn()` do not inherit the context. Pass it on by calling `scope()` on `RequestContext::current()` for the spawned future.

=== "TypeScript"

    `withRequestContext()` makes a context current while a function runs:

    ```typescript
    import { withRequestContext } from "typedrest/node";

    const contact = await withRequestContext(
        { headers: { "X-Correlation-Id": correlationId } },
        () => client.contacts.get("1337").read());
    ```

    `AsyncLocalStorage` carries the context into asynchronous work started inside the function. That includes reconnects of [Server-Sent Events](../endpoints/reactive/sse.md) started there.

## Capture responses

Sometimes you need the raw responses behind your calls, for example for an audit log. TypedRest has no built-in interceptor for this, so you write your own.

The interceptor is called for every response. It reads a copy of the body, so TypedRest still gets the whole body afterwards. Reading the body waits until all of it has arrived, though. That is why the examples only read JSON bodies and skip binary content such as blob downloads and streams such as `text/event-stream`.

### Write the interceptor

=== "C#"

    Derive from `DelegatingHandler`. Buffer the content before reading it, so it can be read again:

    ```csharp
    public class ResponseLoggingHandler(ILogger logger) : DelegatingHandler
    {
        protected override async Task<HttpResponseMessage> SendAsync(HttpRequestMessage request, CancellationToken cancellationToken)
        {
            var response = await base.SendAsync(request, cancellationToken);
            if (response.Content.Headers.ContentType?.MediaType is "application/json")
            {
                await response.Content.LoadIntoBufferAsync();
                logger.LogInformation("{Method} {Uri} returned {Status}: {Body}",
                    request.Method, request.RequestUri, (int)response.StatusCode, await response.Content.ReadAsStringAsync());
            }
            return response;
        }
    }
    ```

=== "Java"

    Implement an OkHttp `Interceptor`. `peekBody()` reads a copy of the body, up to a maximum number of bytes:

    ```java
    public class ResponseLoggingInterceptor implements Interceptor {
        private final Logger logger;

        public ResponseLoggingInterceptor(Logger logger) {
            this.logger = logger;
        }

        @Override
        public Response intercept(Chain chain) throws IOException {
            Request request = chain.request();
            Response response = chain.proceed(request);
            MediaType contentType = response.body().contentType();
            if (contentType != null && contentType.subtype().equals("json")) {
                logger.info("{} {} returned {}: {}",
                    request.method(), request.url(), response.code(), response.peekBody(64 * 1024).string());
            }
            return response;
        }
    }
    ```

=== "Kotlin"

    Implement an OkHttp `Interceptor`. `peekBody()` reads a copy of the body, up to a maximum number of bytes:

    ```kotlin
    class ResponseLoggingInterceptor(private val logger: Logger) : Interceptor {
        override fun intercept(chain: Interceptor.Chain): Response {
            val request = chain.request()
            val response = chain.proceed(request)
            if (response.body.contentType()?.subtype == "json") {
                logger.info("${request.method} ${request.url} returned ${response.code}: ${response.peekBody(64 * 1024).string()}")
            }
            return response
        }
    }
    ```

=== "Rust"

    Implement the `HttpClient` trait and pass requests on to an inner client. The body of a response can only be read once, so build a new response from it afterwards, using the [http](https://docs.rs/http) crate:

    ```rust
    use typedrest::{BoxError, HttpClient, http::BoxFuture, reqwest::{Request, Response, header::CONTENT_TYPE}};

    struct ResponseLoggingHttpClient<C>(C);

    impl<C: HttpClient> HttpClient for ResponseLoggingHttpClient<C> {
        fn execute(&self, request: Request) -> BoxFuture<'_, Result<Response, BoxError>> {
            Box::pin(async move {
                let (method, uri) = (request.method().clone(), request.url().clone());
                let response = self.0.execute(request).await?;

                let content_type = response.headers().get(CONTENT_TYPE);
                if !content_type.is_some_and(|x| x.as_bytes().starts_with(b"application/json")) {
                    return Ok(response);
                }

                let (status, headers) = (response.status(), response.headers().clone());
                let body = response.bytes().await?;
                println!("{method} {uri} returned {status}: {}", String::from_utf8_lossy(&body));

                let mut response = http::Response::new(body);
                *response.status_mut() = status;
                *response.headers_mut() = headers;
                Ok(response.into())
            })
        }
    }
    ```

    If you already use [reqwest-middleware](https://docs.rs/reqwest-middleware), enable the `middleware` feature of `typedrest`. You can then pass a `ClientWithMiddleware` as the HTTP client instead of implementing the trait yourself.

=== "TypeScript"

    Derive from `DelegatingHttpClient`. `clone()` gives you a copy of the response to read:

    ```typescript
    import { DelegatingHttpClient, HttpMethod } from "typedrest/http";

    class ResponseLoggingHttpClient extends DelegatingHttpClient {
        override async send(uri: URL, method: HttpMethod, signal?: AbortSignal, headers?: HeadersInit, body?: BodyInit) {
            const response = await super.send(uri, method, signal, headers, body);
            if (response.headers.get("Content-Type")?.split(";")[0] === "application/json")
                console.log(`${method} ${uri} returned ${response.status}: ${await response.clone().text()}`);
            return response;
        }
    }
    ```

### Register the interceptor

=== "C#"

    ```csharp
    var client = new AddressBookClient(
        new HttpClient(new ResponseLoggingHandler(logger) { InnerHandler = new HttpClientHandler() })
        {
            BaseAddress = new Uri("https://example.com/api/")
        });
    ```

    With [dependency injection](dependency-injection.md):

    ```csharp
    builder.Services.AddTypedRest<AddressBookClient>(new Uri("https://example.com/api/"))
        .AddHttpMessageHandler(sp => new ResponseLoggingHandler(sp.GetRequiredService<ILogger<ResponseLoggingHandler>>()));
    ```

=== "Java"

    ```java
    OkHttpClient httpClient = new OkHttpClient.Builder()
        .addInterceptor(new ResponseLoggingInterceptor(logger))
        .build();
    AddressBookClient client = new AddressBookClient(URI.create("https://example.com/api/"), httpClient);
    ```

=== "Kotlin"

    ```kotlin
    val httpClient = OkHttpClient.Builder()
        .addInterceptor(ResponseLoggingInterceptor(logger))
        .build()
    val client = AddressBookClient(URI.create("https://example.com/api/"), httpClient)
    ```

=== "Rust"

    ```rust
    let client: AddressBookClient = EntryEndpoint::builder("https://example.com/api/")
        .http_client(ResponseLoggingHttpClient(reqwest::Client::new()))
        .build()?
        .into();
    ```

=== "TypeScript"

    `DelegatingHttpClient` sends requests with a `FetchHttpClient` unless you pass another inner client:

    ```typescript
    const client = new AddressBookClient(
        new URL("https://example.com/api/"), undefined, undefined, undefined,
        new ResponseLoggingHttpClient());
    ```

### Combine with other interceptors

You can chain several interceptors on one client. The outermost interceptor sees each request first and each response last. To log requests including the headers the request context adds, put the request context interceptor outside the logging interceptor:

=== "C#"

    The handler you pass to `HttpClient` is the outermost one:

    ```csharp
    var client = new AddressBookClient(
        new HttpClient(new RequestContextHandler(new ResponseLoggingHandler(logger) { InnerHandler = new HttpClientHandler() }))
        {
            BaseAddress = new Uri("https://example.com/api/")
        });
    ```

    With [dependency injection](dependency-injection.md), handlers added first are outermost:

    ```csharp
    builder.Services.AddTypedRest<AddressBookClient>(new Uri("https://example.com/api/"))
        .AddRequestContext()
        .AddHttpMessageHandler(sp => new ResponseLoggingHandler(sp.GetRequiredService<ILogger<ResponseLoggingHandler>>()));
    ```

=== "Java"

    Interceptors added first are outermost:

    ```java
    OkHttpClient httpClient = new OkHttpClient.Builder()
        .addInterceptor(new RequestContextInterceptor())
        .addInterceptor(new ResponseLoggingInterceptor(logger))
        .build();
    ```

=== "Kotlin"

    Interceptors added first are outermost:

    ```kotlin
    val httpClient = OkHttpClient.Builder()
        .addInterceptor(RequestContextInterceptor())
        .addInterceptor(ResponseLoggingInterceptor(logger))
        .build()
    ```

=== "Rust"

    Pass the inner interceptor to the outer one:

    ```rust
    let client: AddressBookClient = EntryEndpoint::builder("https://example.com/api/")
        .http_client(RequestContextHttpClient::new(ResponseLoggingHttpClient(reqwest::Client::new())))
        .build()?
        .into();
    ```

=== "TypeScript"

    Pass the inner interceptor as the last constructor argument of the outer one:

    ```typescript
    const client = new AddressBookClient(
        new URL("https://example.com/api/"), undefined, undefined, undefined,
        new RequestContextHttpClient(asyncLocalRequestContext, new ResponseLoggingHttpClient()));
    ```

### Things to keep in mind

- **One call per HTTP request**, not per endpoint method. A single method can send several requests, for example a lazy `HEAD` request to look up a [link](../link-handling/index.md), or a `GET` followed by a `PUT` when you update an element with a callback.
- **Error responses pass through it too.** The interceptor runs before TypedRest turns a non-success status into an exception, so you can log the body the server sent along with the error.
- **Streaming endpoints that return JSON are read to the end.** If you use [streaming endpoints](../endpoints/reactive/index.md) with JSON content, give them an HTTP client without this interceptor, or check the request URI in the interceptor.
- **`304 Not Modified` has no body**, even if TypedRest then returns an entity from its [cache](concurrency.md).
- **Every call is logged**, not only those inside a request context. To log only some calls, keep a flag where the request context is kept (an `AsyncLocal` in .NET, a `ThreadLocal` on the JVM, a Tokio task-local in Rust, `AsyncLocalStorage` in Node.js) and check it in the interceptor.

!!! warning "Sensitive data"
    Response bodies can contain personal data, and headers can contain secrets such as session cookies. Redact them before writing them to a log.

## Next steps

- [Authentication](authentication.md#oauth-20-tokens-that-expire): an interceptor that adds OAuth tokens and refreshes them.
- [Testing your client](testing.md): test endpoints and the code that uses them.
- [Error handling](../error-handling/index.md): the exceptions TypedRest throws for error responses.
