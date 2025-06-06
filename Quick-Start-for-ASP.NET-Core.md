# Installation and Quick Start for ASP.NET Core

This guide will walk you through installing Zentient.Results.AspNetCore and quickly setting up your ASP.NET Core application to leverage its powerful functional result handling with automatic Problem Details generation.

## 1. Installation

The first step is to add the `Zentient.Results.AspNetCore` NuGet package to your ASP.NET Core project.

### Using .NET CLI

Open your terminal or command prompt, navigate to your project directory, and run the following command:

```bash
dotnet add package Zentient.Results.AspNetCore --version 0.1.0
```

Using NuGet Package Manager Console
In Visual Studio, go to Tools > NuGet Package Manager > Package Manager Console and execute:
```
Install-Package Zentient.Results.AspNetCore -Version 0.1.0
```

Using Visual Studio's Manage NuGet Packages UI
 * Right-click on your project in the Solution Explorer and select Manage NuGet Packages....
 * Go to the Browse tab.
 * Search for Zentient.Results.AspNetCore.
 * Select the package and click Install. Ensure you select version 0.1.0 if not already selected.
2. Quick Start: Integrating Zentient.Results.AspNetCore
Once installed, you need to configure your ASP.NET Core application to use Zentient.Results.AspNetCore. This involves adding the necessary services and filters in your Program.cs (or Startup.cs for older projects).

Step-by-Step Setup in Program.cs
 * Open your Program.cs file.
 * Add the necessary using statements at the top:
   using Zentient.Results; // For IResult and Result types
using Zentient.Results.AspNetCore; // For Zentient.Results.AspNetCore extensions and filters
using Microsoft.AspNetCore.Mvc; // If you are using MVC Controllers

 * Register Zentient.Results.AspNetCore services. Call AddZentientResultsAspNetCore on your IServiceCollection instance. This method configures the necessary services, including Problem Details integration.
   You can also optionally configure Microsoft.AspNetCore.Http.ProblemDetailsOptions and ZentientProblemDetailsOptions here.

```
   var builder = WebApplication.CreateBuilder(args);

// Add Zentient.Results.AspNetCore services and configure options
builder.Services.AddZentientResultsAspNetCore(
    // Optional: Configure global ASP.NET Core ProblemDetailsOptions
    configureMvcProblemDetails: options =>
    {
        options.IncludeExceptionDetails = builder.Environment.IsDevelopment();
        options.ShouldIncludeClientValidationDetails = true; // Example: Include client validation details
    },
    // Optional: Configure Zentient-specific ProblemDetails options
    configureZentientProblemDetails: options =>
    {
        options.ProblemTypeBaseUri = "[https://yourdomain.com/problems/](https://yourdomain.com/problems/)"; // Base URI for problem 'type'
        // Example: Customize specific error code to HTTP status mappings
        options.StatusCodeMappings.Add("USER_INVALID_EMAIL", StatusCodes.Status400BadRequest);
    });

// ... other service registrations (e.g., controllers, swagger)
```

 * Integrate with your API style (MVC Controllers or Minimal APIs):
   * For MVC Controllers:
     If you are using MVC controllers, you need to add the ProblemDetailsResultFilter to your MVC options. This filter intercepts IResult return types and automatically converts them into appropriate HTTP responses.
  
```
   builder.Services.AddControllers(options =>
{
    // IMPORTANT: Add the ProblemDetailsResultFilter globally for MVC controllers
    options.Filters.AddService<ProblemDetailsResultFilter>();
}).AddJsonOptions(options =>
{
    // Optional: Configure JSON serialization (e.g., camelCase for properties)
    options.JsonSerializerOptions.PropertyNamingPolicy = JsonNamingPolicy.CamelCase;
});
```

   * For Minimal APIs:
     After app.UseRouting() and app.UseAuthorization(), call UseZentientResultsForMinimalApi(). This extension method applies the ZentientResultEndpointFilter globally to all Minimal API endpoints that return IResult or IResult<T>.

```
     var app = builder.Build();

app.UseRouting();
app.UseAuthorization();

// IMPORTANT: Apply the ZentientResultEndpointFilter globally for Minimal APIs
app.UseZentientResultsForMinimalApi();

// ... other app configurations (e.g., app.MapControllers(), app.MapEndpoints())
```

3. Using IResult in Your API Endpoints
Now you can start returning IResult or IResult<T> directly from your controller actions or Minimal API endpoints. Zentient.Results.AspNetCore will handle the conversion to HTTP responses.
Example: MVC Controller

