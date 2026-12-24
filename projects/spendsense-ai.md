# SpendSense AI — Proactive Financial Intelligence Agent

**Role:** AI Product & Platform Engineering  
**Status:** Private staging deployment; local integration-tested Phase 5. Public MIT-licensed analytics demo.

## Problem
Personal expenses arrive in fragmented forms. SpendSense AI turns them into structured, reviewable records and makes recurring spending patterns and budget thresholds visible.

## Solution
- Bilingual responsive experience, expense proposals, human approval, ledger and CSV reporting.
- Read-only question routing, optional structured model tools, deterministic insights, and currency-specific budgets.
- Recurring expense candidates, historical anomaly checks and three-month recorded-spend baseline.
- Cloudflare Workers, D1, Access JWT verification and an opt-in OpenAI Responses API pilot.

## Engineering and validation
On 24 December 2026 the private build and five local integration suites passed, along with all four tests for the portable analytics module. The private deployment uses Access restrictions and the paid AI pilot remains disabled per the previously recorded staging checks. Real provider inference, authenticated visual QA and production security/load validation remain outstanding. Alerts are dashboard-refresh driven, not a background scheduler.

## Publication
[Public repository, architecture and runnable synthetic demo](https://github.com/haidarmmm/spendsense-ai). The full application and private configuration remain excluded; the public analytics module is MIT-licensed.
