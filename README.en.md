# Lenovo Legion Dual-AMD Platform CPU Abnormal Overheating Solution (with Configuration)

[中文](README.md) | **English**

Test machine: Lenovo Legion R9000K 2022 (R9 6900HX + RX 6850M XT)

> Personal test notes, not affiliated with Lenovo. Applies to the Lenovo Legion R9000K 2022 (82UH / Legion 7 16ARHA7, R9 6900HX + RX 6850M XT) and similar dual-AMD Legion platforms. Anything marked as a "guess" has not been confirmed at the firmware level; treat it as a hypothesis.

## TL;DR

- **Lenovo Legion Toolkit (LLT) has incomplete support for this dual-AMD platform**: in Beast mode it sets the CPU LongTerm / ShortTerm power limits to **170W / 170W** (the CPU's rated TDP is only 45W); it has no control over the GPU at all; and it even misdetects this machine as a non-AMD device. It appears to conflict with SmartShift / EC power allocation, causing abnormal CPU power draw and temperatures.
- **For dual-AMD Legion machines, the official Legion Zone is the better choice**: its scheduling is just as aggressive, but stutter is noticeably less.
- **For games like CS2 where GPU scheduling is broken**: the 6850M XT tops out at about 60W in CS2. Raising PSPL (Platform Sustained Power Limit) in Legion Zone's custom mode does not help — the GPU still only gets ~60W, and all the extra platform power is dumped on the CPU, overheating it. Watch the actual power draw with Core Temp + GPU-Z and tune PSPL to your machine's cooling: raise it as high as possible without hitting the thermal wall, drop it by 5W whenever you hit the wall, and keep the CPU around **10°C below the thermal limit** (e.g. 100°C wall → ~90°C).

## Test machine

| Item | Value |
|---|---|
| Model | Lenovo Legion R9000K 2022 (82UH, Legion 7 16ARHA7) |
| CPU | AMD Ryzen 9 6900HX (45W rated TDP) |
| GPU | AMD Radeon RX 6850M XT (discrete-GPU direct mode) |
| RAM | 32 GB DDR5-4800 |
| Display | 2560×1600 @ 165 Hz (BOE internal panel) |
| BIOS | K9CN42WW |
| GPU driver | Adrenalin 26.12.1 (32.0.21045.35002) |
| LLT | 2.38.0.0 |
| OS | Windows 11 26200.9974 |

## 1. LLT problems on this dual-AMD platform (measured)

### 1.1 Beast mode sets absurdly high CPU power limits

CPU power limits applied via WMI after switching modes in LLT 2.38.0.0 (watts):

| Mode | LongTerm | ShortTerm | Peak | APU sPPT | TempCtrl |
|---|---|---|---|---|---|
| Quiet | 52 | 100 | 120 | 25 | 100 |
| Balanced | 112 | 156 | 187 | 50 | 100 |
| Beast | **170** | **170** | **204** | 90 | 100 |

LLT's slider ranges are LongTerm 45–175 / ShortTerm 45–175 / Peak 45–209 / sPPT 20–95 / TempCtrl 85–100, so Beast mode basically writes the upper bounds. For a 6900HX with a 45W rated TDP, 170 / 170 / 204 is effectively no limit at all.

In FH6 on Beast mode with no custom limits: the CPU drew a median of only 35.7W while already sitting at the 100°C thermal wall (p50 99.96°C) — on this machine Beast mode is limited by temperature, not by power limits.

### 1.2 LLT has no control over the GPU at all

- All `LENOVO_GPU_METHOD` methods (PPAB / cTGP / default / temperature limit / boost clock, etc.) return "invalid object", and `IsSupportGpuOC = 0`
- ADLX Power / Fan / SmartShift interfaces are unsupported as well
- Net effect: LLT writes no GPU settings on this machine; GPU-side scheduling is entirely up to the EC / SmartShift

### 1.3 Once a CPU power limit is set, the GPU drops to its lowest voltage state (EC / SmartShift coupling)

Same-day FH6 measurements (from AMD's built-in performance logs; p50 = median):

| Condition | GPU p50 | GPU voltage p50 | FPS |
|---|---|---|---|
| Beast, no CPU limits | 2243 MHz / 124W | 950 mV (p95 1037) | avg 101.6 / p1 45.8 |
| Beast + custom CPU limits 65/85/85/85/95 via WMI | 1329 MHz / 63W | 743 mV | avg 53.1 / p1 30.0 |
| Beast + 65/85/85 via SMU (LLT AMD overclocking window) | 1157 MHz / 65W | 743 mV | — |

- Through either path (Lenovo WMI or AMD SMU), as soon as a CPU power limit is applied, the GPU runs at 2541MHz / 1037mV for the first few seconds and then falls to the **lowest 743mV voltage state** (~1.1–1.35GHz / 63–67W / 65°C, 97–98% GPU utilization).
- LLT's custom mode ends up in the same 743mV state (CS2 on the custom "cs" preset: GPU 54W / 1144MHz / 743mV).
- **Guess**: this is a side effect of EC / SmartShift power allocation being triggered or conflicting — once the CPU is limited, the GPU gets locked into its lowest voltage state. The exact mechanism is unconfirmed.

### 1.4 LLT misdetects the 16ARHA7 as a non-AMD device

`Compatibility.GetIsAmdDevice()` (`LenovoLegionToolkit.Lib/Utils/Compatibility.cs`) uses the regex `([AI][A-Z]{2}(?:\d+|\b)|\bR\d{4})`, which matches "ION" inside "LEGION" in `LEGION 7 16ARHA7`. The machine is therefore treated as non-AMD, and the AMD overclocking window (Device Information window → click the BIOS row 5 times) refuses to open unless you launch LLT with `--debug`.

### 1.5 Subjective experience

- On LLT Beast mode the CPU sits at the 100°C thermal wall for long stretches, and games feel stuttery.
- The official Legion Zone's scheduling is also very aggressive, but stutter is noticeably reduced (subjective).
- **Guess**: LLT was never adapted to the dual-AMD Legion platform, and its writes do not match what the EC / SmartShift expects — hence the problems.

## 2. Recommendation: use Legion Zone on dual-AMD Legion

- Dual-AMD Legion owners (at least on the R9000K 2022) should use the official **Legion Zone** instead of LLT.
- Do not run both at the same time, so they cannot overwrite each other's mode / power-limit settings.

## 3. Tuning games with broken GPU scheduling (e.g. CS2)

### What happens

- In CS2 the 6850M XT tops out at about 60W. Raising PSPL (Platform Sustained Power Limit) in Legion Zone's custom mode does not give the GPU more power — it still only gets ~60W, and all the extra platform power is pushed onto the CPU → CPU overheating → thermal throttling → stutter.
- Games with normal GPU scheduling (e.g. FH6) do not have this problem: the GPU pulls ~130W (measured 124W @ 2243MHz), so most of the power budget goes to the GPU, and a high PSPL does not push the CPU into the thermal wall.

### Steps (CS2 + 6850M XT as an example)

1. Legion Zone → **Custom mode** → find **Platform Sustained Power Limit (PSPL)**.
2. Open **Core Temp** (CPU temperature / power) and **GPU-Z** (GPU power) to watch live values.
3. Given that the GPU can only run at ~60W: raise the total power (PSPL) as high as possible **without hitting the thermal wall**.
4. As soon as you hit the thermal wall, lower PSPL by **5W**.
5. Target: keep the CPU temperature around **10°C below the thermal limit** (e.g. 100°C wall → CPU ~90°C).
6. Fine-tune for your own machine's cooling capability, then keep the value as a per-game profile.

## Appendix: raw measurements (2026-12-25)

How it was measured: AMD's built-in performance logs (`%LOCALAPPDATA%\AMD\CN`, `Hardware.*.CSV` sampled at 1s, `FPS.Latency.*.CSV` sampled at 4/s); WMI limits read back with a probe script.

| Time | Game | Condition | GPU p50 | CPU p50 | FPS |
|---|---|---|---|---|---|
| 19:06–19:08 | CS2 | Beast + WMI limits 65/85/85/85/95 | 55W / 1144MHz / 743mV | 20.5W / 3.23GHz / 80°C | avg 227.3 / p1 163.8 |
| 19:09–19:12 | CS2 | Custom "cs" (65/85/85/85/95) | 54W / 1144MHz / 743mV | 21.6W / 3.34GHz / 74°C | avg 232.6 / p1 182.2 |
| 19:24–19:27 | FH6 | Beast + WMI limits 65/85/85/85/95 | 63W / 1329MHz / 743mV | 11.8W / 2.53GHz / 71°C | avg 53.1 / p1 30.0 |
| 19:28–19:30 | FH6 | Beast + WMI limits 65/85/85/85/95 | 64W / 1095MHz / 743mV | 9.5W / 2.26GHz / 70°C | avg 63.4 / p1 22.2 |
| 20:01–20:03 | FH6 | Beast + SMU limits 65/85/85 | 65W / 1157MHz / 743mV | 11.1W / 2.44GHz / 72°C | — |
| 20:18–20:20 | FH6 | Beast + SMU limits 65/85/85 | 64W / 1224MHz / 743mV | 11.8W / 2.51GHz / 72°C | — |
| 20:33–20:34 | FH6 | Beast (no limits, after reboot) | 124W / 2243MHz / 950mV | 35.7W / 3.68GHz / 99.96°C | avg 101.6 / p1 45.8 |

> Measured on a single machine; for reference only. Results may differ on other units, BIOS versions or drivers.

## Disclaimer

- This is not an official Lenovo document; not affiliated with Lenovo or AMD.
- Content is based on personal testing and subjective experience and may not apply to other models or versions.
- Changing power limits carries risk — use your own judgement, at your own risk.
