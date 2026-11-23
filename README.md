# ATF and u-boot for mt798x

## About bl-mt798x
- https://cmi.hanwckf.top/p/mt798x-uboot-usage

![](/u-boot.gif)

## Prepare

```
sudo apt install gcc-aarch64-linux-gnu build-essential flex bison libssl-dev device-tree-compiler qemu-user-static
```

## Build
```
Usage: SOC=[mt7981|mt7986] BOARD=<board name> MULTI_LAYOUT=[0|1] ./build.sh
eg: SOC=mt7981 BOARD=360t7 ./build.sh
eg: SOC=mt7981 BOARD=wr30u MULTI_LAYOUT=1 ./build.sh
eg: SOC=mt7981 BOARD=cmcc_rax3000m-emmc ./build.sh
eg: SOC=mt7986 BOARD=redmi_ax6000 MULTI_LAYOUT=1 ./build.sh
eg: SOC=mt7986 BOARD=jdcloud_re-cp-03 ./build.sh
```

## Tenhot WR6000K

### Build

```sh
SOC=mt7986 BOARD=tenhot_wr6000k ./build.sh
```

The build uses U-Boot from `uboot-mtk-20250711` and TF-A 2.13 from
`atf-20250711`. The default build writes two images to `output/`.

| Image | File |
| --- | --- |
| BL2 | `mt7986_tenhot_wr6000k-bl2.bin` |
| FIP with fixed partitions | `mt7986_tenhot_wr6000k-fip-fixed-parts.bin` |

The board has 512 MiB DDR4 and an MX35LF1GE4AB SPI NAND managed by NMBM.
The fixed partition layout is `bl2` (1 MiB), `u-boot-env` (512 KiB),
`Factory` (2 MiB), `fip` (2 MiB) and `ubi` (remaining space).
The [TF-A defconfig](atf-20240117-bacca82a8/configs/mt7986_tenhot_wr6000k_defconfig)
selects DDR4-2666. The hardware BOM lists DDR4-2400, so verify DDR stability
on the board before production use.

### Web recovery

1. Hold Reset while powering on. Release it when the red status LED starts
   flashing.
2. After five flashes, the LED stays on while the recovery server runs.
3. Connect a computer by Ethernet, set its IPv4 address to `192.168.1.2/24`
   and open <http://192.168.1.1/>. If you changed the U-Boot network settings,
   use the saved `ipaddr` and put the computer on the same subnet.

The [board environment](uboot-mtk-20250711/board/mediatek/mt7986/tenhot_wr6000k.env)
defines the Reset action. If `httpd` exits, the LED turns off and U-Boot
continues startup.

## Tenhot WR3000K V2

### Build

```sh
SOC=mt7981 BOARD=tenhot_wr3000k_v2 ./build.sh
```

The build uses U-Boot from `uboot-mtk-20250711` and TF-A 2.13 from
`atf-20250711`. The default build writes two images to `output/`.

| Image | File |
| --- | --- |
| BL2 | `mt7981_tenhot_wr3000k_v2-bl2.bin` |
| FIP with fixed partitions | `mt7981_tenhot_wr3000k_v2-fip-fixed-parts.bin` |

