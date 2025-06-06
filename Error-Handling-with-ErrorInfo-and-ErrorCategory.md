# Error Handling with ErrorInfo and ErrorCategory

Effective error handling is paramount for robust APIs. Zentient.Results.AspNetCore, in conjunction with the core `Zentient.Results` library, provides a structured and expressive way to define, categorize, and communicate errors using **`ErrorInfo`** and **`ErrorCategory`**. This approach ensures consistency and provides rich, machine-readable details to API consumers.

---

## `ErrorInfo`: Detailed Error Representation

The **`ErrorInfo`** struct is the fundamental building block for representing individual errors. It encapsulates all the necessary details about a specific problem that occurred during an operation.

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
 * Category (ErrorCategory): Crucial for HTTP mapping. This property defines the broad type of error (e.g., Validation, NotFound, Authentication). Zentient.Results.AspNetCore uses this to determine the appropriate HTTP status code.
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
```

By consistently using ErrorInfo with appropriate ErrorCategory values, your API's error responses will be highly descriptive, structured, and easy for consumers to process programmatically. This leads to more reliable and developer-friendly web services.

