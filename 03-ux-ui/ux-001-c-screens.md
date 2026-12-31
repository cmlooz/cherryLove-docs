---
id: UX-001-C
status: approved
approved_by: Camilo
approved_at: 2026-12-29
---

# UX-001-C — Screens: navigation, states and REQ matrix

Implements: REQ-F-AUTH, HOME, CARD, MEM, SONG, PLACE, NOTE, FAV, ACC, NOTIF and SYNC, REQ-F-ADM-02/03/06/07,
REQ-N-UX-02/03/04, ADR-006 §6 and §7, ADR-010 §5.

## 1. Purpose and quick path

This document lists every screen of CherryLove, what each one holds and how it behaves when something is missing.
28 screens in the couple app and 4 custom views in the admin.

Amended on 2026-12-30 with Camilo's answers to OQ-036 to OQ-042 (§15). Camilo approved the amendment that day.

| Reader | Read | For |
|--------|------|-----|
| Approver | §2, §14, §15 | The navigation, the choices nobody had fixed and the open questions |
| Web and mobile | §2 to §4, then the module | What to build |
| Core | §4, §12 | The states the sync engine must expose |
| Tests | §16 | Which screen covers each requirement |

Rules of this inventory:

- Every screen cites its REQ. Behaviour that no REQ, DEC or ADR states is **not drawn**: it is an open question (§15).
- Choices about the interface only (where a button lives, what a tap opens) are listed in §14 and approved with this document.
- The copy here is a sample for the states. UX-001-E holds the final text.

## 2. Navigation

### 2.1 Destinations

| Order | es | en | Screen |
|-------|----|----|--------|
| 1 | Inicio | Home | S-HOME-01 |
| 2 | Cereza del día | Cherry of the day | S-CARD-01 |
| 3 | Álbum | Album | S-MEM-01 |
| 4 | Nuestras canciones | Our songs | S-SONG-01 |
| 5 | Nuestros lugares | Our places | S-PLACE-01 |
| 6 | Diario | Diary | S-NOTE-01 |
| 7 | Favoritos | Favorites | S-FAV-01 |
| 8 | Mi cuenta | My account | S-ACC-01 |

"Inicio / Home" and "Más / More" are new visible names. They join the glossary of UX-001-A §6 with this approval.

### 2.2 By width (tokens of UX-001-B §6)

| Width | Navigation |
|-------|------------|
| Compact and medium (0 to 1023) | Bottom bar with four entries: Inicio, Cereza del día, Álbum, Más. "Más" opens S-NAV-01 with the other five |
| Expanded (from 1024) | Side bar, always visible, with the logo, the eight destinations and the sync indicator. There is no "Más" |

Why four and not five: in `type.caption`, "Cereza del día" is 81 px wide and "Cherry of the day" 96 px. A 390 px screen
leaves 78 px per entry with five and 97 px with four. On narrower screens the label takes two lines. The other modules
are one tap away in "Más" and also on the home (REQ-F-HOME-04).

### 2.3 Rules

- After login or onboarding the app opens S-HOME-01.
- The entry of the current module is marked with colour, weight and `aria-current`, not with colour alone.
- Forms and readers show a back button and hide the bottom bar. Back returns to the screen the person came from.
- A push about a card opens that card in S-CARD-02, tab "De {name}" (REQ-F-NOTIF-01, candidate DEC-114). The anniversary and birthday pushes open S-HOME-01.
- If the person is not logged in, any link goes to S-AUTH-01 and then on to its target.

### 2.4 S-NAV-01 More menu (compact and medium only)

Covers REQ-F-HOME-04. A bottom sheet with Nuestras canciones, Nuestros lugares, Diario, Favoritos and Mi cuenta. It closes
with its button, a tap outside, Escape or the system back.

| State | S-NAV-01 |
|-------|----------|
| Empty | — the entries are fixed |
| Loading | — nothing to load |
| Error | — makes no request |
| Offline | Works the same |
| Waiting to send | — the sync indicator of the top bar shows it |
| Rejected | — the sync indicator of the top bar shows it |
| No permission | — both partners see the same entries |
| One partner alone | Works the same |

## 3. Screen template

| Part | Compact and medium | Expanded |
|------|--------------------|----------|
| Top bar | Screen name (`type.title`), sync indicator, one main action | Screen name and main action; the sync indicator is in the side bar |
| Notice area | Under the top bar: offline, partner alone, rejected change | Same |
| Content | One column | Up to two columns, `size.contentMax` |
| Main action of a form | Button fixed at the bottom, above the keyboard | Button at the end of the form |
| Navigation | Bottom bar | Side bar |

Rules for every screen:

| # | Rule | Source |
|---|------|--------|
| a | Edit and delete appear only on what the person created. On the partner's items they do not exist, not even disabled | Permission matrix of `roles-actuators.md` |
| b | Every item shows who created it: partner mark plus name or photo | UX-001-A §2, WCAG 1.4.1 |
| c | Delete asks for confirmation in a dialog that says the effect | UX-001-A §4 |
| d | Everything works with the keyboard; a gesture always has a button that does the same | WCAG 2.1.1, 2.5.1, 2.5.7 |
| e | The alternative text of a photo is its story; with no story, "Foto del {date}, de {name}" | WCAG 1.1.1 |
| f | A state change is announced to screen readers without moving the focus | WCAG 4.1.3 |
| g | Lists load by pages while the person scrolls, with a "Ver más" button as the keyboard way | REQ-N-PERF-02 |

### 3.1 Sync indicator (REQ-F-SYNC-08, ADR-006 §6)

Always an icon and, on expanded, a text. A tap opens S-SYNC-01.

| State | es | en | Colour |
|-------|----|----|--------|
| `offline` | Sin conexión | Offline | `color.waiting` |
| `pending` | {n} cambios por enviar | {n} changes waiting to send | `color.waiting` |
| `synced` | Todo guardado | All saved | `color.textMuted` |
| Any rejected change | {n} cambios no se guardaron | {n} changes weren't saved | `color.error` |

If several apply, the order is: rejected, offline, pending, synced.

## 4. Shared states

Each screen uses these patterns. The module tables only say what is different.

