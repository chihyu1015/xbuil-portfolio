# Engineering design — portfolio overview

## Application
React/TypeScript presentation → authenticated role-aware workflows → domain services and deterministic calculation models → browser-local demo or Supabase/PostgreSQL integration. Project, workforce, payroll, commercial and finance domains share business rules. Local demo behavior does not establish hosted behavior.

## AI
The documented development design separates language interpretation from business calculations. A session-derived principal and tool registry constrain routing; canonical readers supply financial values; proposed writes require confirmation. Hosted read tools are a separate integration path. This is a historical design description, not a claim of deployed autonomous AI or production approval.

## Data and formulas
Relational modeling connects companies, projects, labor, payroll and commercial records. RLS and server authorization are intended to protect tenant data; live enforcement requires independent verification. Project gross profit = recognized revenue − direct project cost. Operating profit = gross profit − company operating cost. Payments change payment state rather than duplicate accrual costs. Payroll uses configured pay types, effective-date policies and deterministic rounding. These are documented product rules, not legal compliance claims.

## Engineering workflow
Product owner defines rules; AI-assisted implementation is separated from independent engineering and business review. Verification uses synthetic fixtures, deterministic Python/Excel reference calculations, unit and browser tests, and commit-pinned release gates. No private audit artifacts, credentials, or real business records are published here.

## Status
The existing public README records a unified browser-local demo on December 11, 2026. This documentation review does not independently reverify deployment. Later remediation candidates and hosted AI are not certified. See the existing release history in README.
