# XBuil 整合式營建工程與企業管理平台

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
| 協作 | Communication Hub、訊息、論壇，以及同一個 AI 助理。公開展示可以啟動畫面上的導覽。正式模型計分尚未認證 |
| 使用體驗 | 中英文、桌面及手機響應式介面 |

## 技術架構

React 19、TypeScript 5.7、Vite 6、Tailwind CSS 4、React Router 7、i18next、Supabase JS 2、Chart.js、Leaflet、Vitest、Playwright。Node >=20.19.0。

## 展示登入

選擇 Admin、Worker 或 Owner 快速登入，無須註冊。所有身分與資料皆為虛構。

本 Repository 僅提供公開介紹文件，原始碼保持私人。展示版不代表正式系統已通過完整驗證。

## Release verification / 發布驗證

2026-12-11：https://xbuild-demo.vercel.app/ 提供統一產品。頁面載入 `index-BsGON3Ao.js`。以 Admin 示範登入會進入虛構公司「XBuild 示範營造股份有限公司」。對助理說「幫我導覽 App」會啟動畫面上的導覽，有上一步、下一步與結束；下一步可從第 1 步進到第 2 步。該原始碼的本機單元驗證是 4,778 項通過、21 項略過。正式 AI 計分與託管生產不在這個展示裡。

| 主題 | 文件 |
|---|---|
| 隱私與權限 | [Security & Privacy](SECURITY_PRIVACY.md) |
| AI 架構 | [AI Architecture](AI_ARCHITECTURE.md) |
| AI 使用、Token 與成本 | [AI Usage & Cost](AI_USAGE_COST.md) |
| 測試資料與方法 | [Testing](TESTING.md) |
| Phase 4 變更 | [Changelog](PHASE4_CHANGELOG.md) |

## 工程設計與驗證方法

[技術架構](ENGINEERING_DESIGN.md) · [工程流程與虛構案例](ENGINEERING_WORKFLOWS.md)

AI 自然語言解析與權威業務計算分離；角色權限及確認機制限制工具操作。上述發布紀錄沿用既有 README，本次文件改版未重新驗證線上部署。後續修復候選、完整業務生命週期、Hosted RLS 與正式 AI 評估仍待獨立驗收。
