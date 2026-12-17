# lvgl_micropython ESP32-S3 N16R8 + ILI9488 + FT6x36 + LVGL 9 编译指南

记录如何在 macOS + ESP-IDF v5.5.2 + MicroPython 1.27.0 下，为 ESP32-S3 N16R8（16MB Flash + 8MB Octal PSRAM）+ ILI9488 SPI 屏幕 + FT6x36 I2C 触摸编译并运行 LVGL 9 固件。

> 本文记录的是 2026 12 月实测可用的配置，ESP-IDF、MicroPython 版本和国内镜像源可能随时间变化。

## 适用硬件

- ESP32-S3 N16R8（16MB Flash，8MB Octal PSRAM）
- ILI9488 SPI 屏幕（MOSI=11, MISO=13, SCK=12, CS=10, DC=17, RST=18, BL=16）
- FT6x36 I2C 触摸（SDA=6, SCL=7，地址 0x38）

## 环境

- macOS（Intel / Apple Silicon 均可）
- ESP-IDF v5.5.2
- MicroPython v1.27.0
- LVGL 9.x

## 快速编译

```bash
cd lvgl_micropython
rm -rf lib/micropython/ports/esp32/build-ESP32_GENERIC_S3-SPIRAM_OCT
unset MAKEFLAGS
python3 make.py esp32 \
  --flash-size=16 \
  BOARD=ESP32_GENERIC_S3 \
  BOARD_VARIANT=SPIRAM_OCT \
  DISPLAY=ili9488 \
  INDEV=ft6x36 \
  -j1
生成的合并固件位于：

text
build/lvgl_micropy_ESP32_GENERIC_S3-SPIRAM_OCT-16.bin
烧录

bash
python -m esptool --chip esp32s3 -p /dev/cu.usbserial-110 -b 460800 \
  --before default_reset --after hard_reset \
  write_flash --flash_mode dio --flash_size 16MB --flash_freq 80m \
  --erase-all 0x0 build/lvgl_micropy_ESP32_GENERIC_S3-SPIRAM_OCT-16.bin
-p 后面的串口按实际设备修改，macOS 可用 ls /dev/cu.* 查看。

验证固件

bash
python3 -m serial.tools.miniterm /dev/cu.usbserial-110 115200
按 RST，按回车，应出现 >>>。

python
import sys; print(sys.version)
import gc; print(gc.mem_free())     # 应显示约 800 万，说明 8MB PSRAM 生效
import machine; print(machine.freq())
import lvgl as lv
print(lv.version_major(), lv.version_minor(), lv.version_patch())
help('modules')                    # 应包含 lvgl
运行时初始化脚本

python
import lvgl as lv
lv.init()

import machine
import lcd_bus
import ili9488
import i2c
import ft6x36
import task_handler

# 显示 SPI 总线（host=1 对应 SPI2）
spi_bus = machine.SPI.Bus(host=1, mosi=11, miso=13, sck=12)
display_bus = lcd_bus.SPIBus(spi_bus=spi_bus, freq=40_000_000, dc=17, cs=10)

display = ili9488.ILI9488(
    data_bus=display_bus,
    display_width=320,
    display_height=480,
    backlight_pin=16,
    reset_pin=18,
    reset_state=ili9488.STATE_LOW,
    color_space=lv.COLOR_FORMAT.RGB888,
    color_byte_order=ili9488.BYTE_ORDER_BGR,
    rgb565_byte_swap=False,
)
display.init()
display.set_backlight(100)
display.set_color_inversion(True)

# 如果屏幕方向不对，按需设置旋转
# display.set_rotation(lv.ROTATION._90)

# 触摸 I2C
i2c_bus = i2c.I2C.Bus(host=0, scl=7, sda=6, freq=400000, use_locks=False)
touch_dev = i2c.I2C.Device(bus=i2c_bus, dev_id=ft6x36.I2C_ADDR, reg_bits=ft6x36.BITS)
touch = ft6x36.FT6x36(touch_dev)

# LVGL 事件循环
th = task_handler.TaskHandler()
详细避坑

编译、组件缓存、LVGL 9 路径、颜色反转、触摸初始化等完整踩坑记录见 TROUBLESHOOTING.md。

预编译固件

## 预编译固件

见右侧 Releases 页面，下载 `lvgl_micropy_ESP32_GENERIC_S3-SPIRAM_OCT-16.bin`。
