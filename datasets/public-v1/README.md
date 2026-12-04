# XBuil public QA dataset v1

[Download JSON fixture](business-fixture.json) · [Live demo](https://xbuild-demo.vercel.app/)

This is a selected, sanitized subset of the fictional GB26 business fixture (seed 20261128, September–November 2026). It contains 650 top-level business records across 14 collections, including 3 companies, 19 fictional people, 7 projects, 534 attendance records, 8 invoices, 21 payments and 16 schedule items. All money is USD. Nested invoice and quotation lines are not counted separately.

## How to use
- Download the JSON and inspect it in an editor or load it with Python's standard json module.
- Group attendance by company, worker and date; compare approved, pending and returned records separately.
- Group payments by company, status and kind; do not treat every payment as revenue.
- Calculate weighted schedule completion by project using completed items and weights.
- Explore project assignments and company boundaries. These are reference exercises, not proof of authorization enforcement.
- Try analogous workflows in the live demo using its built-in sample data. The demo is not guaranteed to contain these exact records.

```python
import json
from collections import Counter
with open("business-fixture.json", encoding="utf-8") as f:
    data = json.load(f)
print({k: len(v) for k, v in data.items() if isinstance(v, list)})
print(Counter(r["approvalState"] for r in data["attendance"]))
```

## Limitations
This is a reference fixture, not an application backup or verified import workbook. Do not write it directly to localStorage or a hosted database. Some fields and collections were intentionally omitted, including emails, internal browser overlays, membership and compensation fixtures, and negative-test answer labels. It is not the complete Golden Baseline and must not be used to reproduce its full acceptance score. No sealed independent evaluation data or answers are included. Excel import compatibility is pending implementation verification. Public QA examples are development-exposed, not blind evaluation.

## 中文說明
本資料為虛構營運測試資料的公開節選版，共 650 筆頂層紀錄。可用於 Python 資料分析、工程排程、出勤、財務分類及跨公司資料關聯練習。現階段並非可直接匯入 App 的備份或 Excel 範本；請勿直接覆寫資料庫。正式匯入格式將於功能驗證後另行發布。
