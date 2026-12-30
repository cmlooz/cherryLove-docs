---
id: LEARN-001
status: approved
approved_by: Camilo
approved_at: 2026-12-29
---

# Learning plan

## Purpose

Give the architect in training the knowledge to review and defend each implementation step of CherryLove with
their own judgement. The plan sets the phases, the lessons, their official sources, the real code they use and one
test per phase.

## Quick path

How to take one lesson (about 2 h):

1. Find it in the lesson index and check that the phase it requires is done.
2. Read the official pages of the row.
3. Work through its notebook, exercise by exercise, before opening any solution.
4. Read the real code of the row and compare it with your exercise.
5. When all the essential lessons of the phase are done, take the phase test.

## Starting point and pace

| Topic | Value |
|-------|-------|
| Background | VB.NET, ASP.NET WebForms, SQL Server, JavaScript and TypeScript, some Vue |
| Python and Django | Reads Python, does not write it; no Django. Python is taught inside the architecture lessons, compared with VB.NET, plus two short lessons |
| Time | 8 h a week: 4 lessons of about 2 h |
| Phase test | Counts as half a lesson |
| Duration | About 12.5 weeks for everything, about 10 for the essential lessons only |

## Rules

- Learning does not block implementation. "Unlocks" means that, with the phase approved, Camilo can review and
  defend that step. Some concepts of a step are taught in a later phase; "Lessons per implementation step" lists
  them all.
- An optional lesson becomes required before reviewing a step that lists it in "Lessons per implementation step".
- "After X is merged" in the index does not block a lesson or its phase test. The links to the real code are added
  when X is merged.
- Each notebook is written shortly before its phase.
- After L2 the order may change to follow the next real step, as long as the "Requires" column is respected.
- Real code is linked at a fixed commit, never at `main`.
- Lessons rest only on approved ADRs. None was pending on 2026-12-29.
- Node runs TypeScript without checking types, so lessons about types check them with `tsc`.

## Phases

| Phase | Theme | Lessons (essential) | Requires | Unlocks |
|-------|-------|---------------------|----------|---------|
| L1 | Architecture core: Hexagonal architecture with ports, tactical DDD, transactions, package boundaries in core | 4 (4) | Reading Python | Review F1, F3 and core 1 |
| L2 | Reading the API: Two short lessons of typed Python, a request through Django and DRF, ORM and migrations, C4 and ADRs, the test pyramid | 6 (5) | L1 | Review F0, F2 and F5 |
| L3 | PostgreSQL: Invariants in the database, isolation and locks, indexes and `EXPLAIN`, N+1, partitions | 5 (4) | L2 | Review F4; F6 |
| L4 | Security: Tokens, CSRF, couple-scoped authorization, envelope encryption, presigned uploads, network | 6 (5) | L2 | Review F2 and F4; F9 |
| L5 | Contract and core: Contract-first, generated types, API client, validation, i18n | 5 (4) | L1 | Core 2 to 5 |
| L6 | Offline and sync: Outbox, counter and cursors, idempotency and last-write-wins, property tests, upload queue | 5 (4) | L3, L5 | F7 and core 6 to 8 |
| L7 | CI and operations: Supply chain, transactional jobs, versioned caching, load, backoffice | 5 (3) | L3, L4 | F8 and F9 |
| L8 | React + TypeScript from Vue: Components and state, effects and hooks, feature structure, component tests, rendering performance | 5 (4) | L5 | Plan G (web), not written yet |
| L9 | React Native + Expo: From React DOM to Native, Expo Router, local data and secrets, push, media and device tests | 4 (3) | L6, L8 | Plan H (mobile), not written yet |
| Total | 9 phases and 9 phase tests | 45 (36) | | |

## Lesson index

### L1: Architecture core

