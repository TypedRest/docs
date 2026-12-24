# Testing endpoints

To verify that your TypedRest endpoint configuration issues the correct HTTP requests and correctly deserializes responses, use a mock HTTP server. This lets you write fast, deterministic tests without a running API server.

Most of what an endpoint does comes from TypedRest and is tested there. What is specific to your client is its structure: does each child endpoint point to the right URI and use the right endpoint type? One test per child endpoint is usually enough. You don't need to test every method of every endpoint.

## Verifying requests

=== "C#"

    Install [RichardSzalay.MockHttp](https://github.com/richardszalay/mockhttp) to intercept `HttpClient` calls:

    ```
    dotnet add package RichardSzalay.MockHttp
    ```

    Inject a `MockHttpMessageHandler` into `HttpClient` and pass it to your entry endpoint:

    ```csharp
    var mock = new MockHttpMessageHandler();
    var client = new EntryEndpoint(new HttpClient(mock), new Uri("http://localhost/"));
    var endpoint = new ElementEndpoint<Contact>(client, "contacts/1");

    mock.Expect(HttpMethod.Get, "http://localhost/contacts/1")
        .Respond("application/json", """{"name":"Smith"}""");

    var contact = await endpoint.ReadAsync();
    Assert.Equal("Smith", contact.Name);

    mock.VerifyNoOutstandingExpectation();
    ```

    To verify a request body, use `.WithContent()`:

    ```csharp
    mock.Expect(HttpMethod.Put, "http://localhost/contacts/1")
        .WithContent("""{"name":"Smith"}""")
        .Respond("application/json", """{"name":"Smith"}""");

    await endpoint.SetAsync(new Contact { Name = "Smith" });
    ```

=== "Java"

    Install [MockWebServer](https://github.com/square/okhttp/tree/master/mockwebserver) and point your entry endpoint at the mock server's URL:

    ```java
    MockWebServer server = new MockWebServer();

    EntryEndpoint client = new EntryEndpoint(server.url("/").uri(), (HttpCredentials) null, new JacksonJsonSerializer());
    ElementEndpoint<Contact> endpoint = new ElementEndpointImpl<>(client, "contacts/1", Contact.class);

    server.enqueue(new MockResponse()
        .setBody("{\"name\":\"Smith\"}")
        .addHeader("Content-Type", "application/json"));

    Contact contact = endpoint.read();
    assertEquals("Smith", contact.getName());

    RecordedRequest request = server.takeRequest();
    assertEquals("GET", request.getMethod());
    assertEquals("/contacts/1", request.getPath());

    server.close();
    ```

    To verify a request body:

    ```java
    server.enqueue(new MockResponse()
        .setBody("{\"name\":\"Smith\"}")
        .addHeader("Content-Type", "application/json"));

    endpoint.set(new Contact("Smith"));

    RecordedRequest request = server.takeRequest();
    assertEquals("PUT", request.getMethod());
    assertEquals("{\"name\":\"Smith\"}", request.getBody().readUtf8());
    ```

=== "Kotlin"

    Install [MockWebServer](https://github.com/square/okhttp/tree/master/mockwebserver) and point your entry endpoint at the mock server's URL:

    ```kotlin
    val server = MockWebServer()

    val client = EntryEndpoint(server.url("/").toUri())
    val endpoint = ElementEndpointImpl<Contact>(client, "contacts/1")

    server.enqueue(MockResponse()
        .setBody("""{"name":"Smith"}""")
        .addHeader("Content-Type", "application/json"))

    val contact = endpoint.read()
    assertEquals("Smith", contact.name)

    val request = server.takeRequest()
    assertEquals("GET", request.method)
    assertEquals("/contacts/1", request.path)

    server.close()
    ```

    To verify a request body:

    ```kotlin
    server.enqueue(MockResponse()
        .setBody("""{"name":"Smith"}""")
        .addHeader("Content-Type", "application/json"))

    endpoint.set(Contact("Smith"))

    val request = server.takeRequest()
    assertEquals("PUT", request.method)
    assertEquals("""{"name":"Smith"}""", request.body.readUtf8())
    ```

=== "Rust"

    Install [wiremock](https://docs.rs/wiremock), which runs a mock HTTP server:

    ```bash
    cargo add --dev wiremock serde_json
    cargo add --dev tokio --features macros,rt-multi-thread
    ```

    Point your entry endpoint at the mock server's URI:

    ```rust
    use serde_json::json;
    use typedrest::{ElementEndpoint, EntryEndpoint};
    use wiremock::{Mock, MockServer, ResponseTemplate, matchers::{body_json, method, path}};

    #[tokio::test]
    async fn reads_contact() {
        let server = MockServer::start().await;
        let client = EntryEndpoint::new(&server.uri()).unwrap();
        let endpoint = ElementEndpoint::<Contact>::new(&client, "contacts/1");

        Mock::given(method("GET"))
            .and(path("/contacts/1"))
            .respond_with(ResponseTemplate::new(200).set_body_json(json!({ "name": "Smith" })))
            .mount(&server)
            .await;

        let contact = endpoint.read().await.unwrap();
        assert_eq!(contact.name, "Smith");
    }
    ```

    The server answers requests that match no mock with `404 Not Found`. To verify a request body, use `body_json()`. `expect(1)` makes the test fail if the request was not sent exactly once:

    ```rust
    #[tokio::test]
    async fn sets_contact() {
        let server = MockServer::start().await;
        let client = EntryEndpoint::new(&server.uri()).unwrap();
        let endpoint = ElementEndpoint::<Contact>::new(&client, "contacts/1");

        Mock::given(method("PUT"))
            .and(path("/contacts/1"))
            .and(body_json(json!({ "name": "Smith" })))
            .respond_with(ResponseTemplate::new(204))
            .expect(1)
            .mount(&server)
            .await;

        endpoint.set(&Contact { name: "Smith".into(), ..Default::default() }).await.unwrap();
    }
    ```

    [Sample-Rust](https://github.com/TypedRest/Sample-Rust) has a complete set of tests like this for its client.

=== "TypeScript"

    Install [Vitest](https://vitest.dev/) and [vitest-fetch-mock](https://github.com/IanVS/vitest-fetch-mock) to intercept `fetch` calls:

    ```bash
    npm install --save-dev vitest vitest-fetch-mock
    ```

    Replace `fetch` with a mock in a setup file. This also makes the mock available as the global `fetchMock`:

    ```typescript title="vitest.setup.ts"
    import createFetchMock from "vitest-fetch-mock";
    import { vi } from "vitest";

    createFetchMock(vi).enableMocks();
    ```

    Register the setup file in your Vitest config, and reset all mocks between tests. `fetchMock.resetMocks()` alone does not clear responses queued with `mockOnceIf()`, so a response a test did not use would otherwise be served to the next test:

    ```typescript title="vitest.config.mts"
    import { defineConfig } from "vitest/config";

    export default defineConfig({
        test: {
            setupFiles: ["./vitest.setup.ts"],
            mockReset: true
        }
    });
    ```

    Use `mockOnceIf` to queue a response for a specific URL:

    ```typescript
    import { beforeEach, expect, test } from "vitest";
    import { EntryEndpoint } from "typedrest/endpoints";
    import { ElementEndpoint } from "typedrest/endpoints/generic";

    let endpoint: ElementEndpoint<Contact>;

    beforeEach(() => {
        const client = new EntryEndpoint(new URL("http://localhost/"));
        endpoint = new ElementEndpoint<Contact>(client, "contacts/1");
    });

    test("reads contact", async () => {
        fetchMock.mockOnceIf(
            "http://localhost/contacts/1",
            '{"name":"Smith"}',
            { headers: { "Content-Type": "application/json" } }
        );

        const contact = await endpoint.read();

        expect(contact.name).toBe("Smith");
    });
    ```

    To verify the method and body of a request, pass a predicate and a function that checks the request before returning the response:

    ```typescript
    test("sets contact", async () => {
        fetchMock.mockOnceIf(
            req => req.method === "PUT" && req.url === "http://localhost/contacts/1",
            async req => {
                expect(await req.text()).toBe('{"name":"Smith"}');
                return { body: '{"name":"Smith"}', headers: { "Content-Type": "application/json" } };
            }
        );

        await endpoint.set({ name: "Smith" });
    });
    ```

    [Sample-TypeScript](https://github.com/TypedRest/Sample-TypeScript) has a complete set of tests like this for its client.

## Testing error responses

A mock server is also the easiest way to produce error responses that are hard to cause with a real API. Respond with an error status and check that TypedRest [maps it](../error-handling/index.md) to the expected exception:

=== "C#"

    ```csharp
    mock.Expect(HttpMethod.Get, "http://localhost/contacts/1")
        .Respond(HttpStatusCode.NotFound);

    await Assert.ThrowsAsync<KeyNotFoundException>(() => endpoint.ReadAsync());
    ```

=== "Java"

    ```java
    server.enqueue(new MockResponse().setResponseCode(404));

    assertThrows(NotFoundException.class, endpoint::read);
    ```

=== "Kotlin"

    ```kotlin
    server.enqueue(MockResponse().setResponseCode(404))

    assertThrows<NotFoundException> { endpoint.read() }
    ```

=== "Rust"

    ```rust
    use typedrest::Error;

    #[tokio::test]
    async fn reports_missing_contact() {
        let server = MockServer::start().await;
        let client = EntryEndpoint::new(&server.uri()).unwrap();
        let endpoint = ElementEndpoint::<Contact>::new(&client, "contacts/1");

        Mock::given(path("/contacts/1")).respond_with(ResponseTemplate::new(404)).mount(&server).await;

        assert!(matches!(endpoint.read().await, Err(Error::NotFound(_))));
    }
    ```

=== "TypeScript"

    ```typescript
    import { NotFoundError } from "typedrest/errors";

    test("reports missing contact", async () => {
        fetchMock.mockOnceIf("http://localhost/contacts/1", { status: 404 });

        await expect(endpoint.read()).rejects.toBeInstanceOf(NotFoundError);
    });
    ```

The same approach tests how your application reacts to `401`, `403` or `500` responses, or to a `412 Precondition Failed` after a write with an outdated ETag (see [Optimistic concurrency](../tutorials/concurrency.md)).
