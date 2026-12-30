---
id: UX-001-D
status: approved
approved_by: Camilo
approved_at: 2026-12-30
---

# UX-001-D — Flows: invitation, card of the day, memory and offline sync

Implements: REQ-F-AUTH-01 to 07 and 10, REQ-F-CARD-01 to 08, REQ-F-MEM-08 to 10, REQ-F-PLACE-01, REQ-F-SONG-07,
REQ-F-NOTIF-01/05, REQ-F-SYNC-01 to 10, REQ-N-LEG-02, ADR-004 §4, ADR-006, ADR-007, ADR-010, candidates DEC-108
to DEC-112, DEC-114 and DEC-115.

## 1. Purpose and quick path

Four flows with what happens when something fails or there is no connection. Screens and states (`S-…`, `ST-…`) are the
ones of UX-001-C; this document does not define them again.

| Reader | Read | For |
|--------|------|-----|
| Approver | §7 | The choices nobody had fixed |
| Web and mobile | §2 to §6 | The order of the steps and every way out |
| Core | §6 | What the sync engine must allow |
| API | §2 | The acceptance date of the terms |

How to read the diagrams: a rounded box is a screen, a rhombus is a question, a dotted arrow happens without the person.

## 2. Invitation

```mermaid
flowchart TD
    A(["S-ADM-01: an admin writes two emails"]) --> B{"Is an email already in a couple?"}
    B -- "Yes" --> B1["Error on that field"]
    B1 --> A
    B -- "No" --> C["One invite email for each person"]
    C --> D(["S-AUTH-04: the person opens the link"])
    D --> E{"Is there a connection?"}
    E -- "No" --> E1["ST-OFF-BLOCK"]
    E1 -. "connection returns" .-> E
    E -- "Yes" --> F{"Can the invite be used?"}
    F -- "No" --> F1["The reason, with no form"]
    F1 -. "an admin sends it again" .-> C
    F -- "Yes" --> G{"Is the start date known?"}
    G -- "No: first to join" --> H1["Name, birth date, password, start date"]
    G -- "Yes: second to join" --> H2["Name, birth date, password"]
    H1 --> I["Ticks the box of the policy and the terms"]
    H2 --> I
    I --> J{"Server answer"}
    J -- "A field is not valid" --> J1["ST-FIELD, what was typed stays"]
    J1 --> I
    J -- "Too many tries, or a failure of ours" --> J2["ST-LIMIT or ST-ERR, what was typed stays"]
    J2 --> I
    J -- "The invite stopped working" --> F1
    J -- "Account created" --> K(["S-HOME-01, already logged in"])
    K --> L{"Has the partner joined?"}
    L -- "No" --> L1["ST-ALONE: one cherry, the app works"]
    L -- "Yes" --> L2["Both names, the counter and all the shared content"]
    L1 -. "the partner joins" .-> L2
```

| Case | Code | What the person sees | Way out |
|------|------|----------------------|---------|
| Over 72 h | `invite_expired` | The invitation expired | Ask whoever invited them for a new one |
| Cancelled by an admin | `invite_revoked` | The invitation was cancelled | Ask whoever invited them |
| Already used, or a wrong link | `not_found` | The link does not work or was already used. Both cases share one text | "Entrar", or ask whoever invited them |
| The seat already has an account | `couple_full` | This invitation already has an account | "Entrar" |
| The couple was archived | `couple_archived` | This space is closed | None |
| More than 10 tries in an hour from one network | `rate_limited` | ST-LIMIT | Wait |
| Box of the terms not ticked | — | ST-FIELD on the box; nothing is sent | Tick it |
| The connection drops while filling the form | — | ST-OFF-BLOCK on the button. What was typed stays on the screen, and is not stored because it holds a password | Wait for the connection |
| The account was created but the answer got lost | `not_found` on the second try | The text of the used link | "Entrar", with the password just chosen |
| Both partners fill the form at the same time | — | Both are asked for the start date | The first one to finish sets it; the server keeps that one |

The acceptance of the terms is stored with its date (candidate DEC-110). `OnboardingInput` does not have that field: it is an
additive contract change, for the API session. The link targets are OQ-043.

## 3. Card of the day

### 3.1 Writing and publishing

