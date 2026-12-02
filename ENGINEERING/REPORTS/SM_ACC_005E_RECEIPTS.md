# SM-ACC-005E — Internal service receipts candidate report

- Base: `f7fea13626c8cf8c3f37ebf72940abdf989aacd9`
- Issue: https://github.com/n923760-rgb/smart-merchant/issues/42
- Contract: [ADR 0023](../../docs/adr/0023-internal-service-receipts.md).
- Status: CANDIDATE — source code/CI review not yet independently qualified.
- Confirmed predecessor: #41 merged. Its 276 backend tests and CI outcomes are **historical evidence for #41**, not proof that this task passes.
- Required checks: PostgreSQL ledger/subledger transaction, concurrent overpay, replay, audit rollback, SQL immutability/reconciliation, tenant/roles, migration roundtrip, lint/typecheck, browser/web, mobile builds, dependency/secret scans, complete diff review.
- Merchant production, financial regulation, payment-provider settlement, ZATCA, physical devices and backups: NOT RUN / OUT OF SCOPE.

## First candidate CI feedback — failed source, not accepted
- At PR #43 initial head `574116ca`, Foundation backend Ruff import order/unused imports and PostgreSQL migration composite FK failed; the source was not qualified.
- PostgreSQL needed unique `(service_charges.id, organization_id)` to reference the charge from immutable receipt FK. Candidate fix adds/drops this reversible unique constraint.
- Flutter stable drifted from previously passing **3.47.9** (2026-11-05 main) to **3.50.0** (2026-11-16), adding deprecated Material imports that break analysis. Candidate CI pins 3.47.9 only; a distinct mobile migration will be required.
- Original failure evidence retained in GitHub Actions; **do not count old runs for repaired head**.

## Settlement account qualification — 2026-12-03

- Actor: Codex, same-session review. Official base `f7fea13626c8cf8c3f37ebf72940abdf989aacd9` and prior candidate `86eaa63cfcaa7f60a42aa55022f7eaa082ab2cb8`. [Pull request #43](https://github.com/n923760-rgb/smart-merchant/pull/43).
- Confirmed the prior domain and PostgreSQL receipt guards accepted any active postable ASSET distinct from the charge's own receivable. The correction requires a designated settlement method on the same-tenant account, matching CASH or BANK_TRANSFER. The account creation permission and audit are reused, and the designation cannot change after creation.
- PASS on Python 3.12, disposable PostgreSQL 16.2 and Redis 7.4.8: Ruff, mypy (44 source files), 41 focused receipt cases, 317 backend cases, Alembic upgrade/check and head/0010/head/base/head/schema cycle. A legacy account created under 0010 remained postable and unclassified after the upgrade. The 317 tests include tenant and permission denial, partial/full balances, replay and rollback, overcollection, concurrent requests and SQL immutability.
- Initial full run was FAIL with 13 cases. The lab's PostgreSQL session timezone differed from the UTC deployment configuration, and one test supplies the fixed CI bootstrap fixture internally. A journal replay case also failed on unchanged main in a Riyadh database session and passed in UTC. The unchanged full suite passed with the CI-compatible environment. Timestamp normalization is a separate existing contract issue.
- Candidate migration 0011 has changed before main integration. For any existing disposable database that ran an earlier 0011, rebuild from 0010 or use a fresh database for qualification. Do not downgrade a database containing real receipts. Production migration and recovery require separate acceptance.
- Generic reversal remains blocked. A future refund/correction requires its own immutable reference, amount/replay policy, journal and subledger reconciliation. Independent review and branch protection under #44 remain gates. Browser, Compose, mobile and supply-chain checks for the revised candidate must come from its corresponding CI records.
