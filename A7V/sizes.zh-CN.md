# Sony A7 V（IMX910）读出链：器件参数

[English](sizes.md) | 中文

本文列出基线 13 仿真网表中全部器件的尺寸与连接。表格由 DG HCG ISO 400 工作点导出的网表生成，随工作点变化的值另行注明。器件名与 [canvas/](canvas/) 中的原理图一致。重复结构（DAC 分段、栅驱动、电源 LDO）每种只列一次。

器件模型：`nch_33` 为 65 nm 3.3 V I/O 晶体管，用于像素层；`nch_25od33`、`pch_25od33` 为 40 nm LP 2.5 V 晶体管，工作于 3.3 V；`nch_18`、`pch_18` 为 40 nm LP 1.8 V 晶体管。W、L 为单指尺寸，m 为倍数。

网表共 482 个器件实例，按倍数展开为 86315 个晶体管。

<img src="figures/schematic.svg" alt="顶层原理图" width="100%">

## 1. 像素与列线

两个光电二极管共享浮置扩散节点 FD。MFDG 将 FD 接到 DC 节点，以选择低转换增益；MRST 经 DC 节点对 FD 复位。MSF、MSF2 为并联的源跟随器，经 MSEL 驱动列线；MSEL2（栅接低）代表接到第二根列线的行选管。MBA 为列线偏置电流源，由 VBN 偏置。MTG2 与 MTG 尺寸相同。

| 器件 | 类型 | 模型 | W (µm) | L (µm) | m | 漏极 | 栅极 | 源极 |
|---|---|---|---|---|---|---|---|---|
| MTG | NMOS | `nch_33` | 0.4 | 0.4 | 1 | FD | TRG | PD |
| MFDG | NMOS | `nch_33` | 0.42 | 0.5 | 1 | DC | FDG | FD |
| MRST | NMOS | `nch_33` | 0.42 | 0.5 | 1 | VRST | RST | DC |
| MSF | NMOS | `nch_33` | 0.93 | 0.55 | 1 | VPIX | FD | S5 |
| MSF2 | NMOS | `nch_33` | 0.93 | 0.55 | 1 | VPIX | FD | S5 |
| MSEL | NMOS | `nch_33` | 0.93 | 0.5 | 1 | S5 | SEL | A0 |
| MSEL2 | NMOS | `nch_33` | 0.93 | 0.5 | 1 | S5 | VSS | VCOLB |
| MBA | NMOS | `nch_33` | 1 | 4 | 1 | AB | VBN | VSS |

所建模的列线长 23.83 mm，以 12 段 RC 表示，比较器接于中点 AB。CA、CAS 含其余 1168 个行选管的漏结电容。

| 名称 | 连接节点 | 阻值 |
|---|---|---|
| RA0 | A0 – A1 | 637 Ω |
| RA1 | A1 – A2 | 637 Ω |
| RA2 | A2 – A3 | 637 Ω |
| RA3 | A3 – A4 | 637 Ω |
| RA4 | A4 – A5 | 637 Ω |
| RA5 | A5 – AB | 637 Ω |
| RA6 | AB – AS1 | 637 Ω |
| RA7 | AS1 – AS2 | 637 Ω |
| RA8 | AS2 – AS3 | 637 Ω |
| RA9 | AS3 – AS4 | 637 Ω |
| RA10 | AS4 – AS5 | 637 Ω |
| RA11 | AS5 – AS6 | 637 Ω |

| 名称 | 连接节点 | 容值 |
|---|---|---|
| CFDP | FD – VSS | 1 aF |
| CDC | DC – VSS | 9.96 fF |
| CA0 | A0 – VSS | 185 fF |
| CA1 | A1 – VSS | 370 fF |
| CA2 | A2 – VSS | 370 fF |
| CA3 | A3 – VSS | 370 fF |
| CA4 | A4 – VSS | 370 fF |
| CA5 | A5 – VSS | 370 fF |
| CAB | AB – VSS | 380 fF |
| CAS1 | AS1 – VSS | 370 fF |
| CAS2 | AS2 – VSS | 370 fF |
| CAS3 | AS3 – VSS | 370 fF |
| CAS4 | AS4 – VSS | 370 fF |
| CAS5 | AS5 – VSS | 370 fF |
| CAS6 | AS6 – VSS | 185 fF |

