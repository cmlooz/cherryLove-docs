---
id: UX-001-A
status: approved
approved_by: Camilo
approved_at: 2026-12-29
---

# UX-001-A — Identity: concept, voice and visible names

Implements: REQ-N-UX-01, REQ-N-UX-03, REQ-F-HOME-01, REQ-F-CARD-01/02/06/07, REQ-F-SYNC-08/10,
REQ-F-NOTIF-01/02/05, DEC-018, DEC-021, ADR-012 §5.

## 1. Purpose and quick path

This document says what CherryLove looks and sounds like. It fixes the concept, the voice and the names people see.

| Reader | Read | For |
|--------|------|-----|
| Core | §3, §5, §6, §7 | Names and copy rules |
| Web and mobile | §2 | The concept |
| Anyone writing copy | §3 to §6, then UX-001-E | The rules first, then the full copy |

## 2. Concept: "Dos en un tallo / Two on one stem"

| Element | Meaning or rule |
|---------|-----------------|
| Cherry | Each partner is a cherry. |
| Stem | What the two share. |
| The pair | Marks who wrote or starred something. It ALWAYS sits next to the name or photo (WCAG 1.4.1). |
| One partner alone (DEC-018) | One cherry and a stem that waits. |
| Metaphor | It lives in the form. The text says things as they are. |
| Falling petals | Only in the album. |

What it must not become:

- A common cherry-pair clip art. The symbol is common, so it needs its own character.
- Hearts.
- Cherry red used for errors.

## 3. Voice rules

| # | Rule | Why | Do | Don't |
|---|------|-----|----|-------|
| a | Say things as they are, short and specific. | People understand at once. | es: "Carta guardada." en: "Card saved." | es: "Tu cereza ya cuelga del árbol." en: "Your cherry is on the tree." |
| b | No guilt, no comparison, no streaks. | The app must not add pressure. | es: "Hay una carta nueva para hoy." en: "There's a new card for today." | es: "Llevas tres días sin escribir." en: "You haven't written in three days." |
| c | No gendered form for people. Use the name or "tu pareja / your partner". Gender that agrees with an object is fine ("carta guardada"). | It fits every couple. | es: "{n} días compartidos" en: "{n} days together" | es: "{n} días juntos" en: "He has been with you for {n} days" |
| d | `tú` for one person, `ustedes` for both, never `vosotros`. | One clear address everywhere. | es: "Tú escribes." / "Ustedes comparten este álbum." en: "You write." / "You both share this album." | es: "Vosotros compartís este álbum." en: "The users share this album." |
| e | Errors say what happened and what to do. No metaphor, no blame. | People need a way forward. | es: "No hay espacio para este archivo. Prueba con uno más pequeño." en: "There's no room for this file. Try a smaller one." | es: "Ups, esta cereza pesa demasiado." en: "Oops, you picked a file that is too big." |
| f | Two waits, two words, never swapped. "en camino / on the way" is for the partner's scheduled cards. "por enviar / waiting to send" is for own unsynced changes. | The two waits have different causes. | es: "{name} tiene {n} cartas en camino." / "{n} cambios por enviar" en: "{name} has {n} cards on the way." / "{n} changes waiting to send" | es: "{n} cambios en camino" en: "{n} changes on the way" |
| g | Sentence case in both languages. Buttons are verb + object. | Easy to read and to predict. | es: "Guardar carta" en: "Save card" | es: "Guardar Carta" / "Aceptar" en: "Save Card" / "OK" |
| h | No exclamation marks. The only emoji is 🍒, and only in the push of REQ-F-NOTIF-01. | A calm tone. | es: "Hay una carta nueva para hoy." en: "There's a new card for today." | es: "¡Carta nueva! 🎉" en: "New card! 🎉" |
| i | Dates and numbers follow the language. | They read as natural text. | es: "14 de mayo" en: "May 14" | es: "May 14" en: "14 de mayo" |

## 4. Tone by situation

