# Portfolio / 展示文案

XBuil is an integrated construction business management application designed to bring project operations, workforce management, payroll, contracts and financial reporting into a single bilingual interface. Drawing on construction project-management experience, the project translates field and office workflows into a React and TypeScript application with a browser-local demo profile and a separate Supabase hosted architecture.

XBuil 是整合式營建工程與企業管理應用，將工程現場、人員與薪資、合約及財務報表集中於雙語介面。以工程專案管理經驗為基礎，透過 React 與 TypeScript 將現場與辦公室流程轉化為數位工具，並區分瀏覽器本機展示與 Supabase hosted 架構。

## Demo sequence / 展示順序

Home → project list → project detail → salary overview → company monthly report → language switch → mobile viewport. Use fictional data only.

## Release verification / 發布驗證

2026-11-26: the public demo was switched to the CI-passing release. Recorded local acceptance: 3,523 tests across 457 files; 42/42 mock browser E2E checks; production dependency audit reported zero known advisories at release time. Hosted runtime and cloud AI are not certified; development dependency advisories remain. Public browser role-by-role retesting is pending.

## Engineering portfolio update — 2026-12-03

The private Phase 4 engineering branch has been published with reported passing CI (476 test files, 3,662 tests). The public demo remains an earlier release. Phase 5 IC-1 has conditional local acceptance only; it is not deployed.

- [Security, privacy and permissions](SECURITY_PRIVACY.md)
- [AI architecture and capability status](AI_ARCHITECTURE.md)
- [AI usage, tokens and cost model](AI_USAGE_COST.md)
- [Testing strategy and synthetic data examples](TESTING.md)
- [Phase 4 engineering changelog](PHASE4_CHANGELOG.md)