## 2. 复位采样保持

两路复位 S&H 的网表相同。H 保持 ES 和 DG 高转换增益支路的复位电平，L 保持 DG 低转换增益支路的复位电平；EFCS 直接转换复位电平。放大器为单端 NMOS 共源级（HAB），其 PMOS 负载 HAM 由 VBSHP 偏置。名称含 `HCP` 的电容为寄生估计。

| 器件 | 类型 | 模型 | W (µm) | L (µm) | m | 漏极 | 栅极 | 源极 |
|---|---|---|---|---|---|---|---|---|
| SINH | NMOS | `nch_25od33` | 1 | 0.6 | 1 | AB | PHB | HA |
| SSPLH | NMOS | `nch_25od33` | 1 | 0.6 | 1 | HO | PSPL | HG |
| SFBH | NMOS | `nch_25od33` | 1 | 0.6 | 1 | HO | PFB | HN |
| SHOLDH | NMOS | `nch_25od33` | 1 | 0.6 | 1 | HA | PHOLD | HO |
| HABH | NMOS | `nch_25od33` | 16 | 2 | 1 | HO | HG | VSS |
| HAMH | PMOS | `pch_25od33` | 4 | 4 | 1 | HO | VBSHP | VDDH |
| SINL | NMOS | `nch_25od33` | 1 | 0.6 | 1 | AB | PHB2 | HA2 |
| SSPLL | NMOS | `nch_25od33` | 1 | 0.6 | 1 | HO2 | PSPL2 | HG2 |
| SFBL | NMOS | `nch_25od33` | 1 | 0.6 | 1 | HO2 | PFB2 | HN2 |
| SHOLDL | NMOS | `nch_25od33` | 1 | 0.6 | 1 | HA2 | PHOLD2 | HO2 |
| HABL | NMOS | `nch_25od33` | 16 | 2 | 1 | HO2 | HG2 | VSS |
| HAML | PMOS | `pch_25od33` | 4 | 4 | 1 | HO2 | VBSHP | VDDH |

| 名称 | 连接节点 | 容值 |
|---|---|---|
| HCSH | HA – HG | 300 fF |
| HCF1H | HG – HM | 50 fF |
| HCF2H | HM – HN | 50 fF |
| HCF3H | HM – VSS | 50 fF |
| HCOH | HO – VSS | 500 fF |
| HCPAH | HA – VSS | 5 fF |
| HCPGH | HG – VSS | 3 fF |
| HCPNH | HN – VSS | 2 fF |
| HCSL | HA2 – HG2 | 300 fF |
| HCF1L | HG2 – HM2 | 50 fF |
| HCF2L | HM2 – HN2 | 50 fF |
| HCF3L | HM2 – VSS | 50 fF |
| HCOL | HO2 – VSS | 500 fF |
| HCPAL | HA2 – VSS | 5 fF |
| HCPGL | HG2 – VSS | 3 fF |
| HCPNL | HN2 – VSS | 2 fF |

## 3. 列输入与斜坡耦合

两个输入电容 C_S、C_L 的连接对象由六个开关选择：列线（SXS、SXL）、H 复位 S&H（SXSH、SXLH）或 L 复位 S&H（SXS2、SXL2）。斜坡经 C_RAMP 耦合。DG HCG 的粗档增益另行并入 C_RAMP2（67 fF，经 SM2）和 C_RAMP4（134 fF，经 SM4），得到 67 / 134 / 268 fF；ISO 400 网表仅使用 67 fF。