| Situation | Tone | es | en | Source |
|-----------|------|----|----|--------|
| New card today | glad, brief | Hay una carta nueva para hoy. | There's a new card for today. | REQ-F-CARD-01 |
| No card today | calm | Hoy no hay carta nueva. Esta es del 14 de mayo. | No new card today. This one is from May 14. | REQ-F-CARD-02 |
| No card ever | inviting | Todavía no hay cartas publicadas. La primera puede ser tuya. | No cards published yet. The first one can be yours. | DEC-056 |
| Partner's scheduled cards | curious, no details | {name} tiene {n} cartas en camino. | {name} has {n} cards on the way. | REQ-F-CARD-06, DEC-007 |
| Saved with no connection | reassuring | Guardada en este dispositivo. Se enviará cuando haya conexión. | Saved on this device. It will send when you're online. | REQ-F-SYNC-02 |
| Own changes not sent yet | neutral | {n} cambios por enviar | {n} changes waiting to send | REQ-F-SYNC-08 |
| Change rejected | clear, no blame | No se guardó el cambio: esta carta ya se publicó y solo se puede leer. | The change wasn't saved: this card is already published and is now read-only. | REQ-F-CARD-07, REQ-F-SYNC-10 |
| File over the quota | clear, with a way out | No hay espacio para este archivo. Prueba con uno más pequeño. | There's no room for this file. Try a smaller one. | REQ-F-MEM-10 |
| Wrong login | neutral, reveals nothing | El correo y la contraseña no coinciden. | That email and password don't match. | REQ-F-AUTH-07 |
| Password recovery asked | neutral, reveals nothing | Si ese correo tiene una cuenta, te enviamos un enlace. | If that email has an account, we've sent a link. | REQ-F-AUTH-08 |
| Unexpected error | honest, useful | Algo falló de nuestro lado. Inténtalo de nuevo. Si sigue igual, comparte este código: {request_id}. | Something went wrong on our side. Try again. If it keeps happening, share this code: {request_id}. | ADR-010 |
| Delete | serious, says the effect | ¿Borrar este recuerdo? {name} también dejará de verlo. | Delete this memory? {name} won't see it anymore either. | REQ-F-MEM-07 |
| Partner has not joined | patient | Tu espacio ya está listo. Falta que entre tu pareja. | Your space is ready. Your partner hasn't joined yet. | DEC-018 |
| Birthday reminder | warm, no private content | Hoy es el cumpleaños de {name}. | It's {name}'s birthday today. | REQ-F-NOTIF-02 |

These are samples. UX-001-E holds the final copy and the plural forms.

## 5. Words we do not use

| es | en | Use instead |
|----|----|-------------|
| juntos, juntas | — | es: "compartidos" for the day counter. en: "together" is fine, it has no gender. |
| bienvenido, bienvenida | — | Leave it out. |
| novio, novia, esposo, esposa | boyfriend, girlfriend, husband, wife | The name, or "tu pareja / your partner". |
| él, ella (for the partner) | he, she | The name, or "tu pareja / your partner". |
| racha | streak | Leave it out. |
| olvidaste, te perdiste | you forgot, you missed | Leave it out. Say what is there now. |
| "tu pareja no ha escrito" | "your partner hasn't written" | Leave it out. |

## 6. Visible glossary

Only "Cereza del día / Cherry of the day" is a brand name. The other names are plain words.

| es | en | Meaning | Code name |
|----|----|---------|-----------|
| Cereza del día | Cherry of the day | Menu: the card of the day | — |
| Álbum | Album | Menu: the shared memories | — |
| Nuestras canciones | Our songs | Menu: the shared songs | — |
| Nuestros lugares | Our places | Menu: the shared places | — |
| Diario | Diary | Menu: the diary | — |
| Favoritos | Favorites | Menu: the starred items | — |
| Mi cuenta | My account | Menu: account settings | — |
| carta | card | A message written for the partner | card |
| recuerdo | memory | An item kept in the album | memory |
| canción | song | A song the couple keeps | song |
| lugar | place | A place the couple keeps | place |
| nota | note | A short written entry | note |
| tu pareja | your partner | The other person in the space | — |
| en camino | on the way | The partner's scheduled cards | — |
| por enviar | waiting to send | Own changes not yet synced | — |
| sin conexión | offline | The device has no connection | — |
| programada | scheduled | A card set to publish later | — |
| publicada | published | A card that can now be read | — |

## 7. "y" becomes "e"

Approved with this document, to be logged as DEC-106. It refines ADR-012 §5. It applies to Spanish only. English always uses "and".

The rule was checked against the RAE, read 2026-12-29:

- <https://www.rae.es/dpd/y>
- <https://www.rae.es/espanol-al-dia/cambio-de-la-y-copulativa-en-e-0>

| RAE point | Rule |
|-----------|------|
| Basis | The change depends on the sound, not the spelling. |
| Change | Use "e" before the vowel sound /i/. |
| Exception | Keep "y" when that /i/ opens a diphthong. |
| Foreign words | The rule applies to them too. |

The testable spelling rule reads the second name, ignoring case and accents:

| The second name | Conjunction |
|-----------------|-------------|
| Starts with `i` or `hi` followed by a consonant | e |
| Starts with `y` followed by a consonant | e |
| Anything else | y |

| Second name | Conjunction | Reason |
|-------------|-------------|--------|
| Isabel | e | `i` + consonant |
| Inés | e | `i` + consonant |
| Íngrid | e | `i` + consonant, accent ignored |
| Hilda | e | `hi` + consonant |
| Yvonne | e | `y` + consonant |
| Yolanda | y | `y` + vowel |
| Yeison | y | `y` + vowel |
| Iago | y | `i` + vowel, diphthong |
| Hiedra | y | `hi` + vowel, diphthong |
| Laura | y | Other start |

Known limit: some foreign names are not said as they are spelled. An English "Hillary", said with an aspirated h,
would get "e". We accept this: there are only two names and the error is small.

So the header needs a second Spanish text, `"{a} e {b}"`. The core plan decides where the function and the key live.

## 8. Next step

UX-001-B: tokens, logo and app icon.
