---
title: Week01｜从 OBC 构建到 bootk
date: 2026-12-26
period: 2026-12-26 ~ 2027-01-01
source: AI 辅助拓展学习计划（z:\BSP_Study\week01\README.md）
tags:
  - 底软学习
  - 拓展学习
  - IMX6ULL
  - OBC
  - U-Boot
  - bootk
status: in-progress
---

# 第 1 周｜从 OBC 构建到 `bootk`

> [!abstract] 本周说明
> - **时间**：`2026-12-26` 至 `2027-01-01`（每天约 2 小时）
> - **环境范围**：只用正点原子板及本机 `i.MX6ULL` 工程
> - **学习原则**：每项任务**留下证据再勾选**；每天最后 10 分钟合上源码，口述当天结论，再回头核实；若只有 1 小时，优先完成当天**第一项和验收**。
> - **路径约定**：
>   - `OBC`：`~/OBC_Code`
>   - `SDK`：`~/imx6ull_sdk_source/uboot`

## 7 天进度总览

| 天数 | 日期 | 主题 | 状态 |
| :--- | :--- | :--- | :---: |
| Day 1 | 12/26 | 从本机镜像到开发板启动（约 3h20m） | - [ ] |
| Day 2 | 12/27 | 追踪一条构建命令 | - [ ] |
| Day 3 | 12/28 | 编译并验证自己的改动 | - [ ] |
| Day 4 | 12/29 | 读懂重定位 | - [ ] |
| Day 5 | 12/30 | OBC 在什么时候接管启动？ | - [ ] |
| Day 6 | 12/31 | 从 `bootk` 追到 `bootz` | - [ ] |
| Day 7 | 01/01 | 独立实现一个只读命令 | - [ ] |
| 自测 | 周末 | 5 题自测（建议 ≥ 8/10） | __/10 |

---

## Day 1 · 12/26｜从本机镜像到开发板启动

> [!info] 今日安排
> 按 **4 项任务 + 复盘** 进行，共约 **3 小时 20 分钟**。前两项在虚拟机完成，第三项看板卡和串口，第四项回到源码。
> **只做观察和对比，不修改代码、不烧录、不保存环境变量。**

### 任务清单

- [ ] **任务一 · 30 分钟 · 理解**：画出 OBC、SDK、工具链之间的关系。
- [ ] **任务二 · 40 分钟 · 掌握**：独立验证两个 U-Boot 镜像的差别。
- [ ] **任务三 · 40 分钟 · 掌握**：用板卡信息和串口输出区分四个启动来源。
- [ ] **任务四 · 60 分钟 · 了解**：用自己的话概括四个板级初始化函数。
- [ ] **复盘 · 30 分钟**：合上源码，画图并回答文末三个问题。

---

### 任务一｜认识开发环境和 OBC 工程

在虚拟机打开终端，先看构建配置，再比较虚拟机 CPU 架构和编译器的目标平台：

```bash
cd ~/OBC_Code
grep -E '^CONFIG_(PLATFORM_IMX6ULL|PLATFORM_CONFIG|SDK_NAME|UBOOT_BIN_NAME|OBC_SDK_ARCH|OBC_SDK_COMP)=' .config
uname -m
~/toolchain/imx6ull-host/bin/arm-buildroot-linux-gnueabihf-gcc -dumpmachine
```

| 目录                      | 打开哪里                 | 找到什么                      |
| :---------------------- | :------------------- | :------------------------ |
| `~/OBC_Code/`           | `.config`、`build.sh` | 选用的平台、SDK 名称、编译器前缀和原生镜像名  |
| `~/imx6ull_sdk_source/` | `uboot/`、`kernel/`   | U-Boot 与 Linux 内核各自的源码位置  |
| `~/toolchain/`          | `imx6ull-host/bin/`  | 在虚拟机中运行、为开发板生成 ARM 代码的编译器 |

> [!success] 任务一验收
> 画出三个目录的关系，说明**谁组织构建、谁提供源码、谁生成目标代码**。结合两条架构输出，解释为什么虚拟机默认的本机 GCC 不能直接替代这套 ARM 交叉编译器。（Makefile 的具体调用留到 Day 2。）

