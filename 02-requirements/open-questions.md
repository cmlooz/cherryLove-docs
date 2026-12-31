---
id: REQ-DOC-004
status: approved
approved_by: Camilo
approved_at: 2026-11-11
---

# Open questions

All v0 questions were answered on 2026-11-09. Decisions live in `00-governance/decision-log.md`.

## Still open (blocks freeze)

None.

## Still open (post-freeze, does not block)

| ID | Question | Recommendation |
|----|----------|----------------|
| OQ-002 | Staff accounts can archive couples and see metadata (REQ-F-ADM-*), but no frozen requirement asks for a second factor on staff login (raised by ADR-004 §5). | Add TOTP 2FA for staff in v1 as a new REQ ID. Staff are few, the admin is the most privileged surface, and Django has mature TOTP support. |
| OQ-005 | REQ-F-ADM-03 offers an export before the 90-day purge, but REQ-F-AUTH-09 forbids login for an archived couple and DEC-015 forbids staff from seeing content. Who receives the export, how, and in what format? (raised by IMPL-API-001 F9.6) | On archive, a job builds a ZIP per couple (JSON of the couple's content, decrypted with the DEK, plus media originals) and emails each partner a single-use download link valid 7 days. An admin action "resend export link" issues a new link without ever showing content to staff. |
| OQ-010 | Yearly reminders (REQ-F-NOTIF-02, DEC-036) for a relationship start or birth date on 29 February have no date in non-leap years. (raised by IMPL-API-001 F8.9) | Send on 28 February in non-leap years. |
| OQ-019 | ADR-006 §4 sends a pull `{op: delete, id}` for anything that exists but is invisible to the actor. For a partner's `only_me` note (or scheduled card) that was **never** visible to them, that bare delete reveals an ID they never had — and when it was written — against ADR-005 §4 / DEC-014 ("the partner must not learn it exists"). (raised by IMPL-API-001 F7.4) | Amend ADR-006 §4: add `ever_visible_to_partner` to `sync_entity_index`; an invisible entity that was never visible to the partner is skipped, one that was visible before is sent as `delete`. Alternative: keep §4 and accept the existence/timing leak. |
| OQ-020 | A job that deletes stored media (`media.delete_quarantine`, `media.delete_objects`) gives up after 6 attempts, about 5.5 hours (ADR-013 §2). It is marked `failed`, with a `job.failed` audit event, and never runs again: its idempotency key was already used. If the object storage is down for longer than that, the objects stay there, although the row says `deleted` or `rejected` or is gone. (raised by the review of IMPL-API-001 F4) | Add a daily job in F8.4 that queues the failed `media.delete_*` jobs again with a dated key. F4 does not change. |
| OQ-043 | The box and the links of DEC-110 need a target, and nothing says where the policy and the terms live or who writes them. (raised by UX-001-D §8) | Two public pages of the web app, in es and en, that can be read with no session; mobile opens them in the browser. Camilo provides the text, reviewed apart, before the first real couple is invited. |

## Resolved open questions

| ID | Resolved by | Outcome |
|----|-------------|---------|
| OQ-001 | DEC-034, REQ-N-PERF-06 | Load-data generator in v1 with a 1 M-row seed per hot table (2026-11-11). |
| OQ-003 | DEC-036 | Anniversary reminder is yearly in v1 (2026-11-12). |
| OQ-004 | DEC-037 | MinIO dropped; local S3-compatible server chosen by a plan F spike with a presigned-POST acceptance test (2026-11-12). |
| OQ-006 | DEC-048 | Drift check exact per implemented operation; unbuilt operations listed in `contract/pending-operations.txt`, which only shrinks and is empty after F9 (2026-11-18). |
| OQ-007 | DEC-049 | Additive contract endpoint for batched client-reported views; server-observed `GET`s logged too (2026-11-18). |
| OQ-008 | DEC-050 | `media_asset` added to `SyncEntityType`; `media_get_asset` stays (2026-11-18). |
| OQ-009 | API-001 (`SongInput.memory_ids`) | Already answered by the approved contract: the song form sets `song_id` on the author's own memories only (2026-11-13). |
| OQ-011 | DEC-041 | Core pins API-001 from `cmlooz/cherryLove-docs` at a commit SHA with its sha256, and switches to the first `contract-v1.*` asset when plan F publishes it (raised as OQ-H2-1 by IMPL-CORE-001, 2026-11-13). |
| OQ-012 | DEC-042 | `0.y.z` while building; from `1.0.0`: core major = contract major, contract additive or core feature → minor, fix → patch; core-only breaking changes inside v1 go through deprecation (raised as OQ-H2-2 by IMPL-CORE-001, 2026-11-13). |
| OQ-013 | DEC-043 | Core dev dependencies `@vitest/coverage-v8` 5.1.0 and `vite` 8.3.8; ADR-016 §4 amended (raised as OQ-H2-3 by IMPL-CORE-001, 2026-11-13). |
| OQ-014 | DEC-044 | Plan F publishes the contract asset also as JSON (F0.12); core reads it with `JSON.parse`, no dependency (raised as OQ-H2-4 by IMPL-CORE-001, 2026-11-13). |
| OQ-015 | DEC-045 | On 410 `cursor_expired`, entities and cursor are wiped; the outbox is kept and replayed after the full resync (interpretation of ADR-006 §4, REQ-F-SYNC-02) (raised as OQ-H2-5 by IMPL-CORE-001, 2026-11-13). |
| OQ-016 | DEC-046 | Plan F adds an additive `FieldErrorCode` enum to the contract (F0.8); core checks `validation.<code>` in es and en (raised as OQ-H2-6 by IMPL-CORE-001, 2026-11-13). |
| OQ-017 | DEC-051 | `sid` claim (refresh family id) in the access token; password change keeps that family and revokes the rest (2026-11-25). |
| OQ-018 | DEC-052 | A `publish_at` in the past is allowed on create and on edit; the card is published at once through the publish code path (2026-12-21). |
| OQ-036 | DEC-108 | The device goes back to what the server has; what the person wrote is kept in "Cambios por enviar" until they edit and send it again or discard it (raised by UX-001-C §15, 2026-12-30). |
| OQ-037 | DEC-109 | Log out needs a connection and sends what is waiting first; after it, no content stays on the device. If the session ends by itself, the changes stay for the same person and are deleted if someone else logs in (raised by UX-001-C §15, 2026-12-30). |
| OQ-038 | DEC-111 | The album never cuts a file or direct link, and stays paused while a Spotify or YouTube player is open. Outside "Nuestras canciones", only a file or direct link goes on, in a small bar (raised by UX-001-C §15, 2026-12-30). |
| OQ-039 | DEC-112 | A video shows its still image and plays only when pressed; the album waits and goes on ~8 s after the end (raised by UX-001-C §15, 2026-12-30). |
| OQ-040 | DEC-114, REQ-F-CARD-09 | "Mis cartas" has two tabs, the second with the partner's published cards; the push of a card opens it there (raised by UX-001-C §15, 2026-12-30). |
| OQ-041 | DEC-115, REQ-F-ADM-11 | An admin corrects the start date of the relationship; the app shows no edit (raised by UX-001-C §15, 2026-12-30). |
| OQ-042 | DEC-110 | Links on "Crear tu cuenta" and "Mi cuenta", and one required box on "Crear tu cuenta" with the date of acceptance stored; where the text lives is OQ-043 (raised by UX-001-C §15, 2026-12-30). |

## Resolved v0 questions

| v0 ID | Resolved by | Outcome |
|-------|-------------|---------|
| Q-CARD-001 | DEC-006, REQ-F-CARD-01/02 | Carousel if several; random past card if none (v0 rec "newest wins / empty" rejected). |
| Q-MAP-001 | REQ-F-PLACE-04 | Star favorites the place (proposal text already says so). |
| Q-OFFLINE-001 | REQ-F-SYNC-09 | SQLite on mobile, IndexedDB on web. |
| Q-MEDIA-001 | DEC-009, DEC-010 | Object storage (not Django disk) + local cache; mixed music sources; no OAuth in v1. |
| Q-EDIT-001 | REQ-F-* "own only" rows | Author edits/deletes; both read and favorite. |
| Q-DIARY-001 | DEC-014 | `shared` or `only_me` (v0 rec "all shared" rejected). |
| Q-FAV-001 | DEC-011, REQ-F-FAV-01 | Personal favorites; memories grouped by date. |
| Q-TZ-001 | DEC-024 | Couple timezone, civil dates. |
| Q-INVITE-001 | DEC-028, REQ-F-AUTH-10 | Hard reject. |
| Q-ADM-001 | DEC-015 | Metadata only; no break-glass in v1. |
| Q-DB-001 | REQ-N-ARC-08 | PostgreSQL behind repositories. |
| Q-API-001 | DEC-029 | Django REST Framework. |
| Q-ADMIN-UI-001 | DEC-005 | Django Admin + custom views. |
| Q-I18N-001 | DEC-021, DEC-030 | UI Spanish + English; docs and code in English. |
| Q-MAP-002 | DEC-013 | OpenStreetMap. |
| Q-SOFTDEL-001 | REQ-F-SYNC-05 | Soft delete everywhere (tombstones). |
| X-001 | REQ-N-ARC-03 | Accepted. |
| X-002 | DEC-003 | Accepted in spirit: shared `cherrylove-core` (types, client, validation, sync, tokens, i18n); no React Native Web. |
| X-003 | REQ-N-QA-01, REQ-F-LOG-01 | Accepted. |
| X-004 | REQ-N-UX-01 | Accepted. |