```mermaid
flowchart TD
    A(["S-CARD-03: writes a card"]) --> B{"Is the text valid?"}
    B -- "Only spaces, or over 2,000" --> B1["ST-FIELD"]
    B1 --> A
    B -- "Yes" --> C["Publicar ahora, or Programar with date and time"]
    C --> D["Saved on this device, ST-WAIT"]
    D --> E{"Is there a connection?"}
    E -- "No" --> E1["Waits in S-SYNC-01"]
    E1 -. "connection returns" .-> E
    E -- "Yes" --> F{"Server answer"}
    F -- "Refused" --> F1["ST-REJ, the text is kept: §6.2"]
    F -- "Accepted, date to come" --> G["S-CARD-02: Programada"]
    F -- "Accepted, date now or past" --> H["S-CARD-02: Publicada, read only"]
    G -- "The author edits or deletes it" --> A
    G -. "the partner sees one more card on the way" .-> P(["S-CARD-01 of the partner"])
    G -. "the date arrives" .-> H
    H -. "push, if it is on" .-> N["Notice with no text of the card"]
    N --> Q(["S-CARD-02 of the partner: that card, in the second tab"])
    H -. "all that day" .-> P
```

### 3.2 Reading

```mermaid
flowchart TD
    A(["Opens Cereza del día"]) --> S{"Is the session open?"}
    S -- "No" --> S1(["S-AUTH-01, then back here"])
    S1 --> B
    S -- "Yes" --> B{"Is there a connection?"}
    B -- "No" --> C{"Is today's screen on this device?"}
    C -- "No" --> C1["ST-OFF-NONE"]
    C1 -. "connection returns" .-> E
    C -- "Yes" --> E
    B -- "Yes" --> E{"Cards published today, in the time zone of the couple"}
    E -- "One" --> F1["The card"]
    E -- "Several" --> F2["Carousel, same order for both"]
    E -- "None, there are past ones" --> F3["One past card, the same for both, and the line that says so"]
    E -- "None ever" --> F4["ST-EMPTY and Escribir carta"]
```

| Case | What happens | Source |
|------|--------------|--------|
| "Publicar ahora" with no connection | It is published when it is sent, not when it was written. The form says it | DEC-052 |
| Scheduled for 8:00, sent at 10:00 | It is published at 10:00 | DEC-052 |
| The edit arrives after the card was published | `card_already_published`. The published text does not change; the edit is kept and can become a new card | REQ-F-CARD-07, DEC-108 |
| The delete arrives after the card was published | The same code. The card stays; there is only a notice to close | REQ-F-CARD-07 |
| The device has yesterday's screen and no connection | It is not shown as today's: ST-OFF-NONE | REQ-F-CARD-04 |
| Pushes are off, or the permission was denied | The card is on the screen all the same | REQ-F-NOTIF-04 |
| The partner has not joined | The card is published. The partner reads it when they join, in "Mis cartas", tab "De {name}" | REQ-F-AUTH-06, DEC-114 |
| The push is opened, that day or later | It always opens that card in "Mis cartas", tab "De {name}", so it never leads to another one | REQ-F-NOTIF-01, DEC-114 |
| The push is opened with no connection and the card is not on this device yet | ST-OFF-NONE in the place of the card | REQ-F-SYNC-01 |

## 4. Memory with photo or video, song and place

```mermaid
flowchart TD
    A(["S-MEM-04: new memory"]) --> B{"Where is the photo or video?"}
    B -- "On this device" --> C{"Are its type and size accepted?"}
    C -- "No" --> C1["ST-FIELD with the limit"]
    C1 --> B
    B -- "On a link" --> D{"Is it https?"}
    D -- "No" --> D1["ST-FIELD"]
    D1 --> B
    C -- "Yes" --> E["Date, required. Story, optional"]
    D -- "Yes" --> E
    E --> F["Song, optional: one of the list"]
    F --> G{"Place, optional"}
    G -- "None, or one of the list" --> H["Saved on this device, ST-WAIT"]
    G -- "New" --> G1(["S-MEM-05: name and pin"])
    G1 --> H
    H --> I{"Is there a connection?"}
    I -- "No" --> I1["Waits in S-SYNC-01"]
    I1 -. "connection returns" .-> I
    I -- "Yes" --> J["1. The new place is sent"]
    J --> K{"2. Is there a file, and room for it?"}
    K -- "There is no room, or it is too big" --> R["ST-REJ, everything is kept: §6.2"]
    K -- "Yes" --> M["The file uploads, with its progress"]
    M -. "the connection drops" .-> M1["Waits and starts again alone"]
    M1 -.-> M
    M --> N["3. The memory is sent"]
    K -- "It is a link" --> N
    N --> O{"Server answer"}
    O -- "Refused" --> R
    O -- "Accepted" --> P["Both see the memory. The partner reads that the photo is being processed"]
    P -. "the server checks the file" .-> Q{"Is the file right?"}
    Q -- "Yes" --> T["Both see the photo and it enters the album"]
    Q -- "No" --> U["The memory stays. The author sees the reason and can change the file"]
```