| Pattern | When | What is seen | es | en |
|---------|------|--------------|----|----|
| ST-EMPTY | The list has nothing yet | One sentence and the action that fills it | Each screen has its own | Each screen has its own |
| ST-LOAD | First load with nothing on the device | Grey blocks with the shape of the content, still, no spinner. If data is on the device, it is shown at once and there is no loading state | Cargando | Loading |
| ST-ERR | Unexpected failure (5xx, unknown code) | Notice with icon, text, "Intentar de nuevo" and the `request_id` (ADR-010 §5). What was already on screen stays | Algo falló de nuestro lado. Inténtalo de nuevo. Si sigue igual, comparte este código: {request_id}. | Something went wrong on our side. Try again. If it keeps happening, share this code: {request_id}. |
| ST-FIELD | A field is not valid | Text under the field with an icon; the focus goes to the first one. What was typed stays | By `validation.<code>` | By `validation.<code>` |
| ST-LIMIT | 429 `rate_limited` | Notice with the wait; the button comes back when it ends | Demasiados intentos. Prueba de nuevo en {minutes} min. | Too many attempts. Try again in {minutes} min. |
| ST-OFF-READ | Offline, the content is on the device | Works the same (REQ-F-SYNC-01); the indicator says "Sin conexión" | — | — |
| ST-OFF-NONE | Offline, the content was never downloaded | Notice in the place of the content | Esto no está en este dispositivo. Se verá cuando haya conexión. | This isn't on this device yet. You'll see it when you're online. |
| ST-OFF-BLOCK | Offline, on something that only works online (ADR-006 §7) | The screen can be read; the button is disabled and the notice says why | Para esto necesitas conexión. | You need to be online for this. |
| ST-WAIT | Own change not sent yet (REQ-F-SYNC-02) | The item appears in its place with the label "Por enviar" | Guardada en este dispositivo. Se enviará cuando haya conexión. | Saved on this device. It will send when you're online. |
| ST-REJ | The server refused the change (REQ-F-SYNC-10) | The item goes back to what the server has, with a notice and the reason by code; it is also in S-SYNC-01. What the person wrote is kept in S-SYNC-01 (candidate DEC-108) | No se guardó el cambio: {reason} | The change wasn't saved: {reason} |
| ST-GONE | 404: deleted, hidden or never existed | One text for the three cases, so nothing is revealed (ADR-005 §4), and a button to the module | Esto ya no está disponible. | This isn't available anymore. |
| ST-LOGIN | 401 that the refresh cannot fix | S-AUTH-01 with a line above the form | Tu sesión terminó. Entra de nuevo. | Your session ended. Log in again. |
| ST-ALONE | Only one partner has joined (DEC-018, REQ-F-AUTH-06) | One cherry and the stem that waits; "tu pareja" where the name would go | Tu espacio ya está listo. Falta que entre tu pareja. | Your space is ready. Your partner hasn't joined yet. |

How the seven states of the acceptance criteria map: empty = ST-EMPTY · loading = ST-LOAD · error = ST-ERR, ST-FIELD,
ST-LIMIT · offline = ST-OFF-* · waiting to send = ST-WAIT · rejected = ST-REJ · no permission = ST-GONE, ST-LOGIN.

A 403 `not_author` cannot be reached from the screens (rule 3.a). If it arrives through sync, it is an ST-REJ.
A write that replaced a newer one from another device (`overwrote_newer`, ADR-006 §3) shows a note on the item: "Este cambio
reemplazó uno más reciente que hiciste en otro dispositivo." / "This change replaced a newer one you made on another device."

## 5. AUTH — Access

| ID | Screen | REQ | What it has | Goes to |
|----|--------|-----|-------------|---------|
| S-AUTH-01 | Entrar / Log in | REQ-F-AUTH-07, REQ-F-AUTH-09 | Logo, email, password with a show button, "Entrar", "¿Olvidaste tu contraseña?" | S-HOME-01, S-AUTH-02 |
| S-AUTH-02 | Recuperar contraseña / Recover password | REQ-F-AUTH-08 | Email and "Enviar enlace". The answer is the same whether the account exists or not | S-AUTH-01 |
| S-AUTH-03 | Contraseña nueva / New password | REQ-F-AUTH-08 | Opened from the email. New password (10 characters or more) with a show button. When saved, every session ends and the person logs in | S-AUTH-01 |
| S-AUTH-04 | Crear tu cuenta / Set up your account | REQ-F-AUTH-02 to 06, REQ-F-AUTH-10 | Opened from the invitation. Email (read only), name, birth date, password and, only if the partner did not give it, the start date of the relationship. A required box to accept the privacy policy and the terms, with a link to each | S-HOME-01, already logged in |

Layout: one narrow column at every width, with no navigation. The language is the one of the device (ADR-012 §3).
Privacy policy and terms (REQ-N-LEG-02): linked from S-AUTH-04 and S-ACC-01 and accepted with a required box on S-AUTH-04;
the date is stored (candidate DEC-110). Where the two texts live is OQ-043 (UX-001-D).

| State | S-AUTH-01 | S-AUTH-02 | S-AUTH-03 | S-AUTH-04 |
|-------|-----------|-----------|-----------|-----------|
| Empty | — a blank form is its normal state | — a blank form is its normal state | — a blank form is its normal state | — a blank form is its normal state |
| Loading | Button busy, fields locked | Button busy | Button busy | ST-LOAD while the invitation is checked, then button busy |
| Error | ST-FIELD, ST-LIMIT, ST-ERR. Wrong data: "El correo y la contraseña no coinciden." Archived couple (`couple_archived`): "Este espacio está cerrado." / "This space is closed." | ST-FIELD, ST-LIMIT, ST-ERR | ST-FIELD, ST-LIMIT, ST-ERR. Used or old link: says so and offers S-AUTH-02 | ST-FIELD, ST-LIMIT, ST-ERR. Expired, revoked, already used or not valid link, and email that already belongs to a couple: each has its text, with no form, and says to ask whoever invited them |
| Offline | ST-OFF-BLOCK | ST-OFF-BLOCK | ST-OFF-BLOCK | ST-OFF-BLOCK |
| Waiting to send | — online only (ADR-006 §7) | — online only (ADR-006 §7) | — online only (ADR-006 §7) | — online only (ADR-006 §7) |
| Rejected | — nothing is queued | — nothing is queued | — nothing is queued | — nothing is queued |
| No permission | ST-LOGIN is shown here | — public screen | — covered by "old link" | — covered by "not valid link" |
| One partner alone | — the same | — the same | — the same | First partner: asks the start date. Second: does not (REQ-F-AUTH-04) |

