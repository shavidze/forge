# Backend Primitives Catalog

4 primitives for .NET backend projects. Each primitive includes the full content template that gets written to `.claude/primitives/{NAME}.md`.

---

## 1. API_RESPONSE

**Trigger:** ASP.NET Core detected
**Description:** Standard API response envelope — every endpoint returns the same shape

### Template Content

```markdown
# API_RESPONSE

## Rule
Every API endpoint MUST return a standardized response envelope. No naked objects, no inconsistent shapes.

## Envelope Shape
```csharp
public class ApiResponse<T>
{
    public bool Success { get; set; }
    public T? Data { get; set; }
    public ApiError? Error { get; set; }
    public ApiMeta? Meta { get; set; }
}

public class ApiError
{
    public string Code { get; set; } = string.Empty;
    public string Message { get; set; } = string.Empty;
    public Dictionary<string, string[]>? Details { get; set; }
}

public class ApiMeta
{
    public int? Page { get; set; }
    public int? PageSize { get; set; }
    public int? TotalCount { get; set; }
    public int? TotalPages { get; set; }
}
```

## Success Response
```json
{
  "success": true,
  "data": { "id": 1, "name": "Product A" },
  "error": null,
  "meta": null
}
```

## Error Response
```json
{
  "success": false,
  "data": null,
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "One or more validation errors occurred.",
    "details": {
      "name": ["Name is required."],
      "price": ["Price must be greater than 0."]
    }
  },
  "meta": null
}
```

## Paginated Response
```json
{
  "success": true,
  "data": [{ "id": 1 }, { "id": 2 }],
  "error": null,
  "meta": { "page": 1, "pageSize": 20, "totalCount": 54, "totalPages": 3 }
}
```
```

---

## 2. ERROR_TAXONOMY

**Trigger:** ASP.NET Core detected
**Description:** Categorized error codes with consistent HTTP status mapping

### Template Content

```markdown
# ERROR_TAXONOMY

## Rule
All errors must use a defined error code. Never return a raw exception message to the client.

## Error Categories

| Category | HTTP Status | Error Codes |
|----------|------------|-------------|
| Validation | 400 | `VALIDATION_ERROR`, `INVALID_FORMAT`, `MISSING_FIELD` |
| Authentication | 401 | `UNAUTHORIZED`, `TOKEN_EXPIRED`, `INVALID_TOKEN` |
| Authorization | 403 | `FORBIDDEN`, `INSUFFICIENT_ROLE`, `RESOURCE_OWNER_ONLY` |
| Not Found | 404 | `NOT_FOUND`, `USER_NOT_FOUND`, `PRODUCT_NOT_FOUND` |
| Conflict | 409 | `DUPLICATE_ENTRY`, `ALREADY_EXISTS`, `CONCURRENT_UPDATE` |
| Rate Limit | 429 | `RATE_LIMIT_EXCEEDED` |
| Internal | 500 | `INTERNAL_ERROR`, `SERVICE_UNAVAILABLE` |

## Implementation
```csharp
public class AppException : Exception
{
    public string Code { get; }
    public int StatusCode { get; }
    public Dictionary<string, string[]>? Details { get; }

    public AppException(string code, string message, int statusCode = 400,
        Dictionary<string, string[]>? details = null) : base(message)
    {
        Code = code;
        StatusCode = statusCode;
        Details = details;
    }
}

// Usage
throw new AppException("NOT_FOUND", "Product not found.", 404);
throw new AppException("VALIDATION_ERROR", "Validation failed.", 400,
    new() { ["price"] = new[] { "Must be greater than 0." } });
```

## Global Exception Handler
Register a middleware that catches `AppException` and returns the proper `ApiResponse<T>` envelope with the correct HTTP status code. Unhandled exceptions return `INTERNAL_ERROR` (500) with a generic message in production.
```

---

## 3. MINIMAL_CONTROLLER

**Trigger:** ASP.NET Core detected
**Description:** Controllers are thin — validation, call service, return response. No business logic in controllers.

### Template Content

```markdown
# MINIMAL_CONTROLLER

## Rule
Controllers MUST be thin. They do exactly 3 things:
1. Validate input (or delegate to FluentValidation)
2. Call a service method
3. Return the response

No business logic. No database access. No complex conditionals.

## Do
```csharp
[ApiController]
[Route("api/[controller]")]
public class ProductsController : ControllerBase
{
    private readonly IProductService _productService;

    public ProductsController(IProductService productService)
    {
        _productService = productService;
    }

