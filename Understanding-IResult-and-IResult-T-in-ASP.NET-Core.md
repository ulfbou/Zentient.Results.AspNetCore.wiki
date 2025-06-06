# Understanding IResult and IResult<T> in ASP.NET Core

The foundation of Zentient.Results.AspNetCore lies in the **`IResult`** and **`IResult<T>`** interfaces from the core `Zentient.Results` library. These types represent the outcome of an operation, explicitly stating whether it succeeded or failed, and carrying either a value (for `IResult<T>`) or detailed error information.

In the context of ASP.NET Core, Zentient.Results.AspNetCore takes these foundational types and translates them into appropriate **HTTP responses**, automating the mapping from business logic outcomes to web API contracts.

---

## The `IResult` Interface (for "void" operations)

The **`IResult`** interface is used for operations that **do not return a specific value** on success. Think of commands like "delete user," "update status," or "send notification."

```csharp
public interface IResult
{
    bool IsSuccess { get; }
    bool IsFailure { get; }
    IReadOnlyList<ErrorInfo> Errors { get; }
    IReadOnlyList<string> Messages { get; } // General messages, not necessarily errors
    string? Error { get; } // Convenience: First error message
    IResultStatus Status { get; } // Provides semantic status (e.g., HTTP-like codes)
}
```

Key Properties in ASP.NET Core Context:
 * IsSuccess / IsFailure: These boolean properties determine the HTTP status code and response body.
   * IsSuccess = true typically maps to HTTP 200 OK (or 204 No Content if no value is expected, or a specific status like 201 Created if Status is set).
   * IsFailure = true typically maps to an HTTP 4xx or 5xx status code, and the response body will contain Problem Details.
 * Errors: A collection of ErrorInfo objects. If IsFailure is true, this list contains the detailed reasons for the failure. Zentient.Results.AspNetCore serializes these into the extensions part of the Problem Details response.
 * Status: An IResultStatus instance. This is crucial for conveying semantic information beyond just success/failure. For instance, Result.Success(ResultStatuses.Created) explicitly signals an HTTP 201 response. This property is directly used by Zentient.Results.AspNetCore to determine the HTTP status code when the result is a success.

Creating IResult Instances:

You create IResult instances using the static Result class from Zentient.Results:
 * Success:

```
   // Represents a successful operation, typically maps to HTTP 200 OK
IResult successResult = Result.Success();

// Represents a successful creation, maps to HTTP 201 Created
IResult createdResult = Result.Success(ResultStatuses.Created);

// Represents a successful operation with a specific message
IResult successWithMessage = Result.Success("Operation completed successfully.");
```

 * Failure:

```
   // Represents a general failure
IResult generalFailure = Result.Failure(
    new ErrorInfo(ErrorCategory.General, "PROC_FAILED", "Processing failed unexpectedly."));

// Represents a validation failure (maps to HTTP 400 Bad Request)
IResult validationFailure = Result.Validation(
    new ErrorInfo(ErrorCategory.Validation, "INVALID_INPUT", "Input data is not valid."));
```

The IResult<T> Interface (for operations returning a value)
The IResult<T> interface is used for operations that return a specific value (T) upon success, in addition to indicating success or failure. Think of queries like "get user by ID" or "fetch product details."

```
public interface IResult<T> : IResult
{
    T? Value { get; } // The actual value on success, null on failure or if success value is null.

    // ... other methods like GetValueOrThrow, GetValueOrDefault, Map, Bind, etc.
}
```

Key Properties in ASP.NET Core Context:
 * Value: This property holds the successful outcome of the operation. When IsSuccess is true, Zentient.Results.AspNetCore will serialize this Value into the HTTP response body (typically with HTTP 200 OK). If IsFailure is true, Value will be default(T) or null and isn't used in the HTTP response.
Creating IResult<T> Instances:
You create IResult<T> instances using the static Result<T> class or convenience methods on Result:
 * Success with Value:

```
   // A successful result carrying a Product object, maps to HTTP 200 OK
IResult<Product> productResult = Result<Product>.Success(new Product { Id = 1, Name = "Laptop" });

// Using the convenience method
IResult<int> intResult = Result.Success(123);
```

 * Failure (propagating errors for a specific type):

```
   // A failure for an operation that was expected to return a Product
IResult<Product> productNotFound = Result.Failure<Product>(
    new ErrorInfo(ErrorCategory.NotFound, "PROD_404", "Product not found."));

// A validation failure for an operation expecting a bool value
IResult<bool> invalidArgument = Result.Validation<bool>(
    new ErrorInfo(ErrorCategory.Validation, "ARG_NULL", "Argument cannot be null."));
```

How Zentient.Results.AspNetCore Processes IResults

When you return an IResult or IResult<T> from an ASP.NET Core endpoint (either an MVC controller action or a Minimal API route), the configured filters (ProblemDetailsResultFilter or ZentientResultEndpointFilter) intercept it and perform the following:
 * Check IsSuccess / IsFailure: This determines the fundamental HTTP response type.
 * Map IResultStatus to HTTP Status Code: For success results, the Status.Code property (e.g., from ResultStatuses.Created.Code) is used as the HTTP status.
 * Map ErrorCategory to HTTP Status Code: For failure results, the ErrorCategory of the first ErrorInfo object in the IResult.Errors collection is used to determine the HTTP status code (e.g., ErrorCategory.NotFound maps to 404 Not Found). This mapping is configurable via Customizing Status Mappings.
 * Populate Response Body:
   * Success: For IResult<T>, the Value is serialized to JSON. For IResult (void), a 204 No Content is often returned, or 200 OK with an empty body if a message is present.
   * Failure: A ProblemDetails object (or ValidationProblemDetails) is constructed. The Errors collection is added to the extensions property under the key zentientErrors, providing rich error context.
 * Inject Trace ID: A traceId (aligned with ASP.NET Core's HttpContext.TraceIdentifier) is automatically added to the extensions for enhanced request correlation and logging.
By understanding IResult and IResult<T>, you unlock a powerful and consistent way to manage operational outcomes throughout your ASP.NET Core application, from your deepest business logic to your public API contract.

