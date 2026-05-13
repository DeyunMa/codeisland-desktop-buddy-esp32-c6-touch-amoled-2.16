# ESP32-C6 Touch AMOLED 2.16 回刷测试记录

时间：2026-05-13 22:08 CST

## 当前设备

- 硬件：Waveshare ESP32-C6-Touch-AMOLED-2.16
- 串口：`/dev/cu.usbmodem11401`
- 芯片：ESP32-C6
- Flash：16MB

## 已完成的 CodeIsland Buddy 改造进度

- 已将根目录固件改为 CodeIsland Buddy BLE 协议。
- 已保留 4 个 mascot：`Claude`、`Codex`、`Gemini`、`OpenCode`。
- 已清理根目录其他不需要的 mascot 头文件。
- 已修复 CodeIsland 扩展帧解析问题：`0xFB` message preview、`0xFC` workspace 不再覆盖当前 mascot。
- 已确认 CodeIsland 连接后能识别为 `Codex`：串口出现 `agent=Codex(#1)`。
- 当前可用显示版本使用 `Arduino_CO5300` 驱动；虽然不是官方 SH8601 驱动，但当前屏幕可见。
- 已修复绿色边框：每帧将画布外区域刷黑。
- 当前显示偏移参数：横向右移 `10px`，纵向上移 `10px`。

## 当前仍未完成/待处理

- 三个物理按钮还未适配真实 GPIO。
- 屏幕驱动仍需后续专项判断：CO5300 可见但不是官方驱动；SH8601 版本曾出现黑屏/不可见问题。
- 未做长时间稳定性测试。

## 初始状态备份

全量 Flash 备份文件：

```text
hardware-state/backups/esp32-c6-touch-amoled-2.16-current-flash-20260513-203100.bin
```

SHA-256：

```text
e41983ebeb7472082ffe23d1d94bf5bc4ab83d6db0989ef8dfd29def6eae5684
```

校验命令：

```bash
shasum -a 256 -c hardware-state/backups/esp32-c6-touch-amoled-2.16-current-flash-20260513-203100.bin.sha256
```

## 本次回刷测试命令

```bash
hardware-state/.venv/bin/python -m esptool \
  --port /dev/cu.usbmodem11401 \
  --baud 921600 \
  write_flash 0x0 hardware-state/backups/esp32-c6-touch-amoled-2.16-current-flash-20260513-203100.bin
```

## 注意

这次回刷会覆盖当前 CodeIsland Buddy 固件，恢复到备份时的完整 flash 状态。
如果回刷成功，后续仍可用 PlatformIO 再刷回 CodeIsland Buddy 当前改造版。

## 本次回刷测试结果

时间：2026-05-13 22:10 CST

结果：成功。

关键结果：

```text
Wrote 16777216 bytes ... at 0x00000000
Hash of data verified.
Hard resetting via RTS pin...
```

回刷后串口仍可见：

```text
/dev/cu.usbmodem11401
/dev/tty.usbmodem11401
```

结论：当前 16MB 全量备份可以完整写回设备。后续如果需要恢复初始状态，可以复用本文档中的回刷命令。
