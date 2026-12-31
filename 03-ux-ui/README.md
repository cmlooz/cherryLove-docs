---
id: UX-001
status: in_review
approved_by: null
approved_at: null
---

# UX-001 — UX/UI of CherryLove

Owned by session B. It says how CherryLove looks, what every screen holds and every text people read.
Each part is approved on its own. UX-001 is approved when the last part is.

## 1. Index

| Part | Title | File | Status | Approved |
|------|-------|------|--------|----------|
| UX-001-A | Identity: concept, voice and visible names | [ux-001-a-identity.md](ux-001-a-identity.md) | **approved** | Camilo, 2026-12-29 |
| UX-001-B | Tokens: colour, type, space, motion and logo | [ux-001-b-tokens.md](ux-001-b-tokens.md), [brand/](brand/) | **approved** | Camilo, 2026-12-29 |
| UX-001-C | Screens: navigation, states and REQ matrix | [ux-001-c-screens.md](ux-001-c-screens.md) | **approved** | Camilo, 2026-12-29; amended 2026-12-30 |
| UX-001-D | Flows: invitation, card of the day, memory and offline sync | [ux-001-d-flows.md](ux-001-d-flows.md) | **approved** | Camilo, 2026-12-30 |
| UX-001-E | Copy: screens, states, errors, emails and pushes, in es and en | [ux-001-e-copy.md](ux-001-e-copy.md) | **approved** | Camilo, 2026-12-31 |
| — | Wireframes and mockups, mobile and desktop | not started | pending | |

## 2. Quick path

| Reader | Read |
|--------|------|
| Core, phase 9 | A §3 and §5 to §7, B §2 to §7, E §2 to §5 |
| Core, sync engine | C §4 and §12, D §6 |
| API | D §2, E §6 to §8 |
| Web and mobile | A §2, B, C, D, E §3 |
| Tests | C §16 (REQ → screen matrix) |

When two parts show a different text, UX-001-E is the one to use.

## 3. Text ready to log

This session writes only in this folder. The rows below are ready to copy to the document named in each title.
Until they are there, the parts call them "candidate".

### 3.1 For `00-governance/decision-log.md`

Camilo gave each answer on the date of its table.

**2026-12-29**

| ID | Topic | Decision |
|----|-------|----------|
| DEC-104 | Album: how to stop it | A visible pause button stops the photos and the petals until the person resumes. A tap on the photo still pauses it for ~8 s (DEC-008). With reduced motion on, the album opens paused and without petals. Reason: WCAG 2.2.2 (REQ-N-UX-02). Refines REQ-F-MEM-02. |
| DEC-105 | End of a song | A file or direct link goes on to the next song by itself. If the next one is on Spotify or YouTube, its player is shown and waits for the person to press play (DEC-010). Refines REQ-F-SONG-01. |
| DEC-106 | "y" becomes "e" in the header | Only in Spanish: "e" when the second name starts with `i`, `hi` or `y` followed by a consonant, ignoring case and accents; "y" in any other case. The header has a second Spanish text, `"{a} e {b}"`. Foreign names not said as they are spelled may get the wrong one; this is accepted. Rule in UX-001-A §7. Refines ADR-012 §5. |
| DEC-107 | Interface choices of the screens | The 12 choices of UX-001-C §14 are approved: navigation, sync indicator, "on the way" counter, date and time zone of a card, order of the album, coordinate fields, when to ask for notifications, leaving a form with changes, and archiving a couple. |

**2026-12-30**

| ID | Topic | Decision |
|----|-------|----------|
| DEC-108 | A change the server refuses (OQ-036) | The device goes back to what the server has (ADR-006 §2), and what the person wrote is kept in "Cambios por enviar" with two actions: "Editar y enviar de nuevo" and "Descartar". It stays until the person chooses. No contract change. |
| DEC-109 | Log out with unsent changes (OQ-037) | Log out needs a connection and first sends what is waiting. If something cannot be sent, a dialog says how many changes would be lost, and staying is the main button. After it, no content stays on the device. If the session ends by itself, the changes stay and are sent when the same person logs in; if someone else logs in, they are deleted. |
| DEC-110 | Privacy policy and terms (OQ-042) | Links on "Crear tu cuenta" and "Mi cuenta", and one required box on "Crear tu cuenta". The date of acceptance is stored: an additive field in `OnboardingInput`. The legal text has its own review. Applies REQ-N-LEG-02. |
| DEC-111 | When a song stops (OQ-038) | The album never cuts a file or direct link: it plays to the end, and then the song of the photo on screen starts. While a Spotify or YouTube player is open, the album stays paused. Outside "Nuestras canciones", a file or direct link goes on in a small bar with pause and close; Spotify and YouTube stop, because their player must be visible (REQ-N-LEG-01). |
| DEC-112 | Video in the album (OQ-039) | A video shows its still image, like a photo, and plays only when pressed. While it plays the album waits, and it goes on ~8 s after the end. |
| DEC-113 | Interface choices of the flows | The 9 choices of UX-001-D §7 are approved: used invitation links, refused edits and deletes, files being checked, closing the session, another person logging in, yesterday's screen, and the small song bar. |
| DEC-114 | Read the partner's past cards (OQ-040) | "Mis cartas" has two tabs: "Mías" and "De {name}", the second with the partner's published cards only. The push of a card opens that card there. No contract change: the cards are already on the device through sync (ADR-006 §7). Adds REQ-F-CARD-09. |
| DEC-115 | Correct the start date (OQ-041) | An admin corrects the start date of the relationship, as with the birth date (DEC-025). The app shows no edit. Adds REQ-F-ADM-11. |

**2026-12-31**

| ID | Topic | Decision |
|----|-------|----------|
| DEC-116 | Copy choices | The 9 choices of UX-001-E §9 are approved: reason of a refused change, "Recuperar contraseña", field errors with no numbers, invitation and recovery emails, notice before saving a date, private notes, title of the pushes, and the word for a revoked invitation. |

### 3.2 For `02-requirements/functional.md`

New requirements. No existing ID changes.

| ID | Statement | Source |
|----|-----------|--------|
| REQ-F-CARD-09 | **My cards screen:** each partner can also read the other's **published** cards, newest first. The push of a new card (REQ-F-NOTIF-01) opens that card there. | DEC-114 |
| REQ-F-ADM-11 | Admin can correct the start date of the relationship. | DEC-115 |

Screens, for the matrix of UX-001-C §16: REQ-F-CARD-09 is S-CARD-02. REQ-F-ADM-11 has no custom view: it is the standard
Django Admin page of the couple.

### 3.3 For `02-requirements/open-questions.md`

OQ-036 to OQ-042 are answered by the decisions of §3.1. Their questions are in UX-001-C §15. One is still open:

| ID | Question | Recommendation |
|----|----------|----------------|
| OQ-043 | The box and the links of DEC-110 need a target, and nothing says where the policy and the terms live or who writes them. | Two public pages of the web app, in es and en, that can be read with no session; mobile opens them in the browser. Camilo provides the text, reviewed apart, before the first real couple is invited. |

DEC-117 to DEC-119, OQ-044 and OQ-045 were reserved for this session and stay free.

## 4. Next step

Wireframes, then mockups, of every screen of UX-001-C, mobile and desktop. Admin views have wireframes only.
