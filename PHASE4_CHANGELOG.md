# Phase 4 engineering release notes / 第四階段工程變更

## Changes
- Communication Hub and AI assistant interaction improvements; local intent routing and disabled-by-default mock fallback.
- Voice review, correction and confirmation workflows; physical-device acceptance remains pending.
- Configurable map tile provider, placeholder detection and safe no-basemap fallback; real-device GPS remains pending.
- Localization improvements: 171 English/Spanish keys corrected, Spanish locale defaults, cash-received terminology and project currency display in daily reports. No financial formula or tax changes.
- Independent AI benchmark, versioned fixtures, browser sweep and regression evidence.
- Dependency isolation and lockfile preflight; preserved historical failures and equivalent tests.
- Node 20/jsdom compatibility repair for map placeholder hashing.

## Release state (2026-12-03)
The private engineering branch was published and CI passed (reported 3,662 tests). That publication did not itself deploy the public demo. The demo was later updated to the unified product on 2026-12-11. Formal AI scoring and hosted production remain outside this demo.

## Known limitations
AI holdout intent 50% versus 95% target; voice recordings not executed; localization remains incomplete despite 240/240 layout checks; map provider selection and device GPS remain open. Payroll bootstrap performance and test readiness remain technical debt. Hosted production and live AI are not approved.

Phase 5 builds on this engineering baseline with agent core, voice, vision/documents, spatial, predictive and integrated workflows.

繁中摘要：第四階段改善 AI 介面、語音確認、地圖、翻譯、幣別顯示與測試工程；已同步私人原始碼分支，但未更新公開展示部署。
