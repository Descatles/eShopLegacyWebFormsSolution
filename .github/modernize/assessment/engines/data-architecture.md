# Data Architecture & Persistence Layer

The data layer uses Entity Framework 6 over a SQL Server LocalDB catalog database, with three core entities and initializer-driven seed data. Persistence is centralized in a single DbContext.

## Database Configuration

| Service/Module | DB Type | Profile | Driver | Connection | Migration Tool |
|---|---|---|---|---|---|
| eShopLegacyWebForms | SQL Server LocalDB | Default Web.config profile | System.Data.SqlClient | `CatalogDBContext` connection string to `MSSQLLocalDB` | EF6 database initializer (`CreateDatabaseIfNotExists`) and SQL scripts |

## Data Ownership per Service

| Service | Tables Owned | ORM Framework | Caching | Notes |
|---|---|---|---|---|
| eShopLegacyWebForms | Catalog, CatalogBrand, CatalogType | Entity Framework 6 | None detected | Single service owns all catalog tables and seed lifecycle |

## Entity Model

```mermaid
erDiagram
    CatalogBrand ||--o{ Catalog : "brands"
    CatalogType ||--o{ Catalog : "types"

    Catalog {
        int Id PK
        string Name
        string Description
        decimal Price
        string PictureFileName
        int CatalogBrandId FK
        int CatalogTypeId FK
        int AvailableStock
        int RestockThreshold
        int MaxStockThreshold
        bool OnReorder
    }

    CatalogBrand {
        int Id PK
        string Brand
    }

    CatalogType {
        int Id PK
        string Type
    }
```

## Key Repository Methods

| Service | Repository | Notable Methods | Purpose |
|---|---|---|---|
| eShopLegacyWebForms | `CatalogService` + `CatalogDBContext` | `GetCatalogItemsPaginated(int pageSize, int pageIndex)` | Returns paginated catalog list with brand/type eager loading |
| eShopLegacyWebForms | `CatalogService` + `CatalogDBContext` | `FindCatalogItem(int id)` | Loads one catalog item including related brand/type |
| eShopLegacyWebForms | `CatalogService` + `CatalogDBContext` | `CreateCatalogItem(CatalogItem)` | Generates HiLo ID and inserts new catalog row |
| eShopLegacyWebForms | `CatalogService` + `CatalogDBContext` | `UpdateCatalogItem(CatalogItem)` | Marks entity modified and persists update |
| eShopLegacyWebForms | `CatalogService` + `CatalogDBContext` | `RemoveCatalogItem(CatalogItem)` | Deletes catalog row |
| eShopLegacyWebForms | `CatalogItemHiLoGenerator` | `GetNextSequenceValue(CatalogDBContext)` | Retrieves IDs from SQL sequence `catalog_hilo` |

## Caching Strategy

No explicit application caching provider or cache annotations are configured. Data access is direct EF6 query/update traffic against SQL Server LocalDB. Session state is in-process but used for request/session metadata, not catalog domain caching.

## Data Ownership Boundaries

The system uses a single shared database owned by one application service. There are no cross-service ownership boundaries, no CQRS split, and no external data federation. Read and write operations both pass through the same EF6 context and catalog service methods.

### Data Classification & Sensitivity

| Entity | Sensitive Fields | Classification (PII/PHI/PCI/None) | Controls in Place |
|---|---|---|---|
| Catalog | None identified (product metadata only) | None | No additional data classification controls required for current fields |
| CatalogBrand | None identified | None | Not applicable |
| CatalogType | None identified | None | Not applicable |
