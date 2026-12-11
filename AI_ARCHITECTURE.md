# AI architecture / AI 系統架構

## Phase 4 — published engineering baseline
Typed or reviewed voice input is routed locally to permitted tools, schedule proposals, canonical business insights or navigation. Optional fallback is disabled by default; the Phase 4 fallback is mock-only. Financial answers use existing business data, not model-generated formulas. Schedule changes require a preview and confirmation. Cloud model accuracy is not established.

## Current public demo
The public demo uses the same assistant as the product. Asking「幫我導覽 App」starts an on-screen tour with previous, next and close. Answers that can be resolved locally stay on the deterministic path. Formal model scoring is not accepted, and the demo does not call a hosted production database.

## Phase 5 — one assistant, scoring not certified
```mermaid
flowchart TD
 A[Text / Voice / Document / Photo] --> B[Deterministic fast path]
 B --> C[Confidence-aware semantic routing]
 C --> D[Planner and typed tool registry]
 D --> E[Session and resource authorization]
 E --> F[Canonical business services]
 F --> G[Grounded response and source checks]
 E --> H[Proposal and explicit confirmation]
 H --> F
 D --> I[Scoped retrieval and memory]
 C --> J[Provider gateway and budgets]
```
This is the target architecture, not a claim that every connection is integrated. Local IC-1 was conditionally accepted at a frozen candidate; UI confirmation integration, signed numeric grounding, memory authorization, idempotency and observability remain open.

The planned 47-tool registry distinguishes implemented, partial, deferred and forbidden operations. Provider adapters support mock/offline evaluation; paid providers are not authorized. Voice, document OCR, vision, spatial analysis and predictive analytics are separate capability tracks. Four target workflows: Smart Daily Report, Project Health Monitor, Spatial Workforce Manager and Conversational Operations.

## Safety boundaries
Models propose, not authorize. Tools validate typed arguments against trusted session and resource scope. Unsupported or ambiguous requests should clarify or abstain. Writes require fresh confirmation; failed or uncertain writes must not automatically replay. Financial amounts must preserve sign, currency and provenance. Images cannot establish structural safety or exact completion; synthetic predictions are not real-world forecasts.

繁中摘要：公開展示使用同一個助理。輸入「幫我導覽 App」會啟動畫面上的導覽。能在本機判定的回答走確定性路徑。正式模型計分尚未認證，展示也不連接託管生產資料庫。
