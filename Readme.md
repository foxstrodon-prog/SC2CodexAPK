# SC2 Codex – Patch Notes & APK Releases

Welcome to **SC2 Codex**! This is a free, offline-first tactical companion app built for *StarCraft II* players across Android phones, tablets, and Wear OS smartwatches—designed for pre-set match build reminders, live late-start catch-up timers, instant matchup scouting windows, live army counter & upgrade breakpoint math, and zero-clutter dark readability.

- **Latest Android APK (`v0.0.1.005`):** [SC2Codex-direct-v0.0.1.005.apk](apk/SC2Codex-direct-v0.0.1.005.apk) · [**Download Latest Release**](https://github.com/foxstrodon-prog/SC2CodexAPK/releases/latest)

---

### What's New in Version 0.0.1.005 (Build #5)

- **Accurate Elapsed Build Timer:** Switched the live build clock to monotonic elapsed time so pauses, time nudges, and screen sleep stay accurate without drifting behind a match.
- **Build Step Buzz & Saved Switch:** Added haptic step cues (a light tick 5 seconds before a step and a firm buzz when due), silent on manual time jumps and catch-up, with a saved **Step Buzz** switch on phone and watch. Buzz cues require the companion screen to stay open.
- **Companion Timer Layout Polish:** Enlarged tabular clock digits so time never shifts sideways and added a next-step countdown line directly below the clock on phone and watch.

#### Version 0.0.1.004 (Build #4)

- Fixed upgrade breakpoint side ownership and summary formatting in army counters.
- Reduced memory allocations during matchup counter and breakpoint evaluations.
- Improved screen layout alignment, header spacing, and visual consistency across phone and watch.

#### Version 0.0.1.003 (Build #3)

- **Purple Book & Bug Tactical Emblem:** New royal-purple Codex & Carapace Bug launcher and header icon accented with crimson-red and golden-yellow highlights, including full Android monochrome themed-icon support.
- **Live Match Timer with Late-Start Catch-Up:** Start from `0:00` or jump straight to any active ladder clock (`0:45`, `1:30`, `+/-5s` & `+/-15s` nudges, or custom `M:SS` entry) to see your exact target supply, due catch-up steps, and live top-to-bottom build reminders.
- **Pre-Set Match Build Companion:** Lock in your go-to matchup build order before queuing so it sits ready on the Home screen and launches directly into the focused desk-side Live Build Tool during a match.

#### Version 0.0.1.002 (Build #2)

- Added an in-app Patch Notes viewer inside the About screen.
- Bundled offline release history so version notes load without internet access.
- Added Wear OS rotary scrolling support in the Patch Notes dialog.

#### Version 0.0.1.001 (Build #1)

- **Deep Koprulu Tactical Shell & Faction Accents:** Launched the adaptive phone & Wear OS UI with AMOLED dark surfaces and race-coded accents for **Terran** (`#38BDF8`), **Zerg** (`#C084FC`), and **Protoss** (`#FACC15`), plus Pinned & Recent matchup quick-access cards.
- **All 9 Matchups & 54 Verified Build Orders (`B1–B3` & `E1–E3`):** Full LotV tactical decks across `TvT`, `TvZ`, `TvP`, `ZvT`, `ZvZ`, `ZvP`, `PvT`, `PvZ`, and `PvP`, each featuring tech-validated chronological timelines, `4:00 / 6:00 / 8:00` macro benchmarks, and real-time economy income/gas-burn saturation calculations.
- **3-Window Chronological Scouting HUD (216 Triggers):** Interactive `W1` Opener (`1:15–2:30`), `W2` Mid-Game Tech (`3:00–4:45`), and `W3` Late Transition (`5:30+`) selectors that dynamically surface safety alerts, inject override timeline steps, trigger `RE-ROUTE` warnings for blind-countered lab builds, and load scouted enemy comps straight into the Counter Simulator.
- **Live Army Counter & Upgrade Breakpoint Engine (126 Matchup Matrix Entries):** Adjust enemy Attack/Armor/Shield tiers (`+0..+3`), player upgrades, and signature tech toggles (`Chitinous Plating`, `Combat Shields`, `Resonating Glaives`, `Psionic Storm`, etc.) to inspect hits-to-kill flips, priority queues, and engagement checklists.
- **Unit, Structure & Upgrade Omnibus + Ladder Maps (152 Entries & 156 Offline Icons):** Searchable offline encyclopedia covering `57` units, `48` structures, `47` upgrades, `3` race macro mechanics, `8` ladder maps, and an interactive Upgrade Breakpoint Lab.
- **Hardened Direct Auto-Updater & Dual-Flavor Separation:** Integrated HTTPS-only GitHub Releases checking (`foxstrodon-prog/SC2CodexAPK`) with DataStore `ETag` (`304`) caching, exact byte-length verification, `applicationId` + `versionCode` progression checks, SHA-256 signing certificate matching, a home-screen **Update Available** banner, and a 100% offline `store` flavor.

---

## Installation & Updating

1. Download the latest `.apk` from [**Releases**](https://github.com/foxstrodon-prog/SC2CodexAPK/releases/latest) (or from the [`apk/`](apk/) folder above) onto your Android device (`Android 8.0+` / Wear OS).
2. Open the `.apk` to install **SC2 Codex `v0.0.1.005`**.
3. For future updates (`v0.0.1.006+`), open the app and tap the **Update Available** banner on the home screen (or navigate to **About & Updates -> Check for Updates**) to download, verify, and upgrade in-place.

---

## Legal

> *StarCraft II* and all associated factions, units, structures, and game terms are trademarks or registered trademarks of Blizzard Entertainment, Inc. SC2 Codex is an independent community fan project and is not affiliated with, endorsed by, or sponsored by Blizzard Entertainment.