| ID | Lesson | Track | Essential | REQ / ADR | Real code | Official pages |
|----|--------|-------|-----------|-----------|-----------|----------------|
| L1-01 | Hexagonal architecture with ports | Architecture | yes | ADR-001, ADR-002, ADR-005, REQ-N-ARC-01, REQ-F-CARD-07 | [ports.py](https://github.com/cmlooz/cherrylove-api/blob/f0a146ec1d3ee4ca5fec8b085ad5d96d9754dd0c/src/cherrylove/cards/application/ports.py)<br>[delete_card.py](https://github.com/cmlooz/cherrylove-api/blob/f0a146ec1d3ee4ca5fec8b085ad5d96d9754dd0c/src/cherrylove/cards/application/commands/delete_card.py)<br>[wiring.py](https://github.com/cmlooz/cherrylove-api/blob/f0a146ec1d3ee4ca5fec8b085ad5d96d9754dd0c/src/cherrylove/cards/wiring.py)<br>[.importlinter](https://github.com/cmlooz/cherrylove-api/blob/f0a146ec1d3ee4ca5fec8b085ad5d96d9754dd0c/.importlinter) | [Cockburn: Hexagonal architecture](https://alistair.cockburn.us/hexagonal-architecture)<br>[Python 3.14: typing.Protocol](https://docs.python.org/3.14/library/typing.html#typing.Protocol)<br>[Import Linter: contract types](https://import-linter.readthedocs.io/en/stable/contract_types/) |
| L1-02 | Tactical DDD: entities, value objects and aggregates | Architecture | yes | ADR-001, DATA-001, REQ-F-CARD-06, REQ-F-CARD-07, REQ-F-SONG-07 | [card.py](https://github.com/cmlooz/cherrylove-api/blob/f0a146ec1d3ee4ca5fec8b085ad5d96d9754dd0c/src/cherrylove/cards/domain/card.py)<br>[errors.py](https://github.com/cmlooz/cherrylove-api/blob/f0a146ec1d3ee4ca5fec8b085ad5d96d9754dd0c/src/cherrylove/cards/domain/errors.py)<br>[couple.py](https://github.com/cmlooz/cherrylove-api/blob/f0a146ec1d3ee4ca5fec8b085ad5d96d9754dd0c/src/cherrylove/identity/domain/couple.py) | [Evans: DDD Reference](https://www.domainlanguage.com/ddd/reference/)<br>[Python 3.14: frozen dataclasses](https://docs.python.org/3.14/library/dataclasses.html#frozen-instances) |
| L1-03 | Transactions and the Unit of Work | Architecture | yes | ADR-001, ADR-008, ADR-013, REQ-N-ARC-05 | [unit_of_work.py](https://github.com/cmlooz/cherrylove-api/blob/f0a146ec1d3ee4ca5fec8b085ad5d96d9754dd0c/src/cherrylove/shared/application/unit_of_work.py)<br>[django_unit_of_work.py](https://github.com/cmlooz/cherrylove-api/blob/f0a146ec1d3ee4ca5fec8b085ad5d96d9754dd0c/src/cherrylove/shared/infrastructure/django_unit_of_work.py)<br>[in_process_event_bus.py](https://github.com/cmlooz/cherrylove-api/blob/f0a146ec1d3ee4ca5fec8b085ad5d96d9754dd0c/src/cherrylove/shared/infrastructure/in_process_event_bus.py) | [Django 5.2: transactions](https://docs.djangoproject.com/en/5.2/topics/db/transactions/)<br>[Django 5.2: on_commit](https://docs.djangoproject.com/en/5.2/topics/db/transactions/#performing-actions-after-commit)<br>[PostgreSQL 18: transactions](https://www.postgresql.org/docs/18/tutorial-transactions.html) |
| L1-04 | Package boundaries in cherrylove-core | Architecture | yes | ADR-002, REQ-N-ARC-04, REQ-N-ARC-07 | after core phase 1 is merged | [Node 24: package exports](https://nodejs.org/docs/latest-v24.x/api/packages.html#exports)<br>[Node 24: ECMAScript modules](https://nodejs.org/docs/latest-v24.x/api/esm.html)<br>[TypeScript: tsconfig lib](https://www.typescriptlang.org/tsconfig/#lib) |

Phase test (L1-T): Given a small use case with a rule, a database call and an e-mail inside one function, split it into domain, port, use case and two adapters; the same tests pass with both adapters and a dependency check finds no forbidden import. Written part: name one CherryLove module where a port would be too much, and why.

### L2: Reading the API

| ID | Lesson | Track | Essential | REQ / ADR | Real code | Official pages |
|----|--------|-------|-----------|-----------|-----------|----------------|
| L2-01 | Typed Python 1: functions, dataclasses, enums and errors | Typed Python | optional | REQ-N-ARC-09 | [card.py](https://github.com/cmlooz/cherrylove-api/blob/f0a146ec1d3ee4ca5fec8b085ad5d96d9754dd0c/src/cherrylove/cards/domain/card.py)<br>[errors.py](https://github.com/cmlooz/cherrylove-api/blob/f0a146ec1d3ee4ca5fec8b085ad5d96d9754dd0c/src/cherrylove/shared/domain/errors.py) | [Python 3.14: typing](https://docs.python.org/3.14/library/typing.html)<br>[Python 3.14: dataclasses](https://docs.python.org/3.14/library/dataclasses.html)<br>[mypy: getting started](https://mypy.readthedocs.io/en/stable/getting_started.html) |
| L2-02 | Typed Python 2: unions, time zones and determinism | Typed Python | yes | REQ-N-ARC-09, REQ-F-CARD-02, REQ-F-CARD-04, REQ-F-SONG-05 | [clock.py](https://github.com/cmlooz/cherrylove-api/blob/f0a146ec1d3ee4ca5fec8b085ad5d96d9754dd0c/src/cherrylove/shared/domain/clock.py)<br>[draw.py](https://github.com/cmlooz/cherrylove-api/blob/f0a146ec1d3ee4ca5fec8b085ad5d96d9754dd0c/src/cherrylove/cards/infrastructure/draw.py)<br>[today.py](https://github.com/cmlooz/cherrylove-api/blob/f0a146ec1d3ee4ca5fec8b085ad5d96d9754dd0c/src/cherrylove/cards/application/queries/today.py) | [Python 3.14: zoneinfo](https://docs.python.org/3.14/library/zoneinfo.html)<br>[Python 3.14: hashlib](https://docs.python.org/3.14/library/hashlib.html)<br>[mypy: tagged unions](https://mypy.readthedocs.io/en/stable/literal_types.html#tagged-unions) |
| L2-03 | A request through Django and DRF | Django + DRF | yes | ADR-010, REQ-N-ARC-02, REQ-N-QA-01, REQ-N-QA-02 | [env.py](https://github.com/cmlooz/cherrylove-api/blob/f0a146ec1d3ee4ca5fec8b085ad5d96d9754dd0c/config/settings/env.py)<br>[views.py](https://github.com/cmlooz/cherrylove-api/blob/f0a146ec1d3ee4ca5fec8b085ad5d96d9754dd0c/src/cherrylove/cards/interfaces/http/views.py)<br>[problem_details.py](https://github.com/cmlooz/cherrylove-api/blob/f0a146ec1d3ee4ca5fec8b085ad5d96d9754dd0c/src/cherrylove/shared/interfaces/http/problem_details.py)<br>[request_id.py](https://github.com/cmlooz/cherrylove-api/blob/f0a146ec1d3ee4ca5fec8b085ad5d96d9754dd0c/src/cherrylove/shared/interfaces/http/middleware/request_id.py) | [Django 5.2: middleware](https://docs.djangoproject.com/en/5.2/topics/http/middleware/)<br>[DRF: exceptions](https://www.django-rest-framework.org/api-guide/exceptions/)<br>[RFC 9457: Problem Details](https://www.rfc-editor.org/rfc/rfc9457.html) |
| L2-04 | ORM and migrations: the repository is an adapter | Django + DRF | yes | ADR-001, ADR-009, DATA-001, REQ-N-ARC-08 | [orm.py](https://github.com/cmlooz/cherrylove-api/blob/f0a146ec1d3ee4ca5fec8b085ad5d96d9754dd0c/src/cherrylove/cards/infrastructure/orm.py)<br>[mappers.py](https://github.com/cmlooz/cherrylove-api/blob/f0a146ec1d3ee4ca5fec8b085ad5d96d9754dd0c/src/cherrylove/cards/infrastructure/mappers.py)<br>[repositories.py](https://github.com/cmlooz/cherrylove-api/blob/f0a146ec1d3ee4ca5fec8b085ad5d96d9754dd0c/src/cherrylove/cards/infrastructure/repositories.py)<br>[0001_initial.py](https://github.com/cmlooz/cherrylove-api/blob/f0a146ec1d3ee4ca5fec8b085ad5d96d9754dd0c/src/cherrylove/identity/infrastructure/migrations/0001_initial.py) | [Django 5.2: migrations](https://docs.djangoproject.com/en/5.2/topics/migrations/)<br>[Django 5.2: custom user model at project start](https://docs.djangoproject.com/en/5.2/topics/auth/customizing/#using-a-custom-user-model-when-starting-a-project) |
| L2-05 | Reading C4 diagrams and writing ADRs | Architecture | yes | C4-001, ADR-007, ADR-012, REQ-N-ARC-06, REQ-N-ARC-10 | docs only | [C4 model](https://c4model.com/)<br>[Nygard: Documenting architecture decisions](https://www.cognitect.com/blog/2011/11/15/documenting-architecture-decisions) |
| L2-06 | The test pyramid of the API | Testing | yes | ADR-014, REQ-N-QA-03, REQ-N-QA-06 | [test_upsert_card.py](https://github.com/cmlooz/cherrylove-api/blob/f0a146ec1d3ee4ca5fec8b085ad5d96d9754dd0c/tests/unit/cards/test_upsert_card.py)<br>[test_card_table.py](https://github.com/cmlooz/cherrylove-api/blob/f0a146ec1d3ee4ca5fec8b085ad5d96d9754dd0c/tests/integration/cards/test_card_table.py)<br>[test_card_endpoints.py](https://github.com/cmlooz/cherrylove-api/blob/f0a146ec1d3ee4ca5fec8b085ad5d96d9754dd0c/tests/integration/cards/test_card_endpoints.py) | [pytest: fixtures](https://docs.pytest.org/en/stable/how-to/fixtures.html)<br>[Django 5.2: testing](https://docs.djangoproject.com/en/5.2/topics/testing/overview/)<br>[DRF: testing](https://www.django-rest-framework.org/api-guide/testing/) |

Phase test (L2-T): Follow `PUT /api/v1/cards/{card_id}` from URL to table in the real code at the fixed commit and complete a table (file, layer, what can fail, status code); then write one missing unit test and one missing API test for a given rule. Written part: a one-page ADR for a small decision, with two rejected options.

### L3: PostgreSQL

| ID | Lesson | Track | Essential | REQ / ADR | Real code | Official pages |
|----|--------|-------|-----------|-----------|-----------|----------------|
| L3-01 | Invariants in the database: constraints, triggers and roles | PostgreSQL and performance | yes | DATA-001, ADR-008, REQ-F-AUTH-05, REQ-F-LOG-03 | [0002_couple_membership.py](https://github.com/cmlooz/cherrylove-api/blob/f0a146ec1d3ee4ca5fec8b085ad5d96d9754dd0c/src/cherrylove/identity/infrastructure/migrations/0002_couple_membership.py)<br>[0002_card_invariants.py](https://github.com/cmlooz/cherrylove-api/blob/f0a146ec1d3ee4ca5fec8b085ad5d96d9754dd0c/src/cherrylove/cards/infrastructure/migrations/0002_card_invariants.py)<br>[0001_app_role_default_privileges.py](https://github.com/cmlooz/cherrylove-api/blob/f0a146ec1d3ee4ca5fec8b085ad5d96d9754dd0c/src/cherrylove/shared/infrastructure/migrations/0001_app_role_default_privileges.py) | [PostgreSQL 18: constraints](https://www.postgresql.org/docs/18/ddl-constraints.html)<br>[PostgreSQL 18: trigger functions](https://www.postgresql.org/docs/18/plpgsql-trigger.html)<br>[PostgreSQL 18: privileges](https://www.postgresql.org/docs/18/ddl-priv.html) |
| L3-02 | Isolation levels and row locks | PostgreSQL and performance | yes | ADR-007, REQ-F-ADM-05, REQ-F-CARD-07 | [repositories.py](https://github.com/cmlooz/cherrylove-api/blob/f0a146ec1d3ee4ca5fec8b085ad5d96d9754dd0c/src/cherrylove/cards/infrastructure/repositories.py) | [PostgreSQL 18: transaction isolation](https://www.postgresql.org/docs/18/transaction-iso.html)<br>[PostgreSQL 18: row-level locks](https://www.postgresql.org/docs/18/explicit-locking.html#LOCKING-ROWS)<br>[Django 5.2: select_for_update](https://docs.djangoproject.com/en/5.2/ref/models/querysets/#select-for-update) |
| L3-03 | Indexes and EXPLAIN ANALYZE | PostgreSQL and performance | yes | DATA-001, REQ-N-PERF-01, REQ-N-PERF-03 | [queries.py](https://github.com/cmlooz/cherrylove-api/blob/f0a146ec1d3ee4ca5fec8b085ad5d96d9754dd0c/src/cherrylove/cards/infrastructure/queries.py) | [PostgreSQL 18: using EXPLAIN](https://www.postgresql.org/docs/18/using-explain.html)<br>[PostgreSQL 18: multicolumn indexes](https://www.postgresql.org/docs/18/indexes-multicolumn.html) |
| L3-04 | N+1 and reads across modules | PostgreSQL and performance | yes | ADR-001, REQ-N-PERF-02, REQ-F-HOME-02, REQ-F-FAV-04 | [public.py](https://github.com/cmlooz/cherrylove-api/blob/f0a146ec1d3ee4ca5fec8b085ad5d96d9754dd0c/src/cherrylove/identity/application/public.py)<br>[queries.py](https://github.com/cmlooz/cherrylove-api/blob/f0a146ec1d3ee4ca5fec8b085ad5d96d9754dd0c/src/cherrylove/cards/infrastructure/queries.py) | [Django 5.2: database optimization](https://docs.djangoproject.com/en/5.2/topics/db/optimization/)<br>[Django 5.2: select_related](https://docs.djangoproject.com/en/5.2/ref/models/querysets/#select-related)<br>[Django 5.2: prefetch_related](https://docs.djangoproject.com/en/5.2/ref/models/querysets/#prefetch-related) |
| L3-05 | Range partitioning and pruning | PostgreSQL and performance | optional | ADR-008, REQ-F-LOG-04 | [0001_audit_event.py](https://github.com/cmlooz/cherrylove-api/blob/f0a146ec1d3ee4ca5fec8b085ad5d96d9754dd0c/src/cherrylove/audit/infrastructure/migrations/0001_audit_event.py) | [PostgreSQL 18: table partitioning](https://www.postgresql.org/docs/18/ddl-partitioning.html)<br>[PostgreSQL 18: partition pruning](https://www.postgresql.org/docs/18/ddl-partitioning.html#DDL-PARTITION-PRUNING) |

Phase test (L3-T): On a local PostgreSQL with seeded data: add the constraint that makes an invalid state impossible, reproduce a lost update with two connections and fix it, and turn a sequential scan into an index scan, with the plans before and after. Written part: which rule belongs in the database and which in the domain.

### L4: Security

| ID | Lesson | Track | Essential | REQ / ADR | Real code | Official pages |
|----|--------|-------|-----------|-----------|-----------|----------------|
| L4-01 | Tokens: JWT access, refresh rotation and theft detection | Security | yes | ADR-004, REQ-N-SEC-03, REQ-F-ACC-03 | [jwt_tokens.py](https://github.com/cmlooz/cherrylove-api/blob/f0a146ec1d3ee4ca5fec8b085ad5d96d9754dd0c/src/cherrylove/identity/infrastructure/adapters/jwt_tokens.py)<br>[sessions.py](https://github.com/cmlooz/cherrylove-api/blob/f0a146ec1d3ee4ca5fec8b085ad5d96d9754dd0c/src/cherrylove/identity/application/commands/sessions.py) | [RFC 9700: refresh token protection](https://www.rfc-editor.org/rfc/rfc9700.html#name-refresh-token-protection)<br>[SimpleJWT: blacklist app](https://django-rest-framework-simplejwt.readthedocs.io/en/stable/blacklist_app.html)<br>[RFC 7519: JSON Web Token](https://www.rfc-editor.org/rfc/rfc7519.html) |
| L4-02 | Cookies, CSRF, CORS and security headers | Security | yes | ADR-004, REQ-N-SEC-03, REQ-N-SEC-07 | [sessions.py](https://github.com/cmlooz/cherrylove-api/blob/f0a146ec1d3ee4ca5fec8b085ad5d96d9754dd0c/src/cherrylove/identity/interfaces/http/sessions.py)<br>[cors.py](https://github.com/cmlooz/cherrylove-api/blob/f0a146ec1d3ee4ca5fec8b085ad5d96d9754dd0c/src/cherrylove/shared/interfaces/http/middleware/cors.py)<br>[security_headers.py](https://github.com/cmlooz/cherrylove-api/blob/f0a146ec1d3ee4ca5fec8b085ad5d96d9754dd0c/src/cherrylove/shared/interfaces/http/middleware/security_headers.py) | [OWASP: CSRF prevention](https://cheatsheetseries.owasp.org/cheatsheets/Cross-Site_Request_Forgery_Prevention_Cheat_Sheet.html)<br>[MDN: Set-Cookie SameSite](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Set-Cookie#samesitesamesite-value)<br>[MDN: CORS](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/CORS) |
| L4-03 | Couple-scoped authorization | Security | yes | ADR-005, REQ-N-SEC-01, REQ-N-SEC-02, REQ-F-NOTE-02 | [scoping.py](https://github.com/cmlooz/cherrylove-api/blob/f0a146ec1d3ee4ca5fec8b085ad5d96d9754dd0c/src/cherrylove/shared/infrastructure/scoping.py)<br>[actor.py](https://github.com/cmlooz/cherrylove-api/blob/f0a146ec1d3ee4ca5fec8b085ad5d96d9754dd0c/src/cherrylove/shared/interfaces/http/actor.py) | [OWASP: authorization](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html)<br>[OWASP API1:2023 BOLA](https://api-security.owasp.org/editions/2023/en/0xa1-broken-object-level-authorization/)<br>[DRF: permissions](https://www.django-rest-framework.org/api-guide/permissions/) |
| L4-04 | Envelope encryption and crypto-shredding | Security | yes | ADR-009, REQ-N-SEC-05, REQ-N-SEC-08, REQ-F-ADM-03 | [aes_gcm.py](https://github.com/cmlooz/cherrylove-api/blob/f0a146ec1d3ee4ca5fec8b085ad5d96d9754dd0c/src/cherrylove/shared/infrastructure/crypto/aes_gcm.py)<br>[dek_store.py](https://github.com/cmlooz/cherrylove-api/blob/f0a146ec1d3ee4ca5fec8b085ad5d96d9754dd0c/src/cherrylove/shared/infrastructure/crypto/dek_store.py) | [cryptography: AEAD](https://cryptography.io/en/latest/hazmat/primitives/aead/)<br>[NIST SP 800-38D: GCM](https://csrc.nist.gov/pubs/sp/800/38/d/final)<br>[Google Cloud KMS: envelope encryption](https://docs.cloud.google.com/kms/docs/envelope-encryption) |
| L4-05 | Presigned uploads and the quarantine pattern | Security | yes | ADR-007, REQ-N-SEC-06, REQ-F-MEM-09, REQ-F-MEM-10 | after API F4 is merged | [AWS S3: POST policy](https://docs.aws.amazon.com/AmazonS3/latest/developerguide/sigv4-HTTPPOSTConstructPolicy.html)<br>[Boto3: generate_presigned_post](https://docs.aws.amazon.com/boto3/latest/reference/services/s3/client/generate_presigned_post.html)<br>[OWASP: file upload](https://cheatsheetseries.owasp.org/cheatsheets/File_Upload_Cheat_Sheet.html) |
| L4-06 | Network and abuse: TLS, HSTS, throttling and failure modes | Security | optional | ADR-011, REQ-N-SEC-04, REQ-N-SEC-07 | [throttling.py](https://github.com/cmlooz/cherrylove-api/blob/f0a146ec1d3ee4ca5fec8b085ad5d96d9754dd0c/src/cherrylove/shared/interfaces/http/throttling.py)<br>[redis_cache.py](https://github.com/cmlooz/cherrylove-api/blob/f0a146ec1d3ee4ca5fec8b085ad5d96d9754dd0c/src/cherrylove/shared/infrastructure/redis_cache.py) | [DRF: throttling](https://www.django-rest-framework.org/api-guide/throttling/)<br>[MDN: Strict-Transport-Security](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Strict-Transport-Security)<br>[OWASP: authentication](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html) |

Phase test (L4-T): Six short scenarios (stolen refresh token, forged form, guessed ID of another couple, leaked backup, renamed executable upload, login flood): for each one, an `assert` proves the attack works on a naive version and fails on the fixed one. Written part: the residual risk of each defence.

### L5: Contract and core

| ID | Lesson | Track | Essential | REQ / ADR | Real code | Official pages |
|----|--------|-------|-----------|-----------|-----------|----------------|
| L5-01 | Contract-first and contract drift | Architecture | yes | ADR-003, API-001, REQ-N-ARC-03 | [openapi.v1.yaml](https://github.com/cmlooz/cherrylove-api/blob/f0a146ec1d3ee4ca5fec8b085ad5d96d9754dd0c/contract/openapi.v1.yaml)<br>[contract_drift.py](https://github.com/cmlooz/cherrylove-api/blob/f0a146ec1d3ee4ca5fec8b085ad5d96d9754dd0c/scripts/contract_drift.py) | [OpenAPI Specification 3.1.0](https://spec.openapis.org/oas/v3.1.0.html)<br>[drf-spectacular](https://drf-spectacular.readthedocs.io/en/latest/)<br>[oasdiff: breaking changes](https://github.com/oasdiff/oasdiff/blob/main/docs/BREAKING-CHANGES.md) |
| L5-02 | Generated types with zero runtime | React + TypeScript | yes | ADR-003, ADR-015, REQ-N-ARC-03 | [source.toml](https://github.com/cmlooz/cherrylove-api/blob/f0a146ec1d3ee4ca5fec8b085ad5d96d9754dd0c/contract/source.toml)<br>after core phase 2 is merged | [openapi-typescript: introduction](https://openapi-ts.dev/introduction)<br>[TypeScript: indexed access types](https://www.typescriptlang.org/docs/handbook/2/indexed-access-types.html)<br>[TypeScript: type-only imports](https://www.typescriptlang.org/docs/handbook/release-notes/typescript-3-8.html#type-only-imports-and-export) |
| L5-03 | The API client: injected fetch and single-flight refresh | Architecture | yes | ADR-003, ADR-004, ADR-010, REQ-N-ARC-07, REQ-N-ARC-09 | after core phase 3 is merged | [MDN: using Fetch](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API/Using_Fetch)<br>[MDN: Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)<br>[RFC 9457: members](https://www.rfc-editor.org/rfc/rfc9457.html#name-members-of-a-problem-detail) |
| L5-04 | Validation: shape on the client, rules on the server | React + TypeScript | yes | ADR-010, REQ-F-SYNC-10, REQ-N-ARC-09 | [serializers.py](https://github.com/cmlooz/cherrylove-api/blob/f0a146ec1d3ee4ca5fec8b085ad5d96d9754dd0c/src/cherrylove/cards/interfaces/http/serializers.py)<br>after core phase 4 is merged | [RFC 6901: JSON Pointer](https://www.rfc-editor.org/rfc/rfc6901.html)<br>[DRF: serializer validation](https://www.django-rest-framework.org/api-guide/serializers/#validation)<br>[TypeScript: narrowing](https://www.typescriptlang.org/docs/handbook/2/narrowing.html) |
| L5-05 | i18n: typed keys, plurals and dates | React + TypeScript | optional | ADR-012, REQ-N-UX-03, REQ-F-ACC-04 | after core phase 5 is merged | [TypeScript: template literal types](https://www.typescriptlang.org/docs/handbook/2/template-literal-types.html)<br>[MDN: Intl.DateTimeFormat](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Intl/DateTimeFormat)<br>[Django 5.2: translation](https://docs.djangoproject.com/en/5.2/topics/i18n/translation/) |

Phase test (L5-T): A contract change arrives: classify it as breaking or not, regenerate the types, let `tsc` point to the broken code, fix the client and prove with a fake `fetch` that a double 401 refreshes only once.

### L6: Offline and sync

| ID | Lesson | Track | Essential | REQ / ADR | Real code | Official pages |
|----|--------|-------|-----------|-----------|-----------|----------------|
| L6-01 | The outbox: local writes that survive | Offline and sync | yes | ADR-006, REQ-F-SYNC-02, REQ-F-SYNC-08, REQ-F-SYNC-09 | after core phase 6 is merged | [MDN: using IndexedDB](https://developer.mozilla.org/en-US/docs/Web/API/IndexedDB_API/Using_IndexedDB)<br>[W3C: IndexedDB](https://www.w3.org/TR/IndexedDB/)<br>[SQLite: transactions](https://www.sqlite.org/lang_transaction.html) |
| L6-02 | One counter per couple, and cursors | Offline and sync | yes | ADR-006, REQ-F-SYNC-01, REQ-F-SYNC-06 | [change_recorder.py](https://github.com/cmlooz/cherrylove-api/blob/f0a146ec1d3ee4ca5fec8b085ad5d96d9754dd0c/src/cherrylove/shared/application/change_recorder.py)<br>after API F7 is merged | [PostgreSQL 18: sequence functions](https://www.postgresql.org/docs/18/functions-sequence.html)<br>[PostgreSQL 18: transaction isolation](https://www.postgresql.org/docs/18/transaction-iso.html) |
| L6-03 | Idempotent replays and last-write-wins | Offline and sync | yes | ADR-006, REQ-F-SYNC-03, REQ-F-SYNC-04, REQ-F-SYNC-05 | after API F7 is merged | [RFC 9110: idempotent methods](https://www.rfc-editor.org/rfc/rfc9110.html#name-idempotent-methods)<br>[RFC 9562: UUID version 7](https://www.rfc-editor.org/rfc/rfc9562.html#name-uuid-version-7)<br>[PostgreSQL 18: INSERT ON CONFLICT](https://www.postgresql.org/docs/18/sql-insert.html#SQL-ON-CONFLICT) |
| L6-04 | Property-based and model-based tests | Testing | yes | ADR-014, REQ-N-QA-03, REQ-F-SYNC-04 | after API F7 and core phase 7 are merged | [Hypothesis: stateful testing](https://hypothesis.readthedocs.io/en/latest/stateful.html)<br>[fast-check: model-based testing](https://fast-check.dev/docs/guides/model-based-testing/) |
| L6-05 | The upload queue: ordering, batching and retries | Offline and sync | optional | ADR-006, ADR-007, REQ-F-SYNC-07, REQ-F-MEM-10 | after core phase 8 is merged | [AWS Builders Library: backoff with jitter](https://builder.aws.com/content/3EumjoZascWd1oZiEgL8ORlv3qE/timeouts-retries-and-backoff-with-jitter)<br>[RFC 9110: Retry-After](https://www.rfc-editor.org/rfc/rfc9110.html#name-retry-after) |

Phase test (L6-T): A property-based test runs random operations on two devices, with lost responses, repeated pushes and an expired cursor; the learner's engine must end with both devices equal to the server. Written part: one case where last-write-wins loses data and why CherryLove accepts it.

### L7: CI and operations

| ID | Lesson | Track | Essential | REQ / ADR | Real code | Official pages |
|----|--------|-------|-----------|-----------|-----------|----------------|
| L7-01 | Supply chain and reproducible builds | CI | yes | ADR-015, ADR-016, REQ-N-QA-04, REQ-N-QA-05 | [ci.yml](https://github.com/cmlooz/cherrylove-api/blob/f0a146ec1d3ee4ca5fec8b085ad5d96d9754dd0c/.github/workflows/ci.yml)<br>[pins.toml](https://github.com/cmlooz/cherrylove-api/blob/f0a146ec1d3ee4ca5fec8b085ad5d96d9754dd0c/pins.toml)<br>[dependabot.yml](https://github.com/cmlooz/cherrylove-api/blob/f0a146ec1d3ee4ca5fec8b085ad5d96d9754dd0c/.github/dependabot.yml) | [GitHub Actions: secure use](https://docs.github.com/en/actions/reference/security/secure-use)<br>[uv: locking and syncing](https://docs.astral.sh/uv/concepts/projects/sync/)<br>[GitHub Packages: npm registry](https://docs.github.com/en/packages/working-with-a-github-packages-registry/working-with-the-npm-registry) |
| L7-02 | Transactional jobs and push notifications | Django + DRF | yes | ADR-013, REQ-F-NOTIF-01, REQ-F-NOTIF-04, REQ-F-NOTIF-05 | [job_queue.py](https://github.com/cmlooz/cherrylove-api/blob/f0a146ec1d3ee4ca5fec8b085ad5d96d9754dd0c/src/cherrylove/shared/application/job_queue.py)<br>[django_job_queue.py](https://github.com/cmlooz/cherrylove-api/blob/f0a146ec1d3ee4ca5fec8b085ad5d96d9754dd0c/src/cherrylove/shared/infrastructure/django_job_queue.py)<br>[publish_due_cards.py](https://github.com/cmlooz/cherrylove-api/blob/f0a146ec1d3ee4ca5fec8b085ad5d96d9754dd0c/src/cherrylove/cards/application/commands/publish_due_cards.py) | [django-tasks (backport)](https://github.com/RealOrangeOne/django-tasks)<br>[Expo: sending push notifications](https://docs.expo.dev/push-notifications/sending-notifications/)<br>[RFC 8030: Web Push](https://www.rfc-editor.org/rfc/rfc8030.html) |
| L7-03 | Caching: versioned keys instead of invalidation | PostgreSQL and performance | optional | ADR-011, REQ-N-PERF-04 | [cache.py](https://github.com/cmlooz/cherrylove-api/blob/f0a146ec1d3ee4ca5fec8b085ad5d96d9754dd0c/src/cherrylove/shared/application/cache.py)<br>[redis_cache.py](https://github.com/cmlooz/cherrylove-api/blob/f0a146ec1d3ee4ca5fec8b085ad5d96d9754dd0c/src/cherrylove/shared/infrastructure/redis_cache.py) | [Redis: EXPIRE](https://redis.io/docs/latest/commands/expire/)<br>[Django 5.2: cache versioning](https://docs.djangoproject.com/en/5.2/topics/cache/#cache-versioning) |
| L7-04 | Load testing with one million rows | PostgreSQL and performance | optional | ADR-014, REQ-N-PERF-01, REQ-N-PERF-06 | after API F6 is merged | [k6: thresholds](https://grafana.com/docs/k6/latest/using-k6/thresholds/)<br>[k6: load test types](https://grafana.com/docs/k6/latest/testing-guides/test-types/) |
| L7-05 | The backoffice is another inbound adapter | Django + DRF | yes | ADR-001, REQ-F-ADM-04, REQ-F-ADM-06, REQ-F-ADM-08 | after API F9 is merged | [Django 5.2: admin site](https://docs.djangoproject.com/en/5.2/ref/contrib/admin/)<br>[Django 5.2: groups](https://docs.djangoproject.com/en/5.2/topics/auth/default/#groups)<br>[PostgreSQL 18: materialized views](https://www.postgresql.org/docs/18/rules-materializedviews.html) |

Phase test (L7-T): Review a pull request with five planted problems (unpinned action, job enqueued outside the transaction, push with private text, permission checked only in the menu, secret in a log); find them and fix two with a test. Written part: what to look at first when p95 goes over 200 ms.

### L8: React + TypeScript from Vue

| ID | Lesson | Track | Essential | REQ / ADR | Real code | Official pages |
|----|--------|-------|-----------|-----------|-----------|----------------|
| L8-01 | From Vue to React: components, JSX and state | React + TypeScript | yes | ADR-002, REQ-N-ARC-07 | after plan G exists | [React: thinking in React](https://react.dev/learn/thinking-in-react)<br>[React: state as a snapshot](https://react.dev/learn/state-as-a-snapshot)<br>[React: using TypeScript](https://react.dev/learn/typescript) |
| L8-02 | Effects, data fetching and custom hooks | React + TypeScript | yes | ADR-002, REQ-F-SYNC-01, REQ-F-SYNC-08 | after plan G exists | [React: you might not need an effect](https://react.dev/learn/you-might-not-need-an-effect)<br>[React: custom hooks](https://react.dev/learn/reusing-logic-with-custom-hooks)<br>[React: useSyncExternalStore](https://react.dev/reference/react/useSyncExternalStore) |
| L8-03 | Feature structure: containers and presentational components | React + TypeScript | yes | ADR-002, REQ-N-ARC-04 | after plan G exists | [React: sharing state between components](https://react.dev/learn/sharing-state-between-components)<br>[React: passing data with context](https://react.dev/learn/passing-data-deeply-with-context) |
| L8-04 | Testing components and accessibility | Testing | yes | ADR-014, REQ-N-UX-02 | after plan G exists | [Testing Library: query priority](https://testing-library.com/docs/queries/about/#priority)<br>[Playwright: accessibility testing](https://playwright.dev/docs/accessibility-testing)<br>[W3C: WCAG 2.2 quick reference](https://www.w3.org/WAI/WCAG22/quickref/) |
| L8-05 | Rendering performance in the gallery | React + TypeScript | optional | REQ-N-PERF-05, REQ-F-MEM-01, REQ-F-MEM-02 | after plan G exists | [React: memo](https://react.dev/reference/react/memo)<br>[React: lazy](https://react.dev/reference/react/lazy)<br>[MDN: lazy loading](https://developer.mozilla.org/en-US/docs/Web/Performance/Guides/Lazy_loading) |

Phase test (L8-T): Build one CherryLove list screen twice: first as in Vue, then with React idioms, with a container, a presentational component, loading, empty and error states, and tests by role. Adjusted when plan G exists.

### L9: React Native + Expo

| ID | Lesson | Track | Essential | REQ / ADR | Real code | Official pages |
|----|--------|-------|-----------|-----------|-----------|----------------|
| L9-01 | From React DOM to React Native | React Native + Expo | yes | ADR-002, REQ-N-ARC-07 | after plan H exists | [React Native: core components](https://reactnative.dev/docs/intro-react-native-components)<br>[React Native: flexbox](https://reactnative.dev/docs/flexbox)<br>[React Native: accessibility](https://reactnative.dev/docs/accessibility) |
| L9-02 | Routes and structure with Expo Router | React Native + Expo | yes | ADR-002, REQ-F-HOME-03, REQ-F-HOME-04 | after plan H exists | [Expo Router: introduction](https://docs.expo.dev/router/introduction/)<br>[Expo Router: authentication](https://docs.expo.dev/router/advanced/authentication/) |
| L9-03 | Local data and secrets on the device | React Native + Expo | yes | ADR-004, ADR-006, REQ-F-SYNC-09, REQ-N-SEC-03 | after plan H exists | [Expo SDK 58: SQLite](https://docs.expo.dev/versions/v58.0.0/sdk/sqlite/)<br>[Expo SDK 58: SecureStore](https://docs.expo.dev/versions/v58.0.0/sdk/securestore/) |
| L9-04 | Push, media and end-to-end tests on the device | React Native + Expo | optional | ADR-013, ADR-014, REQ-F-NOTIF-03, REQ-N-PERF-05 | after plan H exists | [Expo SDK 58: Notifications](https://docs.expo.dev/versions/v58.0.0/sdk/notifications/)<br>[Expo SDK 58: ImageManipulator](https://docs.expo.dev/versions/v58.0.0/sdk/imagemanipulator/)<br>[Maestro docs](https://docs.maestro.dev/) |

Phase test (L9-T): Take the L8 screen to Expo with the same core code: local read while offline, visible pending state, and a list of what could not be shared and why. Adjusted when plan H exists.

## Lessons per implementation step

Concepts come from the "Concepts" lines of the API plan (F0 to F9) and the core plan (core 1 to 9). Before
reviewing a step, take the lessons of its concepts.

### API steps

| Step | Concept | Lesson |
|------|---------|--------|
| F0 | architecture fitness functions | L1-01 |
| F0 | 12-factor configuration | L2-03 |
| F0 | a spike as a decision tool | L2-05 |
| F0 | least-privilege DB roles | L3-01 |
| F0 | contract drift | L5-01 |
| F0 | lockfiles and reproducible builds | L7-01 |
| F0 | supply-chain hygiene (SHA-pinned actions) | L7-01 |
| F1 | ports and adapters | L1-01 |
| F1 | Unit of Work | L1-03 |
| F1 | why audit and jobs are transactional but events are not | L1-03 |
| F1 | RFC 9457 | L2-03 |
| F1 | append-only enforced by the database | L3-01 |
| F1 | range partitioning | L3-05 |
| F1 | AEAD and envelope encryption | L4-04 |
| F1 | fail-open vs fail-closed | L4-06 |
| F2 | custom user model timing | L2-04 |
| F2 | invariants as DB constraints and triggers | L3-01 |
| F2 | token rotation and theft detection | L4-01 |
| F2 | CSRF with SameSite + custom header | L4-02 |
| F2 | throttling | L4-06 |
| F2 | server-side i18n with gettext | L5-05 |
| F2 | cache invalidation | L7-03 |
| F3 | aggregate invariants | L1-02 |
| F3 | civil dates vs instants (DST) | L2-02 |
| F3 | deterministic randomness | L2-02 |
| F3 | encryption confined to mappers | L2-04 |
| F3 | versioned cache keys instead of invalidation | L7-03 |
| F4 | consistency boundaries (why Song and Place live in memories) | L1-02 |
| F4 | discriminated unions | L2-02 |
| F4 | pessimistic row locks | L3-02 |
| F4 | presigned POST policies | L4-05 |
| F4 | quarantine pattern | L4-05 |
| F4 | metadata privacy (EXIF) | L4-05 |
| F5 | events as the seam for cross-module reactions | L1-03 |
| F5 | "invisible = not found" as one code path | L4-03 |
| F6 | reading EXPLAIN ANALYZE | L3-03 |
| F6 | composition through facades | L3-04 |
| F6 | N+1 across module borders | L3-04 |
| F6 | read-time correctness vs event-driven cleanup | L3-04 |
| F6 | load testing | L7-04 |
| F7 | why a per-couple serialized counter beats timestamps | L6-02 |
| F7 | idempotency keys | L6-03 |
| F7 | LWW and its honest limits | L6-03 |
| F7 | property-based testing | L6-04 |
| F8 | transactional job enqueue | L7-02 |
| F8 | idempotency keys vs slot keys | L7-02 |
| F8 | push delivery and receipts | L7-02 |
| F8 | checking preferences at execution time | L7-02 |
| F9 | partition pruning | L3-05 |
| F9 | crypto-shredding | L4-04 |
| F9 | admin as just another inbound adapter | L7-05 |
| F9 | RBAC with Django groups | L7-05 |
| F9 | rollups vs raw scans | L7-05 |

### Core steps

| Step | Concept | Lesson |
|------|---------|--------|
| core 1 | npm package anatomy and exports maps | L1-04 |
| core 1 | ESM vs CJS | L1-04 |
| core 1 | tsconfig lib as an architecture fence | L1-04 |
| core 1 | supply-chain basics (SHA-pinned actions, least-privilege tokens) | L7-01 |
| core 1 | registries and auth | L7-01 |
| core 2 | contract-first vs code-first | L5-01 |
| core 2 | why snake_case in TS | L5-01 |
| core 2 | types-only codegen (zero runtime) | L5-02 |
| core 2 | reproducible builds through checksums | L5-02 |
| core 3 | ports and adapters on the client | L5-03 |
| core 3 | why fetch is injected | L5-03 |
| core 3 | single-flight concurrency | L5-03 |
| core 3 | RFC 9457 | L5-03 |
| core 3 | validation-before-try/catch in practice | L5-03 |
| core 4 | where validation belongs | L5-04 |
| core 4 | JSON Pointer | L5-04 |
| core 4 | property-based testing basics | L6-04 |
| core 5 | "build vs buy" for i18n | L2-05 |
| core 5 | typed keys without codegen | L5-05 |
| core 5 | template literal types | L5-05 |
| core 5 | why civil dates must not touch the device timezone | L5-05 |
| core 6 | contract tests for ports (one suite, many adapters) | L2-06 |
| core 6 | outbox pattern | L6-01 |
| core 6 | atomicity on the client | L6-01 |
| core 6 | idempotency keys | L6-03 |
| core 6 | last-write-wins vs field merge | L6-03 |
| core 7 | cursors and why timestamps fail | L6-02 |
| core 7 | model-based property testing | L6-04 |
| core 7 | deterministic time through a port | L6-04 |
| core 7 | backoff with jitter | L6-05 |
| core 8 | presigned POST and why the server never proxies bytes | L4-05 |
| core 8 | dependency ordering between queues | L6-05 |
| core 8 | request batching to avoid N+1 on the client | L6-05 |
| core 9 | design tokens as a platform-neutral contract | excluded until UX-001 is approved |
| core 9 | WCAG contrast math | excluded until UX-001 is approved |
| core 9 | copy as a reviewed artifact | excluded until UX-001 is approved |

## Tracks

| Track | Lessons |
|-------|---------|
| Architecture | L1-01, L1-02, L1-03, L1-04, L2-05, L5-01, L5-03 |
| Typed Python | L2-01, L2-02 |
| Django + DRF | L2-03, L2-04, L7-02, L7-05 |
| Testing | L2-06, L6-04, L8-04 |
| PostgreSQL and performance | L3-01, L3-02, L3-03, L3-04, L3-05, L7-03, L7-04 |
| Security | L4-01, L4-02, L4-03, L4-04, L4-05, L4-06 |
| React + TypeScript | L5-02, L5-04, L5-05, L8-01, L8-02, L8-03, L8-05 |
| Offline and sync | L6-01, L6-02, L6-03, L6-05 |
| CI | L7-01 |
| React Native + Expo | L9-01, L9-02, L9-03, L9-04 |

## Not included

| Item | When it enters |
|------|----------------|
| Core 9 (design tokens and UI copy) | After UX-001 is approved |
| Final web lessons (L8) | Adjusted when plan G exists |
| Final mobile lessons (L9) | Adjusted when plan H exists |

## Next step

Take L1-01, and then write the next notebook, L1-02.