## 6. HOME and CARD

| ID | Screen | REQ | What it has | Goes to |
|----|--------|-----|-------------|---------|
| S-HOME-01 | Inicio / Home | REQ-F-HOME-01 to 04, REQ-F-AUTH-06 | Header with the two marks, "{a} y {b}" and the days counter. Entry points to every module. Timeline of what both starred: type, photo or first line, who starred it (mark and name) and when, newest star first | Each module; S-MEM-02, S-SONG-01, S-PLACE-02, S-NOTE-02 |
| S-CARD-01 | Cereza del día / Cherry of the day | REQ-F-CARD-01 to 04, REQ-F-CARD-06 | The card: text, author, date written. If there are several, a carousel with "1 de 3", previous, next and swipe; it never moves by itself. Under it, "{name} tiene {n} cartas en camino" when n is 1 or more. "Mis cartas" and "Escribir carta" | S-CARD-02, S-CARD-03 |
| S-CARD-02 | Mis cartas / My cards | REQ-F-CARD-03, REQ-F-CARD-05 to 08 | Two tabs, by publish date, newest first (DEC-058). "Mías / Mine", the first one: own cards, with first lines, date and label "Programada" or "Publicada". "De {name} / From {name}": only the published cards of the partner, to read (candidate DEC-114). A tap opens the full card in a sheet (a side panel on expanded), with edit and delete only on an own card while it is scheduled | S-CARD-03 |
| S-CARD-03 | Escribir carta, Editar carta / Write card, Edit card | REQ-F-CARD-05 to 08 | Text (1 to 2,000, with a counter). When: "Publicar ahora" or "Programar" with date and time in the time zone of the couple. Fixed help: "Una carta publicada ya no se puede cambiar." | S-CARD-02 |

Layout on expanded: S-HOME-01 puts the header and entry points on the left and the timeline on the right. S-CARD-01 keeps one
reading column. A card has no title and no star (REQ-F-CARD-03, REQ-F-FAV-01).
When no card is published today, the line above the card says "Hoy no hay carta nueva. Esta es del {date}."; the date is the
day it was written, the only one a card shows (REQ-F-CARD-03).
The partner's cards that were published on earlier days are in S-CARD-02, tab "De {name}" (candidate DEC-114).

| State | S-HOME-01 | S-CARD-01 | S-CARD-02 | S-CARD-03 |
|-------|-----------|-----------|-----------|-----------|
| Empty | Timeline: "Lo que marquen con estrella aparece aquí." / "What you both star shows up here." | No card ever (DEC-056): "Todavía no hay cartas publicadas. La primera puede ser tuya." and "Escribir carta" | "Aún no has escrito cartas." / "You haven't written any cards yet." and "Escribir carta". Second tab: "Las cartas publicadas de {name} aparecen aquí." / "{name}'s published cards show up here." | — a blank form is its normal state |
| Loading | ST-LOAD | ST-LOAD | ST-LOAD | — a new card needs no data; an edit reads the device |
| Error | ST-ERR | ST-ERR | ST-ERR | ST-FIELD: empty or only spaces (DEC-060), too long |
| Offline | ST-OFF-READ | ST-OFF-READ if today's card was already downloaded. If not, ST-OFF-NONE: the draw is made by the server (REQ-F-CARD-02) | ST-OFF-READ | Works (REQ-F-CARD-08), ends in ST-WAIT. "Publicar ahora" publishes when it is sent (DEC-052) |
| Waiting to send | An own star already shows | — it only shows published cards | ST-WAIT on the card | Saves and returns to S-CARD-02 |
| Rejected | — the star goes back to how it was | — nothing is written here | ST-REJ. Most common: the card was published before the edit arrived (`card_already_published`) | — the result is shown in S-CARD-02 |
| No permission | ST-LOGIN. An item that is not visible is not in the timeline | ST-LOGIN | ST-LOGIN; ST-GONE from an old link | ST-GONE. A published card opens for reading, not the form |
| One partner alone | ST-ALONE: one name in the header, one cherry and the notice. The counter works | No counter of cards on the way | The second tab says "De tu pareja" / "From your partner" | The same. The partner will see what is published when they join (REQ-F-AUTH-06) |

## 7. MEM — Album

| ID | Screen | REQ | What it has | Goes to |
|----|--------|-----|-------------|---------|
| S-MEM-01 | Álbum / Album | REQ-F-MEM-01 to 06, REQ-F-MEM-09 | One photo at a time, date by date, newest first (DEC-072); after the oldest it starts again. Date, author, star on the corner, visible pause button, previous and next, name of the linked song with its play button, petals. A tap opens or closes the story. "Ver lista" | S-MEM-03, S-MEM-04 when empty |
| S-MEM-02 | Recuerdo / Memory | REQ-F-HOME-03, REQ-F-FAV-03, REQ-F-MEM-04 to 07 | One memory, still: photo or video, date, author, story, song, place and star. Edit and delete if own | S-MEM-04, S-PLACE-02, S-SONG-01 |
| S-MEM-03 | Lista de recuerdos / Memory list | REQ-F-MEM-07 | Memories of both, newest first: small photo, date, first line, author. Edit and delete on own ones. "Nuevo recuerdo" | S-MEM-02, S-MEM-04 |
| S-MEM-04 | Nuevo recuerdo, Editar recuerdo / New memory, Edit memory | REQ-F-MEM-08 to 10, REQ-F-SONG-07 | Photo or video, from the device or by `https` link; date (required, any date); story (up to 4,000); song (optional, one of the list); place (optional). Accepts JPEG, PNG and WebP up to 20 MB, MP4 and MOV up to 200 MB | S-MEM-05, S-MEM-03 |
| S-MEM-05 | Elegir lugar / Choose place | REQ-F-MEM-08, REQ-F-PLACE-01 | Two ways: the list of the couple's places, or a new one with name and pin (§9.1). A sheet on compact, a dialog on expanded | S-MEM-04 |

