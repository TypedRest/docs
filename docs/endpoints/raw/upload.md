# Upload endpoint

Endpoint that accepts binary uploads.

| Method | Input       | Result | HTTP Verb | Description                   |
| ------ | ----------- | ------ | --------- | ----------------------------- |
| Upload | Binary data | -      | `POST`    | Uploads data to the endpoint. |

## Usage

=== "C#"

    ```csharp
    var attachments = new UploadEndpoint(client, "issues/456/attachments");

    // Upload from a file
    await attachments.UploadFromAsync("document.pdf");

    // Or upload from a stream
    using var fileStream = File.OpenRead("document.pdf");
    await attachments.UploadFromAsync(fileStream, mimeType: "application/pdf");
    ```

=== "Java"

    ```java
    UploadEndpoint attachments = new UploadEndpointImpl(client, "issues/456/attachments", null); // raw body, no form field

    // Upload from a file
    attachments.uploadFrom("document.pdf", null); // no MIME type

    // Or upload from a stream
    try (InputStream fileStream = new FileInputStream("document.pdf")) {
        attachments.uploadFrom(fileStream, "document.pdf", "application/pdf");
    }
    ```

=== "Kotlin"

    ```kotlin
    val attachments = UploadEndpointImpl(client, "issues/456/attachments")

    // Upload from a file
    attachments.uploadFrom("document.pdf")

    // Or upload from a stream
    FileInputStream("document.pdf").use { fileStream ->
        attachments.uploadFrom(fileStream, mimeType = "application/pdf")
    }
    ```

=== "Rust"

    ```rust
    let attachments = UploadEndpoint::new(&client, "issues/456/attachments");

    // Upload from memory
    let data = tokio::fs::read("document.pdf").await?;
    attachments.upload_from(data, None, Some("application/pdf")).await?;

    // Or upload from a file without loading all of it into memory
    let file = tokio::fs::File::open("document.pdf").await?;
    attachments.upload_from(Body::wrap_stream(ReaderStream::new(file)), None, Some("application/pdf")).await?;
    ```

    `Body` is `typedrest::reqwest::Body` and `ReaderStream` is from the [tokio-util](https://docs.rs/tokio-util) crate.

    To upload a multipart form instead of a raw body, enable the `multipart` feature of `typedrest` and specify the name of the form field. The second parameter of `upload_from()` is the file name to put in the form:

    ```rust
    let attachments = UploadEndpoint::new(&client, "issues/456/attachments").with_form_field("file");
    attachments.upload_from(data, Some("document.pdf"), Some("application/pdf")).await?;
    ```

=== "TypeScript"

    ```typescript
    const attachments = new UploadEndpoint(client, "issues/456/attachments");

    // Upload from a file
    const file = new File([data], "document.pdf", { type: "application/pdf" });
    await attachments.uploadFrom(file);

    // Or upload from a stream
    const blob = new Blob([data], { type: "application/pdf" });
    await attachments.uploadFrom(blob);
    ```
