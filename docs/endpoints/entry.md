# Entry endpoint

Represent the top-level URI of an API. Used to address the various resources of the API.

The constructor of the entry endpoint requires you to specify the APIs root URL. It also provides optional parameters to override the default HTTP client, JSON serializer, [error handler](../error-handling/index.md) and [link handler](../link-handling/index.md).

## Usage

=== "C#"

    ```csharp
    // Create an entry endpoint
    var client = new EntryEndpoint(new Uri("http://example.com/api/"));

    // Create child endpoint
    var contacts = new CollectionEndpoint<Contact>(client, "contacts");
    ```

=== "Java"

    ```java
    // Create an entry endpoint
    EntryEndpoint client = new EntryEndpoint(URI.create("http://example.com/api/"));

    // Create child endpoint
    CollectionEndpoint<Contact> contacts = new CollectionEndpointImpl<>(client, "contacts", Contact.class);
    ```

=== "Kotlin"

    ```kotlin
    // Create an entry endpoint
    val client = EntryEndpoint(URI.create("http://example.com/api/"))

    // Create child endpoint
    val contacts = CollectionEndpointImpl<Contact>(client, "contacts")
    ```

=== "Rust"

    ```rust
    // Create an entry endpoint
    let client = EntryEndpoint::new("http://example.com/api/")?;

    // Create child endpoint
    let contacts: CollectionEndpoint<Contact> = CollectionEndpoint::new(&client, "contacts");
    ```

    To set any of the optional parameters, use `EntryEndpoint::builder()` instead of `EntryEndpoint::new()`.

=== "TypeScript"

    ```typescript
    // Create an entry endpoint
    const client = new EntryEndpoint(new URL("http://example.com/api/"));

    // Create child endpoint
    const contacts = new CollectionEndpoint<Contact>(client, "contacts");
    ```

## HTTP client

Every endpoint sends its requests through the HTTP client of the entry endpoint it was created from. Configure that HTTP client, for example with a timeout or default headers, and the configuration applies to every request of the client.

=== "C#"

    Pass your own `HttpClient`, or change the one the entry endpoint created via its `HttpClient` property:

    ```csharp
    var client = new EntryEndpoint(new HttpClient { Timeout = TimeSpan.FromSeconds(30) }, new Uri("http://example.com/api/"));
    client.HttpClient.DefaultRequestHeaders.Add("X-Api-Key", apiKey);
    ```

    If you omit the URI, the `HttpClient`'s `BaseAddress` is used instead. In applications that use `IServiceCollection`, let `IHttpClientFactory` create the `HttpClient`; see [Dependency injection](../setup/dotnet.md#dependency-injection).

