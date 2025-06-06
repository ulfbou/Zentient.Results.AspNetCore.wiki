# Core Philosophy and Design Principles

Zentient.Results.AspNetCore is built upon a core philosophy rooted in functional programming principles and modern API design best practices. It aims to elevate the standard of error handling and response formatting in ASP.NET Core applications by promoting explicitness, consistency, and separation of concerns.

## 1. Embrace the "Result" Pattern

The foundational principle is the adoption of the [Zentient.Results](https://github.com/ulfbou/Zentient.Results.AspNetCore/wiki/Zentient.Results-Core-Library-Wiki) library's `IResult` type. This pattern, often referred to as "Railway-Oriented Programming" or "Either type," dictates that an operation's outcome should be represented by a type that explicitly handles both success and failure states, rather than relying on exceptions for control flow.

* **Explicitness**: Methods return `IResult` (or `IResult<T>`), immediately signaling to the caller that the operation might not succeed and that its outcome needs to be checked. This is more transparent than throwing exceptions, which can be hidden or unexpected.
* **Immutability**: `IResult` instances are immutable, ensuring that once an outcome is determined, it cannot be inadvertently changed, contributing to predictability.
* **Composability**: The `Result` pattern encourages fluent chaining operations (like `Map`, `Bind`, `Then`), allowing complex business logic to be composed from smaller, predictable functions.

## 2. Standardized Error Communication with RFC 7807 Problem Details

A key design goal is to standardize error communication over HTTP. Instead of ad-hoc error JSON structures or relying solely on HTTP status codes, Zentient.Results.AspNetCore heavily leverages [RFC 7807 Problem Details](https://datatracker.ietf.org/doc/html/rfc7807).

* **Machine-Readable Errors**: Problem Details provide a rich, structured format for conveying API errors, including a `type` (URI), `title`, `detail`, `status`, and `instance`. This makes it easier for client applications to programmatically handle different error scenarios.
* **Consistency Across the API**: By automatically translating `IResult` failures into Problem Details, the library ensures that all error responses from your ASP.NET Core application adhere to a single, well-defined standard, regardless of the underlying cause.
* **Enhanced Debuggability**: Problem Details allow for additional `extensions`, which Zentient.Results.AspNetCore uses to embed the detailed `ErrorInfo` objects (from Zentient.Results) and a `traceId`. This provides invaluable context for debugging and logging.

## 3. Clear Separation of Concerns

Zentient.Results.AspNetCore champions a clear separation between:

* **Domain Logic**: This layer should produce `IResult` outcomes, focusing purely on business rules and data transformations, free from HTTP concerns.
* **Application/API Layer**: This layer (your controllers or Minimal API endpoints) consumes the `IResult` from the domain logic and, with the help of Zentient.Results.AspNetCore, translates it into the appropriate HTTP response.

This separation enhances testability (domain logic doesn't need HTTP mocks), maintainability (changes in API response format don't necessarily impact domain logic), and overall code clarity.

## 4. Opinionated yet Extensible Defaults

The library provides sensible, opinionated defaults for common scenarios, but also offers extensive customization options.

* **Default Status Mappings**: It comes with built-in mappings from `Zentient.Results.ErrorCategory` (e.g., `Validation`, `NotFound`, `Authentication`) to standard HTTP status codes (e.g., 400, 404, 401). This helps developers quickly get started with sane defaults.
* **Customization**: Developers can override default status mappings, define custom problem type URIs, and extend Problem Details with additional information via `ZentientProblemDetailsOptions`. This flexibility ensures the library can adapt to specific project requirements without sacrificing the core benefits.

## 5. Seamless Integration with ASP.NET Core Ecosystem

Zentient.Results.AspNetCore is designed to feel like a natural extension of ASP.NET Core.

* **`IResultFilter` and `IEndpointFilter`**: It leverages ASP.NET Core's built-in filter mechanisms (`ProblemDetailsResultFilter` for MVC, `ZentientResultEndpointFilter` for Minimal APIs) to seamlessly intercept and process `IResult` instances without requiring changes to the core framework.
* **Dependency Injection**: All configurations and internal services are registered via standard .NET Core Dependency Injection, making it easy to manage and test.
* **Familiar API**: The extension methods and configuration options are designed to align with common ASP.NET Core patterns.

In summary, Zentient.Results.AspNetCore's philosophy is to empower developers to build resilient, understandable, and maintainable ASP.NET Core APIs by bringing the power of explicit functional results and standardized error communication to the forefront.
