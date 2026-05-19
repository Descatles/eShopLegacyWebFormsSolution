# API & Service Communication Contracts

The application exposes a page-route based HTTP surface for catalog browsing and CRUD operations. Communication is primarily synchronous and in-process between page controllers and the catalog service layer.

## Service Catalog

| Service | Port | Category | Purpose |
|---|---|---|---|
| eShopLegacyWebForms | IIS/IIS Express default HTTP port | API Layer | Hosts Web Forms pages and route-based catalog operations |

## API Endpoints Inventory

| Service | Method | Path | Request Type | Response Type |
|---|---|---|---|---|
| eShopLegacyWebForms | GET | /Default | Route params `index,size` optional | HTML catalog list page |
| eShopLegacyWebForms | GET | /Catalog/Create | None | HTML create form |
| eShopLegacyWebForms | POST | /Catalog/Create | Form values mapped to `CatalogItem` | Redirect to home |
| eShopLegacyWebForms | GET | /Catalog/Edit/{id} | Path param `id` | HTML edit form with `CatalogItem` |
| eShopLegacyWebForms | POST | /Catalog/Edit/{id} | Form values mapped to `CatalogItem` | Redirect to home |
| eShopLegacyWebForms | GET | /Catalog/Details/{id} | Path param `id` | HTML details page |
| eShopLegacyWebForms | GET | /Catalog/Delete/{id} | Path param `id` | HTML delete confirmation |
| eShopLegacyWebForms | POST | /Catalog/Delete/{id} | Path param `id` | Redirect to home |

## Management & Observability Endpoints

| Service | Endpoint | Custom Metrics (if any) |
|---|---|---|
| eShopLegacyWebForms | Application Insights telemetry modules | No explicit custom application metrics found |

## DTOs & Contracts

The API contract is page/form based rather than JSON DTO endpoints. `CatalogItem` is the primary request and response model for create/edit/details workflows, while `CatalogBrand` and `CatalogType` are lookup models used in dropdown lists. `PaginatedItemsViewModel<CatalogItem>` acts as the read model for the catalog list page. Model classes are mutable C# classes; no immutable record-based contracts were found.

## Communication Patterns

The communication model is synchronous HTTP page requests into Web Forms page controllers, then synchronous service calls to `ICatalogService`, followed by EF6 database access through `CatalogDBContext`. No asynchronous message broker, circuit breaker, retry framework, service discovery, or API gateway composition pattern was detected. Startup ordering is simple application initialization (`Application_Start`) with DI and optional database initializer setup. Security posture is minimal at API contract level: no explicit API authentication, authorization policies, or TLS enforcement are defined in application code/configuration.

## Service Technology Matrix

| Service | Web | Data Access | Discovery | Gateway | Actuator | Cache | Metrics |
|---|---|---|---|---|---|---|---|
| eShopLegacyWebForms | ASP.NET Web Forms | Entity Framework 6 | None | None | None | None detected | Application Insights |

## Service Communication Sequence

```mermaid
sequenceDiagram
    participant User as "User Browser"
    participant Page as "Web Forms Page"
    participant Svc as "ICatalogService"
    participant Db as "CatalogDBContext"
    participant Sql as "SQL Server LocalDB"

    User->>Page: GET /Default/index/0/size/10
    Page->>Svc: GetCatalogItemsPaginated(size, index)
    Svc->>Db: Query catalog items with brand and type
    Db->>Sql: Execute SQL query
    Sql-->>Db: Catalog rows
    Db-->>Svc: CatalogItem list
    Svc-->>Page: PaginatedItemsViewModel<CatalogItem>
    Page-->>User: HTML catalog listing

    User->>Page: POST /Catalog/Create (form data)
    Page->>Svc: CreateCatalogItem(CatalogItem)
    Svc->>Db: Add and SaveChanges
    Db->>Sql: INSERT Catalog
    Sql-->>Db: Commit
    Db-->>Svc: Success
    Svc-->>Page: Complete
    Page-->>User: Redirect to home page
```
