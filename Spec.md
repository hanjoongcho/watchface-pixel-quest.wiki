> **This wiki is a viewing mirror.** The source of truth is [SPEC.md](https://github.com/hanjoongcho/watchface-pixel-quest/blob/main/SPEC.md), written in Korean. This English page is only a summary; when it and `SPEC.md` disagree, `SPEC.md` wins.

**English** | [한국어](사양-요약)

# Pixel Quest Spec (summary mirror)

**Document version:** 1.7 (latest revision 2026-12-23, first written 2026-12-22) · **Implementation:** `0.1.3` (`versionCode 4`)

## Product decisions

- A retro pixel-game concept: six map skins picked in Customize — Forest Village, Beach Lighthouse, Snowy Cabin, Desert Oasis, Space Base, Blossom Village.
- The map does not change by time of day; only the sky colour, sun, moon and stars do.
- The character moves from start to destination by achievement percentage against the chosen step goal.
- The step goal is the system goal (`[STEP_GOAL]`) or one of 11 presets (3,000 – 20,000 steps).
- Heart rate sits centred under the date (or under the clock when the date is off); the heart colour expresses the band.
- Not in v1: complication slots, weather, notification content, vibration, a companion app, per-day history. Since v1.6 the unread notification **count** bubble is shown.
- Non-goals: haptics/notification at goal completion, streak history or character growth, live weather, free numeric goal entry — all out of scope for WFF v1.

## Layout (450 × 450)

All v1.7 boxes keep at least 10 px inside the circular bezel (r ≤ 215); the tightest §3 box is the shoe/finish flag at r = 211.7 (13.32 px margin). `tools/generate_watchface.py` verifies this mathematically and `design/guides/guide_450x450.png` shows it visually.

| Element | Box (x / y / w × h) | Notes |
| --- | --- | --- |
| Time | `105 / 63 / 240 × 84` | Top centre, 68 px, 24-hour default, four-way shadow ±2 px |
| Date (optional, default off) | `105 / 134 / 240 × 34` | 26 px under the clock; `date_format` resource gives `Dec 23, Wed` / `12월 23일 (수)` |
| AM/PM | `311 / 88 / 44 × 24` | 12-hour mode only, 16 px |
| Steps HUD | `85 / 334 / 280 × 40` | Bottom RPG bar, centred alone, 26 px, `5,000 / 10,000`; no shoe icon beside the number |
| Heart icon | `199 / 174 / 24 × 24` | Centred under the date (3-digit: `195 / 174`), five band colours |
| Heart-rate figure | `226 / 167 / 26 × 32` | 24 px, `72` or `--` (3-digit: `220 / 167 / 38 × 32`); row moves up 34 px when the date is off |
| HUD badge pill | `77 / 332 / 296 × 44` | `#990F172A` 60% + `#66CBD5E1` 1 px border, r 22, hidden in AOD |
| Heart-rate pill | `191 / 170 / 68 × 30` | r 15, hidden in AOD (3-digit: `187 / 170 / 78 × 30`) |
| Progress bar | `149 / 382 / 152 × 20`, fill max 148 | Rounded, 2 px black border; shoe icon `112 / 380`, finish flag `314 / 380` |
| Progress text | `190 / 409 / 70 × 24` | 20 px centred, e.g. `50%`, on a badge pill `194 / 406 / 62 × 30` |
| Battery `<Arc>` | centre 225, 225, ±33° | Track R 203.5 / 9 px, border R 204 / 14 px; fill `#F87171` ≤ 20%, `#FACC15` 21–50%, `#4ADE80` 51–100% |
| Battery % | `86 / 66 / 56 × 28` | 20 px CENTER; white 21–100%, `#FF9E9E` ≤ 20%, on a mini dark pill, hidden in AOD |
| Notification bubble | dynamic `28 × 22` | `(FOOT_X − 14, FOOT_Y − 86)`, only while `[UNREAD_NOTIFICATION_COUNT] > 0`, 16 px `#12161D`, hidden in AOD |

## Maps, sky and character

- **Maps** — all six share the same road shape and destination coordinates (start lower-left, destination upper-right); terrain, colours and destination building differ. Maps 1–5 keep the sky transparent (top 10 rows at least half fully transparent); Space Base paints its starfield into the map.
- **Sky** — dawn 05:30–07:29, day 07:30–16:29, sunset 16:30–19:29, night 19:30–05:29; the sun (05:30–19:30) and moon (19:30–05:30) follow `SUN_ORBIT` / `MOON_ORBIT` and don't collide with the clock, date, flags or buildings.
- **Character** — four walk frames at 6 fps, four run frames at 10 fps when heart rate ≥ 120, four celebrate frames with confetti at 100%, and a still AOD silhouette at the same road position. Idle, shadow and AOD frames complete the 14 character assets.

## Step goal, progress and checkpoints

- The step-goal formula, presets and percentage follow SPEC §7 (`GOAL`, `P`, `FOOT_X`, `FOOT_Y`, `CHARACTER_X`, `CHARACTER_Y`, `PROGRESS_WIDTH` expand to WFF expressions in `watchface.xml`).
- Checkpoint flags light up at 25%, 50% and 75%; at 100% the gray arrival flag turns red (`flag_on`) with confetti and the celebration animation. The static roof flags on the maps were removed; all six maps use the one arrival flag at `(331, 196, 28 × 36)`.

## Heart-rate bands

| Heart rate | Heart colour | Character state |
| --- | --- | --- |
| 0 or unavailable | Grey, figure `--` | Walk |
| 1–59 | Blue | Walk |
| 60–99 | Green | Walk |
| 100–119 | Yellow | Walk |
| 120+ | Red | Run |

The figure is `round([HEART_RATE])`; the number stays white (grey for `--`); the heart colour alone changes. No diagnostic wording or warnings. Heart-rate display can be turned off (default on).

## User settings

| Setting | Options | Default |
| --- | --- | --- |
| Map (`map`) | Forest Village, Beach Lighthouse, Snowy Cabin, Desert Oasis, Space Base, Blossom Village | Forest Village (`0`) |
| Step goal (`step_goal`) | System goal or 3,000 / 4,000 / 5,000 / 6,000 / 7,000 / 8,000 / 9,000 / 10,000 / 12,000 / 15,000 / 20,000 | System goal (`0`) |
| Show heart rate (`show_heart_rate`) | On / Off | On (`TRUE`) |
| Show date (`show_date`) | On / Off | Off (`FALSE`) |

## Layers and the device rule

- Text shadows are separate `PartText` layers behind the main text: four directions (±2 px for time/date/heart rate, ±1 px for AM/PM and battery %) with `#cc0b1020`; steps one `(+2,+2)` layer, progress one `(+1,+1)` layer; all hidden in AOD.
- **`<Outline>`/`<Shadow>` children inside `<Font>` are forbidden in this project.** Wear OS 5 renders them by drawing the text twice side by side (found on the device in v1.4), so the generator emits zero such tags and fails if one appears. This is a project rule owned by `SPEC.md` (§3, §11 and the v1.4/v1.6 change notes); do not put them back.
- The notification bubble is a separate `PartText` and `bubble_notification.png`, gated by `[UNREAD_NOTIFICATION_COUNT] > 0`; hidden in AOD.

## Assets and AOD

- **51-item checklist** (`tools/check_assets.py`): 50 drawables in `app/src/main/res/drawable-nodpi/` + `font/pixel_quest.ttf`. The drawables are 6 maps, 6 map icons, 14 character frames, 2 flags, 5 celestial sprites, 6 confetti frames, 7 HUD icons, 2 AOD images, 1 notification bubble and the picker preview.
- All pixel art is original work for this repository; the font is GNU Unifont 15.1.01 subsetted to the characters the face uses (SIL OFL 1.1, see `LICENSES/`).
- **Ambient** — black background, only the dotted path, still silhouette, arrival flag, dim clock and progress; lit pixels target ≤ 15%. Battery gauge and % pill, date, heart-rate row, step counter and notification bubble are hidden.

## Performance, accessibility and licensing

- Wear OS quality targets: ambient ≤ 10 MB, interactive ≤ 100 MB; estimated interactive memory about 5.9 MB (maps ~4.86 MB, character frames ~0.17 MB, confetti ~0.24 MB, other ~0.60 MB). No per-second data sources; character animation 6–10 fps and transform animation ≤ 15 fps.
- Every setting has `screenReaderText`; `ScreenReader` elements cover time, steps, heart rate (and unavailable), progress, battery and notifications. Korean and English watch strings, date format and TalkBack descriptions are provided; 12/24-hour and thousands separators follow the device.
- No personal data is collected; steps and heart rate stay on the device for display. App name has no game trademark; original assets only; see `LICENSES/README.md`.

## QA and definition of done

- The QA matrix in `SPEC.md` §18 covers sky/time thresholds, step-goal cases (0%, 25%, 50%, 75%, goal − 1, goal, over goal, mid-day goal change, map change, system goal), heart-rate band boundaries and settings, battery/notification cases, circular clipping, AOD lit pixels and WFF validator / memory footprint limits.
- v1 is complete when all six maps and 12 goal options (system + 11 presets) can be selected, the character moves by achievement, time/steps/goal/progress/heart rate display correctly, celebration and AOD work, device QA passes, and asset/font licences are documented.

Read the full specification: **[SPEC.md](https://github.com/hanjoongcho/watchface-pixel-quest/blob/main/SPEC.md)**.
