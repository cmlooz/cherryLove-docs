---
id: UX-001-E
status: approved
approved_by: Camilo
approved_at: 2026-12-31
---

# UX-001-E — Copy: screens, states, errors, emails and pushes

Implements: REQ-N-UX-03, REQ-F-AUTH-01/02/08, REQ-F-SYNC-10, REQ-F-NOTIF-01/02/05, REQ-N-LEG-02, DEC-021, DEC-046,
DEC-068, ADR-010 §5 and §6, ADR-012, ADR-013 §5, candidates DEC-104 to DEC-115.

## 1. Purpose and quick path

This document holds the final text of CherryLove in Spanish and English. When a sample in UX-001-A, C or D differs from a
text here, this one is used (§9 lists the differences).

| Reader | Read | For |
|--------|------|-----|
| Approver | §9, then §3 to §8 | The choices, then the texts |
| Core | §2 to §5 | The catalogs `es.json` and `en.json` |
| API | §6 to §8 | Emails, pushes and admin views (`gettext`) |

## 2. Rules of the catalog

| # | Rule | Source |
|---|------|--------|
| 1 | Flat keys, `<module>.<screen>.<element>`. A key does not change once it is approved; its text can | ADR-012 §1 |
| 2 | Both languages have the same keys, and each key has the same `{params}` in both | ADR-012 §2 |
| 3 | Plurals: `_one` when `count === 1`, `_other` for the rest | ADR-012 §1 |
| 4 | Every text is a whole sentence or label. No text is put inside another one, because gender and capital letters break | Voice rule g |
| 5 | `{date}`, `{time}`, `{percent}` and numbers arrive already formatted by `Intl`, in the language of the person | ADR-012 §1 |
| 6 | `{name}` is a name. With one partner alone there is no name: the key that ends in `_alone` is used | DEC-018 |
| 7 | §3 to §5 go to the core catalogs. §6 to §8 are server texts, in `gettext` | ADR-012 §4 |

Params that the client works out from what the API sends:

| Param | From | How |
|-------|------|-----|
| `{minutes}` | `retry_after`, in seconds | Divided by 60 and rounded up |
| `{max_mb}` | `limit_bytes` | Divided by 1,048,576, no decimals |
| `{request_id}` | `request_id` of the problem | As it is |

Texts that are not repeated: the name of a module on its own screen is its `nav.menu.*` key, and the button of ST-GONE is
`common.state.go_to_module`, with that name in `{module}`.

## 3. App screens

### 3.1 Common

| Key | es | en | Where |
|-----|----|----|-------|
| `common.action.retry` | Intentar de nuevo | Try again | ST-ERR |
| `common.action.cancel` | Cancelar | Cancel | Every dialog, S-ACC-01 |
| `common.action.close` | Cerrar | Close | S-NAV-01, every sheet |
| `common.action.back` | Volver | Back | Every form |
| `common.action.edit` | Editar | Edit | Own items |
| `common.action.delete` | Borrar | Delete | Own items |
| `common.action.load_more` | Ver más | Show more | Every list |
| `common.delete.final` | Esto no se puede deshacer. | This can't be undone. | Delete dialogs with no effect on the partner |
| `common.leave.title` | ¿Salir sin guardar? | Leave without saving? | Every form |
| `common.leave.body` | Lo que escribiste se perderá. | What you wrote will be lost. | Every form |
| `common.leave.stay` | Seguir editando | Keep editing | Every form |
| `common.leave.confirm` | Salir sin guardar | Leave without saving | Every form |
| `common.star.add` | Marcar con estrella | Add star | S-MEM-01, S-MEM-02, S-SONG-01, S-PLACE-02, S-NOTE-02 |
| `common.star.remove` | Quitar estrella | Remove star | The same |
| `common.type.card` | Carta | Card | S-SYNC-01 |
| `common.type.memory` | Recuerdo | Memory | S-HOME-01, S-MEM-02 |
| `common.type.song` | Canción | Song | S-HOME-01 |
| `common.type.place` | Lugar | Place | S-HOME-01, S-PLACE-02 |
| `common.type.note` | Nota | Note | S-HOME-01, S-NOTE-02 |
| `common.person.partner` | Tu pareja | Your partner | ST-ALONE, S-ACC-01 |
| `common.item.author` | De {name} | By {name} | Every item |
| `common.photo.alt` | Foto del {date}, de {name} | Photo from {date}, by {name} | Photo with no story |
| `common.video.alt` | Video del {date}, de {name} | Video from {date}, by {name} | Video with no story |
| `common.form.optional` | Opcional | Optional | Optional fields |
| `common.form.counter` | {used} de {max} | {used} of {max} | Fields with a limit |
| `common.password.show` | Mostrar contraseña | Show password | S-AUTH-01, S-AUTH-03, S-AUTH-04, S-ACC-02 |
| `common.password.hide` | Ocultar contraseña | Hide password | The same |
| `common.password.hint` | 10 caracteres o más. | 10 characters or more. | S-AUTH-03, S-AUTH-04, S-ACC-02 |
| `common.password.too_short` | La contraseña necesita 10 caracteres o más. | The password needs 10 characters or more. | The same |
| `common.legal.privacy` | Política de privacidad | Privacy policy | S-AUTH-04, S-ACC-01 |
| `common.legal.terms` | Términos | Terms | S-AUTH-04, S-ACC-01 |

### 3.2 Shared states

| Key | es | en | Where |
|-----|----|----|-------|
| `common.state.loading` | Cargando | Loading | ST-LOAD |
| `common.state.network` | No pudimos conectar. Revisa la conexión e inténtalo de nuevo. | We couldn't connect. Check the connection and try again. | ST-ERR with no answer from the server |
| `common.state.not_on_device` | Esto no está en este dispositivo. Se verá cuando haya conexión. | This isn't on this device yet. You'll see it when you're online. | ST-OFF-NONE |
| `common.state.needs_connection` | Para esto necesitas conexión. | You need to be online for this. | ST-OFF-BLOCK |
| `common.state.alone` | Tu espacio ya está listo. Falta que entre tu pareja. | Your space is ready. Your partner hasn't joined yet. | ST-ALONE |
| `common.state.storage_full` | No queda espacio en este dispositivo y esto no se guardó. Libera espacio e inténtalo de nuevo. | There's no space left on this device, so this wasn't saved. Free up some space and try again. | Every form (UX-001-D §6.1) |
| `common.state.go_to_module` | Ir a {module} | Go to {module} | ST-GONE |

The other states use a key of another table: ST-ERR `errors.internal_error`, ST-FIELD `validation.<code>`, ST-LIMIT
`errors.rate_limited`, ST-GONE `errors.not_found`, ST-LOGIN `errors.token_expired`, ST-WAIT `sync.item.waiting` and
ST-REJ `sync.item.rejected`. ST-EMPTY has one text per screen. ST-OFF-READ only changes the indicator.

### 3.3 Navigation

| Key | es | en | Where |
|-----|----|----|-------|
| `nav.menu.label` | Menú principal | Main menu | Screen readers |
| `nav.menu.home` | Inicio | Home | S-HOME-01 |
| `nav.menu.cards` | Cereza del día | Cherry of the day | S-CARD-01 |
| `nav.menu.memories` | Álbum | Album | S-MEM-01 |
| `nav.menu.songs` | Nuestras canciones | Our songs | S-SONG-01 |
| `nav.menu.places` | Nuestros lugares | Our places | S-PLACE-01 |
| `nav.menu.diary` | Diario | Diary | S-NOTE-01 |
| `nav.menu.favorites` | Favoritos | Favorites | S-FAV-01 |
| `nav.menu.account` | Mi cuenta | My account | S-ACC-01 |
| `nav.menu.more` | Más | More | S-NAV-01 |

