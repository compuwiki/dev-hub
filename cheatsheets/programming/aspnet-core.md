# ASP.NET Core

.NET 10 (LTS). Minimal API with EF Core; the code below was built and tested with SDK 10.0.405.
Docs: <https://learn.microsoft.com/aspnet/core>

## CLI

```bash
dotnet new web -n Api                  # empty web app
dotnet new xunit -n Api.Tests          # test project
dotnet add Api package Microsoft.EntityFrameworkCore.Sqlite
dotnet add Api.Tests reference Api
dotnet add Api.Tests package Microsoft.AspNetCore.Mvc.Testing
dotnet run --project Api
dotnet watch --project Api             # hot reload
dotnet test Api.Tests
dotnet publish Api -c Release -o out

dotnet tool install --global dotnet-ef
dotnet add Api package Microsoft.EntityFrameworkCore.Design
dotnet ef migrations add Initial --project Api
dotnet ef database update --project Api
```

## A whole API (`Program.cs`)

```csharp
using System.ComponentModel.DataAnnotations;
using Microsoft.EntityFrameworkCore;

var builder = WebApplication.CreateBuilder(args);

// Services (dependency injection container)
var connection = builder.Configuration.GetConnectionString("Todos") ?? "Data Source=todos.db";
builder.Services.AddDbContext<TodoDb>(o => o.UseSqlite(connection)); // scoped: one per request
builder.Services.AddValidation();      // .NET 10: validates DataAnnotations in minimal APIs
builder.Services.AddProblemDetails();  // errors as RFC 9457 JSON

var app = builder.Build();

// Middleware pipeline: order matters
app.UseExceptionHandler();
app.UseStatusCodePages();

using (var scope = app.Services.CreateScope())
    scope.ServiceProvider.GetRequiredService<TodoDb>().Database.EnsureCreated(); // demo only: use migrations

var todos = app.MapGroup("/todos");

todos.MapGet("/", async (TodoDb db) =>
    await db.Todos.AsNoTracking().OrderBy(t => t.Id).ToListAsync());

todos.MapGet("/{id:int}", async (int id, TodoDb db) =>
    await db.Todos.FindAsync(id) is { } todo ? Results.Ok(todo) : Results.NotFound());

todos.MapPost("/", async (NewTodo input, TodoDb db) =>
{
    var todo = new Todo { Title = input.Title };
    db.Add(todo);
    await db.SaveChangesAsync();
    return Results.Created($"/todos/{todo.Id}", todo);
});

todos.MapDelete("/{id:int}", async (int id, TodoDb db) =>
    await db.Todos.Where(t => t.Id == id).ExecuteDeleteAsync() == 0
        ? Results.NotFound()
        : Results.NoContent());

app.Run();

public record NewTodo([Required, StringLength(100)] string Title);

public class Todo
{
    public int Id { get; set; }
    public required string Title { get; set; }
}

public class TodoDb(DbContextOptions<TodoDb> options) : DbContext(options)
{
    public DbSet<Todo> Todos => Set<Todo>();
}
```

## Integration tests

The real app in memory, with its own database file.

```csharp
using System.Net;
using System.Net.Http.Json;
using Microsoft.AspNetCore.Hosting;
using Microsoft.AspNetCore.Mvc.Testing;

public class TodoTests(WebApplicationFactory<Program> factory) : IClassFixture<WebApplicationFactory<Program>>
{
    private readonly HttpClient client = factory
        .WithWebHostBuilder(b => b.UseSetting("ConnectionStrings:Todos", $"Data Source={Path.GetTempFileName()}"))
        .CreateClient();

    [Fact]
    public async Task Creating_a_todo_returns_201_and_it_can_be_read_back()
    {
        var created = await client.PostAsJsonAsync("/todos", new { title = "study" });
        Assert.Equal(HttpStatusCode.Created, created.StatusCode);

        var read = await client.GetAsync(created.Headers.Location);
        Assert.Contains("study", await read.Content.ReadAsStringAsync());
    }

    [Fact]
    public async Task Empty_title_is_rejected_with_400()
    {
        var response = await client.PostAsJsonAsync("/todos", new { title = "" });
        Assert.Equal(HttpStatusCode.BadRequest, response.StatusCode);
    }
}
```

## Concepts to explain out loud

| Topic | Short answer |
|---|---|
| Service lifetimes | `Singleton`: one per app. `Scoped`: one per request. `Transient`: one per resolution. A singleton must not depend on a scoped service. |
| Middleware | Each component can act before and after the next one, or stop the request. Errors and HTTPS first; authentication before authorization. |
| Minimal APIs or controllers | Minimal: little ceremony, route groups and filters. Controllers: `[ApiController]`, automatic 400, convenient in large or older codebases. |
| `async`/`await` | Frees the thread while waiting for I/O. Never block with `.Result` or `.Wait()`; pass the `CancellationToken` on. |
| `IQueryable` or `IEnumerable` | `IQueryable` becomes SQL and runs in the database; after `ToListAsync()` the rest runs in memory. |
| N+1 queries | One query per row. Fix with `Include`, or better a `Select` of only what is needed. |
| Tracking | `AsNoTracking()` for reads; tracked entities for updates. |
| Configuration | `appsettings.json`, then `appsettings.{Environment}.json`, then user secrets (development), environment variables and command line. Later wins. |
| Secrets | Never in git: user secrets locally, a key vault or pipeline secrets elsewhere. |

## Security

```csharp
// dotnet add package Microsoft.AspNetCore.Authentication.JwtBearer
builder.Services.AddAuthentication().AddJwtBearer();   // reads Authentication:Schemes:Bearer
builder.Services.AddAuthorizationBuilder()
    .AddPolicy("admin", p => p.RequireRole("admin"));

app.UseAuthentication();
app.UseAuthorization();

todos.MapDelete("/{id:int}", Handler).RequireAuthorization("admin");
```

- Authentication says who you are (401); authorization says what you may do (403).
- EF Core parameterizes LINQ and `FromSql($"... {value}")`; never concatenate into `FromSqlRaw`.
- Return DTOs, not entities: it avoids over-posting and leaking columns.
- HTTPS, CORS limited to known origins, rate limiting (`AddRateLimiter`).

## REST

`GET` reads, `POST` creates (201 + `Location`), `PUT` replaces, `PATCH` changes part, `DELETE` removes (204).
`GET`, `PUT` and `DELETE` are idempotent. 400 bad input, 401, 403, 404, 409 conflict, 500 our fault.

## Practice

1. Add `PUT /todos/{id}` with validation and a test for 404.
2. Replace `EnsureCreated` with migrations.
3. Add pagination (`Skip`/`Take`) with a maximum page size.
4. Move the queries to a service registered as scoped, and explain why not singleton.
