# CodeIsland Desktop Buddy for ESP32-C6 Touch AMOLED 2.16

English | [中文](#中文)

A PlatformIO/Arduino firmware experiment that connects a Waveshare ESP32-C6-Touch-AMOLED-2.16 device to CodeIsland as a desktop buddy over BLE.

This repository is currently focused on a practical first milestone: make the device connect, display CodeIsland state, and keep the rendering path simple enough for the ESP32-C6.

## Hardware

Target device:

- Waveshare ESP32-C6-Touch-AMOLED-2.16
- ESP32-C6
- 2.16-inch 480 x 480 AMOLED panel
- USB serial flashing via the board USB-C port

Current firmware display strategy:

- Logical canvas: 184 x 224
- Physical panel: 480 x 480
- Scaled rendering: 2x, resulting in 368 x 448 content
- Current offset: +10 px X, -10 px Y
- Outside-canvas area is explicitly filled black to avoid the previous green border/halo.

## Supported Buddies

Only four CodeIsland sources are kept in this firmware:

- Claude
- Codex
- Gemini
- OpenCode

Unused mascot headers from the original experiment were removed from this hardware project to keep the firmware focused.

## BLE Protocol

The firmware uses the CodeIsland Buddy BLE protocol:

- Service UUID: `0000beef-0000-1000-8000-00805f9b34fb`
- Write characteristic: `0000beef-0001-1000-8000-00805f9b34fb`
- Notify characteristic: `0000beef-0002-1000-8000-00805f9b34fb`

The protocol semantics are intentionally kept compatible with CodeIsland. Rendering and animation behavior can be optimized separately without changing the BLE contract.

## Current Status

Working:

- Firmware builds with PlatformIO.
- Device can be flashed over USB serial.
- CodeIsland BLE frames are parsed.
- CodeIsland extension/control frames such as `0xFB` and `0xFC` are ignored safely instead of overwriting the current buddy source.
- Display path is visible on the tested device using the current Arduino GFX configuration.
- The green outer border issue was fixed by clearing the outside-canvas area to black.

Known limitations:

- The three physical buttons are not fully mapped yet.
- The current visible display path uses the tested working configuration, while official examples may refer to SH8601. Further panel-driver validation is still needed.
- Long-duration stability testing is still pending.
- The local full-flash factory backup is intentionally not committed to Git.

## Build

Install PlatformIO, then run:

```bash
platformio run -e codeisland_buddy_c6_216
```

If using the local Python environment created during development, run:

```bash
hardware-state/.venv/bin/python -m platformio run -e codeisland_buddy_c6_216
```

## Upload

Update `upload_port` in `platformio.ini` if your serial port is different, then run:

```bash
platformio run -e codeisland_buddy_c6_216 -t upload
```

Development used:

```text
/dev/cu.usbmodem11401
```

## Restore Note

Before modifying the hardware, a local full-flash backup was created and verified. The backup binary is not committed because it is a device/vendor firmware image. See:

- `hardware-state/CURRENT_DEVICE_STATE_2026-05-13.md`
- `RESTORE_TEST_2026-05-13.md`

These documents record the local restore process and verification result.

---

# 中文

这是一个面向 Waveshare ESP32-C6-Touch-AMOLED-2.16 的 CodeIsland Desktop Buddy 固件实验项目，使用 BLE 与 CodeIsland 通讯。

当前目标不是先追求复杂动画，而是先完成可用闭环：能刷机、能连接、能显示 CodeIsland 状态，并保持 ESP32-C6 上的渲染负载可控。

## 硬件

目标硬件：

- Waveshare ESP32-C6-Touch-AMOLED-2.16
- ESP32-C6
- 2.16 英寸 480 x 480 AMOLED 屏幕
- 通过板载 USB-C 口刷机和串口调试

当前显示策略：

- 逻辑画布：184 x 224
- 物理屏幕：480 x 480
- 2 倍缩放后内容区域：368 x 448
- 当前偏移：横向右移 10 px，纵向上移 10 px
- 画布外区域每帧刷黑，用于解决之前看到的绿色边框/光晕问题。

## 当前支持的 Buddy

这个固件只保留 4 个 CodeIsland 来源：

- Claude
- Codex
- Gemini
- OpenCode

其他无关 mascot 头文件已经从当前硬件项目中清理，避免固件逻辑继续膨胀。

## BLE 协议

固件使用 CodeIsland Buddy BLE 协议：

- Service UUID: `0000beef-0000-1000-8000-00805f9b34fb`
- Write characteristic: `0000beef-0001-1000-8000-00805f9b34fb`
- Notify characteristic: `0000beef-0002-1000-8000-00805f9b34fb`

协议语义保持和 CodeIsland 兼容。后续优化动画、帧率、局部刷新时，不应该改 BLE 协议边界。

## 当前状态

已完成：

- PlatformIO 工程可构建。
- 设备可通过 USB 串口刷机。
- 可以解析 CodeIsland BLE 帧。
- 已修复 `0xFB`、`0xFC` 等 CodeIsland 扩展/控制帧误覆盖当前 buddy 的问题。
- 当前显示配置在实测设备上可见。
- 已通过刷黑画布外区域修复绿色边框问题。

已知限制：

- 三个实体按钮还没有完成真实 GPIO 映射。
- 当前可见显示路径基于实测可工作的 Arduino GFX 配置；官方示例中的 SH8601 路径还需要后续专项验证。
- 还没有完成长时间稳定性测试。
- 本地完整原厂 Flash 备份不会提交到 Git 仓库。

## 构建

安装 PlatformIO 后运行：

```bash
platformio run -e codeisland_buddy_c6_216
```

如果使用开发过程中创建的本地 Python 环境，可以运行：

```bash
hardware-state/.venv/bin/python -m platformio run -e codeisland_buddy_c6_216
```

## 刷机

如果你的串口不同，先修改 `platformio.ini` 中的 `upload_port`，然后运行：

```bash
platformio run -e codeisland_buddy_c6_216 -t upload
```

本次开发使用的串口是：

```text
/dev/cu.usbmodem11401
```

## 回刷说明

修改硬件前，已经在本机创建并验证过完整 Flash 备份。备份二进制文件不提交到 Git，因为它属于设备/厂商固件镜像。相关记录见：

- `hardware-state/CURRENT_DEVICE_STATE_2026-05-13.md`
- `RESTORE_TEST_2026-05-13.md`

这两个文档记录了本机回刷流程和验证结果。
