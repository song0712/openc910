# OpenC910 项目 Code Wiki

## 1. 项目概述

OpenC910 是平头哥半导体（T-Head Semiconductor）开源的玄铁C910处理器的完整RTL代码项目。这是一个高性能、多核、64位的RISC-V处理器实现。

### 1.1 项目信息
- **版权所有**: 2019-2021 T-Head Semiconductor Co., Ltd.
- **开源许可证**: Apache License, Version 2.0
- **核心架构**: RISC-V RV64GCV

---

## 2. 目录结构

```
/workspace
├── C910_RTL_FACTORY/        # 处理器RTL源代码
│   ├── gen_rtl/             # Verilog源文件
│   │   ├── biu/             # 总线接口单元
│   │   ├── ciu/             # 核心互连单元
│   │   ├── clint/           # 核心级中断控制器
│   │   ├── clk/             # 时钟管理
│   │   ├── common/          # 公共模块
│   │   ├── cp0/             # 控制协处理器0
│   │   ├── cpu/             # CPU顶层
│   │   ├── filelists/       # 文件列表
│   │   ├── fpga/            # FPGA内存模型
│   │   ├── had/             # 硬件调试
│   │   ├── idu/             # 指令分发单元
│   │   ├── ifu/             # 指令获取单元
│   │   ├── iu/              # 整数单元
│   │   ├── l2c/             # L2缓存
│   │   ├── lsu/             # 加载存储单元
│   │   ├── mmu/             # 内存管理单元
│   │   ├── plic/            # 平台级中断控制器
│   │   ├── pmp/             # 物理内存保护
│   │   ├── pmu/             # 性能监控单元
│   │   ├── rst/             # 复位管理
│   │   ├── rtu/             # 重定序单元
│   │   ├── vfalu/           # 向量浮点ALU
│   │   ├── vfdsu/           # 向量浮点除法/开方单元
│   │   ├── vfmau/           # 向量浮点乘累加单元
│   │   └── vfpu/            # 向量浮点处理单元
│   └── setup/               # 环境设置脚本
├── smart_run/               # 仿真环境
│   ├── impl/                # 实现相关
│   │   ├── mem_icg_test/    # 内存和时钟门控测试
│   │   ├── memlist/         # 内存列表生成
│   │   ├── sdc/             # Synopsys设计约束
│   │   └── upf/             # 统一功耗格式
│   ├── logical/             # 逻辑仿真环境
│   │   ├── ahb/             # AHB总线
│   │   ├── apb/             # APB总线
│   │   ├── axi/             # AXI总线
│   │   ├── common/          # 公共模块
│   │   ├── filelists/       # 仿真文件列表
│   │   ├── gpio/            # GPIO外设
│   │   ├── mem/             # 内存模型
│   │   ├── pmu/             # PMU模型
│   │   ├── tb/              # 测试平台
│   │   └── uart/            # UART外设
│   ├── setup/               # 工具链设置
│   ├── tests/               # 测试用例
│   │   ├── bin/             # 二进制工具
│   │   ├── cases/           # 测试案例
│   │   ├── lib/             # 测试库
│   │   └── regress/         # 回归测试
│   └── Makefile             # 主Makefile
├── doc/                     # 文档
│   ├── QR_code_openXuantie.png
│   ├── openc910_datasheet.pdf
│   ├── 玄铁C910用户手册_20240627.pdf
│   └── 玄铁C910集成手册_20240627.pdf
├── LICENSE
└── README.md
```

---

## 3. 核心架构与模块职责

### 3.1 顶层架构

