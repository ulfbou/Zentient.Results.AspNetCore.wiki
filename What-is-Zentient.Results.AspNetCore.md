# What is Zentient.Results.AspNetCore?

Zentient.Results.AspNetCore is a specialized .NET library designed to bridge the gap between your application's business logic, which ideally uses the [Zentient.Results](https://github.com/ulfbou/Zentient.Results.AspNetCore/wiki/Zentient.Results-Core-Library-Wiki) functional result type, and the ASP.NET Core web layer. It provides a set of conventions, services, and extensibility points that automatically translate the outcomes of your `IResult` and `IResult<T>` operations into standardized HTTP responses.

At its core, Zentient.Results.AspNetCore automates the process of converting:

* **Successful `IResult`s** (with or without a value) into appropriate HTTP success codes (e.g., `200 OK`, `201 Created`, `204 No Content`).
* **Failed `IResult`s** into [RFC 7807 Problem Details](https://datatracker.ietf.org/doc/html/rfc7807) or [Validation Problem Details](https://datatracker.ietf.org/doc/html/rfc7807#section-4.2) responses. This ensures that errors are communicated consistently, providing machine-readable details to API consumers.

This library eliminates much of the boilerplate code typically associated with mapping diverse business logic outcomes to HTTP responses, allowing developers to focus on domain logic while ensuring a uniform and predictable API surface.

## Key Components

Zentient.Results.AspNetCore achieves its functionality through several key components:

* **`AddZentientResultsAspNetCore()`**: An extension method for `IServiceCollection` that registers all necessary services, including custom `ProblemDetailsFactory` and options for configuring HTTP status code mappings.
* **`ProblemDetailsResultFilter`**: An `IResultFilter` (for MVC Controllers) that intercepts `IResult` or `IResult<T>` instances returned from controller actions and transforms them into `IActionResult` based on their success or failure state.
* **`ZentientResultEndpointFilter`**: An `IEndpointFilter` (for Minimal APIs) that provides similar interception and transformation capabilities for Minimal API endpoints.
* **`ToActionResult()` Extension Method**: A convenient extension for `IResult` and `IResult<T>` to explicitly convert a result into an `IActionResult`, useful when you need direct control or are not relying on global filters.
* **Built-in Status Code Mapping**: An intelligent system that maps `Zentient.Results.ErrorCategory` values (e.g., `NotFound`, `Validation`, `Authentication`) to conventional HTTP status codes (e.g., 404, 400, 401). This mapping is fully customizable.
* **`ZentientProblemDetailsOptions`**: Configuration options specific to how Zentient.Results.AspNetCore constructs `ProblemDetails` objects, including base URIs for problem types and custom status code mappings.

By using Zentient.Results.AspNetCore, you equip your ASP.NET Core application with a robust, opinionated, and efficient way to handle operational outcomes, leading to cleaner code and more reliable APIs.
