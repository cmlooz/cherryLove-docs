---
id: UX-001-B
status: approved
approved_by: Camilo
approved_at: 2026-12-29
---

# UX-001-B — Tokens: colour, type, space, motion and logo

Implements: REQ-N-UX-01, REQ-N-UX-02, REQ-F-MEM-01/02, REQ-F-HOME-02, DEC-008, DEC-018, DEC-027; prepares IMPL-CORE-001 9.1.

## Purpose

This document fixes the values that web and mobile share: colour, type, space, shape, depth, breakpoints and motion.
Values are plain numbers and strings (hex, px and ms as numbers), so core can export them to both apps.
There is one theme, light (DEC-027).

## Quick path

| Reader | Read | For |
|--------|------|-----|
| Core | §2 to §7 | The values to export |
| Web and mobile | §1, §2, §7 | How to use them |
| Approver | §1, §9 | The rules and the new values |

## 1. Principles

| # | Principle | Reason |
|---|-----------|--------|
| a | Two voices, two typefaces: what a person writes (cards, stories, notes, titles they typed) is set in Andada Pro; what the app says (menus, buttons, labels, states) is set in Asap. | People see at once who is speaking. |
| b | Round means a person: only avatars and partner marks are fully round; buttons, fields and panels are not pills. | A round shape always points to one of the two partners. |
| c | Cherries on leaves: the page is the pale green of the underside of a leaf, surfaces are white, and cherry red is only for actions and stars. | So the red stands out. |
| d | Depth only for what floats: resting surfaces have a border and no shadow. | A shadow then means "this is above the page". |

## 2. Colour

### 2.1 Palette

| Token | Hex | Use |
|-------|-----|-----|
| `color.page` | #F3F6F1 | Page background |
| `color.surface` | #FFFFFF | Surfaces |
| `color.surfaceMuted` | #E6ECE2 | Quiet areas, disabled |
| `color.text` | #2A1420 | Main text ("cherry juice") |
| `color.textMuted` | #5E4A54 | Secondary text |
| `color.border` | #CBD5C6 | Decorative dividers only, never the only sign of a control |
| `color.borderControl` | #71806B | Edges of fields and controls |
| `color.action` | #B0123F | Buttons, links, stars |
| `color.actionPressed` | #860B2E | Pressed action |
| `color.actionSoft` | #FBE1E8 | Selected item background |
| `color.onAction` | #FFFFFF | Text and icons on action |
| `color.focus` | #2A1420 | Focus ring |
| `color.error` | #A13F00 | Errors |
| `color.errorSurface` | #FFEBDD | Error notices |
| `color.success` | #3B6627 | Success |
| `color.successSurface` | #E3F0DA | Success notices |
| `color.waiting` | #35568A | "Por enviar" and offline notices |
| `color.waitingSurface` | #E4ECF7 | "Por enviar" and offline notices |
| `color.stem` | #4F7A35 | Stem of the marks and logo |
| `color.partner1` | #6D0B2E | Partner 1, dark cherry |
| `color.partner2` | #F2AE3D | Partner 2, golden cherry |
| `color.partner2Edge` | #8F5600 | Outline of the golden cherry (the fill alone does not reach 3:1 on a light background) |
| `color.scrim` | #2A1420, opacity 0.64 | Under text over a photo |
| `color.petal1` | #F7C6D4 | Petals only |
| `color.petal2` | #FBE3EA | Petals only |

### 2.2 Notes

- Error is a burnt orange, never cherry red, and always goes with an icon and a text.
- No partner owns the cherry red of the actions; it is common to both.
- Partner 1 is the first name of the header (REQ-F-HOME-01) and is the left cherry; partner 2 is the right one. It is the same for both viewers.
- Over a photo, the star and the controls sit on `color.surface`, so their contrast does not depend on the photo. The star is an outline when off and filled when on, in `color.action`.

### 2.3 Partner mark

| Case | Drawing |
|------|---------|
| One partner wrote or starred | That cherry is filled; the other is only an outline |
| Both starred | Both filled |
| One partner alone (DEC-018) | One cherry and a stem with no cherry |

The pair is drawn small. It reads by position, fill and colour, and the name or photo is always next to it (WCAG 1.4.1).

### 2.4 Allowed pairs

