
# Error Handling with ErrorInfo and ErrorCategory

The previous section, Understanding IResult and IResult<T> in ASP.NET Core, introduced the IResult.IsFailure property and its associated Errors collection. This section dives deeper into how Zentient.Results.AspNetCore uses structured error objects to provide rich, machine-readable details to API consumers and ensure consistent HTTP responses.
When an operation fails (i.e., IResult.IsFailure is true), the Errors collection within the IResult contains one or more ErrorInfo objects. These objects are designed to provide comprehensive details about what went wrong, ensuring that your API's error messages are not just human-readable but also programmatically usable.

## ErrorInfo: Your Detailed Error Report

An ErrorInfo object acts as a precise report for a specific problem encountered during an operation. Rather than a vague message, it captures multiple facets of the error, making it incredibly useful for both API consumers and your own debugging efforts.

Each ErrorInfo object typically includes:
 * A category that broadly classifies the type of error (e.g., validation issue, resource not found). This category is crucial because it directly influences the HTTP status code returned to the client.
 * A machine-readable code (e.g., "USER_NOT_FOUND", "EMAIL_FORMAT_INVALID") that uniquely identifies the error. This code is stable and allows clients to implement specific handling logic regardless of the human-readable message.
 * A human-readable message that describes the error (e.g., "The provided email address is not in a valid format.").
 * Optional additional data related to the error, such as the name of a specific field that failed validation.
 * The ability to contain inner errors, allowing for a hierarchy of problems, perfect for aggregating multiple validation failures.

### Creating ErrorInfo Instances:

You create ErrorInfo instances to describe specific failures within your business logic. Here are some common examples:

```
// Example 1: A general, unexpected error
ErrorInfo generalError = new(
    ErrorCategory.General, // This category will map to a 500 Internal Server Error
    "UNEXPECTED_EXCEPTION",
    "An unhandled error occurred during server processing. Please contact support.");

// Example 2: A validation error for a specific input field
ErrorInfo invalidEmailError = new(
    ErrorCategory.Validation, // This category will map to a 400 Bad Request
    "EMAIL_FORMAT_INVALID",
    "The provided email address is not in a valid format.",
    data: "emailAddress"); // 'data' helps pinpoint the problematic input for the client

// Example 3: A resource not found error
ErrorInfo userNotFound = new(
    ErrorCategory.NotFound, // This category will map to a 404 Not Found
    "USER_ACCOUNT_NOT_FOUND",
    "The requested user account could not be found.");

// Example 4: Aggregating multiple validation errors into one report
var userCreationErrors = new List<ErrorInfo>
{
    new(ErrorCategory.Validation, "USERNAME_REQUIRED", "Username is required.", data: "username"),
    new(ErrorCategory.Validation, "PASSWORD_TOO_WEAK", "Password must be at least 8 characters and include a number.", data: "password"),
    new(ErrorCategory.Conflict, "EMAIL_ALREADY_EXISTS", "This email is already registered.")
};

// Use ErrorInfo.Aggregate to combine multiple individual errors
ErrorInfo aggregateValidation = ErrorInfo.Aggregate(
    "USER_REGISTRATION_FAILED",
    "One or more issues prevented user registration.",
    userCreationErrors);

// When an IResult contains 'aggregateValidation' and is returned from your API,
// it will result in a 400 Bad Request HTTP response (due to the primary Validation category),
// and the Problem Details 'extensions' will include these detailed inner errors.
```

### ErrorCategory: Driving HTTP Status Codes

The ErrorCategory is a powerful enumeration that broadly classifies the nature of an error. This category is paramount because Zentient.Results.AspNetCore uses the ErrorCategory of the first ErrorInfo in your IResult.Errors collection to automatically determine the default HTTP status code of the Problem Details response. This ensures that your API's responses are consistent and semantically correct.

Here's how some common ErrorCategory values typically map to HTTP status codes:

| ErrorCategory | Default HTTP Status Code | When to Use It |
|---|---|---|
| Validation | 400 Bad Request | For client-side input errors (e.g., missing fields, incorrect format). |
| NotFound | 404 Not Found | When a requested resource (e.g., user, product) does not exist. |
| Authentication | 401 Unauthorized | For unauthenticated access (e.g., missing or invalid API key/token). |
| Authorization | 403 Forbidden | When a user is authenticated but lacks necessary permissions for the action. |
| Conflict | 409 Conflict | For resource creation conflicts (e.g., duplicate unique ID) or concurrency issues. |
| BusinessLogic | 422 Unprocessable Entity | When input is syntactically valid but violates a core business rule (e.g., "Cannot process order with insufficient stock"). |
| General | 500 Internal Server Error | For broad, uncategorized server-side errors, often indicating an unexpected system issue. |

This direct mapping simplifies your API development: you classify your error in business logic, and Zentient.Results.AspNetCore handles the correct HTTP response automatically.
Example Usage of ErrorCategory in Services:
When you're building your service layer or business logic, you simply create an IResult with the appropriate ErrorCategory. The ASP.NET Core integration handles the rest.

```
// Example in a service layer method that retrieves a user
public IResult<UserDto> GetUserById(Guid id)
{
    if (id == Guid.Empty)
    {
        // Validation error: Input is structurally invalid
        return Result.Validation<UserDto>(
            new ErrorInfo(ErrorCategory.Validation, "USER_ID_EMPTY", "User ID cannot be empty."));
    }

    var user = _userRepository.GetById(id);
    if (user == null)
    {
        // Not Found error: Resource does not exist
        return Result.Failure<UserDto>(
            new ErrorInfo(ErrorCategory.NotFound, "USER_NOT_FOUND", $"User with ID '{id}' was not found."));
    }

    // Example of a business logic error for a valid user
    if (!user.IsActive)
    {
        // Business logic error: User exists but is not in an active state
        return Result.Failure<UserDto>(
            new ErrorInfo(ErrorCategory.BusinessLogic, "USER_INACTIVE", $"User '{user.Username}' is inactive."));
    }

    return Result.Success(UserDto.FromUser(user));
}
```

By consistently categorizing your errors with ErrorCategory and providing detailed ErrorInfo objects, your API's error responses will be highly descriptive, structured, and easy for consumers to process programmatically. This approach leads to more reliable and developer-friendly web services, moving away from fragmented exception handling.
For a comprehensive list of default mappings and how to adjust them, check out Result Statuses and HTTP Mapping and Customizing Status Mappings.