```
using Microsoft.AspNetCore.Mvc;
using Zentient.Results;
using System.Net.Mime; // For MediaTypeNames

namespace MyAspNetCoreApp.Controllers;

[ApiController]
[Route("[controller]")]
[Produces(MediaTypeNames.Application.Json)] // Ensure JSON output for consistency
public class ProductsController : ControllerBase
{
    // Simulate a service call that returns an IResult<T>
    private IResult<Product> GetProductFromService(int id)
    {
        if (id <= 0)
        {
            // Returns an error with Validation category (maps to 400 Bad Request)
            return Result.Validation<Product>(
                new ErrorInfo(ErrorCategory.Validation, "PRODUCT_ID_INVALID", "Product ID must be a positive integer."));
        }

        if (id == 1)
        {
            // Returns a successful result with a value (maps to 200 OK)
            return Result.Success(new Product { Id = 1, Name = "Smartphone", Price = 999.99m });
        }

        // Returns a failure with NotFound category (maps to 404 Not Found)
        return Result.Failure<Product>(
            new ErrorInfo(ErrorCategory.NotFound, "PRODUCT_NOT_FOUND", $"Product with ID {id} not found."));
    }

    // Simulate a service call that returns a void IResult
    private IResult UpdateProductStatus(int id, bool isActive)
    {
        if (id < 100)
        {
            // Returns a general error (maps to 500 Internal Server Error by default)
            return Result.Failure(new ErrorInfo(ErrorCategory.General, "UPDATE_FAILED", "Failed to update product due to an internal issue."));
        }
        // Returns a success with Accepted status (maps to 202 Accepted)
        return Result.Success(ResultStatuses.Accepted);
    }


    [HttpGet("{id}")]
    [ProducesResponseType(typeof(Product), StatusCodes.Status200OK)]
    [ProducesResponseType(typeof(ProblemDetails), StatusCodes.Status400BadRequest)]
    [ProducesResponseType(typeof(ProblemDetails), StatusCodes.Status404NotFound)]
    public IActionResult GetById(int id)
    {
        // Simply return the IResult. The filter will handle the HTTP response.
        return GetProductFromService(id).ToActionResult(); // .ToActionResult() explicitly converts IResult to IActionResult
                                                         // It's optional if the filter is applied globally, but good for clarity.
    }

    [HttpPut("{id}/status")]
    [ProducesResponseType(StatusCodes.Status202Accepted)]
    [ProducesResponseType(typeof(ProblemDetails), StatusCodes.Status500InternalServerError)]
    public IActionResult UpdateStatus(int id, [FromQuery] bool isActive)
    {
        return UpdateProductStatus(id, isActive).ToActionResult();
    }
}

public class Product
{
    public int Id { get; set; }
    public string Name { get; set; } = string.Empty;
    public decimal Price { get; set; }
}

Example: Minimal API
// Program.cs (continued from setup)

// Define your Minimal API endpoints
app.MapGet("/api/items/{id}", (int id) =>
{
    if (id <= 0)
    {
        return Result.Validation<string>(
            new ErrorInfo(ErrorCategory.Validation, "ITEM_ID_INVALID", "Item ID must be positive."));
    }
    if (id == 50)
    {
        return Result.Success("Found Item 50!");
    }
    return Result.Failure<string>(
        new ErrorInfo(ErrorCategory.NotFound, "ITEM_NOT_FOUND", $"Item with ID {id} was not found."));
})
// If not using .UseZentientResultsForMinimalApi() globally, add the filter per endpoint:
// .AddEndpointFilter<ZentientResultEndpointFilter>();
.WithName("GetItemById");

app.MapPost("/api/process", () =>
{
    // Simulate a successful void operation
    return Result.Success(); // Maps to 200 OK by default
})
// If not using .UseZentientResultsForMinimalApi() globally, add the filter per endpoint:
// .AddEndpointFilter<ZentientResultEndpointFilter>();
.WithName("ProcessSomething");

// ... call app.Run()
```

What Happens Behind the Scenes?
When you return an IResult from your API endpoint:
 * If result.IsSuccess is true:
   * For IResult<T>, the T value is returned with an HTTP 200 OK (or the status code from result.Status if provided, e.g., Result.Success(ResultStatuses.Created) maps to HTTP 201 Created).
   * For IResult (void), HTTP 200 OK (or result.Status code) is returned with no content or a success message if result.Messages contains any.
 * If result.IsFailure is true:
   * A ProblemDetails (or ValidationProblemDetails for ErrorCategory.Validation) object is generated.
   * The HTTP status code is determined based on the ErrorCategory and the configured status mappings.
   * The Errors collection from your IResult is included in the ProblemDetails extensions property under the key zentientErrors.
   * A traceId extension is automatically added, aligning with ASP.NET Core's default trace ID.

You are now all set to build robust and explicit APIs using Zentient.Results.AspNetCore! Explore the rest of the wiki for more detailed guides and advanced usage.