### 3.4 Access

| Key | es | en | Where |
|-----|----|----|-------|
| `auth.login.title` | Entrar | Log in | S-AUTH-01 |
| `auth.login.email` | Correo | Email | S-AUTH-01, S-AUTH-02, S-AUTH-04 |
| `auth.login.password` | Contraseña | Password | S-AUTH-01, S-AUTH-04 |
| `auth.login.submit` | Entrar | Log in | S-AUTH-01; S-AUTH-04 with a used link |
| `auth.login.recover` | Recuperar contraseña | Recover password | S-AUTH-01 |
| `auth.recover.title` | Recuperar contraseña | Recover password | S-AUTH-02 |
| `auth.recover.body` | Escribe tu correo y te enviamos un enlace para crear una contraseña nueva. | Enter your email and we'll send you a link to set a new password. | S-AUTH-02 |
| `auth.recover.submit` | Enviar enlace | Send link | S-AUTH-02 |
| `auth.recover.sent` | Si ese correo tiene una cuenta, te enviamos un enlace. Vence en 30 minutos. | If that email has an account, we've sent a link. It expires in 30 minutes. | S-AUTH-02 |
| `auth.recover.back` | Volver a la entrada | Back to log in | S-AUTH-02 |
| `auth.reset.title` | Contraseña nueva | New password | S-AUTH-03 |
| `auth.reset.password` | Contraseña nueva | New password | S-AUTH-03 |
| `auth.reset.sessions` | Al guardarla, se cerrará la sesión en todos tus dispositivos. | When you save it, you'll be logged out on all your devices. | S-AUTH-03 |
| `auth.reset.submit` | Guardar contraseña | Save password | S-AUTH-03 |
| `auth.reset.done` | Contraseña guardada. Entra con la nueva. | Password saved. Log in with the new one. | S-AUTH-01, after S-AUTH-03 |
| `auth.reset.link_invalid` | Este enlace venció o ya se usó. Pide uno nuevo. | This link has expired or was already used. Ask for a new one. | S-AUTH-03 |
| `auth.reset.request_link` | Pedir otro enlace | Get another link | S-AUTH-03 |
| `auth.onboarding.checking` | Revisando la invitación | Checking the invitation | S-AUTH-04 |
| `auth.onboarding.title` | Crear tu cuenta | Set up your account | S-AUTH-04 |
| `auth.onboarding.email_hint` | Es el correo de tu invitación y no se puede cambiar aquí. | This is the email you were invited with. It can't be changed here. | S-AUTH-04 |
| `auth.onboarding.name` | Tu nombre | Your name | S-AUTH-04 |
| `auth.onboarding.name_hint` | Así lo verá tu pareja. | This is how your partner will see it. | S-AUTH-04 |
| `auth.onboarding.birth_date` | Tu fecha de nacimiento | Your birth date | S-AUTH-04 |
| `auth.onboarding.birth_date_hint` | Sirve para recordarle a tu pareja tu cumpleaños. Después solo la corrige quien administra la app. | It's used to remind your partner of your birthday. Only the app's admin can correct it later. | S-AUTH-04 |
| `auth.onboarding.relationship_start` | Fecha de inicio de la relación | Start date of the relationship | S-AUTH-04, first to join |
| `auth.onboarding.relationship_start_hint` | Desde ella se cuentan los días compartidos. Después solo la corrige quien administra la app. | Your days together are counted from it. Only the app's admin can correct it later. | S-AUTH-04, first to join |
| `auth.onboarding.accept` | Acepto la política de privacidad y los términos. | I accept the privacy policy and the terms. | S-AUTH-04, with the two links under it |
| `auth.onboarding.accept_required` | Para crear tu cuenta, acepta la política de privacidad y los términos. | To set up your account, accept the privacy policy and the terms. | S-AUTH-04 |
| `auth.onboarding.submit` | Crear cuenta | Create account | S-AUTH-04 |
| `auth.onboarding.link_invalid` | Este enlace no funciona o ya se usó. Si ya tienes una cuenta, entra. Si no, pide otra invitación a quien te invitó. | This link doesn't work or was already used. If you already have an account, log in. If not, ask whoever invited you for another invitation. | S-AUTH-04, `not_found` |

The other ways an invitation can fail use `errors.invite_expired`, `errors.invite_revoked`, `errors.couple_full`,
`errors.couple_archived` and `errors.email_already_in_couple`.

### 3.5 Home

| Key | es | en | Where |
|-----|----|----|-------|
| `home.header.names` | {a} y {b} | {a} and {b} | S-HOME-01 |
| `home.header.names_e` | {a} e {b} | {a} and {b} | S-HOME-01, by the rule of UX-001-A §7 |
| `home.header.days_one` | {count} día compartido | {count} day together | S-HOME-01 |
| `home.header.days_other` | {count} días compartidos | {count} days together | S-HOME-01 |
| `home.timeline.title` | Con estrella | Starred | S-HOME-01 |
| `home.timeline.starred_by` | Estrella de {name}, {date} | Starred by {name}, {date} | S-HOME-01 |
| `home.timeline.empty` | Lo que marquen con estrella aparece aquí. | What either of you stars shows up here. | S-HOME-01 |

### 3.6 Cards