One memory holds one photo or one video; "photo by photo within a date" goes through the memories of that date.

Album, in detail:

| Topic | Behaviour | Source |
|-------|-----------|--------|
| Time per photo | 6 s, the same for a date with one photo | UX-001-B §7.2 |
| Tap on the photo | Opens or closes the story and pauses the photos; they go on after ~8 s with no interaction | REQ-F-MEM-02, REQ-F-MEM-03 |
| Pause button | Stops photos and petals until the person resumes | Candidate DEC-104 |
| Reduced motion | Opens paused, with no petals | Candidate DEC-104 |
| Sound | Nothing sounds before the first gesture | REQ-F-MEM-05 |
| Spotify or YouTube song | Visible embedded player, never background audio | REQ-F-MEM-04, REQ-N-LEG-01 |
| Song when the album moves to another photo | A file or direct link plays to the end, and then the song of the photo on screen starts. While a Spotify or YouTube player is open, the album stays paused | Candidate DEC-111 |
| Video | Shows its still image, like a photo, and plays only when pressed. While it plays the album waits, and goes on ~8 s after the end | Candidate DEC-112 |
| Photos it stops at | Only the ones it can show: ready file, file on this device or link that loads | DEC-067, ADR-007 §5 |

Layout on expanded: the photo takes the height of the window, never cropped, and the story opens at its side, not over it.

| State | S-MEM-01 | S-MEM-02 | S-MEM-03 | S-MEM-04 | S-MEM-05 |
|-------|----------|----------|----------|----------|----------|
| Empty | "El álbum empieza con el primer recuerdo." / "The album starts with the first memory." and "Nuevo recuerdo" | — it opens with a memory. With no story, song or place, that part is not shown | Same text as the album and "Nuevo recuerdo" | — a blank form is its normal state | No places yet: opens on "Lugar nuevo" |
| Loading | ST-LOAD; each photo shows its small version first | ST-LOAD | ST-LOAD | — reads the device | ST-LOAD on the map only |
| Error | ST-ERR. A link that does not load: "Esta foto no cargó." and the album goes on | ST-ERR; the same text in the place of the photo | ST-ERR | ST-FIELD: no file, size, type, link that is not `https`, date missing | ST-FIELD on name and pin. If the map fails, the coordinates can be typed |
| Offline | ST-OFF-READ with the photos on the device; ST-OFF-NONE if there are none | ST-OFF-READ; ST-OFF-NONE in the place of a photo that was never downloaded | ST-OFF-READ | Works (REQ-F-SYNC-02), ends in ST-WAIT | The list works. The map does not load: the pin is set by coordinates |
| Waiting to send | Own photo from the device, "Por enviar" | ST-WAIT, with the progress of the file | ST-WAIT, with the progress of the file | Saves and returns; the upload goes on in S-SYNC-01 | — it is saved with the memory |
| Rejected | — it is not shown there | ST-REJ. File not accepted: the author sees the reason (DEC-066, DEC-068); the partner sees "La foto no está disponible." | ST-REJ: file, quota or type | Quota or file refused at once when online (`quota_exceeded`, `file_too_large`, `media_rejected`) | — the result is shown in the memory |
| No permission | ST-LOGIN | ST-GONE | ST-LOGIN | ST-GONE; a memory of the partner opens S-MEM-02 | — it only lists places of the couple |
| One partner alone | The same, with one mark | The same | The same | The same | The same |

Delete dialog (own memory): "¿Borrar este recuerdo? {name} también dejará de verlo." Alone: "¿Borrar este recuerdo?"

## 8. SONG — Our songs

| ID | Screen | REQ | What it has | Goes to |
|----|--------|-----|-------------|---------|
| S-SONG-01 | Nuestras canciones / Our songs | REQ-F-SONG-01 to 05, REQ-F-SONG-08 | Player: title, author, note, star on the corner, previous, play or pause, next and progress. File or direct link: own player. Spotify or YouTube: its visible player. Under it, the photos of the related memories, still. Then the list of the couple's songs, newest first (DEC-072). Edit and delete if own. "Agregar canción" | S-SONG-02, S-MEM-02 |
| S-SONG-02 | Agregar canción, Editar canción / Add song, Edit song | REQ-F-SONG-02, REQ-F-SONG-05 to 08 | Source: MP3 or M4A file up to 30 MB, direct `https` audio link, Spotify link (song or list) or YouTube link. Title (1 to 120), note (up to 4,000), related memories (own ones, several). Help: "Para quitar un recuerdo, edita ese recuerdo." (DEC-073) | S-SONG-01 |

- A song opened from the home, the favorites or a memory loads in the player and waits for play.
- End of a song: a file or direct link goes on to the next. If the next is Spotify or YouTube, its player is shown and waits
  (candidate DEC-105).
- When the person leaves this screen, a file or direct link goes on in a small bar with the title, pause and close: over the
  bottom bar on compact and medium, at the end of the side bar on expanded. Spotify and YouTube stop, because their player must
  be visible (REQ-N-LEG-01, candidate DEC-111).
- Layout on expanded: player and photos on the left, list on the right.

| State | S-SONG-01 | S-SONG-02 |
|-------|-----------|-----------|
| Empty | "Aún no hay canciones." / "No songs yet." and "Agregar canción". A song with no related memories does not show that part | — a blank form is its normal state |
| Loading | ST-LOAD; the play button is busy while the audio loads | — reads the device |
| Error | ST-ERR. A song that does not load: "Esta canción no cargó." and the list stays usable | ST-FIELD: link not understood (`unsupported_provider_url`), not `https`, size, type, title missing |
| Offline | ST-OFF-READ. Uploaded songs already on the device play; the others show ST-OFF-NONE in the player | Works, ends in ST-WAIT |
| Waiting to send | ST-WAIT on the song; an own file already plays | Saves and returns; the upload goes on in S-SYNC-01 |
| Rejected | ST-REJ: file, quota or link | Refused at once when online, as in S-MEM-04 |
| No permission | ST-LOGIN; ST-GONE for one song | ST-GONE; a song of the partner opens S-SONG-01 |
| One partner alone | The same | The same |