| 器件 | 类型 | 模型 | W (µm) | L (µm) | m | 漏极 | 栅极 | 源极 |
|---|---|---|---|---|---|---|---|---|
| SXS | NMOS | `nch_25od33` | 2 | 0.6 | 1 | AB | XSP | XS |
| SXSH | NMOS | `nch_25od33` | 2 | 0.6 | 1 | HO | XSH0 | XS |
| SXS2 | NMOS | `nch_25od33` | 2 | 0.6 | 1 | HO2 | XSH2 | XS |
| SXL | NMOS | `nch_25od33` | 2 | 0.6 | 1 | AB | XLP | XL |
| SXLH | NMOS | `nch_25od33` | 2 | 0.6 | 1 | HO | XLH | XL |
| SXL2 | NMOS | `nch_25od33` | 2 | 0.6 | 1 | HO2 | XLH2 | XL |

| 名称 | 连接节点 | 容值 |
|---|---|---|
| CS | XS – CIN | 100 fF |
| CL | XL – CIN | 100 fF |
| CRAMP | SLOPE – CIN | 67 fF |
| CINP | CIN – VSS | 10 fF |
| CXS | XS – VSS | 5 fF |
| CXL | XL – VSS | 5 fF |

## 4. 比较器

比较器采用 Sony US 8,749,424 B2 的两级结构。第一级由 NMOS 差分对与 PMOS 负载构成，并带有调零开关 MAZ1、MAZ2。第二级由 PMOS 共源管 M5 与 NMOS 电流源 M6 构成，M6 的栅压经 MAZ3 和 C521 自偏置。MCLP 在判决后对 O1 钳位。CO1 限制第一级带宽，与斜坡斜率成反比：ES ISO 1000 为 154 fF，DG HCG 为 231 fF。

| 器件 | 类型 | 模型 | W (µm) | L (µm) | m | 漏极 | 栅极 | 源极 |
|---|---|---|---|---|---|---|---|---|
| MT | NMOS | `nch_18` | 2 | 1 | 1 | TAIL | VBT | VSS |
| M1 | NMOS | `nch_18` | 32 | 1 | 1 | O1A | CIN | TAIL |
| M2 | NMOS | `nch_18` | 32 | 1 | 1 | O1 | CR | TAIL |
| M3 | PMOS | `pch_18` | 1 | 3 | 1 | O1A | O1A | VDDA |
| M4 | PMOS | `pch_18` | 0.9 | 3 | 1 | O1 | O1A | VDDA |
| MLA | PMOS | `pch_18` | 0.5 | 3 | 1 | O1 | O1 | VDDA |
| MAZ1 | NMOS | `nch_18` | 0.5 | 0.15 | 1 | CIN | AZ | O1A |
| MAZ2 | NMOS | `nch_18` | 0.5 | 0.15 | 1 | CR | AZ | O1 |
| M5 | PMOS | `pch_18` | 2 | 3 | 1 | O2 | O1 | VDDA |
| M6 | NMOS | `nch_18` | 1 | 16 | 1 | O2 | N6G | VSS |
| MAZ3 | NMOS | `nch_18` | 0.5 | 0.15 | 1 | O2 | AZ | N6G |
| MCLP | PMOS | `pch_18` | 0.5 | 0.15 | 1 | VSS | O2 | O1 |

| 名称 | 连接节点 | 容值 |
|---|---|---|
| CREF | CR – VSS | 277 fF |
| CO1 | O1 – VDDA | 231 fF（DG HCG） |
| C530 | O1 – O2 | 10 aF |
| C521 | N6G – VSS | 50 fF |
| CO2 | O2 – VSS | 5 fF |
| CTL | TAIL – VSS | 5 fF |
| CO1A | O1A – VSS | 5 fF |

## 5. 列偏置

VBN 偏置所有列电流源；VBSHP 偏置两路复位 S&H 的负载，并经 CBS 跟随 VDDH。VBT 偏置比较器尾管，由五管 OTA 构成的单位增益缓冲器输出（MP1/MP2、MA1/MA2、MTT）。VTB 为理想参考。

