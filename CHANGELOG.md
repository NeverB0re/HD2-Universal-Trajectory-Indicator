# Changelog

## 1.3.0 — 2026-12-31

Changes from 1.2.1:

- Add Toggle Aim support using the local avatar's aiming flag (bit 18 on pre-8.0 builds, bit 19 on Update 8.0.0 / Hotfix 8.0.1 builds `26926980` and `27243501`).
- Fix AR/GL-21 One-Two grenade-launcher trajectory staying stuck on when switching back to normal bullets by scoping underbarrel detection strictly to the One-Two network type (`na3ik9` / `3244dc49`) and active weapon object.
- Add F9 option `Grenade throw key` supporting `G` (default), Mouse 3/4/5 (`middle`, `extra_1`, `extra_2`), common keyboard keys, and a custom `chef.bind` keyboard/controller binding.
- Update `src/weapon_types.lua` for Update 8.0 / Hotfix 8.0.1 (+24 added, `bsb6dbb` removed).
- Add `-- HD2-Requires: chef-shared-loader >= 1.4.0`, `-- HD2-Keep-On-Crash: yes`, a safe non-Chef entry guard for Boot/MDL3 coexistence, and `M.version = VERSION` for Chef status/health reporting.
- Existing settings and learned grenade throws carry over.

## 1.2.1 — 2026-11-02

Changes from 1.2.0:

- Fix weapon arcs appearing while on the ship or operating an emplacement.
- Fix unwanted arcs below unsupported weapons, including the Sterilizer and Cremator, when aiming high or diving.
- Improve held-weapon detection so a holstered supported weapon cannot override the weapon actually being aimed.
- New logs use universal_trajectory_indicator.log. Existing settings and learned grenade throws carry over.
- Trajectory physics and grenade calibration are unchanged from 1.2.0.

Validation: user gameplay acceptance of 1.2.1-test.3 with Chef Shared Loader 1.5.1; automated checks and stable-package checks recorded in RELEASE_REVIEW_1.2.1.md.

## 1.2.0

- Renamed the mod to Universal Trajectory Indicator.
- Read weapon aim targets from the game instead of stance/distance corrections.
- Added optional first-person arcs, aim circles for selected rifles, per-weapon switches, arc width and solid arcs.

Earlier release notes are retained in NEXUS_EXTRAS.txt.
