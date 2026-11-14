<div align="center">

<img src="../assets/logo.svg" width="96" alt="VSOKO">

# VSOKO

### Rating teaching quality at a university

Students rate their teachers and courses. Administrators set the criteria,
look at the ratings, export PDF reports, and read AI summaries of the feedback.
Built for a university and running in production.

[![App](https://img.shields.io/badge/App-vsoko.tech-2563eb?style=for-the-badge)](https://vsoko.tech)
[![API](https://img.shields.io/badge/API-api.vsoko.tech-16a34a?style=for-the-badge)](https://api.vsoko.tech/health/live)
[![Docs](https://img.shields.io/badge/Docs-system_guide-9333ea?style=for-the-badge)](https://github.com/VSOKO-Project/specs)

![C#](https://img.shields.io/badge/C%23-512BD4?logo=dotnet&logoColor=white)
![ASP.NET Core](https://img.shields.io/badge/ASP.NET_Core-512BD4?logo=dotnet&logoColor=white)
![Vue](https://img.shields.io/badge/Vue_3-35495E?logo=vuedotjs&logoColor=4FC08D)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?logo=redis&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?logo=kubernetes&logoColor=white)
![Traefik](https://img.shields.io/badge/Traefik-24A1C1?logo=traefikproxy&logoColor=white)

</div>

---

## Why

Universities usually collect feedback on teaching with paper or scattered forms,
and then nothing happens with it. VSOKO collects ratings against fixed criteria
for every *teacher × course × group* pair and turns them into rankings, reports,
and short summaries the administration can actually use.

## How it works

| Collect | Aggregate | Report | Summarize |
| :---: | :---: | :---: | :---: |
| Students rate each of their courses against criteria set by an admin | Scores add up to teacher and course ratings; reads are cached | An admin exports a PDF report | An LLM boils written comments down to a short summary |

<div align="center">
<a href="../assets/architecture.png"><img src="../assets/architecture.png" width="620" alt="Architecture"></a><br>
<sub>Clean Architecture backend, SPA frontend, and a shared Traefik proxy</sub>
</div>

A two-level cache (in-memory `HybridCache` + Redis) cut latency under a 200-user
k6 load test from 33 to 13 ms at p95 and from 13 to 5 ms on average.

## Repositories

<table>
<tr><th>Product</th></tr>
<tr>
<td><a href="https://github.com/VSOKO-Project/vsoko-backend"><b>vsoko-api</b></a> — REST API: sign-in and roles, feedback, ratings, PDF reports, AI summaries<br><sub>C# · ASP.NET Core · MediatR · EF Core · PostgreSQL · Redis · QuestPDF · Semantic Kernel</sub></td>
</tr>
<tr>
<td><a href="https://github.com/VSOKO-Project/vsoko-frontend"><b>vsoko-frontend</b></a> — web app: feedback forms for students; criteria, ratings, reports, and summaries for admins<br><sub>Vue 3 · TypeScript · Vite · Vue Router · Reka UI</sub></td>
</tr>
<tr><th>Documentation</th></tr>
<tr>
<td><a href="https://github.com/VSOKO-Project/specs"><b>specs</b></a> — roles, feedback periods, Excel import/export, architecture, API integration and operations<br><sub>Markdown · Mermaid · Source links</sub></td>
</tr>
<tr><th>Platform</th></tr>
<tr>
<td><a href="https://github.com/VSOKO-Project/vsoko-infra"><b>vsoko-infra</b></a> — PostgreSQL, Redis and secrets in the shared k3s cluster; deploy it first<br><sub>k3s · GitLab Agent · External Secrets · cluster Traefik / TLS</sub></td>
</tr>
</table>

## Getting started

| I want to… | Go to |
| --- | --- |
| **try the running app** | [vsoko.tech](https://vsoko.tech) — student feedback and administrator workspace |
| **understand the product** | [roles and feedback](https://github.com/VSOKO-Project/specs/blob/main/product/feedback.md) → [periods and Excel import](https://github.com/VSOKO-Project/specs/blob/main/product/periods-and-import.md) |
| **understand the system** | [service map](https://github.com/VSOKO-Project/specs/blob/main/architecture/system.md) → [data model](https://github.com/VSOKO-Project/specs/blob/main/architecture/data.md) → [flows](https://github.com/VSOKO-Project/specs/blob/main/architecture/flows.md) |
| **run locally or deploy** | [run and deploy](https://github.com/VSOKO-Project/specs/blob/main/operations/run-and-deploy.md) → [infra setup and Variables](https://github.com/VSOKO-Project/vsoko-infra) |
| **use the API** | [HTTP and authentication](https://github.com/VSOKO-Project/specs/blob/main/integration/http-and-auth.md) — routes, sessions, envelopes, sorting and source contracts |
| **diagnose a failure** | [troubleshooting](https://github.com/VSOKO-Project/specs/blob/main/operations/troubleshooting.md) — permissions, imports, AI and configuration |

## Database schema

<div align="center">
<a href="../assets/erd.png"><img src="../assets/erd.png" width="620" alt="ERD"></a>
</div>

| Table | What it holds |
| --- | --- |
| `ApplicationUser` | User accounts (Identity) for staff and students |
| `Employee` / `EmployeeRole` | Staff and their roles |
| `Student` / `StudentGroup` | Students and their groups |
| `Teacher` · `Discipline` | Teachers and courses |
| `Workload` | A teacher, course, and group combination |
| `Feedback` | A student's feedback on one workload |
| `Criteria` / `CriteriaFeedback` | Criteria and the score for each one |
| `Refresh` | JWT refresh tokens |
