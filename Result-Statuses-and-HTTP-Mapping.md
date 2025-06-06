# Result Statuses and HTTP Mapping

Now that you understand how ErrorInfo and ErrorCategory provide rich detail for failures, let's look at how Zentient.Results.AspNetCore translates both successful and failed IResult objects into the correct HTTP status codes for your API responses. This automated mapping is a core benefit, ensuring your API always speaks the right HTTP language based on your business logic outcomes.

## How HTTP Status Codes Are Determined

Zentient.Results.AspNetCore's integration filters (ProblemDetailsResultFilter for MVC Controllers and ZentientResultEndpointFilter for Minimal APIs) intercept every IResult you return. They then apply the following logic to determine the HTTP status code:

 * For Successful Results (IResult.IsSuccess == true):
   The HTTP status code comes directly from the IResult.Status.Code property. This property allows you to explicitly indicate common success scenarios beyond just a generic "OK."
   * If you explicitly provide a status (e.g., Result.Success(ResultStatuses.Created)), that status code is used.
   * If no specific status is provided (e.g., Result.Success() or Result.Success(someValue)), Zentient.Results.AspNetCore intelligently defaults to:
     * 200 OK for IResult<T> (when a value is returned).
     * 204 No Content for void IResult (when no value is returned and the operation completes successfully).
 * For Failed Results (IResult.IsFailure == true):
   The HTTP status code is derived from the ErrorCategory of the first ErrorInfo object in the IResult.Errors collection. As discussed in the previous section, Zentient.Results.AspNetCore maintains a smart, configurable mapping between these categories and standard HTTP status codes. For example, an ErrorCategory.NotFound will automatically yield a 404 Not Found HTTP status.

This dual mechanism means you can focus on defining your operation's outcome with IResult or IResult<T>, and the library takes care of the correct HTTP response, reducing boilerplate and ensuring consistency.

## IResultStatus and ResultStatuses

For successful operations, Zentient.Results.AspNetCore uses the IResultStatus interface to convey a semantic status.

```
public interface IResultStatus
{
    int Code { get; }
    string Description { get; }
}
```

The Zentient.Results.ResultStatuses static class provides convenient, predefined IResultStatus instances that correspond to common HTTP success codes. These are what you'll typically use:

 * ResultStatuses.Ok: (Code: 200, Description: "OK") - The default for successful operations returning a value.
 * ResultStatuses.Created: (Code: 201, Description: "Created") - For operations that successfully create a new resource.
 * ResultStatuses.Accepted: (Code: 202, Description: "Accepted") - For requests that have been accepted for processing, but processing is not yet complete.
 * ResultStatuses.NoContent: (Code: 204, Description: "No Content") - The default for successful void operations.

Usage with Success Results:

```
// Returns HTTP 200 OK: The default for IResult<T> successes
public IResult<string> GetServiceHealth() => Result.Success("Service is running normally.");

// Returns HTTP 201 Created: Explicitly signals resource creation
public IResult CreateNewUser(User user)
{
    _userRepository.Add(user);
    return Result.Success(ResultStatuses.Created);
}

// Returns HTTP 202 Accepted: For asynchronous job initiation
public IResult SubmitLongRunningJob(JobRequest request)
{
    _jobQueueService.Enqueue(request);
    return Result.Success(ResultStatuses.Accepted);
}

// Returns HTTP 204 No Content: The default for void IResult successes
public IResult DeleteItem(Guid id)
{
    _itemRepository.Delete(id);
    return Result.Success(); // Or Result.Success(ResultStatuses.NoContent) for explicit clarity
}
```

By specifying the IResultStatus for your successful operations, you provide more precise HTTP semantics to your API consumers, enhancing clarity and enabling smarter client-side handling.

Want to see the full default mappings for error categories or change them? Head over to the next sections: Default HTTP Status Code Mapping and Customizing Status Mappings.