Only these pairs may be used. Ratios follow WCAG 2.x relative luminance (threshold 0.04045).

| Foreground | Background | Use | Limit | Ratio |
|------------|------------|-----|-------|-------|
| `color.text` #2A1420 | `color.page` #F3F6F1 | Text | 4.5 | 15.80 |
| `color.text` #2A1420 | `color.surface` #FFFFFF | Text | 4.5 | 17.22 |
| `color.text` #2A1420 | `color.surfaceMuted` #E6ECE2 | Text | 4.5 | 14.32 |
| `color.textMuted` #5E4A54 | `color.page` #F3F6F1 | Text | 4.5 | 7.46 |
| `color.textMuted` #5E4A54 | `color.surface` #FFFFFF | Text | 4.5 | 8.13 |
| `color.textMuted` #5E4A54 | `color.surfaceMuted` #E6ECE2 | Text | 4.5 | 6.76 |
| `color.action` #B0123F | `color.page` #F3F6F1 | Text | 4.5 | 6.41 |
| `color.action` #B0123F | `color.surface` #FFFFFF | Text | 4.5 | 6.99 |
| `color.action` #B0123F | `color.surfaceMuted` #E6ECE2 | Text | 4.5 | 5.81 |
| `color.action` #B0123F | `color.actionSoft` #FBE1E8 | Text | 4.5 | 5.67 |
| `color.onAction` #FFFFFF | `color.action` #B0123F | Text | 4.5 | 6.99 |
| `color.onAction` #FFFFFF | `color.actionPressed` #860B2E | Text | 4.5 | 10.00 |
| `color.error` #A13F00 | `color.page` #F3F6F1 | Text | 4.5 | 5.97 |
| `color.error` #A13F00 | `color.surface` #FFFFFF | Text | 4.5 | 6.51 |
| `color.error` #A13F00 | `color.errorSurface` #FFEBDD | Text | 4.5 | 5.63 |
| `color.success` #3B6627 | `color.page` #F3F6F1 | Text | 4.5 | 6.18 |
| `color.success` #3B6627 | `color.surface` #FFFFFF | Text | 4.5 | 6.74 |
| `color.success` #3B6627 | `color.successSurface` #E3F0DA | Text | 4.5 | 5.69 |
| `color.waiting` #35568A | `color.page` #F3F6F1 | Text | 4.5 | 6.76 |
| `color.waiting` #35568A | `color.surface` #FFFFFF | Text | 4.5 | 7.37 |
| `color.waiting` #35568A | `color.waitingSurface` #E4ECF7 | Text | 4.5 | 6.19 |
| `color.text` #2A1420 | `color.errorSurface` #FFEBDD | Text | 4.5 | 14.91 |
| `color.text` #2A1420 | `color.successSurface` #E3F0DA | Text | 4.5 | 14.55 |
| `color.text` #2A1420 | `color.waitingSurface` #E4ECF7 | Text | 4.5 | 14.47 |
| `color.text` #2A1420 | `color.actionSoft` #FBE1E8 | Text | 4.5 | 13.97 |
| `color.onAction` #FFFFFF | `color.scrim` over a pure white photo, blended #776970 | Text over a photo, worst case | 4.5 | 5.20 |
| `color.borderControl` #71806B | `color.page` #F3F6F1 | Interface part | 3 | 3.85 |
| `color.borderControl` #71806B | `color.surface` #FFFFFF | Interface part | 3 | 4.20 |
| `color.borderControl` #71806B | `color.surfaceMuted` #E6ECE2 | Interface part | 3 | 3.49 |
| `color.focus` #2A1420 | `color.page` #F3F6F1 | Interface part | 3 | 15.80 |
| `color.focus` #2A1420 | `color.surface` #FFFFFF | Interface part | 3 | 17.22 |
| `color.focus` #2A1420 | `color.surfaceMuted` #E6ECE2 | Interface part | 3 | 14.32 |
| `color.partner1` #6D0B2E | `color.page` #F3F6F1 | Interface part | 3 | 11.09 |
| `color.partner1` #6D0B2E | `color.surface` #FFFFFF | Interface part | 3 | 12.09 |
| `color.partner1` #6D0B2E | `color.surfaceMuted` #E6ECE2 | Interface part | 3 | 10.05 |
| `color.partner2Edge` #8F5600 | `color.page` #F3F6F1 | Interface part | 3 | 5.51 |
| `color.partner2Edge` #8F5600 | `color.surface` #FFFFFF | Interface part | 3 | 6.00 |
| `color.partner2Edge` #8F5600 | `color.surfaceMuted` #E6ECE2 | Interface part | 3 | 4.99 |
| `color.partner2Edge` #8F5600 | `color.partner2` #F2AE3D | Interface part | 3 | 3.11 |
| `color.stem` #4F7A35 | `color.page` #F3F6F1 | Interface part | 3 | 4.62 |
| `color.stem` #4F7A35 | `color.surface` #FFFFFF | Interface part | 3 | 5.04 |
| `color.stem` #4F7A35 | `color.surfaceMuted` #E6ECE2 | Interface part | 3 | 4.19 |

