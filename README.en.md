# klipper-multiboard

One firmware config per board — instead of the single `.config` that Klipper
overwrites on every `make menuconfig`.

*[Deutsche Fassung](README.md) — the in-depth guide is currently German only.*

---

## The problem

Klipper stores its Kconfig selection in `~/klipper/.config` and builds into
`~/klipper/out/`. There is exactly **one** of each. Anyone running more than a
single MCU — a mainboard plus toolhead boards, a multi-toolhead setup, a second
machine on the same host — clicks through `menuconfig` for every board after
every `git pull`, hoping not to miss a setting.

The annoying part isn't the build. It's **reproducing** the selection.

## The fix

Klipper's Makefile lets you redirect both:

```make
KCONFIG_CONFIG   # path of the config file  (default: ~/klipper/.config)
OUT              # build directory          (default: out/, trailing slash!)
```

Each board gets its own persistent config and its own build directory. An
update then becomes:

```bash
cd ~/klipper && git pull
./klipper-build.sh flash all
```

You only need `menuconfig` when the hardware changes. New Kconfig options
introduced by an update are picked up non-interactively by `olddefconfig`.

Configs and builds live **outside** `~/klipper`, so the repo stays clean and
`git pull` never hits a conflict.

## What else it does

* **Flashes through Katapult instead of `make flash`**, working around a timing
  bug in Klipper's `flash_usb.py` that reports
  `No DFU capable USB device available` while the board is sitting happily in
  its bootloader. See [Troubleshooting](#troubleshooting) below.
* **One board type, any number of devices.** Six identical toolhead boards
  share one config and one firmware image. Devices are matched by the chip ID
  embedded in the `by-id` path — the only key that stays unambiguous when the
  boards are identical.
* **The Klipper service always comes back**, even if a board fails or you hit
  Ctrl-C. A failed board no longer aborts the whole run; failures are collected
  and reported at the end.
* **`status` surfaces version drift** — what is built, what is on each chip,
  and which MCUs on the host the script does not manage at all.

## Install

```bash
git clone https://github.com/Droidenwerkstatt/klipper-multiboard-flash.git ~/klipper-multiboard
chmod +x ~/klipper-multiboard/klipper-build.sh
```

Requirements: Klipper in `~/klipper`, `bash`, `python3` with `pyserial` (every
Klipper install has it), and for the Katapult path
`~/klipper/lib/katapult/flashtool.py`, which ships with Klipper.

## Quick start

```bash
cd ~/klipper-multiboard

# 1. Which MCUs are attached?
./klipper-build.sh usb

# 2. Create a config for a board (opens menuconfig)
./klipper-build.sh new octopus

# 3. Register its devices
echo /dev/serial/by-id/usb-Klipper_stm32f446xx_XXXX-if00 \
     > ~/klipper_boards/octopus.devices

# 4. Rehearse first
DRY_RUN=1 ./klipper-build.sh flash octopus

# 5. For real
./klipper-build.sh flash octopus
```

## Commands

| Command | Effect |
|---|---|
| `new <board>` | Create a config (opens `menuconfig`) |
| `menu <board>` | Edit an existing config |
| `build <board>\|all` | `olddefconfig` + build |
| `flash <board>\|all` | Build + flash every device of that board |
| `usb` | List attached USB MCUs |
| `list` | Known boards and device counts |
| `status` | Host vs. firmware version per chip |
| `clean <board>\|all` | Remove build dir (configs are kept) |
| `version` | Script version |

## Environment variables

| Variable | Default | Effect |
|---|---|---|
| `KLIPPER_DIR` | `~/klipper` | Klipper source tree |
| `CONFIG_DIR` | `~/klipper_boards` | Where `.config` files live |
| `BUILD_DIR` | `~/klipper_builds` | Where builds go |
| `KLIPPER_SERVICE` | `klipper` | systemd service paused while flashing |
| `FLASH_METHOD` | `auto` | `auto` \| `katapult` \| `make` |
| `BOOTLOADER_WAIT` | `20` | Seconds to wait for the bootloader |
| `DRY_RUN` | `0` | `1` = flash nothing, only show the steps (still stops Klipper briefly) |
| `FORCE` | `0` | `1` = always do a full rebuild |

## Layout

```
~/klipper_boards/
    octopus.config       Kconfig selection      <- back this up
    octopus.devices      by-id paths
    nhk36.config
    nhk36.devices
~/klipper_builds/
    octopus/klipper.bin  build output
    octopus/.flashed     what went to which chip, and when
```

The `.config` files are the valuable part. Keeping them in their own git repo
alongside `printer.cfg` gets you most of the way to a reproducible printer.

## Troubleshooting

### `No DFU capable USB device available` even though Katapult is installed

In `scripts/flash_usb.py`, Klipper sends the 1200-baud reset and then calls
`wait_path()`, which waits 100 ms and checks whether the sysfs path exists —
but that is still the path of the **old** Klipper device. If the board has not
detached yet, the path is still there, `wait_path()` falsely reports "Device
reconnect", and `detect_canboot()` then reads `idVendor`/`idProduct` from that
stale entry. It sees `1d50:614e` (Klipper) instead of `1d50:6177` (Katapult),
concludes there is no Katapult, and falls back to `dfu-util` — which finds no
DFU device, because the board is in Katapult, not DFU.

So the error points at DFU while the actual problem is misdetection. The 100 ms
window usually holds for a directly attached board; behind a USB hub or on a
busy host it does not.

This script bypasses `flash_usb.py` for flashing: it locates the Katapult
device by chip ID, requests the bootloader via `flashtool.py -r` when needed,
polls actively for up to `BOOTLOADER_WAIT` seconds, and then flashes with
`flashtool.py` directly.

### A board is stuck in its bootloader

Harmless. `lsusb | grep -Ei "1d50|0483"` — `1d50:6177` is Katapult,
`0483:df11` is the STM32 ROM DFU. Either way the next `flash` run detects that
the board is already in a bootloader and flashes it directly.

### New Klipper version, but nothing gets built

`make` only rebuilds when firmware sources have changed. If an update only
touches host software or docs, it reports `Nothing to be done for 'all'` and
the old version string stays in the firmware. Since 1.0.1 the script compares
the built version with the host and does a full rebuild if they differ. To
force one: `FORCE=1 ./klipper-build.sh build all`.

### `out-octopusklipper.elf` and similar oddities

`OUT` without a trailing slash. Make concatenates the filename directly.

## Tested with

BigTreeTech Octopus (STM32F446, Katapult over USB) and LDO Nitehawk-36
(RP2040, Katapult over USB) on a Voron 2.4 with Stealthchanger.

Nothing here is hardware-specific: `KCONFIG_CONFIG` and `OUT` apply to every
board Klipper supports. Reports from other hardware are welcome — especially
CAN setups, for which the `.flash` hook exists but has seen little real use.

## License

MIT — see [LICENSE](LICENSE).

Klipper and Katapult are separate projects under GPLv3. This script invokes
them but contains no code from either.
