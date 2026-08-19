# Storyboard Media + Shooting Checklist — Design

Date: 2026-08-19

## Context

`4x4_Eventz_Promo_Script.html` is a single-file, no-build HTML promo script
with 8 scene cards. The user has storyboard media (jpegs + gifs) in sibling
folders `Scene 1` … `Scene 8`. Several GIFs are 17–44 MB and need compressing
before use on the page.

## Goal

1. Show each scene's storyboard media inside the matching scene card.
2. Let the user tick off scenes as they are shot, with ticks surviving reloads.
3. Keep the existing design, text, and one-file structure untouched otherwise.

## Approach

Edit the existing `4x4_Eventz_Promo_Script.html` in place. No frameworks, no
build step — plain HTML/CSS/JS in the same file.

## Components

### 1. Storyboard media strip (per scene card)

- Each scene card gets a media strip above its text content.
- Strip is a responsive grid; layout is vertical (single column on narrow
  screens, up to 3 columns on wide screens).
- All media files from the matching `Scene N` folder are shown:
  - Native jpegs are referenced directly.
  - GIFs are referenced via their **compressed** copies only (see §2).
- Ordering follows filename sort order, matching the folders.
- Each thumbnail is rounded to match card styling and gets an `alt` identifying
  the shot (e.g. `Scene 3 shot 1`). GIFs are flagged with a small "GIF" badge
  so the user knows they animate.

### 2. GIF compression

- Compress the large GIFs with the user's own tool
  `C:\Users\chuks\Desktop\GIF Reduce\ShrinkGIF.bat`
  (ffmpeg → `480px` wide, `15fps`, palette-based, output `<name>_small.gif`).
- Affected files:
  - Scene 3: `1.gif` (44 MB)
  - Scene 4: `1.gif` (38 MB), `2.gif` (5 MB), `3.gif` (17 MB), `4.gif` (8 MB)
  - Scene 5: `1.2.gif` (7 MB), `2.gif` (22 MB)
- Small `_small.gif` copies live beside the originals in each scene folder.
  The HTML references only the `_small.gif` versions.

### 3. Shooting checklist (per scene)

- One checkbox per scene card (scenes 1–8), styled to match the theme, placed at
  the bottom of each scene card (below ACTION/CAMERA/AUDIO).
- State persists via `localStorage`, keyed per scene (e.g. `shot-scene-1`).
  Ticks survive page reloads.
- A header progress readout shows `SHOTS DONE — X/8` and updates live when a
  checkbox toggles.
- No data lives anywhere other than the browser's localStorage — no backend.

### 4. Non-goals / preserved behavior

- Existing text, colors, fonts, layout, notes, and footer are unchanged.
- No new build tooling or external libraries.
- Original GIFs are not deleted; only compressed copies are referenced.

## Verification

- Open the HTML in a browser after editing and confirm:
  - All 8 scene cards show their media strips with correct files.
  - GIFs animate from compressed copies; page loads without huge downloads.
  - Checking/unchecking scenes updates `SHOTS DONE — X/8`.
  - Reloading the page preserves the checked state.

## Files

- Modified: `4x4_Eventz_Promo_Script.html`
- New (generated): `<name>_small.gif` copies in Scene 3, 4, 5 folders
- New: this design doc (and future plan)