A memory with a link and no file skips step 2 and the check of the file.

| Case | Code | What happens |
|------|------|--------------|
| File over the limit | Checked on the device; `file_too_large` if the limit changed | Before saving, ST-FIELD. After, ST-REJ |
| No room for the couple | `quota_exceeded` | Only the server knows it, so it is an ST-REJ, or an error in the form if there is a connection. Way out: a smaller file or a link |
| The content is not what the file says, or it cannot be opened | `media_rejected` with its rejection code | The memory stays with its story, song and place. The author sees the reason and "Cambiar archivo"; the partner, "La foto no está disponible." |
| A link that stops loading | — | "Esta foto no cargó." in its place. The memory stays |
| No connection when choosing a place | — | The list works. The pin of a new place is set by coordinates |
| The song is not in the list | — | The memory is saved without it. "Agregar canción" can relate it later (REQ-F-SONG-07) |
| The song or the place was deleted before the memory was sent | `validation_failed`, `invalid_reference` | ST-REJ on that field. The form opens with that part empty |
| The new place is refused | By its code | The memory is refused with it. Both are fixed from S-SYNC-01, the place first |
| The person leaves the form without saving | — | "¿Salir sin guardar?" (UX-001-C §14, 11) |

## 5. What the partner sees meanwhile

| Moment | Author | Partner |
|--------|--------|---------|
| Saved with no connection | The item in its place, "Por enviar" | Nothing |
| File uploading | The same, with the progress | Nothing |
| Sent, file being checked | The photo, from this device | The memory with "La foto se está procesando." It is not in the album yet |
| File ready | The photo | The photo, and it enters the album |
| File refused | The reason and "Cambiar archivo" | "La foto no está disponible." |

## 6. Offline sync

### 6.1 The cycle

```mermaid
flowchart TD
    A(["Writes, edits, deletes or stars something"]) --> B["Saved on this device and seen at once, ST-WAIT"]
    B --> C{"Is there a connection?"}
    C -- "No" --> C1["Indicator: Sin conexión. S-SYNC-01 lists it"]
    C1 -. "connection returns, or the app opens" .-> D
    C -- "Yes" --> D["The changes are sent, in the order they were made"]
    D --> E{"Answer for each change"}
    E -- "Failure of the network or ours" --> E1["It stays as waiting"]
    E1 -. "retried alone, up to 5 min apart" .-> D
    E -- "The session ended" --> E2(["S-AUTH-01: §6.3"])
    E -- "Refused, or the item was deleted" --> E3["ST-REJ: §6.2"]
    E -- "Accepted" --> F["The label goes away"]
    F --> G["What is new is downloaded"]
    E3 --> G
    G --> H{"Is anything waiting or refused?"}
    H -- "No" --> H1["Indicator: Todo guardado"]
    H -- "Yes" --> H2["Indicator: how many"]
```

| Case | What happens | Source |
|------|--------------|--------|
| The same change is sent twice | Nothing visible: the server knows it | REQ-F-SYNC-04 |
| The change replaced a newer one of the same person | It is accepted, with the `overwrote_newer` note of UX-001-C §4 | ADR-006 §3 |
| Two changes on one item and the first is refused | The second is refused too. S-SYNC-01 shows one entry, with the latest text | ADR-006 §2 |
| More than 90 days without connecting | Everything is downloaded again. What was waiting and what was refused is kept, and then sent | ADR-006 §5, OQ-H2-5 |
| An item the partner deleted or made private | It leaves the lists with no notice | REQ-F-FAV-04, DEC-014 |
| The browser or the phone is out of space | What cannot be stored is not saved: the form stays open and says so | REQ-F-SYNC-02 |

