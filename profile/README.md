<div align="center">

<img src="../assets/logo.svg" width="96" alt="VSOKO">

# VSOKO

### Rating teaching quality at a university

Students rate their teachers and courses. Administrators set the criteria,
look at the ratings, export PDF reports, and read AI summaries of the feedback.
Built for a university and running in production.

[![App](https://img.shields.io/badge/App-vsoko.semao0.ru-2563eb?style=for-the-badge)](https://vsoko.semao0.ru)
[![API](https://img.shields.io/badge/API-vsoko--api.semao0.ru-16a34a?style=for-the-badge)](https://vsoko-api.semao0.ru/health/live)

![C#](https://img.shields.io/badge/C%23-512BD4?logo=dotnet&logoColor=white)
![ASP.NET Core](https://img.shields.io/badge/ASP.NET_Core-512BD4?logo=dotnet&logoColor=white)
![React](https://img.shields.io/badge/React_19-20232A?logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?logo=redis&logoColor=white)
![Docker](https://img.shields.io/badge/Docker_Compose-2496ED?logo=docker&logoColor=white)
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
<td><a href="https://github.com/VSOKO-Project/vsoko-backend"><b>vsoko-backend</b></a> — REST API: sign-in and roles, feedback, ratings, PDF reports, AI summaries<br><sub>C# · ASP.NET Core · MediatR · EF Core · PostgreSQL · Redis · QuestPDF · Semantic Kernel</sub></td>
</tr>
<tr>
<td><a href="https://github.com/VSOKO-Project/vsoko-frontend"><b>vsoko-frontend</b></a> — web app: feedback forms for students; criteria, ratings, reports, and summaries for admins<br><sub>React 19 · TypeScript · Vite · TanStack Query · Zustand · Recharts</sub></td>
</tr>
<tr><th>Platform</th></tr>
<tr>
<td><a href="https://github.com/VSOKO-Project/vsoko-infra"><b>vsoko-infra</b></a> — reverse proxy with automatic TLS and the shared Docker network; deploy it first<br><sub>Traefik · Let's Encrypt · Docker Compose</sub></td>
</tr>
</table>

## Getting started

| I want to… | Go to |
| --- | --- |
| **see it live** | [vsoko.semao0.ru](https://vsoko.semao0.ru) |
| **understand the backend** | [architecture](https://github.com/VSOKO-Project/vsoko-backend#architecture) → [MediatR pipeline](https://github.com/VSOKO-Project/vsoko-backend#mediatr-pipeline) → [auth and roles](https://github.com/VSOKO-Project/vsoko-backend#auth-and-roles) |
| **deploy it myself** | [vsoko-infra](https://github.com/VSOKO-Project/vsoko-infra#quick-start) → [vsoko-api](https://github.com/VSOKO-Project/vsoko-backend#quick-start) → [vsoko-frontend](https://github.com/VSOKO-Project/vsoko-frontend#quick-start) |
| **use the API** | [endpoints](https://github.com/VSOKO-Project/vsoko-backend#endpoints) |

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
