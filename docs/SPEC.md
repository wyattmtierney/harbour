# Harbour build spec

Version 0.1 · design complete, implementation not started.
This spec plus the Figma file is everything needed to build Harbour. Where something is undecided or unverified, it's marked **Open** and collected in [§10](#10-open-questions).

---

## 1. Product

**Harbour** is a home-screen (launcher) app for Android TV and Google TV. It shows only what the person chose: tonight's game for teams they follow, up to six pinned apps, and HDMI inputs. No ads, no recommendations, no account.

### Goals
- A home screen a non-technical person can set up in about two minutes.
- Portable: a setup can be carried to another TV on a USB stick (guest mode) without changing that TV.
- Fully usable with a basic D-pad remote. Never needs a pointer or keyboard.
- Private by default: nothing leaves the TV unless the person exports it.

### Non-goals (v1)
- Playing video itself. Harbour hands off to apps and inputs.
- A content catalogue or search across services.
- Uninstalling or disabling system apps. The debloat guide is documentation, not a feature.
- Any server Harbour's maintainers run.
- A phone companion app or phone-to-TV pairing. Setups move by USB.
- Continue watching. Apps don't reliably expose resume points to other launchers, and opening a show usually lands on the app's home page anyway.

---

## 2. Platform and architecture

| Area | Decision |
|---|---|
| Language | Kotlin |
| UI | Jetpack Compose for TV (`androidx.tv`). Its focus handling replaces the web prototype's hover. |
| Min SDK | **Open.** Suggest API 28 (Android TV 9). Confirm against the oldest TV people actually report. |
| Storage | Jetpack DataStore (Proto or JSON) for the setup. No database needed in v1. |
| Networking | OkHttp/Ktor for the schedule provider. |
| Files | Storage Access Framework / removable-volume access for USB import and export. |
| Background | WorkManager for schedule refresh and the game-night reminder. |

### Launcher wiring
- `HomeActivity` declares `ACTION_MAIN` with categories `HOME`, `DEFAULT` and `LEANBACK_LAUNCHER`.
- **Home-button override:** an `AccessibilityService` with `flagRequestFilterKeyEvents` that consumes `KEYCODE_HOME` and starts `HomeActivity`. It must do nothing else and say so in its description string.
  - On many Google TV builds the Home button stays wired to the stock launcher even when another app is the default. The override is the no-computer path.
  - Google TV updates have reportedly broken this kind of override for other launchers before, so treat it as best-effort. **Open:** test on real devices.
  - If Harbour ever ships on Google Play, an Accessibility service needs a policy declaration. Sideloaded builds don't.
- **ADB path (documented, not in-app):** `adb shell cmd package set-home-activity <pkg>/<activity>`.

### Module layout (suggested)
```
app/              HomeActivity, navigation, DI
core/design/      tokens, Focus modifier, components (§3, §5)
core/setup/       Setup model, DataStore, import/export, schema validation
feature/home/     Home, Guest home, Offline
feature/tonight/  Tonight, schedule providers, reminders
feature/apps/     Apps & inputs, app discovery, TV inputs
feature/onboarding/  Setup 1–5, load from USB
feature/settings/ Personalize, Quick panel
```

---

## 3. Design tokens

Exact values from the Figma file's **Harbour** variable collection. The accent is user-selectable, and every other token is fixed per theme.

### Colour (Dark theme)
| Token | Hex | Use |
|---|---|---|
| `ground` | `#0D1117` | Screen background |
| `surface` | `#161B22` | Cards, panels |
| `tile` | `#1C1F2B` | App tiles |
| `raised` | `#22303B` | Secondary buttons |
| `hero` | `#13202A` | Tonight card |
| `selected` | `#16302F` | Background of a selected/on item |
| `text` | `#F2EFE9` | Primary text, focus ring |
| `muted` | `#A3ACB8` | Secondary text |
| `accent` | `#7FD6C8` (default) | Eyebrows, ✓ labels, primary toggles |
| `warn` | `#E8A87C` / `#F2B66D` | Guest banner, "Not on this TV" |
| divider | `#262D36` | Hairlines, inactive progress |
| toggle-off | `#2A313B` | Toggle track when off |

**Accent options:** Sea glass `#7FD6C8`, Amber `#F2B66D`, Coral `#F08C7A`, Lilac `#B9A6F2`, Lime `#B8E07A`, Sky `#7FB8F2`. All have been chosen to read as text on `ground`. Verify each against 4.5:1 when building.

