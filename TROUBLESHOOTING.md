# 踩坑记录

本文记录编译和运行 lvgl_micropython + LVGL 9 + ILI9488 + FT6x36 过程中遇到的主要问题和解决方法。

## 一、为什么全网找不到现成固件

- LVGL 9 是 2024 年初发布的，API 大改，和 LVGL 8 不兼容。
- 现有 MicroPython 固件几乎都基于 LVGL 8。
- 即使有 LVGL 9 固件，也多是针对 RGB 屏或其他引脚定义，直接刷到 ILI9488 + 特定板子不一定能点亮。
- 国内网络访问 GitHub 拉取子模块极其痛苦。
- 本文记录的是 2026 年 12 月实测可用的配置，版本和镜像源可能随时间变化。

## 二、环境准备避坑

### 1. Python 版本必须 ≥ 3.11

ESP-IDF v5.5.2 要求 Python 3.11 或更高。

旧的 Python 3.9/3.10 会报 `ESP-IDF supports Python 3.11 or newer`。

macOS 上用华为云镜像下载 `python-3.x-macos11.pkg` 安装最快。

### 2. Python 证书必须安装

新装 Python 后，如果不执行 `Install Certificates.command`，会出现：

```text
SSL: CERTIFICATE_VERIFY_FAILED
双击 /Applications/Python 3.12/Install Certificates.command 即可。

3. ESP-IDF 用国内镜像

用 git clone https://git.espressif.com.cn/espressif/esp-idf.git 或直接下载乐鑫国内 zip。

设置环境变量 export IDF_GITHUB_ASSETS="dl.espressif.cn/github_assets"。

国内网络建议用乐鑫镜像，避免直连 GitHub 拉工具链超时。

三、源码拉取避坑

1. 必须用 git clone，不要用 zip

make.py 会检查 .git 和子模块版本。zip 解压出来的没有 Git 信息，会直接报：

text
fatal: not a git repository
error: pathspec 'lib/micropython' did not match any file(s) known to git
2. GitHub 慢时用国内 Git 镜像

bash
git clone https://gitclone.com/github.com/lvgl-micropython/lvgl_micropython.git
或者 Gitee 镜像。注意：Gitee 上某些仓库名可能 404，以实际可用的为准。

3. MicroPython / LVGL 子模块缺失时手动补

bash
cd lib
git clone https://gitee.com/mirrors/micropython.git
git clone https://gitee.com/mirrors/lvgl.git
4. 子模块必须保留 .git

手动补子模块时，一定要用 git clone 保留完整 .git 历史。否则 CMake 会报 pathspec ... did not match。

5. 常见子模块清单

text
lib/micropython
lib/lvgl
lib/micropython/lib/mbedtls
lib/micropython/lib/berkeley-db-1.xx（用 -b embedded 分支）
lib/micropython/lib/tinyusb
lib/micropython/lib/micropython-lib
四、ESP-IDF 配置避坑

1. 切目标芯片

bash
idf.py set-target esp32s3
不切会生成老款 ESP32 的 bootloader，烧录时报：

text
Invalid chip id. Expected 9 read 0. Bootloader for wrong chip?
2. Flash 大小必须 16MB

sdkconfig 里必须确认：

text
CONFIG_ESPTOOLPY_FLASHSIZE_16MB=y
3. PSRAM 必须 Octal 模式

N16R8 是 8MB Octal PSRAM。sdkconfig 里必须：

text
CONFIG_SPIRAM=y
CONFIG_SPIRAM_MODE_OCT=y
如果是 CONFIG_SPIRAM_MODE_QUAD=y，启动会卡在 entry 0x403c888c 之后没输出。

可以在 menuconfig 里手动选，也可以直接 sed 改。

4. 如果启动卡在 entry

先关闭 PSRAM 内存测试：

text
# CONFIG_SPIRAM_MEMTEST is not set
再不行把 PSRAM 速度降到 40MHz（默认 80MHz 部分板子时序不稳）。

5. 分区表

默认 factory 分区可能只有约 2.35MB，固件超过后 make.py 会自动触发 Resizing Partition 并重编。扩完后 factory 约 0x2e8000。如果以后加模块再次溢出，会再次自动扩容，可能移动 vfs 起始位置，导致板上文件系统丢失。换固件前备份脚本。

五、最坑的：tinyusb 组件缓存

make.py 会检查 espressif/tinyusb 组件，国内直连 GitHub 经常在最后几 KB 断流，表现为：

text
ERROR: 'git --git-dir=~/Library/Caches/Espressif/ComponentManager/b_git_3443a80f fetch origin' failed
或：

text
RPC failed; curl 18 transfer closed with outstanding read data remaining
也可能出现 curl 56 Recv failure，同样是大传输中断。

解决办法

如果已经成功生成完整缓存（约 55~56MB），备份一份。

以后误删，把备份改名为 b_git_3443a80f 放回：

text
~/Library/Caches/Espressif/ComponentManager/
若重新拉取卡住，可以 touch 一下缓存里的关键文件，再重跑 make.py，通常 1 分钟内会直接命中缓存通过。这个时间窗口很短，必须在 make.py 启动后一分钟内走到组件解析那一步，否则 FETCH_HEAD 又过期，还是会触发 git fetch。所以实际操作是“touch 后立刻跑，不要中间做别的”。

也可尝试设置：

bash
export IDF_COMPONENT_STORAGE_URL="https://components-file.espressif.cn"
但不保证每次都稳定。

六、编译阶段避坑

1. 不能用 idf.py build 直接替代 make.py

make.py 会挂载 USER_C_MODULES，把 LVGL 绑定编进固件。

如果只用 idf.py build，编译出来的固件里没有 lvgl 模块，import lvgl 会报：

text
ImportError: no module named 'lvgl'
2. 确认 lv_mp.c 生成

编译后在 build/ 下应有 lv_mp.c。没有就说明 LVGL 绑定没参与编译。

3. 推荐单线程编译

多线程在某些环境容易触发 ninja jobserver 错误：

text
ninja: error: Could not initialize jobserver: Invalid file descriptors
解决：用单线程或限制并发，例如：

bash
idf.py build -j 1
或底层 ninja -j 1。

4. 中途失败不要跳过

我们曾在中途 1200 多文件时遇到一个 C 编译错误，当时跳过继续编译，导致后面的文件没编，最终固件不完整、LVGL 缺失。正确做法：修掉那个错误，直到 2498 个文件全部编完。

5. 组件管理器卡在 Processing 3 dependencies

现象

CMake 配置阶段反复卡在：

text
NOTICE: Processing 3 dependencies:
NOTICE: [1/3] espressif/mdns (1.1.0)
NOTICE: [2/3] espressif/tinyusb (e4c0ec3c...)
NOTICE: [3/3] idf (5.5.2)
随后失败：

text
ERROR: 'git --git-dir=.../ComponentManager/b_git_3443a80f fetch origin' failed
error: RPC failed; curl 18 transfer closed with outstanding read data remaining
fatal: early EOF
原因

组件管理器对 Git 来源的依赖每次配置都会尝试 git fetch origin。网络到 GitHub 不稳定，传十几 MB 后连接被重置。Git 的 fetch 没有可靠的断点续传，断了重跑会新开临时 pack 文件，多次失败后在缓存里堆出多个 tmp_pack_* 残骸。

解决

在组件缓存目录的 FETCH_HEAD 上做时间戳绕过，让组件管理器认为缓存新鲜、跳过这次联网：

bash
touch ~/Library/Caches/Espressif/ComponentManager/b_git_3443a80f/FETCH_HEAD
然后立刻重跑 make.py。这个时间窗口很短，跑之前再 touch 一次。

如果 dependencies.lock 缺失，先跑一次 idf.py reconfigure，让组件管理器正式解析依赖。

注意

缓存完整时：备份，不要删。
缓存残缺、反复断连时：可以删整个 b_git_3443a80f 重来，但要知道删了会从头开始。
删除会让之前可能已落盘的对象全部作废，从头再来。多个 tmp_pack_* 是断连残骸，Git 不会拿它续传，但也不应该靠删整个缓存来“重试”。
6. app 分区太小，自动扩容

现象

链接阶段报：

text
Error: app partition is too small for binary micropython.bin size 0x2e7b20:
- Part 'factory' 0/0 @ 0x10000 size 0x25a000 (overflow 0x8db20)
随后日志出现：

text
***** Resizing Partition *****
***** Running build again *****
原因

当前固件约 3MB，默认 factory 分区只有 2.35MB。make.py 检测到溢出后会自动扩分区并重新构建。

结果

自动扩后通过：

text
micropython.bin binary size 0x2e7b20 bytes. Smallest app partition is 0x2e8000 bytes. 0x4e0 bytes (0%) free.
Project build complete.
注意

如果以后加模块导致再次溢出，会再次触发自动扩容。自动扩容可能移动 vfs 分区起始位置，板子上的文件系统内容会丢。换固件前备份板上的脚本，或者接受重新上传。

7. mem_core.c 找不到 lv_mem.h

现象

text
ext_mod/lvgl/mem_core.c:8:10: fatal error: lvgl/src/stdlib/lv_mem.h: No such file or directory
原因

本地 lib/lvgl 是 LVGL v9 目录结构，头文件实际在：

text
lib/lvgl/include/lvgl/stdlib/lv_mem.h
但 ext_mod/lvgl/mem_core.c 用的是 LVGL v8 时代的路径 lvgl/src/stdlib/lv_mem.h。

解决

改 include 路径：

bash
sed -i '' 's|#include "lvgl/src/stdlib/lv_mem.h"|#include "include/lvgl/stdlib/lv_mem.h"|' \
  ext_mod/lvgl/mem_core.c
8. lv.DISPLAY_ROTATION 属性不存在

现象

导入或初始化触摸/显示驱动时报：

text
AttributeError: 'module' object has no attribute 'DISPLAY_ROTATION'
原因

当前 LVGL 9 绑定导出的是 lv.ROTATION，但驱动框架里的 pointer_framework.py、display_driver_framework.py 仍引用旧名 lv.DISPLAY_ROTATION。

解决

在源码里全局替换：

bash
cd api_drivers
sed -i '' 's/lv\.DISPLAY_ROTATION/lv.ROTATION/g' \
  py_api_drivers/frozen/indev/pointer_framework.py \
  common_api_drivers/indev/ft6x36.py \
  common_api_drivers/indev/focaltech_touch.py
如果显示初始化仍报，再找 display_driver_framework.py 做同样替换，然后重编固件。

七、烧录避坑

1. 烧录参数

bash
python -m esptool --chip esp32s3 -p /dev/实际串口 -b 460800 \
  --before default_reset --after hard_reset \
  write_flash --flash_mode dio --flash_size 16MB --flash_freq 80m \
  --erase-all 0x0 build/lvgl_micropy_ESP32_GENERIC_S3-SPIRAM_OCT-16.bin
-p 后面的端口按你实际设备改。

2. 不要用 --force 强烧错误 chip 的 bootloader

如果 bootloader 是给老 ESP32 的，强烧后会一直：

text
Invalid chip id. Expected 9 read 0
必须重新 idf.py set-target esp32s3 并全量编译。

3. 烧完拔电再上电

不要烧完立即开串口，如果烧完没自动启动，拔插一次 USB 或按 RST 键。

八、验证固件

串口：

bash
python3 -m serial.tools.miniterm /dev/cu.usbserial-110 115200
按 RST，按回车，应出现 >>>。

测试：

python
import sys; print(sys.version)
import gc; print(gc.mem_free())     # 应显示约 800 万，说明 8MB PSRAM 生效
import machine; print(machine.freq())
import lvgl as lv
print(lv.version_major(), lv.version_minor(), lv.version_patch())
help('modules')                    # 应包含 lvgl
九、最终建议

完整流程跑通一次后，立即备份：

已编译好的 build/ 目录
b_git_3443a80f 缓存
最终的一个 bin
以后重编前先确认缓存存在、Python 环境激活、sdkconfig 仍是 16MB + OCT。

如果只是改 Python 代码，不需要重编固件；只有改 C 模块/驱动/配置才需要。

十、运行时初始化避坑

1. SPI 总线 host 参数写错导致崩溃

现象

初始化 SPI 时板子 panic：

text
Guru Meditation Error: Core 1 panic'ed (LoadProhibited)
EXCVADDR: 0x00000000
Backtrace: ... machine_hw_spi_bus_make_new ...
原因

machine.SPI.Bus(host=2, ...) 在 ESP32-S3 上对应 SPI3，没有专用 IO MUX 引脚，且参数解析触发空指针。

解决

你的引脚 MOSI=11、MISO=13、SCK=12、CS=10 正好是 SPI2 的 IO MUX 默认引脚，用：

python
spi_bus = machine.SPI.Bus(host=1, mosi=11, miso=13, sck=12)
host=1 对应 SPI2。

2. ILI9488 SPI 只支持 RGB888

现象

text
RuntimeError: ILI9488 IC only supports lv.COLOR_FORMAT.RGB888 when using the SPIBus
原因

ILI9488 的 SPI 接口硬件上只支持 RGB666/RGB888（每像素 3 字节），不支持 RGB565。驱动在 SPI 模式下强制要求 RGB888。

解决

python
color_space=lv.COLOR_FORMAT.RGB888
rgb565_byte_swap 在 RGB888 模式下会被底层强制忽略，调它没用。

3. 颜色偏黄/偏蓝，没有红色

现象

调 color_byte_order 的 BGR/RGB 和 rgb565_byte_swap 四种组合，颜色都不对，红色始终出不来。

原因

ILI9488 需要开启颜色反转 INVON。旧版驱动里的 invert=True 在新版框架里通过 set_color_inversion 控制，默认没开。

解决

初始化显示后调用：

python
display.set_color_inversion(True)
lv.refr_now(None)
颜色立即恢复正常。

4. 触摸点不着，i2c_bus 参数不存在

现象

python
touch = ft6x36.FT6x36(i2c_bus=0, scl=7, sda=6, ...)
报：

text
TypeError: unexpected keyword argument 'i2c_bus'
原因

新版框架要求先建 I2C 总线和设备对象，再把设备传给触摸驱动。

解决

python
import i2c
import ft6x36
i2c_bus = i2c.I2C.Bus(host=0, scl=7, sda=6, freq=400000, use_locks=False)
touch_dev = i2c.I2C.Device(bus=i2c_bus, dev_id=ft6x36.I2C_ADDR, reg_bits=ft6x36.BITS)
touch = ft6x36.FT6x36(touch_dev)
先用 machine.I2C 扫地址确认设备在线：

python
from machine import I2C, Pin
print(I2C(0, scl=Pin(7), sda=Pin(6)).scan())
返回 [56] 即 0x38，说明 FT6x36 在线。

5. 触摸能建对象但点不着

原因

LVGL 事件循环没有启动，触摸的 read_cb 不会被周期性调用。

解决

python
import task_handler
th = task_handler.TaskHandler()
创建后触摸立即响应。

最终可用的初始化顺序

python
import lvgl as lv
lv.init()
import machine
import lcd_bus
import ili9488
import i2c
import ft6x36
import task_handler

# 显示 SPI 总线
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