| Key | es | en | Where |
|-----|----|----|-------|
| `cards.today.new_one` | Hay una carta nueva para hoy. | There's a new card for today. | S-CARD-01 |
| `cards.today.new_other` | Hay {count} cartas nuevas para hoy. | There are {count} new cards for today. | S-CARD-01 |
| `cards.today.none` | Hoy no hay carta nueva. Esta es del {date}. | No new card today. This one is from {date}. | S-CARD-01 |
| `cards.today.empty` | Todavía no hay cartas publicadas. La primera puede ser tuya. | No cards published yet. The first one can be yours. | S-CARD-01 |
| `cards.today.written` | Escrita el {date} | Written on {date} | S-CARD-01, S-CARD-02 |
| `cards.today.position` | {current} de {total} | {current} of {total} | S-CARD-01 |
| `cards.today.previous` | Carta anterior | Previous card | S-CARD-01 |
| `cards.today.next` | Carta siguiente | Next card | S-CARD-01 |
| `cards.today.on_the_way_one` | {name} tiene {count} carta en camino. | {name} has {count} card on the way. | S-CARD-01 |
| `cards.today.on_the_way_other` | {name} tiene {count} cartas en camino. | {name} has {count} cards on the way. | S-CARD-01 |
| `cards.mine.title` | Mis cartas | My cards | S-CARD-01, S-CARD-02 |
| `cards.mine.tab_mine` | Mías | Mine | S-CARD-02 |
| `cards.mine.tab_partner` | De {name} | From {name} | S-CARD-02 |
| `cards.mine.tab_partner_alone` | De tu pareja | From your partner | S-CARD-02 |
| `cards.mine.empty` | Aún no has escrito cartas. | You haven't written any cards yet. | S-CARD-02 |
| `cards.mine.empty_partner` | Las cartas publicadas de {name} aparecen aquí. | {name}'s published cards show up here. | S-CARD-02 |
| `cards.mine.empty_partner_alone` | Las cartas publicadas de tu pareja aparecerán aquí. | Your partner's published cards will show up here. | S-CARD-02 |
| `cards.mine.scheduled` | Programada | Scheduled | S-CARD-02 |
| `cards.mine.published` | Publicada | Published | S-CARD-02 |
| `cards.mine.scheduled_for` | Programada para el {date}, {time} | Scheduled for {date}, {time} | S-CARD-02 |
| `cards.mine.published_on` | Publicada el {date} | Published on {date} | S-CARD-02 |
| `cards.form.title_new` | Escribir carta | Write card | S-CARD-01, S-CARD-02, S-CARD-03 |
| `cards.form.title_edit` | Editar carta | Edit card | S-CARD-03 |
| `cards.form.body` | Tu carta | Your card | S-CARD-03 |
| `cards.form.when` | Cuándo se publica | When it's published | S-CARD-03 |
| `cards.form.publish_now` | Publicar ahora | Publish now | S-CARD-03 |
| `cards.form.schedule` | Programar | Schedule | S-CARD-03 |
| `cards.form.date` | Fecha | Date | S-CARD-03 |
| `cards.form.time` | Hora | Time | S-CARD-03 |
| `cards.form.timezone` | Hora de {timezone} | {timezone} time | S-CARD-03, when the device has another time zone |
| `cards.form.past_time` | Esa hora ya pasó. La carta se publicará al guardarla. | That time has passed. The card will be published when you save it. | S-CARD-03 (DEC-052) |
| `cards.form.read_only` | Una carta publicada ya no se puede cambiar. | A published card can't be changed. | S-CARD-03 |
| `cards.form.offline_now` | Sin conexión. La carta se publicará cuando se envíe. | You're offline. The card will be published when it's sent. | S-CARD-03 (DEC-052) |
| `cards.form.alone` | Tu pareja podrá leerla cuando entre. | Your partner can read it once they join. | S-CARD-03 |
| `cards.form.submit_now` | Publicar carta | Publish card | S-CARD-03 |
| `cards.form.submit_scheduled` | Programar carta | Schedule card | S-CARD-03 |
| `cards.form.submit_edit` | Guardar carta | Save card | S-CARD-03 |
| `cards.form.saved` | Carta guardada. | Card saved. | S-CARD-02 |
| `cards.form.saved_local` | Guardada en este dispositivo. Se enviará cuando haya conexión. | Saved on this device. It will send when you're online. | S-CARD-02, ST-WAIT |
| `cards.delete.title` | ¿Borrar esta carta? | Delete this card? | S-CARD-02 |
| `cards.delete.body` | No se publicará y el texto se perderá. | It won't be published and the text will be lost. | S-CARD-02 |
| `cards.delete.confirm` | Borrar carta | Delete card | S-CARD-02 |

### 3.7 Memories

| Key | es | en | Where |
|-----|----|----|-------|
| `memories.album.pause` | Pausar álbum | Pause album | S-MEM-01 |
| `memories.album.resume` | Reanudar álbum | Resume album | S-MEM-01 |
| `memories.album.previous` | Recuerdo anterior | Previous memory | S-MEM-01 |
| `memories.album.next` | Recuerdo siguiente | Next memory | S-MEM-01 |
| `memories.album.show_story` | Ver historia | Show story | S-MEM-01 |
| `memories.album.hide_story` | Ocultar historia | Hide story | S-MEM-01 |
| `memories.album.play_song` | Reproducir {title} | Play {title} | S-MEM-01, S-MEM-02 |
| `memories.album.pause_song` | Pausar {title} | Pause {title} | S-MEM-01, S-MEM-02 |
| `memories.album.play_video` | Reproducir video | Play video | S-MEM-01, S-MEM-02 |
| `memories.album.show_list` | Ver lista | View list | S-MEM-01 |
| `memories.album.empty` | El álbum empieza con el primer recuerdo. | The album starts with the first memory. | S-MEM-01, S-MEM-03 |
| `memories.photo.failed` | Esta foto no cargó. | This photo didn't load. | S-MEM-01, S-MEM-02 |
| `memories.photo.processing` | La foto se está procesando. | The photo is being processed. | S-MEM-02, S-MEM-03, partner |
| `memories.photo.unavailable` | La foto no está disponible. | The photo isn't available. | S-MEM-02, S-MEM-03, partner |
| `memories.video.failed` | Este video no cargó. | This video didn't load. | S-MEM-01, S-MEM-02 |
| `memories.video.processing` | El video se está procesando. | The video is being processed. | S-MEM-02, S-MEM-03, partner |
| `memories.video.unavailable` | El video no está disponible. | The video isn't available. | S-MEM-02, S-MEM-03, partner |
| `memories.file.rejected` | No se aceptó el archivo. | The file wasn't accepted. | S-MEM-02, S-MEM-03, author. The reason goes under it: §5 |
| `memories.file.change` | Cambiar archivo | Change file | S-MEM-02 |
| `memories.detail.story` | Historia | Story | S-MEM-02 |
| `memories.detail.song` | Canción | Song | S-MEM-02 |
| `memories.detail.place` | Lugar | Place | S-MEM-02 |
| `memories.list.title` | Lista de recuerdos | Memory list | S-MEM-03 |
| `memories.form.title_new` | Nuevo recuerdo | New memory | S-MEM-01, S-MEM-03, S-MEM-04 |
| `memories.form.title_edit` | Editar recuerdo | Edit memory | S-MEM-04 |
| `memories.form.media` | Foto o video | Photo or video | S-MEM-04 |
| `memories.form.from_device` | De este dispositivo | From this device | S-MEM-04 |
| `memories.form.from_link` | De un enlace | From a link | S-MEM-04 |
| `memories.form.choose_file` | Elegir archivo | Choose file | S-MEM-04 |
| `memories.form.file_hint` | Fotos JPEG, PNG o WebP de hasta {photo_mb} MB. Videos MP4 o MOV de hasta {video_mb} MB. | JPEG, PNG or WebP photos up to {photo_mb} MB. MP4 or MOV videos up to {video_mb} MB. | S-MEM-04 |
| `memories.form.link` | Enlace | Link | S-MEM-04 |
| `memories.form.link_hint` | Debe empezar por https:// | It must start with https:// | S-MEM-04 |
| `memories.form.media_required` | Elige una foto o un video, o escribe un enlace. | Choose a photo or a video, or enter a link. | S-MEM-04 |
| `memories.form.type_not_accepted` | Este tipo de archivo no se acepta. Usa JPEG, PNG, WebP, MP4 o MOV. | This type of file isn't accepted. Use JPEG, PNG, WebP, MP4 or MOV. | S-MEM-04 |
| `memories.form.date` | Fecha | Date | S-MEM-04 |
| `memories.form.date_required` | Elige la fecha del recuerdo. | Choose the date of the memory. | S-MEM-04 |
| `memories.form.story` | Historia | Story | S-MEM-04 |
| `memories.form.song` | Canción | Song | S-MEM-04 |
| `memories.form.song_none` | Sin canción | No song | S-MEM-04 |
| `memories.form.place` | Lugar | Place | S-MEM-04 |
| `memories.form.place_none` | Sin lugar | No place | S-MEM-04 |
| `memories.form.submit` | Guardar recuerdo | Save memory | S-MEM-04 |
| `memories.form.saved` | Recuerdo guardado. | Memory saved. | S-MEM-03 |
| `memories.form.saved_local` | Guardado en este dispositivo. Se enviará cuando haya conexión. | Saved on this device. It will send when you're online. | S-MEM-03, ST-WAIT |
| `memories.place.title` | Elegir lugar | Choose place | S-MEM-04, S-MEM-05 |
| `memories.place.new` | Lugar nuevo | New place | S-MEM-05 |
| `memories.place.submit` | Usar este lugar | Use this place | S-MEM-05 |
| `memories.delete.title` | ¿Borrar este recuerdo? | Delete this memory? | S-MEM-02, S-MEM-03 |
| `memories.delete.body` | {name} también dejará de verlo. | {name} won't see it anymore either. | S-MEM-02, S-MEM-03 |
| `memories.delete.confirm` | Borrar recuerdo | Delete memory | S-MEM-02, S-MEM-03 |

