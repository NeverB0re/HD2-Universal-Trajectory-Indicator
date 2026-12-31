# Universal Trajectory Indicator — Technical Reference Notes

Consolidated engineering notes from prior research and development milestones (originally split across `PLAN.md`, `WEAPON_ARCS_PLAN.md`, `GRENADE_MODEL.md`, `CROSSHAIR_AIM_FINDINGS.md`, `WEAPON_MUZZLES.md`, `WEAPON_MODEL_FAMILIES.md`, `NATIVE_PROJECTILE_RESEARCH.md`, `DEVELOPMENT_STEPS.md`, and audit files).

## 1. Architecture & Compatibility Constraints
- **Runtime**: PUC-Rio Lua 5.1 (no `ffi`, `bit`, `jit`, `goto`) on **Chef Shared Loader 1.4.0+** (live Steam build).
- **Lua 5.1 Local Limit**: Main chunk is near the 200-local limit (~144 top-level `local` declarations). Keep new state/helpers inside existing tables (`AIMING`, `grenade`, etc.).
- **Headers & Coexistence**:
  - `-- HD2-Addon: mods/codex/throwable_arcs`
  - `-- HD2-Requires: chef-shared-loader >= 1.4.0`
  - `-- HD2-Keep-On-Crash: yes`
  - Entry guard immediately returns `nil` when invoked without a valid Chef helper table (`call_kind` + `camera`), preventing errors or global pollution under MDL3 + Chef Hand-off or Boot Mod Loader.
- **Render Scale / AA**: Below native Render Scale with Anti-Aliasing off, the engine clips 3D world lines to a corner of the screen; Anti-Aliasing must be enabled. Line width is simulated via `2W - 1` parallel lines spaced 0.5 render pixels apart.

## 2. Weapon Aiming & Toggle Aim Model
- **Aim Target (`rm_qp0d` = `bdc1cb8a`)**: Replicated avatar network field holding the exact world point the weapon is aimed at. Tracked shots matched muzzle -> `bdc1cb8a` within `0.05–0.49°` including fast turns.
- **Crosshair Line Point (`x4joxek` = `af97ede7`)**: Point on the camera's own crosshair ray; used to detect first-person camera mods (`AIMING.camera_moved`) and as first-person fallback.
- **First-Person Lead**: `bdc1cb8a` lags by ~0.04 s; first-person arcs extrapolate `0.04 s` ahead (smoothed over `0.03 s`, capped at `25°`).
- **Fallback Chain**: `bdc1cb8a` -> `aim_constraint_target` (up to `4.6°` error within 20 m) -> camera line at 100 m.
- **Toggle Aim (`rmgiapw` = `6ff0e58a`, added in 1.3.0)**: Three 64-bit hex-string words (`{w1, w2, w3}`). Word 2 aiming bit is **bit 18** on pre-8.0 builds (`26088801`, `26251122`) and **bit 19** on Update 8.0.0 (`26926980`), Hotfix 8.0.1 (`27243501`), and newer. Always validate `type(f) == 'table' and type(f[2]) == 'string' and #f[2] == 16`; never pass to `Vector3`.
- **Type Safety**: `98b4aaf0`, `6ff0e58a`, `c20428c6`, `6d1d5cfb` return Lua tables; always guard `Vector3` fields with `Script.type_name == 'Vector3'` before calling `Vector3.to_elements`.
- **Held-Weapon Selection**: Compares all watched player weapon roots (`src/weapon_units.lua`, 107 named roots from `tools/generate_weapon_units.py`) before filtering by ballistic support so holstered supported weapons cannot override unsupported weapons (Sterilizer, Cremator, etc.). Suppressed on the ship and when operating emplacements.

## 3. AR/GL-21 One-Two Underbarrel Detection
- **Unit**: `a955c4ea6f6d4203` (`assault_rifle_grenadier`).
- **Network Type (1.3.0 fix)**: Strictly scoped to `na3ik9` (`3244dc49`, declaring `if5_pz` = `49c250a6` and `position` = `8bbeb160`, verified in 8.0.1 `generated.network_config` and NarrowHUD `07_weapon.lua`). Underbarrel active when `math.floor(fm / 8) % 2 == 1`. If multiple live `na3ik9` objects are owned, selects the one closest to the held unit (guarded `Vector3` `position`), falling back to highest object ID.
- `src/weapon_types.lua` is kept synced with 8.0.1 `if5_pz` types (`+24` added, `bsb6dbb` removed).

## 4. Throwables: Stratagems, C4 & Grenades
- **Camera-Relative Basis**: `ThrowInfo.throw_angle_offset` and 46 measured throws confirm throwables launch relative to camera forward (median yaw `0.00`), NOT the weapon aim field.
- **Stratagems**: `SPEED = 22 m/s`, `LIFT = 7.8°`, `RELEASE_UP = 0.4 m`, `GRAVITY = 9.81 m/s²`, Servo-Assisted / Desert Stormer armour multipliers via `src/armour_table.lua`.
- **C4**: Detonator unit `51f50d6321f52f3d`, hand pose `C4_GRIP = 42`, `C4_SPEED = 22.4 m/s`, `C4_LIFT = 4.4°`, `C4_RELEASE_UP = 1.0 m`, mode read via `C4_TYPE = 'kbv6zx'` (`ozvglfc`, `g5g7b9d`, `n5jmvf`) with HUD DEPLOY/DETONATE icon textures.
- **Grenades**: Per-kind flight learning persisted via `chef.save_table('grenade_throws6', ...)` with fixed drag profiles (`src/grenade_profiles.lua`), seeded defaults, and median filtering.
- **Custom Grenade Throw Key (1.3.0)**: F9 `grenade_key` choice (`G`, Mouse 3/4/5 via `chef.mouse_down` `middle`/`extra_1`/`extra_2` + aliases, common keyboard keys, `Custom key below` via `chef.bind('grenade_key_custom')`, or `None`).

## 5. Stable Build Stripping
- `build.py` automatically strips `-- DEVELOPMENT_WEAPON_TRACE_BEGIN/END`, `-- DEVELOPMENT_VEHICLE_TRACE_BEGIN/END`, and their `weapon_diagnostic` hooks whenever `VERSION` does not contain `-test.`. Unit tests call `built_source(development=True)` to cover both diagnostic and release paths.
