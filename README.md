# XBuild

**Integrated Construction Business Management Platform**

[繁體中文](README.zh-TW.md) · [User guide](USER_GUIDE.md) · [Architecture](ARCHITECTURE.md)

XBuild connects project management, field operations, workforce and payroll, contracts, invoicing and company finance in a bilingual web application. It is designed for construction company administrators, field workers and project owners.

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

## Try a monthly close

Sign in as Admin and select September 2026 in the company monthly report. Compare all projects with one project, then download Excel and PDF. The sample below shows how a project cost changes the company result.

| Example (TWD) | Recognized revenue | Project costs | Company overhead | Operating result |
|---|---:|---:|---:|---:|
| September sample | 0 | 1,362 | 0 | −1,362 |

The outstanding 1,362 is a payment status. Counting it as a second expense would double the loss. Local edits may change your figures.

[Walkthrough](USER_GUIDE.md) · [Verification scope](TESTING.md) · [AI architecture](AI_ARCHITECTURE.md)

Updated 2026-12-12. The public demo runs on fictional local data. An expense proposal still needs review. Live payments, scanned-receipt recognition and independent AI acceptance remain outside the verified scope.
