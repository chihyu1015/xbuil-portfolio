# XBuil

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
| Collaboration | Communication Hub, messages, forum, and one AI assistant. The public demo can start an on-screen tour. Formal model scoring is not certified |
| Experience | Traditional Chinese and English, responsive desktop/mobile layout |

## Technology

React 19, TypeScript 5.7, Vite 6, Tailwind CSS 4, React Router 7, i18next, Supabase JS 2, Chart.js, Leaflet, Vitest and Playwright. Node >=20.19.0.

## Demo access

Choose Admin, Worker or Owner using the one-click demo login. No registration is required. All identities and data are fictional.

## Documentation

[Portfolio](PORTFOLIO.md) · [Role workflows](ROLE_WORKFLOWS.md)

This repository contains public-facing documentation only. Application source code is private. The demo is not a certified production system; business logic, performance and hosted security validation remain separate.

## Release verification / 發布驗證

2026-12-11: https://xbuild-demo.vercel.app/ serves the unified product. The page loads `index-BsGON3Ao.js`. Admin demo login opens the fictional company「XBuild 示範營造股份有限公司」. Asking「幫我導覽 App」starts the on-screen tour; Back, Next and Close were present, and Next moved from step 1 to step 2. Local unit verification of that source recorded 4,778 passed and 21 skipped. Formal AI scoring and hosted production are not part of this demo.

## Engineering portfolio update — 2026-12-03

Earlier Phase 4 CI reported 476 test files and 3,662 tests. The public demo now serves the later unified build described above. That publication is a fictional demo, not hosted production.

- [Security, privacy and permissions](SECURITY_PRIVACY.md)
- [AI architecture and capability status](AI_ARCHITECTURE.md)
- [AI usage, tokens and cost model](AI_USAGE_COST.md)
- [Testing strategy and synthetic data examples](TESTING.md)
- [Phase 4 engineering changelog](PHASE4_CHANGELOG.md)

## Engineering design and validation

[Application, AI and data design](ENGINEERING_DESIGN.md) · [Engineering workflows and synthetic examples](ENGINEERING_WORKFLOWS.md)

The design separates language interpretation from authoritative business calculations and constrains tool actions through role checks and confirmation. The release record above is retained from the existing README, not independently reverified in this documentation review. Later remediation candidates, full business lifecycle, hosted RLS and formal AI evaluation remain subject to independent acceptance.