### 3.8 Songs

| Key | es | en | Where |
|-----|----|----|-------|
| `songs.player.play` | Reproducir | Play | S-SONG-01, small bar |
| `songs.player.pause` | Pausar | Pause | S-SONG-01, small bar |
| `songs.player.previous` | Canción anterior | Previous song | S-SONG-01 |
| `songs.player.next` | Canción siguiente | Next song | S-SONG-01 |
| `songs.player.progress` | Avance de la canción | Song progress | S-SONG-01, screen readers |
| `songs.player.close` | Cerrar reproductor | Close player | Small bar (candidate DEC-111) |
| `songs.player.waiting` | La siguiente canción está en {provider}. Reprodúcela desde aquí. | The next song is on {provider}. Play it from here. | S-SONG-01, over the player of Spotify or YouTube (candidate DEC-105) |
| `songs.player.memories` | Recuerdos con esta canción | Memories with this song | S-SONG-01 |
| `songs.player.failed` | Esta canción no cargó. | This song didn't load. | S-SONG-01 |
| `songs.list.title` | Todas las canciones | All songs | S-SONG-01 |
| `songs.list.empty` | Aún no hay canciones. | No songs yet. | S-SONG-01 |
| `songs.form.title_new` | Agregar canción | Add song | S-SONG-01, S-SONG-02 |
| `songs.form.title_edit` | Editar canción | Edit song | S-SONG-02 |
| `songs.form.source` | Origen | Source | S-SONG-02 |
| `songs.form.source_file` | Archivo | File | S-SONG-02 |
| `songs.form.source_link` | Enlace de audio | Audio link | S-SONG-02 |
| `songs.form.source_spotify` | Spotify | Spotify | S-SONG-02 |
| `songs.form.source_youtube` | YouTube | YouTube | S-SONG-02 |
| `songs.form.choose_file` | Elegir archivo | Choose file | S-SONG-02 |
| `songs.form.file_hint` | Audio MP3 o M4A de hasta {audio_mb} MB. | MP3 or M4A audio up to {audio_mb} MB. | S-SONG-02 |
| `songs.form.link` | Enlace | Link | S-SONG-02 |
| `songs.form.link_hint` | Debe empezar por https:// | It must start with https:// | S-SONG-02 |
| `songs.form.spotify_hint` | El enlace de una canción o de una lista. | The link of a song or a playlist. | S-SONG-02 |
| `songs.form.youtube_hint` | El enlace de un video. | The link of a video. | S-SONG-02 |
| `songs.form.source_required` | Elige un archivo o escribe un enlace. | Choose a file or enter a link. | S-SONG-02 |
| `songs.form.type_not_accepted` | Este tipo de archivo no se acepta. Usa MP3 o M4A. | This type of file isn't accepted. Use MP3 or M4A. | S-SONG-02 |
| `songs.form.title` | Título | Title | S-SONG-02 |
| `songs.form.title_required` | Escribe un título. | Enter a title. | S-SONG-02 |
| `songs.form.note` | Nota | Note | S-SONG-02 |
| `songs.form.memories` | Recuerdos con esta canción | Memories with this song | S-SONG-02 |
| `songs.form.memories_hint` | Para quitar un recuerdo, edita ese recuerdo. | To remove a memory, edit that memory. | S-SONG-02 (DEC-073) |
| `songs.form.choose_memories` | Elegir recuerdos | Choose memories | S-SONG-02 |
| `songs.form.submit` | Guardar canción | Save song | S-SONG-02 |
| `songs.form.saved` | Canción guardada. | Song saved. | S-SONG-01 |
| `songs.form.saved_local` | Guardada en este dispositivo. Se enviará cuando haya conexión. | Saved on this device. It will send when you're online. | S-SONG-01, ST-WAIT |
| `songs.file.rejected` | No se aceptó el archivo. | The file wasn't accepted. | S-SONG-01, author. The reason goes under it: §5 |
| `songs.delete.title` | ¿Borrar esta canción? | Delete this song? | S-SONG-01 |
| `songs.delete.body` | Los recuerdos se quedan, sin canción. | The memories stay, without a song. | S-SONG-01 (DEC-077) |
| `songs.delete.confirm` | Borrar canción | Delete song | S-SONG-01 |

### 3.9 Places

| Key | es | en | Where |
|-----|----|----|-------|
| `places.map.label` | Mapa de nuestros lugares | Map of our places | S-PLACE-01, screen readers |
| `places.map.pin` | Ver {place} | View {place} | S-PLACE-01 |
| `places.map.credit` | © OpenStreetMap | © OpenStreetMap | Every map |
| `places.map.failed` | El mapa no cargó. | The map didn't load. | S-PLACE-01, S-PLACE-02, S-PLACE-03, S-MEM-05 |
| `places.map.offline` | El mapa necesita conexión. | The map needs a connection. | The same |
| `places.list.empty` | Aún no hay lugares. | No places yet. | S-PLACE-01 |
| `places.list.memories_one` | {count} recuerdo | {count} memory | S-PLACE-01 |
| `places.list.memories_other` | {count} recuerdos | {count} memories | S-PLACE-01 |
| `places.detail.memories` | Recuerdos en este lugar | Memories from this place | S-PLACE-02 |
| `places.detail.empty` | Este lugar todavía no tiene recuerdos. | This place has no memories yet. | S-PLACE-02 |
| `places.form.title_new` | Agregar lugar | Add place | S-PLACE-01, S-PLACE-03 |
| `places.form.title_edit` | Editar lugar | Edit place | S-PLACE-03 |
| `places.form.name` | Nombre | Name | S-PLACE-03, S-MEM-05 |
| `places.form.name_required` | Escribe un nombre para el lugar. | Enter a name for the place. | S-PLACE-03, S-MEM-05 |
| `places.form.description` | Descripción | Description | S-PLACE-03 |
| `places.form.pin` | Punto en el mapa | Pin on the map | S-PLACE-03, S-MEM-05 |
| `places.form.pin_hint` | Toca el mapa para poner el punto. Otro toque lo mueve. También puedes escribir las coordenadas. | Tap the map to set the pin. Tap again to move it. You can also enter the coordinates. | S-PLACE-03, S-MEM-05 |
| `places.form.pin_hint_no_map` | Escribe las coordenadas del lugar. | Enter the coordinates of the place. | S-PLACE-03, S-MEM-05, with no map |
| `places.form.pin_required` | Marca el punto en el mapa o escribe las coordenadas. | Set the pin on the map or enter the coordinates. | S-PLACE-03, S-MEM-05 |
| `places.form.latitude` | Latitud | Latitude | S-PLACE-03, S-MEM-05 |
| `places.form.latitude_range` | La latitud va de -90 a 90. | Latitude goes from -90 to 90. | S-PLACE-03, S-MEM-05 |
| `places.form.longitude` | Longitud | Longitude | S-PLACE-03, S-MEM-05 |
| `places.form.longitude_range` | La longitud va de -180 a 180. | Longitude goes from -180 to 180. | S-PLACE-03, S-MEM-05 |
| `places.form.submit` | Guardar lugar | Save place | S-PLACE-03 |
| `places.form.saved` | Lugar guardado. | Place saved. | S-PLACE-02 |
| `places.form.saved_local` | Guardado en este dispositivo. Se enviará cuando haya conexión. | Saved on this device. It will send when you're online. | S-PLACE-02, ST-WAIT |
| `places.delete.title` | ¿Borrar este lugar? | Delete this place? | S-PLACE-02 |
| `places.delete.body` | Los recuerdos se quedan, sin lugar. | The memories stay, without a place. | S-PLACE-02 |
| `places.delete.confirm` | Borrar lugar | Delete place | S-PLACE-02 |