    [HttpGet("{id}")]
    public async Task<ActionResult<ApiResponse<ProductDto>>> GetById(int id)
    {
        var product = await _productService.GetByIdAsync(id);
        return Ok(ApiResponse<ProductDto>.Ok(product));
    }

    [HttpPost]
    public async Task<ActionResult<ApiResponse<ProductDto>>> Create(CreateProductRequest request)
    {
        var product = await _productService.CreateAsync(request);
        return CreatedAtAction(nameof(GetById), new { id = product.Id },
            ApiResponse<ProductDto>.Ok(product));
    }
}
```

## Don't
```csharp
[HttpPost]
public async Task<ActionResult> Create(CreateProductRequest request)
{
    // BAD: business logic in controller
    if (await _context.Products.AnyAsync(p => p.Name == request.Name))
        return BadRequest("Product already exists");

    var product = new Product { Name = request.Name, Price = request.Price };
    _context.Products.Add(product);
    await _context.SaveChangesAsync();

    return Ok(product);
}
```

## Controller Responsibilities
- Route mapping (`[HttpGet]`, `[HttpPost]`, etc.)
- Input binding (model binding, `[FromBody]`, `[FromQuery]`)
- Authorization attributes (`[Authorize(Roles = "Admin")]`)
- Calling exactly one service method
- Returning the result wrapped in `ApiResponse<T>`
```

---

## 4. HYBRID_REPOSITORY

**Trigger:** Both EF Core and Dapper detected
**Description:** EF Core for writes and simple queries, Dapper for complex reads and reports

### Template Content

```markdown
# HYBRID_REPOSITORY

## Rule
Use the right tool for the right job:
- **EF Core** — writes (insert, update, delete), simple queries, transactions, migrations
- **Dapper** — complex reads, reporting queries, stored procedures, performance-critical queries

## Pattern
```csharp
public interface IProductRepository
{
    // EF Core — writes
    Task<Product> CreateAsync(Product product);
    Task UpdateAsync(Product product);
    Task DeleteAsync(int id);
    Task<Product?> GetByIdAsync(int id);

    // Dapper — complex reads
    Task<IEnumerable<ProductListDto>> GetFilteredListAsync(ProductFilter filter);
    Task<ProductDetailDto?> GetDetailAsync(int id);
    Task<DashboardStatsDto> GetDashboardStatsAsync();
}

public class ProductRepository : IProductRepository
{
    private readonly AppDbContext _context;
    private readonly IDbConnection _connection;

    // EF Core write
    public async Task<Product> CreateAsync(Product product)
    {
        _context.Products.Add(product);
        await _context.SaveChangesAsync();
        return product;
    }

    // Dapper complex read
    public async Task<IEnumerable<ProductListDto>> GetFilteredListAsync(ProductFilter filter)
    {
        const string sql = @"
            SELECT p.Id, p.Name, p.Price, c.Name AS CategoryName,
                   COUNT(r.Id) AS ReviewCount, AVG(r.Rating) AS AvgRating
            FROM Products p
            JOIN Categories c ON p.CategoryId = c.Id
            LEFT JOIN Reviews r ON r.ProductId = p.Id
            WHERE (@CategoryId IS NULL OR p.CategoryId = @CategoryId)
              AND (@MinPrice IS NULL OR p.Price >= @MinPrice)
              AND (@MaxPrice IS NULL OR p.Price <= @MaxPrice)
            GROUP BY p.Id, p.Name, p.Price, c.Name
            ORDER BY p.CreatedAt DESC
            OFFSET @Offset ROWS FETCH NEXT @PageSize ROWS ONLY";

        return await _connection.QueryAsync<ProductListDto>(sql, filter);
    }
}
```

## Stored Procedure Pattern
```csharp
// For complex business queries, use stored procedures via Dapper
public async Task<DashboardStatsDto> GetDashboardStatsAsync()
{
    return await _connection.QuerySingleAsync<DashboardStatsDto>(
        "sp_GetDashboardStats",
        commandType: CommandType.StoredProcedure
    );
}
```

## When to Use What
| Operation | Use | Why |
|-----------|-----|-----|
| Insert/Update/Delete | EF Core | Change tracking, validation, transactions |
| Simple GetById | EF Core | Simple, includes navigation properties |
| Filtered list with joins | Dapper | Performance, complex SQL |
| Reports/aggregations | Dapper | Raw SQL is clearer for complex queries |
| Stored procedures | Dapper | Direct SP execution |
| Migrations | EF Core | Schema management |
```