**Themes:** Dark (above), OLED black (`ground #000000`, `surface #121212`), Dusk (`ground #1A1726`, `surface #252036`). **Open:** derive the remaining tokens per theme. Selected and raised need re-tinting.

### Type
| Role | Font | Size (px @1080p) |
|---|---|---|
| Wordmark | Space Grotesk Bold | 34–40 |
| Display (setup titles) | Space Grotesk Bold | 80–96 |
| Hero title | Space Grotesk Bold | 68–76 |
| Section label | Inter Semi Bold | 24 (muted) |
| Eyebrow | Inter Semi Bold, +2px tracking, caps | 18–20 |
| Body | Inter Regular | 22–28 |
| Tile label | Inter Semi Bold | 22 |
| Caption | Inter Medium | 15–18 |

Minimum on-screen text is 15px at 1080p. Nothing smaller.

### Layout
- Canvas 1920×1080. **Safe margins:** 96px left/right, 56px top/bottom on browsing screens, 120/96px on setup screens.
- Spacing steps: 8, 12, 16, 20, 24, 28, 36, 48, 96.
- Radius: 12 (buttons), 14–18 (tiles, rows), 20–24 (cards), 999 (pills, toggles).
- Minimum focus target: 52px tall.

---

## 4. Focus and selection

This is the rule that matters most. Remote users can't hover, so **focus** (where the remote is) and **selection** (what's chosen or on) must never look alike.

| State | Visual | Notes |
|---|---|---|
| **Focused** | 4px `ground` gap + 4px `text` ring outside the element, scale 1.03, 120ms ease | Exactly one focused element per screen, always. |
| **Selected / on** | `selected` background, accent ✓ label ("✓ Pinned", "✓ Following") | Never a ring. Toggles use the accent track. |
| **Selected + focused** | Both of the above | Ring around the selected fill. |
| Disabled | Avoid. Keep it focusable and explain on press. | Example: pinning a 7th app shows "Unpin one first." |

Implementation notes:
- Build one `Modifier.harbourFocus()` and use it everywhere. Don't hand-style focus per screen.
- When a screen opens, the **initial focus** is the primary action (listed per screen in §5).
- Focus must never be lost to an invisible element. On returning to a screen, restore the last-focused item.
- In Figma, the ring is the **Focus ring** effect style. It only renders on frames with *Clip content* on.

---

## 5. Screens

Each screen below matches an artboard in the canvas and a frame in Figma. "Initial focus" is where the remote lands when the screen opens.

### 5.1 Home
- **Rows (default order, all reorderable/hideable):** Tonight card → Pinned apps → Inputs → Weather and clock (off by default).
- **Tonight card:** shows when a followed team plays within the next ~6 hours (**Open:** exact window). Eyebrow `TONIGHT · <time> · <channel/app>`, title `<Team> vs <Opponent>`, buttons *Watch live* (or *Watch on HDMI n*) and *Remind me*.
  - *Watch live* **opens the broadcasting app** (or switches to the HDMI input). Don't promise a jump straight into the game: most apps ignore deep links from other launchers and land on their own home page. If an app turns out to honour a deep link, use it, but never depend on it.
- **Header:** wordmark, tabs (Home, Tonight, Apps & inputs), clock, quick-panel button. No status chips.
- Initial focus: *Watch live* if the Tonight card shows, otherwise the first pinned app.
- **States:** no teams followed (§5.15), offline (§5.13), guest (§5.12).

### 5.2 Tonight
- Filter chips: My teams (default), then one per followed league, then More.
- List rows: time, matchup, league tag, where to watch, action (*Watch* if live or starting within 15 min, otherwise *Remind*).
- Side panel: division standings for the first followed team. Spoiler mode hides scores and records until OK is pressed.
- Initial focus: the first live/next game's action.
- **State:** schedule failed (§5.14).

### 5.3 Apps & inputs
- Input cards for every HDMI/TV input from `TvInputManager`, showing label, user-given name and status. Selecting one launches the input via `TvContract.buildChannelUriForPassthroughInput`.
- All installed launchable apps (`LEANBACK_LAUNCHER` intent), pinned first, then A–Z.
- Initial focus: the active input, else the first app.
- The "Hidden by ADB" list in the mockup is Wyatt's personal setup. **v1 shows a link to the debloat guide instead.** Harbour can't see disabled packages reliably.

