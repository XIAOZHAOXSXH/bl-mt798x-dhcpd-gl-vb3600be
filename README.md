# GL.iNet GL-VB3600BE (云帆 V7 Node) U-Boot & ATF

专为 **GL.iNet GL-VB3600BE（云帆 V7 Node，MediaTek MT7987B）** 适配的 U-Boot 2025 + ARM Trusted Firmware（ATF `20260123`）开源引导固件，基于 [Yuzhii0718/bl-mt798x-dhcpd](https://github.com/Yuzhii0718/bl-mt798x-dhcpd) 构建，内置 DHCPD、中英文现代化 Failsafe WebUI、UBI 卷管理、闪存备份/编辑、环境变量管理、网页终端及 Telnet 控制台，同时提供面向硬改内存（2GB / 4GB）与拆机串口救砖的专用 BL2 镜像。

> [!CAUTION]
> **风险提示：刷写 Bootloader（U-Boot / BL2）属于高风险操作，操作不当可能导致设备变砖。刷入前请务必先完整备份原厂 `BL2`、`Factory`（含 MAC / SN / WiFi 校准数据）与 `FIP` 分区，自担操作风险。**

---

## 功能特性

- **内置 DHCP 服务器（DHCPD）**：进入恢复模式后网线直连电脑即可自动分配 `192.168.1.100 ~ 192.168.1.200` IP，无需手动设置静态 IP。
- **现代化 Failsafe WebUI（支持中 / 英 / 俄多语言与暗色主题）**：
  - 固件升级（支持原厂及 OpenWrt 固件）
  - U-Boot（FIP）更新、BL2 更新、Factory（RF）分区更新
  - Initramfs 内存引导
  - UBI 卷管理（挂载 MTD 分区、查看/创建/重命名/删除 UBI 卷）
  - 闪存备份下载 & 闪存编辑器
  - U-Boot 环境变量可视化管理
  - 网页终端 & Telnet 控制台（默认端口 `23`）
- **原厂双向兼容**：设备树 `compatible` 同时兼容 `glinet,gl-vb3600be` 与原厂 `mediatek,mt7987a-spim-snand`，可在 WebUI 中直接互刷本 U-Boot 与原厂 U-Boot。
- **内存扩容与串口救砖支持**：U-Boot 原生支持自动探测最高 4GB DDR4 并动态修正内核 `/memory` 节点；同时独立产出 **4GB 专用 BL2（`DDR4_4BG_MODE=1`）** 以及 **常规 / 4GB UART Ramboot BL2** 方便硬改无损测试与救砖。

---

## 硬件参数与适配详情

以下参数均通过实机 DTB、原厂 FIP 及内核日志核对并在实机上通过重启与 WebUI 验证：

| 项目 | 规格 / 配置 |
| --- | --- |
| **设备型号** | GL.iNet GL-VB3600BE（云帆 V7 Node） |
| **SoC** | MediaTek MT7987B（双核 Cortex-A53） |
| **内存** | 原机 512 MiB DDR4-3200（`0x40000000` 起，U-Boot / ATF 最高支持探测至 4GB） |
| **闪存** | Macronix 128 MiB SPI-NAND（挂载于 **`spi2` / `spi@11009800`**，启用 **MTK-NMBM**） |
| **固定分区表** | `nmbm0:1024k(bl2),512k(u-boot-env),4096k(factory),2048k(fip),256k(log),256k(CFG),256k(flag),122624k(ubi)` |
| **有线网口 `eth0`** | GMAC0（SGMII0 `2500base-x`），外置 2.5G PHY：RTL8221B（MDIO 地址 `7`，复位引脚 `GPIO 42` 低有效，同时编译 Motorcomm YT8821 驱动以兼容备选物料）；U-Boot 默认激活口 |
| **有线网口 `eth1`** | GMAC1（`xgmii`），MT7987 内置 2.5GbE PHY（MDIO 地址 `15`） |
| **物理按键** | Reset 键：`GPIO 4`（低有效）；未启用 Mesh 键（`GPIO 3`）作为 Failsafe 按键以防误触发 |
| **状态指示灯** | 蓝灯 `blue:run`：`GPIO 8`（低有效，Failsafe/启动闪烁）；白灯 `white:system`：`GPIO 11`（低有效，就绪常亮） |

---

## 固件产物说明

GitHub Actions 每次发布仅产出本型号（`GL-VB3600BE`）的镜像文件：

| 产物文件名模式 | 适用场景 | 备注 |
| --- | --- | --- |
| `fip-mt7987_glinet_gl-vb3600be_SP2-XIAOZHAOXS-dhcpd-fixed-parts_md5-*.bin` | **U-Boot（FIP）主镜像** | 通用 512MB ~ 4GB，日常仅刷此文件即可 |
| `bl2-mt7987_glinet_gl-vb3600be_SP2-XIAOZHAOXS_md5-*.img` | **常规 SPI-NAND BL2** | 兼容原机 512MB 以及硬改 1GB / 2GB 常规 2BG DDR4 颗粒 |
| `bl2-mt7987_glinet_gl-vb3600be_SP2-4GB-XIAOZHAOXS_md5-*.img` | **4GB 专用 SPI-NAND BL2** | 开启 `_MT7987_DDR4_4GB=y`（`DDR4_4BG_MODE=1`），**仅限硬改 4GB 4BG 颗粒后刷入 `mtd0`** |
| `bl2-mt7987_glinet_gl-vb3600be_SP2-ramboot-XIAOZHAOXS_md5-*.bin` | **常规 UART Ramboot BL2** | 512MB ~ 2GB 设备拆机接 TTL 配合 `mtk_uartboot` 无损启动/救砖 |
| `bl2-mt7987_glinet_gl-vb3600be_SP2-4GB-ramboot-XIAOZHAOXS_md5-*.bin` | **4GB 专用 UART Ramboot BL2** | 硬改 4GB 颗粒后先用串口内存引导测试是否识别 4096MB |

> [!NOTE]
> 日常使用原机 512MB（或仅硬改至 1GB / 2GB 标准 2BG 颗粒）时，**强烈建议保留原厂 `BL2`（`mtd0`），仅更新 `FIP`（`mtd3`）分区**。

---

## 硬改内存（2GB / 4GB）与串口无损测试说明

> [!WARNING]
> **切勿在未更换 4GB 颗粒的原机 512MB（2BG）设备上刷入 `*-4GB-*.img`！**
> `DDR4_4BG_MODE=1` 会在内存校准前强制将控制器切至 4 Bank Groups（4BG）模式，会导致常规 2BG（512MB / 1GB / 2GB）颗粒无法开机。

1. **硬件选型与 PCB 走线提示**：
   - MT7987 的当前官方 DRAM 驱动为 **单通道 16-bit、单 Rank（`rank_num = 1`，单 `CS0`）**。
   - **升级 2GB（最稳妥）**：更换单颗标准 16Gb（2GB）x16 2BG 96-ball DDR4-3200 颗粒，使用**常规 BL2**（无需 4BG 模式）即可自动探测识别 2048MB（前提是主板 PCB 已连通 `A16`）。
   - **升级 4GB**：需要满足单 Rank 4BG 组织（`2x8-bit` 双颗 16Gb 或单 Rank 32Gb x16 4BG 颗粒，且 PCB 对应 `BG1` / 高位地址焊盘已连线；常见 DDP 双 Rank 叠封 4GB 颗粒在单 Rank 控制器/未引出 `CS1` 的主板上通常只识别 2GB）。
2. **推荐无损测试流程（强烈建议先用串口测试再刷 `mtd0`）**：
   - 焊好新颗粒后，先不覆盖 Flash 里的原厂 `BL2`，接好 TTL 串口并使用 [mtk_uartboot](https://github.com/981213/mtk_uartboot/releases) 进行内存引导测试：
     ```bash
     # 硬改 4GB 颗粒测试（查看串口日志是否打印 "EMI: DDR4 4BG mode" 与 "DRAM: 4096MB"）
     mtk_uartboot -s /dev/ttyUSB0 -p bl2-mt7987_glinet_gl-vb3600be_SP2-4GB-ramboot-XIAOZHAOXS_md5-*.bin -f fip-mt7987_glinet_gl-vb3600be_SP2-XIAOZHAOXS-dhcpd-fixed-parts_md5-*.bin

     # 常规 512MB~2GB 救砖或 1GB/2GB 颗粒测试
     mtk_uartboot -s /dev/ttyUSB0 -p bl2-mt7987_glinet_gl-vb3600be_SP2-ramboot-XIAOZHAOXS_md5-*.bin -f fip-mt7987_glinet_gl-vb3600be_SP2-XIAOZHAOXS-dhcpd-fixed-parts_md5-*.bin
     ```
   - 串口内存引导成功进入 WebUI 且确认 `内存` 正常显示 `4096.00 MiB`（或 `2048.00 MiB`）且系统稳定后，再在 WebUI 的 **更新 BL2（`/bl2.html`）** 页面刷入对应的 `bl2-...-4GB-...img`（或常规 `bl2-...img`）。

---

## 使用说明

### 1. 进入恢复模式 WebUI

1. 将 GL-VB3600BE 断电。
2. 使用网线将电脑直连节点的 **`eth0` 网口**（如外壳未标注网口序号，插一个口无响应时换另一个网口即可）。
3. **按住 Reset 按键不放并通电**，等待约 4 秒，观察指示灯由**蓝灯闪烁**切换为**白灯常亮**后松开按键。
4. 电脑网卡保持自动获取 IP（DHCP），待获取到 `192.168.1.x` 地址后，浏览器访问：
   - `http://192.168.1.1/` 或 `http://failsafe.lan/`
5. 如需命令行调试，可同时使用 Telnet 连接 `192.168.1.1:23`。

### 2. 恢复原厂 U-Boot

随时可在恢复模式 WebUI 的 **更新 U-Boot（`/uboot.html`）** 页面上传您预先备份的原厂 `FIP` 分区文件（`mtd3`）即可还原原厂 U-Boot。

### 3. 常用环境变量提示

在 U-Boot 控制台 / 网页终端 / 环境管理页面中可执行：

- 关闭升级后自动重启：`setenv failsafe_auto_reboot 0 && saveenv`
- 禁用或修改 Telnet 端口：`setenv telnetd_enable 0` / `setenv telnet_port 23`
- OpenWrt 系统内（需配置好 `uboot-envtools`）下次重启直接进入恢复模式：`fw_setenv failsafe 1`

---

## 编译指南

### GitHub Actions 自动构建

本仓库已配置专属工作流 [`.github/workflows/FIP-build.yml`](.github/workflows/FIP-build.yml)：

- 在仓库的 **Actions → Build GL-VB3600BE U-Boot → Run workflow** 手动触发编译并自动发布 Release；
- 或推送 `v*` 标签（如 `git tag v1.1.0 && git push origin v1.1.0`）自动触发编译发布。
- Release 中仅包含 `GL-VB3600BE` 的 FIP、常规 BL2、4GB 专用 BL2 及 UART Ramboot BL2，并附带自动二进制校验与完整 MD5 / SHA256 校验表。

### 本地编译（Ubuntu 24.04 / WSL2）

1. 安装编译依赖：

   ```bash
   sudo apt-get update
   sudo apt-get install -y gcc-aarch64-linux-gnu build-essential flex bison libssl-dev \
     device-tree-compiler python3 python-is-python3 nodejs npm bc
   ```

2. 编译 FIP 与常规 SPI-NAND BL2（512MB ~ 2GB）：

   ```bash
   BOARD=glinet_gl-vb3600be \
   SOC=mt7987 \
   VERSION=SP2 \
   VARIANT=default \
   FSTHEME=bootstrap \
   FIXED_MTDPARTS=1 \
   MULTI_LAYOUT=0 \
   COPY_BL2=1 \
   UBIMNG=1 \
   TELNETD=1 \
   SILENT=Y \
   ./build.sh
   ```

3. 单独编译 4GB 专用 BL2 / UART Ramboot BL2：

   ```bash
   # 4GB SPI-NAND BL2（替换为 _ramboot_defconfig 或 _4gb_ramboot_defconfig 可编 Ramboot 版）
   rm -rf atf-20260123/build && mkdir -p atf-20260123/build
   cp atf-20260123/configs/mt7987_glinet_gl-vb3600be_4gb_defconfig atf-20260123/build/.config
   make -C atf-20260123 olddefconfig
   make -C atf-20260123 bl2 CROSS_COMPILE=aarch64-linux-gnu- -j "$(nproc)"
   # SPI-NAND 产物：atf-20260123/build/mt7987/release/bl2.img
   # UART Ramboot 产物：atf-20260123/build/mt7987/release/bl2.bin
   ```

---

## 鸣谢（Acknowledgements）

本项目基于以下优秀的开源项目与贡献者的成果适配而成，特此致谢：

- **[Yuzhii0718/bl-mt798x-dhcpd](https://github.com/Yuzhii0718/bl-mt798x-dhcpd)** —— 原作者 **Yuzhii0718**，提供了 DHCPD、现代化多语言 Failsafe WebUI、UBI 卷管理、闪存备份/编辑、网页终端、Telnetd 以及完善的 MT798x 构建框架。
- **[hanwckf/bl-mt798x](https://github.com/hanwckf/bl-mt798x)** —— 原作者 **hanwckf**，奠定了 MediaTek MT798x 开源 ATF / U-Boot 引导项目的基础。
- **[u-boot](https://github.com/u-boot/u-boot)** —— Das U-Boot 开源引导加载程序。
- **[ARM Trusted Firmware](https://github.com/ARM-software/arm-trusted-firmware)** —— TF-A 开源安全固件。
- **[mtk-openwrt](https://github.com/mtk-openwrt)** —— MediaTek OpenWrt 官方驱动与平台支持。
- **[Tianling](https://blog.imouto.in/)** —— 社区相关技术参考与支持。

---

## 许可证

本项目遵循上游 [GPL-2.0](LICENSE) 开源许可证。
