# Configuration & Externalized Settings Inventory

This inventory captures the main configuration sources, runtime/build profiles, and sensitive settings patterns used by eShopLegacyWebForms. Configuration is mostly file-based with limited environment-specific overrides.

## Configuration Sources

| Source | Type | Path/Location | Notes |
|---|---|---|---|
| Web.config | .NET web runtime config | `src/eShopLegacyWebForms/Web.config` | Primary app settings, connection strings, modules, EF provider |
| Web.Debug.config | Transform config | `src/eShopLegacyWebForms/Web.Debug.config` | Debug transform for Web.config |
| Web.Release.config | Transform config | `src/eShopLegacyWebForms/Web.Release.config` | Release transform for Web.config |
| ApplicationInsights.config | Telemetry config | `src/eShopLegacyWebForms/ApplicationInsights.config` | App Insights modules and processors |
| packages.config | Dependency config | `src/eShopLegacyWebForms/packages.config` | NuGet package versions |
| eShopLegacyWebForms.csproj | Build config | `src/eShopLegacyWebForms/eShopLegacyWebForms.csproj` | Target framework, imports, references |
| sequence SQL scripts | DB bootstrap scripts | `src/eShopLegacyWebForms/Models/Infrastructure/*.sql` | Creates HiLo sequences |

## Build Profiles

| Profile | Activation | Purpose | Key Dependencies/Plugins |
|---|---|---|---|
| Debug | Visual Studio/MSBuild configuration | Local development/debugging | Standard project references and Web Forms targets |
| Release | Visual Studio/MSBuild configuration | Optimized deployment build | Standard project references and Web Forms targets |

## Runtime Profiles

| Profile | Activation Method | Config Files | Key Overrides |
|---|---|---|---|
| Default | IIS / app startup loading Web.config | Web.config | `UseMockData=true`, LocalDB connection string |
| Debug transform | Build/publish transform | Web.Debug.config + Web.config | Environment-specific transform values |
| Release transform | Build/publish transform | Web.Release.config + Web.config | Environment-specific transform values |

## Properties Inventory

| Property Key | Default | Profiles | Source |
|---|---|---|---|
| `CatalogDBContext` (connection string) | LocalDB `MSSQLLocalDB` | Default | Web.config connectionStrings |
| `UseMockData` | `true` | Default | Web.config appSettings |
| `UseCustomizationData` | `false` | Default | Web.config appSettings |
| `system.web/compilation@targetFramework` | `4.7.2` | Default | Web.config |
| `system.web/httpRuntime@targetFramework` | `4.6.1` | Default | Web.config |
| `sessionState@mode` | `InProc` | Default | Web.config |

## Startup Parameters & Resource Requirements

| Service | JVM/Runtime Options | Memory | Instance Count |
|---|---|---|---|
| eShopLegacyWebForms | .NET Framework IIS-hosted application; no explicit startup flags in repository | Not explicitly configured | Not explicitly configured |

## Startup Dependency Chain

1. IIS loads application and reads Web.config.
2. `Application_Start` in `Global.asax.cs` registers routes and bundles.
3. Autofac container is configured through `ApplicationModule`.
4. Database initializer is set only when `UseMockData=false`.
5. Request processing begins and telemetry/logging modules run per request.

## Secrets & Sensitive Configuration

| Secret Reference | Type | Storage (masked) |
|---|---|---|
| `CatalogDBContext` | Database connection string | Web.config (integrated security, no embedded password) |
| Application Insights instrumentation key | Telemetry credential | Not set in repository (`[MASKED/NOT PRESENT]`) |

### Secrets Provisioning Workflow

Configuration is repository-file driven and does not include a dedicated external secret manager integration. Sensitive values are expected to be injected during deployment or environment-specific transforms, with Integrated Security used for local database access in current defaults.

## Feature Flags

| Flag Name | Default | Controlled By |
|---|---|---|
| `UseMockData` | `true` | Web.config appSettings |
| `UseCustomizationData` | `false` | Web.config appSettings |

## Framework & Runtime Versions

| Component | Version | Source |
|---|---|---|
| .NET Framework target | 4.7.2 | eShopLegacyWebForms.csproj |
| ASP.NET Web Forms runtime setting | 4.6.1/4.7.2 mix | Web.config |
| Entity Framework | 6.2.0 | packages.config |
| Autofac | 4.9.1 | packages.config |
| Application Insights SDK | 2.9.1 | packages.config |
| log4net | 2.0.10 | packages.config |
| Newtonsoft.Json | 12.0.1 | packages.config |
