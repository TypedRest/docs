# Action endpoint

RPC endpoint that is invoked with no input or output.

| Method | Input | Result | HTTP Verb | Description         |
| ------ | ----- | ------ | --------- | ------------------- |
| Invoke | -     | -      | `POST`    | Invokes the action. |

## Usage

=== "C#"

    ```csharp
    var refresh = new ActionEndpoint(client, "refresh");

    // Invoke the action
    await refresh.InvokeAsync();
    ```

=== "Java"

    ```java
    ActionEndpoint refresh = new ActionEndpointImpl(client, "refresh");

    // Invoke the action
    refresh.invoke();
    ```

=== "Kotlin"

    ```kotlin
    val refresh = ActionEndpointImpl(client, "refresh")

    // Invoke the action
    refresh.invoke()
    ```

=== "Rust"

    ```rust
    let refresh = ActionEndpoint::new(&client, "refresh");

    // Invoke the action
    refresh.invoke().await?;
    ```

=== "TypeScript"

    ```typescript
    const refresh = new ActionEndpoint(client, "refresh");

    // Invoke the action
    await refresh.invoke();
    ```
