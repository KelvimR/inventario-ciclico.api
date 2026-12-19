# Cycle Inventory API | Inventário Cíclico

A public ASP.NET Core API project exploring enterprise asset inventory data and Oracle integration, inspired by the modernization challenges of manual inventory workflows.

**Status:** public portfolio reference / evolving technical project. This repository is not the production system used by a client and does not demonstrate the entire deployed workflow.

## Business context

Traditional inventory processes often depend on printed lists, field verification and later data entry. A REST API provides a foundation for web or mobile clients to record information directly in a relational database. The public reference focuses on backend structure and data access.

## Technology stack

| Area | Technologies |
| --- | --- |
| Runtime | C#, .NET 8, ASP.NET Core Web API |
| Persistence | Oracle, Oracle Entity Framework Core provider |
| API documentation | Swagger / OpenAPI, XML documentation |
| Architecture | Application and domain layers, services, repositories, dependency injection, exception middleware |
| Quality | GitHub Actions / CodeQL workflow present |

## Source structure

```text
InventarioCiclico.API/
    Application/                   Interfaces and services
    Controllers/
        Entities/                  Cadastro, Empresa and Log endpoints
        Exceptions/
    Domain/                        Domain entities
    Infrastructure/Persistence/    EF Core context and repositories
    Exceptions/
    Middlewares/                   Error handling
    Program.cs                     Dependency injection, Oracle and API startup
InventarioCiclico.API.sln
```

Request flow:

```text
Client -> controller -> application service / repository
                      -> EF Core / Oracle
       <- HTTP response (error handling middleware)
```

The startup code configures Oracle SQL compatibility, scoped repositories, company and log services, Swagger, and centralized error-handling middleware. The public controllers cover company (Empresa), registration (Cadastro) and log resources.

## Local development

Prerequisites: .NET 8 SDK and a development Oracle database with the required schema. Review the entities and persistence mappings for schema requirements; no production database should be used.

Provide the Oracle connection string locally under `ConnectionStrings:DefaultConnection` (or `ConnectionStrings__DefaultConnection` as an environment variable). Do not include real connection strings or customer data in source control.

From the repository root:

```bash
dotnet restore InventarioCiclico.API.sln
dotnet build InventarioCiclico.API.sln
dotnet run --project InventarioCiclico.API/InventarioCiclico.API.csproj
```

In the Development environment, use the Swagger UI at the configured local address. The current repository is a backend reference; a frontend is not included here.

## Current limitations and improvement areas

- Review Oracle compatibility and the local database schema before running.
- The Swagger Bearer definition is not proof of complete authentication or authorization. Treat this as a development-only reference.
- Review sensitive-data logging and configuration before any deployment.
- Expand automated tests and remove tracked IDE/build-generated files. No passing test suite or production readiness is claimed.

## Context and authorship

The professional inventory modernization case and its business results are described in my portfolio. The public source is provided as a technical reference, not as the customer's full production application.

Kelvim Rodrigues — Software Engineer | Backend .NET  
[Portfolio / case study](https://kelvimrodrigues.vercel.app/en) · [Português](https://kelvimrodrigues.vercel.app/pt-br) · [LinkedIn](https://www.linkedin.com/in/kelvim-rodrigues-dev/)