Delete dialog: "¿Borrar esta canción? Los recuerdos se quedan, sin canción." (DEC-077)

## 9. PLACE — Our places

| ID | Screen | REQ | What it has | Goes to |
|----|--------|-----|-------------|---------|
| S-PLACE-01 | Nuestros lugares / Our places | REQ-F-PLACE-01, REQ-F-PLACE-02 | OpenStreetMap map with one pin per place, and the list with the number of memories of both. "Agregar lugar" | S-PLACE-02, S-PLACE-03 |
| S-PLACE-02 | Lugar / Place | REQ-F-PLACE-03 to 05 | Name, description, author, small map, star. Its memories: photo, story, date and song. Edit and delete if own | S-MEM-02, S-PLACE-03 |
| S-PLACE-03 | Agregar lugar, Editar lugar / Add place, Edit place | REQ-F-PLACE-01, REQ-F-PLACE-05 | Name (1 to 120), description (up to 4,000), pin (§9.1) | S-PLACE-02 |

Layout: map above and list below on compact; side by side on expanded. The list holds everything the map shows, so nobody
needs the map to reach a place. The "© OpenStreetMap" credit is always visible on the map.

### 9.1 Setting a pin

A tap on the map sets the pin; another tap moves it. Under the map, two fields with latitude and longitude do the same with
the keyboard, and they are the way to do it with no map (offline or map failure). No search by address and no "my location":
no requirement asks for them.

| State | S-PLACE-01 | S-PLACE-02 | S-PLACE-03 |
|-------|------------|------------|------------|
| Empty | "Aún no hay lugares." / "No places yet." and "Agregar lugar"; the map is shown with no pins | No memories: "Este lugar todavía no tiene recuerdos." / "This place has no memories yet." | — a blank form is its normal state |
| Loading | ST-LOAD on the list; the map loads apart | ST-LOAD | ST-LOAD on the map only |
| Error | ST-ERR. If the map fails: "El mapa no cargó." in its place and the list works | ST-ERR; the same for the small map | ST-FIELD: name missing, pin missing, coordinates out of range |
| Offline | ST-OFF-READ on the list; in the place of the map: "El mapa necesita conexión." / "The map needs a connection." | ST-OFF-READ with no map | Works with the coordinate fields, ends in ST-WAIT |
| Waiting to send | ST-WAIT on the place | ST-WAIT | Saves and returns |
| Rejected | ST-REJ | ST-REJ | — the result is shown on the place |
| No permission | ST-LOGIN | ST-GONE | ST-GONE; a place of the partner opens S-PLACE-02 |
| One partner alone | The same | The same | The same |

Delete dialog: "¿Borrar este lugar? Los recuerdos se quedan, sin lugar." (REQ-F-PLACE-05)

## 10. NOTE and FAV

| ID | Screen | REQ | What it has | Goes to |
|----|--------|-----|-------------|---------|
| S-NOTE-01 | Diario / Diary | REQ-F-NOTE-02, REQ-F-NOTE-03 | List: first lines, author, date. Own private notes carry the label "Solo para mí". "Escribir nota" | S-NOTE-02, S-NOTE-03 |
| S-NOTE-02 | Nota / Note | REQ-F-NOTE-03 to 05 | Full text in the reading column, author, date and star. If own: label with who can see it, edit and delete | S-NOTE-03 |
| S-NOTE-03 | Escribir nota, Editar nota / Write note, Edit note | REQ-F-NOTE-01, REQ-F-NOTE-02, REQ-F-NOTE-05 | Text (1 to 10,000). Who can see it: "Compartida" (default) or "Solo para mí". When a shared note becomes private: "{name} dejará de verla, también en sus favoritos." (REQ-F-FAV-04) | S-NOTE-02 |
| S-FAV-01 | Favoritos / Favorites | REQ-F-FAV-01 to 04 | Only what this person starred. Filter: Todos, Recuerdos, Canciones, Lugares, Notas. Memories grouped by date | S-MEM-02, S-SONG-01, S-PLACE-02, S-NOTE-02 |

Layout on expanded: S-NOTE-01 shows the list on the left and the open note on the right. A note has no title.
The partner's private notes are never shown, counted or hinted at (DEC-014).

| State | S-NOTE-01 | S-NOTE-02 | S-NOTE-03 | S-FAV-01 |
|-------|-----------|-----------|-----------|----------|
| Empty | "El diario está en blanco." / "The diary is blank." and "Escribir nota" | — it opens with a note | — a blank form is its normal state | "Lo que marques con estrella queda aquí." / "What you star stays here." With a filter: "No hay {type} en tus favoritos." |
| Loading | ST-LOAD | ST-LOAD | — reads the device | ST-LOAD |
| Error | ST-ERR | ST-ERR | ST-FIELD: empty or only spaces, too long | ST-ERR |
| Offline | ST-OFF-READ | ST-OFF-READ | Works, ends in ST-WAIT | ST-OFF-READ |
| Waiting to send | ST-WAIT on the note | ST-WAIT | Saves and returns | An own star already shows |
| Rejected | ST-REJ | ST-REJ | — the result is shown on the note | — the star goes back to how it was |
| No permission | ST-LOGIN | ST-GONE: also for a private note of the partner | ST-GONE; a note of the partner opens S-NOTE-02 | An item that was deleted or became private leaves the list with no notice (REQ-F-FAV-04) |
| One partner alone | The same | The same | The same, with "tu pareja" | The same |

Delete dialog: "¿Borrar esta nota?"; if it is shared, "{name} también dejará de verla."

## 11. ACC and NOTIF