---
OBC_Code负责整个bsp工程的组织构建，编译配置，打包和自定义命令比如update什么的。
imx6ull这个文件夹负责储存uboot，kernel的源码。
toolchain负责提供交叉编译的工具
### 任务二｜验证 OBC 封装给 U-Boot 加了什么

**① 先看大小和文件开头**（试着预测第三条 `hexdump` 的输出会与前两条中的哪一条相同）：

```bash
cd ~/OBC_Code
stat -c '%s %n' output/tmp/u-boot-dtb.imx output/image/imx6ull-uboot.bin
hexdump -C -n 32 output/tmp/u-boot-dtb.imx
hexdump -C -n 32 output/image/imx6ull-uboot.bin
hexdump -C -s 512 -n 32 output/image/imx6ull-uboot.bin
```

**② 比较整个载荷，记下本机原生镜像的版本和编译时间**（供任务三对照）：

```bash
cd ~/OBC_Code
tail -c +513 output/image/imx6ull-uboot.bin | cmp - output/tmp/u-boot-dtb.imx && echo MATCH
strings output/tmp/u-boot-dtb.imx | grep '^U-Boot 20' | head
```

> [!note] 核对结果
> 当前原生镜像为 **609280 字节**，封装镜像为 **609792 字节**。封装文件开头能看到 `OBCFS`，偏移 `0x200` 处开始的内容与原生镜像开头相同。（重新构建后大小可能变化。）

```text
原生镜像   [i.MX 启动镜像]
封装镜像   [512 字节 OBC 头][i.MX 启动镜像]
           偏移 0           偏移 512，即第 513 个字节
```

> [!success] 任务二验收
> - 解释为什么 `hexdump -s 512` 和 `tail -c +513` 指向同一个位置。
> - 说明 `MATCH` 验证了哪两个文件的哪些内容，以及为什么仅凭它无法确认板上运行的版本。
> - 区分 **Boot ROM 使用的原生启动镜像** 和 **OBC 升级流程使用的封装镜像**。

---

### 任务三｜确认开发板从哪里启动

先看板卡丝印、核心板型号、启动拨码和 SD 卡是否在位，核对实物是 `i.MX6UL` 还是 `i.MX6ULL`（工程名只能说明构建目标）。

若串口已经停在 U-Boot 的 `=>` 提示符，依次执行以下**只读查询**并保留原始输出；暂时没有串口时，用已有日志填写能确认的部分，其余写“待确认”。

```text
version
mmc list
printenv bootcmd mmcboot bootargs loadaddr fdt_addr
help bootk
```

| 要记录的项目 | 结果或待确认 | 证据或下一步核实方法 |
| :--- | :--- | :--- |
| 核心板型号、硬件版本、拨码、SD 卡 | | 板卡丝印和对应版本手册 |
| 板上 U-Boot 版本和编译时间 | | 与任务二的版本字符串比较 |
| Boot ROM 从哪里读 U-Boot | | 拨码定义、启动日志，必要时核实 ROM 启动信息 |
| OBC 从哪里读内核 | | `bootcmd`、`mmcboot` 和实际加载日志 |
| Linux 用的 DTB 从哪里来 | | 设备树加载日志、任务四的 FDT 初始化函数 |
| Linux 准备挂载哪个 rootfs | | `bootargs` 中的 `root=`、`nfsroot=` |
| 内核与 DTB 的 RAM 加载地址 | | `loadaddr`、`fdt_addr`，与任务四中的地址对照 |

> [!success] 任务三验收
> 能分别说明 **U-Boot、内核、DTB、rootfs** 的来源；能解释为什么 `mmc list` 只列出设备，为什么 `root=/dev/nfs` 只说明预期挂载目标。缺少证据时写明还要看什么。串口实测未完成时保留第三项未勾选，先继续读源码。

---

### 任务四｜初读 OBC 板级初始化

在 VS Code 打开 `~/OBC_Code/bootloader/obcbase/board/imx/board_config_imx6ull.c`。每个函数约 15 分钟，只找关键语句、读懂用途并写一句总结。（函数指针调用链和环境变量存储布局留到 Day 5。）

