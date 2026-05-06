# EF Core Query & Performance Examples

Small ASP.NET Core Web API demo showing common EF Core backend patterns:

- Projection instead of overusing Include
- Include vs projection comparison
- Inner join
- Left join using GroupJoin + SelectMany + DefaultIfEmpty
- SelectMany for flattening one-to-many relationships
- AsNoTracking for read-only queries
- Pagination with Skip/Take
- ToQueryString for SQL preview/debugging
- Simple indexing examples

## Run

```bash
dotnet restore
dotnet run
```

Open Swagger:

```text
https://localhost:xxxx/swagger