## 3. Typography

### 3.1 Families

| Token | Family | Weights | Fallback | Package |
|-------|--------|---------|----------|---------|
| `font.written` | "Andada Pro" | 400, 400 italic, 600, 700 | serif | `@expo-google-fonts/andada-pro` |
| `font.app` | "Asap" | 400, 500, 600, 700 | sans-serif | `@expo-google-fonts/asap` |

Both are OFL and on Google Fonts. The packages were seen on npm on 2026-12-29; exact versions are pinned in the app plans.
Why: Andada Pro was drawn for Spanish and reads well in long text. Asap keeps nearly the same width in every weight,
so a selected menu item does not move the rest.

### 3.2 Scale

| Token | Family | Size | Line height | Weight | Use |
|-------|--------|------|-------------|--------|-----|
| `type.counter` | `font.app` | 40 | 44 | 700 | Days together |
| `type.titleL` | `font.written` | 30 | 36 | 600 | Screen content titles a person typed |
| `type.title` | `font.app` | 24 | 30 | 600 | Screen names |
| `type.titleS` | `font.app` | 20 | 26 | 600 | Section names |
| `type.reading` | `font.written` | 18 | 28 | 400 | Cards, notes, stories |
| `type.body` | `font.app` | 16 | 24 | 400 | Body |
| `type.label` | `font.app` | 16 | 20 | 600 | Buttons and fields |
| `type.small` | `font.app` | 14 | 20 | 400 | Dates and help |
| `type.caption` | `font.app` | 13 | 18 | 500 | The smallest allowed |

### 3.3 Rules

- Sizes are a base that grows with the system or browser setting (rem on web, font scaling on mobile).
- Text is never cut at 200 % (WCAG 1.4.4).
- The reading column is up to 640.
- Text is left aligned.
- No all caps.
- No letter spacing changes.
- The numbers of the counter use tabular figures if the font has them.

## 4. Space, size and shape

### 4.1 Space

| Token | Value |
|-------|-------|
| `space.1` | 4 |
| `space.2` | 8 |
| `space.3` | 12 |
| `space.4` | 16 |
| `space.6` | 24 |
| `space.8` | 32 |
| `space.12` | 48 |
| `space.16` | 64 |

Screen margin: 16 on compact (mobile), 24 from medium, 32 from expanded.

### 4.2 Size

| Token | Value | Use |
|-------|-------|-----|
| `size.touch` | 48 | Minimum height and width of a main control |
| `size.touchMin` | 24 | Absolute minimum, with spacing (WCAG 2.5.8) |
| `size.icon` | 24 | Icons |
| `size.avatar` | 40 | Avatars |
| `size.mark` | 24 | Partner mark |
| `size.readingMax` | 640 | Reading column |
| `size.contentMax` | 1200 | Content |

### 4.3 Shape

| Token | Value | Use |
|-------|-------|-----|
| `radius.control` | 8 | Controls |
| `radius.surface` | 14 | Surfaces |
| `radius.sheet` | 24 | Top corners of a bottom sheet, dialogs |
| `radius.person` | 999 | Only for people |
| `border.width` | 1 | Borders |
| `border.focusWidth` | 2 | Focus ring |
| `border.focusOffset` | 2 | Gap between the focus ring and the control |

## 5. Shadow