=== "Java"

    TypedRest for the JVM uses [OkHttp](https://square.github.io/okhttp/). Pass a configured `OkHttpClient`, and add headers with an interceptor:

    ```java
    OkHttpClient httpClient = new OkHttpClient.Builder()
        .connectTimeout(Duration.ofSeconds(30))
        .addInterceptor(chain -> chain.proceed(chain.request().newBuilder()
            .header("X-Api-Key", apiKey)
            .build()))
        .build();
    EntryEndpoint client = new EntryEndpoint(URI.create("http://example.com/api/"), httpClient, new JacksonJsonSerializer());
    ```

    If you use [streaming or SSE endpoints](reactive/index.md), avoid `callTimeout()`: it limits the entire call, including reading the response body, so it cuts off long-lived streams. `readTimeout()` (10 seconds by default) limits the time between two reads, so a stream that stays silent for longer is cut off as well.

=== "Kotlin"

    TypedRest for the JVM uses [OkHttp](https://square.github.io/okhttp/). Pass a configured `OkHttpClient`, and add headers with an interceptor:

    ```kotlin
    val httpClient = OkHttpClient.Builder()
        .connectTimeout(Duration.ofSeconds(30))
        .addInterceptor { chain ->
            chain.proceed(chain.request().newBuilder()
                .header("X-Api-Key", apiKey)
                .build())
        }
        .build()
    val client = EntryEndpoint(URI.create("http://example.com/api/"), httpClient)
    ```

    If you use [streaming or SSE endpoints](reactive/index.md), avoid `callTimeout()`: it limits the entire call, including reading the response body, so it cuts off long-lived streams. `readTimeout()` (10 seconds by default) limits the time between two reads, so a stream that stays silent for longer is cut off as well.

=== "Rust"

    TypedRest for Rust uses [reqwest](https://docs.rs/reqwest) and re-exports it as `typedrest::reqwest`. Pass a configured `reqwest::Client` to the builder:

    ```rust
    use typedrest::reqwest::{self, header::{HeaderMap, HeaderValue}};

    let mut headers = HeaderMap::new();
    headers.insert("X-Api-Key", HeaderValue::from_str(api_key)?);

    let http_client = reqwest::Client::builder()
        .connect_timeout(Duration::from_secs(30))
        .default_headers(headers)
        .build()?;
    let client = EntryEndpoint::builder("http://example.com/api/").http_client(http_client).build()?;
    ```

    reqwest has no timeouts by default. If you use [streaming or SSE endpoints](reactive/index.md), avoid `timeout()`: it limits the entire call, including reading the response body, so it cuts off long-lived streams. `read_timeout()` limits the time between two reads instead.

    To change how requests are sent, pass your own implementation of the `HttpClient` trait. With the `middleware` feature, you can also pass a `ClientWithMiddleware` from [reqwest-middleware](https://docs.rs/reqwest-middleware).

=== "TypeScript"

    Set default headers on the entry endpoint's `httpClient`:

    ```typescript
    const client = new EntryEndpoint(new URL("http://example.com/api/"));
    client.httpClient.defaultHeaders.set("X-Api-Key", apiKey);
    ```

    To change how requests are sent, pass your own implementation of `HttpClient` as the fifth constructor argument. Derive decorators from `DelegatingHttpClient`, which passes requests and `defaultHeaders` on to an inner client (a `FetchHttpClient` by default), so headers such as `Accept` keep working.

Default headers apply to every request. To add headers to individual calls, or to capture the raw responses behind a call, see [Intercepting requests](../tutorials/intercepting-requests.md).

## Authentication

Since all requests go through the entry endpoint's HTTP client, authentication is configured there too.

### HTTP Basic authentication

=== "C#"

    ```csharp
    var client = new EntryEndpoint(new Uri("https://example.com/api/"), new NetworkCredential("alice", "secret"));
    ```

=== "Java"

    ```java
    EntryEndpoint client = new EntryEndpoint(URI.create("https://example.com/api/"), new HttpCredentials("alice", "secret"), new JacksonJsonSerializer());
    ```

=== "Kotlin"

    ```kotlin
    val client = EntryEndpoint(URI.create("https://example.com/api/"), HttpCredentials("alice", "secret"))
    ```

=== "Rust"

    ```rust
    let client = EntryEndpoint::builder("https://example.com/api/").basic_auth("alice", "secret").build()?;
    ```

=== "TypeScript"

    ```typescript
    const client = new EntryEndpoint(new URL("https://example.com/api/"));
    client.httpClient.defaultHeaders.set("Authorization", `Basic ${btoa("alice:secret")}`);
    ```

### API keys and bearer tokens

Send a fixed key or token as a [default header](#http-client), for example `Authorization: Bearer ...` or `X-Api-Key: ...`.

### OAuth 2.0

Tokens from an OAuth 2.0 identity server expire, so the client has to request them, reuse them while they are valid and renew them.

=== "C#"

    The [TypedRest.OAuth](../setup/dotnet.md#oauth-20) package does this for the client credentials flow.

=== "Java"

    Add the token with an OkHttp interceptor; the [Authentication](../tutorials/authentication.md#oauth-20-tokens-that-expire) tutorial shows the details.

=== "Kotlin"

    Add the token with an OkHttp interceptor; the [Authentication](../tutorials/authentication.md#oauth-20-tokens-that-expire) tutorial shows the details.

=== "Rust"

    Add the token with your own implementation of the `HttpClient` trait; the [Authentication](../tutorials/authentication.md#oauth-20-tokens-that-expire) tutorial shows the details.

=== "TypeScript"

    Add the token with an `HttpClient` derived from `DelegatingHttpClient`; the [Authentication](../tutorials/authentication.md#oauth-20-tokens-that-expire) tutorial shows the details.

A rejected request throws an `AuthenticationException`/`AuthenticationError` (`401`) or an authorization exception (`403`). In Rust, it returns `Error::Authentication` or `Error::Authorization` instead. See [Exception mapping](../error-handling/index.md).
