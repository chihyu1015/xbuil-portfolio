# XBuild — AI 原生工程管理平台

[技術架構：App、AI、資料庫與公式](ENGINEERING_DESIGN.md)

整合工程管理、出勤薪資、合約及財務；AI 設計將自然語言解析與確定性業務計算分離，並透過工具權限及確認機制控制操作。公開展示為較早版本，正式 AI 尚未通過驗收。

## 產品展示

[互動式 Demo](https://xbuild-demo.vercel.app/) · [角色操作流程](ROLE_WORKFLOWS.md) · [工程技術案例](ENGINEERING_WORKFLOWS.md)

```mermaid
flowchart LR
  UI[網頁介面] --> D[業務流程]
  AI[AI 助理設計] --> G[權限與工具閘道]
  G --> D
  D --> C[確定性業務計算]
  D --> S[資料存取層]
  S --> L[瀏覽器本機展示]
  S --> P[PostgreSQL 整合設計]
```

此圖為概念架構，非正式部署拓樸。核心設計為自然語言 AI 與權威業務計算分離、角色權限控管及獨立驗證。原始碼同步不等於新版公開發布；正式部署及驗收確認前，公開 Demo 仍為較早的預覽版本。

## 原作品集說明與發布歷史

### XBuil 整合式營建工程與企業管理平台

[English](README.md) · [使用指南](USER_GUIDE.md) · [系統架構](ARCHITECTURE.md)

XBuil 將專案管理、工程現場、人員與薪資、報價合約、請款及公司財務整合於同一套繁體中文與英文網頁應用程式，服務管理員、現場工人與業主。

[公開線上展示](https://xbuild-demo.vercel.app/)：使用虛構且獨立儲存在瀏覽器的資料。

## 核心功能

| 模組 | 功能範圍 |
|---|---|
| 工程管理 | 專案列表、詳情、工期及進度流程 |
| 人員與薪資 | 今日出工、工程指派、出勤與薪資流程 |
| 商務管理 | 報價、合約、請款與 PDF 檢視 |
| 財務管理 | 工程及公司財務、月報 |
| 公司管理 | 成員、商務聯絡人、公告及設定 |
| 協作 | Communication Hub、訊息、論壇、AI 助理介面（AI 執行尚未驗證） |
| 使用體驗 | 中英文、桌面及手機響應式介面 |

## 技術架構

React 19、TypeScript 5.7、Vite 6、Tailwind CSS 4、React Router 7、i18next、Supabase JS 2、Chart.js、Leaflet、Vitest、Playwright。Node >=20.19.0。

## 展示登入

選擇 Admin、Worker 或 Owner 快速登入，無須註冊。所有身分與資料皆為虛構。

本 Repository 僅提供公開介紹文件，原始碼保持私人。展示版不代表正式系統已通過完整驗證。

## Release verification / 發布驗證

2026-11-26: the public demo was switched to the CI-passing release. Recorded local acceptance: 3,523 tests across 457 files; 42/42 mock browser E2E checks; production dependency audit reported zero known advisories at release time. Hosted runtime and cloud AI are not certified; development dependency advisories remain. Public browser role-by-role retesting is pending.

## 最新工程展示（2026-12-03）

Phase 4 私人開發分支已同步，據 CI 回報 476 個測試檔案、3,662 個測試通過。公開 Demo 仍為較早版本。Phase 5 本機 IC-1 有條件通過，尚未發布。

| 主題 | 文件 |
|---|---|
| 隱私與權限 | [Security & Privacy](SECURITY_PRIVACY.md) |
| AI 架構 | [AI Architecture](AI_ARCHITECTURE.md) |
| AI 使用、Token 與成本 | [AI Usage & Cost](AI_USAGE_COST.md) |
| 測試資料與方法 | [Testing](TESTING.md) |
| Phase 4 變更 | [Changelog](PHASE4_CHANGELOG.md) |

## 工程技術案例

[工程流程與虛構資料示例](ENGINEERING_WORKFLOWS.md)：跨模組資料流、財務公式與驗證界線，不代表正式環境已通過驗收。