### 3.10 Diary

| Key | es | en | Where |
|-----|----|----|-------|
| `diary.list.empty` | El diario está en blanco. | The diary is blank. | S-NOTE-01 |
| `diary.note.shared` | Compartida | Shared | S-NOTE-02, S-NOTE-03 |
| `diary.note.private` | Solo para mí | Only me | S-NOTE-01, S-NOTE-02, S-NOTE-03 |
| `diary.form.title_new` | Escribir nota | Write note | S-NOTE-01, S-NOTE-03 |
| `diary.form.title_edit` | Editar nota | Edit note | S-NOTE-03 |
| `diary.form.body` | Tu nota | Your note | S-NOTE-03 |
| `diary.form.visibility` | Quién puede verla | Who can see it | S-NOTE-03 |
| `diary.form.shared_hint` | {name} también puede leerla. | {name} can read it too. | S-NOTE-03 |
| `diary.form.shared_hint_alone` | Tu pareja podrá leerla cuando entre. | Your partner can read it once they join. | S-NOTE-03 |
| `diary.form.private_hint` | {name} no la verá ni sabrá que existe. | {name} won't see it or know it exists. | S-NOTE-03 (DEC-014) |
| `diary.form.private_hint_alone` | Tu pareja no la verá ni sabrá que existe. | Your partner won't see it or know it exists. | S-NOTE-03 (DEC-014) |
| `diary.form.make_private` | {name} dejará de verla, también en sus favoritos. | {name} won't see it anymore, not even in their favorites. | S-NOTE-03 (REQ-F-FAV-04) |
| `diary.form.submit` | Guardar nota | Save note | S-NOTE-03 |
| `diary.form.saved` | Nota guardada. | Note saved. | S-NOTE-02 |
| `diary.form.saved_local` | Guardada en este dispositivo. Se enviará cuando haya conexión. | Saved on this device. It will send when you're online. | S-NOTE-02, ST-WAIT |
| `diary.delete.title` | ¿Borrar esta nota? | Delete this note? | S-NOTE-02 |
| `diary.delete.body_shared` | {name} también dejará de verla. | {name} won't see it anymore either. | S-NOTE-02 |
| `diary.delete.confirm` | Borrar nota | Delete note | S-NOTE-02 |

### 3.11 Favorites

| Key | es | en | Where |
|-----|----|----|-------|
| `favorites.list.empty` | Lo que marques con estrella queda aquí. | What you star stays here. | S-FAV-01 |
| `favorites.filter.label` | Mostrar | Show | S-FAV-01, screen readers |
| `favorites.filter.all` | Todos | All | S-FAV-01 |
| `favorites.filter.memories` | Recuerdos | Memories | S-FAV-01 |
| `favorites.filter.songs` | Canciones | Songs | S-FAV-01 |
| `favorites.filter.places` | Lugares | Places | S-FAV-01 |
| `favorites.filter.notes` | Notas | Notes | S-FAV-01 |
| `favorites.filter.empty_memories` | No hay recuerdos en tus favoritos. | There are no memories in your favorites. | S-FAV-01 |
| `favorites.filter.empty_songs` | No hay canciones en tus favoritos. | There are no songs in your favorites. | S-FAV-01 |
| `favorites.filter.empty_places` | No hay lugares en tus favoritos. | There are no places in your favorites. | S-FAV-01 |
| `favorites.filter.empty_notes` | No hay notas en tus favoritos. | There are no notes in your favorites. | S-FAV-01 |

### 3.12 Account and notifications

| Key | es | en | Where |
|-----|----|----|-------|
| `account.profile.change_photo` | Cambiar foto | Change photo | S-ACC-01 |
| `account.profile.photo_hint` | JPEG, PNG o WebP de hasta {photo_mb} MB. | JPEG, PNG or WebP up to {photo_mb} MB. | S-ACC-01 |
| `account.profile.photo_rejected` | No se aceptó la foto. | The photo wasn't accepted. | S-ACC-01. The reason goes under it: §5 |
| `account.profile.name` | Nombre | Name | S-ACC-01 |
| `account.profile.save_name` | Guardar nombre | Save name | S-ACC-01 |
| `account.profile.name_saved` | Nombre guardado. | Name saved. | S-ACC-01 |
| `account.profile.birth_date` | Fecha de nacimiento | Birth date | S-ACC-01 |
| `account.profile.birth_date_hint` | Para corregirla, escribe a quien administra la app. | To correct it, write to the app's admin. | S-ACC-01 |
| `account.profile.language` | Idioma | Language | S-ACC-01 |
| `account.profile.language_es` | Español | Español | S-ACC-01 |
| `account.profile.language_en` | English | English | S-ACC-01 |
| `account.profile.log_out` | Cerrar sesión | Log out | S-ACC-01 |
| `account.logout.sending` | Enviando tus cambios: {done} de {total} | Sending your changes: {done} of {total} | S-ACC-01 |
| `account.logout.title_one` | Se perdería {count} cambio | {count} change would be lost | S-ACC-01 |
| `account.logout.title_other` | Se perderían {count} cambios | {count} changes would be lost | S-ACC-01 |
| `account.logout.body` | No se pudo guardar todo. Si cierras la sesión ahora, no podrás recuperar lo que falta. | Not everything could be saved. If you log out now, you won't be able to get the rest back. | S-ACC-01 |
| `account.logout.stay` | Quedarme | Stay | S-ACC-01, main button |
| `account.logout.confirm_one` | Cerrar y perderlo | Log out and lose it | S-ACC-01 |
| `account.logout.confirm_other` | Cerrar y perderlos | Log out and lose them | S-ACC-01 |
| `account.password.title` | Cambiar contraseña | Change password | S-ACC-01, S-ACC-02 |
| `account.password.current` | Contraseña actual | Current password | S-ACC-02 |
| `account.password.new` | Contraseña nueva | New password | S-ACC-02 |
| `account.password.sessions` | Se cerrará la sesión en tus otros dispositivos. | You'll be logged out on your other devices. | S-ACC-02 |
| `account.password.submit` | Guardar contraseña | Save password | S-ACC-02 |
| `account.password.saved` | Contraseña guardada. | Password saved. | S-ACC-01 |
| `account.notifications.title` | Notificaciones | Notifications | S-ACC-01, S-ACC-03 |
| `account.notifications.device_on` | Este dispositivo recibe notificaciones. | This device gets notifications. | S-ACC-03 |
| `account.notifications.device_off` | Este dispositivo no recibe notificaciones. | This device doesn't get notifications. | S-ACC-03 |
| `account.notifications.card` | Carta del día | Card of the day | S-ACC-03 |
| `account.notifications.anniversary` | Aniversario | Anniversary | S-ACC-03 |
| `account.notifications.birthday` | Cumpleaños de tu pareja | Your partner's birthday | S-ACC-03 |
| `account.push.title` | Activar notificaciones | Turn on notifications | S-ACC-03, S-ACC-04 |
| `account.push.body` | Te avisaremos cuando tengas una carta, en su aniversario y en el cumpleaños de tu pareja. | We'll let you know when you have a card, on your anniversary and on your partner's birthday. | S-ACC-04 |
| `account.push.privacy` | Los avisos nunca muestran lo que ustedes escriben. | Notifications never show what the two of you write. | S-ACC-04 (REQ-F-NOTIF-05) |
| `account.push.confirm` | Activar | Turn on | S-ACC-04 |
| `account.push.later` | Ahora no | Not now | S-ACC-04 |
| `account.push.denied_web` | Las notificaciones están bloqueadas. Permítelas para CherryLove en los ajustes del navegador. | Notifications are blocked. Allow them for CherryLove in your browser settings. | S-ACC-04 |
| `account.push.denied_mobile` | Las notificaciones están bloqueadas. Permítelas para CherryLove en los ajustes del teléfono. | Notifications are blocked. Allow them for CherryLove in your phone settings. | S-ACC-04 |
| `account.push.unsupported` | Este navegador no admite notificaciones. | This browser doesn't support notifications. | S-ACC-04 |

