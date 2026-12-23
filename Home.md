> **This wiki is a viewing mirror.** The source of truth (SSOT) is the documentation committed in the repository: [README.md](https://github.com/hanjoongcho/watchface-pixel-quest/blob/main/README.md), [README_ko.md](https://github.com/hanjoongcho/watchface-pixel-quest/blob/main/README_ko.md) and [SPEC.md](https://github.com/hanjoongcho/watchface-pixel-quest/blob/main/SPEC.md) (Korean). When this page and a repository document disagree, the repository document wins.

**English** | [한국어](Home-ko)

# Pixel Quest Watch Face Wiki

A retro pixel RPG watch face for the **Galaxy Watch 7** in one APK across **six map skins** — **Forest Village**, **Beach Lighthouse**, **Snowy Cabin**, **Desert Oasis**, **Space Base** and **Blossom Village** — picked on the watch in **Customize (꾸미기)**. Built with the **Watch Face Format (WFF) v2** for **Wear OS 5+**: the watch draws it itself from XML, six pixel-art maps, character frames, icons and one font, with no executable code.

| Item | Value |
| --- | --- |
| Latest release | [v0.1.3](https://github.com/hanjoongcho/watchface-pixel-quest/releases/tag/v0.1.3) (`versionCode 4`) |
| Package | `me.blog.korn123.watchface.pixelquest` |
| Requirements | Galaxy Watch 7 or any watch on **Wear OS 5+** (WFF version 2, `minSdk 34`) |
| Format | Watch Face Format (WFF) v2 — declarative XML only, `android:hasCode="false"` |
| Canvas | 450 × 450, circular display |
| License | GPL-3.0 |
| Repository | [hanjoongcho/watchface-pixel-quest](https://github.com/hanjoongcho/watchface-pixel-quest) |

## The six maps and four sky stages

On every map the character walks the same road from the lower-left start to the upper-right destination as `steps / goal` rises, past three checkpoint flags and into a burst of confetti at 100%. Each map is shown through four sky stages — **dawn 06:20** (25%), **day 12:15** (50%), **sunset 17:40** (75%) and **night 22:30** (100%). Space Base keeps its own starfield backdrop in every stage. The demo shots are in the repository under [`docs/images/`](https://github.com/hanjoongcho/watchface-pixel-quest/tree/main/docs/images).

## Features

- **Journey by steps** — the character moves along the road from `0%` just above the HUD to `100%` at the destination door as steps approach the goal; the progress bar fills with it and the rounded percentage sits below.
- **Character states** — walking at 6 fps, running at 10 fps once heart rate reaches 120 bpm, celebrating with confetti at 100%, and a still silhouette in ambient mode.
- **Four-stage sky** — dawn 05:30–07:29, day 07:30–16:29, sunset 16:30–19:29 and night 19:30–05:29, with the sun and moon following orbits kept clear of the clock and flags.
- **Checkpoints** — flags light up at 25%, 50% and 75%; the gray arrival flag in front of the destination turns red at 100%, with confetti and the celebration animation.
- **HUD** — time alone at top centre in 68 px pixel type; with the date on, a 26 px date (`Dec 23, Wed` / `12월 23일 (수)`) under the clock; the heart-rate row (24 px heart + 24 px figure) centred under the date — or under the clock when the date is off — on a small dark pill. Heart colour marks the band: blue 1–59, green 60–99, yellow 100–119, red 120+, grey when unavailable.
- **Step counter** — the bottom RPG status bar shows `5,000 / 10,000` centred in 26 px type on a dark pill, with the progress bar and percentage below.
- **Top battery gauge** — an `<Arc>` along the top rim (±33°) fills in three colours (red ≤ 20%, yellow 21–50%, green ≥ 51%) with a 20 px `%` figure on a small pill below its left end.
- **Notification bubble** — with unread notifications, a small yellow pixel speech bubble floats over the character's head with the count and follows the character; hidden when there are none.
- **Ambient mode** — black background with only the dotted path, still silhouette, arrival flag, dim clock and progress; lit pixels target 15% or less.
- **Languages** — Korean and English watch strings, date format and TalkBack descriptions.

## User settings

| Setting | Options | Default |
| --- | --- | --- |
| Map | Forest Village, Beach Lighthouse, Snowy Cabin, Desert Oasis, Space Base, Blossom Village | Forest Village (`0`) |
| Step goal | System goal (`[STEP_GOAL]`) or 3,000 / 4,000 / 5,000 / 6,000 / 7,000 / 8,000 / 9,000 / 10,000 / 12,000 / 15,000 / 20,000 steps | System goal (`0`) |
| Show heart rate | On / Off | On |
| Show date | On / Off | Off |

## Download and install (summary)

- Latest APK: [`watchface-pixel-quest-0.1.3.apk`](https://github.com/hanjoongcho/watchface-pixel-quest/releases/download/v0.1.3/watchface-pixel-quest-0.1.3.apk) on [GitHub Releases](https://github.com/hanjoongcho/watchface-pixel-quest/releases/latest). Releases ship as SemVer `v*` tags; pushing a tag makes GitHub Actions build a signed release APK and attach it to the GitHub Release.
- Enable **Wireless debugging** on the watch, then on a PC on the same Wi-Fi: `adb pair`, `adb connect`, `adb install -r watchface-pixel-quest-0.1.3.apk`. On the watch: long-press the face → swipe to the end → **Add watch face** → **Pixel Quest**, then **Customize**.
- Phone-only options and the pairing/connect port details are in Octocat's [Watch Installation](https://github.com/hanjoongcho/watchface-octocat/blob/main/docs/watch-installation.en.md) guide.

## Source documents (SSOT in the repository)

| Repository document | What it covers |
| --- | --- |
| [README.md](https://github.com/hanjoongcho/watchface-pixel-quest/blob/main/README.md) · [README_ko.md](https://github.com/hanjoongcho/watchface-pixel-quest/blob/main/README_ko.md) | Overview, six-map demo shots, AOD, features, settings, download, install, credits |
| [SPEC.md](https://github.com/hanjoongcho/watchface-pixel-quest/blob/main/SPEC.md) | Korean design and requirements source of truth (v1.7): layout coordinates, maps, sky, character, goal formula, heart-rate display, settings, layers, 51-item asset list, AOD, memory, accessibility, licensing, structure, QA, build order |
| [AGENTS.md](https://github.com/hanjoongcho/watchface-pixel-quest/blob/main/AGENTS.md) | Working rules for AI agents: SSOT map, generated files, checks before a change |
| [design/guides/guide_450x450.png](https://github.com/hanjoongcho/watchface-pixel-quest/blob/main/design/guides/guide_450x450.png) | v1.7 coordinate guide over the circular bezel (r = 225) and safe circle (r = 215) |
| [LICENSES/README.md](https://github.com/hanjoongcho/watchface-pixel-quest/blob/main/LICENSES/README.md) | Font and third-party licence policy (GNU Unifont OFL 1.1; no third-party artwork) |

## Wiki pages (mirrors)

| Page | Canonical document |
| --- | --- |
| [Spec](Spec) | [SPEC.md](https://github.com/hanjoongcho/watchface-pixel-quest/blob/main/SPEC.md) (Korean) |

- Repository: <https://github.com/hanjoongcho/watchface-pixel-quest>
- Issues: <https://github.com/hanjoongcho/watchface-pixel-quest/issues>
- Releases: <https://github.com/hanjoongcho/watchface-pixel-quest/releases>
