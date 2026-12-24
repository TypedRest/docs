# Exception mapping

TypedRest maps non-success HTTP Status (4xx and 5xx) to exceptions/errors. The following mappings are applied by default:

| HTTP Status Code                 | .NET Exception                | Java/Kotlin Exception      | Rust `Error`          | TypeScript Error           |
| -------------------------------- | ----------------------------- | -------------------------- | --------------------- | -------------------------- |
| **400 Bad Request**              | `InvalidDataException`        | `BadRequestException`      | `BadRequest`          | `BadRequestError`          |
| **401 Unauthorized**             | `AuthenticationException`     | `AuthenticationException`  | `Authentication`      | `AuthenticationError`      |
| **403 Forbidden**                | `UnauthorizedAccessException` | `AuthorizationException`   | `Authorization`       | `AuthorizationError`       |
| **404 NotFound** or **410 Gone** | `KeyNotFoundException`        | `NotFoundException`        | `NotFound`            | `NotFoundError`            |
| **408 Request Timeout**          | `TimeoutException`            | `TimeoutException`         | `Timeout`             | `TimeoutError`             |
| **409 Conflict**                 | `InvalidOperationException`   | `ConflictException`        | `Conflict`            | `ConflictError`            |
| **412 Precondition Failed**      | `InvalidOperationException`   | `ConcurrencyException`     | `Concurrency`         | `ConcurrencyError`         |
| **416 Range Not Satisfiable**    | `InvalidOperationException`   | `ConflictException`        | `RangeNotSatisfiable` | `RangeNotSatisfiableError` |
| other                            | `HttpRequestException`        | `HttpException`            | `Http`                | `HttpError`                |

## Errors in Rust

Rust has no exceptions. Endpoint methods return a `Result` with a `typedrest::Error`, an enum with a variant for each row in the table above. `status()` and `retry_after()` provide details for all of them, and `http()` provides the message, headers and raw body of the response.

The enum also covers problems that are not caused by an HTTP status code:

| Variant         | Cause                                                                                   |
| --------------- | --------------------------------------------------------------------------------------- |
| `Transport`     | The request could not be sent or the response could not be received.                    |
| `Serialization` | An entity could not be serialized or deserialized.                                      |
| `InvalidUri`    | A URI or URI template is malformed.                                                     |
| `InvalidUsage`  | The library was used incorrectly, e.g., an empty ID was specified.                      |

The enum is `#[non_exhaustive]`, so a `match` needs a catch-all arm.

To change the mapping, implement the `ErrorHandler` trait and pass it to `EntryEndpoint::builder()` using `error_handler()`.
