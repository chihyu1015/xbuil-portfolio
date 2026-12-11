# Architecture / 系統架構

Conceptual overview, not a database audit.

```mermaid
flowchart TD
 U[Admin / Worker / Owner] --> R[React Router and role guards]
 R --> P[Project / Salary / Finance / Company pages]
 P --> B[Backend mode selection]
 B -->|Demo| L[Browser LocalStorage / fictional seed]
 B -->|Hosted| S[Supabase adapters]
```

The diagram is conceptual: it does not claim that every page uses an identical repository interface or that all hosted paths have been tested.

## Business data / 業務資料

Conceptual workflow: project assignments → attendance → payroll → labor cost → project and company reporting. Contracts and invoices support commercial workflows. Exact formulas, keys, event propagation, duplicate prevention and reconciliation remain subject to ongoing independent validation. No physical ERD or verified database constraints are asserted here.

## Isolation / 隔離

Demo uses fictional browser-local data; it is not a shared hosted database. Hosted code exists but hosted runtime, RLS and database performance are outside the present acceptance scope.

## Release verification / 發布驗證

2026-12-11: https://xbuild-demo.vercel.app/ serves the unified product. The page loads `index-BsGON3Ao.js`. Admin demo login opens the fictional company「XBuild 示範營造股份有限公司」. Asking「幫我導覽 App」starts the on-screen tour; Back, Next and Close were present, and Next moved from step 1 to step 2. Local unit verification of that source recorded 4,778 passed and 21 skipped. Formal AI scoring and hosted production are not part of this demo.

## Engineering portfolio update — 2026-12-03

Earlier Phase 4 CI reported 476 test files and 3,662 tests. The public demo now serves the later unified build described above. That publication is a fictional demo, not hosted production.

- [Security, privacy and permissions](SECURITY_PRIVACY.md)
- [AI architecture and capability status](AI_ARCHITECTURE.md)
- [AI usage, tokens and cost model](AI_USAGE_COST.md)
- [Testing strategy and synthetic data examples](TESTING.md)
- [Phase 4 engineering changelog](PHASE4_CHANGELOG.md)
