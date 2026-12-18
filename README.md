# Ender 3 v2 — Klipper Config

Backup of a working Klipper setup for a Creality Ender 3 v2 with:

| Part | Detail |
|---|---|
| Board | Stock 4.2.7 (CH340 USB serial @ 250000 baud) |
| Probe | BLTouch — `x_offset: -54.0`, `y_offset: -9.0` |
| Extruder | Orbiter 2.0 (`rotation_distance: 4.86885`, `pressure_advance: 0.0389`); Orbiter 1.5 / Sherpa Mini presets kept as comments |
| Nozzle | 0.4 mm |
| Z | Extended Z (max 300 mm), 80:16 reduction |
| Accelerometer | MPU9250 on Raspberry Pi I2C (`adxl345.cfg`) |
| Frontend | Mainsail + Moonraker + moonraker-timelapse |
| Slicer | OrcaSlicer profile `Klipper 0.4 - Ender3v2.orca_printer` |

## File map

| File | Purpose |
|---|---|
| `printer.cfg` | Main config, includes the others |
| `bed-leveling.cfg` | `[bed_mesh]`, `[bed_screws]`, `[safe_z_home]` |
| `mainsail.cfg` | Mainsail macros (PAUSE / RESUME / CANCEL_PRINT / park), `virtual_sdcard` |
| `macros.cfg` | Custom macros (START_PRINT, END_PRINT, PID tune, M600, ...) |
| `adxl345.cfg` | MPU9250 accelerometer + resonance tester (**disabled** in printer.cfg, re-enable to re-tune) |
| `moonraker.conf` | Moonraker server config (port 7125, Mainsail/timelapse update managers) |
| `timelapse.cfg` | Symlink → `/home/pi/moonraker-timelapse/...` (resolves once Moonraker-Timelapse is installed via KIAUH as user `pi`) |
| `Klipper 0.4 - Ender3v2.orca_printer` | OrcaSlicer printer/filament/process bundle |
| `.moonraker.conf.bkp` | Old backup, not used |

> ⚠️ These files were tuned on one specific machine. The BLTouch offsets, Z offset (`1.463`), bed mesh, input shaper (mzv X @ 47.2 Hz, ei Y @ 43.8 Hz) and PID values are machine-specific — re-calibrate after installing on different hardware.

## Requirements

- Debian-based system (e.g. Raspberry Pi OS Lite) — **no pre-made MainsailOS image needed**; the stack is installed with [KIAUH](https://docs.mainsail.xyz/setup/kiauh/)
- SSH access to the Pi
- Klipper firmware flashed on the printer board (see below)

## Install (via KIAUH)

### 1. Install Klipper, Moonraker and Mainsail

```bash
sudo apt-get update && sudo apt-get install git -y
cd ~ && git clone https://github.com/dw-0/kiauh.git
./kiauh/kiauh.sh
```

In KIAUH's menu choose **Install** and install **Klipper** → **Moonraker** → **Mainsail** (accept the recommended prompts).

KIAUH's default folder layout matches this config: `~/klipper_config` (configs) and `~/gcode_files` (print files).

### 2. Copy the config files

```bash
# on the Pi, in the config dir
cd ~/klipper_config

# keep KIAUH defaults as fallback
mv printer.cfg printer.cfg.orig 2>/dev/null

# copy from this repo (clone, or scp from your Mac)
# scp -r user@mac:ender3v2/klipper_config/{printer.cfg,bed-leveling.cfg,mainsail.cfg,macros.cfg,adxl345.cfg,moonraker.conf} ~/klipper_config/
```

Then **edit `moonraker.conf`**:

- `[server]` CORS domain has a hardcoded IP (`192.168.1.82:8080`) — replace with your Pi's IP, or remove the line.
- `trusted_clients` includes `100.0.0.0/8` (Tailscale). Keep it if you use Tailscale.

### 3. Check the paths

KIAUH's default layout (`~/klipper_config` + `~/gcode_files`) already matches this config:

- **`mainsail.cfg`** — `virtual_sdcard` points to `/home/pi/gcode_files`: correct if your user is `pi`. If your username differs, change it; if you installed with the newer `printer_data` structure, use `~/printer_data/gcodes` instead.
- **`timelapse.cfg`** symlink → `/home/pi/moonraker-timelapse/...`: only resolves if installed as user `pi` (see step 7).

### 4. Set the MCU serial port

```bash
ls /dev/serial/by-id/
```

Put your printer's id into `printer.cfg`:
```ini
[mcu]
serial: /dev/serial/by-id/<your-device-id>
```

### 5. Firmware (only if flashing the board yourself)

Typical menuconfig for the stock 4.2.7 board:

```
Enable extra low-level configuration options
Micro-controller Architecture: STMicroelectronics STM32
Processor model: STM32F103
Bootloader offset: 28KiB bootloader
Clock Reference: 8 MHz crystal
Communication interface: USART1 (on PA10/PA9)   # the CH340 USB port
```

Flash the resulting `klipper.bin` with the Ender 3 v2 standard SD-card method (rename to `firmware.bin`, insert card, reboot).

### 6. Start it

```bash
sudo systemctl restart klipper moonraker
```

Open Mainsail (`http://<pi-ip>` — KIAUH serves it on port 80) → check the console has no config errors, then **Firmware Restart**.

### 7. Optional: timelapse

In KIAUH's menu: **Install → Moonraker-Timelapse** (installs to `~/moonraker-timelapse`, which makes this repo's symlink resolve). Then uncomment `[include timelapse.cfg]` in `printer.cfg`.