| ID | Screen | REQ | What it has | Goes to |
|----|--------|-----|-------------|---------|
| S-ACC-01 | Mi cuenta / My account | REQ-F-ACC-01, REQ-F-ACC-02, REQ-F-ACC-04, REQ-F-ACC-06 | Photo with "Cambiar foto", name (1 to 80, can be edited), birth date (read only: "Para corregirla, escribe a quien administra la app."), partner (photo and name), language, "Cambiar contraseña", "Notificaciones", links to the privacy policy and the terms, "Cerrar sesión" | S-ACC-02, S-ACC-03, S-AUTH-01 |
| S-ACC-02 | Cambiar contraseña / Change password | REQ-F-ACC-03 | Current password and new one (10 characters or more). Help: "Se cerrará la sesión en tus otros dispositivos." This device stays in (DEC-051) | S-ACC-01 |
| S-ACC-03 | Notificaciones / Notifications | REQ-F-ACC-05, REQ-F-NOTIF-02, REQ-F-NOTIF-04 | Three switches, on by default (ADR-013 §5): carta del día, aniversario, cumpleaños de tu pareja. Above them, whether this device can receive them | S-ACC-04 |
| S-ACC-04 | Activar notificaciones / Turn on notifications | REQ-F-NOTIF-03, REQ-F-NOTIF-05 | A sheet that says what arrives, and that it never shows what they write, before the permission of the browser or the phone. "Activar" opens that permission | S-ACC-03 |

The permission is asked only when the person presses "Activar" (REQ-F-NOTIF-03, ADR-013 §4), never when the app opens.
Log out needs a connection and first sends what is waiting. If something cannot be sent, a dialog says how many changes would
be lost, and staying is the main button. After it, no content stays on the device (candidate DEC-109, UX-001-D §6.3).

| State | S-ACC-01 | S-ACC-02 | S-ACC-03 | S-ACC-04 |
|-------|----------|----------|----------|----------|
| Empty | No photo: the initials of the name | — a blank form is its normal state | — the three switches always exist | — fixed text |
| Loading | ST-LOAD | Button busy | ST-LOAD | Button busy |
| Error | ST-FIELD, ST-ERR | ST-FIELD (`incorrect_password`, too short), ST-ERR | ST-ERR; the switch goes back to how it was | Permission denied: explains how to allow it in the settings of the browser or the phone. Browser with no support: says so |
| Offline | Can be read; to change something, ST-OFF-BLOCK | ST-OFF-BLOCK | Can be read; ST-OFF-BLOCK on the switches | ST-OFF-BLOCK |
| Waiting to send | — online only (ADR-006 §7) | — online only (ADR-006 §7) | — online only (ADR-006 §7) | — online only (ADR-006 §7) |
| Rejected | Photo not accepted after it was sent: initials and the reason (DEC-066) | — answered at once, as an error | — answered at once, as an error | — covered by "permission denied" |
| No permission | ST-LOGIN | ST-LOGIN | ST-LOGIN | Covered by "permission denied" |
| One partner alone | In the place of the partner, the ST-ALONE text | The same | The same | The same |

## 12. SYNC — Waiting changes

| ID | Screen | REQ | What it has | Goes to |
|----|--------|-----|-------------|---------|
| S-SYNC-01 | Cambios por enviar / Changes waiting to send | REQ-F-SYNC-02, REQ-F-SYNC-07, REQ-F-SYNC-08, REQ-F-SYNC-10 | A sheet on compact, a panel on expanded, opened from the sync indicator. First the changes that were not saved, each with its reason and two actions: "Editar y enviar de nuevo" and "Descartar". Then the waiting ones: type, first line, when; files show their progress | The item in its module |

There is no "send now" button: the app sends by itself when it is opened, when the connection returns, after each change and every
60 s (ADR-006 §6). A change that was not saved stays until the person chooses
(candidate DEC-108, UX-001-D §6.2).

| State | S-SYNC-01 |
|-------|-----------|
| Empty | "Todo guardado." / "All saved." |
| Loading | — it reads the device |
| Error | A send that fails by network or server is retried alone; the change stays as waiting. No extra notice |
| Offline | "Sin conexión. Se enviarán cuando vuelva." / "Offline. They'll send when you're back online." |
| Waiting to send | Its normal content |
| Rejected | First group, with the reason by code |
| No permission | A `not_author` or not visible item arrives as a rejected change |
| One partner alone | The same |

## 13. ADM — Admin custom views

Standard Django Admin look, with no CherryLove identity and no mockups. Staff see metadata only (REQ-F-ADM-04, DEC-015).

| ID | View | REQ | Who | What it has |
|----|------|-----|-----|-------------|
| S-ADM-01 | Couple and invites | REQ-F-AUTH-01, REQ-F-AUTH-02, REQ-F-AUTH-10, REQ-F-ADM-02 | admin, superadmin; support reads | New couple with two emails. Per seat: email, status (pending, accepted, revoked, expired), sent, expires. Resend and revoke |
| S-ADM-02 | Archive couple | REQ-F-ADM-03 | admin, superadmin | What it does (accounts disabled, purge in 90 days with its date) and a confirmation that asks to type the couple's id. **Waiting for OQ-005:** the export offer |
| S-ADM-03 | Dashboard | REQ-F-ADM-06 | all staff | Active couples, logins, items created and items visited, by week and by month |
| S-ADM-04 | Log viewer | REQ-F-ADM-07 | all staff | Filters: type, date (required, 31 days at most, ADR-008 §6), couple, user. Table: time, actor, action, entity, `request_id` |

The start date of the relationship is corrected by an admin on the standard page of the couple, as the birth date is on the
page of the user (REQ-F-ADM-09). It has no custom view, and the app shows no edit (candidate DEC-115).

**Waiting for OQ-002:** the second factor of the staff login. The login itself is the standard one of Django.

| State | S-ADM-01 | S-ADM-02 | S-ADM-03 | S-ADM-04 |
|-------|----------|----------|----------|----------|
| Empty | — a couple always has its two seats | — always about one couple | Zeros, with the period | "No events for these filters." |
| Loading | Normal page load | Normal page load | Normal page load | Normal page load |
| Error | Email already in a couple, not valid or repeated: error on the field | Already archived: says so, with no button | Django error page | Date missing or over 31 days: error on the field |
| Offline | — the admin is online only | — the admin is online only | — the admin is online only | — the admin is online only |
| Waiting to send | — nothing is queued | — nothing is queued | — nothing is queued | — nothing is queued |
| Rejected | — answered at once, as an error | — answered at once, as an error | — reads only | — reads only |
| No permission | Support sees no buttons | Support does not see the action | — all staff can read | — all staff can read |

