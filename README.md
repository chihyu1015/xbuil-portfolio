# XBuild — AI-Native Construction Business Management Platform

[Engineering design: App, AI, database and formulas](ENGINEERING_DESIGN.md)

An independently developed construction management application connecting domain workflows with a developing AI tool architecture. The AI design is not a claim of production readiness.

## Product showcase

[Explore the interactive demo](https://xbuild-demo.vercel.app/) · [Role-based workflows](ROLE_WORKFLOWS.md) · [Engineering case studies](ENGINEERING_WORKFLOWS.md)

```mermaid
flowchart LR
  UI[Web interface] --> D[Domain workflows]
  AI[AI assistant design] --> G[Authorization and tool gateway]
  G --> D
  D --> C[Deterministic calculations]
  D --> S[Data access layer]
  S --> L[Browser-local demo]
  S --> P[PostgreSQL integration design]
```

Conceptual architecture; not a deployed topology. The project demonstrates the separation of conversational AI from authoritative business calculations, role-aware data access and independent validation. Source synchronization does not establish a new public release; the demo remains an earlier preview until deployment and acceptance are verified.

## Previous portfolio overview and release history

**Integrated Construction Business Management Platform**

[繁體中文](README.zh-TW.md) · [User guide](USER_GUIDE.md) · [Architecture](ARCHITECTURE.md)

XBuil connects project management, field operations, workforce and payroll, contracts, invoicing and company finance in a bilingual web application. It is designed for construction company administrators, field workers and project owners.

[Live demo](https://xbuild-demo.vercel.app/) — public interactive preview. Fictional browser-local data only.

## Features

| Area | Scope |
|---|---|
| Projects | Project list, detail, schedule and progress workflows |
| Workforce | Today labor, project assignments, attendance and salary workflows |
| Commercial | Quotations, contracts, invoices and PDF views |
| Finance | Project and company financial views, monthly reports |
| Company | Members, business contacts, announcements and settings |
| Collaboration | Communication Hub, messages, forum and AI assistant interface (AI runtime not verified) |
| Experience | Traditional Chinese and English, responsive desktop/mobile layout |

## Technology

React 19, TypeScript 5.7, Vite 6, Tailwind CSS 4, React Router 7, i18next, Supabase JS 2, Chart.js, Leaflet, Vitest and Playwright. Node >=20.19.0.

## Demo access

Choose Admin, Worker or Owner using the one-click demo login. No registration is required. All identities and data are fictional.

## Documentation

[Portfolio](PORTFOLIO.md) · [Role workflows](ROLE_WORKFLOWS.md)

This repository contains public-facing documentation only. Application source code is private. The demo is not a certified production system; business logic, performance and hosted security validation remain separate.

## Release verification / 發布驗證

2026-11-26: the public demo was switched to the CI-passing release. Recorded local acceptance: 3,523 tests across 457 files; 42/42 mock browser E2E checks; production dependency audit reported zero known advisories at release time. Hosted runtime and cloud AI are not certified; development dependency advisories remain. Public browser role-by-role retesting is pending.

## Engineering portfolio update — 2026-12-03

The private Phase 4 engineering branch has been published with reported passing CI (476 test files, 3,662 tests). The public demo remains an earlier release. Phase 5 IC-1 has conditional local acceptance only; it is not deployed.

- [Security, privacy and permissions](SECURITY_PRIVACY.md)
- [AI architecture and capability status](AI_ARCHITECTURE.md)
- [AI usage, tokens and cost model](AI_USAGE_COST.md)
- [Testing strategy and synthetic data examples](TESTING.md)
- [Phase 4 engineering changelog](PHASE4_CHANGELOG.md)

## Engineering case studies

[Engineering workflows and synthetic examples](ENGINEERING_WORKFLOWS.md) — illustrative data flows, financial calculations and validation boundaries; not production certification.
