# Kpower Custom ESP32-S3 PCB (`hardware/pcb`)

> **修改说明与来源署名 / Modification Notice & Attribution**
>
> 本目录由 **Kpower (`Kpower-servo`)** 基于 **[Dorian Todd (`dorianborian`)](https://github.com/dorianborian)**（[doriantodd.com](https://www.doriantodd.com/)）的开源项目 **[dorianborian/sesame-robot](https://github.com/dorianborian/sesame-robot)**（提交 `62b4d81`，[Apache License 2.0](../../LICENSE)）进行修改。
>
> 按照 Apache 2.0 协议要求声明：**本仓库仅替换了此目录下的 PCB 设计文件**（并新增了 `hardware/Servo/` 舵机规格书）。原作者的 Distro Board V1 / V2 / V3 原版 PCB 设计请访问：
> **[https://github.com/dorianborian/sesame-robot/tree/main/hardware/pcb](https://github.com/dorianborian/sesame-robot/tree/main/hardware/pcb)**

## 文件清单 / Files

| 文件名 | 说明 |
| --- | --- |
| `SCH_sesame-robot_2026-12-29.json` | 立创EDA标准版（EasyEDA Standard）原理图源文件 |
| `PCB_PCB_sesame-robot_2026-12-29.json` | 立创EDA标准版（EasyEDA Standard）PCB 源文件 |
| `Schematic_sesame-robot_2026-12-29.pdf` | 导出的原理图 PDF（Rev 1.0，Drawn By: Kpower） |

## 硬件关键规格 / Hardware Specifications

以下信息取自 `Schematic_sesame-robot_2026-12-29.pdf`：

- **主控（MCU）**：`ESPS3-32-N16R8`（ESP32-S3，16MB Flash / 8MB PSRAM）
- **5V 降压（Buck）**：`MP2236GJ-Z`（供电输入 `V_IN` 经由 XH2.54-2P 插座 `P3`）
- **3.3V 稳压（LDO）**：`LM1117-3.3V`
- **USB 接口**：Type-C（`JATG`，USB `DP`/`DN` 经 `22Ω` 串联电阻接至 `IO19` / `IO20`）
- **8 路舵机接口**：`J1`（GND）、`J2`（+5V）、`J3`（8 路 PWM 信号：`IO4`、`IO5`、`IO6`、`IO7`、`IO10`、`IO11`、`IO12`、`IO13`）
- **OLED 显示屏接口**：0.96" OLED I2C 排针 `U3`（`1=GND`、`2=VCC (3.3V)`、`3=SCL (IO8)`、`4=SDA (IO9)`）
- **按键与指示灯**：`EN1` 复位键、`BOOT1`（`IO0`）烧录键、电源/状态 LED（`LED1`、`LED2`）

## 打开方式 / How to Open

使用 **立创EDA标准版（EasyEDA Standard）** 导入 `.json` 源文件：

1. 打开立创EDA标准版编辑器。
2. 点击菜单栏 **文件 → 打开 → 立创EDA...**。
3. 分别选择 `SCH_sesame-robot_2026-12-29.json`（原理图）或 `PCB_PCB_sesame-robot_2026-12-29.json`（PCB）。
