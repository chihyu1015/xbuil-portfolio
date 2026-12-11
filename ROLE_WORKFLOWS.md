# Role workflows / 角色操作與權限導覽

Illustrative workflows based on recorded local acceptance; not a new browser test.

| Role | Project workspace | Salary workspace | Evidence |
|---|---|---|---|
| Admin 管理員 | Project list and administrative detail hub | Salary dashboard; detail access subject to permission | Local project and salary views checked |
| Worker 工人 | Limited project workspace; selected site stored in sessionStorage | Worker paystub page | Local site switch and reload checked; paystub calculation pending |
| Owner 業主 | Limited project workspace | Owner payments page | Local role sign-in checked; payment workflow pending |

## Admin / 管理員
1. Choose Admin quick login.
2. Open Projects and select a fictional project.
3. Inspect the project detail hub. Creation uses the list modal. Creation and editing are not certified by this guide.
4. Open Salary. Salary details are gated by management permission or own identity in the inspected card logic.
5. Open company monthly report. Recorded acceptance showed revenue, project cost, project gross profit, company cost and operating surplus.

## Worker / 工人
1. Choose Worker quick login.
2. Open project list and select an assigned site.
3. Open salary workspace for paystub review. Attendance submission and calculation require further validation.

## Owner / 業主
1. Choose Owner quick login.
2. Open project list and inspect the limited workspace.
3. Open salary workspace for owner payments view. Do not assume payment editing or unrestricted project access.

## Access boundaries

Role-specific views illustrate intended access boundaries; they do not certify hosted database security.

## Release verification / 發布驗證

2026-12-11: https://xbuild-demo.vercel.app/ serves the unified product. The page loads `index-BsGON3Ao.js`. Admin demo login opens the fictional company「XBuild 示範營造股份有限公司」. Asking「幫我導覽 App」starts the on-screen tour; Back, Next and Close were present, and Next moved from step 1 to step 2. Local unit verification of that source recorded 4,778 passed and 21 skipped. Formal AI scoring and hosted production are not part of this demo.

## Engineering portfolio update — 2026-12-03

Earlier Phase 4 CI reported 476 test files and 3,662 tests. The public demo now serves the later unified build described above. That publication is a fictional demo, not hosted production.

- [Security, privacy and permissions](SECURITY_PRIVACY.md)
- [AI architecture and capability status](AI_ARCHITECTURE.md)
- [AI usage, tokens and cost model](AI_USAGE_COST.md)
- [Testing strategy and synthetic data examples](TESTING.md)
- [Phase 4 engineering changelog](PHASE4_CHANGELOG.md)
