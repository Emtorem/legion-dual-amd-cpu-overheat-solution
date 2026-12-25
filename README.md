# 联想拯救者双 A 平台 CPU 异常发热问题解决方案（含配置）

**中文** | [English](README.en.md)

测试机型：Lenovo Legion R9000K 2022（R9 6900HX + RX 6850M XT）

> 个人实测笔记，非联想官方。适用于 Lenovo Legion R9000K 2022（82UH / Legion 7 16ARHA7，R9 6900HX + RX 6850M XT）这类双 AMD 平台。标注「猜想」的内容未经固件层证实，仅供参考。

## TL;DR

- **LLT（Lenovo Legion Toolkit）对双 A 平台适配不完整**：野兽模式把 CPU 的 LongTerm / ShortTerm 功耗限值写到 **170W / 170W**（这颗 CPU 标称 TDP 只有 45W）；对 GPU 完全没有控制；还会把这台机器误判成非 AMD 设备。疑似与 SmartShift / EC 的功耗分配冲突，导致 CPU 功耗、温度异常。
- **双 A Legion 用户更推荐官方 Legion Zone**：调度同样激进，但体感卡顿明显更少。
- **CS2 这类 GPU 调度有问题的游戏**：6850M XT 在 CS2 里最高只能跑 ~60W 左右。在 Legion Zone 自定义模式里把 PSPL（Platform Sustained Power Limit）拉太高没有用——GPU 依旧只拿 ~60W，多出来的整机功耗全强加给 CPU，导致 CPU 发热严重。用 Core Temp + GPU-Z 观察实际功耗，按自己机器的散热能力调 PSPL：不撞温度墙的前提下尽量调高，撞墙就降 5W，目标是让 CPU 温度保持在 **温度墙 −10°C** 左右（如 100°C 墙 → 90°C）。

## 测试平台

| 项目 | 值 |
|---|---|
| 机型 | Lenovo Legion R9000K 2022（82UH，Legion 7 16ARHA7）|
| CPU | AMD Ryzen 9 6900HX（45W 标称 TDP）|
| GPU | AMD Radeon RX 6850M XT（独显直连）|
| 内存 | 32 GB DDR5-4800 |
| 屏幕 | 2560×1600 @ 165 Hz（BOE 内屏）|
| BIOS | K9CN42WW |
| 显卡驱动 | Adrenalin 26.12.1（32.0.21045.35002）|
| LLT | 2.38.0.0 |
| 系统 | Windows 11 26200.9974 |

## 一、LLT 在双 A 平台上的问题（实测）

### 1.1 野兽模式的 CPU 功耗限值异常高

LLT 2.38.0.0 切到各模式后，通过 WMI 生效的 CPU 功耗限值（单位 W）：

| 模式 | LongTerm | ShortTerm | Peak | APU sPPT | TempCtrl |
|---|---|---|---|---|---|
| 安静 | 52 | 100 | 120 | 25 | 100 |
| 均衡 | 112 | 156 | 187 | 50 | 100 |
| 野兽 | **170** | **170** | **204** | 90 | 100 |

LLT 滑杆的量程是 LongTerm 45–175 / ShortTerm 45–175 / Peak 45–209 / sPPT 20–95 / TempCtrl 85–100，野兽档基本是贴着上限写。对一颗 45W 标称 TDP 的 6900HX 来说，170 / 170 / 204 等于没设限。

实测 FH6 野兽模式、不设任何自定义限值时：CPU p50 只有 35.7W，温度就已经顶在 100°C 温度墙（p50 99.96°C）——也就是说这台机器野兽档烧到撞墙的是温度，功耗限值形同虚设。

### 1.2 LLT 对 GPU 完全没有控制

- `LENOVO_GPU_METHOD` 的 PPAB / cTGP / 默认 / 温度墙 / Boost 时钟 等方法全部返回「无效的对象」，`IsSupportGpuOC = 0`
- ADLX 的 Power / Fan / SmartShift 相关接口同样不支持
- 结果：LLT 在这台机器上不写任何 GPU 设置，GPU 侧调度完全由 EC / SmartShift 决定

### 1.3 一旦设置 CPU 功耗限值，GPU 就被压到最低电压档（EC / SmartShift 联动）

同一天 FH6 实测（AMD 驱动自带性能日志，p50 为采样中位数）：

| 条件 | GPU p50 | GPU 电压 p50 | FPS |
|---|---|---|---|
| 野兽，不设 CPU 限值 | 2243 MHz / 124W | 950 mV（p95 1037）| avg 101.6 / p1 45.8 |
| 野兽 + WMI 写自定义 CPU 限值 65/85/85/85/95 | 1329 MHz / 63W | 743 mV | avg 53.1 / p1 30.0 |
| 野兽 + SMU（LLT AMD 超频窗口）65/85/85 | 1157 MHz / 65W | 743 mV | — |

- 两种途径（Lenovo WMI 和 AMD SMU）只要一设 CPU 限值，开局十几秒 GPU 还能 2541MHz / 1037mV，随后就掉到 **743mV 最低电压档**（~1.1–1.35GHz / 63–67W / 65°C，GPU 占用 97–98%）。
- LLT 自定义模式同样是 743mV 档（实测 CS2 自定义 cs 预设 GPU 54W / 1144MHz / 743mV）。
- **猜想**：这是 EC 与 SmartShift 功耗分配被触发 / 冲突的结果——CPU 侧一受限，GPU 就被锁进最低电压档。具体机制未证实。