| 器件 | 类型 | 模型 | W (µm) | L (µm) | m | 漏极 | 栅极 | 源极 |
|---|---|---|---|---|---|---|---|---|
| MBN | NMOS | `nch_33` | 16 | 4 | 1 | VBN | VBN | VSS |
| MBS | PMOS | `pch_25od33` | 64 | 4 | 1 | VBSHP | VBSHP | VDDH |
| MBT | NMOS | `nch_18` | 2 | 8 | 1 | VBTR | VBTR | VSS |
| MA1 | NMOS | `nch_18` | 100 | 0.5 | 1 | TBT_X | VBTR | TBT_S |
| MA2 | NMOS | `nch_18` | 100 | 0.5 | 1 | VBT | VBT | TBT_S |
| MP1 | PMOS | `pch_18` | 100 | 0.5 | 1 | TBT_X | TBT_X | VDDA |
| MP2 | PMOS | `pch_18` | 100 | 0.5 | 1 | VBT | TBT_X | VDDA |
| MTT | NMOS | `nch_18` | 100 | 1 | 1 | TBT_S | TBT_VB | VSS |

| 名称 | 连接节点 | 阻值 |
|---|---|---|
| RBN | VDDH – VBN | 17.6 kΩ |
| RBS | VBSHP – VSS | 3.79 kΩ |
| RBT | VDDA – VBTR | 102 kΩ |

| 名称 | 连接节点 | 容值 |
|---|---|---|
| CBN | VBN – VSS | 190 pF |
| CBS | VBSHP – VDDH | 1.52 nF |
| CBT | VBT – VSS | 190 pF |
| CBTX | TBT_X – VSS | 5 fF |
| CBTS | TBT_S – VSS | 5 fF |

## 6. 斜坡 DAC

斜坡由 NMOS 电流舵 DAC 产生，直接驱动斜坡总线。每段包括一对开关 MD/MX（分别接 SLOPE 与 DUMP）、一个共源共栅管 MC 和一个长沟道电流源 MI。低 8 位为二进制加权，高位为 63 个温度计段，每段 256 个单元。

| 分段 | MD / MX W (µm) | MC / MI W (µm) | m | 单元权重 |
|---|---|---|---|---|
| B0 | 0.5 | 0.5 | 1 | 0.5 |
| B1 | 1 | 0.5 | 1 | 0.5 |
| B2 | 2 | 1 | 1 | 1 |
| B3 | 2 | 1 | 2 | 2 |
| B4 | 2 | 1 | 4 | 4 |
| B5 | 2 | 1 | 8 | 8 |
| B6 | 2 | 1 | 16 | 16 |
| B7 | 2 | 1 | 32 | 32 |
| B8 | 2 | 1 | 64 | 64 |
| B9 | 2 | 1 | 128 | 128 |
| T1–T63 | 2 | 1 | 256 | 256 （每段） |

B0、B1 为两个小数分支。二者的设计值为 1/4 与 1/2 单元，但受 0.5 µm 最小宽度限制，网表中均为 1/2 单元。此差异仅影响小于一个码的台阶。

单元连接（以 B2 段为例）：

| 器件 | 类型 | 模型 | W (µm) | L (µm) | m | 漏极 | 栅极 | 源极 |
|---|---|---|---|---|---|---|---|---|
| MDB2 | NMOS | `nch_25od33` | 2 | 0.6 | 1 | SLOPE | S2 | B2_X |
| MXB2 | NMOS | `nch_25od33` | 2 | 0.6 | 1 | DUMP | SB2 | B2_X |
| MCB2 | NMOS | `nch_25od33` | 1 | 1 | 1 | B2_X | CASC | B2_Y |
| MIB2 | NMOS | `nch_25od33` | 1 | 32 | 1 | B2_Y | BIAS | VSS |

参考与偏置器件。H、L 分别为 DG HCG 与 LCG 转换所用的参考；ES、EFCS 只用 H。