### 5.4 Quick panel
- A right-side sheet over a dimmed home screen. Opened from the header button or a long-press on Home (**Open**).
- Sections: Sound (output list), Picture mode (Movie / Sport / Game), Sleep timer (Off / 30 / 60 / 90 min), Privacy (Spoiler mode, ad-blocking DNS status), *All settings*.
- **Open:** picture mode and audio output switching need OEM or system APIs Harbour may not have. If unavailable, show the row as a shortcut into system settings rather than hiding it.
- Initial focus: the current sound output.

### 5.5 Setup 1 · Welcome
- Three options: **Set up fresh** → 5.6 · **Load my setup from USB** → 5.11 · **Just visiting** → 5.12 (asks for a USB stick if none is plugged in).
- Language selector (English / Français at launch).
- Initial focus: *Set up fresh*.

### 5.6 Setup 2 · Apps
- A grid of installed apps plus HDMI inputs. Up to **6 pins**. Pressing a 7th explains the limit instead of failing silently.
- Copy: "Nothing is uninstalled."
- Pre-pin suggestion: the most-used apps if usage stats are available (**Open:** needs `PACKAGE_USAGE_STATS`, which is a special permission, so probably skip it in v1), otherwise none.
- Initial focus: the first app.
- **State:** no apps found (§5.16).

### 5.7 Setup 3 · Teams (optional)
- **Every sport and league the schedule provider offers is selectable.** Nothing is hardcoded. The catalogue comes from the provider at run time (§7.2).
- Three columns: **Sport** (with ✓ where something is followed) → **League** (name + region tag) → **Teams** (2-column grid, "✓ Following").
- Sports and leagues are ordered by: anything already followed, then a short "popular in your region" list based on the TV's locale, then A–Z. Long lists (soccer has a lot) scroll inside their column, and the remote never jumps across columns unexpectedly.
- **Sports without teams** (racing, golf, tennis, MMA and similar): the right column shows *Follow <league>* instead of a team grid. Following a league puts every race, round or event on Tonight.
- **Search** across all teams and leagues, at the top. It supports the remote's voice button, because typing on a TV keyboard is slow. Results show "Team · League · Sport".
- The running "Following" list on the left mixes teams and whole leagues.
- *Skip* leaves the Tonight row hidden.
- Initial focus: the first sport, or the sport of the first followed team when editing from Settings.

### 5.8 Setup 4 · Look
- Accent (6 swatches, selected one shows ✓), Theme, Density, Clock format. The live preview updates instantly.
- Initial focus: the current accent swatch.