OpenC910处理器的顶层模块是 [openC910.v](file:///workspace/C910_RTL_FACTORY/gen_rtl/cpu/rtl/openC910.v)，它包含以下主要组件：

1. **多个CPU核心** (ct_top实例)
2. **CIU (Core Interconnect Unit)** - 核心互连单元
3. **L2 Cache** - 二级缓存
4. **PLIC (Platform-Level Interrupt Controller)** - 平台级中断控制器
5. **CLINT (Core-Local Interruptor)** - 核心级中断控制器
6. **调试模块** - 硬件调试支持

### 3.2 核心CPU模块 ([ct_top.v](file:///workspace/C910_RTL_FACTORY/gen_rtl/cpu/rtl/ct_top.v))

单个CPU核心由以下子模块组成：

| 模块 | 路径 | 功能描述 |
|------|------|----------|
| **IFU** | `ifu/rtl/` | 指令获取单元，负责从内存获取指令，包括分支预测、指令缓存 |
| **IDU** | `idu/rtl/` | 指令分发单元，负责指令解码、寄存器重命名、发射队列管理 |
| **IU** | `iu/rtl/` | 整数执行单元，包含ALU、乘除法器、分支处理 |
| **LSU** | `lsu/rtl/` | 加载存储单元，处理内存访问，包含数据缓存 |
| **MMU** | `mmu/rtl/` | 内存管理单元，提供虚拟地址到物理地址的转换 |
| **CP0** | `cp0/rtl/` | 控制协处理器0，处理特权模式操作和系统控制 |
| **RTU** | `rtu/rtl/` | 重定序单元，负责指令退休和异常处理 |
| **BIU** | `biu/rtl/` | 总线接口单元，与外部总线交互 |
| **VFPU** | `vfpu/rtl/` | 向量浮点处理单元 |
| **HAD** | `had/rtl/` | 硬件调试模块 |
| **PMU** | `pmu/rtl/` | 性能监控单元 |

### 3.3 系统互连模块

| 模块 | 路径 | 功能描述 |
|------|------|----------|
| **CIU** | `ciu/rtl/` | 核心互连单元，连接多个CPU核心、L2缓存和外部总线 |
| **L2C** | `l2c/rtl/` | L2缓存，共享给多个CPU核心 |
| **PLIC** | `plic/rtl/` | 平台级中断控制器，管理外部中断 |
| **CLINT** | `clint/rtl/` | 核心级中断控制器，处理软件中断和定时器中断 |

---

## 4. 主要模块详情

### 4.1 指令获取单元 (IFU)

**主要文件**:
- [ct_ifu_top.v](file:///workspace/C910_RTL_FACTORY/gen_rtl/ifu/rtl/ct_ifu_top.v) - IFU顶层
- [ct_ifu_addrgen.v](file:///workspace/C910_RTL_FACTORY/gen_rtl/ifu/rtl/ct_ifu_addrgen.v) - 地址生成
- [ct_ifu_bht.v](file:///workspace/C910_RTL_FACTORY/gen_rtl/ifu/rtl/ct_ifu_bht.v) - 分支历史表
- [ct_ifu_btb.v](file:///workspace/C910_RTL_FACTORY/gen_rtl/ifu/rtl/ct_ifu_btb.v) - 分支目标缓冲
- [ct_ifu_icache_data_array0.v](file:///workspace/C910_RTL_FACTORY/gen_rtl/ifu/rtl/ct_ifu_icache_data_array0.v) - I-Cache数据数组

**关键功能**:
- 指令流预取
- 分支预测（BHT, BTB, RAS）
- 指令缓存管理
- 指令缓冲

### 4.2 指令分发单元 (IDU)

**主要文件**:
- [ct_idu_top.v](file:///workspace/C910_RTL_FACTORY/gen_rtl/idu/rtl/ct_idu_top.v) - IDU顶层
- [ct_idu_id_ctrl.v](file:///workspace/C910_RTL_FACTORY/gen_rtl/idu/rtl/ct_idu_id_ctrl.v) - 指令解码控制
- [ct_idu_ir_ctrl.v](file:///workspace/C910_RTL_FACTORY/gen_rtl/idu/rtl/ct_idu_ir_ctrl.v) - 指令寄存器控制
- [ct_idu_rf_ctrl.v](file:///workspace/C910_RTL_FACTORY/gen_rtl/idu/rtl/ct_idu_rf_ctrl.v) - 寄存器文件控制

**关键功能**:
- 指令解码
- 寄存器重命名
- 依赖检查
- 指令发射到执行单元

### 4.3 加载存储单元 (LSU)

**主要文件**:
- [ct_lsu_top.v](file:///workspace/C910_RTL_FACTORY/gen_rtl/lsu/rtl/ct_lsu_top.v) - LSU顶层
- [ct_lsu_dcache_top.v](file:///workspace/C910_RTL_FACTORY/gen_rtl/lsu/rtl/ct_lsu_dcache_top.v) - 数据缓存顶层
- [ct_lsu_ld_ag.v](file:///workspace/C910_RTL_FACTORY/gen_rtl/lsu/rtl/ct_lsu_ld_ag.v) - 加载地址生成
- [ct_lsu_st_ag.v](file:///workspace/C910_RTL_FACTORY/gen_rtl/lsu/rtl/ct_lsu_st_ag.v) - 存储地址生成
- [ct_lsu_pfu.v](file:///workspace/C910_RTL_FACTORY/gen_rtl/lsu/rtl/ct_lsu_pfu.v) - 预取单元

**关键功能**:
- 虚拟地址到物理地址转换
- 数据缓存访问
- 加载/存储队列管理
- 内存一致性维护
- 预取优化

### 4.4 内存管理单元 (MMU)

**主要文件**:
- [ct_mmu_top.v](file:///workspace/C910_RTL_FACTORY/gen_rtl/mmu/rtl/ct_mmu_top.v) - MMU顶层
- [ct_mmu_iutlb.v](file:///workspace/C910_RTL_FACTORY/gen_rtl/mmu/rtl/ct_mmu_iutlb.v) - 指令微TLB
- [ct_mmu_dutlb.v](file:///workspace/C910_RTL_FACTORY/gen_rtl/mmu/rtl/ct_mmu_dutlb.v) - 数据微TLB
- [ct_mmu_jtlb.v](file:///workspace/C910_RTL_FACTORY/gen_rtl/mmu/rtl/ct_mmu_jtlb.v) - 联合TLB
- [ct_mmu_ptw.v](file:///workspace/C910_RTL_FACTORY/gen_rtl/mmu/rtl/ct_mmu_ptw.v) - 页表遍历

**关键功能**:
- 虚拟地址转换
- TLB管理
- 页表遍历
- 内存属性检查

---

## 5. 测试用例

项目提供了丰富的测试用例，位于 [smart_run/tests/cases/](file:///workspace/smart_run/tests/cases/) 目录：

| 测试类别 | 测试案例 | 描述 |
|----------|----------|------|
| **ISA测试** | ISA_IMAC | 基础整数指令测试 |
| | ISA_FP | 浮点指令测试 |
| | ISA_AMO | 原子内存操作测试 |
| | ISA_THEAD | 玄铁扩展指令测试 |
| | ISA_BARRIER | 内存屏障指令测试 |
| **缓存测试** | cache_op | 缓存操作测试 |
| **MMU测试** | MMU | 内存管理单元测试 |
| **中断测试** | plic_int | 平台级中断控制器测试 |
| **调试测试** | debug_gpr | 通用寄存器读写调试 |
| | debug_memory | 内存读写调试 |
| **性能测试** | coremark | CoreMark性能基准测试 |
| **示例程序** | hello_world | Hello World示例 |
| | sleep | 低功耗睡眠模式测试 |
| | csr | 控制状态寄存器操作测试 |
| | smoke_bus | 总线冒烟测试 |

---

## 6. 项目依赖与运行环境

### 6.1 工具依赖

| 工具 | 推荐版本 | 用途 |
|------|----------|------|
| **RISC-V GNU工具链** | 平头哥定制版 | 编译测试程序 |
| **Icarus Verilog** | 最新版 | Verilog仿真 |
| **Verilator** | 4.215或更高 | 高性能Verilog仿真 |
| **VCS** | 最新版 | Synopsys仿真器（可选） |
| **NCSim (irun)** | 最新版 | Cadence仿真器（可选） |
| **Verdi** | 最新版 | 波形调试（可选） |

### 6.2 运行环境配置

#### 步骤1：设置环境变量

```bash
cd /workspace/C910_RTL_FACTORY
source setup/setup.csh
```

#### 步骤2：下载和配置GNU工具链

从平头哥社区下载RISC-V GNU工具链，并在 `smart_run/setup/` 中配置。

### 6.3 仿真流程

项目使用 [Makefile](file:///workspace/smart_run/Makefile) 管理仿真流程：

#### 主要目标

| 目标 | 功能 |
|------|------|
| `make help` | 显示帮助信息 |
| `make showcase` | 列出所有可用测试用例 |
| `make compile` | 编译RTL和测试平台 |
| `make buildcase CASE=<casename>` | 编译测试用例 |
| `make runcase CASE=<casename>` | 运行单个测试用例 |
| `make regress` | 运行所有测试用例并生成报告 |
| `make clean` | 清理工作目录 |

#### 运行参数

| 参数 | 选项 | 说明 |
|------|------|------|
| `SIM` | vcs / nc / verilator / iverilog | 选择仿真器 |
| `CASE` | 见showcase列表 | 选择测试用例 |
| `DUMP` | on / off | 是否生成波形文件 |
| `THREADS` | 数字 | Verilator仿真线程数 |

#### 示例命令

```bash
# 使用iverilog运行hello_world
cd /workspace/smart_run
make runcase CASE=hello_world

# 使用Verilator运行coremark，8线程
make runcase CASE=coremark SIM=verilator THREADS=8

# 使用VCS运行并生成波形
make runcase CASE=ISA_IMAC SIM=vcs DUMP=on
```

---

## 7. RTL文件列表

所有RTL源文件在 [C910_asic_rtl.fl](file:///workspace/C910_RTL_FACTORY/gen_rtl/filelists/C910_asic_rtl.fl) 中定义。

关键顶层文件：
- [openC910.v](file:///workspace/C910_RTL_FACTORY/gen_rtl/cpu/rtl/openC910.v) - 芯片顶层
- [ct_top.v](file:///workspace/C910_RTL_FACTORY/gen_rtl/cpu/rtl/ct_top.v) - 单CPU核心顶层
- [ct_core.v](file:///workspace/C910_RTL_FACTORY/gen_rtl/cpu/rtl/ct_core.v) - 核心内部模块
- [ct_ciu_top.v](file:///workspace/C910_RTL_FACTORY/gen_rtl/ciu/rtl/ct_ciu_top.v) - CIU顶层
- [ct_l2cache_top.v](file:///workspace/C910_RTL_FACTORY/gen_rtl/l2c/rtl/ct_l2cache_top.v) - L2缓存顶层
- [plic_top.v](file:///workspace/C910_RTL_FACTORY/gen_rtl/plic/rtl/plic_top.v) - PLIC顶层

---

## 8. 总线接口

OpenC910 使用 **AXI4** 作为主要外部总线接口，支持以下特性：

- 128位数据宽度
- 40位地址宽度
- 支持缓存一致性操作
- 多种事务类型（读、写、原子操作等）

此外还提供 **APB** 接口用于访问系统控制寄存器和调试模块。

---

## 9. 配置选项

处理器支持多种配置选项，通过 [cpu_cfig.h](file:///workspace/C910_RTL_FACTORY/gen_rtl/cpu/rtl/cpu_cfig.h) 定义，包括：
- 核心数量
- 缓存大小
- 指令/数据缓存路数
- TLB条目数
- 浮点/向量扩展支持

---

## 10. 相关文档

项目包含详细的中文文档：
- [玄铁C910用户手册_20240627.pdf](file:///workspace/doc/玄铁C910用户手册_20240627.pdf) - 用户使用手册
- [玄铁C910集成手册_20240627.pdf](file:///workspace/doc/玄铁C910集成手册_20240627.pdf) - SoC集成指南
- [openc910_datasheet.pdf](file:///workspace/doc/openc910_datasheet.pdf) - 数据手册

---

## 11. 贡献与社区

- 可以通过扫描 [QR_code_openXuantie.png](file:///workspace/doc/QR_code_openXuantie.png) 中的二维码加入讨论群
- 项目开源在 GitHub（需要查看具体链接）

---

## 12. 快速开始

### 运行Hello World示例

```bash
# 1. 进入仿真环境目录
cd /workspace/smart_run

# 2. 查看可用测试用例
make showcase

# 3. 运行hello_world（默认使用iverilog）
make runcase CASE=hello_world

# 4. 查看仿真输出
# 输出将在 ./work/ 目录中生成
```

---

*最后更新时间：2026-05-11*
