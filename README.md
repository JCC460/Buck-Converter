# 双路 Buck 降压电源 · 5 V / 3.3 V

**Dual-Output DC–DC Converter**　·　V1.0　·　LMR51420XDDCR × 2　·　嘉立创 EDA 专业版

同一组直流输入分别接入两颗降压芯片。两路共用一个使能开关，各自通过反馈电阻设定输出电压，并配有独立排针和指示灯。

<p align="center"><a href="images/3D-45.png"><img src="images/3D-45.png" width="540" alt="双路电源模块斜视渲染，左侧为输入端子，中部为两路降压电路，右侧为输出排针"></a></p>

[原理图 PDF](docs/Schematic.pdf) · [PCB 与装配图 PDF](docs/PCB-Layout.pdf) · [物料清单 BOM](images/bom.png) · [高清斜视图](images/3D-45.png)

> 板上标注的输入范围为 DC 6–24 V，5 V 和 3.3 V 为设计目标。以下展示为设计图与三维渲染，尚未提供带载、纹波、效率或温升实测数据。

## 01　电路原理图

P1 接入电源。SW1 切换两颗芯片的 EN 信号，两路同时启停。每路的 SW 引脚接功率电感，电感后端接两颗并联的 22 µF 输出电容。反馈分压点接回对应芯片的 FB 引脚。

[![两路 Buck 电路、输入端和共用使能开关](images/schematic.png)](docs/Schematic.pdf)

| 设计输出 | 芯片与电感 | 反馈上臂 / 下臂 | 输出滤波 | 接口与指示 |
| --- | --- | --- | --- | --- |
| 5 V | U1 · L3 | R1 100 kΩ / R4 13.7 kΩ | C7、C8 | U3 · LED1 |
| 3.3 V | U2 · L1 | R2 100 kΩ / R3 22.1 kΩ | C1、C2 | U4 · LED2 |

两路采用相同的芯片和上臂阻值。对照 R4 和 R3，可以看到两路设定输出电压时的区别。

## 02　PCB 布局与布线

从顶层看，电源端子和开关位于左侧，两组降压电路上下排列，输出排针沿右侧布置。底层图保留与顶层相同的观察方向，方便对照过孔位置，因此背面丝印呈镜像。

| 顶层 · 红色铜层 | 底层 · 蓝色铜层 |
| :---: | :---: |
| [![顶层铜箔、焊盘与丝印](images/pcb-top.png)](images/pcb-top.png) | [![底层铺铜及走线](images/pcb-bottom.png)](images/pcb-bottom.png) |

[查看完整 8 页 PCB 图纸](docs/PCB-Layout.pdf)　·　第 1–2 页为底层、顶层，第 3–4 页为位号图，第 5 页为物料清单，第 6–7 页为装配图，第 8 页为钻孔图。

## 03　3D 装配预览

| 元件面 | 背面 |
| :---: | :---: |
| [![正视输入端子、电感、指示灯及排针](images/3D-Front.png)](images/3D-Front.png) | [![背面焊盘、安装孔和版本丝印](images/3D-Back.png)](images/3D-Back.png) |

点击图片可查看高清原图。SW1 在正面渲染中仅显示焊盘，开关型号及安装位置请对照 [BOM](images/bom.png) 和装配图。