### 3.13 Sync

| Key | es | en | Where |
|-----|----|----|-------|
| `sync.indicator.offline` | Sin conexión | Offline | Indicator, ST-OFF-READ |
| `sync.indicator.pending_one` | {count} cambio por enviar | {count} change waiting to send | Indicator |
| `sync.indicator.pending_other` | {count} cambios por enviar | {count} changes waiting to send | Indicator |
| `sync.indicator.synced` | Todo guardado | All saved | Indicator |
| `sync.indicator.rejected_one` | {count} cambio no se guardó | {count} change wasn't saved | Indicator |
| `sync.indicator.rejected_other` | {count} cambios no se guardaron | {count} changes weren't saved | Indicator |
| `sync.item.waiting` | Por enviar | Waiting to send | ST-WAIT |
| `sync.item.uploading` | Subiendo archivo: {percent} | Uploading file: {percent} | ST-WAIT, S-SYNC-01 |
| `sync.item.rejected` | No se guardó el cambio. | The change wasn't saved. | ST-REJ. The reason goes under it: `errors.<code>` |
| `sync.item.overwrote_newer` | Este cambio reemplazó uno más reciente que hiciste en otro dispositivo. | This change replaced a newer one you made on another device. | Own items |
| `sync.list.title` | Cambios por enviar | Changes waiting to send | S-SYNC-01 |
| `sync.list.empty` | Todo guardado. | All saved. | S-SYNC-01 |
| `sync.list.offline` | Sin conexión. Se enviarán cuando vuelva. | Offline. They'll send when you're back online. | S-SYNC-01 |
| `sync.list.rejected` | No se guardaron | Not saved | S-SYNC-01, first group |
| `sync.list.waiting` | Por enviar | Waiting to send | S-SYNC-01, second group |
| `sync.entry.card_create` | Carta nueva | New card | S-SYNC-01 |
| `sync.entry.card_update` | Cambios en una carta | Changes to a card | S-SYNC-01 |
| `sync.entry.card_delete` | Borrar una carta | Delete a card | S-SYNC-01 |
| `sync.entry.memory_create` | Recuerdo nuevo | New memory | S-SYNC-01 |
| `sync.entry.memory_update` | Cambios en un recuerdo | Changes to a memory | S-SYNC-01 |
| `sync.entry.memory_delete` | Borrar un recuerdo | Delete a memory | S-SYNC-01 |
| `sync.entry.song_create` | Canción nueva | New song | S-SYNC-01 |
| `sync.entry.song_update` | Cambios en una canción | Changes to a song | S-SYNC-01 |
| `sync.entry.song_delete` | Borrar una canción | Delete a song | S-SYNC-01 |
| `sync.entry.place_create` | Lugar nuevo | New place | S-SYNC-01 |
| `sync.entry.place_update` | Cambios en un lugar | Changes to a place | S-SYNC-01 |
| `sync.entry.place_delete` | Borrar un lugar | Delete a place | S-SYNC-01 |
| `sync.entry.note_create` | Nota nueva | New note | S-SYNC-01 |
| `sync.entry.note_update` | Cambios en una nota | Changes to a note | S-SYNC-01 |
| `sync.entry.note_delete` | Borrar una nota | Delete a note | S-SYNC-01 |
| `sync.entry.star_add` | Marcar con estrella | Add a star | S-SYNC-01 |
| `sync.entry.star_remove` | Quitar una estrella | Remove a star | S-SYNC-01 |
| `sync.rejected.edit` | Editar y enviar de nuevo | Edit and send again | S-SYNC-01 |
| `sync.rejected.create` | Crear con este texto | Create with this text | S-SYNC-01 |
| `sync.rejected.dismiss` | Quitar aviso | Dismiss notice | S-SYNC-01 |
| `sync.rejected.discard` | Descartar | Discard | S-SYNC-01 |
| `sync.discard.title` | ¿Descartar este cambio? | Discard this change? | S-SYNC-01 |
| `sync.discard.body` | Lo que escribiste se perderá. | What you wrote will be lost. | S-SYNC-01 |
| `sync.discard.keep` | Conservar | Keep | S-SYNC-01 |
| `sync.discard.confirm` | Descartar | Discard | S-SYNC-01 |

## 4. Errors by code

One text for each code of the contract, used on a screen and under "No se guardó el cambio.". A code the app does not know
uses `errors.internal_error` (ADR-010 §5).

### 4.1 `errors.<code>` (`ErrorCode`, 22)

| Key | es | en | Where |
|-----|----|----|-------|
| `errors.validation_failed` | Hay un dato que no es válido. Revísalo y envíalo de nuevo. | Something here isn't valid. Check it and send it again. | ST-FIELD, ST-REJ |
| `errors.not_authenticated` | Para ver esto, entra a tu cuenta. | Log in to your account to see this. | ST-LOGIN |
| `errors.token_expired` | Tu sesión terminó. Entra de nuevo. | Your session ended. Log in again. | ST-LOGIN |
| `errors.invalid_credentials` | El correo y la contraseña no coinciden. | That email and password don't match. | S-AUTH-01 |
| `errors.not_author` | Solo puede cambiarlo quien lo creó. | Only the person who created it can change it. | ST-REJ |
| `errors.client_header_required` | No pudimos completar esto. Vuelve a cargar la app e inténtalo de nuevo. | We couldn't complete this. Reload the app and try again. | ST-ERR |
| `errors.not_found` | Esto ya no está disponible. | This isn't available anymore. | ST-GONE, ST-REJ |
| `errors.card_already_published` | Esta carta ya se publicó y solo se puede leer. | This card is already published and is now read-only. | S-CARD-02, ST-REJ |
| `errors.quota_exceeded` | No hay espacio para este archivo. Prueba con uno más pequeño. | There's no room for this file. Try a smaller one. | S-MEM-04, S-SONG-02, ST-REJ |
| `errors.file_too_large` | El archivo pesa más de {max_mb} MB. Prueba con uno más pequeño. | The file is larger than {max_mb} MB. Try a smaller one. | S-MEM-04, S-SONG-02, S-ACC-01, ST-REJ |
| `errors.media_rejected` | No se puede usar este archivo. Prueba con otro. | This file can't be used. Try another one. | S-MEM-04, S-SONG-02, ST-REJ, with no known rejection code |
| `errors.invite_expired` | Esta invitación venció. Pide una nueva a quien te invitó. | This invitation has expired. Ask whoever invited you for a new one. | S-AUTH-04 |
| `errors.invite_revoked` | Esta invitación se canceló. Pregunta a quien te invitó. | This invitation was canceled. Ask whoever invited you. | S-AUTH-04 |
| `errors.email_already_in_couple` | Este correo ya está en otro espacio de CherryLove. Pregunta a quien te invitó. | This email is already in another CherryLove space. Ask whoever invited you. | S-AUTH-04 |
| `errors.couple_full` | Esta invitación ya tiene una cuenta. Entra con tu correo y tu contraseña. | This invitation already has an account. Log in with your email and password. | S-AUTH-04 |
| `errors.couple_archived` | Este espacio está cerrado. | This space is closed. | S-AUTH-01, S-AUTH-04 |
| `errors.already_favorited` | Esto ya tiene tu estrella. | This already has your star. | ST-REJ |
| `errors.cursor_expired` | Estamos descargando todo de nuevo. Lo que escribiste sigue aquí. | We're downloading everything again. What you wrote is still here. | Indicator, UX-001-D §6.1 |
| `errors.entity_deleted` | Esto se borró y ya no admite cambios. | This was deleted and can't be changed anymore. | ST-GONE, ST-REJ |
| `errors.rate_limited` | Demasiados intentos. Prueba de nuevo en {minutes} min. | Too many attempts. Try again in {minutes} min. | ST-LIMIT |
| `errors.internal_error` | Algo falló de nuestro lado. Inténtalo de nuevo. Si sigue igual, comparte este código: {request_id}. | Something went wrong on our side. Try again. If it keeps happening, share this code: {request_id}. | ST-ERR |
| `errors.service_unavailable` | CherryLove no está disponible en este momento. Inténtalo de nuevo en unos minutos. | CherryLove isn't available right now. Try again in a few minutes. | ST-ERR |

