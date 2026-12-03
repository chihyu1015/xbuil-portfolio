# Security, privacy and access control / 安全與隱私

## Public demonstration boundary
The public demo uses fictional browser-local records. Do not enter real employee, payroll, customer, location or confidential project data. Browser-local storage is not a secure multi-tenant production database. The application source remains private; this portfolio publishes architecture summaries only.

## Authorization design
- Trusted session identity, company membership, role permissions and resource scope determine access; AI-generated identity is not authoritative.
- Administrators operate within their granted company scope; workers access assigned resources and their own personal portfolio; owners access explicitly authorized projects. Custom grants remain subject to resource checks.
- Personal portfolio records are excluded from company financial aggregates. Ambiguous or conflicting financial ownership is excluded and reported rather than silently assigned or deleted.
- Canonical financial services supply business figures; UI and AI should not duplicate payroll or accounting formulas.
- Demo and hosted builds are separated; hosted database authorization requires independently verified row-level security and RPC controls.

## AI and privacy (Phase 5 development)
Permission-scoped tools, minimal provider payloads, explicit confirmation, replay prevention, source provenance and audit metadata are design requirements. Memory must retain original resource restrictions, support expiration/deletion and avoid storing arbitrary sensitive values. IC-1 review identified remaining memory and confirmation-path work; these controls are not certified end to end.
Location requires consent and quality checks; GPS alone must not determine payroll, attendance or disciplinary outcomes. Document extraction requires human review before financial entry.

## Disclosure policy
No credentials, real records, sealed test answers, private source, internal evidence archives or precise employee locations are published here. Provider retention, deletion and training terms must be verified before activation. No claim of regulatory certification or production security is made.

繁中摘要：展示版僅使用虛構資料；以登入身分、公司、角色及資源權限控制存取。個人作品集不納入公司財務。AI 記憶、確認機制及正式資料庫安全仍需驗收。
