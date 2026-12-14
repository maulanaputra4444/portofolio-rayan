# PHOTO MAPPING — SOURCE PHOTOS → STAGE UI ASSETS

Scan date: 2026-12-14 · Sources: `drive-download-20261214T063810Z-1-001.zip` (28 images) + `new/` (5 images)
Result: **33 photos scanned → all 18 photo slots filled.** Nothing is left on a placeholder.

All slot files follow the names required by `MANUAL_INPUT_GUIDE.txt` and live in `assets/photos/`.
Everything is JPEG (sRGB), quality 86–88, sized for its card.

---

## 1. Slot photos (`assets/photos/`)

| Slot file | Slide | Source | What the photo shows |
|---|---|---|---|
| `s3-theatre-staff.jpg` | 03 | zip · `HEAD OF THEATRE/PJ TEATER MEDEX.HEIC` | Theatre crew in purple show shirts, Medex '26 |
| `s3-theatre-result.jpg` | 03 | zip · `HEAD OF THEATRE/IMG_0218.HEIC` | Full cast on the main stage after the show |
| `s3-decor-staff.jpg` | 03 | zip · `Head Of Decor PROMAR/…6.22.02 PM.jpeg` | Decor crew group photo |
| `s3-decor-result.jpg` | 03 | zip · `Head Of Decor PROMAR/…6.25.54 PM (1).jpeg` | Finished "PROMATES MARKET 2026 VOL 2" backdrop |
| `s4-medpar.jpg` | 04 | new · `MEDPAR.jpeg` | Medpar team — four crew with event lanyards |
| `s5-aris.jpg` | 05 | zip · `ARIS prori.jpg` | Aris — Prorientation '26, live band stage |
| `s5-ujang.jpg` | 05 | zip · `UJANG artx.JPG` | Ujang — UIArtX '26, street-performer character |
| `s5-juang.jpg` | 05 | zip · `JUANG MEDEX 2025.jpeg` | Juang — Medex '25 (was sideways, rotated + re-cropped) |
| `s6-navi.jpg` | 06 | new · `Campaign for UIFS.png` | Navi — UI For School campaign video still |
| `s6-mc.jpg` | 06 | zip · `Character MC AKM.jpg` | Character MC — Aku Kau Dan Musik 2026 |
| `s6-jorts.jpg` | 06 | zip · `THE JORTS .jpg` | Rayan "The Jorts" — vocalist, live |
| `s6-nick.jpg` | 06 | new · `NICK.png` | Nick — Prorientation Proplay 2026, full uncropped portrait |
| `s7-sanggar.jpg` | 07 | zip · `JAMAN SMK/SANGGAR/…7.20.52 AM.jpeg` | Sanggar Ananda acting class |
| `s7-dkv.jpg` | 07 | new · `TALENT IN PROMOTIONAL VID.jpe` | DKV promo short film — on-camera talent still |
| `s7-randomwalk.jpg` | 07 | zip · RANDOMWALK extras | **2×2 sheet:** cam op on set · edit timeline · on-camera talent · interviewing Denny Chandra |
| `s7-vocal.jpg` | 07 | new · `lomba.jpeg` | School event / Banjarmasin vocal competition |
| `s7-gamelab.jpg` | 07 | zip · GAMELAB extras | **2×2 sheet:** pizza campaign poster · pepperoni feed post · hexagon mascot · Subway post |
| `s8-backstage.jpg` | 08 | zip · `HEAD OF THEATRE/…6.19.53 PM.jpeg` | Backstage cue photo — used as the darkened backdrop of the closing thank-you slide |

The two internship cards use contact sheets rather than a single frame, because the
ask was to show **all four roles** (cam operator, editor, talent, interviewer) and the
Gamelab design work in one card each.

## 2. Extras kept in `assets/photos/extras/`

Material that is either already tiled into an internship sheet or does not match any slot.
Nothing is deleted — the originals stay here at full quality.

