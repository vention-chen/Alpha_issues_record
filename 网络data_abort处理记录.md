# i.MX6ULL U-Boot 网络 data abort 问题处理记录

> 整理日期:2026-06-18

## 一、背景

- **板卡**:正点原子 i.MX6ULL ALPHA(EMMC 版),U-Boot 2016.03(NXP imx 4.1.15 BSP)
- **源码**:`uboot-imx-rel_imx_4.1.15_2.1.0_ga_alientek`
- **环境**:Ubuntu 24.04,交叉编译器 `arm-linux-gnueabihf-gcc` 13.3(系统自带,新版)
- **配置**:`mx6ull_alientek_emmc_defconfig`
- **现象**:自己编译的 U-Boot 能正常启动、打印 banner,但一执行任何网络操作
  (`ping 192.168.5.161`、`dhcp`/`bootp`)就 `data abort` → 看门狗复位
  (`Reset cause: WDOG`),无限重启;而正点原子提供的测试 U-Boot 不会。

## 二、编译阶段先踩的一个坑(顺带修)

首次编译直接报错:

```
arm-linux-gnueabihf-gcc: error: unrecognized -march target: armv5
```

- **原因**:`arch/arm/Makefile:19` 用 `cc-option` 探测 `-march=armv7-a`,gcc 13 下探测
  失败回退到了已被移除的 `-march=armv5`。
- **修改**:i.MX6ULL 是 Cortex-A7,直接固定为 `-march=armv7-a`。

> 这一步只是为了能编过,和网络 bug 无关。

## 三、定位网络 data abort 的过程

### 1. 读崩溃现场寄存器

ping 那次的寄存器透露了关键信息:

| 寄存器 | 值 | 含义 |
|---|---|---|
| `r3` | `0x14000045` | 小端即 IP 头前 4 字节 `45 00 00 14`(版本4/IHL5,总长20) |
| `r5` | `0x0000002a` | =42,正好是 ICMP echo 包长(以太14 + IP20 + ICMP8) |
| `r0`/`r4` | `…d1da` / `…d1ce` | 收发包缓冲区里 `addr mod 4 == 2` 的非对齐地址 |

→ 初判:**构造 ping 包、写 IP/ICMP 头时发生了非对齐访问**。

### 2. 排除「错位的符号定位」

日志里的 `reloc pc` 是链接地址,但板上跑的是 `Jun 17 22:14` 那份,和重编的布局
不同,直接查 System.map 得到的 `nfs_umountall_reply` 等函数是**误判**(静态函数不在
符号表,落到了前一个全局符号区间)。改为反汇编带完整符号的 ELF。

### 3. 反汇编验证 + 排除错误假设

- 先怀疑「新 gcc 生成了无视对齐位的 `ldrd/strd/ldm/stm`」→ 扫
  `net.o/arp.o/checksum.o/bootp.o/fec_mxc.o`:**全为 0**,假设否定。
- 网络代码里全是 `strb/strh/str`。其中 `ping_start` 里 `str r1,[r4,#20]`:
  `r4 = net_tx_packet + 14`,缓冲区按 32 字节对齐 → `r4` 必为 `2 mod 4`
  → 这是一条**非对齐字存储**。

### 4. 找到「为什么非对齐就崩」

查启动汇编 `arch/arm/cpu/armv7/start.S:130`:

```asm
orr r0, r0, #0x00000002   @ set bit 1 (--A-) Align
```

→ U-Boot **显式开启了 SCTLR.A(对齐异常)**。开启后,非对齐的字/半字访问硬件直接
触发 `data abort`。这是 U-Boot 的标准设计:要求所有访问对齐。

### 5. 找到「为什么新 gcc 才会生成非对齐字写」

查包头结构 `struct ip_udp_hdr` / `struct icmp_hdr`(`include/net.h`):
**没有 `__attribute__((packed))`**。gcc 因此认为它们 4 字节对齐,把相邻的
`type/code/checksum` 三个字段写**合并成一条字存储**(store-merging 优化),但实际
地址是 `2 mod 4` → 撞 A 位 → abort。

### 6. 对照实验确定真正有效的 flag

用不同 flag 重编 `ping.c`,盯住 `str r1,[r4,#20]`:

| 编译选项 | 偏移20的写 | 是否修复 |
|---|---|---|
| 默认(已含 `-mno-unaligned-access`) | `str`(非对齐字) | ❌ |
| `-mno-unaligned-access` | `str`(同上) | ❌(对非 packed 无效) |
| **`-fno-store-merging`** | **`strb`(逐字节)** | ✅ |

> 注意:U-Boot 默认就带了 `-mno-unaligned-access`,但它对「gcc 自认为对齐」的
> 非 packed 结构无效,这是关键发现。

### 7. 确认接收侧安全

反汇编 `net_process_received_packet`:读包头**只用 `ldrh`(偶数偏移,半字对齐
安全)和 `ldrb`**,无非对齐字 `ldr`。两次崩溃(ping、`BOOTP broadcast 1`)其实
都发生在**构造/发送**包时,均属 store 侧,`-fno-store-merging` 可一并解决。

## 四、根因结论

> U-Boot 运行时开启了 CPU 对齐异常(SCTLR.A=1),而网络包头位于以太负载偏移 +14、
> 天然非 4 字节对齐。**gcc 7+ 的 store-merging 优化**把包头相邻字段的写合并成非对齐
> 的字/半字存储 → `data abort` → WDOG 复位。老工具链(gcc 4.9)无此优化,故正点
> 原子测试版正常。

## 五、修改内容

| 文件 | 改动 | 目的 |
|---|---|---|
| `arch/arm/config.mk:22` | `PLATFORM_RELFLAGS += $(call cc-option, -fno-store-merging)` | **修复网络 abort**(核心) |
| `arch/arm/Makefile:19` | `cc-option` 探测改为固定 `-march=armv7-a` | 让 gcc 13 能编过 |

设计取舍:**没有去清 SCTLR.A**——保留 U-Boot 的对齐安全检查,只用编译选项精准
消除错误代码生成;接收侧本就对齐安全,无需改动。`cc-option` 包裹保证对老编译器
(无此选项时)自动忽略,向后兼容。

`arch/arm/config.mk` 实际加入的内容:

```make
# U-Boot runs with the CPU alignment-abort (SCTLR.A) bit enabled, so the
# compiler must never merge adjacent struct-field writes into a single wider
# (halfword/word) store: the network headers (IP/ICMP/ARP/UDP) sit at the
# Ethernet payload offset (+14) and are therefore not 4-byte aligned. GCC >= 7
# enables the gimple store-merging pass which produces exactly such unaligned
# wide stores, causing a "data abort" on the first ping/bootp. Disable it.
PLATFORM_RELFLAGS += $(call cc-option, -fno-store-merging)
```

## 六、验证

- 代码生成层面已确认:`ping_start` 偏移20的写由 `str`→`strb`;ping/bootp/arp 中
  「字写到包头指针」残留数为 0;`-fno-store-merging` 已进入编译命令。
- 产物:`u-boot.imx`(424960 字节)编译成功。
- **待真机确认**:烧录新 `u-boot.imx` 后 `ping 192.168.5.161`,验证不再 `data abort`。

## 七、编译命令备忘

```bash
cd uboot-imx-rel_imx_4.1.15_2.1.0_ga_alientek
make distclean
make ARCH=arm CROSS_COMPILE=arm-linux-gnueabihf- mx6ull_alientek_emmc_defconfig
make ARCH=arm CROSS_COMPILE=arm-linux-gnueabihf- -j$(nproc)
# 产物:u-boot.imx
```
