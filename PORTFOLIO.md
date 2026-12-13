# Portfolio / 展示文案

XBuild is an integrated construction business management application designed to bring project operations, workforce management, payroll, contracts and financial reporting into a single bilingual interface. Drawing on construction project-management experience, the project translates field and office workflows into a React and TypeScript application with a browser-local demo profile and a separate Supabase hosted architecture.

XBuild 是整合式營建工程與企業管理應用，將工程現場、人員與薪資、合約及財務報表集中於雙語介面。以工程專案管理經驗為基礎，透過 React 與 TypeScript 將現場與辦公室流程轉化為數位工具，並區分瀏覽器本機展示與 Supabase hosted 架構。

## Demo sequence / 展示順序

Home → project list → project detail → salary overview → company monthly report → language switch → mobile viewport. Use fictional data only.

## From site activity to a monthly result

The core design problem is keeping the same cost consistent across project, payroll and company views. The report screen and export service use shared financial calculations. A separate payment balance tracks how much is still owed. Switching the scope from company to project changes the aggregation while preserving the underlying transactions.

The assistant can propose a receipt-based expense for review. The demo keeps the draft separate from accounting entries. A useful test is to click twice, then select an unsupported file and check that the previous amount disappears.

展示時可先對照工程成本與公司月報，再示範如何把文字收據轉成待審草稿。重複點擊應只建立一筆，切換至不支援的檔案後不應沿用上一筆金額。

[Interactive demo](https://xbuild-demo.vercel.app/) · [Test evidence and limits](TESTING.md)
