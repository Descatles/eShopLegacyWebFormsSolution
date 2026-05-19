# Dependency Map

This inventory summarizes declared NuGet dependencies for eShopLegacyWebForms (46 total in `packages.config`), grouped by functional category.

## Dependencies

```mermaid
flowchart LR
    App["eShopLegacyWebForms"]

    subgraph Web["Web Frameworks"]
        WebForms["ASP.NET Web Forms 4.7.2"]
        Friendly["Microsoft.AspNet.FriendlyUrls 1.0.2"]
        Optimization["Microsoft.AspNet.Web.Optimization.WebForms 1.1.3"]
    end

    subgraph Data["Database / ORM"]
        EF6["EntityFramework 6.2.0"]
        SqlClient["System.Data.SqlClient via .NET Framework"]
    end

    subgraph Logging["Logging"]
        Log4Net["log4net 2.0.10"]
    end

    subgraph Observability["Observability"]
        AppInsights["Microsoft.ApplicationInsights 2.9.1"]
        DepCollector["DependencyCollector 2.9.1"]
    end

    subgraph Security["Security"]
        SessionMod["SessionStateModule 1.1.0"]
    end

    subgraph Utilities["Utilities"]
        Autofac["Autofac 4.9.1"]
        AutofacWeb["Autofac.Web 4.0.0"]
        JsonNet["Newtonsoft.Json 12.0.1"]
        Bootstrap["bootstrap 4.3.1"]
        JQuery["jQuery 3.5.0"]
    end

    App -->|"web"| Web
    App -->|"persistence"| Data
    App -->|"logging"| Logging
    App -->|"metrics and tracing"| Observability
    App -->|"security/session"| Security
    App -->|"utilities"| Utilities
    App -.->|"DI bridge"| AutofacWeb
```

### Dependency Summary

| Category | Count | Key Libraries | Notes |
|---|---:|---|---|
| Web Frameworks | 8 | FriendlyUrls, Optimization.WebForms, ScriptManager packages | Classic ASP.NET Web Forms stack |
| Database / ORM | 1 | EntityFramework 6.2.0 | EF6 on .NET Framework |
| Logging | 1 | log4net 2.0.10 | File/appenders based logging |
| Security | 2 | SessionStateModule, TelemetryCorrelation | Session and request correlation modules |
| Observability | 7 | ApplicationInsights family 2.9.1 | Telemetry SDK for ASP.NET |
| Utilities | 27 | Autofac, Newtonsoft.Json, Bootstrap, jQuery, System.* libs | Supporting libraries and runtime shims |

### Version & Compatibility Risks

The application targets .NET Framework 4.7.2 and Web Forms packages, which limits Linux/container-native portability and blocks direct execution in SDK-only environments. EF6, older Application Insights SDK versions, and legacy System.* compatibility packages may require migration strategy when moving to modern .NET runtimes.

### Notable Observations

- Dependency management uses `packages.config` instead of SDK-style `PackageReference`.
- Application Insights dependencies are pinned to 2.9.1-era packages and include multiple telemetry modules.
- The project relies on Visual Studio WebApplication targets, which are unavailable in the Linux SDK used in this environment.
- Front-end static dependencies (Bootstrap, jQuery, Modernizr, Respond) are bundled as NuGet-managed assets.

## Test Dependencies

| Framework | Version | Notes |
|---|---|---|
| None detected | N/A | No test project or test-scoped packages are declared in this repository |

Total test-scope dependencies: 0
No test dependency set was detected in the analyzed build/package files.
