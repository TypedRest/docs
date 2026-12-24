# Rust

## Getting started

### 1. Install the dependency

Add the [typedrest](https://crates.io/crates/typedrest) crate to your project, along with [serde](https://serde.rs/) for your entity types and the [Tokio](https://tokio.rs/) runtime:

```bash
cargo add typedrest
cargo add serde --features derive
cargo add tokio --features macros,rt-multi-thread
```

The minimum supported Rust version is 1.86.

### 2. Create an entry endpoint

Create an `EntryEndpoint` pointing at your API:

```rust
use typedrest::EntryEndpoint;

let client = EntryEndpoint::new("https://example.com/api/")?;
```

### 3. Define your client type

Wrap `EntryEndpoint` in a struct and expose your API's resources as methods. Implementing `Deref` lets you pass `self` as the parent of other endpoints:

```rust
use std::ops::Deref;
use typedrest::{CollectionEndpoint, EntryEndpoint, Result};

struct MyClient(EntryEndpoint);

impl MyClient {
    fn new(uri: &str) -> Result<Self> {
        Ok(Self(EntryEndpoint::new(uri)?))
    }

    fn contacts(&self) -> CollectionEndpoint<Contact> {
        CollectionEndpoint::new(self, "./contacts")
    }
}

impl Deref for MyClient {
    type Target = EntryEndpoint;

    fn deref(&self) -> &Self::Target {
        &self.0
    }
}
```

### 4. Use the client

Use your client to interact with the API:

```rust
let client = MyClient::new("https://example.com/api/")?;

// Read all contacts
let contacts: Vec<Contact> = client.contacts().read_all().await?;

// Create a new contact
let new_contact = client.contacts().create(&Contact { name: "Smith".into(), ..Default::default() }).await?.unwrap();

// Read a specific contact
let contact: Contact = new_contact.read().await?;
```

### 5. Next steps

- Read the [Introduction](../introduction.md) for the full conceptual walkthrough
- Explore all available [Endpoints](../endpoints/index.md) types
- Check out the [API documentation](https://docs.rs/typedrest) for detailed reference

## Custom endpoints

Rust has no inheritance. Where the documentation for other languages derives from an endpoint class, wrap the endpoint in a struct and implement these traits:

`Deref`
: Makes the methods of the wrapped endpoint available on your type. This also implements the `Endpoint` trait, so you can use your type as the parent of other endpoints.

`FromReferrer`
: Lets a [collection](../endpoints/generic/collection.md) or [indexer](../endpoints/generic/indexer.md) create your type for its elements. Other endpoints don't need it.

```rust
use std::ops::Deref;
use typedrest::{ElementEndpoint, Endpoint, FromReferrer, Url};

struct ContactEndpoint(ElementEndpoint<Contact>);

impl ContactEndpoint {
    fn note(&self) -> ElementEndpoint<Note> {
        ElementEndpoint::new(self, "./note")
    }
}

impl Deref for ContactEndpoint {
    type Target = ElementEndpoint<Contact>;

    fn deref(&self) -> &Self::Target {
        &self.0
    }
}

impl FromReferrer for ContactEndpoint {
    fn from_referrer(referrer: &impl Endpoint, uri: Url) -> Self {
        Self(ElementEndpoint::from_referrer(referrer, uri))
    }
}
```

Wrap `EndpointCore` for an endpoint that has children but no operations of its own. Its `send()` method also lets you send your own requests, for operations that no endpoint type covers.

## Features

| Feature          | Default | Enables                                                                                                  |
| ---------------- | ------- | -------------------------------------------------------------------------------------------------------- |
| `json`           | Yes     | [JSON serializer](../serializers/json.md), used when no serializer is specified                          |
| `reactive`       | Yes     | [Reactive endpoints](../endpoints/reactive/index.md)                                                     |
| `default-client` | Yes     | reqwest's default features, including TLS. Disable to choose a TLS backend through `reqwest`.            |
| `xml`            | No      | [XML serializer](../serializers/xml.md)                                                                  |
| `bson`           | No      | [BSON serializer](../serializers/bson.md)                                                                |
| `multipart`      | No      | Form uploads with [upload endpoints](../endpoints/raw/upload.md)                                         |
| `middleware`     | No      | Using a [reqwest-middleware](https://docs.rs/reqwest-middleware) client as the [HTTP client](../endpoints/entry.md#http-client) |

## See also

- [API documentation](https://docs.rs/typedrest)
- [GitHub repository](https://github.com/TypedRest/TypedRest-Rust)
- [Sample project](https://github.com/TypedRest/Sample-Rust)