The board configuration targets MT7981B, 512 MiB DDR3, SPI NAND on SPI0 CS0,
and an MT7531 switch connected to GMAC0 via 2500BASE-X. TF-A detects the DDR3
size at boot. The pin assignments follow the Tenbay WR3000K reference and
need validation on a V2 board. [OpenWrt Tenbay WR3000K device tree](https://github.com/openwrt/openwrt/blob/main/target/linux/mediatek/dts/mt7981b-tenbay-wr3000k.dts)

### Fixed NAND layout

| Partition | Offset | Size |
| --- | --- | --- |
| `bl2` | `0x000000` | 1 MiB |
| `u-boot-env` | `0x100000` | 512 KiB |
| `factory` | `0x180000` | 2 MiB |
| `fip` | `0x380000` | 2 MiB |
| `ubi` | `0x580000` | Remaining NMBM logical capacity |

### Web recovery

1. Hold Reset while powering on. Release it when the red status LED starts
   flashing.
2. After five flashes, the LED stays on while the recovery server runs.
3. Connect a computer by Ethernet, set its IPv4 address to `192.168.1.2/24`
   and open <http://192.168.1.1/>. If you changed the U-Boot network settings,
   use the saved `ipaddr` and put the computer on the same subnet.

The [board environment](uboot-mtk-20250711/board/mediatek/mt7981/tenhot_wr3000k_v2.env)
defines the Reset action. U-Boot uses a 128 KiB environment within the 512 KiB
`u-boot-env` partition.

---

### xiaomi-wr30u multi-layout uboot firmware compatibility
|Firmware type|uboot (default)|uboot (immortalwrt-112m)|uboot (qwrt)|
|:----:|:----:|:----:|:----:|
|[xiaomi stock mtd8/mtd9](https://github.com/hanwckf/xiaomi-router-stock-ubi-bin/tree/main/xiaomi-wr30u)|√|×|×|
|[immortalwrt-mt798x stock](https://github.com/hanwckf/immortalwrt-mt798x/blob/openwrt-21.02/target/linux/mediatek/files-5.4/arch/arm64/boot/dts/mediatek/mt7981-xiaomi-mi-router-wr30u-stock.dts)|√|×|×|
|[OpenWrt stock](https://github.com/openwrt/openwrt/blob/main/target/linux/mediatek/dts/mt7981b-xiaomi-mi-router-wr30u-stock.dts)|√|×|×|
|[immortalwrt stock](https://github.com/immortalwrt/immortalwrt/blob/master/target/linux/mediatek/dts/mt7981b-xiaomi-mi-router-wr30u-stock.dts)|√|×|×|
|[X-Wrt stock](https://github.com/x-wrt/x-wrt/blob/master/target/linux/mediatek/dts/mt7981b-xiaomi-mi-router-wr30u-stock.dts)|√|×|×|
|[immortalwrt-mt798x 112m](https://github.com/hanwckf/immortalwrt-mt798x/blob/openwrt-21.02/target/linux/mediatek/files-5.4/arch/arm64/boot/dts/mediatek/mt7981-xiaomi-mi-router-wr30u-112m.dts)|×|√|×|
|[GL.iNet by 237176253](https://www.right.com.cn/forum/thread-8297881-1-1.html)|×|√|×|
|[X-Wrt 112m nmbm](https://github.com/x-wrt/x-wrt/blob/master/target/linux/mediatek/dts/mt7981b-xiaomi-mi-router-wr30u-112m-nmbm.dts)|×|√|×|
|[OpenWrt 112m nmbm](https://github.com/openwrt/openwrt/blob/main/target/linux/mediatek/dts/mt7981b-xiaomi-mi-router-wr30u-112m-nmbm.dts)|×|√|×|
|[immortalwrt 112m nmbm](https://github.com/immortalwrt/immortalwrt/blob/master/target/linux/mediatek/dts/mt7981b-xiaomi-mi-router-wr30u-112m-nmbm.dts)|×|√|×|
|[X-Wrt 112m nmbm](https://github.com/x-wrt/x-wrt/blob/master/target/linux/mediatek/dts/mt7981b-xiaomi-mi-router-wr30u-112m-nmbm.dts)|×|√|×|
|[QWRT](https://www.right.com.cn/forum/thread-8284824-1-1.html)|×|×|√|
|[OpenWrt ubootmod](https://github.com/openwrt/openwrt/blob/main/target/linux/mediatek/dts/mt7981b-xiaomi-mi-router-wr30u-ubootmod.dts)|×|×|×|
|[immortalwrt ubootmod](https://github.com/immortalwrt/immortalwrt/blob/master/target/linux/mediatek/dts/mt7981b-xiaomi-mi-router-wr30u-ubootmod.dts)|×|×|×|
|[X-Wrt ubootmod](https://github.com/x-wrt/x-wrt/blob/master/target/linux/mediatek/dts/mt7981b-xiaomi-mi-router-wr30u-ubootmod.dts)|×|×|×|

### redmi-ax6000 multi-layout uboot firmware compatibility
|Firmware type|uboot (default)|uboot (immortalwrt-110m)|
|:----:|:----:|:----:|
|[xiaomi stock mtd8/mtd9](https://github.com/hanwckf/xiaomi-router-stock-ubi-bin/tree/main/redmi-ax6000)|√|×|
|[immortalwrt-mt798x stock](https://github.com/hanwckf/immortalwrt-mt798x/blob/openwrt-21.02/target/linux/mediatek/files-5.4/arch/arm64/boot/dts/mediatek/mt7986a-xiaomi-redmi-router-ax6000-stock.dts)|√|×|
|[OpenWrt stock](https://github.com/openwrt/openwrt/blob/main/target/linux/mediatek/dts/mt7986a-xiaomi-redmi-router-ax6000-stock.dts)|√|×|
|[immortalwrt stock](https://github.com/immortalwrt/immortalwrt/blob/master/target/linux/mediatek/dts/mt7986a-xiaomi-redmi-router-ax6000-stock.dts)|√|×|
|[X-Wrt stock](https://github.com/x-wrt/x-wrt/blob/master/target/linux/mediatek/dts/mt7986a-xiaomi-redmi-router-ax6000-stock.dts)|√|×|
|[immortalwrt-mt798x](https://github.com/hanwckf/immortalwrt-mt798x/blob/openwrt-21.02/target/linux/mediatek/files-5.4/arch/arm64/boot/dts/mediatek/mt7986a-xiaomi-redmi-router-ax6000.dts)|×|√|
|[GL.iNet by 237176253](https://www.right.com.cn/forum/thread-8297881-1-1.html)|×|√|
|[X-Wrt ubootlayout](https://github.com/x-wrt/x-wrt/blob/master/target/linux/mediatek/dts/mt7986a-xiaomi-redmi-router-ax6000-ubootlayout.dts)|×|√|
|[OpenWrt ubootmod](https://github.com/openwrt/openwrt/blob/main/target/linux/mediatek/dts/mt7986a-xiaomi-redmi-router-ax6000-ubootmod.dts)|×|×|
|[immortalwrt ubootmod](https://github.com/immortalwrt/immortalwrt/blob/master/target/linux/mediatek/dts/mt7986a-xiaomi-redmi-router-ax6000-ubootmod.dts)|×|×|
|[X-Wrt ubootmod](https://github.com/x-wrt/x-wrt/blob/master/target/linux/mediatek/dts/mt7986a-xiaomi-redmi-router-ax6000-ubootmod.dts)|×|×|
