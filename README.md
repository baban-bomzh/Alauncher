# Alauncher
# Dota 2 AHK Combos v1.0

One-key ability combos for Dota 2 (All Pick / Turbo) using AutoHotkey v2.0.
Pure `SendInput` — no memory reading, no injection, no overlay.

## Heroes

- **Arc Warden** (`combos/arc_warden.ahk`) — Magnetic Field → Spark Wraith → Flux → Tempest Double → RMB
- **Huskar** (`combos/huskar.ahk`) — Life Break → Inner Fire → RMB (optional Blade Mail)
- **Tinker** (`combos/tinker.ahk`) — Defense Matrix → Laser → Heat-Seeking Missile → Rearm
- **Invoker** (`combos/invoker.ahk`) — Tornado → EMP → Meteor → Blast → Sunstrike
- **Phantom Lancer** (`combos/phantom_lancer.ahk`) — Spirit Lance → Doppelganger → RMB

## Unified script

`unified/dota_combos.ahk` — one trigger `A`, switch hero with `F1–F4`:

| Key | Hero |
|---|---|
| `F1` | Arc Warden |
| `F2` | Huskar |
| `F3` | Tinker |
| `F4` | Invoker |
| `F5` | Script ON / OFF |
| `F6` | AP / Turbo |

## Requirements

- [AutoHotkey v2.0](https://www.autohotkey.com/) (not v1)
- Dota 2 in **Borderless Window** (SendInput does not reach Fullscreen Exclusive)
- Quick Cast enabled (or set `QUICK_CAST := false` in the script)

## Usage

1. Run the `.ahk` script for your hero (double-click).
2. Put cursor on the target and press the trigger key (`A` for Arc/Huskar/Tinker/Invoker, `S` for Phantom Lancer).
3. `F2` — ON/OFF · `F3` — AP/Turbo · `F4` — Reload · `F12` — Exit.

Run **one script at a time**, or use `unified/dota_combos.ahk` to avoid overlapping hotkeys.

## Tuning

All settings are constants at the top of each script:

- `STEP_AP` / `STEP_TURBO` — delay between casts (ms)
- `JITTER` — random ± ms
- `CAST_HOLD` — key hold time (ms)
- `QUICK_CAST` — true/false
- `ONLY_IN_DOTA` — fire only when `dota2.exe` is active

## Known limits

- Scripts are blind: they do not read cooldowns or mana. Pressing the key on cooldown shows *Ability not ready*.
- Fullscreen Exclusive is not supported — use Borderless Window.
- Do not press the trigger key while typing in chat; turn the script off with `F2`.

## Disclaimer

For educational use. AutoHotkey macros may be treated as automation under game rules; use at your own risk and test on a secondary account.
