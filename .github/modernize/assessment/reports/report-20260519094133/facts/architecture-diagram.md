# Architecture Diagram

This document summarizes the eShopLegacyWebForms architecture at application and component levels based on the current source and configuration files.

## Application Architecture

```mermaid
flowchart TD
    subgraph Client["Client Layer"]
        Browser["Web Browser"]
    end
    subgraph Presentation["Presentation Layer - ASP.NET Web Forms (.NET Framework 4.7.2)"]
        Pages["Web Forms Pages"]
        Routing["RouteConfig Page Routes"]
    end
    subgraph Business["Business Layer"]
        CatalogSvc["ICatalogService and CatalogService"]
        Di["Autofac DI Module"]
    end
    subgraph Data["Data Layer"]
        Ef6["Entity Framework 6 DbContext"]
        SqlDb[("SQL Server LocalDB CatalogDb")]
    end
    subgraph Infra["Infrastructure"]
        Init["CatalogDBInitializer and Seed Data"]
        Logs["log4net"]
        Ai["Application Insights"]
    end

    Browser -->|"HTTP page request"| Routing
    Routing -->|"route to page"| Pages
    Pages -->|"invoke"| CatalogSvc
    Di -->|"resolve service"| CatalogSvc
    CatalogSvc -->|"queries and updates"| Ef6
    Ef6 -->|"SQL"| SqlDb
    Init -->|"seed catalog"| SqlDb
    Pages -->|"logs"| Logs
    Pages -->|"telemetry"| Ai
```

### Technology Stack Summary

| Layer | Technology | Version | Purpose |
|---|---|---|---|
| Presentation | ASP.NET Web Forms | .NET Framework 4.7.2 | UI pages and page lifecycle handling |
| Routing | System.Web.Routing | .NET Framework | Maps friendly URL routes to .aspx pages |
| Business | Autofac + service layer | Autofac 4.9.1 | Dependency injection and catalog business operations |
| Data Access | Entity Framework | 6.2.0 | ORM and SQL access via DbContext |
| Data Storage | SQL Server LocalDB | MSSQLLocalDB | Persistent catalog storage |
| Observability | log4net + Application Insights | 2.0.10 / 2.9.1 | Logging and telemetry collection |

### Data Storage & External Services

The application persists catalog data in SQL Server LocalDB through Entity Framework 6. It also integrates with Application Insights telemetry endpoints for monitoring; no additional external business APIs are configured.

### Key Architectural Decisions

- Uses Web Forms page code-behind pattern with route-based URL mapping to support catalog CRUD screens.
- Uses Autofac to swap between mock and EF-backed catalog service implementation via `UseMockData`.
- Uses EF6 with a database initializer and SQL sequence-based HiLo IDs for catalog item identity generation.

## Component Relationships

```mermaid
flowchart LR
    subgraph Presentation
        DefaultPage["Default.aspx.cs"]
        CreatePage["Catalog Create.aspx.cs"]
        EditPage["Catalog Edit.aspx.cs"]
        DetailsPage["Catalog Details.aspx.cs"]
        DeletePage["Catalog Delete.aspx.cs"]
        Routes["RouteConfig"]
    end

    subgraph Business["Business Logic"]
        ICatalog["ICatalogService"]
        CatalogService["CatalogService"]
        MockService["CatalogServiceMock"]
        AppModule["ApplicationModule"]
    end

    subgraph DataAccess["Data Access"]
        DbCtx["CatalogDBContext"]
        HiLo["CatalogItemHiLoGenerator"]
        DbInit["CatalogDBInitializer"]
        Item["CatalogItem"]
        Brand["CatalogBrand"]
        Type["CatalogType"]
    end

    subgraph Infrastructure
        Log4net["log4net"]
        AppInsights["ApplicationInsights"]
    end

    Routes -->|"maps URLs"| DefaultPage
    Routes -->|"maps URLs"| CreatePage
    Routes -->|"maps URLs"| EditPage
    Routes -->|"maps URLs"| DetailsPage
    Routes -->|"maps URLs"| DeletePage

    DefaultPage -->|"delegates"| ICatalog
    CreatePage -->|"delegates"| ICatalog
    EditPage -->|"delegates"| ICatalog
    DetailsPage -->|"delegates"| ICatalog
    DeletePage -->|"delegates"| ICatalog

    AppModule -->|"binds"| ICatalog
    ICatalog -->|"implemented by"| CatalogService
    ICatalog -->|"implemented by"| MockService

    CatalogService -->|"uses"| DbCtx
    CatalogService -->|"uses"| HiLo
    DbInit -->|"initializes"| DbCtx
    DbCtx -->|"manages"| Item
    DbCtx -->|"manages"| Brand
    DbCtx -->|"manages"| Type

    DefaultPage -.->|"telemetry"| AppInsights
    DefaultPage -.->|"logging"| Log4net
```

### Component Inventory

| Component | Layer | Type | Responsibility |
|---|---|---|---|
| RouteConfig | Presentation | Route Registrar | Maps user-friendly routes to Web Forms pages |
| Default.aspx.cs | Presentation | Page Controller | Lists paginated catalog items |
| Catalog/Create.aspx.cs | Presentation | Page Controller | Creates catalog items from form input |
| Catalog/Edit.aspx.cs | Presentation | Page Controller | Loads and updates existing catalog items |
| Catalog/Details.aspx.cs | Presentation | Page Controller | Shows catalog item detail page |
| Catalog/Delete.aspx.cs | Presentation | Page Controller | Deletes selected catalog item |
| ICatalogService | Business | Service Contract | Defines catalog read/write operations |
| CatalogService | Business | Service | Implements catalog operations using EF6 |
| CatalogServiceMock | Business | Service | In-memory mock implementation for demo mode |
| ApplicationModule | Business | DI Module | Chooses service implementation and registers dependencies |
| CatalogDBContext | Data Access | DbContext | Entity Framework unit of work for catalog entities |
| CatalogDBInitializer | Data Access | DB Initializer | Seeds catalog tables and sequence scripts |
| CatalogItemHiLoGenerator | Data Access | ID Generator | Retrieves sequence values for catalog item IDs |
| CatalogItem/CatalogBrand/CatalogType | Data Access | Entity Models | Domain entities persisted in SQL Server |
| log4net/ApplicationInsights | Infrastructure | Observability | Runtime logs and telemetry |