### 1.4 LLT 把 16ARHA7 误判成非 AMD 设备

`Compatibility.GetIsAmdDevice()`（`LenovoLegionToolkit.Lib/Utils/Compatibility.cs`）的正则 `([AI][A-Z]{2}(?:\d+|\b)|\bR\d{4})` 在 `LEGION 7 16ARHA7` 上会匹配到 "LEGION" 里的 "ION"，于是这台 AMD 机器被判成非 AMD：AMD 超频窗口（设备信息窗口 → 对 BIOS 一栏连点 5 下）默认打不开，需要 `--debug` 才能绕过。

### 1.5 体感

- LLT 野兽模式下 CPU 长时间顶 100°C 温度墙，游戏里卡顿感重。
- 官方 Legion Zone 调度也很猛，但卡顿感明显减少（主观体感）。
- **猜想**：LLT 没有给 Legion 系列的双 A 平台做适配，写入方式与 EC / SmartShift 的约定不一致，所以出问题。

## 二、建议：双 A Legion 用 Legion Zone

- 双 A Legion（至少 R9000K 2022）建议直接用官方 **Legion Zone**，不要用 LLT。
- 两者不要同时运行，避免互相写模式 / 限值。

## 三、CS2 这类 GPU 调度有问题的游戏怎么调

### 现象

- CS2 里 6850M XT 最高只能跑 ~60W 左右。在 Legion Zone 自定义模式里把 PSPL（Platform Sustained Power Limit）往上拉，GPU 依旧只拿 ~60W，多出来的整机功耗全强加给 CPU → CPU 发热严重 → 撞温度墙降频 → 卡顿。
- 显卡调度正常的游戏（例如 FH6）没有这个问题：GPU 能跑 ~130W（实测 124W @ 2243MHz），功耗大头给了 GPU，PSPL 拉多高 CPU 也不会异常发热撞墙。

### 步骤（以 CS2 + 6850M XT 为例）

1. Legion Zone → **自定义模式** → 找到 **Platform Sustained Power Limit（PSPL）**。
2. 打开 **Core Temp**（看 CPU 温度 / 功耗）和 **GPU-Z**（看 GPU 功耗），实时观察。
3. 以「显卡只能跑 ~60W」为前提：在**不撞温度墙**的前提下，尽可能把整机功耗（PSPL）调高。
4. 一旦撞到温度墙，就把 PSPL **降 5W**。
5. 目标：让 CPU 温度稳定在 **温度墙 −10°C** 左右（例如温度墙 100°C → CPU 发热维持在 ~90°C）。
6. 结合自己这台机器的实际散热能力微调；调到满意后作为这个游戏的专用设置。

## 附录：实测数据（2026-12-25）

测量方式：AMD 驱动自带性能日志（`%LOCALAPPDATA%\AMD\CN`，`Hardware.*.CSV` 1s 采样、`FPS.Latency.*.CSV` 4/s 采样）；WMI 限值用探针脚本读取。

| 时间 | 游戏 | 条件 | GPU p50 | CPU p50 | FPS |
|---|---|---|---|---|---|
| 19:06–19:08 | CS2 | 野兽 + WMI 限值 65/85/85/85/95 | 55W / 1144MHz / 743mV | 20.5W / 3.23GHz / 80°C | avg 227.3 / p1 163.8 |
| 19:09–19:12 | CS2 | 自定义 cs（65/85/85/85/95）| 54W / 1144MHz / 743mV | 21.6W / 3.34GHz / 74°C | avg 232.6 / p1 182.2 |
| 19:24–19:27 | FH6 | 野兽 + WMI 限值 65/85/85/85/95 | 63W / 1329MHz / 743mV | 11.8W / 2.53GHz / 71°C | avg 53.1 / p1 30.0 |
| 19:28–19:30 | FH6 | 野兽 + WMI 限值 65/85/85/85/95 | 64W / 1095MHz / 743mV | 9.5W / 2.26GHz / 70°C | avg 63.4 / p1 22.2 |
| 20:01–20:03 | FH6 | 野兽 + SMU 限值 65/85/85 | 65W / 1157MHz / 743mV | 11.1W / 2.44GHz / 72°C | — |
| 20:18–20:20 | FH6 | 野兽 + SMU 限值 65/85/85 | 64W / 1224MHz / 743mV | 11.8W / 2.51GHz / 72°C | — |
| 20:33–20:34 | FH6 | 野兽（不限值，重启后）| 124W / 2243MHz / 950mV | 35.7W / 3.68GHz / 99.96°C | avg 101.6 / p1 45.8 |

> 数据为单台机器实测，仅作参考；不同机器、BIOS、驱动下结果可能不同。

## 免责声明

- 这不是联想官方文档；与 Lenovo / AMD 无关。
- 内容为个人实测与主观体感，可能不适用于其他机型或版本。
- 修改功耗限值有风险，请自行判断、后果自负。