| 函数 | 重点找的语句 | 阅读时回答 |
| :--- | :--- | :--- |
| `imx6ull_board_hw_init()` | `bootdev = 1`、`find_mmc_device()`、`mmc_init()`、`blk_select_hwpart_devnum()` | 当前 2024.04 分支选了哪个设备和硬件分区？这能证明 Boot ROM 的启动来源吗？ |
| `imx6ull_board_env_init()` | `env_set()`、`bootcmd`、`mmcboot`、`env_save()` | eMMC 分支如何从 `bootcmd` 走到 `bootk`？哪些设置可能被保存？ |
| `imx6ull_board_fdt_init()` | `gd->fdt_blob`、`obc_blk_parse_fdt()`、`obc_fdt_load_to_mem()` | 哪份设备树提供分区表？哪份交给 Linux？ |
| `imx6ull_board_args_init()` | `iPartType`、`obc_bootargs_set()` | A/B 槽位如何影响根分区？手动设置的 NFS 参数为什么可能在重启后改变？ |

> [!tip] 顺手练 C 指针
> 找到 `BOARD_ABILITY_TABLE_T *pstAbi` 和 `pstAbi->stBoot.iMediaId = bootdev`。说出指针指向什么、这次赋值改了哪个成员，并试着用 `(*pstAbi)` 改写到笔记里。

> [!success] 任务四验收
> 每个函数用一句话说明它为后续启动准备了什么。回到任务三补充源码证据，并将**源码默认值**和**板上实测值**分开记录。

---

### 复盘｜今天能独立讲清什么？

用 20 分钟整理一张**工程关系图**、一张**镜像结构图**和**任务三的记录表**。最后 10 分钟合上源码，口述以下三个问题：

1. 我的代码在哪？从 OBC 工程到两份 U-Boot 镜像，分别经历了哪些处理？
2. 从上电到 Linux 挂载根文件系统，U-Boot、内核、设备树和 rootfs 分别从哪里来？哪些仍待确认？
3. OBC 在启动过程中做了哪些准备？如果要追查 NFS 参数为什么被改写，先看哪个函数？

> [!quote] 今日笔记
> 我已经验证了 `______`。还无法确认 `______`。下一步准备用 `______` 验证。

> [!example]- Day 1 记录与证据（点击展开填写）
> - **任务一（三目录关系图 & 交叉编译原因）**：
> - **任务二（`stat` / `hexdump` / `strings` 输出与对比结论）**：
> - **任务三（板卡丝印 / 串口完整输出）**：
> - **任务四（四个函数一句话总结 & `(*pstAbi)` 改写）**：
> - **复盘口述核实小结**：

---

## Day 2 · 12/27｜追踪一条构建命令

### 任务清单

- [ ] 从 `OBC` 的 `build.sh`、`Makefile`、`scripts/imx6ull/uboot.mk` 找出平台名、编译器前缀、配置文件、原生镜像和封装步骤。
- [ ] 对照 `SDK` 的 `Makefile` 和 `OBC` 的 `bootloader/obcbase/Makefile`，定位 `cmd_bootk.o` 如何加入链接。
- [ ] 查现有链接映射文件，确认 `do_bootk`、`obc_board_init` 出现在什么位置。

### 操作命令

```bash
cd ~/imx6ull_sdk_source/uboot
grep -n 'obcbase' Makefile
grep -nE 'do_bootk|obc_board_init|imx6ull_board_env_init' u-boot.map
```

### 验收

> [!success] 验收标准
> - 画一张从 `./build.sh uboot` 到两个镜像的图。
> - 解释只修改 `SDK` 的 `.config` 为什么下次构建可能失效。

> [!example]- Day 2 记录与证据（点击展开填写）
> - **关键信息表（平台名 / 编译器前缀 / 配置文件 / 原生镜像 / 封装步骤）**：
> - **`cmd_bootk.o` 链接路径**：
> - **`u-boot.map` 命中结果**：
> - **构建流程图与 `.config` 失效原因**：

---

## Day 3 · 12/28｜编译并验证自己的改动

### 任务清单

