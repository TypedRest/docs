# Optimistic concurrency

Two people open the same contact. Alice changes the email address and saves. A moment later Bob, still looking at the old version, fixes a typo in the name and saves too. Bob's request replaces the whole contact, so Alice's new email address is silently lost.

HTTP solves this "lost update" problem with entity tags (ETags), and TypedRest uses them automatically if the server provides them. This tutorial shows what TypedRest does, how to handle conflicts, and what the server needs to do.

## How it works

1. When an [element endpoint](../endpoints/generic/element.md) reads an entity, the server includes an `ETag` header identifying that version of it, such as `"v7"`. The endpoint keeps the response along with the ETag.
2. When the same endpoint later sets (`PUT`) or deletes the entity, it sends `If-Match: "v7"`, meaning "only do this if the entity is still at version v7".
3. If someone else changed the entity in the meantime, the server answers `412 Precondition Failed` instead of applying the change, and TypedRest throws an exception.

The same ETag also saves bandwidth: reading the entity again with the same endpoint sends `If-None-Match: "v7"`, and if nothing changed the server answers `304 Not Modified` without a body. TypedRest then returns the entity it kept from before.

```
GET /contacts/1337                                →  200 OK, ETag: "v7"
PUT /contacts/1337, If-Match: "v7"  (Alice)       →  204 No Content
PUT /contacts/1337, If-Match: "v7"  (Bob)         →  412 Precondition Failed
```

## Detecting conflicts

The exception for `412 Precondition Failed` is:

| .NET                        | Java/Kotlin            | TypeScript         |
| --------------------------- | ---------------------- | ------------------ |
| `InvalidOperationException` | `ConcurrencyException` | `ConcurrencyError` |

The example below plays both Alice and Bob, using two endpoint objects for the same contact:

=== "C#"

    ```csharp
    var alice = client.Contacts["1337"];
    var bob = client.Contacts["1337"];

    var aliceCopy = await alice.ReadAsync(); // ETag "v7"
    var bobCopy = await bob.ReadAsync();     // ETag "v7"

    aliceCopy.Email = "smith@example.com";
    await alice.SetAsync(aliceCopy);         // If-Match: "v7", succeeds

    bobCopy.Name = "Smith";
    try
    {
        await bob.SetAsync(bobCopy);         // If-Match: "v7", fails
    }
    catch (InvalidOperationException)
    {
        Console.WriteLine("Someone else changed this contact. Please review their changes.");
    }
    ```

    In .NET the same exception type is used for both `409 Conflict` and `412 Precondition Failed`. Derive from `DefaultErrorHandler` and override `MapException` if you need a separate exception type for `412`, then pass your handler to the entry endpoint's constructor. Derive that type from `InvalidOperationException`, because `UpdateAsync` only retries on that exception.

=== "Java"

    ```java
    ContactEndpoint alice = client.getContacts().get("1337");
    ContactEndpoint bob = client.getContacts().get("1337");

    Contact aliceCopy = alice.read(); // ETag "v7"
    Contact bobCopy = bob.read();     // ETag "v7"

    aliceCopy.setEmail("smith@example.com");
    alice.set(aliceCopy);             // If-Match: "v7", succeeds

    bobCopy.setName("Smith");
    try {
        bob.set(bobCopy);             // If-Match: "v7", fails
    } catch (ConcurrencyException ex) {
        System.out.println("Someone else changed this contact. Please review their changes.");
    }
    ```

    `ConcurrencyException` derives from `ConflictException`, the exception type for `409 Conflict`, so catching `ConflictException` handles both.

=== "Kotlin"

    ```kotlin
    val alice = client.contacts["1337"]
    val bob = client.contacts["1337"]

    val aliceCopy = alice.read() // ETag "v7"
    val bobCopy = bob.read()     // ETag "v7"

    alice.set(aliceCopy.copy(email = "smith@example.com")) // If-Match: "v7", succeeds

    try {
        bob.set(bobCopy.copy(name = "Smith"))              // If-Match: "v7", fails
    } catch (ex: ConcurrencyException) {
        println("Someone else changed this contact. Please review their changes.")
    }
    ```

    `ConcurrencyException` derives from `ConflictException`, the exception type for `409 Conflict`, so catching `ConflictException` handles both.

=== "TypeScript"

    ```typescript
    import { ConcurrencyError } from "typedrest/errors";

    const alice = client.contacts.get("1337");
    const bob = client.contacts.get("1337");

    const aliceCopy = await alice.read(); // ETag "v7"
    const bobCopy = await bob.read();     // ETag "v7"

    aliceCopy.email = "smith@example.com";
    await alice.set(aliceCopy);           // If-Match: "v7", succeeds

    bobCopy.name = "Smith";
    try {
        await bob.set(bobCopy);           // If-Match: "v7", fails
    } catch (err) {
        if (err instanceof ConcurrencyError) console.log("Someone else changed this contact. Please review their changes.");
        else throw err;
    }
    ```

