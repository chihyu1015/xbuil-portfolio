# Portfolio / 展示文案

XBuil is an integrated construction business management application designed to bring project operations, workforce management, payroll, contracts and financial reporting into a single bilingual interface. Drawing on construction project-management experience, the project translates field and office workflows into a React and TypeScript application with a browser-local demo profile and a separate Supabase hosted architecture.

XBuil 是整合式營建工程與企業管理應用，將工程現場、人員與薪資、合約及財務報表集中於雙語介面。以工程專案管理經驗為基礎，透過 React 與 TypeScript 將現場與辦公室流程轉化為數位工具，並區分瀏覽器本機展示與 Supabase hosted 架構。

## Demo sequence / 展示順序

Home → project list → project detail → salary overview → company monthly report → language switch → mobile viewport. Use fictional data only.

## Release verification / 發布驗證

2026-12-11: https://xbuild-demo.vercel.app/ serves the unified product. The page loads `index-BsGON3Ao.js`. Admin demo login opens the fictional company「XBuild 示範營造股份有限公司」. Asking「幫我導覽 App」starts the on-screen tour; Back, Next and Close were present, and Next moved from step 1 to step 2. Local unit verification of that source recorded 4,778 passed and 21 skipped. Formal AI scoring and hosted production are not part of this demo.

## Engineering portfolio update — 2026-12-03

Earlier Phase 4 CI reported 476 test files and 3,662 tests. The public demo now serves the later unified build described above. That publication is a fictional demo, not hosted production.

- [Security, privacy and permissions](SECURITY_PRIVACY.md)
- [AI architecture and capability status](AI_ARCHITECTURE.md)
- [AI usage, tokens and cost model](AI_USAGE_COST.md)
- [Testing strategy and synthetic data examples](TESTING.md)
- [Phase 4 engineering changelog](PHASE4_CHANGELOG.md)