## First-run checklist

Run in this order from Mainsail:

1. **Home all axes** (`G28`) — safe Z home at `117.5, 117.5`, verify it doesn't crash.
2. **Z offset** — `PROBE_CALIBRATE`, paper test, `TEST Z` a few times, `SAVE_CONFIG`.
3. **Bed screws** — macro `SCREWS_ADJUST` (wraps `BED_SCREWS_ADJUST`), positions in `bed-leveling.cfg`.
4. **Bed mesh** — `BED_MESH_CALIBRATE`, then `SAVE_CONFIG` (stores 5×5 mesh, 46–180 × 30–205).
5. **PID tune** — `EXTRUDER_PID_TUNE VALUE=200` (or your PLA temp) and `BED_PID_TUNE`, then `SAVE_CONFIG`.
6. **Input shaper** (needs MPU9250 wired to Pi I2C + rpi host mcu):
   - uncomment `[include adxl345.cfg]` in `printer.cfg`,
   - `TEST_RESONANCES AXIS=X` / `AXIS=Y`, then `SHAPER_CALIBRATE`, `SAVE_CONFIG`.
7. **Test print** — mesh auto-loads at boot via the `bed_mesh_init` delayed gcode, and `START_PRINT` also loads it.

## Macros

Custom (`macros.cfg`):

| Macro | What it does |
|---|---|
| `START_PRINT BED_TEMP=60 EXTRUDER_TEMP=190` | Full print start: preheat, home, load mesh, prime |
| `END_PRINT Z_END=<mm>` | Park, heaters off, steppers off (Z_END required) |
| `SCREWS_ADJUST` | Bed screw leveling |
| `DO_PROBE` | Single probe at current position |
| `BED_PID_TUNE` | `PID_CALIBRATE` bed @ 60 °C |
| `EXTRUDER_PID_TUNE VALUE=200` | `PID_CALIBRATE` hotend @ temp (default 200) |
| `M600` | Filament change (retract, park at 50,0; raises, 2 h idle timeout) |
| `TOP_LEFT` / `TOP_RIGHT` / `BOTTOM_LEFT` / `BOTTOM_RIGHT` | Move to bed corners |
| `STOP_MOTOR` | `M84` |

Mainsail macros (`mainsail.cfg`): `PAUSE`, `RESUME`, `CANCEL_PRINT` — with toolhead parking.

## Slicer setup

**OrcaSlicer:** File → Import → Import Config… → select `Klipper 0.4 - Ender3v2.orca_printer`. It contains the printer, filament (PLA/PETG/TPU/PA-CF) and process presets.

The profile's machine g-code calls the macros:

- Start: `start_print BED_TEMP=[bed_temperature_initial_layer_single] EXTRUDER_TEMP=[nozzle_temperature_initial_layer]`
- End: `end_print Z_END={min(max_layer_z+50, printable_height)}`

If you use another slicer, it must call `START_PRINT` with those parameters and `END_PRINT` with `Z_END`.

## Notes / gotchas

- `min_extrude_temp: 0` in `printer.cfg` allows cold extrusion — deliberate for this setup, but a safety tradeoff. Set `min_extrude_temp: 170` for safety.
- `position_endstop: -3` / `position_min: -10` on X are intentional (endstop offset after mods), not typos.
- `bed-leveling.cfg` mesh max is 180×205 — smaller than the full bed, matched to the saved mesh profile.
- The `#*# SAVE_CONFIG` block at the bottom of `printer.cfg` is auto-generated; never hand-edit it.