!!! warning "Keep the endpoint object"
    The ETag is stored in the endpoint object that did the read. This would send **no** `If-Match`:

    ```csharp
    var contact = await client.Contacts["1337"].ReadAsync();
    contact.Name = "Smith";
    await client.Contacts["1337"].SetAsync(contact); // a new endpoint object, which has never read anything
    ```

    Keep the endpoint in a variable for the whole read-modify-write cycle, as in the examples above.

## Saving again after a failure

An endpoint keeps its stored ETag until a set, merge or delete succeeds. A successful set then stores the new ETag if the server sends one; otherwise nothing is stored until the next read. A failed request changes nothing, so trying again is still protected:

- **After a conflict**, saving again fails with `412` again. Bob has to read the contact first. That read also stores the new ETag, so he must apply his change to the entity it returns. Saving his old `bobCopy` after the read would overwrite Alice's change after all.
- **After a network or server error**, saving again only succeeds if the entity is still at the version you read. If the first attempt did reach the server and only the response got lost, you get a `412` caused by your own change. Read the entity again to find out.

To overwrite the entity no matter what changed, set it using a new endpoint object, which has no stored ETag.

!!! warning "One save at a time"
    Do not start several saves at once on the same endpoint object. If one of them succeeds, the endpoint no longer has a stored ETag. Repeating one that was rejected, without reading first, would then overwrite the change that succeeded.

## Retrying automatically

Often the right reaction to a conflict is simply to start over: read the current version, apply the same change to it, and try to save again. The `update` method does exactly that, up to a maximum number of retries (3 by default):

=== "C#"

    ```csharp
    await client.Contacts["1337"].UpdateAsync(contact => contact.Name = "Smith");
    ```

=== "Java"

    ```java
    client.getContacts().get("1337").update(contact -> {
        contact.setName("Smith");
        return contact;
    }, 3);
    ```

=== "Kotlin"

    ```kotlin
    client.contacts["1337"].update({ it.copy(name = "Smith") })
    ```

=== "TypeScript"

    ```typescript
    await client.contacts.get("1337").update(contact => { contact.name = "Smith"; });
    ```

If the server sends a `Retry-After` header with the `412`, TypedRest waits that long before retrying.

The change you pass in may run more than once, so it must only depend on the entity it receives, not on state that changes between calls.

If all retries fail, the last exception is thrown.

### JSON Patch

.NET also offers an `UpdateAsync` overload that takes a [JSON Patch](https://jsonpatch.com/) document. It sends only the change, as a `PATCH` request with the content type `application/json-patch+json`, so there is no stale copy that could overwrite someone else's change:

```csharp
await client.Contacts["1337"].UpdateAsync(patch => patch.Replace(x => x.Name, "Smith"));
```

If the server does not support JSON Patch and answers `404 Not Found` or `405 Method Not Allowed`, TypedRest falls back to the read-modify-write cycle.

## Merge is not protected

`merge` (`PATCH` with a partial entity) sends no `If-Match`. It does not need to, as long as the server only changes the fields present in the request. Use it for changes that should win no matter what else happened to the entity, and set or update for changes that depend on the version you read.

## What the server needs to do

TypedRest only sends conditional requests if the server cooperates:

- **Send an `ETag` header** on `GET` responses for the elements you want to protect. Any string that changes whenever the entity changes will do: a version number, a timestamp or a hash of the content.
- **Check `If-Match`** on `PUT` and `DELETE`. If the header is present and does not match the current ETag, respond with `412 Precondition Failed` and change nothing.
- **Check `If-None-Match`** on `GET` and respond with `304 Not Modified` if it matches. This is optional; it only saves bandwidth.
- **Send a `Content-Location` header** with the entity's URI if the response to a `PUT` or `POST` holds the current entity. This is optional; it lets TypedRest reuse the entity instead of downloading it again. Without the header, TypedRest cannot tell the entity from, for example, a status message, and only keeps the ETag.

If a response is marked with `Cache-Control: no-store`, TypedRest only keeps the ETag and not the content. Saving is still protected, but reading always downloads the entity again.

Use strong ETags (`"..."`) if you can. Weak ones (`W/"..."`) work with `If-None-Match`, so they still save bandwidth when reading, but they cannot be used with `If-Match`. TypedRest therefore does not send them when setting or deleting.

A `Last-Modified` header works as a fallback: without an `ETag`, TypedRest sends `If-Modified-Since` when reading and `If-Unmodified-Since` when setting or deleting. With a weak ETag, it uses the fallback only for setting and deleting. Timestamps have a resolution of one second, so prefer strong ETags if changes can happen faster than that.

!!! note "Browser limitations"
    In browsers, TypedRest for TypeScript only uses the fallback for requests to the page's own origin. For other origins, browsers would block these headers unless the server's CORS configuration allows them.

## Next steps

- [Testing your client](testing.md): simulate a `412` to test your conflict handling.
- [Command-line tool](command-line.md): the exit code for conflicts.
