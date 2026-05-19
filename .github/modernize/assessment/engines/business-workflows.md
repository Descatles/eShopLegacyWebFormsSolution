# Core Business Workflows

The application supports catalog management workflows for browsing, creating, editing, viewing, and deleting product catalog items. Users interact through Web Forms pages backed by a single catalog service context.

## Domain Entities

| Entity | Service / Bounded Context | Description | Key Relationships |
|---|---|---|---|
| CatalogItem | Catalog Management | Product listing item with price and stock lifecycle fields | Belongs to one CatalogBrand and one CatalogType |
| CatalogBrand | Catalog Management | Brand taxonomy for products | One brand can be referenced by many catalog items |
| CatalogType | Catalog Management | Type/category taxonomy for products | One type can be referenced by many catalog items |

## Service-to-Domain Mapping

| Service | Domain Context | Owned Entities | External Dependencies |
|---|---|---|---|
| eShopLegacyWebForms (`ICatalogService`) | Catalog Management | CatalogItem, CatalogBrand, CatalogType | SQL Server LocalDB via EF6 |

## Primary Workflows

### Workflow 1: Browse catalog with pagination

1. User opens `/Default` route (optionally with page/size route values).
2. Page controller requests `GetCatalogItemsPaginated` from `ICatalogService`.
3. Service fetches items with related brand/type and returns paginated model.
4. Page binds model data and renders product list with next/previous links.

Business rules involved: default page index/size fallback and route-based pagination behavior.

### Workflow 2: Create catalog item

1. User opens `/Catalog/Create` and submits form.
2. Page validates model state.
3. Page maps form values into `CatalogItem`.
4. Service assigns HiLo-generated ID and saves item.
5. User is redirected to catalog list.

Business rules involved: create only when page model state is valid.

### Workflow 3: Edit or delete existing catalog item

1. User navigates to `/Catalog/Edit/{id}` or `/Catalog/Delete/{id}`.
2. Page loads item by ID from service.
3. For edit, page validates and persists modified values.
4. For delete, page executes item removal.
5. User is redirected to catalog list.

Business rules involved: operations are tied to existing item identity from route data.

## Cross-Service Data Flows

No multi-service aggregation flow exists; all business data is served from one service and one database. There is no circuit breaker fallback path across services because there are no downstream service dependencies beyond the local data store.

## Business Workflow Sequence

```mermaid
sequenceDiagram
    participant User as "Catalog User"
    participant CreatePage as "Create/Edit/Delete Page"
    participant Service as "ICatalogService"
    participant Entity as "CatalogItem"
    participant DB as "Catalog Database"

    User->>CreatePage: Submit catalog form action
    CreatePage->>CreatePage: Validate page model state
    alt Validation succeeds
        CreatePage->>Entity: Build or update catalog item model
        CreatePage->>Service: Create or update or remove item
        Service->>DB: Persist state change
        DB-->>Service: Commit successful
        Service-->>CreatePage: Operation completed
        CreatePage-->>User: Redirect to catalog list
    else Validation fails
        Note over CreatePage: Keep user on page and show validation errors
        CreatePage-->>User: Render form with errors
    end
```

## Business Rules & Decision Logic

- Catalog write operations only execute when `ModelState.IsValid` in create/edit workflows.
- Pagination defaults to index `0` and size `10` when route parameters are absent.
- `CatalogItem` pricing and stock inputs are constrained by data annotations (range and decimal format checks).
- `UseMockData` controls whether workflows run against in-memory mock data or the EF-backed database service.
- Database initialization and seed data loading occur conditionally based on startup configuration.