| Token | offsetX | offsetY | blur | spread | colour | opacity | Use |
|-------|---------|---------|------|--------|--------|---------|-----|
| `shadow.float` | 0 | 4 | 16 | 0 | #2A1420 | 0.14 | Menus, player bar |
| `shadow.sheet` | 0 | 12 | 40 | 0 | #2A1420 | 0.22 | Dialogs and bottom sheets |

## 6. Breakpoints

| Token | From width | What changes |
|-------|------------|--------------|
| `breakpoint.compact` | 0 | One column and bottom navigation. |
| `breakpoint.medium` | 600 | Wider margins, still one column of content. |
| `breakpoint.expanded` | 1024 | Side navigation and up to two columns. |

The navigation itself is decided in UX-001-C.

## 7. Motion

### 7.1 General

| Token | Value | Use |
|-------|-------|-----|
| `motion.fast` | 120 | Press and colour change |
| `motion.base` | 200 | Open and close |
| `motion.slow` | 320 | Sheets and screen changes |
| `easing.standard` | [0.2, 0, 0, 1] | Default curve |
| `easing.exit` | [0.3, 0, 1, 1] | Leaving curve |

### 7.2 Album

| Token | Value | Use |
|-------|-------|-----|
| `album.photoHold` | 6000 | Time each photo stays; the same for a date with one photo (REQ-F-MEM-01) |
| `album.photoChange` | 600 | Crossfade |
| `album.resumeIdle` | 8000 | Wait before it resumes (REQ-F-MEM-02) |

### 7.3 Petals (album only)

| Token | Value |
|-------|-------|
| `petals.countCompact` | 8 |
| `petals.countExpanded` | 14 |
| `petals.fallMin` | 9000 |
| `petals.fallMax` | 14000 |
| `petals.sizeMin` | 12 |
| `petals.sizeMax` | 22 |
| `petals.sway` | 32 |
| `petals.opacity` | 0.8 |

`petals.countCompact` is used below 1024 and `petals.countExpanded` from 1024.

Colours: `color.petal1` and `color.petal2`. Petals fall over the photo and under the text, the star and the controls,
and never take a touch.

### 7.4 Reduced motion

| Item | With reduced motion |
|------|---------------------|
| Movement and scale | 0 ms |
| Opacity fades | `motion.fast` |
| Album | Opens paused (candidate DEC-104) |
| Petals | 0 |

### 7.5 Pause

| Action | What it pauses |
|--------|----------------|
| Tap on the photo | Only the photos (REQ-F-MEM-02) |
| Visible pause button | The photos and the petals (WCAG 2.2.2; candidate DEC-104) |

No motion starts by itself anywhere else.

## 8. Logo and app icon

The idea: one stem, cut from its branch, that forks into two cherries of the same size, at different heights and of two varieties.

| File | Use |
|------|-----|
| [`brand/logo.svg`](brand/logo.svg) | 24 px and up, on light backgrounds |
| [`brand/logo-mono.svg`](brand/logo-mono.svg) | One colour, uses `currentColor`; the only one for dark backgrounds |
| [`brand/logo-one.svg`](brand/logo-one.svg) | One partner alone (DEC-018): the second branch waits |
| [`brand/app-icon.svg`](brand/app-icon.svg) | 1024, full square, the system cuts the corners; the drawing stays inside the central circle of 66 % |
| [`brand/favicon.svg`](brand/favicon.svg) | 16 px |
| [`brand/mark-first.svg`](brand/mark-first.svg) | Partner mark, 24 px and up, always with a name or photo |
| [`brand/mark-second.svg`](brand/mark-second.svg) | Partner mark, 24 px and up, always with a name or photo |
| [`brand/mark-both.svg`](brand/mark-both.svg) | Partner mark, 24 px and up, always with a name or photo |

Rules:

- Do not recolour.
- Do not add shine or leaves.
- Leave free space around it of one quarter of its side.

The favicon uses its own darker gold, #D9921F, because an outline blurs at 16 px.

## 9. New values that no requirement fixes

They are listed so the approval is conscious.

| Value | Where |
|-------|-------|
| 6 s per photo | §7.2 |
| Petals stop with the pause button | §7.5 |
| The two typefaces, Andada Pro and Asap | §3.1 |
| Partner colours by header order | §2.2 |
| Petal count and size | §7.3 |
| Logo and app icon | §8 |

## 10. Next step

UX-001-C: navigation, screens and states.
