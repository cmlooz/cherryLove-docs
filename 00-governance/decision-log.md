---
id: GOV-003
status: approved
approved_by: Camilo
approved_at: 2026-11-09
---

# Decision log

Append-only. Each row was answered explicitly by Camilo. Changing a decision = new row that supersedes the old one.

## 2026-11-09 — Session 0/A (requirements)

| ID | Topic | Decision |
|----|-------|----------|
| DEC-001 | Prior "couple-app" project | Start from scratch; new repos. couple-app is not reused. |
| DEC-002 | Backend architecture | Modular monolith, pragmatic hexagonal (plain-Python domain, ORM behind repositories). |
| DEC-003 | Web vs mobile | Separate UIs (React DOM / React Native) + shared core package. |
| DEC-004 | Repos | Private polyrepo: `cherrylove-api`, `cherrylove-web`, `cherrylove-mobile`, `cherrylove-core` (GitHub Packages), `cherryLove-docs`. |
| DEC-005 | Admin app | Customized Django Admin + custom views. |
| DEC-006 | Several cards same day | Carousel, same order for both. |
| DEC-007 | Future cards | Partner sees a counter only. |
| DEC-008 | Album auto-scroll | Photo by photo per date; pause on touch; resume after ~8 s. |
| DEC-009 | Uploaded files | S3-compatible object storage (MinIO locally) + device cache. |
| DEC-010 | Music | Mixed: file/URL = background audio; Spotify/YouTube = visible embed. |
| DEC-011 | Favorites | Per user; home timeline shows both partners' with who-starred indicator. |
| DEC-012 | Place | First-class entity; 1 place → N memories. |
| DEC-013 | Maps | OpenStreetMap. |
| DEC-014 | Diary visibility | `shared` (default) or `only_me`. |
| DEC-015 | Staff privacy | Metadata only, never content. |
| DEC-016 | Staff roles | superadmin, admin, support (read-only). |
| DEC-017 | Invite expiry | 72 h, resendable. |
| DEC-018 | Partial onboarding | One partner alone can already use the app. |
| DEC-019 | Couple ends | Archive → 90 days → purge. |
| DEC-020 | Quotas | Configurable; defaults 5 GB/couple, 20/200/30 MB photo/video/audio. |
| DEC-021 | UI language | Spanish and English from v1. |
| DEC-022 | Mobile & local env | Expo + Docker Compose; production in a later ADR. |
| DEC-023 | Tests & commits | ≥ 1 test per code step + integration per phase; Conventional Commits; 1 commit/step; 1 PR/phase; coverage services ≥ 90 %, overall ≥ 80 %. |
| DEC-024 | Card lock & timezone | Card locked once published; "today" in couple timezone. |
| DEC-025 | Diary & account | Star on notes; name editable; birth date admin-only. |
| DEC-026 | v1 extras | Password recovery, push, anniversary/birthday reminders. |
| DEC-027 | Backlog | Export book, dark mode, OpenTelemetry, load generator (see OQ-001), feature flags. |
| DEC-028 | Who creates a couple | The admin, with two emails. No self-service. |
| DEC-029 | Django API style | Django REST Framework. |
| DEC-030 | Docs language | English. Spanish v0 drafts from session 0 are superseded by this repo. |
| DEC-031 | Conflicting recommendations | Today's approved decisions prevail over unanswered v0 recommendations. |

## 2026-11-10 — Workspace preparation

| ID | Topic | Decision |
|----|-------|----------|
| DEC-032 | Git identity | `cmlooz <84087705+cmlooz@users.noreply.github.com>` (GitHub noreply). |
| DEC-033 | Code repos timing | Code repos are created after the requirements freeze and architecture ADRs (session R). |

## 2026-11-11 — Session A (requirements freeze)