| 器件 | 类型 | 模型 | W (µm) | L (µm) | m | 漏极 | 栅极 | 源极 |
|---|---|---|---|---|---|---|---|---|
| MRBH | PMOS | `pch_25od33` | 10 | 1 | 400 | REFH | RBBH | DAC_VDD |
| MRFH | PMOS | `pch_25od33` | 10 | 0.6 | 400 | VSS | REFGH | REFH |
| MDMH | NMOS | `nch_25od33` | 10 | 1 | 400 | REFH | DLH | VSS |
| MSH | PMOS | `pch_25od33` | 10 | 0.6 | 2000 | TOP | SWH | REFH |
| MSLH | PMOS | `pch_25od33` | 10 | 0.6 | 2000 | LTH | SWH | REFH |
| MRBMH | PMOS | `pch_25od33` | 10 | 1 | 25 | RBBH | RBBH | DAC_VDD |
| MRBL | PMOS | `pch_25od33` | 10 | 1 | 400 | REFL | RBBL | DAC_VDD |
| MRFL | PMOS | `pch_25od33` | 10 | 0.6 | 400 | VSS | REFGL | REFL |
| MDML | NMOS | `nch_25od33` | 10 | 1 | 400 | REFL | DLL | VSS |
| MSL | PMOS | `pch_25od33` | 10 | 0.6 | 2000 | TOP | SWL | REFL |
| MSLL | PMOS | `pch_25od33` | 10 | 0.6 | 2000 | LTL | SWL | REFL |
| MRBML | PMOS | `pch_25od33` | 10 | 1 | 25 | RBBL | RBBL | DAC_VDD |
| MBMI | NMOS | `nch_25od33` | 1 | 32 | 1024 | BIAS | BIAS | VSS |

| 名称 | 连接节点 | 阻值 |
|---|---|---|
| RBREF | DAC_VDD – BIAS | 1.41 kΩ |
| RC1 | DAC_VDD – CASC | 19.7 kΩ |
| RC2 | CASC – VSS | 20.3 kΩ |
| R1H | DAC_VDD – REFGH | 24.8 kΩ |
| R2H | REFGH – VSS | 16.7 kΩ |
| R1L | DAC_VDD – REFGL | 29.6 kΩ |
| R2L | REFGL – VSS | 15.1 kΩ |
| RBMH | RBBH – VSS | 1.31 kΩ |
| RBML | RBBL – VSS | 1.31 kΩ |
| RLOADH | SLOPE – LTH | 60.1 Ω |
| RLOADL | SLOPE – LTL | 59.4 Ω |
| RDUMP | DUMP – TOP | 33.6 Ω |

| 名称 | 连接节点 | 容值 |
|---|---|---|
| CCASC | CASC – VSS | 1 nF |
| CLVLH | REFGH – VSS | 1 nF |
| CLVLL | REFGL – VSS | 1 nF |
| CEXTH | REFH – VSS | 10 µF |
| CEXTL | REFL – VSS | 10 µF |
| CLTH | LTH – VSS | 1 pF |
| CLTL | LTL – VSS | 1 pF |
| CTOP | TOP – VSS | 20 pF |
| CDUMP | DUMP – VSS | 50 pF |
| CBUS | SLOPE – VSS | 178 pF |

C_BUS 表示其余各列 C_RAMP 与 C_IN 串联后在斜坡总线上的总电容。

## 7. 电源 LDO

每路电源由一个板级 PMOS LDO 供给，各 LDO 结构相同（以 VDDA 为例）：五管误差放大器（M1–M4，尾管 MT）、增益级 MN 及负载 RG、调整管 MP。RR/MR 与 RF/CF 构成滤波参考；RTB/MTB 设定尾电流；R1/R2 设定输出；RESR/COUT 为输出电容模型。

| 器件 | 类型 | 模型 | W (µm) | L (µm) | m | 漏极 | 栅极 | 源极 |
|---|---|---|---|---|---|---|---|---|
| MR | NMOS | `nch_25od33` | 10 | 2 | 1 | REF | REF | VSS |
| MTB | PMOS | `pch_25od33` | 1000 | 1 | 1 | TB | TB | VIN |
| MT | PMOS | `pch_25od33` | 1000 | 1 | 50 | TAIL | TB | VIN |
| M1 | PMOS | `pch_25od33` | 1000 | 1 | 4 | X | REFF | TAIL |
| M2 | PMOS | `pch_25od33` | 1000 | 1 | 4 | Y | FB | TAIL |
| M3 | NMOS | `nch_25od33` | 100 | 8 | 1 | X | X | VSS |
| M4 | NMOS | `nch_25od33` | 100 | 8 | 1 | Y | X | VSS |
| MN | NMOS | `nch_25od33` | 60 | 1 | 1 | G | Y | VSS |
| MP | PMOS | `pch_25od33` | 10 | 0.6 | 3386 | VDDA | G | VIN |

