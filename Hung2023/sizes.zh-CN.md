# Hung 2023 器件尺寸与连接

[English](sizes.md) | 中文 · 返回 [README](README.zh-CN.md)

本文件列出仿真列中的全部元件，W、L 单位为 µm。所有尺寸都是复现时的取值，论文只给出拓扑。衬底端：NMOS 接 GND，厚氧 PMOS 接 3.15 V，核心 PMOS 接 1.8 V。

## 像素与列线（像素层）

像素层用 TSMC 65 nm 3.3 V 器件代替论文的 90 nm 像素工艺。

| 器件 | 类型 | 模型 | W | L | 漏 | 栅 | 源 |
|---|---|---|---:|---:|---|---|---|
| MTG | NMOS | `nch_33` | 0.4 | 0.4 | FD | TRG1 | PD1 |
| MTG2 | NMOS | `nch_33` | 0.4 | 0.4 | FD | TRG2 | PD2 |
| MFDG | NMOS | `nch_33` | 0.4 | 0.4 | DC | FDG | FD |
| MRST | NMOS | `nch_33` | 0.4 | 0.4 | VRST | RST | DC |
| MSF | NMOS | `nch_33` | 0.6 | 0.5 | VDD | FD | S5 |
| MSEL | NMOS | `nch_33` | 0.6 | 0.4 | S5 | SEL | A0 |
| MBA | NMOS | `nch_33` | 4 | 4 | COL | VBN | GND |

- **共用扩散区。** FD 是一块扩散区，同时作 MTG、MTG2 的漏和 MFDG 的源；DC 是一块扩散区，同时作 MFDG 的漏和 MRST 的漏。共用的端子平分一个端子的缺省结面积和周长（FD 上各 1/3，DC 上各 1/2）。
- **光电二极管。** 光电二极管不仿真。电荷转移按 TRG1 脉冲期间注入 FD 的电流处理；MTG、MTG2 一直关断，只贡献电容和漏电。
- **负载。** MBA 位于 Cu–Cu 键合点（节点 COL），电流 4 µA，VBN 按此电流求出。

| 元件 | 端子 | 值 | 作用 |
|---|---|---:|---|
| CFDP | FD–GND | 0.960 fF | FD 附加电容，按 86 µV/e⁻ 标定 |
| CDC | DC–GND | 6.477 fF | DC 附加电容，按 17 µV/e⁻ 标定 |
| RA0–RA5 | A0 → A1 → … → COL | 各 1.07 kΩ | 半根列线，10 mm 分六段（640 Ω/mm） |
| CA0 | A0–GND | 122 fF | 半段：导线（120 fF/mm）和 400 个关断行选漏极 |
| CA1–CA5 | A1…A5–GND | 各 244 fF | 一段 |
| CAB | COL–GND | 132 fF | 半段加 10 fF 键合点 |

列线在阵列中部切断，每一半（2403 行 × 4.16 µm ≈ 10 mm）有自己的键合点和 ADC；仿真的像素位于这半根的远端。

## 消噪 S&H（逻辑层，[1] 图 2c）

TSMC 40 nm LP 2.5 V 器件按 3.3 V 使用（`nch_25od33`、`pch_25od33`），电源 VDDH = 3.15 V。放大器和网络与 [A1 复现](../A1/)相同。

| 器件 | 类型 | W | L | 漏 | 栅 | 源 |
|---|---|---:|---:|---|---|---|
| SIN | NMOS | 1 | 0.6 | COL | PHB | HA |
| SSPL | NMOS | 1 | 0.6 | HO | PSPL | HG |
| SFB | NMOS | 1 | 0.6 | HO | PFB | HN |
| SHOLD | NMOS | 1 | 0.6 | HA | PHOLD | HO |
| HAT | PMOS | 4 | 2 | HS | VBSH | VDDH |
| HAA | PMOS | 4 | 2 | HD | VCMSH | HS |
| HAB | PMOS | 4 | 2 | HO | HG | HS |
| HAN | NMOS | 1 | 4 | HD | HD | GND |
| HAM | NMOS | 1 | 4 | HO | HD | GND |

