# DC-DC 双路稳压电源模块 · V1.0

**Dual-Output DC-DC Buck Converter** · 嘉立创 EDA 专业版

[下载原始工程 / Download project](https://raw.githubusercontent.com/JCC460/Buck-Converter/main/hardware/DC-DC%E5%8F%8C%E8%B7%AF%E7%A8%B3%E5%8E%8B%E7%94%B5%E6%BA%90%E6%A8%A1%E5%9D%97_V1.0.eprj2) · [查看工程目录 / Design files](hardware/)

## 查看设计

用嘉立创 EDA 专业版打开下载的 `.eprj2` 文件。在 **Board1** 下，先打开 **Schematic1 → P1** 查看电路连接，再打开 **PCB1** 对照器件位置与走线。

| 设计视图 | 阅读重点 |
| --- | --- |
| P1 · 原理图 | 从输入端分别追踪两路输出，核对稳压器件、储能元件与反馈网络。 |
| PCB1 · 电路板 | 对照原理图检查输入电容与开关器件之间的电流路径、输出回路以及反馈线与开关节点的间距。 |

## Buck 降压原理

以连续导通模式为例，开关导通时电感电流上升，关断时电感通过续流路径继续向负载供电。输出电容减小电压波动，反馈控制调节占空比。理想情况下，输出电压约等于输入电压乘以占空比。

本版本提供可编辑的设计工程。仓库未附实测电压、负载能力、效率或纹波数据。

## English

Open the original project in **EasyEDA Pro**. Under **Board1**, use **Schematic1 → P1** to trace the two output paths and **PCB1** to inspect placement and routing. The repository contains the editable design. Bench measurements are not included.
