<div align="center">

<img src="../assets/logo.svg" width="96" alt="VSOKO">

# VSOKO

### Education quality assessment platform

Students rate teachers and disciplines for each of their workloads; administrators
set up criteria, browse ratings, export PDF reports and read AI summaries of the feedback.
Built to order for a university and running in production.

[![App](https://img.shields.io/badge/App-vsoko.semao0.ru-2563eb?style=for-the-badge)](https://vsoko.semao0.ru)
[![API](https://img.shields.io/badge/API-vsoko--api.semao0.ru-16a34a?style=for-the-badge)](https://vsoko-api.semao0.ru/health/live)
[![Docs](https://img.shields.io/badge/Docs-architecture_and_API-9333ea?style=for-the-badge)](https://github.com/VSOKO-Project/vsoko-backend)

![C#](https://img.shields.io/badge/C%23-512BD4?logo=dotnet&logoColor=white)
![ASP.NET Core](https://img.shields.io/badge/ASP.NET_Core-512BD4?logo=dotnet&logoColor=white)
![React](https://img.shields.io/badge/React_19-20232A?logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?logo=redis&logoColor=white)
![Docker](https://img.shields.io/badge/Docker_Compose-2496ED?logo=docker&logoColor=white)
![Traefik](https://img.shields.io/badge/Traefik-24A1C1?logo=traefikproxy&logoColor=white)
![GitLab CI](https://img.shields.io/badge/GitLab_CI-FC6D26?logo=gitlab&logoColor=white)

</div>

---

## Why

Feedback on teaching at universities is usually collected on paper or in scattered forms,
and then goes nowhere. VSOKO collects structured, criteria-based ratings for every
*teacher × discipline × group* workload and turns them into rankings, reports and short
AI summaries that the administration can act on.

## How it works

| 📝 Collects | 📊 Aggregates | 📄 Reports | ✨ Summarizes |
| :---: | :---: | :---: | :---: |
| Students rate each of their workloads against criteria defined by an administrator | Scores roll up into teacher and discipline ratings; reads are cached | An administrator exports an analytical PDF report | An LLM condenses written feedback into a short summary |

<div align="center">
<a href="../assets/architecture.png"><img src="../assets/architecture.png" width="620" alt="Architecture"></a><br>
<sub>Clean Architecture monolith backend, SPA frontend and a shared Traefik proxy</sub>
</div>

## By the numbers

<div align="center">

![p95 33 → 13 ms](https://img.shields.io/badge/p95-33_→_13_ms-16a34a?style=for-the-badge)
![average 13 → 5 ms](https://img.shields.io/badge/average-13_→_5_ms-0ea5e9?style=for-the-badge)
![k6 200 VU](https://img.shields.io/badge/k6-200_VU-f59e0b?style=for-the-badge)
![4 layers](https://img.shields.io/badge/4-layer_Clean_Architecture-6366f1?style=for-the-badge)

</div>

Latencies come from a k6 load test with 200 virtual users, before and after
introducing a two-level cache (in-memory `HybridCache` + Redis).

## Repositories

<table>
<tr><th colspan="2">🖥 Product</th></tr>
<tr>
<td width="48" align="center">⚙️</td>
<td><a href="https://github.com/VSOKO-Project/vsoko-backend"><b>vsoko-api</b></a> — REST API: authentication and RBAC, feedback collection, rating aggregation, PDF reports, AI summaries<br><sub>C# · ASP.NET Core · MediatR (CQRS) · EF Core · PostgreSQL · Redis · QuestPDF · Semantic Kernel</sub></td>
</tr>
<tr>
<td align="center">🖥️</td>
<td><a href="https://github.com/VSOKO-Project/vsoko-frontend"><b>vsoko-frontend</b></a> — web UI: feedback forms for students; criteria, ratings, reports and summaries for administrators<br><sub>React 19 · TypeScript · Vite · TanStack Query · Zustand · Recharts</sub></td>
</tr>
<tr><th colspan="2">⚙️ Platform</th></tr>
<tr>
<td align="center">🏗️</td>
<td><a href="https://github.com/VSOKO-Project/vsoko-infra"><b>vsoko-infra</b></a> — reverse proxy with automatic TLS and the shared Docker network for services; deployed first<br><sub>Traefik · Let's Encrypt · Docker Compose</sub></td>
</tr>
</table>

## Getting started

| I want to… | Go to |
| --- | --- |
| **see it in action** | [vsoko.semao0.ru](https://vsoko.semao0.ru) |
| **understand the backend** | [architecture](https://github.com/VSOKO-Project/vsoko-backend#architecture) → [MediatR pipeline](https://github.com/VSOKO-Project/vsoko-backend#mediatr-pipeline) → [auth and RBAC](https://github.com/VSOKO-Project/vsoko-backend#auth--rbac) |
| **deploy it myself** | [vsoko-infra](https://github.com/VSOKO-Project/vsoko-infra#quick-start) → [vsoko-api](https://github.com/VSOKO-Project/vsoko-backend#quick-start) → [vsoko-frontend](https://github.com/VSOKO-Project/vsoko-frontend#quick-start) |
| **integrate** | [endpoint list](https://github.com/VSOKO-Project/vsoko-backend#endpoints) |
| **explore the data model** | [database schema](#database-schema) below |

## Database schema

<div align="center">
<a href="../assets/erd.png"><img src="../assets/erd.png" width="620" alt="ERD"></a>
</div>

| Table | Purpose |
| --- | --- |
| `ApplicationUser` | System users (Identity): employees and students |
| `Employee` / `EmployeeRole` | Employees and their roles (RBAC) |
| `Student` / `StudentGroup` | Students and academic groups |
| `Teacher` · `Discipline` | Teachers and disciplines |
| `Workload` | Workload: a teacher, discipline and group combination |
| `Feedback` | A student's feedback on a specific workload |
| `Criteria` / `CriteriaFeedback` | Evaluation criteria and per-criterion scores |
| `Refresh` | Refresh tokens for JWT authentication |
