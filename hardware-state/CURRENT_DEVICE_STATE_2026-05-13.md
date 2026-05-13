# CodeIsland Buddy Hardware State Snapshot

Date: 2026-05-13 20:31 CST

## Purpose

This snapshot records the current state before modifying or flashing the device for CodeIsland Buddy.

## Device

- Product assumption: Waveshare ESP32-C6-Touch-AMOLED-2.16, battery version
- USB port: `/dev/cu.usbmodem11401`
- TTY port: `/dev/tty.usbmodem11401`
- USB product: `USB JTAG/serial debug unit`
- USB vendor: `Espressif`
- USB serial number: `98:A3:16:A5:CF:8C`

## esptool Identification

- Tool: `hardware-state/.venv/bin/python -m esptool`
- Chip: `ESP32-C6 (QFN40)`
- Revision: `v0.2`
- Features: `Wi-Fi 6, BT 5 (LE), IEEE802.15.4, Single Core + LP Core, 160MHz`
- Crystal frequency: `40MHz`
- USB mode: `USB-Serial/JTAG`
- MAC: `98:a3:16:ff:fe:a5:cf:8c`
- Base MAC: `98:a3:16:a5:cf:8c`
- Flash size: `16MB`

## Current Runtime Observations

- USB connection is working and stable.
- BLE system list did not show `Buddy-XXXXXX` before CodeIsland Buddy firmware work.
- Serial monitor at `115200` produced no visible output during a short read.
- The workspace root `/Users/mdy/Code/my-own/claude-buddy` is not itself a git repo; nested projects such as `CodeIsland` are separate git repos.

## Flash Backup

Full flash was read before any CodeIsland Buddy flashing.

- Backup binary: `hardware-state/backups/esp32-c6-touch-amoled-2.16-current-flash-20260513-203100.bin`
- Size: `16777216 bytes` / `16MB`
- SHA-256: `e41983ebeb7472082ffe23d1d94bf5bc4ab83d6db0989ef8dfd29def6eae5684`

Logs:

- `hardware-state/backups/esptool-chip-id-20260513-203100.log`
- `hardware-state/backups/esptool-flash-id-20260513-203100.log`
- `hardware-state/backups/esptool-read-flash-20260513-203100.log`

## Restore Command

Only run this if intentionally restoring the current/original flash image:

```bash
cd /Users/mdy/Code/my-own/claude-buddy
hardware-state/.venv/bin/python -m esptool \
  --port /dev/cu.usbmodem11401 \
  --baud 921600 \
  write_flash 0x0 hardware-state/backups/esp32-c6-touch-amoled-2.16-current-flash-20260513-203100.bin
```

This restore command rewrites flash. Do not run it during normal CodeIsland Buddy development unless rollback is required.