### 4.2 `validation.<code>` (`FieldErrorCode`, 22)

These texts have **no params**: the API does not send the limit with every field error, and a text with a hole is worse than
one with no number. The limit is always on the screen, in the hint or in the counter. When a table of §3 has its own text for
a field (`…_required`, `…_range`, `common.password.too_short`), the client uses that one.

| Key | es | en | Where |
|-----|----|----|-------|
| `validation.required` | Falta este dato. | This is missing. | ST-FIELD |
| `validation.null_not_allowed` | Este dato no puede quedar vacío. | This can't be empty. | ST-FIELD |
| `validation.invalid_type` | Este dato no es del tipo esperado. Escríbelo de nuevo. | This isn't the kind of value we expect. Enter it again. | ST-FIELD |
| `validation.invalid_format` | Este dato no tiene el formato esperado. Revísalo. | This isn't in the expected format. Check it. | ST-FIELD |
| `validation.invalid_choice` | Elige una de las opciones. | Choose one of the options. | ST-FIELD |
| `validation.too_short` | Está vacío o es muy corto. | It's empty or too short. | ST-FIELD |
| `validation.too_long` | Es más largo de lo que cabe aquí. | It's longer than what fits here. | ST-FIELD |
| `validation.below_minimum` | Es menor que el mínimo. | It's below the minimum. | ST-FIELD |
| `validation.above_maximum` | Es mayor que el máximo. | It's above the maximum. | ST-FIELD |
| `validation.too_few_items` | Elige al menos uno. | Choose at least one. | ST-FIELD |
| `validation.too_many_items` | Son demasiados. Quita algunos. | That's too many. Remove some. | ST-FIELD |
| `validation.not_https` | El enlace debe empezar por https:// | The link must start with https:// | ST-FIELD |
| `validation.invalid_uuid_version` | No pudimos guardar esto. Créalo de nuevo. | We couldn't save this. Create it again. | ST-FIELD, ST-REJ |
| `validation.timestamp_too_far_ahead` | La fecha u hora de este dispositivo está adelantada. Corrígela e inténtalo de nuevo. | The date or time of this device is ahead. Correct it and try again. | ST-FIELD, ST-REJ |
| `validation.exactly_one_required` | Usa un archivo o un enlace, no los dos. | Use a file or a link, not both. | S-MEM-04, S-SONG-02 |
| `validation.invalid_reference` | Lo que elegiste ya no está disponible. Elige otra opción. | What you chose isn't available anymore. Choose another option. | S-MEM-04, S-SONG-02 |
| `validation.invalid_media` | Este archivo no se puede usar aquí. Elige otro. | This file can't be used here. Choose another one. | S-MEM-04, S-SONG-02, S-ACC-01 |
| `validation.unsupported_provider_url` | No reconocemos este enlace. Usa el de una canción o lista de Spotify, o el de un video de YouTube. | We don't recognize this link. Use one from a Spotify song or playlist, or from a YouTube video. | S-SONG-02 |
| `validation.push_host_not_allowed` | No podemos enviar notificaciones a este navegador. Prueba con otro. | We can't send notifications to this browser. Try another one. | S-ACC-04 |
| `validation.incorrect_password` | Esta no es tu contraseña actual. | This isn't your current password. | S-ACC-02 |
| `validation.invalid_token` | Este enlace venció o ya se usó. Pide uno nuevo. | This link has expired or was already used. Ask for a new one. | S-AUTH-03 |
| `validation.invalid_cursor` | No pudimos seguir con la lista. Ábrela de nuevo. | We couldn't continue the list. Open it again. | ST-ERR on a list |

## 5. Rejected files (DEC-068, 5)

They go under `memories.file.rejected`, `songs.file.rejected` or `account.profile.photo_rejected`. The partner never sees them:
they read that the photo or the video is not available.

| Key | es | en | Where |
|-----|----|----|-------|
| `media.rejected.type_mismatch` | El contenido no corresponde a su tipo de archivo. Prueba con otro. | The content doesn't match its file type. Try another one. | S-MEM-02, S-SONG-01, S-ACC-01 |
| `media.rejected.undecodable` | No pudimos abrir el archivo. Puede estar dañado. Prueba con otro. | We couldn't open the file. It may be damaged. Try another one. | The same |
| `media.rejected.size_mismatch` | El archivo no llegó completo. Súbelo de nuevo. | The file didn't arrive complete. Upload it again. | The same |
| `media.rejected.object_missing` | El archivo no llegó. Súbelo de nuevo. | The file didn't arrive. Upload it again. | The same |
| `media.rejected.too_many_pixels` | La imagen tiene demasiada resolución. Prueba con una más pequeña. | The image resolution is too high. Try a smaller one. | S-MEM-02, S-ACC-01 |

## 6. Emails

Plain text. The params are the ones the API already uses: `{link}` and `{name}`. No email names the partner or holds content.

### 6.1 Invitation (REQ-F-AUTH-01, ADR-012 §4)

One email in both languages, Spanish first, because the person has no language yet.

Subject: `Tu invitación a CherryLove · Your CherryLove invitation`

```text
Hola:

Te invitaron a CherryLove, un espacio privado para ti y tu pareja. Abre este enlace para crear tu cuenta:

{link}

El enlace sirve una sola vez y vence en 72 horas. Si vence, pide otro a quien te invitó.
Si no esperabas esta invitación, ignora este correo.

---

Hi,

You've been invited to CherryLove, a private space for you and your partner. Open this link to set up your account:

{link}

The link works once and expires in 72 hours. If it expires, ask whoever invited you for another one.
If you weren't expecting this invitation, ignore this email.
```

### 6.2 Password recovery (REQ-F-AUTH-08)

In the language of the account.

| Key | es | en |
|-----|----|----|
| `email.recovery.subject` | Recupera tu contraseña de CherryLove | Recover your CherryLove password |

```text es
Hola, {name}:

Alguien pidió cambiar la contraseña de tu cuenta de CherryLove. Si fuiste tú, abre este enlace:

{link}

El enlace vence en 30 minutos y sirve una sola vez. Al guardar la contraseña nueva, se cerrará la sesión en todos tus
dispositivos.
Si no lo pediste, ignora este correo: tu contraseña sigue igual.
```

