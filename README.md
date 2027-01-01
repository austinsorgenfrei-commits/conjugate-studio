# Conjugate Studio (v1.1.2)

A lightweight, **offline-first Progressive Web App (PWA)** for building, customizing, and logging Conjugate Method workouts with live **1RM + Bar Speed (VBT)** baseline weight calculations.

**Live App:** https://austinsorgenfrei-commits.github.io/conjugate-studio/

## Install on Your Phone
1. Open the app URL in **Safari (iPhone)** or **Chrome (Android)**.
2. **iPhone:** Tap **Share** → **Add to Home Screen** → **Add**.
3. **Android:** Tap **⋮ Menu** → **Install app** (or **Add to Home screen**).

It launches full-screen and works **100% offline** in gyms with poor signal.

## Features (v1.1.2)
- **Per-Set Cardio Intervals & Color-Coded Interval Timer:** Cardio exercises show desired **Rounds**, **High (s)**, **Low (s)** (or steady-state duration) instead of weights in both **Builder** and **Train & Log**. Each set/round has its own **`▶`** timer button using that row's custom **High / Low** times (plus a quick **`▶ Start R{next}`** button for the next incomplete set). Starting a set timer captures that set's **total time**, turns **red** with an alert on **HIGH intensity**, switches to **blue** with a recovery alert on **LOW intensity**, pops up right under the active row, and auto-checks the set done when finished (with `Skip →`, `+15s`, and `Pause/Resume`).
- **12-Week Conjugate Program + Custom Split Builder:** Pre-loaded with 2 primary compounds + superset + giant set + optional finisher per workout, **Reverse Hyper** as a lower-body staple, multi-select granular muscle groups, and 6 split presets (5-Day, PPL, Arnold, Upper/Lower, PPL + Arms, 4-Day Conjugate).
- **Per-Set Workout Logger (`Train & Log`):** Collapsible block accordions, streamlined individual set logging (`Weight`, `Reps`, `RPE`), per-exercise editable **Target RPE** (auto-derived from Conjugate wave/block targets and customizable per exercise in Builder or Log), **"Last Time"** reference & one-tap fill, live **`★ PR!`** detection, session **Readiness** & **Notes**, and **Screen Wake Lock**.
- **Inline Pop-Up Rest Timer & Custom Alerts (`Settings`):** Timer pops up right beneath the exercise initiating it (auto-starts on set check-off or manually via `Timer`), with `+15s`, `Pause/Resume`, and 6 offline Web Audio notifier styles (`Subtle Chime`, `Double Beep`, `Gym Bell`, `Long Alarm`, `Vibrate Only`, `Visual Only`), volume, repeat pattern, and vibration controls.
- **Equipment Auto-Tailor & Dynamic Exercise Bank:** Includes **Plate-Loaded Machines (Hammer Strength)** presses & pulls, **Reverse Hyper**, **Custom Equipment Manager**, joint-friendly filters, preferred lift anchors, reusable/default gym profile across programs, **`★ Favorite` / `⊘ Hide`** toggles, scoped **`Update w/ Equip`** buttons (whole program / week / day / block in Builder; day-only in Log) with auto-restore, and guarded **`⇄ Swap`** modal with deviation acknowledgment.
- **How-To Form Guides & Acronyms Glossary:** Offline form cues, Start → Finish SVG movement diagrams, video/photo links, and a searchable 50-term **Glossary** under **⋮**.
- **Progress Charts, Units, Undo & Sharing:** Offline SVG **Weekly Sets Completed** & **Estimated 1RM Trends** charts, **PR Log** table, **`lbs ↔ kg`** toggle, 5.5s **Undo** toast on deletions, **CSV** (Google Sheets-ready), **JSON Backup/Import**, and compressed **Share Program Link** URLs (personal logs stripped).

## Privacy
All programs, 1RMs, equipment profiles, and workout logs are stored **locally on your device** in `localStorage`. Nothing is sent to any server.