## 14. Interface choices approved with this document

No requirement fixes them. They are listed so the approval is conscious (candidate DEC-107).

| # | Choice | Where |
|---|--------|-------|
| 1 | Four entries at the bottom and "Más"; side bar from 1024. New names "Inicio" and "Más" | §2 |
| 2 | The app opens on the home; the reminder pushes also open it; a link opened with no session asks to log in first | §2.3 |
| 3 | The sync indicator is always visible and opens the waiting changes | §3.1 |
| 4 | "On the way" is shown only on Cherry of the day, and only when there is 1 or more | §6 |
| 5 | When there is no new card, the date shown is the day the card was written | §6 |
| 6 | The time of a card is chosen in the time zone of the couple; its name is shown when the device has another one | §6 |
| 7 | The album starts again after the oldest memory, and only stops at photos it can show | §7 |
| 8 | An empty album leads straight to the form, besides the list | §7 |
| 9 | Coordinate fields under the map, for the keyboard and for offline | §9.1 |
| 10 | The permission for notifications is asked only from "Notificaciones" | §11 |
| 11 | Leaving a form with changes asks first: "¿Salir sin guardar?" / "Leave without saving?" | Every form |
| 12 | Archiving a couple asks to type its id | §13 |

Not drawn because nobody asked for them: search, sorting, comments, read receipts, address search, "my location",
shuffle or repeat, sharing outside the app, storage used by the couple.

## 15. Open questions

Ready to copy to `02-requirements/open-questions.md`, which is outside the scope of this session.

Camilo accepted the seven recommendations on 2026-12-30: OQ-036 (candidate DEC-108), OQ-037 (DEC-109), OQ-042 (DEC-110),
OQ-038 (DEC-111), OQ-039 (DEC-112), OQ-040 (DEC-114) and OQ-041 (DEC-115). The last two still need their REQ ID.

| ID | Question | Recommendation | Screens |
|----|----------|----------------|---------|
| OQ-036 | When the server refuses a change, the device goes back to what the server has (ADR-006 §2). Nothing says what happens to the text the person wrote: a refused new card or note would be lost. | Keep what they wrote in "Cambios por enviar" with two actions: "Editar y enviar de nuevo" and "Descartar". It stays until the person chooses. Touches core steps 6.5 and 7.5, not the contract. | S-SYNC-01, ST-REJ |
| OQ-037 | Nothing says what happens to unsent changes on log out, or to the content on the device. | Log out needs a connection. It first sends what is waiting; if something cannot be sent, a dialog says how many changes would be lost, and staying is the main button. After it, no content stays on the device. If the session ends by itself, the changes stay and are sent when the same person logs in; if someone else logs in, they are deleted. | S-ACC-01, S-AUTH-01 |
| OQ-038 | When does a song stop? The album changes photo every 6 s and the linked song would be cut each time; and nothing says if a song goes on when the person leaves "Nuestras canciones". | A file or direct link is never cut by the album: it plays to the end, and then the song of the photo on screen starts. While a Spotify or YouTube player is open, the album stays paused. Outside "Nuestras canciones", a file or direct link goes on in a small bar with pause and close; Spotify and YouTube stop, because their player must be visible (REQ-N-LEG-01). | S-MEM-01, S-SONG-01 |
| OQ-039 | How does a video behave in the album, which moves by itself every 6 s? | It shows its still image like a photo and plays only when pressed. While it plays, the album waits, and it goes on ~8 s after the end. | S-MEM-01 |
| OQ-040 | A card of the partner can be read on the day it is published. After that it only comes back by the random draw, so who did not open the app that day may never read it. Its push has the same problem the next day. | "Mis cartas" gets two tabs: "Mías" and "De {name}", the second with their published cards only. The push opens its card there. The cards are already on the device through sync (ADR-006 §7), so the contract does not change. It needs a new REQ ID. | S-CARD-02, S-CARD-01 |
| OQ-041 | A mistake in the start date of the relationship breaks the counter and the anniversary, and nobody can correct it: REQ-F-ADM-09 covers only the birth date. | An admin corrects it, as with the birth date, with a new REQ ID. The app shows no edit. | S-ACC-01, S-ADM-01 |
| OQ-042 | REQ-N-LEG-02 asks for a privacy policy and terms, but nothing says where they are read or accepted. | Links on "Crear tu cuenta" and "Mi cuenta", and one required box on "Crear tu cuenta", with the date stored (additive contract change). The legal text needs its own review. | S-AUTH-04, S-ACC-01 |

OQ-043 is in UX-001-D §8. OQ-044 and OQ-045 stay free for UX-001-E.
OQ-002 and OQ-005 were already open and only affect the admin views.

## 16. REQ → screen matrix

Every REQ-F of `functional.md` is here. With no screen, the row says why.