- [ ] 先检查两个工程的 `git status --short`。构建会覆盖 `SDK` 的 `.config` 和同名产物，**先备份**；不要覆盖自己的源码修改。
- [ ] 在 `OBC` 的 `bootloader/obcbase/cmd/cmd_bootk.c` 中，给 `do_bootk()` 已有的第一条地址打印加唯一前缀 `W1_BOOTK`，记录修改前后差异。
- [ ] 构建成功后，在原生镜像中找到标记。若失败，记录第一条实际错误及解决办法，**不用旧镜像作为成功证据**。

### 操作命令

**① 状态检查与备份**

```bash
cd ~/OBC_Code
git status --short
git -C ~/imx6ull_sdk_source/uboot status --short
backup=$(mktemp -d ~/BSP_Study/week01/before-build.XXXXXX)
echo "$backup"
cp ~/imx6ull_sdk_source/uboot/.config ~/imx6ull_sdk_source/uboot/u-boot-dtb.imx "$backup/"
cp output/tmp/u-boot-dtb.imx "$backup/obc-tmp.imx"
cp output/image/imx6ull-uboot.bin "$backup/"
```

**② 检查备份完成后，修改源码并执行**

```bash
cd ~/OBC_Code
./build.sh uboot > ~/BSP_Study/week01/build.log 2>&1 && strings output/tmp/u-boot-dtb.imx | grep -F W1_BOOTK
tail -n 15 ~/BSP_Study/week01/build.log
```

### 验收

> [!success] 验收标准
> - 能区分三件事：**“代码编入镜像”**、**“镜像写入介质”**、**“板子执行了这行代码”**（今天验证第一项）。
> - 说出开机停在命令行时为何可能看不到该标记。

> [!example]- Day 3 记录与证据（点击展开填写）
> - **备份目录路径**：
> - **修改前后 `git diff`**：
> - **`strings` 命中结果 / 构建报错记录**：
> - **口述核实小结**：

---

## Day 4 · 12/29｜读懂重定位

### 任务清单

- [ ] 打开 `SDK` 的 `arch/arm/lib/crt0.S`，先读开头注释，再找 `board_init_f`、`relocate_code`、`board_init_r`。
- [ ] 到 `common/board_f.c` 找出重定位目标地址的准备过程；到 `common/board_r.c` 找出重定位后执行的初始化列表。
- [ ] 若板上有 `bdinfo` 命令，观察 `DRAM`、`relocaddr` 和栈相关信息。**不要把链接地址、运行地址和内核加载地址混在一起。**

### 验收

> [!success] 验收标准
> 不看源码，用两分钟解释**栈、`gd`、DRAM 和重定位**之间的关系。能在源码中指到三个阶段即可，暂不逐条翻译汇编。

> [!example]- Day 4 记录与证据（点击展开填写）
> - **三个阶段源码位置（文件 + 行号）**：
> - **`bdinfo` 输出记录**：
> - **两分钟口述提纲**：

---

## Day 5 · 12/30｜OBC 在什么时候接管启动？

### 任务清单

- [ ] 从 `SDK` 的 `common/board_r.c` 找到 `do_obcboot` 与 `run_main_loop` 的先后顺序，再追 `OBC` 的以下链路（后三个文件均相对 `bootloader/obcbase`）：
  ```text
  obc_base.c → board/board_config.c → board/imx/board_config_imx6ull.c
  ```
- [ ] 找到配置表中的函数指针，写出**硬件、环境、设备树、启动参数**的初始化顺序；查明哪个函数重设 `bootcmd`，哪个函数生成 `bootargs`。
- [ ] 对照 `SDK` 的 `env/mmc.c`、`arch/arm/mach-imx/mmc_env.c` 及 `.config`，计算环境区范围，再与 `arch/arm/dts/imx6ul-14x14-evk.dtsi` 中 `fdt0` 的范围比较。

### 验收

> [!success] 验收标准
> - 能解释为什么 `bootdev = 1` 不能直接证明 Boot ROM 从 eMMC 启动。
> - 能说清环境写入发生在哪个阶段、落到哪个设备时有重叠风险。

