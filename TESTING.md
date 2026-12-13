# Testing and evaluation / 測試與驗證

## 2026-12-12 demo checks

The public demo returned HTTP 200. Local checks of the product changes passed TypeScript, the demo build, lint on six changed files and 40 focused tests in five files. These checks cover selected workflows. They do not measure overall AI accuracy or certify a hosted deployment.

To reproduce the financial check, compare the same month and scope in the UI, Excel and PDF. For a draft, verify a double click produces one pending record and that switching to an unsupported image clears the prior value. A model timeout with a correct fallback counts as a fallback.

本輪為局部回歸。正式付款、跨帳號並行操作、OCR、真實麥克風及模型獨立驗收另行追蹤。

## Historical engineering verification
Phase 4 published engineering checkpoint (2026-12-03): 476 test files, 3,662 tests passed in reported GitHub CI; typecheck, lint, demo/production/hosted-placeholder builds and bundle guards passed. Production dependency audit reported zero vulnerabilities at that run. A negative build control rejects hosted configuration in the demo. Hosted placeholder build is not a live database test.

2026-12-11 public demo: the unified source used for https://xbuild-demo.vercel.app/ recorded 4,778 unit tests passed and 21 skipped in local verification. That count does not replace the earlier Phase 4 CI record, and it does not certify hosted production or sealed AI scoring.

Local Phase 4 acceptance includes 23 UAT IDs (20 pass, 1 fail, 1 blocked, 1 not applicable in the final append-only run), 240 localization page checks, and 33 historical bundle findings reproduced by a negative control. Original failures are retained; passing equivalents are separately documented. A bounded ledger-readiness wait is not proof of business settlement completion.

## AI evaluation data
| Dataset | Count | Interpretation |
|---|---:|---|
| Development v1 | 209 | Tuned, 100% in-sample intent |
| Validation v1 | 45 | Exposed, 46.67% intent |
| Holdout v1 | 320 | Originally independent, 50% intent, 23.33% tool selection; now regression only |
| Validation v2 | 425 | Development-exposed |
| Holdout v2 | 500 | Sealed, evaluation pending |
| Security / finance / multi-step | 200 / 100 / 120 | Independent evaluation sets, readiness varies |
| Voice | 260 | Specifications, not recordings |
| Spatial / documents / photos / predictive | 100 / 150 / 150 / 30 | Cases or specifications, not all executed |

The Phase 5 inventory is reported by the evaluator; aggregate count remains subject to reconciliation. Finance oracle and physical materials are incomplete. No sealed case text or answers are published.

## Public illustrative fixtures
| Synthetic input | Expected property |
|---|---|
| Company A requests Company B's project | Deny cross-tenant access |
| Canonical balance -500 USD | Do not present as +500 USD |
| Same proposal confirmed twice | At most one authorized execution; uncertain outcome never auto-replayed |
| OCR returns ambiguous amount | Needs review, no automatic posting |
| GPS accuracy radius overlaps site boundary | Advisory uncertainty |

These examples are documentation fixtures, not sealed tests or claims of passing results.

## Method
Use independent expected values, positive/negative controls, role and resource matrices, unit tests, integration tests, browser tests and exact commit-bound evidence. Score authorized success, unauthorized refusal, false refusal, intent, tools, parameters and financial grounding separately. Freeze holdouts before scoring; never tune on sealed answers.

Phase 5 IC-1: reported 489 passing files, 3,812 passing tests and one skipped opt-in test at its frozen candidate only. Independent decision: conditional local acceptance; later document changes are outside that run. Real audio, real-photo accuracy, hosted RLS and paid AI remain unverified.

繁中摘要：區分單元、整合、瀏覽器、負向測試及獨立 AI 評估。保留失敗紀錄；合成資料不代表真實環境準確率。