| 名称 | 连接节点 | 阻值 |
|---|---|---|
| RR | VIN – REF | 68.4 kΩ |
| RF | REF – REFF | 1 MΩ |
| RTB | TB – VSS | 81.5 kΩ |
| RG | VIN – G | 333 Ω |
| R1 | VDDA – FB | 50.9 kΩ |
| R2 | FB – VSS | 39.1 kΩ |
| RESR | VDDA – ESR | 10 mΩ |
| RLOAD | VDDA – VSS | 10.6 Ω |

| 名称 | 连接节点 | 容值 |
|---|---|---|
| CF | REFF – VSS | 1 µF |
| CFF | VDDA – FB | 10 nF |
| COUT | ESR – VSS | 10 µF |
| CX | X – VSS | 10 fF |
| CY | Y – VSS | 10 fF |
| CG | G – VSS | 10 fF |
| CTAIL | TAIL – VSS | 10 fF |
| CTB | TB – VSS | 10 fF |
| CFB | FB – VSS | 10 fF |

各路电源的放大器尺寸均同上，仅以下数值不同：

| 电源 | VIN | VOUT | MP m | RR | RTB | R1 | R2 | 负载 |
|---|---|---|---|---|---|---|---|---|
| VPIX | 3.15 V | 2.80 V | 1016 | 118 kΩ | 131 kΩ | 101 kΩ | 39.1 kΩ | 50 Ω |
| VRST | 2.65 V | 2.30 V | 170 | 93.4 kΩ | 106 kΩ | 75.9 kΩ | 39.1 kΩ | — |
| VDDA | 2.15 V | 1.80 V | 3386 | 68.4 kΩ | 81.5 kΩ | 50.9 kΩ | 39.1 kΩ | 10.6 Ω |
| VDDH | 3.5 V | 3.15 V | 1016 | 136 kΩ | 149 kΩ | 118 kΩ | 39.1 kΩ | 56.2 Ω |
| DAC_VDD | 3.5 V | 3.15 V | 1185 | 136 kΩ | 149 kΩ | 118 kΩ | 39.1 kΩ | — |
| VDRV_3300 | 3.65 V | 3.30 V | 170 | 143 kΩ | 156 kΩ | 126 kΩ | 39.1 kΩ | — |
| VDRV_3600 | 3.95 V | 3.60 V | 170 | 158 kΩ | 171 kΩ | 141 kΩ | 39.1 kΩ | — |

VOUT = (R1 + R2) × 20 µA。负载电阻代表该电源上其余各列的直流电流；"—"表示该电源仅为所建模的电路供电。

## 8. 栅驱动

像素行线与列控制线由两级 CMOS 反相器驱动，输入为理想逻辑信号。每路驱动电源经 1 Ω 网格电阻接入，并配 100 nF 去耦电容。C_L 为线负载，C_M 为中间节点电容。

