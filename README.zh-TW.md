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

## 兩個版本

上面的公開網站是 2026-12-11 的展示。私人儲存庫另有較新的開發里程碑，不是這個展示。本頁不公開該原始碼、資料結構或憑證。

公開展示已有工程、現場、薪資、合約、請款與公司財務畫面，以及可以啟動導覽的同一個助理。尚未完成的是託管正式環境、已認證的模型計分，以及 OCR、影像或語音模型。

| 主題 | 文件 |
|---|---|
| 隱私與權限 | [Security & Privacy](SECURITY_PRIVACY.md) |
| AI 架構 | [AI Architecture](AI_ARCHITECTURE.md) |
| AI 使用、Token 與成本 | [AI Usage & Cost](AI_USAGE_COST.md) |
| 測試資料與方法 | [Testing](TESTING.md) |
| Phase 4 變更 | [Changelog](PHASE4_CHANGELOG.md) |