| REQ | Screen or reason |
|-----|------------------|
| REQ-F-AUTH-01 | S-ADM-01 |
| REQ-F-AUTH-02 | S-AUTH-04, S-ADM-01 |
| REQ-F-AUTH-03 | S-AUTH-04 |
| REQ-F-AUTH-04 | S-AUTH-04 |
| REQ-F-AUTH-05 | No screen of its own: it is a database rule. Its error is shown in S-AUTH-04 and S-ADM-01 |
| REQ-F-AUTH-06 | S-HOME-01, and ST-ALONE on every screen |
| REQ-F-AUTH-07 | S-AUTH-01, S-ACC-01 (log out) |
| REQ-F-AUTH-08 | S-AUTH-02, S-AUTH-03 |
| REQ-F-AUTH-09 | S-AUTH-01 |
| REQ-F-AUTH-10 | S-AUTH-04, S-ADM-01 |
| REQ-F-HOME-01 | S-HOME-01 |
| REQ-F-HOME-02 | S-HOME-01 |
| REQ-F-HOME-03 | S-HOME-01, S-MEM-02, S-SONG-01, S-PLACE-02, S-NOTE-02 |
| REQ-F-HOME-04 | S-HOME-01, S-NAV-01 |
| REQ-F-CARD-01 | S-CARD-01 |
| REQ-F-CARD-02 | S-CARD-01 |
| REQ-F-CARD-03 | S-CARD-01, S-CARD-02 |
| REQ-F-CARD-04 | S-CARD-01, S-CARD-03 |
| REQ-F-CARD-05 | S-CARD-02, S-CARD-03 |
| REQ-F-CARD-06 | S-CARD-01 (counter), S-CARD-02, S-CARD-03 |
| REQ-F-CARD-07 | S-CARD-02, S-CARD-03 |
| REQ-F-CARD-08 | S-CARD-02, S-CARD-03 |
| REQ-F-CARD-09 | S-CARD-02 |
| REQ-F-MEM-01 | S-MEM-01 |
| REQ-F-MEM-02 | S-MEM-01 |
| REQ-F-MEM-03 | S-MEM-01 |
| REQ-F-MEM-04 | S-MEM-01, S-MEM-02 |
| REQ-F-MEM-05 | S-MEM-01, S-MEM-02 |
| REQ-F-MEM-06 | S-MEM-01, S-MEM-02 |
| REQ-F-MEM-07 | S-MEM-03, S-MEM-02 |
| REQ-F-MEM-08 | S-MEM-04, S-MEM-05 |
| REQ-F-MEM-09 | S-MEM-04, S-MEM-01 (offline) |
| REQ-F-MEM-10 | S-MEM-04 |
| REQ-F-SONG-01 | S-SONG-01 |
| REQ-F-SONG-02 | S-SONG-01, S-SONG-02 |
| REQ-F-SONG-03 | S-SONG-01 |
| REQ-F-SONG-04 | S-SONG-01 |
| REQ-F-SONG-05 | S-SONG-01, S-SONG-02 |
| REQ-F-SONG-06 | S-SONG-02 |
| REQ-F-SONG-07 | S-SONG-02, S-MEM-04 |
| REQ-F-SONG-08 | S-SONG-01, S-SONG-02 |
| REQ-F-PLACE-01 | S-PLACE-01, S-PLACE-03, S-MEM-05 |
| REQ-F-PLACE-02 | S-PLACE-01 |
| REQ-F-PLACE-03 | S-PLACE-02 |
| REQ-F-PLACE-04 | S-PLACE-02 |
| REQ-F-PLACE-05 | S-PLACE-02, S-PLACE-03 |
| REQ-F-NOTE-01 | S-NOTE-03 |
| REQ-F-NOTE-02 | S-NOTE-03, S-NOTE-01 |
| REQ-F-NOTE-03 | S-NOTE-01, S-NOTE-02 |
| REQ-F-NOTE-04 | S-NOTE-02 |
| REQ-F-NOTE-05 | S-NOTE-02, S-NOTE-03 |
| REQ-F-FAV-01 | S-FAV-01 |
| REQ-F-FAV-02 | S-FAV-01 |
| REQ-F-FAV-03 | S-FAV-01, S-MEM-02, S-SONG-01, S-PLACE-02, S-NOTE-02 |
| REQ-F-FAV-04 | S-FAV-01, S-NOTE-03 |
| REQ-F-ACC-01 | S-ACC-01 |
| REQ-F-ACC-02 | S-ACC-01 |
| REQ-F-ACC-03 | S-ACC-02 |
| REQ-F-ACC-04 | S-ACC-01 |
| REQ-F-ACC-05 | S-ACC-03 |
| REQ-F-ACC-06 | S-ACC-01 |
| REQ-F-NOTIF-01 | No screen: it is a push. It opens the card in S-CARD-02. Text in UX-001-E |
| REQ-F-NOTIF-02 | No screen: they are pushes. They open S-HOME-01; switches in S-ACC-03 |
| REQ-F-NOTIF-03 | S-ACC-04 |
| REQ-F-NOTIF-04 | S-ACC-03 |
| REQ-F-NOTIF-05 | S-ACC-04 (it is explained there). The rule lives in the push texts, UX-001-E |
| REQ-F-SYNC-01 | ST-OFF-READ and ST-OFF-NONE on every screen |
| REQ-F-SYNC-02 | S-SYNC-01, and ST-WAIT on every screen that writes |
| REQ-F-SYNC-03 | No screen: identifiers are internal |
| REQ-F-SYNC-04 | No screen: a repeated send has no visible effect |
| REQ-F-SYNC-05 | No screen of its own: the `overwrote_newer` note of §4 |
| REQ-F-SYNC-06 | No screen: how data is downloaded |
| REQ-F-SYNC-07 | S-SYNC-01, S-MEM-04, S-SONG-02 |
| REQ-F-SYNC-08 | Sync indicator (§3.1), S-SYNC-01 |
| REQ-F-SYNC-09 | No screen: local storage |
| REQ-F-SYNC-10 | S-SYNC-01, and ST-REJ on every screen that writes |
| REQ-F-ADM-01 | No custom view: standard Django Admin pages. The couple is created in S-ADM-01 |
| REQ-F-ADM-02 | S-ADM-01 |
| REQ-F-ADM-03 | S-ADM-02 (export waits for OQ-005) |
| REQ-F-ADM-04 | Rule of the four admin views (§13) |
| REQ-F-ADM-05 | No custom view: standard Django Admin page of settings. Its effect is seen in S-MEM-04 and S-SONG-02 |
| REQ-F-ADM-06 | S-ADM-03 |
| REQ-F-ADM-07 | S-ADM-04 |
| REQ-F-ADM-08 | No custom view: Django groups. Its effect is the "Who" column of §13 |
| REQ-F-ADM-09 | No custom view: standard Django Admin page of the user |
| REQ-F-ADM-10 | No screen: it is the API |
| REQ-F-ADM-11 | No custom view: standard Django Admin page of the couple |
| REQ-F-LOG-01 | No screen of its own: events are recorded by the API. They are read in S-ADM-04 |
| REQ-F-LOG-02 | S-ADM-04 (columns) |
| REQ-F-LOG-03 | No screen: storage rule |
| REQ-F-LOG-04 | No screen: storage rule |

## 17. Next step

UX-001-D: the four flows, with their error and offline paths.