| 元件 | 端子 | 值 | 作用 |
|---|---|---:|---|
| HCS | HA–HG | 500 fF | 采样电容 |
| HCF1、HCF2、HCF3 | HG–HM、HM–HN、HM–GND | 各 50 fF | 消噪反馈网络 |
| HCO | HO–GND | 100 fF | 输出负载 |
| HCPA、HCPG、HCPN、HCPS、HCPD | HA、HG、HN、HS、HD 对地 | 5、3、2、2、2 fF | 寄生（原理图中未画） |

偏置：尾电流 1 µA（按此求 VBSH）；VCMSH = 1.0 V。

## 输入电容与选择开关（[1] 图 2b）

| 器件 | 类型 | W | L | 漏 | 栅 | 源 |
|---|---|---:|---:|---|---|---|
| SXS | NMOS `nch_25od33` | 2 | 0.6 | COL | XSP | XS |
| SXSH | NMOS `nch_25od33` | 2 | 0.6 | HO | XSH | XS |
| SXL | NMOS `nch_25od33` | 2 | 0.6 | COL | XLP | XL |
| SXLH | NMOS `nch_25od33` | 2 | 0.6 | HO | XLH | XL |

| 元件 | 端子 | 值 | 作用 |
|---|---|---:|---|
| CS | XS–CIN | 100 fF | C_S |
| CL | XL–CIN | 100 fF | C_L；C_S = C_L 给出 13 位计数加 Flag 所要求的 1/2 衰减 |
| CRAMP | SLOPE–CIN | 200 fF | 斜坡耦合；等于 C_S + C_L，因此 1 V 斜坡与 1 V 列线信号对 CIN 的作用相同 |
| CINP | CIN–GND | 10 fF | 比较器输入寄生 |
| CXS、CXL | XS、XL 对地 | 各 5 fF | 开关节点寄生 |

选择开关先断后合，间隔 5 ns。

## 比较器（逻辑层，补全）

论文只画了比较器符号。模型采用 [2] 的索尼常见列比较器结构：NMOS 差分对加 PMOS 电流镜，两个输入各一个调零开关，第二级为 PMOS 共源级。器件为 TSMC 40 nm LP 1.8 V 核心管（`nch_18`、`pch_18`），VDDA = 1.8 V。

| 器件 | 类型 | W | L | 漏 | 栅 | 源 |
|---|---|---:|---:|---|---|---|
| MT | NMOS | 2 | 1 | TAIL | VBT | GND |
| M1 | NMOS | 4 | 0.5 | O1A | CIN | TAIL |
| M2 | NMOS | 4 | 0.5 | O1 | CR | TAIL |
| M3 | PMOS | 2 | 1 | O1A | O1A | VDDA |
| M4 | PMOS | 2 | 1 | O1 | O1A | VDDA |
| MAZ1 | NMOS | 0.5 | 0.15 | CIN | AZ | O1A |
| MAZ2 | NMOS | 0.5 | 0.15 | CR | AZ | O1 |
| M5 | PMOS | 1 | 1 | O2 | O1 | VDDA |
| M6 | NMOS | 1 | 1 | O2 | VB2 | GND |

| 元件 | 端子 | 值 | 作用 |
|---|---|---:|---|
| CREF | CR–GND | 400 fF | 参考端保持电容 |
| CO1 | O1–GND | 200 fF | 第一级限带，取给定时序下读噪最低处 |
| CO2 | O2–GND | 20 fF | 第二级负载 |
| CTL、CO1A | TAIL、O1A 对地 | 各 5 fF | 寄生（未画） |

偏置：尾电流 2 µA，第二级 1 µA（按此求 VBT、VB2）。

## 电源与电平

| 电源 | 值 | 来源 |
|---|---|---|
| VDD（像素） | 2.8 V | 假设，同 A1 复现 |
| VRST | 2.3 V | 假设，同 A1 复现 |
| RST、FDG、SEL 高电平 | 3.3 V | 假设，同 A1 复现（高于论文最高电源 3.15 V） |
| TRG 低电平、TRG2 | 0 V | 假设 |
| VDDH（S&H、选择开关） | 3.15 V | 论文电源 |
| VDDA（比较器） | 1.8 V | 论文电源 |
