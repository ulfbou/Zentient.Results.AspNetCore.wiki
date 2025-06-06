# Understanding IResult and IResult<T> in ASP.NET Core

The foundation of Zentient.Results.AspNetCore lies in the `IResult` and `IResult<T>` interfaces from the core `Zentient.Results` library. These types represent the outcome of an operation, explicitly stating whether it succeeded or failed, and carrying either a value (for `IResult<T>`) or detailed error information.

In the context of ASP.NET Core, Zentient.Results.AspNetCore takes these foundational types and translates them into appropriate HTTP responses, automating the mapping from business logic outcomes to web API contracts.

## The `IResult` Interface (for "void" operations)

The `IResult` interface is used for operations that do not return a specific value on success. Think of commands like "delete user," "update status," or "send notification."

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
   // Represents a successful operation, typically maps to HTTP 200 OK
IResult successResult = Result.Success();

// Represents a successful creation, maps to HTTP 201 Created
IResult createdResult = Result.Success(ResultStatuses.Created);

// Represents a successful operation with a specific message
IResult successWithMessage = Result.Success("Operation completed successfully.");

 * Failure:
   // Represents a general failure
IResult generalFailure = Result.Failure(
    new ErrorInfo(ErrorCategory.General, "PROC_FAILED", "Processing failed unexpectedly."));

// Represents a validation failure (maps to HTTP 400 Bad Request)
IResult validationFailure = Result.Validation(
    new ErrorInfo(ErrorCategory.Validation, "INVALID_INPUT", "Input data is not valid."));

The IResult<T> Interface (for operations returning a value)
The IResult<T> interface is used for operations that return a specific value (T) upon success, in addition to indicating success or failure. Think of queries like "get user by ID" or "fetch product details."
public interface IResult<T> : IResult
{
    T? Value { get; } // The actual value on success, null on failure or if success value is null.

    // ... other methods like GetValueOrThrow, GetValueOrDefault, Map, Bind, etc.
}

Key Properties in ASP.NET Core Context:
 * Value: This property holds the successful outcome of the operation. When IsSuccess is true, Zentient.Results.AspNetCore will serialize this Value into the HTTP response body (typically with HTTP 200 OK). If IsFailure is true, Value will be default(T) or null and is not used in the HTTP response.
Creating IResult<T> Instances:
You create IResult<T> instances using the static Result<T> class or convenience methods on Result:
 * Success with Value:
   // A successful result carrying a Product object, maps to HTTP 200 OK
IResult<Product> productResult = Result<Product>.Success(new Product { Id = 1, Name = "Laptop" });

// Using the convenience method
IResult<int> intResult = Result.Success(123);

 * Failure (propagating errors for a specific type):
   // A failure for an operation that was expected to return a Product
IResult<Product> productNotFound = Result.Failure<Product>(
    new ErrorInfo(ErrorCategory.NotFound, "PROD_404", "Product not found."));

// A validation failure for an operation expecting a bool value
IResult<bool> invalidArgument = Result.Validation<bool>(
    new ErrorInfo(ErrorCategory.Validation, "ARG_NULL", "Argument cannot be null."));