| ID | Topic | Decision |
|----|-------|----------|
| DEC-034 | Load-data generator (OQ-001) | In v1: seed of **1 M rows** per hot table to verify REQ-N-PERF-03. Supersedes the "load generator" item of DEC-027; the rest of DEC-027 stays in backlog. |
| DEC-035 | Requirements freeze | REQ-DOC-001…004 approved as-is. All REQ-F-* / REQ-N-* IDs are immutable; rows sourced `—` (senior recommendation) are accepted. Changes need a new ID. |

## 2026-11-12 — Session C (architecture)

| ID | Topic | Decision |
|----|-------|----------|
| DEC-036 | Anniversary reminder cadence (OQ-003) | **Yearly** anniversary from relationship start in v1. A monthly reminder would need a new REQ ID. |
| DEC-037 | Local object storage (OQ-004) | MinIO is dropped (repository archived, no longer maintained). DEC-009 stands for "S3-compatible object storage + device cache"; the local server is chosen by a spike in the first step of plan F. Acceptance test: presigned POST with `content-length-range` and `Content-Type` conditions (ADR-007 §2). Supersedes the "MinIO locally" part of DEC-009. |
| DEC-038 | GitHub plan | Stay on **GitHub Free** with private repos on GitHub (DEC-004). Free does not allow branch protection or rulesets on private repos (verified: HTTP 403 "Upgrade to GitHub Pro"). Replacement: `ci` runs on every PR; repo setting allows **rebase merge only**; a versioned `.githooks/pre-push` (enabled with `core.hooksPath`) rejects pushes to `main`; agents never push to `main`. Supersedes the server-side enforcement in ADR-015 §2; upgrading to Pro restores it without other changes. |
| DEC-039 | Repo visibility | Repos are **public for now** on GitHub Free, so ADR-015 §2 branch protection applies server-side as designed. Supersedes DEC-038 and the "private" attribute of DEC-004 until Camilo decides otherwise. Rules: no secrets ever in a repo (KEK, tokens and keys only in env files outside git or Actions secrets); docs carry no personal data beyond the GitHub handle. Going private later needs a new DEC (Pro, or DEC-038's measures). |
| DEC-040 | License | **No LICENSE file for now** in any repo: public repos stay "all rights reserved" (visible, not reusable). Revisit with a new DEC if reuse by others is ever wanted. |

## 2026-11-13 — Session H2 (core plan)

| ID | Topic | Decision |
|----|-------|----------|
| DEC-041 | Core contract source (OQ-011) | Until plan F publishes the first `contract-v1.*` release asset (ADR-003 §3), `cherrylove-core` pins API-001 from `cmlooz/cherryLove-docs` at a **commit SHA** with its sha256 in `contract.lock.json`, then switches to the release asset. Temporary bridge; ADR-003 §3 stands. |
| DEC-042 | Core SemVer (OQ-012) | `0.y.z` while building (each phase = minor). From `1.0.0` (IMPL-CORE-001 phase 9 with `contract-v1.0.0` pinned): core major = contract major; contract additive or core feature → minor; fix → patch. A change that would break only core's TS API inside contract v1 ships as a deprecation, not a major. Core exports `CONTRACT_VERSION`. Interprets "SemVer mirrors the contract" in ADR-003 §3. |
| DEC-043 | Core test pins (OQ-013) | `cherrylove-core` dev dependencies `@vitest/coverage-v8` **5.1.0** (coverage gate, ADR-014 §7) and `vite` **8.3.8** (non-optional peer of `vitest` 5.1.0). Dev only. ADR-016 §4 to be patched accordingly. |
| DEC-044 | Contract JSON asset (OQ-014) | The API publishes the contract release asset **also as JSON** (plan F step F0.12), so core reads constraints and enums with `JSON.parse` and no YAML dependency. |
| DEC-045 | Outbox on `cursor_expired` (OQ-015) | On 410 `cursor_expired` the client wipes local entities and the cursor but **keeps the outbox**, runs a full resync, then replays the outbox (ops are idempotent by `client_op_id`; the server answers `gone`/`rejected` where they no longer apply). Interprets "wipes its local store" in ADR-006 §4; serves REQ-F-SYNC-02. |
| DEC-046 | Field error codes (OQ-016) | The contract gets an additive `FieldErrorCode` enum for `Problem.errors[].code` (plan F step F0.8; contract change approved in that PR). Core validators emit only those codes and core CI checks `validation.<code>` in es and en, as ADR-010 §6 does for `ErrorCode`. |

## 2026-11-18 — Plan F, phase F0 (DEC-037 spike)

| ID | Topic | Decision |
|----|-------|----------|
| DEC-047 | Local S3 server (DEC-037 spike, IMPL-API-001 F0.1) | **Versity S3 Gateway v1.11.0** (`versity/versitygw`, POSIX backend) is the local S3-compatible server. Spike in cmlooz/cherrylove-api#1: Versity, RustFS 1.0.6 and SeaweedFS 4.54 passed all 8 ADR-007 §2/§7 cases; Garage v2.5.0 failed bucket CORS (preflight answers `*`). Chosen for being a single binary that maps buckets to plain folders, with no cluster bootstrap. Fills the ADR-016 §2 "object storage (local)" pin; production storage stays a later ADR (DEC-022). |
| DEC-048 | Drift check while phases are built (OQ-006) | The drift check compares every **implemented** operation exactly and fails on any operation not in the contract; operations not built yet are listed in `contract/pending-operations.txt`, a list that may only shrink and must be empty at the end of F9. Interprets ADR-003 §2 for phased delivery. |
| DEC-049 | Client-reported views (OQ-007) | The contract gets an **additive** endpoint for batched client-reported views (`entity_type`, `entity_id`, `viewed_at`; no content), queued offline like other ops; server-observed `GET`s are logged too. Feeds REQ-F-LOG-01 "view" events and REQ-F-ADM-06 "items visited". Contract change in plan F step F0.8. |
| DEC-050 | Media status through sync (OQ-008) | `media_asset` is added to `SyncEntityType` (additive inside v1, ADR-003 §4), so pull delivers a media asset's status and rejection code (ADR-007 §2, REQ-F-SYNC-10); `media_get_asset` stays for on-demand checks. Contract change in plan F step F0.8. |
| DEC-051 | Current session on password change (OQ-017) | The access token gets one more claim, `sid`: the `jti` of the first refresh token of its session (the refresh family), kept across rotations. `identity_change_password` revokes every refresh family of the user except `sid`'s, so the current device stays signed in (REQ-F-ACC-03, ADR-004 §3). No contract change. Amends ADR-004 §1 "minimal claims" to `sub`, `exp`, `iat`, `jti`, `sid`; still no couple or role claim (ADR-005). |

## 2026-12-22 — Plan F, phase F3 (cards)

| ID | Topic | Decision |
|----|-------|----------|
| DEC-052 | `publish_at` in the past (OQ-018) | Allowed on create and on edit: the same use case publishes the card at once through the publish code path. The change is recorded in the same transaction; the push is enqueued from F8 on. Covers "send now" and offline cards replayed late (REQ-F-CARD-06). |
| DEC-053 | Reading due cards across couples | Minimal exception to ADR-005 §3: one query in `cards/infrastructure` finds the due cards of every couple and returns **only** `(couple_id, card_id)`. It is allowlisted by exact file name in the architecture test for unscoped access. Each card is then published through the couple-scoped repository. |
| DEC-054 | Card view events | `cards_get_card` records one `card.viewed`; `cards_list_today` records one per card shown; `cards_list_mine` and `cards_get_pending_count` record none. Interprets DEC-049 for server-observed `GET`s. |
| DEC-055 | `version` when a card is published | Every transaction that changes the row adds 1 to `version`, publishing included. A card created with a past date is published at version 1; a card edited with a past date goes up by 1 once. |
| DEC-056 | Today screen with no published card | `cards_list_today` answers `{"mode": "random_past", "cards": []}` when the couple has no published card yet (REQ-F-CARD-02). No contract change. |
| DEC-057 | Repeated `DELETE` of an own deleted card | 204 with no effect: no change recorded, no `version` bump, no audit event. |
| DEC-058 | Order of cards | Today carousel: `published_at`, then `id`, oldest first. My cards: `publish_at`, then `id`, descending, scheduled and published cards together. |
| DEC-059 | Repeated `PUT` on an own published card | Same `body` and same `publish_at`: 200 with the current card and no effect, so a retry of "send now" is safe. Any difference: 409 `card_already_published`. Refines ADR-005 §4. |
| DEC-060 | Card text | Stored exactly as typed, never trimmed. Text made only of whitespace is a 400 `too_short` on `/body`. |
| DEC-061 | Authentication of partner endpoints outside `identity` | `DEFAULT_AUTHENTICATION_CLASSES` in `config/settings` is `identity`'s `PartnerJWTAuthentication`, so every view authenticates by default and no content module imports `identity` to authenticate. Public views opt out with `authentication_classes = ()`; partner views still declare `IsCouplePartner`. Applies to every content module. Interprets ADR-001 §3 and ADR-005. |
| DEC-062 | Catching exceptions in the application layer | Allowed in two cases only: to audit a rejected or failed attempt after the rollback, and to isolate one item of a batch job so the rest still runs. Everything else stays in adapters. Amends ADR-010 §3.4. |
| DEC-063 | Scheduled cards of an archived couple | The publish job publishes them like any other: publishing only changes the state of the card. The push notification for an archived couple is filtered in F8. Applies to REQ-F-CARD-06. |

## 2026-12-23 — Plan F, phase F4 (media, memories, songs and places)

| ID | Topic | Decision |
|----|-------|----------|
| DEC-064 | F4 delivery | F4 ships in two PRs: one PR for media and avatar (F4.1 to F4.8, F4.13 and the media half of the phase test), a later one for memories, songs and places (F4.9 to F4.12 and the rest). Exception to DEC-023 (1 PR/phase). |
| DEC-065 | Life of an upload reservation | A reservation expires after 1 h only if `complete` never arrived: the row is removed and the same `media_id` can start again. The hour counts from the **last** presigned POST issued, not the first; a POST lives 15 min, so a client that asks again at minute 59 can still finish. Repeating `create` before `complete` returns a new presigned POST on the same reservation. An ID already used, by the owner or by another couple, is 400 `invalid_media` on `/media_id`, with no hint of which case it is. Repeating `create` with another `kind`, `content_type` or `size_bytes` is 400 `invalid_media` on `/media_id`: one ID is one file. A `content_type` that does not fit the `kind` is 400 `invalid_choice` on `/content_type`. Repeating `complete` is 202 with no effect, on a `ready` file too; on a rejected file it is 409; on a file of the partner or on a deleted one it is 404. A sync change is recorded when the status becomes `ready`, `rejected` or `deleted`, never on `create`, so an expired reservation can lose its row without leaving a tombstone. Refines ADR-007 §4. |
| DEC-066 | One file, one entity | One file belongs to one entity: attaching it to a second one is 400 `invalid_media`. A file rejected after its memory was created leaves the memory in place; the author edits or deletes it. An avatar rejected after it was set stays on the profile, which keeps pointing to the rejected file: the app shows initials and the reason; the previous avatar was already deleted. `detach` lowers `used_bytes` for a `ready` file, releases the reservation of a `pending` one and only changes the status of a `rejected` one. |
| DEC-067 | Media status and URLs | Both partners see the status of the couple's files. URLs exist only for `ready` files, and `original` can always be requested. `media_get_asset` answers 200 with status `deleted` for a deleted file, because the contract lists that status. |
| DEC-068 | What the worker accepts | The avatar limit is 20 MB, the same as a photo. Closed list of rejection codes: `type_mismatch`, `undecodable`, `size_mismatch`, `object_missing`, `too_many_pixels` (Pillow's default limit). `ffprobe` or `ffmpeg` over the 60 s limit means the file is at fault: `rejected` with `undecodable`, no retry. Variants keep the proportions inside a box of 400, 1600, 800 or 256 px, never enlarged, never cropped; they keep the colour profile, not EXIF or XMP. A missing row in `backoffice_setting` means the DEC-020 default. Refines ADR-007 §3. |
| DEC-069 | Validation that cannot finish | If `complete` arrived but validation cannot finish because of a failure of ours, the clean-up enqueues a new validation once a day from 24 h after `completed_at`. On day 7 the file is deleted (status `deleted`) and the quota released. Refines ADR-007 §4. |
| DEC-070 | Audited media events | Audited: upload started, ready, rejected, deleted. |
| DEC-071 | Media clean-up across couples | Same kind of exception to ADR-005 §3 as DEC-053: one file, `media/infrastructure/due_media.py`, reads across couples and returns **only** `(couple_id, media_id)`. It is allowlisted by exact file name in the architecture test for unscoped access. Each asset is then handled through the couple-scoped repository. |
| DEC-072 | Order of memories, songs and places | Gallery: newest first, `(memory_date, id)` descending; the planned index serves it with a backward scan. Songs and places: newest first, by `id`. |
| DEC-073 | `SongInput.memory_ids` | It only adds links, never removes. To unlink, edit the memory. |
| DEC-074 | View events of memories, songs and places | The detail `GET` of a memory, song or place records one view. Lists and signed URLs record none; the client reports gallery views (DEC-049). |
| DEC-075 | Spotify `provider_ref` | Stored and returned as `track:<id>` or `playlist:<id>`; YouTube keeps the video ID. `spotify.link` short links are refused. Changes a description in `contract/`, not a shape. |
| DEC-076 | Content rules for memories, songs and places | DEC-055, DEC-057, DEC-059 and DEC-060 extend to memories, songs and places. A title or name made only of spaces is 400. `memory_date` accepts any date, future included. `PUT` replaces the whole record: an optional field left out becomes empty; `memory_ids` is the exception. `memory_count` counts the memories of both partners that are not deleted. Coordinates are rounded to 6 decimals, not refused. |
| DEC-077 | Deleting a song | It unlinks the song like deleting a place does, on the memories of both partners: each memory adds 1 to `version` and records a change. Exception to "only the author writes a record" (ADR-006). |
| DEC-078 | DATA-001 amendments | Amends DATA-001: (1) `media_asset` gets `created_at`, `updated_at`, `completed_at`, `ready_at`, `attached_at`; (2) `memories_song` gets `title`, required, not encrypted; (3) list indexes `(couple_id, id)` on rows not deleted, for songs and places; (4) the `(couple_id, author_id, updated_at)` index of memories is not created. |

## 2026-12-24 — Plan F, phase F4 (memories, songs and places)

| ID | Topic | Decision |
|----|-------|----------|
| DEC-079 | Repeated `PUT` of a memory, song or place | These entities have no published state, so the 409 of DEC-059 does not exist for them. A `PUT` equal to the stored record is 200 with the current record and no effect: no `version` bump, no change recorded, no audit event. A different `PUT` is a normal edit: 200, `version` + 1. Refines DEC-076. |
| DEC-080 | Rejected file in a memory or song | The author's own file that failed validation is 409 `media_rejected` with its `rejection_code`. The 409 is only for a file that is the actor's own, of the right kind and never attached; every other reason stays 400 `invalid_media`, so it never says anything about somebody else's file. The avatar stays 400 `invalid_media`. The same file with another `media_kind` is 400 `invalid_media`. A memory whose file was rejected later can be edited and keep that file. Refines DEC-066. |
| DEC-081 | Accepted forms of `provider_ref` | Spotify: a link of exactly `open.spotify.com` (a first segment `intl-xx` is accepted; query and fragment are dropped), a `spotify:` URI, `track:<id>` or `playlist:<id>`; only tracks and playlists; the ID is 22 letters or digits. A bare Spotify ID is refused, because it does not say its type. YouTube: a `watch`, `shorts`, `embed` or `live` link of `youtube.com`, `www.`, `m.` or `music.youtube.com`, a `youtu.be` link, or the bare ID; the ID is 11 letters, digits, `-` or `_` (Google does not document the length, so it is one constant). A link that is not `https`, or that is not understood, is 400 `unsupported_provider_url` on `/source/provider_ref`. Contract 1.0.0 → 1.0.1: only the description and the examples of `provider_ref`. Refines DEC-075. |
| DEC-082 | What a link changes | Linking or unlinking changes only the memory: `version` + 1 and one change. The song and the place record no change and keep their `version`; devices compute `memory_ids` and `memory_count` from their local memories. |
| DEC-083 | `memory_ids` in a song `PUT` | A memory already linked to that song, whoever wrote it, has no effect. Any other ID that is not a live memory of the author (the partner's, deleted or unknown) is 400 `invalid_reference` on `/memory_ids/<n>`. An own memory that had another song moves to this one. A repeated ID counts once. At most 100 IDs per request, else 400 `too_many_items` on `/memory_ids`; the server checks it, with no contract change, and a client can split the list because it only adds links. Answers give `memory_ids` in gallery order (DEC-072). Refines DEC-073. |
| DEC-084 | Audit of memories, songs and places | Logged with their value: IDs, links, `media_kind`, source type, `version`, system dates and `memory_date`. Logged only as "changed": title, name, coordinates, description, note, URLs and `provider_ref`. Deleting a place or a song also writes one audit event per unlinked memory. Rejected attempts audited: 403, 404, 409, 410, and 400 `invalid_reference` or `invalid_media`; format errors are not audited. Applies ADR-008 §2 and §3. |
| DEC-085 | Optional text and external URLs | An optional text sent as `""` is the same as not sent: stored as null. An external URL has at most 2048 characters, else 400 `too_long`; the server checks it, with no contract change. |
| DEC-086 | Index of `memories_place` | The index `(couple_id) WHERE deleted_at IS NULL` is not created: the list index `(couple_id, id)` on the same rows (DEC-078) already covers it. Amends DATA-001 §4. |
| DEC-087 | Lock order | Every use case that writes memories, songs or places takes its locks in one order: song → place → memories by ID → media assets → storage quota → sync state. One order makes a deadlock between them impossible. It applies to every module that writes these tables, sync push (F7) included. |

## 2026-12-31 — UX-001 (session B)

Camilo approved DEC-104…DEC-107 on 2026-12-29, DEC-108…DEC-115 on 2026-12-30 and DEC-116 on 2026-12-31.

| ID | Topic | Decision |
|----|-------|----------|
| DEC-104 | Album: how to stop it | A visible pause button stops the photos and the petals until the person resumes. A tap on the photo still pauses it for ~8 s (DEC-008). With reduced motion on, the album opens paused and without petals. Reason: WCAG 2.2.2 (REQ-N-UX-02). Refines REQ-F-MEM-02. |
| DEC-105 | End of a song | A file or direct link goes on to the next song by itself. If the next one is on Spotify or YouTube, its player is shown and waits for the person to press play (DEC-010). Refines REQ-F-SONG-01. |
| DEC-106 | "y" becomes "e" in the header | Only in Spanish: "e" when the second name starts with `i`, `hi` or `y` followed by a consonant, ignoring case and accents; "y" in any other case. The header has a second Spanish text, `"{a} e {b}"`. Foreign names not said as they are spelled may get the wrong one; this is accepted. Rule in UX-001-A §7. Refines ADR-012 §5. |
| DEC-107 | Interface choices of the screens | The 12 choices of UX-001-C §14 are approved: navigation, sync indicator, "on the way" counter, date and time zone of a card, order of the album, coordinate fields, when to ask for notifications, leaving a form with changes, and archiving a couple. |
| DEC-108 | A change the server refuses (OQ-036) | The device goes back to what the server has (ADR-006 §2), and what the person wrote is kept in "Cambios por enviar" with two actions: "Editar y enviar de nuevo" and "Descartar". It stays until the person chooses. No contract change. |
| DEC-109 | Log out with unsent changes (OQ-037) | Log out needs a connection and first sends what is waiting. If something cannot be sent, a dialog says how many changes would be lost, and staying is the main button. After it, no content stays on the device. If the session ends by itself, the changes stay and are sent when the same person logs in; if someone else logs in, they are deleted. |
| DEC-110 | Privacy policy and terms (OQ-042) | Links on "Crear tu cuenta" and "Mi cuenta", and one required box on "Crear tu cuenta". The date of acceptance is stored: an additive field in `OnboardingInput`. The legal text has its own review. Applies REQ-N-LEG-02. |
| DEC-111 | When a song stops (OQ-038) | The album never cuts a file or direct link: it plays to the end, and then the song of the photo on screen starts. While a Spotify or YouTube player is open, the album stays paused. Outside "Nuestras canciones", a file or direct link goes on in a small bar with pause and close; Spotify and YouTube stop, because their player must be visible (REQ-N-LEG-01). |
| DEC-112 | Video in the album (OQ-039) | A video shows its still image, like a photo, and plays only when pressed. While it plays the album waits, and it goes on ~8 s after the end. |
| DEC-113 | Interface choices of the flows | The 9 choices of UX-001-D §7 are approved: used invitation links, refused edits and deletes, files being checked, closing the session, another person logging in, yesterday's screen, and the small song bar. |
| DEC-114 | Read the partner's past cards (OQ-040) | "Mis cartas" has two tabs: "Mías" and "De {name}", the second with the partner's published cards only. The push of a card opens that card there. No contract change: the cards are already on the device through sync (ADR-006 §7). Adds REQ-F-CARD-09. |
| DEC-115 | Correct the start date (OQ-041) | An admin corrects the start date of the relationship, as with the birth date (DEC-025). The app shows no edit. Adds REQ-F-ADM-11. |
| DEC-116 | Copy choices | The 9 choices of UX-001-E §9 are approved: reason of a refused change, "Recuperar contraseña", field errors with no numbers, invitation and recovery emails, notice before saving a date, private notes, title of the pushes, and the word for a revoked invitation. |

## 2026-12-31 — IMPL-CORE-001, phase 1 (tooling and publishing)

Camilo decided these points on 2026-12-29, while the phase was planned, and approved this text on 2026-12-31.

| ID | Topic | Decision |
|----|-------|----------|
| DEC-096 | Core pins | Node.js **24.24.0** (was 24.22.3). `cherrylove-core` dev dependencies: `vitest` and `@vitest/coverage-v8` **5.1.2** (were 5.1.0), `fast-check` **4.10.3** (was 4.10.2) and, new, `@types/node` **24.19.5**, only for the types of scripts and tests; `src/` keeps `types: []`. `vite` stays at 8.3.8. Web keeps `vitest` 5.1.0 until plan G re-verifies it (REQ-N-QA-05). Amends ADR-016 §2 and §4 and DEC-043. |
| DEC-097 | Core license and package visibility | `cherrylove-core` is `UNLICENSED`, with no LICENSE file: anyone can read the code, and no permission to use it is granted. The package `@cmlooz/cherrylove-core` is **public** on GitHub Packages. GitHub does not let a public package become private again, so it stays public even if the repos go private later (DEC-039). Installing it still needs a token. Amends ADR-015 §4. |
| DEC-098 | Place of the core tests | The tests of `cherrylove-core` live in `tests/`, at the root of the repo, not beside the code. The types of Vitest load `@types/node`, so a test inside `src/` would open the fence that keeps Node types out of the shared code (REQ-N-ARC-07). Only for core: web keeps its tests beside each component (ADR-002 §3). Amends ADR-002 §2. |
