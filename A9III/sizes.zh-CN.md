# A9 III 器件尺寸与连接

[English](sizes.md) | 中文 · 返回 [README](README.zh-CN.md)

下表列出仿真像素与比较器中的 17 个晶体管，W、L 单位为 µm。器件尺寸是复现时的取值。衬底端：NMOS 接 GND，厚氧 PMOS 接 2.9 V，核心 PMOS 接 1.1 V。

| 器件 | 类型 | 模型 | W (µm) | L (µm) | 漏 | 栅 | 源 |
|---|---|---|---:|---:|---|---|---|
| MTG | NMOS | `nch_33` | 0.4 | 0.4 | FD | TG | PD |
| MFDG | NMOS | `nch_33` | 0.4 | 0.4 | DC | FDG | FD |
| MRST | NMOS | `nch_33` | 0.4 | 0.4 | DC | RST | VCR |
| MA | NMOS | `nch_33` | 0.4 | 0.4 | VCR | FD | COM |
| MR | NMOS | `nch_33` | 0.4 | 0.4 | VCL | REF | COM |
| MB | NMOS | `nch_33` | 0.5 | 2 | COM | VB | GND |
| MPL | PMOS | `pch_25od33` | 1 | 1 | VCL | VCL | VDDH |
| MPR | PMOS | `pch_25od33` | 1 | 1 | VCR | VCL | VDDH |
| MP2 | PMOS | `pch_25od33` | 1 | 1 | XD | VCR | VDDH |
| MN2 | NMOS | `nch_25od33` | 1 | 0.6 | XD | VDDL | VPFB |
| MINI | NMOS | `nch` | 0.24 | 0.1 | VPFB | INI | GND |
| MPI2 | PMOS | `pch` | 0.24 | 0.1 | NPF | INI2 | VDDL |
| MPF | PMOS | `pch` | 0.24 | 0.1 | VPFB | VCO | NPF |
| MPA | PMOS | `pch` | 0.15 | 0.3 | NOR1 | FORCE | VDDL |
| MPB | PMOS | `pch` | 0.15 | 0.3 | VCO | VPFB | NOR1 |
| MNA | NMOS | `nch` | 0.6 | 0.04 | VCO | VPFB | GND |
| MNB | NMOS | `nch` | 0.6 | 0.04 | VCO | FORCE | GND |

## 电容

| 元件 | 端点 | 电容 (fF) | 作用 |
|---|---|---:|---|
| CFD | FD–GND | 1.837 | FD 附加电容，按转换增益校准 |
| CDC | DC–GND | 2.716 | DC 节点附加电容，按转换增益校准 |
| CCL | VCL–GND | 5.7 | Cu–Cu 寄生电容估计值 |
| CCR | VCR–GND | 5.7 | Cu–Cu 寄生电容估计值 |
| C2ND | VPFB–GND | 11.4 | 论文给出的 VPFB 附加电容（芯片中是低阈值 NMOS 电容，这里按线性电容处理） |
| CVCO | VCO–GND | 1 | 假设的 NOR 输出负载 |

## 等效输出电阻

| 元件 | 端点 | 取值 | 作用 |
|---|---|---:|---|
| RO | VCL–VCR | 40 MΩ | 无噪声电阻，把判决时刻第一级增益（dVCR/dREF）从约 17 降到约 4.5。取值按实测读噪拟合，见[补全量](README.zh-CN.md#补全量)。 |

## 偏置与工作条件

- VDDH 为 2.9 V，VDDL 为 1.1 V，PD 节点固定在 1.0 V。
- VB 约 0.484 V，对应 25 nA 的标称尾电流。噪声仿真温度为 60 °C。
- 调零期间 REF 为 1.9 V；转换开始时 REF 比复位后的 FD 电平高 0.15 V，且不超过复位斜坡的 85%。
- MTG 漏极与 MFDG 源极共用一块 FD 扩散区，MFDG 漏极与 MRST 漏极共用一块 DC 扩散区：这些端子各取器件模型默认结面积和周长的一半。
- RST 和 FDG 的高电平为 3.3 V。TG 保持 0 V，电荷由一个指数形电流脉冲注入 FD。
- INI 和 INI2 工作在 1.1 V 逻辑域。FORCE 保持低电平，信号斜坡结束仍未翻转时由模型按饱和处理。
- C1st 和 VPFB 上额外的分立寄生电容取 0，器件电容由 MOS 模型提供。

## 锁存与中继器（一位）

本节是像素锁存和中继器一位切片的晶体管级模型，见 [锁存与中继器](README.zh-CN.md#锁存与中继器)。全部用 TSMC 40 nm LP 核心管（`nch`、`pch`），VDDL = 1.1 V；未注明时 L = 0.04 µm。尺寸是复现时的取值。

| 模块 | 器件 | W（µm） |
|---|---|---|
| 锁存位（图 8） | 传输门 T：NMOS、PMOS，L = 1.0 µm | 0.15 / 0.15 |
| | 反相器和钟控反相器（L 控制） | 0.15 / 0.15 |
| 锁存控制（图 9），每像素每通道 | 反相器 | 0.2 / 0.4 |
| | NOR 门（串联 PMOS 为 0.8） | 0.2 / 0.8 |
| 中继器一位（图 10） | TSPC 触发器加输入反相器（11 管） | 0.3 / 0.6 |
| | 写、读缓冲：反相器 + 三态反相器 | 0.6 / 1.2 |

W 按 NMOS / PMOS 给出。

| 元件 | 数值 | 依据 |
|---|---:|---|
| LBL 电容 | 65.8 fF | 144 个 ADC × 1.485 µm = 214 µm 走线，按 0.2 fF/µm；另加 287 个关断传输门，每个 0.08 fF |
| 每级 MBL 电容 | 42.8 fF | 一个簇高度的走线，214 µm，按 0.2 fF/µm |
