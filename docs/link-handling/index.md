# Link handling

TypedRest supports a variety of different ways to establish links between [endpoints](../endpoints/index.md):

- [Hard-coded relative URIs](relative-uris.md)
- [URI templates](uri-templates.md) for dynamic URL construction
- [Links via HTTP Link Header](link-header.md) transmitted in response headers
- [Links encoded in resources via HAL](hal.md) for hypermedia-driven APIs

## Link resolution

All endpoints provide methods for resolving links:

=== "C#"

    ```csharp
    // Resolves all links with a specific relation type.
    IReadOnlyList<(Uri uri, string? title)> GetLinks(string rel);

    // Resolves a single link with a specific relation type.
    Uri Link(string rel);

    // Resolves a link template with a specific relation type.
    Uri LinkTemplate(string rel, IDictionary<string, object> variables);
    ```

    These methods use the endpoint's [cached links](#link-caching). On cache miss, they perform a lazy lookup using HTTP `HEAD`.

=== "Java"

    ```java
    // Resolves all links with a specific relation type.
    List<Pair<URI, String>> getLinks(String rel);

    // Resolves a single link with a specific relation type.
    URI link(String rel);

    // Resolves a link template with a specific relation type.
    URI linkTemplate(String rel, Map<String, Object> variables);
    ```

    These methods use the endpoint's [cached links](#link-caching). On cache miss, they perform a lazy lookup using HTTP `HEAD`.

=== "Kotlin"

    ```kotlin
    // Resolves all links with a specific relation type.
    fun getLinks(rel: String): List<Pair<URI, String?>>

    // Resolves a single link with a specific relation type.
    fun link(rel: String): URI

    // Resolves a link template with a specific relation type.
    fun linkTemplate(rel: String, variables: Map<String, Any>): URI
    ```

    These methods use the endpoint's [cached links](#link-caching). On cache miss, they perform a lazy lookup using HTTP `HEAD`.

=== "Rust"

    ```rust
    // Resolves all links with a specific relation type.
    fn links(&self, rel: &str) -> Vec<ResolvedLink>;

    // Resolves a single link with a specific relation type.
    async fn link(&self, rel: &str) -> Result<Url>;

    // Resolves a link template with a specific relation type.
    async fn link_template(&self, rel: &str, variables: &[(&str, &str)]) -> Result<Url>;
    ```

    These methods use the endpoint's [cached links](#link-caching). On cache miss, `link()` and `link_template()` perform a lazy lookup using HTTP `HEAD` and return `Error::NotFound` if the server does not provide the link then either. `links()` never sends a request and returns an empty list instead.

=== "TypeScript"

    ```typescript
    // Resolves all links with a specific relation type.
    getLinks(rel: string): { uri: URL; title?: string; }[];

    // Resolves a single link with a specific relation type.
    link(rel: string): URL;

    // Resolves a link template with a specific relation type.
    linkTemplate(rel: string, variables: { [key: string]: any; }): URL;
    ```

    These methods use the endpoint's [cached links](#link-caching). They throw a `NotFoundError` on a cache miss, so send a request to the endpoint first.

## Link caching

Each endpoint caches the links from its responses:

- If a response contains any links, they replace the cached links.
- If a `GET` request returns `200 OK` or `204 No Content` without links, the cached links are cleared, since the resource no longer has any.
- Otherwise the cached links stay as they are. This covers responses to other methods (e.g., `OPTIONS`, `PUT` or `DELETE`) that carry no links.

Two kinds of responses never change the cached links, even if they contain links:

- `304 Not Modified`, since the cached response is still current.
- Creating an element in a [collection](../endpoints/generic/collection.md), since links in that response describe the new element rather than the collection. They are ignored; the returned element endpoint gets its links from its own responses.