| 驱动 | 输出 | 电源 | N1 | P1 | N2 | P2 | C_M | C_L |
|---|---|---|---|---|---|---|---|---|
| RST | RST | VDRV_3300 | 1.25/0.6 ×1 | 10/0.6 ×2 | 10/0.6 ×5 | 10/0.6 ×16 | 657 fF | 14.7 pF |
| FDG | FDG | VDRV_3600 | 1.25/0.6 ×1 | 10/0.6 ×2 | 10/0.6 ×5 | 10/0.6 ×15 | 627 fF | 14.7 pF |
| PHBH | PHB | VDDH | 10/0.6 ×3 | 10/0.6 ×8 | 10/0.6 ×17 | 10/0.6 ×58 | 2.34 pF | 53.3 pF |
| PSPLH | PSPL | VDDH | 10/0.6 ×3 | 10/0.6 ×8 | 10/0.6 ×17 | 10/0.6 ×58 | 2.34 pF | 53.3 pF |
| PFBH | PFB | VDDH | 10/0.6 ×3 | 10/0.6 ×8 | 10/0.6 ×17 | 10/0.6 ×58 | 2.34 pF | 53.3 pF |
| PHOLDH | PHOLD | VDDH | 10/0.6 ×3 | 10/0.6 ×8 | 10/0.6 ×17 | 10/0.6 ×58 | 2.34 pF | 53.3 pF |
| PHBL | PHB2 | VDDH | 10/0.6 ×3 | 10/0.6 ×8 | 10/0.6 ×17 | 10/0.6 ×58 | 2.34 pF | 53.3 pF |
| PSPLL | PSPL2 | VDDH | 10/0.6 ×3 | 10/0.6 ×8 | 10/0.6 ×17 | 10/0.6 ×58 | 2.34 pF | 53.3 pF |
| PFBL | PFB2 | VDDH | 10/0.6 ×3 | 10/0.6 ×8 | 10/0.6 ×17 | 10/0.6 ×58 | 2.34 pF | 53.3 pF |
| PHOLDL | PHOLD2 | VDDH | 10/0.6 ×3 | 10/0.6 ×8 | 10/0.6 ×17 | 10/0.6 ×58 | 2.34 pF | 53.3 pF |
| XSP | XSP | VDDH | 10/0.6 ×4 | 10/0.6 ×14 | 10/0.6 ×31 | 10/0.6 ×108 | 4.34 pF | 99.9 pF |
| XLP | XLP | VDDH | 10/0.6 ×4 | 10/0.6 ×14 | 10/0.6 ×31 | 10/0.6 ×108 | 4.34 pF | 99.9 pF |
| XLH | XLH | VDDH | 10/0.6 ×4 | 10/0.6 ×14 | 10/0.6 ×31 | 10/0.6 ×108 | 4.34 pF | 99.9 pF |
| XSH0 | XSH0 | VDDH | 10/0.6 ×4 | 10/0.6 ×14 | 10/0.6 ×31 | 10/0.6 ×108 | 4.34 pF | 99.9 pF |
| XSH2 | XSH2 | VDDH | 10/0.6 ×4 | 10/0.6 ×14 | 10/0.6 ×31 | 10/0.6 ×108 | 4.34 pF | 99.9 pF |
| XLH2 | XLH2 | VDDH | 10/0.6 ×4 | 10/0.6 ×14 | 10/0.6 ×31 | 10/0.6 ×108 | 4.34 pF | 99.9 pF |
| AZ | AZ | VDDA | 1.25/0.15 ×1 | 10/0.15 ×2 | 10/0.15 ×5 | 10/0.15 ×16 | 290 fF | 37.2 pF |

## 9. 电源、参考电压与控制信号

两个导出工作点的直流参考（DG 的列电流为 ES 的 1.7 倍，因此 VBN 更高）：

| 节点 | DG HCG ISO 400 | ES HCG ISO 1000 |
|---|---|---|
| PD | 1.000 V | 1.000 V |
| SEL2 栅（MSEL2） | 0.000 V | 0.000 V |
| VCOLB | 1.200 V | 1.200 V |
| VBN | 1.227 V | 1.073 V |
| VBT | 1.025 V | 1.025 V |
| VBSHP | 1.448 V | 1.448 V |
| VTB | 0.914 V | 0.914 V |

开关与时钟信号为分段线性源：DAC 分段控制（`S`、`SB`）、DAC 参考开关（`SWH`、`SWL`、`DLH`、`DLL`）和 17 路栅驱动的逻辑输入。

网表中仍为理想模型的部分：时序发生器（驱动器与 DAC 开关的输入）、VTB、各 LDO 的输入 VIN、计数器与锁存。
