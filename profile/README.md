# VSOKO

A backend web application for automated education quality assessment, built on order for a university and actively used in production.

## Architecture

![Architecture](../source/architecture.png)

Monolith built on **Clean Architecture** with 4 layers:

| Layer | Contents |
|---|---|
| **Domain** | Entities, repository interfaces, specifications |
| **Application** | CQRS commands and queries via MediatR, DTOs, validation |
| **Infrastructure** | EF Core + PostgreSQL, Redis cache, JWT, Identity, PDF, AI |
| **Presentation** | ASP.NET Core controllers, middleware, Swagger |

## Tech Stack

**Core:** C# / ASP.NET Core, MediatR (CQRS), Specification Pattern, FluentValidation

**Database:** PostgreSQL + EF Core (Npgsql), Riok.Mapperly

**Auth:** ASP.NET Core Identity, JWT Bearer — custom RBAC model with business-logic-level access control

**Caching:** two-level cache (L1 + L2) — `HybridCache` (in-memory) + Redis for high-load read endpoints

**Infrastructure:** Docker, Serilog (structured JSON logging), Health Checks (PostgreSQL, Redis)

**Additional:** QuestPDF (report generation), Semantic Kernel + Google AI

## Database Schema

![ERD](../source/erd.png)

| Table | Purpose |
|---|---|
| `ApplicationUser` | System users (Identity): employees and students |
| `Employee` / `EmployeeRole` | Employees with roles (RBAC) |
| `Student` / `StudentGroup` | Students and academic groups |
| `Teacher` | Teachers |
| `Discipline` | Academic disciplines |
| `Workload` | Junction of teacher, discipline, and group |
| `Feedback` | Student review for a specific workload |
| `Criteria` / `CriteriaFeedback` | Evaluation criteria and per-criteria scores |
| `Refresh` | Refresh tokens for JWT authentication |

## Caching

Two-level caching on high-load read endpoints:

- **L1** — `HybridCache` (in-memory, per-instance)
- **L2** — Redis (distributed, shared across instances)

Load test results (k6, 200 VU):

| Metric | Before | After |
|---|---|---|
| p95 latency | 33 ms | 13 ms |
| Average response time | 13 ms | 5 ms |

## Auth & RBAC

Authentication via JWT + Refresh tokens. Authorization is implemented as a custom RBAC model:
- roles and permissions are stored in the database (`EmployeeRole`)
- access checks are enforced at the Application layer (MediatR pipeline), not just via controller attributes
- security-related business logic is isolated from the Presentation layer