# User guide / 使用指南 (draft)

This is a navigation-level guide, not a fully tested step-by-step manual. Role-specific permissions and write workflows require further browser validation.

## Start / 開始

Open the public demo URL in README. Choose the one-click Admin, Worker or Owner demo login. 無須註冊或手動輸入密碼。 Do not enter real employee or customer data.

| Role | Suggested walkthrough / 建議展示流程 |
|---|---|
| Admin 管理員 | Home → Project list → Project detail → Salary list → Company monthly report |
| Worker 工人 | Project list → assigned site selection → reload to check site persistence; attendance and pay views require further role-specific validation |
| Owner 業主 | Select owner role → project list; confirm visible project and payment information under that role before demonstrating |

## Language and mobile / 語言與手機

Use Settings to select Traditional Chinese or English. The local release report records language persistence across reload. For mobile, use a narrow browser viewport or Chrome device emulation or the demo Mobile Preview switcher. The 390px project-list viewport was locally checked. The desktop avatar clipping fix passed recorded local acceptance; Settings also provides logout.

## Troubleshooting / 問題處理

App demo sign-in is required. Data is browser-local, not shared across devices or visitors. Do not clear storage unless you intend to discard your local demo changes. Report unexpected results with role, route, viewport, steps and screenshot without real personal data.

## Check an export / 核對月報

1. Open [the demo](https://xbuild-demo.vercel.app/) as Admin. Go to 公司營運 → 公司月報.
2. Select 2026-09 and 全部工程. Compare the company, month, currency and operating result in Excel with the screen. Check the PDF visually, as it may contain an image of the page.
3. Choose one project and download again. Check the project identifier and cost. A project report covers only that project.
4. If the download controls are hidden, verify the active role. An empty period may show 無資料. Avoid using a blank report as proof of zero outstanding payments.

以相同月份與工程範圍核對畫面、Excel 及 PDF。若詢問 AI，請明確指定公司或工程與月份。答案有差異時，記錄篩選條件並回報，請勿據此付款。
