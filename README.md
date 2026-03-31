# Customized-IPCM

**Customized Intel Performance Counter Monitor** — 基于 Intel PCM 的定制版，扩展了 iGPU 频率控制功能。

---

## 与 Intel PCM 的区别

| 特性 | Intel PCM (原版) | Customized-IPCM (本仓库) |
|------|-----------------|-------------------------|
| CPU 性能监控 | ✅ | ✅ |
| 内存带宽监控 | ✅ | ✅ |
| PCIe/NUMA 监控 | ✅ | ✅ |
| **iGPU 频率监控** | ❌ | ✅ **新增** |
| **iGPU 频率控制** | ❌ | ✅ **新增** |
| **iGPU Turbo 开关** | ❌ | ✅ **新增** |
| 维护者 | Intel Corporation | Zhoou |

本仓库 fork 自 [intel/pcm](https://github.com/intel/pcm)，主要新增了 **pcm-igpu** 工具，用于监控和控制 Intel 集成显卡的频率和功耗状态。

---

## 新增工具：pcm-igpu

`pcm-igpu` 是本仓库的核心新增功能，提供 iGPU 频率的实时监控和控制能力。

### 功能特性

- 📊 **实时频率监控** — 持续采样 iGPU 运行频率
- ⚡ **频率控制** — 设置目标频率进行功耗/性能调优
- 🔥 **Turbo 控制** — 开启/关闭 iGPU Turbo Boost
- 🔄 **恢复默认** — 一键重置 iGPU 电源设置
- 📝 **CSV 输出** — 支持数据导出用于后续分析

### 使用方法

```bash
# 监控 iGPU 频率（默认 1 秒间隔）
pcm-igpu

# 以 100ms 间隔高频采样
pcm-igpu 0.1

# 设置 iGPU 目标频率为 1200 MHz
pcm-igpu -freq=1200

# 关闭 Turbo Boost（限制最大频率）
pcm-igpu -turbo=off

# 恢复 iGPU 默认电源设置
pcm-igpu -restore

# 输出 CSV 格式到文件
pcm-igpu -csv=igpu_log.csv
```

### 频率范围

典型 Intel UHD Graphics 频率范围：
- **最小频率**：300 MHz
- **最大非 Turbo**：1650 MHz  
- **最大 Turbo**：1950 MHz

### 命令行参数

| 参数 | 说明 |
|------|------|
| `-h, --help` | 显示帮助信息 |
| `-csv[=file]` | CSV 格式输出（可指定文件） |
| `-freq=<MHz>` | 设置目标频率 |
| `-turbo=[on\|off]` | 开启/关闭 Turbo |
| `-restore` | 恢复默认设置 |
| `<delay>` | 采样间隔（秒） |

---

## 原有 PCM 工具

本仓库保留了 Intel PCM 的全部原有工具：

### 核心监控工具

| 工具 | 功能 |
|------|------|
| `pcm` | CPU 核心频率、IPC、缓存命中率、功耗等基础监控 |
| `pcm-memory` | 内存带宽监控（按通道/DIMM） |
| `pcm-pcie` | PCIe 带宽监控 |
| `pcm-numa` | 本地/远程内存访问监控 |
| `pcm-power` | CPU 电源状态、C-state、频率节流原因 |
| `pcm-latency` | L1 缓存未命中、内存延迟 |
| `pcm-iio` | PCIe 设备级带宽监控 |

### 高级工具

| 工具 | 功能 |
|------|------|
| `pcm-accel` | IAA/DSA/QAT 加速器监控 |
| `pcm-tsx` | TSX 事务性能监控 |
| `pcm-core` | 任意 PMU 事件查询 |
| `pcm-raw` | 原始 MSR 事件编程 |
| `pcm-msr` | MSR 读写工具 |
| `pcm-mmio` | MMIO 寄存器访问 |

### 服务端工具

| 工具 | 功能 |
|------|------|
| `pcm-sensor-server` | HTTP/Prometheus 指标导出 |
| `pcm-service` | Windows perfmon 集成 |

---

## 编译

### 依赖

- CMake >= 3.5
- C++17 编译器
- pthread

### 编译步骤

```bash
# 克隆仓库（含子模块）
git clone --recursive https://github.com/timeless970614-lgtm/Customized-IPCM
cd Customized-IPCM

# 创建构建目录
mkdir build && cd build

# 配置
cmake ..

# 编译（可加 --parallel 加速）
cmake --build . --parallel

# Windows Release 构建
cmake --build . --config Release
```

编译产物位于 `build/bin/` 目录。

### Windows 额外步骤

Windows 需要安装内核驱动以访问 MSR。详见 [doc/WINDOWS_HOWTO.md](doc/WINDOWS_HOWTO.md)。

---

## 运行要求

### Linux

大多数工具需要 root 权限，或配置 perf_event：

```bash
# 允许非 root 用户访问性能计数器
echo -1 | sudo tee /proc/sys/kernel/perf_event_paranoid

# 非 root 运行时设置环境变量
export PCM_NO_MSR=1
export PCM_KEEP_NMI_WATCHDOG=1
```

### Windows

需要安装 MSR 驱动（见编译步骤中的文档链接）。

---

## 项目结构

```
Customized-IPCM/
├── src/
│   ├── pcm-igpu.cpp      # [新增] iGPU 频率控制工具
│   ├── pcm.cpp           # CPU 监控主程序
│   ├── pcm-memory.cpp    # 内存带宽监控
│   ├── cpucounters.cpp   # PCM 核心库
│   └── ...
├── doc/                  # 文档
├── scripts/              # 脚本和 Grafana dashboard
├── CMakeLists.txt        # 构建配置
└── README.md             # 本文件
```

---

## 致谢

本项目基于 [Intel PCM](https://github.com/intel/pcm) 开发，感谢 Intel Corporation 的开源贡献。

新增功能由 Zhoou 开发维护。

---

## 许可证

BSD-3-Clause（与上游 Intel PCM 保持一致）。

---

## 相关链接

- [Intel PCM 原版仓库](https://github.com/intel/pcm)
- [PCM 文档](https://www.intel.com/content/www/us/en/developer/articles/technical/intel-pcm-tools-collecting-performance-data.html)
- [问题反馈](https://github.com/timeless970614-lgtm/Customized-IPCM/issues)