How Zentient.Results.AspNetCore Processes IResults
When you return an IResult or IResult<T> from an ASP.NET Core endpoint (either an MVC controller action or a Minimal API route), the configured filters (ProblemDetailsResultFilter or ZentientResultEndpointFilter) intercept it and perform the following:
 * Check IsSuccess / IsFailure: Determines the fundamental HTTP response type.
 * Map IResultStatus to HTTP Status Code: For success results, the Status.Code property (e.g., from ResultStatuses.Created.Code) is used as the HTTP status.
 * Map ErrorCategory to HTTP Status Code: For failure results, the ErrorCategory of the first error (or a custom mapping) is used to determine the HTTP status code (e.g., ErrorCategory.NotFound maps to 404 Not Found).
 * Populate Response Body:
   * Success: For IResult<T>, the Value is serialized to JSON. For IResult (void), a 204 No Content is often returned, or 200 OK with an empty body if a message is present.
   * Failure: A ProblemDetails object (or ValidationProblemDetails) is constructed. The Errors collection is added to the extensions property, providing rich error context.
 * Inject Trace ID: A traceId (aligned with ASP.NET Core's HttpContext.TraceIdentifier) is automatically added to the extensions for enhanced request correlation and logging.
By understanding IResult and IResult<T>, you unlock a powerful and consistent way to manage operational outcomes throughout your ASP.NET Core application, from your deepest business logic to your public API contract.

### Error Handling with ErrorInfo and ErrorCategory

```markdown
# Error Handling with ErrorInfo and ErrorCategory

Effective error handling is paramount for robust APIs. Zentient.Results.AspNetCore, in conjunction with the core `Zentient.Results` library, provides a structured and expressive way to define, categorize, and communicate errors using `ErrorInfo` and `ErrorCategory`. This approach ensures consistency and provides rich, machine-readable details to API consumers.

## `ErrorInfo`: Detailed Error Representation

The `ErrorInfo` struct is the fundamental building block for representing individual errors. It encapsulates all the necessary details about a specific problem that occurred during an operation.

```csharp
[DataContract]
public readonly struct ErrorInfo
{
    [DataMember(Order = 1)]
    [JsonPropertyName("category")]
    [JsonInclude]
    public ErrorCategory Category { get; }

    [DataMember(Order = 2)]
    [JsonPropertyName("code")]
    [JsonInclude]
    public string Code { get; }

    [DataMember(Order = 3)]
    [JsonPropertyName("message")]
    [JsonInclude]
    public string Message { get; }

    [DataMember(Order = 4)]
    [JsonPropertyName("data")]
    [JsonInclude]
    public object? Data { get; } // Optional additional data (e.g., field name for validation)

    [DataMember(Order = 5)]
    [JsonPropertyName("innerErrors")]
    [JsonInclude]
    public IReadOnlyList<ErrorInfo> InnerErrors { get; } // For aggregate errors (e.g., multiple validation failures)

    // Constructor, Aggregate method, ToString()
}

Key Properties of ErrorInfo:
 * Category (ErrorCategory): Crucial for HTTP mapping. Defines the broad type of error (e.g., Validation, NotFound, Authentication). Zentient.Results.AspNetCore uses this to determine the appropriate HTTP status code.
 * Code (string): A specific, machine-readable code for the error (e.g., "USER_NOT_FOUND", "EMAIL_FORMAT_INVALID", "PRODUCT_OUT_OF_STOCK"). This is invaluable for clients to implement specific error handling logic.
 * Message (string): A human-readable description of the error, suitable for logging or direct display to end-users (though usually refined for display).
 * Data (object?): Optional, additional data relevant to the error. For instance, in a validation error, this might be the name of the field that failed validation.
 * InnerErrors (IReadOnlyList<ErrorInfo>): Allows for hierarchical error reporting. This is particularly useful for aggregating multiple validation errors into a single top-level ErrorInfo object. The static ErrorInfo.Aggregate method facilitates this.
Creating ErrorInfo Instances:
// General error
ErrorInfo generalError = new(
    ErrorCategory.General,
    "SERVER_ERROR",
    "An unexpected error occurred during processing.");

// Validation error for a specific field
ErrorInfo invalidEmailError = new(
    ErrorCategory.Validation,
    "EMAIL_INVALID",
    "The provided email address is not in a valid format.",
    data: "emailAddress"); // 'data' can provide context about the invalid field

// Resource not found error
ErrorInfo userNotFound = new(
    ErrorCategory.NotFound,
    "USER_404",
    "The requested user could not be found.");

// Aggregate validation error
var innerErrors = new List<ErrorInfo>
{
    new(ErrorCategory.Validation, "NAME_EMPTY", "Name cannot be empty.", data: "Name"),
    new(ErrorCategory.Validation, "AGE_RANGE", "Age must be between 18 and 65.", data: "Age")
};
ErrorInfo aggregateError = ErrorInfo.Aggregate(
    "VALIDATION_FAILED",
    "One or more validation errors occurred.",
    innerErrors);

ErrorCategory: Broad Error Classification
The ErrorCategory enum provides a strong-typed way to classify errors into common, predefined types. This categorization is instrumental for Zentient.Results.AspNetCore's automatic HTTP status code mapping.
public enum ErrorCategory
{
    [EnumMember(Value = "none")] None = 0,
    [EnumMember(Value = "general")] General,
    [EnumMember(Value = "validation")] Validation,
    [EnumMember(Value = "authentication")] Authentication,
    [EnumMember(Value = "authorization")] Authorization,
    [EnumMember(Value = "not_found")] NotFound,
    [EnumMember(Value = "conflict")] Conflict,
    [EnumMember(Value = "exception")] Exception,
    [EnumMember(Value = "network")] Network,
    [EnumMember(Value = "database")] Database,
    [EnumMember(Value = "timeout")] Timeout,
    [EnumMember(Value = "security")] Security,
    [EnumMember(Value = "request")] Request,
    [EnumMember(Value = "unauthorized")] Unauthorized, // Unauthenticated
    [EnumMember(Value = "forbidden")] Forbidden,       // Unauthorized (permissions)
    [EnumMember(Value = "concurrency")] Concurrency,
    [EnumMember(Value = "too_many_requests")] TooManyRequests,
    [EnumMember(Value = "external_service")] ExternalService,
    [EnumMember(Value = "business_logic")] BusinessLogic,
    ServiceUnavailable,
    InternalServerError // Added to mirror HTTP status codes directly if needed
}

Role of ErrorCategory in ASP.NET Core Integration:
Zentient.Results.AspNetCore uses the ErrorCategory of the first error in the IResult.Errors list to determine the default HTTP status code of the Problem Details response. This ensures that a Result.Failure with ErrorCategory.NotFound results in a 404 Not Found HTTP status, and a Validation error results in a 400 Bad Request.
You can customize these mappings, as detailed in the Customizing Status Mappings section.
Example Usage in Result.Failure
// Example in a service layer
public IResult<User> GetUserById(Guid id)
{
    if (id == Guid.Empty)
    {
        return Result.Validation<User>(
            new ErrorInfo(ErrorCategory.Validation, "USER_ID_EMPTY", "User ID cannot be empty."));
    }

    if (!_userRepository.Exists(id))
    {
        return Result.Failure<User>( // Using Failure because NotFound is a specific failure type
            new ErrorInfo(ErrorCategory.NotFound, "USER_NOT_FOUND", $"User with ID '{id}' was not found."));
    }

    // ... retrieve user
    return Result.Success(_userRepository.GetById(id)!);
}

By consistently using ErrorInfo with appropriate ErrorCategory values, your API's error responses will be highly descriptive, structured, and easy for consumers to process programmatically.

### Result Statuses and HTTP Mapping

```markdown
# Result Statuses and HTTP Mapping

Zentient.Results.AspNetCore establishes a clear and intuitive mapping between the `IResultStatus` and `ErrorCategory` properties of your `IResult` objects and the corresponding HTTP status codes in your ASP.NET Core API responses. This section details how these mappings work for both successful and failed operations.

## How Status Codes Are Determined

Zentient.Results.AspNetCore's `ProblemDetailsResultFilter` (for MVC) and `ZentientResultEndpointFilter` (for Minimal APIs) intercept `IResult` instances. Upon interception, the appropriate HTTP status code is determined as follows:

1.  **For Successful Results (`IResult.IsSuccess == true`):**
    The HTTP status code is derived directly from the `IResult.Status.Code` property.
    * If `IResult.Status` is explicitly set (e.g., `Result.Success(ResultStatuses.Created)`), that status code is used.
    * If `IResult.Status` is not explicitly set (e.g., `Result.Success()` or `Result.Success(someValue)` without a status), a default of `200 OK` is used for `IResult<T>` and `204 No Content` for void `IResult`.

2.  **For Failed Results (`IResult.IsFailure == true`):**
    The HTTP status code is determined by looking at the `ErrorCategory` of the *first* `ErrorInfo` object in the `IResult.Errors` collection. Zentient.Results.AspNetCore maintains an internal mapping between `ErrorCategory` values and standard HTTP status codes. This mapping is highly configurable.

This mechanism ensures that your API consistently returns the expected HTTP status codes based on your business logic outcomes, without requiring manual mapping in every controller action.

## `IResultStatus` and `ResultStatuses`

The `IResultStatus` interface is a simple contract defining a `Code` (integer) and `Description` (string).

```csharp
public interface IResultStatus
{
    int Code { get; }
    string Description { get; }
}

The Zentient.Results.ResultStatuses static class provides predefined IResultStatus instances that align with common HTTP success codes:
 * ResultStatuses.Ok (Code: 200, Description: "OK")
 * ResultStatuses.Created (Code: 201, Description: "Created")
 * ResultStatuses.Accepted (Code: 202, Description: "Accepted")
 * ResultStatuses.NoContent (Code: 204, Description: "No Content")
Usage with Success Results:
// Returns HTTP 200 OK
public IResult<string> GetStatus() => Result.Success("Service is healthy.");

// Returns HTTP 201 Created
public IResult CreateResource() => Result.Success(ResultStatuses.Created);

// Returns HTTP 202 Accepted
public IResult ProcessJob() => Result.Success(ResultStatuses.Accepted);

// Returns HTTP 204 No Content
public IResult DeleteResource() => Result.Success(ResultStatuses.NoContent);


### Default HTTP Status Code Mapping

```markdown
# Default HTTP Status Code Mapping

Zentient.Results.AspNetCore comes with a set of opinionated default mappings from `Zentient.Results.ErrorCategory` to standard HTTP status codes. These defaults cover the most common error scenarios encountered in web APIs, providing a solid foundation for consistent error responses.

When an `IResult` is a failure (`IsFailure = true`), Zentient.Results.AspNetCore examines the `ErrorCategory` of the *first* `ErrorInfo` in its `Errors` collection and maps it to an HTTP status code according to the following defaults:

| `ErrorCategory`           | Default HTTP Status Code | Description                                                                   | Problem Details `status` |
| :------------------------ | :----------------------- | :---------------------------------------------------------------------------- | :----------------------- |
| `None` (if failure)       | `500 InternalServerError` | No specific category, treated as a generic server error.                      | 500                      |
| `General`                 | `500 InternalServerError` | A general, uncategorized internal server error.                               | 500                      |
| `Validation`              | `400 BadRequest`         | Input validation failed (e.g., invalid data format, missing required fields). | 400                      |
| `Authentication`          | `401 Unauthorized`       | Authentication failed (e.g., invalid credentials, token expired).             | 401                      |
| `Authorization`           | `403 Forbidden`          | User is authenticated but lacks permission to perform the action.             | 403                      |
| `NotFound`                | `404 NotFound`           | The requested resource was not found.                                         | 404                      |
| `Conflict`                | `409 Conflict`           | A conflict occurred (e.g., duplicate resource, concurrency issue).            | 409                      |
| `Exception`               | `500 InternalServerError` | An unhandled exception occurred in the business logic.                        | 500                      |
| `Network`                 | `503 ServiceUnavailable` | An issue communicating with an external network resource.                     | 503                      |
| `Database`                | `500 InternalServerError` | An error occurred during a database operation.                                | 500                      |
| `Timeout`                 | `408 RequestTimeout`     | An operation took too long to complete.                                       | 408                      |
| `Security`                | `403 Forbidden`          | A general security-related error (e.g., suspicious activity detected).        | 403                      |
| `Request`                 | `400 BadRequest`         | The request itself was malformed or otherwise invalid (not validation errors).| 400                      |
| `Unauthorized`            | `401 Unauthorized`       | Specifically for unauthenticated access.                                      | 401                      |
| `Forbidden`               | `403 Forbidden`          | Specifically for insufficient permissions (authenticated but denied).         | 403                      |
| `Concurrency`             | `409 Conflict`           | An optimistic concurrency conflict.                                           | 409                      |
| `TooManyRequests`         | `429 TooManyRequests`    | Rate limiting exceeded.                                                       | 429                      |
| `ExternalService`         | `503 ServiceUnavailable` | An external dependency is unavailable or returned an error.                   | 503                      |
| `BusinessLogic`           | `422 UnprocessableEntity`| Business rule violation (e.g., cannot delete an active user).                 | 422                      |
| `ServiceUnavailable`      | `503 ServiceUnavailable` | The service is temporarily unable to handle the request.                      | 503                      |
| `InternalServerError`     | `500 InternalServerError`| A catch-all for severe internal server issues.                                | 500                      |

### How Defaults Are Applied in Problem Details

When a failure `IResult` is processed, the determined HTTP status code is used for:

* The HTTP response status code itself.
* The `status` field within the generated Problem Details JSON.

For `ErrorCategory.Validation`, Zentient.Results.AspNetCore specifically generates a `ValidationProblemDetails` response (a subclass of `ProblemDetails`) to include the `errors` dictionary for field-specific validation messages, aligning with ASP.NET Core's default behavior.

These defaults provide a sensible starting point for most applications. However, you have full control to [customize these mappings](https://github.com/ulfbou/Zentient.Results.AspNetCore/wiki/Customizing-Status-Mappings) to fit your API's specific error handling conventions.

Customizing Status Mappings
# Customizing Status Mappings

While Zentient.Results.AspNetCore provides sensible [default HTTP status code mappings](https://github.com/ulfbou/Zentient.Results.AspNetCore/wiki/Default-HTTP-Status-Code-Mapping) for `ErrorCategory` values, you often need to tailor these mappings to fit your API's specific conventions or business requirements. Zentient.Results.AspNetCore offers a flexible way to customize these mappings during service registration.

## Customizing via `AddZentientResultsAspNetCore`

You can customize the `ErrorCategory` to HTTP status code mappings by providing a configuration action to the `AddZentientResultsAspNetCore` extension method in your `Program.cs` (or `Startup.cs`). This is done through the `ZentientProblemDetailsOptions` object.

The `ZentientProblemDetailsOptions` class exposes a `StatusCodeMappings` dictionary, which you can modify.

```csharp
// Program.cs
using Zentient.Results.AspNetCore;
using Zentient.Results; // For ErrorCategory
using Microsoft.AspNetCore.Http; // For StatusCodes

var builder = WebApplication.CreateBuilder(args);

builder.Services.AddZentientResultsAspNetCore(
    configureZentientProblemDetails: options =>
    {
        // Example 1: Override an existing default mapping
        // By default, ErrorCategory.General maps to 500. Let's map it to 400 instead.
        options.StatusCodeMappings[ErrorCategory.General] = StatusCodes.Status400BadRequest;

        // Example 2: Map a custom or less common category to a specific status
        // Let's say you have a 'RateLimitExceeded' custom ErrorCategory (if defined)
        // or you want to explicitly map TooManyRequests.
        options.StatusCodeMappings[ErrorCategory.TooManyRequests] = StatusCodes.Status429TooManyRequests;

        // Example 3: Define a mapping for an ErrorCategory that might not have a default
        // (though Zentient.Results.AspNetCore covers most common ones)
        // If you had a custom category 'ExternalSystemFailure'
        // options.StatusCodeMappings[ErrorCategory.ExternalSystemFailure] = StatusCodes.Status502BadGateway;

        // Example 4: Remove a default mapping (it would then fall back to a generic 500 if no other rule applies)
        // options.StatusCodeMappings.Remove(ErrorCategory.Timeout);

        // You can also clear all default mappings and define only your own
        // options.StatusCodeMappings.Clear();
        // options.StatusCodeMappings.Add(ErrorCategory.Validation, StatusCodes.Status400BadRequest);
        // ... and so on for all categories you want to explicitly handle
    });

// ... rest of your service and app configuration

Understanding StatusCodeMappings
 * options.StatusCodeMappings is a Dictionary<ErrorCategory, int>.
 * When you use the indexer options.StatusCodeMappings[ErrorCategory.X] = Y, you are either:
   * Overwriting an existing default mapping if ErrorCategory.X already has an entry.
   * Adding a new mapping if ErrorCategory.X does not yet have an entry.
 * The key is the ErrorCategory enum value, and the value is the desired HTTP status code (an integer, typically from Microsoft.AspNetCore.Http.StatusCodes).
Considerations for Custom Mappings
 * Consistency is Key: While flexible, try to maintain consistency with standard HTTP semantics. Overriding ErrorCategory.NotFound to return a 200 OK would be confusing for API consumers.
 * Prioritization: The mapping always uses the ErrorCategory of the first ErrorInfo in the IResult.Errors list. If your result contains multiple errors, only the category of the primary error determines the HTTP status code.
 * Problem Details status field: The customized HTTP status code will also be reflected in the status field of the generated Problem Details JSON response.
 * Undefined Categories: If a failure IResult has an ErrorCategory that is not present in the StatusCodeMappings dictionary (either default or custom), Zentient.Results.AspNetCore will fall back to StatusCodes.Status500InternalServerError.
By leveraging this customization, you can fine-tune how your Zentient.Results-driven API communicates errors, aligning it precisely with your project's architectural guidelines and desired API behavior.