### 6.2 A change that was not saved (candidate DEC-108)

```mermaid
flowchart TD
    A["ST-REJ on the item and in S-SYNC-01, with the reason"] --> B{"What was refused?"}
    B -- "A new item, or an edit that can be fixed" --> C["Editar y enviar de nuevo"]
    B -- "An edit of an item that takes no more changes" --> D["Crear con este texto"]
    B -- "A delete" --> E["Quitar aviso"]
    C --> F(["Its form, with everything that was written"])
    D --> F
    F --> G["Saved on this device, ST-WAIT"]
    A -- "Descartar" --> H{"Are you sure? What you wrote will be lost"}
    H -- "Conservar" --> A
    H -- "Descartar" --> I["The entry goes away"]
```

- The item shows what the server has; what the person wrote is only in S-SYNC-01. It stays there until they choose.
- An item takes no more changes when the code is `card_already_published`, `entity_deleted`, `not_found` or `not_author`, or
  the answer is `gone`. Sending the same edit again would fail again, so the text opens as a new item.
- For core (steps 6.5 and 7.5): the refused record and its problem are kept beside the server version, and survive a full
  download. The contract does not change.

### 6.3 Closing the session (candidate DEC-109)

```mermaid
flowchart TD
    A(["S-ACC-01: Cerrar sesión"]) --> B{"Is there a connection?"}
    B -- "No" --> B1["ST-OFF-BLOCK"]
    B -- "Yes" --> C{"Is anything waiting or refused?"}
    C -- "Yes" --> D["What waits is sent now, with the progress and Cancelar"]
    D --> E{"Was everything saved?"}
    E -- "No" --> F["Dialog: how many changes would be lost"]
    F -- "Quedarme" --> G(["S-SYNC-01"])
    F -- "Cerrar y perderlos" --> H
    E -- "Yes" --> H["The session closes and no content stays on this device"]
    C -- "No" --> H
    H --> I(["S-AUTH-01"])
    J["The session ends by itself"] --> K(["S-AUTH-01: Tu sesión terminó. The changes stay"])
    K --> L{"Who logs in?"}
    L -- "The same person" --> M["The changes are sent"]
    L -- "Someone else" --> N["The content and the changes of the other person are deleted, with no notice"]
```

- "Quedarme" is the main button.
- The count includes the refused changes that were kept (§6.2): they would be lost too.
- A session ends by itself when it expires, or when the password is changed from another device or recovered by email.
- With someone else there is no notice because it would tell them that another person used the device and had things to send.
- If the server fails when closing, it is an ST-ERR and the session stays open with its content.

## 7. Choices approved with this document

No requirement fixes them. They are listed so the approval is conscious (candidate DEC-113).

| # | Choice | Where |
|---|--------|-------|
| 1 | A used link, or one whose seat has an account, also offers "Entrar" | §2 |
| 2 | An edit that the item cannot take any more opens as a new item, with the same text | §6.2 |
| 3 | A refused delete only has a notice to close | §6.2 |
| 4 | "Descartar" asks first | §6.2 |
| 5 | While the server checks a file, the partner reads "La foto se está procesando." | §4, §5 |
| 6 | The dialog on closing the session also counts the refused changes; the sending can be cancelled | §6.3 |
| 7 | If someone else logs in, what the other person left is deleted with no notice | §6.3 |
| 8 | Yesterday's screen is never shown as today's | §3.2 |
| 9 | A song that goes on outside "Nuestras canciones" shows a small bar: over the bottom bar, or at the end of the side bar | UX-001-C §8 |

## 8. Open questions

| ID | Question | Recommendation | Flow |
|----|----------|----------------|------|
| OQ-043 | The box and the links of candidate DEC-110 need a target, and nothing says where the policy and the terms live or who writes them | Two public pages of the web app, in es and en, that can be read with no session; mobile opens them in the browser. Camilo provides the text, reviewed apart, before the first real couple is invited | §2 |

OQ-044 and OQ-045 stay free for UX-001-E.

## 9. Next step

UX-001-E: the copy of every screen, state, error, email and push.
