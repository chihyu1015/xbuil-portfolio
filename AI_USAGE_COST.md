# AI usage, tokens and cost / 使用方式與成本

## Usage examples
These are illustrative requests, not guaranteed supported commands in the public demo.
| Request | Intended behavior |
|---|---|
| Show my assigned projects | Read only authorized projects |
| Summarize project costs | Retrieve canonical figures or explain unavailable data |
| Update a task's progress | Preview proposed change; require explicit confirmation |
| Extract an invoice | Review extracted fields, currency and source before manual confirmation |
| Find the nearest job site | Advisory distance with location consent and uncertainty |

The public demo is not a live paid AI service. Use the manual interface when AI cannot interpret a request. Never paste secrets or real business records into the demo.

## Token accounting
Input tokens include instructions, user text, retrieved context and tool schemas/results as applicable; output tokens include generated responses. Tokens are model-dependent and are not equivalent to words. Audio, image and embedding usage may be billed separately.
API authentication tokens are credentials, not billable language-model tokens; keep provider keys server-side and never commit them.

## Illustrative monthly cost model (not a tariff)
Assume 50 users, 20 turns per working day, 22 days, 50% reaching a classifier, 600 input and 40 output tokens per classification. This yields 22,000 turns, 11,000 classifications, 6.6 million input tokens and 0.44 million output tokens.
If input and output prices are P_in and P_out dollars per million tokens, classification cost = 6.6 × P_in + 0.44 × P_out. For purely hypothetical rates of $1 and $5, this is $8.80/month, excluding all other usage.
Full cost adds answer generation, retries, embeddings, speech, vision, storage, compute and taxes where applicable. Actual model IDs, rates and usage must be verified before activation.

## Proposed controls and billing
Per-company budgets, per-user rate limits, context limits, timeouts, circuit breakers, redaction and local-only fallback. Track model, latency, token usage and estimated cost without retaining unnecessary raw text. These are development requirements; counters are not yet fully accepted.
Possible commercial model: subscription with included usage and separately approved overage or hard cap. No customer price, subscription or automatic charge has been established.

繁中摘要：Token 為模型計量單位；API 金鑰是憑證。成本依輸入、輸出、語音、影像等計價。以上為假設試算，並非正式收費方案。