```text en
Hi {name},

Someone asked to change the password of your CherryLove account. If it was you, open this link:

{link}

The link expires in 30 minutes and works once. When you save the new password, you'll be logged out on all your devices.
If you didn't ask for this, ignore this email: your password hasn't changed.
```

## 7. Pushes (REQ-F-NOTIF-01, 02 and 05)

In the language of who receives them. The title is always `CherryLove`. The only data they show is a number of years or the name
of the partner (ADR-013 §5): never the text of a card, its date, or how many there are.

| Key | es | en | Opens |
|-----|----|----|-------|
| `push.card_published.body` | Tu carta de hoy ya está lista 🍒 | Your card for today is ready 🍒 | That card in S-CARD-02 |
| `push.anniversary.body_one` | Hoy es su aniversario: {count} año compartido. | Today is your anniversary: {count} year together. | S-HOME-01 |
| `push.anniversary.body_other` | Hoy es su aniversario: {count} años compartidos. | Today is your anniversary: {count} years together. | S-HOME-01 |
| `push.partner_birthday.body` | Hoy es el cumpleaños de {name}. | It's {name}'s birthday today. | S-HOME-01 |

## 8. Admin views

Only the four custom views of UX-001-C §13. The rest of the admin uses the texts of Django. Staff see metadata only.

| Key | es | en | Where |
|-----|----|----|-------|
| `admin.invites.title` | Pareja e invitaciones | Couple and invites | S-ADM-01 |
| `admin.invites.new` | Nueva pareja | New couple | S-ADM-01 |
| `admin.invites.email_first` | Correo de la primera persona | Email of the first person | S-ADM-01 |
| `admin.invites.email_second` | Correo de la segunda persona | Email of the second person | S-ADM-01 |
| `admin.invites.submit` | Crear pareja y enviar invitaciones | Create couple and send invites | S-ADM-01 |
| `admin.invites.status` | Estado | Status | S-ADM-01 |
| `admin.invites.status_pending` | Pendiente | Pending | S-ADM-01 |
| `admin.invites.status_accepted` | Aceptada | Accepted | S-ADM-01 |
| `admin.invites.status_revoked` | Cancelada | Revoked | S-ADM-01 |
| `admin.invites.status_expired` | Vencida | Expired | S-ADM-01 |
| `admin.invites.sent_at` | Enviada | Sent | S-ADM-01 |
| `admin.invites.expires_at` | Vence | Expires | S-ADM-01 |
| `admin.invites.resend` | Enviar de nuevo | Resend invite | S-ADM-01 |
| `admin.invites.resent` | Invitación enviada de nuevo. El enlace anterior ya no sirve. | Invite sent again. The previous link no longer works. | S-ADM-01 |
| `admin.invites.revoke` | Cancelar invitación | Revoke invite | S-ADM-01 |
| `admin.invites.revoked` | Invitación cancelada. | Invite revoked. | S-ADM-01 |
| `admin.invites.email_invalid` | Escribe un correo válido. | Enter a valid email. | S-ADM-01 |
| `admin.invites.email_repeated` | Los dos correos deben ser distintos. | The two emails must be different. | S-ADM-01 |
| `admin.invites.email_in_couple` | Este correo ya está en una pareja. | This email is already in a couple. | S-ADM-01 |
| `admin.archive.title` | Archivar pareja | Archive couple | S-ADM-02 |
| `admin.archive.effect` | Las dos cuentas se desactivan ahora. El contenido se borra para siempre el {date}, en 90 días. | Both accounts are disabled now. The content is deleted forever on {date}, in 90 days. | S-ADM-02 |
| `admin.archive.confirm_id` | Escribe el ID de la pareja para confirmar | Enter the couple's ID to confirm | S-ADM-02 |
| `admin.archive.id_mismatch` | El ID no coincide. | The ID doesn't match. | S-ADM-02 |
| `admin.archive.submit` | Archivar pareja | Archive couple | S-ADM-02 |
| `admin.archive.done` | Pareja archivada. El contenido se borra el {date}. | Couple archived. The content is deleted on {date}. | S-ADM-02 |
| `admin.archive.already` | Esta pareja ya está archivada. | This couple is already archived. | S-ADM-02 |
| `admin.dashboard.title` | Resumen de uso | Usage dashboard | S-ADM-03 |
| `admin.dashboard.week` | Por semana | By week | S-ADM-03 |
| `admin.dashboard.month` | Por mes | By month | S-ADM-03 |
| `admin.dashboard.active_couples` | Parejas activas | Active couples | S-ADM-03 |
| `admin.dashboard.logins` | Inicios de sesión | Logins | S-ADM-03 |
| `admin.dashboard.created` | Elementos creados | Items created | S-ADM-03 |
| `admin.dashboard.visited` | Elementos visitados | Items visited | S-ADM-03 |
| `admin.logs.title` | Registro de eventos | Event log | S-ADM-04 |
| `admin.logs.type` | Tipo | Type | S-ADM-04 |
| `admin.logs.from` | Desde | From | S-ADM-04 |
| `admin.logs.to` | Hasta | To | S-ADM-04 |
| `admin.logs.couple` | Pareja | Couple | S-ADM-04 |
| `admin.logs.user` | Cuenta | User | S-ADM-04 |
| `admin.logs.submit` | Filtrar eventos | Filter events | S-ADM-04 |
| `admin.logs.time` | Hora | Time | S-ADM-04 |
| `admin.logs.actor` | Autor | Actor | S-ADM-04 |
| `admin.logs.action` | Acción | Action | S-ADM-04 |
| `admin.logs.entity` | Elemento | Entity | S-ADM-04 |
| `admin.logs.request_id` | ID de la solicitud | Request ID | S-ADM-04 |
| `admin.logs.empty` | No hay eventos con estos filtros. | No events for these filters. | S-ADM-04 |
| `admin.logs.date_required` | Elige las dos fechas. | Choose both dates. | S-ADM-04 |
| `admin.logs.range_too_long` | El máximo es de 31 días. | The maximum is 31 days. | S-ADM-04 |

## 9. Choices approved with this document

No requirement fixes them (candidate DEC-116).

| # | Choice | Why |
|---|--------|-----|
| 1 | The reason of a refused change goes under "No se guardó el cambio.", as its own sentence, not after a colon | One text per code works on a screen and in the list; rule 4 of §2 |
| 2 | "Recuperar contraseña" replaces "¿Olvidaste tu contraseña?" on S-AUTH-01 | "Olvidaste" is in the list of words we do not use (UX-001-A §5) |
| 3 | `validation.*` has no numbers; the limit is in the hint or the counter | The API does not send the limit with every field error |
| 4 | The invitation says "un espacio privado para ti y tu pareja" | The current text of the API says "para los dos", which has a gender (voice rule c) |
| 5 | The recovery email says that every session closes, and that ignoring it changes nothing | People should know it before they press the link |
| 6 | The birth date and the start date say, before saving, that only the admin corrects them later | REQ-F-ADM-09, candidate DEC-115 |
| 7 | A private note says that the partner "won't see it or know it exists" | DEC-014 |
| 8 | The title of every push is "CherryLove" | A lock screen shows as little as possible (REQ-F-NOTIF-05) |
| 9 | The app says "cancelada" for a revoked invitation; staff read "Revoked" in English | "Revocada" is not an everyday word |

For other sessions:

- **API:** the texts of §6 replace the ones in `identity`; §7 is for step F8.8. No contract change.
- **Core:** `home.header.names_e` is the second Spanish text of UX-001-A §7. In English both keys hold the same text.

## 10. Open questions

None. OQ-044 and OQ-045 stay free.

## 11. Next step

`README.md` of this folder: the index, and the decisions and questions ready to log.