| File | Source | Content |
|---|---|---|
| `design-gamelab-pizza-care-for-a-slice.jpg` | GAMELAB · A Slide 1 | Poster — used in `s7-gamelab.jpg` |
| `design-gamelab-pepperoni-pizza.jpg` | GAMELAB · A Slide 3 | Feed post — used in `s7-gamelab.jpg` |
| `design-gamelab-pizza-me.jpg` | GAMELAB · C Slide 1 | Story post (spare) |
| `design-gamelab-hexagon-mascot.jpg` | GAMELAB · Hexagon revisi 1.png | Mascot — used in `s7-gamelab.jpg` |
| `design-gamelab-subway-poster.jpg` | GAMELAB · Postingan instagram…png | Subway post — used in `s7-gamelab.jpg` |
| `intern-randomwalk-studio-camera-op.jpg` | RANDOMWALK · CAM OP.jpe | Cam operator — used in `s7-randomwalk.jpg` |
| `intern-randomwalk-studio-wide.jpg` | RANDOMWALK · CAM OPP.jpe | Studio wide (spare) |
| `intern-randomwalk-interview-denny-chandra.jpg` | RANDOMWALK · INTERVIEWER…jpe | Interviewer — used in `s7-randomwalk.jpg` |
| `intern-randomwalk-editing-timeline.jpg` | RANDOMWALK · RECORD BTS…jpeg | Editing timeline — used in `s7-randomwalk.jpg` |
| `intern-randomwalk-talent-on-camera.jpg` | RANDOMWALK · once again talent…jpe | On-camera talent — used in `s7-randomwalk.jpg` |
| `theatre-cue-script-walkie-talkie.jpg` | HEAD OF THEATRE · …6.22.30 PM | Alternate cue shot (script + walkie-talkie) |
| `decor-promar-banner-painting.jpg` | Decor PROMAR · …6.22.02 PM (1) | Decor build — painting the banner |
| `decor-promar-kios-sign.jpg` | Decor PROMAR · …6.22.03 PM | Decor result — "KIOS EKOBIS" sign |
| `decor-promar-kios-booth.jpg` | Decor PROMAR · …6.25.54 PM (2) | Decor result — thrift booth layout |
| `decor-promar-market-stairs.jpg` | Decor PROMAR · …6.25.54 PM | Decor result — event gate banner |
| `committee-zoom-grid-a.jpg` | Decor PROMAR · …6.22.01 PM | Committee Zoom screenshot |
| `committee-zoom-grid-b.jpg` | HEAD OF THEATRE · …6.22.58 PM | Committee Zoom screenshot |

The internship certificate from the zip is at `assets/docs/randomwalk-internship-certificate-2025.pdf`.

---

## Processing notes

- **HEIC → JPEG** — the two theatre photos were HEIC; browsers cannot display HEIC, so they were converted.
- **EXIF rotation** — `JUANG MEDEX 2025.jpeg` was stored sideways (orientation 8); it was rotated upright before cropping.
- **Portrait photos in landscape slots** (`s3-*`) — cropping a 3:4 group photo to 4:3 would cut people, so those stay full-height, centred on a blurred, darkened copy of the same frame.
- **Instagram screenshots** (`Campaign for UIFS.png`, `TALENT IN PROMOTIONAL VID.jpe`) — cropped to the video frame only, removing the caption panel, action bar and mute badge. Output matches the slot ratio (16:10 and 16:9).
- **YouTube screenshots in the Random Walk sheet** — the talent and interview frames were cropped above the player controls, so no red progress bar, play button, timestamp or CC icons end up in the collage.
- **Contact sheets** — 1600×900, 2×2, 6 px gutter. Random Walk tiles are cover-cropped; Gamelab design pieces sit on the same cream tone as the portrait cards with a thin rule so the posters keep their own proportions.
- **Everything else** is cropped to its card ratio (4:3, 16:9) with the subject kept in frame, or simply resized when the ratio already matched.
- Original files remain untouched in the zip and in `new/`.

## Edits made to `index.html`

1. **Placeholder fallback repaired** — 16 `onerror` handlers contained escaped quotes (`classList.add(\'hidden\')`), a JS syntax error, so a missing photo showed a broken image instead of the vector placeholder. They now use valid quoting.
2. **Wrong source on the DKV card** — the `s7-dkv` photo slot pointed at `s7-sanggar.jpg`; it now points at `s7-dkv.jpg`.
3. **Hidden image tags normalised** — `s7-sanggar`, `s7-vocal` and `s8-backstage` images had no/`hidden` classes, so a dropped file could never appear. All slots now use the same img + fallback-svg pattern.
4. **Startup crash fixed** — `renderCampusRoles()` threw (`#campusRolesList` no longer exists) and aborted the rest of `DOMContentLoaded`, which broke saved-photo restore and the slide counter. It now returns early like `renderHighSchoolRoles`.
5. **Counter/nav sync** — the opening slide is derived from whichever `.slide-section.active` the file starts with (currently slide 07), so the "07 / 08" counter and the nav pills agree.

## Slide 07 restructure

- Card **03** is now **Random Walk — Production Intern** (was *Horror Short Film & "Random Walk" Clip*), with a four-role contact sheet and the line *CAM OPERATOR • VIDEO EDITOR • TALENT • INTERVIEWER*.
- Card **05** is now **Gamelab — Design & Content Intern** (was *High School Band — Lead Vocalist*), with a design contact sheet.
- The duplicated DKV card, the duplicated Horror/Random Walk card and the **Original Horror & Drama Music Scores** card were removed, so the grid is a clean 3×2: the five roles plus the open editable slot.
- Slide eyebrow now reads *07 // HIGH SCHOOL, FILM & INTERNSHIPS*; subtitle lists the school, Sanggar Ananda, Random Walk and Gamelab.

## Slide 08 — closing slide

The contact-pass ticket, the three numbered highlights and the "ADMIT ONE" block were removed. Slide 08 is now a single closing card:

> **THANK YOU**
> **BORN TO THE STAGE**

The backstage photo is still there, but as a darkened full-bleed backdrop behind that type (with a `+ Change Photo` control, so it can be swapped like any other slot). Nav label changed from *08 Pass* to *08 Thanks*; `copyContactPass()` now exits quietly when the removed fields are absent.