> [!warning] 核对参考与安全提醒
> - 当前配置环境区为 **`[0xE0000, 0xE2000)`**，`fdt0` 为 **`[0x80000, 0x100000)`**。
> - 仅在**相同存储设备和硬件分区**上才会重叠；分区预留空间重叠也不能证明已损坏有效 DTB。
> - 当前板级初始化含 `env_save()`，即便不手动 `saveenv`，重新上电也可能写环境。
> - **尚未核实介质和恢复路径时，不做反复重启、烧录或故障注入。**

> [!example]- Day 5 记录与证据（点击展开填写）
> - **初始化顺序与关键函数**：
> - **环境区 vs `fdt0` 计算过程**：
> - **口述核实小结**：

---

## Day 6 · 12/31｜从 `bootk` 追到 `bootz`

### 任务清单

- [ ] 在 `cmd/cmd_bootk.c` 找出选槽条件、备用槽条件、`bootz` 命令拼接（**只读 `i.MX6ULL` 分支**）。
- [ ] 在 `common/obc_blk.c` 的 `obc_blk_read_part_by_name()` 里标出**分区查找、按块读取、头部检查和载荷读取**，算出 `kernel0` 偏移 `0x200000` 对应的首个 512 字节块号。
- [ ] 画出四条路径（**只做纸面推演**）：
  1. A 成功
  2. A 读失败而 B 成功
  3. 两个槽都读失败
  4. 读成功但 `bootz` 失败
  - 查明读 B 后设备树与 `rootfs` 是否也切换。

### 验收

> [!success] 验收标准
> - 不看代码写出 `bootz` 的三个参数，解释中间的减号 `-`。
> - 能指出**读取失败回退**与**内核启动后发生 panic** 的区别。

> [!example]- Day 6 记录与证据（点击展开填写）
> - **`kernel0` 首个 512 字节块号计算**：
> - **四条路径示意图**：
> - **读 B 后 dtb / rootfs 是否切换**：
> - **口述核实小结**：

---

## Day 7 · 01/01｜独立实现一个只读命令

### 任务清单

- [ ] 仿照 `U_BOOT_CMD(bootk, ...)` 注册 `obcinfo`（先在同一个 C 文件中实现）。使用 `obc_ability_get()`，检查空指针，打印 OBC 选择的**设备号、槽位、内核地址、设备树地址**。**不要读写分区或保存环境。**
- [ ] 编译后检查 `u-boot.map` 和原生镜像字符串。给记录标明 **“仅编译验证”** 或 **“已上板验证”**（未确认安全启动路径时，编译验证即可）。
- [ ] 合上代码，五分钟讲完整个流程；画出一张图，分别标出**构建时、U-Boot 运行时、Linux 运行时**的动作。

### 验收

> [!success] 验收标准
> - 解释命令注册、回调参数、结构体指针访问以及失败返回。
> - 说明为什么打印 OBC 选择的设备号不能当成 Boot ROM 启动源。

> [!example]- Day 7 记录与证据（点击展开填写）
> - **验证等级**：`仅编译验证` / `已上板验证`
> - **`obcinfo` 实现片段**：
> - **`u-boot.map` / 字符串验证结果**：
> - **三阶段总流程图**：

---

## 周末自测

> [!tip] 评分规则
> 每题 **2 分**：独立讲解并给出源码或日志证据得 **2 分**；看笔记能答得 **1 分**；无法解释得 **0 分**。
> 建议达到 **8/10**，完成一次独立构建和一次只读命令编译。未通过的题目次日补做，不需要从头重读整个 U-Boot。

| # | 自测问题 | 得分 | 证据 / 备注 |
| :---: | :--- | :---: | :--- |
| 1 | 如何证明 `cmd_bootk.c` 的修改进入了最终原生镜像？ | /2 | |
| 2 | 两份 U-Boot 镜像的内容和用途有什么差别？ | /2 | |
| 3 | 重定位前后分别有哪些关键动作？ | /2 | |
| 4 | `bootcmd`、`bootargs`、`bootk`、`bootz` 在哪里生效？ | /2 | |
| 5 | A 槽读取失败后，当前代码实际回退了哪些内容？ | /2 | |
| **总分** | | **/10** | |
