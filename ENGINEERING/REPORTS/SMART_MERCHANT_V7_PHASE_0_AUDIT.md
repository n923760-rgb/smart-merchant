# SM-V7-000 — Phase 0 repository audit

Observed 2026-12-03 (Asia/Riyadh) by Codex in an isolated checkout. Repository `n923760-rgb/smart-merchant`. Official `main` was `f7fea13626c8cf8c3f37ebf72940abdf989aacd9`, the integration of [#41](https://github.com/n923760-rgb/smart-merchant/pull/41). This assessment records source coverage and qualification evidence. Execution order belongs to the [engineering roadmap](../MASTER_ROADMAP.md).

## Source and review coverage

| Area | Evidence from the checkpoint |
| --- | --- |
| Repository and branches | 300 tracked main files and 37 remote branch refs including main, excluding the synthetic PR ref and symbolic HEAD. Inspected tips and differences from main. Historical squash branches can show unmerged commit ancestry. PR history identifies the integrated feature source. The sole open implementation PR at entry was #43 |
| Pull requests and issues | Read #43's complete 13-file starting diff and terms. Reviewed recent accounting integrations #36–41 and #41's initial migration failure and repaired source. The #43 history records lint, composite FK, Flutter SDK and fixture failures. #42 tracks receipt coverage, #44 the integration gate, #45 the dependent workspace. #25, #28 and #35 remain relevant for accepted scope and follow-ups |
| Runtime source | Inventoried backend domains, route groups, migrations, auth/RBAC, worker, BFF/web screens, Flutter entry points, package manifests, tests, Compose and workflows. Read receipt, account eligibility, journal/replay, and permission/tenancy paths at code level. Reviewed architecture/ADRs, product/POS contracts, and governance entry points |
| Evidence boundary | Directory and branch inventory is complete for the sampled refs. Independent line-by-line review of all 300 files, benchmark query plans, historical Actions-log sweep, physical testing and exhaustive security qualification remain incomplete. No production service, databases, signing keys or pilot providers were accessed |

At start #43 was open, ready for review and mergeable at `86eaa63cfcaa7f60a42aa55022f7eaa082ab2cb8` with zero submitted reviews. All 11 jobs passed on that specific source. [Foundation](https://github.com/n923760-rgb/smart-merchant/actions/runs/45661711977) · [Accounting Web](https://github.com/n923760-rgb/smart-merchant/actions/runs/45661712189) · [Governance](https://github.com/n923760-rgb/smart-merchant/actions/runs/45661711969)

## Confirmed findings

P1 marks an integration or release blocker. P2 marks a bounded correctness, reliability or delivery issue. P3 marks documentation or hygiene. No P0 was established within the reviewed scope.

| Priority | Finding and evidence | Disposition |
| --- | --- | --- |
| P1 | Receipt candidate allowed active, postable assets without verifying a cash or bank classification. Both the [domain guard](https://github.com/n923760-rgb/smart-merchant/blob/86eaa63cfcaa7f60a42aa55022f7eaa082ab2cb8/backend/app/domains/billing/receipts.py#L144) and [SQL guard](https://github.com/n923760-rgb/smart-merchant/blob/86eaa63cfcaa7f60a42aa55022f7eaa082ab2cb8/backend/migrations/versions/0011_service_receipts.py#L74) used the broad ASSET type | Follow-up in existing #43 requires an audited immutable classification matching the method |
| P1 | GitHub branch API reported `protected: false`, rulesets returned `[]` and #43 had no submitted reviews | [#44](https://github.com/n923760-rgb/smart-merchant/issues/44) remains open. See required settings below |
| P1 | The locked Next.js runtime reported a security advisory and stopped the local production build on 16.4.3. Dependency audit also reported a critical, Windows-specific issue in a development dependency used by ESLint | Qualify the patched runtime, affected lockfile dependencies and exact-source browser/CI evidence. [Framework advisory](https://nextjs.org/blog/november-2026-security-release) · [Development dependency advisory](https://github.com/advisories/GHSA-ghv9-86vm-4v8m) |
| P1 | [Backend image](../../backend/Dockerfile#L1) has no non-root user and [development Compose](../../docker-compose.yml#L24) uses the same database credentials for both runtime processes. Infrastructure directories contain placeholders. Staging, backups, restore, resource limits and production topology have no acceptance evidence here | Keep production blocked pending hardening and isolated operations qualification |
| P2 | Existing journal write and read responses serialize `posted_at` in different offsets when a PostgreSQL session uses `Asia/Riyadh`. Observed with the journal replay assertion in [test_accounting.py](../../backend/tests/test_accounting.py#L83). The stored instant and amounts remain the same. [Database engine](../../backend/app/core/database.py#L27) and [journal serializer](../../backend/app/domains/accounting/service.py) depend on session rendering | Follow-up timestamp contract test with UTC and non-UTC sessions. Keep booking dates in the applicable business timezone |
| P2 | Rate-limit increment and expiry occur in separate Redis commands. An interruption between them can leave a counter without a TTL. [Limiter](../../backend/app/api/routes.py#L102) | Separate bounded atomic increment/expiry hardening and recovery validation |
| P2 | Refresh rotation uses a database row lock. Access tokens carry a user ID and expiry, and the logout/refresh revocation model has no immediate access-token/session lookup. [Security](../../backend/app/core/security.py#L33) and [permission dependency](../../backend/app/core/permissions.py#L41) | Qualify immediate per-session revocation and define MFA and device lifecycle before commercial release |
| P2 | Worker only pings Redis. Outbox table exists without an application producer/consumer. [Worker](../../backend/app/workers/main.py#L13) · [Outbox model](../../backend/app/core/models.py#L192) | Preserve the current heartbeat and qualify durable jobs before connectors/workflows depend on them |
| P2 | Flutter applications have no tracked lockfiles or Android/iOS runner directories. CI creates platform files at build time. Main tracks the moving stable channel. [Foundation workflow](../../.github/workflows/ci.yml) | Qualify reproducible per-app resolution and platform runner ownership before signing or app-store work |
| P2 | English localization is incomplete in merchant-facing web flows. Service drafts and overview render fixed Arabic copy independently of the shell language. [Service drafts](../../apps/web/components/service-draft-workspace.tsx#L127) · [Overview](../../apps/web/app/(dashboard)/overview/page.tsx#L40) | Translate with shared message keys and verify RTL/LTR and accessibility during UX qualification |
| P2 | The foundation test directly uses a fixed test bootstrap header while the main fixture reads the environment. A custom disposable value caused a 401 in the original local suite. [Foundation test](../../backend/tests/test_foundation.py#L30) · [Fixture](../../backend/tests/conftest.py#L12) | Follow-up to use fixture-provided configuration consistently. Local qualification uses the declared CI fixture |
| P3 | Five generated egg-info files are tracked. An editable install rewrote three of them without application edits. No backend Docker ignore file is tracked. [Package metadata](../../backend/smart_merchant_backend.egg-info/SOURCES.txt) · [Dockerfile](../../backend/Dockerfile#L1) | Remove generated metadata and bound build context in a small reproducibility task |
| P3 | One 858-line foundation router combines identity, bootstrap, roles, organizations, branches, terminals and audit. [Routes](../../backend/app/api/routes.py) | Split along existing domain boundaries after adding contract checks. Keep financial refactors separate |
| P3 | Previous README and roadmap labeled merged accounting periods and #41's charges as future or candidate. The merged migrations, routes and Git log establish implemented scope | Correct current sections and retain historical candidate records |

Direct SQL receipt insertion has tenant keys, account eligibility, immutable row and journal checks, and aggregate balance enforcement. The SQL contract still relies on runtime writer privileges for provenance. The rules compare the journal and receipt identifiers, hashes and amounts. Before exposing any integration or alternate database writer, qualify whether a typed origin and a deferred paired-write constraint are required. Receipt refunds and corrections need their own audited subledger and balanced reversal policy. Existing reversal guards prevent an ordinary journal reversal from undermining the receipt balance.

## Receipt candidate qualification

PR [#43](https://github.com/n923760-rgb/smart-merchant/pull/43) advanced to `5da001ada9ca1d070d2565467bdcd9b9b227aad9` (tree `56f62b09ce6786d387740050c3c23e808d86cc09`). The local test tree matched the published tree. PostgreSQL 16.2 and Redis 7.4.8 checks passed for 317 backend cases, including 41 receipt tests, Ruff, mypy, legacy account upgrade and Alembic cycles. The observed non-UTC replay mismatch was also reproduced on unchanged main. [Receipt report](https://github.com/n923760-rgb/smart-merchant/blob/5da001ada9ca1d070d2565467bdcd9b9b227aad9/ENGINEERING/REPORTS/SM_ACC_005E_RECEIPTS.md) · [Current CI](https://github.com/n923760-rgb/smart-merchant/actions/runs/46991370554)

## Web security candidate qualification

PR [#46](https://github.com/n923760-rgb/smart-merchant/pull/46), source `357c21ea76ff5aed79a993351dd914c5ebfc7855`, qualifies Next.js 16.4.5 with compatible cross-spawn and TypeScript ESLint resolutions. Local Node 22 installation, lint, typecheck, 123 web tests and production build passed. Full and runtime-only npm advisory checks returned zero findings for that lockfile. The independent browser, CI and integration gates still apply. [Foundation](https://github.com/n923760-rgb/smart-merchant/actions/runs/46991719637) · [Accounting Web](https://github.com/n923760-rgb/smart-merchant/actions/runs/46991719271) · [Governance](https://github.com/n923760-rgb/smart-merchant/actions/runs/46991719408)

## Governance control for issue #44

The GitHub connector exposes refs and PR operations. It has no ruleset or branch protection write operation. Local `gh auth status` found no GitHub login, and the unsigned browser received HTTP 404 for repository branch settings. A GitHub repository administrator must apply the protection.

1. Scope a rule to `main`. Require a pull request and at least one qualified non-author approval, dismiss approvals when new commits arrive and require approval of the most recent reviewable push. Apply requirements to administrators and keep direct pushes, force pushes and deletions disabled.
2. Require updated branches and the exact check names emitted by GitHub Actions. At the observed #43 head they were `backend`, `web`, `real-backend-browser`, `security`, `compose-smoke`, `flutter (owner)`, `flutter (pos)`, `flutter-ios (owner)`, `flutter-ios (pos)`, `real-ledger-browser` and `Validate project governance`.
3. Document emergency access as an audited, time-limited incident change with recorded authority, independent witness, named incident/commit, immediate restoration and post-incident review. Keep standing bypass permissions disabled.
4. Verify active enforcement via GitHub and inspect the required gates on a disposable PR without modifying main. Obtain independent approval on the exact current #43 head. Keep #45 behind the verified merge.

[GitHub branch protection documentation](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/about-protected-branches)

## Existing implementation and future qualification

Main implements identity, organizations, branches, RBAC, terminal metadata, audit, exact SAR journals and reversals, chart hierarchy, periods and opening cutover, service drafts, customer identity, tax preview/assessment and internal approved service charges. Web has the overview, accounting and service-draft workspaces. Flutter Owner has the session and home foundation. Flutter POS has startup, language and local device scaffolding. [POS-148](../../docs/product/POS_ACCEPTANCE_V1.md#minimum-end-to-end-gate--pos-148), production readiness, fiscal issuance, restore, payment provider, live connector and merchant pilots are **NOT RUN**. Load and accessibility qualification also remain open.

## Open-source evaluation candidates

GitHub metadata reported the following licenses and push dates. Repository activity is evidence of maintenance activity. Each use still needs a qualified version, advisory review and applicable performance data.

| Resource | License and latest push observed | Benefit and acceptance |
| --- | --- | --- |
| [Drift](https://github.com/simolus3/drift) | MIT, 2026-12-01 | Already used by POS for local SQLite. Reuse for the durable device queue if Android/iOS migration, crash recovery, encrypted/sandboxed device data and queue size tests qualify |
| [fl_chart](https://github.com/imaNNeo/fl_chart) | MIT, 2026-11-27 | Evaluate one owner chart against native Flutter primitives. Require qualified SDK, text/table equivalents, RTL labels, readable scaling and frame/memory limits on a low-end device |
| [Tesseract](https://github.com/tesseract-ocr/tesseract) | Apache-2.0, 2026-12-02 | Compare local Arabic OCR with provider-based extraction on synthetic supplier documents. Isolate untrusted image inputs and budget native CPU, memory, language data size and worker time. Validate accuracy and review friction |
| [OpenTelemetry Python](https://github.com/open-telemetry/opentelemetry-python) | Apache-2.0, 2026-12-02 | Evaluate FastAPI, SQLAlchemy and worker telemetry when staging exists. Verify compatibility, redaction, low-cardinality labels, sampled volume and collector resource costs before enabling export |
| [PGMQ](https://github.com/pgmq/pgmq) | PostgreSQL, 2026-11-18 | Compare with a PostgreSQL outbox and Redis dispatch. Check extension permissions, upgrade and restore compatibility, tenant isolation, clock/retry behavior, storage and vacuum load. Defer adding a dependency until a real workflow shows the benefit |
| [ERPNext](https://github.com/frappe/erpnext) | GPL-3.0, 2026-12-02 | Use as a public reference for accountant, inventory and POS workflows. Its Frappe stack and licensing make it unsuitable as a drop-in package for the existing monolith. Evaluate behavior and acceptance examples without importing code |

No new application dependency was selected. Workflow, AI and subscription qualification begin with existing tenant authorization, transactional records, capped processing and provider contract checks.