### 5.9 Setup 5 · Home and privacy
- Home rows card: toggles, defaults as §5.1.
- Privacy card: Spoiler mode (on), Ad-blocking DNS (off; Harbour only *shows* the status and links to setup, it doesn't run DNS), Crash reports (off).
- **Home-button override card:** "Make the Home button open Harbour", with *Turn on* opening the system Accessibility settings for Harbour's service. If the person skips it, Harbour still works from the app icon.
- *Finish and go home* writes the setup and opens Home.
- Initial focus: *Finish and go home*.

### 5.10 Settings · Personalize
- Left nav: Home layout · Look · Teams · Apps and inputs · Profiles · Privacy · About. Look, Teams, Apps and Privacy reuse the setup screens in an "edit" mode with *Save* instead of *Continue*.
- **Home layout:** rows with ▲ ▼ move buttons and a visibility toggle. Hidden rows are dimmed to 55%.
- **Profiles and sharing:** *Save setup to USB* (writes `harbour-setup.json` to the stick's root), *Load a setup from USB* (→ 5.11), *Restore the TV's original home* (turns off the override and opens the system home-app picker).
- **About:** version, licence, repo URL, *Report a bug* (shows a QR to the issues page; the QR is just a link, read by any phone camera).

### 5.11 Load from USB
- Three steps (save on your own TV → plug in → Harbour finds the file). Status: *Waiting for a USB stick…* → **Found on USB:** `<Name>'s setup`, summary (n apps · n teams · theme), and anything that didn't match this TV (e.g. HDMI inputs).
- Actions: *Use as guest — this TV stays as it is* (→ 5.12) · *Make it this TV's setup* (→ 5.9 to review).
- Watches for removable volumes mounting. If the stick has several setup files, list them by name.
- Errors: no file found ("No Harbour setup on this stick. Save one from Settings › Profiles on your own TV."), unreadable file, newer schema version.
- Initial focus: on detection, *Use as guest*.

### 5.12 Guest mode home
- Same layout as Home, with an amber banner: `Guest mode · <Name>'s setup from USB` + *Keep for tonight* (extends to 3 AM local) + *Exit guest mode* (undo available for 10 s).
- The setup is copied into memory, so the USB stick can be removed straight away.
- Pinned apps that aren't installed: dimmed, "Not on this TV · Get it" (opens the Play Store listing).
- Pinned apps that need sign-in: "Sign in needed". The Tonight card offers the host's HDMI input or *Open <app> to sign in*.
- A side card explains what came along (teams, pins, look) and what didn't (accounts).
- Auto-exit after 4 h with no input. On exit, nothing from the guest setup is kept.
- Guest mode never turns on the Home-button override. The host TV's home is untouched.

### 5.13 Home · No internet
- Banner: "No internet connection" + *Network settings* + *Try again*. A repeat failure changes the copy to "Still no internet".
- "Works without internet" row: inputs and local media. "Needs internet" row: streaming apps dimmed with "Opens when you're back online".
- Tonight is hidden.
- Initial focus: *Try again*.

### 5.14 Tonight · Schedule didn't load
- Error banner with *Try again* and a direct link to the relevant app.
- Shows the **last cached schedule**, greyed out, labelled `SAVED AT <time> · MAY BE OUT OF DATE`. Never a blank screen if there's any cache.
- No cache at all: "Couldn't load tonight's games. Try again in a minute."

### 5.15 Home · No teams followed
- No Tonight row. Pinned apps move to the top as larger tiles (3 × 2), then Inputs.
- A dismissible tip: "Like sports? Follow a team…" + *Follow teams* + *Don't show again* (persisted).

### 5.16 Setup 2 · No apps found
- "No streaming apps yet." Popular apps for the region (queue toggles) + *Open the Play Store*.
- A card confirming the HDMI inputs found, pinned automatically.
- *Skip for now* continues to Teams.

---

## 6. Components

| Component | Variants / props | Figma |
|---|---|---|
| `SelectTile` | Default · Selected · Focused · Selected+Focused; label, sublabel | ✓ |
| `AppTile` | name, sub; states: normal, missing (guest), offline | ✓ |
| `Toggle` | On · Off (+ focus) | ✓ |
| `Chip` | selected (accent fill) / unselected | frames |
| `Button` | primary (`text` fill), secondary (`raised`), accent, ghost | frames |
| `Banner` | info (surface), guest (amber), error | frames |
| `StepProgress` | n of 5 | frames |

---

## 7. Data

### 7.1 Setup file
The single source of truth. Stored in DataStore, exported to USB as `harbour-setup.json`.

```json
{
  "schema": "harbour.setup/1",
  "name": "Wyatt",
  "pinned": [
    { "type": "app", "package": "com.google.android.youtube.tv" },
    { "type": "input", "inputId": "<TvInputInfo id>", "label": "Apple TV" }
  ],
  "teams": [
    { "sport": "hockey", "league": "nhl", "id": "<provider team id>", "name": "Canucks" }
  ],
  "leagues": [
    { "sport": "racing", "league": "f1", "name": "Formula 1" }
  ],
  "look": { "accent": "#7FD6C8", "theme": "dark", "density": "comfortable", "clock": "12h" },
  "rows": [
    { "id": "tonight", "visible": true },
    { "id": "continue", "visible": true },
    { "id": "pinned", "visible": true },
    { "id": "inputs", "visible": true },
    { "id": "weather", "visible": false }
  ],
  "privacy": { "spoilerMode": true, "crashReports": false },
  "weather": { "city": null }
}
```

Rules:
- `inputId` is device-specific. On import to another TV, inputs are matched by label/type and otherwise dropped, with a note in the review screen.
- Unknown fields are kept and ignored, so newer exports still load. A higher `schema` major version is rejected with a clear message.
- **The setup file never contains** account tokens, viewing history, or anything about what was watched.

### 7.2 Schedule provider
- One provider, chosen by the maintainer. The source isn't named in public docs.
- Interface: `ScheduleProvider { sports(); leagues(sport); teams(sport, league); games(followed, from, to); standings(team); search(query) }`. Keep the source behind this interface so it can be swapped if it changes or disappears.
- **Catalogue:** use the provider's discovery listing to build the full sport → league → team tree. Don't ship a hardcoded league list. Cache the catalogue for 7 days and refresh in the background. Bundle a small fallback catalogue (the most-followed leagues) for first run with no network.
- Each league in the catalogue records whether it has teams or is league-only (individual sports), so §5.7 knows which right-hand view to show.
- Leagues can disappear or be renamed between seasons. If a followed team or league vanishes, keep it in the setup, mark it "Not in the schedule right now" in Settings › Teams, and keep checking. Don't silently delete it.
- Cache every successful response with a timestamp. The UI always prefers fresh data and falls back to cache (§5.14).
- Refresh: on app start, every 30 min while home is visible, plus every 10–60 s during a followed team's live game (back off when nothing is live).
- Requests carry league/team IDs only. Send no device or user identifiers.
- Expect the feed to break without notice. Fail into §5.14, never a crash or blank screen.

### 7.3 USB import and export
- **Export:** *Save setup to USB* writes `harbour-setup.json` (§7.1) to the root of the first writable removable volume. If one already exists, ask before overwriting, or save as `harbour-setup-<name>.json`.
- **Import:** listen for removable volumes being mounted. Look for `harbour-setup*.json` in the root. Validate against the schema before showing the summary (§5.11).
- Accept FAT32 and exFAT. Never write anything else to the stick, and never read anything else from it.
- Guest imports stay in memory only (§5.12). *Make it this TV's setup* writes to DataStore.

### 7.4 Privacy
- No analytics SDKs. No network calls except the schedule provider, Play Store links and (opt-in) crash reporting.
- The crash reporter must be self-hostable or a privacy-respecting service. **Open:** choose one.

---

## 8. Accessibility
- All text meets 4.5:1 on its background in every theme. Check each accent too.
- Every focusable element has a content description for TalkBack. Icon-only buttons are labelled ("Quick settings").
- Respect the system font scale up to 1.3×. Rows wrap rather than truncate.
- Never rely on colour alone. Selected states always include a ✓ label.
- Motion: focus scale and transitions only. Turn the scale off if the system's *Remove animations* is on.

---

## 9. Copy rules
- Sentence case everywhere. No "please", no "successfully", no exclamation marks.
- Say what happened and what to do: "Couldn't load tonight's games. Showing what we saved at 5:10 PM."
- Placeholders in the mockups (`[Opponent]`, `[Time]`, `[Name]`, `[YOUR REGION]`) are data, never shipped text.

---

## 10. Open questions

| # | Question | Blocks |
|---|---|---|
| 1 | Min SDK and target devices | Project setup |
| 2 | Does the Home-button override work on current Google TV builds? Which devices? | §5.9, README |
| 3 | Picture-mode and audio-output control: API or settings shortcut? | §5.4 |
| 4 | Token values for OLED black and Dusk themes | §3 |
| 5 | Tonight card time window | §5.1 |
| 6 | Whether "Harbour" is clear to use as a name | README |
| 7 | Crash reporting service | §7.4 |
| 8 | Which apps (if any) honour deep links into a live game | §5.1 |

### Decided
- **No phone pairing.** Setups move by USB (§7.3).
- **No Continue watching.** Apps open to their own home page regardless, so the row couldn't deliver what it promised.
- **Schedule source** is the maintainer's choice and stays out of public docs (§7.2).
- **No header status chips** (audio output, DNS).
- **Licence:** MIT.

---

## 11. Build progress

Harbour is being built as a redesign of [Free My TV](https://github.com/wyattmtierney/free-my-tv) (a hand-drawn Java launcher with no Gradle and no libraries), on its `harbour` branch. Free My TV already provides the launcher wiring, the Original/Free My TV switch, the app shelf, the recommendations carousel, and the weather and scores drawer.

| Spec item | State | Where |
|---|---|---|
| Dark look all day (§3) | Done | `HomeView.checkNight` |
| Focus vs selection (§4): white focus pill on tabs, white ring on shelf tiles | Done | `HomeView.drawLightTop`, `drawShelfTile` |
| Tonight line on game day (§5.1) | Done, as text beside the title (not yet a focusable card) | `HomeView.refreshTonight` |
| Followed teams, any ESPN team or a CFL team (§5.7) | Done in `config.properties` (`teams=`, up to 4) with `tools/espn_teams.py`; no on-TV picker yet | `Teams.java`, `SportsScores` |
| Recommendations row (home) | Kept from Free My TV, by decision | `Recs`, `HomeView` |
| Tonight card with *Watch live* (§5.1) | To do | |
| Setup flow (§5.5–5.9), Settings › Personalize (§5.10) | To do | |
| USB import/export and guest mode (§5.11, §5.12, §7.3) | To do | |
| Empty and error states (§5.13–5.16) | To do | |
| Accent colours, themes, Space Grotesk/Inter fonts (§3) | To do | |
