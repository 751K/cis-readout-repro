# Sony A1（IMX610）读出链：器件参数

本文列出读出链全部器件的尺寸与连接，数据由仿真网表直接导出，与 `figures/schematic.svg` 对应同一网表。工作条件为 HCG、AGC +18 dB 档。文献编号同 [README](README.md)。

器件模型：`nch_33` 为 65 nm LP 3.3 V I/O 晶体管；`nch_25od33`、`pch_25od33` 为 40 nm LP 2.5 V 晶体管，工作于 3.3 V 过驱动；`nch_18`、`pch_18` 为 40 nm LP 1.8 V 晶体管。

<img src="figures/schematic.svg" alt="晶体管级原理图" width="100%">

## 1. 像素与列线

像素位于上层芯片，以 65 nm 3.3 V 晶体管近似原设计的 90 nm CIS 工艺。像素结构与尺寸取自 TechInsights 拆解分析：两个像素共享浮置扩散节点（FD），T3 为双转换增益（DCG）开关，T4 为复位管，T5、T6 为并联源跟随器，T7、T8 为行选管；MBA 为列线偏置电流源。

| 器件 | 类型 | 模型 | W (µm) | L (µm) | W/L | 漏极 | 栅极 | 源极 |
|---|---|---|---|---|---|---|---|---|
| T3 | NMOS | `nch_33` | 0.42 | 0.5 | 0.84 | DC | DCG | FD |
| T4 | NMOS | `nch_33` | 0.42 | 0.5 | 0.84 | VRST | RST | DC |
| T5 | NMOS | `nch_33` | 0.93 | 0.55 | 1.69 | VDD | FD | S5 |
| T6 | NMOS | `nch_33` | 0.93 | 0.55 | 1.69 | VDD | FD | S5 |
| T7 | NMOS | `nch_33` | 0.93 | 0.5 | 1.86 | S5 | SEL1 | A0 |
| T8 | NMOS | `nch_33` | 0.93 | 0.5 | 1.86 | S5 | SEL2 | VCOLB |
| MBA | NMOS | `nch_33` | 4 | 4 | 1 | AB | VBN | GND |

## 2. 采样保持（复位电平 ΦR）

采用消 kT/C 翻转式结构。SW1 为输入开关（传输门），SW2 为自动调零开关，SW3 将运放接入电容反馈网络；运放为五管 PMOS 输入 OTA。保持阶段，F 开关将采样电容底板接至 X_R 节点，G 开关将运放输出接至 V–I 转换 PMOS 的栅极。

| 器件 | 类型 | 模型 | W (µm) | L (µm) | W/L | 漏极 | 栅极 | 源极 |
|---|---|---|---|---|---|---|---|---|
| HRS1N | NMOS | `nch_25od33` | 1 | 0.6 | 1.67 | HRA | HRSW1 | AB |
| HRS1P | PMOS | `pch_25od33` | 1 | 0.6 | 1.67 | HRA | HRSW1B | AB |
| HRS2 | NMOS | `nch_25od33` | 1 | 0.6 | 1.67 | HRO | HRSW2 | HRG |
| HRS3 | NMOS | `nch_25od33` | 1 | 0.6 | 1.67 | HRO | HRSW3 | HRN |
| HRAT | PMOS | `pch_25od33` | 16 | 2 | 8 | HROS | VBSH | DVDDH |
| HRAA | PMOS | `pch_25od33` | 32 | 2 | 16 | HROD | VCMSH | HROS |
| HRAB | PMOS | `pch_25od33` | 32 | 2 | 16 | HRO | HRG | HROS |
| HRAN | NMOS | `nch_25od33` | 1 | 8 | 0.125 | HROD | HROD | GND |
| HRAM | NMOS | `nch_25od33` | 1 | 8 | 0.125 | HRO | HROD | GND |
| HRFN | NMOS | `nch_25od33` | 1 | 0.6 | 1.67 | HRA | HRF | DXR |
| HRFP | PMOS | `pch_25od33` | 1 | 0.6 | 1.67 | HRA | HRFB | DXR |
| HRGN | NMOS | `nch_25od33` | 1 | 0.6 | 1.67 | HRO | HRF | DVGR |
| HRGU | PMOS | `pch_25od33` | 1 | 0.6 | 1.67 | DVGR | HRF | DVDDH |

## 3. 采样保持（信号电平 ΦS）

结构与尺寸同第 2 节。

| 器件 | 类型 | 模型 | W (µm) | L (µm) | W/L | 漏极 | 栅极 | 源极 |
|---|---|---|---|---|---|---|---|---|
| HSS1N | NMOS | `nch_25od33` | 1 | 0.6 | 1.67 | HSA | HSSW1 | AB |
| HSS1P | PMOS | `pch_25od33` | 1 | 0.6 | 1.67 | HSA | HSSW1B | AB |
| HSS2 | NMOS | `nch_25od33` | 1 | 0.6 | 1.67 | HSO | HSSW2 | HSG |
| HSS3 | NMOS | `nch_25od33` | 1 | 0.6 | 1.67 | HSO | HSSW3 | HSN |
| HSAT | PMOS | `pch_25od33` | 16 | 2 | 8 | HSOS | VBSH | DVDDH |
| HSAA | PMOS | `pch_25od33` | 32 | 2 | 16 | HSOD | VCMSH | HSOS |
| HSAB | PMOS | `pch_25od33` | 32 | 2 | 16 | HSO | HSG | HSOS |
| HSAN | NMOS | `nch_25od33` | 1 | 8 | 0.125 | HSOD | HSOD | GND |
| HSAM | NMOS | `nch_25od33` | 1 | 8 | 0.125 | HSO | HSOD | GND |
| HSFN | NMOS | `nch_25od33` | 1 | 0.6 | 1.67 | HSA | HSF | DXS |
| HSFP | PMOS | `pch_25od33` | 1 | 0.6 | 1.67 | HSA | HSFB | DXS |
| HSGN | NMOS | `nch_25od33` | 1 | 0.6 | 1.67 | HSO | HSF | DVGS |
| HSGU | PMOS | `pch_25od33` | 1 | 0.6 | 1.67 | DVGS | HSF | DVDDH |

## 4. 电压–电流转换与模拟 CDS

电流源 DMFW 提供 I_fullwell，经 R_CDS 由 X_R 流向 X_S。复位侧 PMOS（DTR）分流剩余电流，信号侧 PMOS（DTS）将信号电流 (V_ΦR − V_ΦS)/R_CDS 输入 ΔΣ 调制器。DMPED 提供暗场偏置电流。

| 器件 | 类型 | 模型 | W (µm) | L (µm) | W/L | 漏极 | 栅极 | 源极 |
|---|---|---|---|---|---|---|---|---|
| DMFW | PMOS | `pch_25od33` | 9.24 | 8 | 1.16 | DXR | DVBFW | DVDDH |
| DTR | PMOS | `pch_25od33` | 24 | 2 | 12 | GND | DVGR | DXR |
| DTS | PMOS | `pch_25od33` | 24 | 2 | 12 | DX1 | DVGS | DXS |
| DMPED | PMOS | `pch_25od33` | 1.77 | 8 | 0.221 | DXS | DVBPED | DVDDH |

## 5. ΔΣ 调制器：第一级积分器与反馈 DAC

输入电流直接在电容 C1（节点 X1）上积分。DMDAC 为 1 bit 电流 DAC，DSW1、DSW0 由比较器输出控制切换，DKC1、DKC0 为共栅管；DMOFF、DMOFC 构成失调修调支路；DRS1 为积分器复位开关。

| 器件 | 类型 | 模型 | W (µm) | L (µm) | W/L | 漏极 | 栅极 | 源极 |
|---|---|---|---|---|---|---|---|---|
| DMDAC | NMOS | `nch_18` | 1.26 | 8 | 0.158 | DDD | DVBDAC | GND |
| DSW1 | NMOS | `nch_18` | 0.5 | 0.15 | 3.33 | DK1 | DRQ | DDD |
| DSW0 | NMOS | `nch_18` | 0.5 | 0.15 | 3.33 | DK0 | DRQB | DDD |
| DKC1 | NMOS | `nch_18` | 2 | 0.5 | 4 | DX1 | DVBC | DK1 |
| DKC0 | NMOS | `nch_18` | 2 | 0.5 | 4 | DDMP1 | DVBC | DK0 |
| DMOFF | NMOS | `nch_18` | 0.5 | 8 | 0.0625 | DOC | DVBOFF | GND |
| DMOFC | NMOS | `nch_18` | 2 | 0.5 | 4 | DX1 | DVBCO | DOC |
| DRS1 | NMOS | `nch_18` | 0.5 | 0.15 | 3.33 | DX1 | DRST | DVREF1 |

## 6. ΔΣ 调制器：第二级积分器与反馈 DAC

五管 PMOS 输入跨导级（尾电流管 DGT）将 X1 电压转换为电流，在电容 C2（节点 X2）上积分，构成 gm-C 积分器。DMD2、DS2A、DS2B、DMD2N 构成第二级反馈 DAC；DRS2 为复位开关。

| 器件 | 类型 | 模型 | W (µm) | L (µm) | W/L | 漏极 | 栅极 | 源极 |
|---|---|---|---|---|---|---|---|---|
| DGT | PMOS | `pch_18` | 2 | 2 | 1 | DGS | DVBG | DVDDA |
| DGA | PMOS | `pch_18` | 1 | 1 | 1 | DGD | DX1 | DGS |
| DGB | PMOS | `pch_18` | 1 | 1 | 1 | DX2 | DVREF1 | DGS |
| DGN | NMOS | `nch_18` | 1 | 2 | 0.5 | DGD | DGD | GND |
| DGM | NMOS | `nch_18` | 1 | 2 | 0.5 | DX2 | DGD | GND |
| DMD2 | PMOS | `pch_18` | 1.17 | 4 | 0.293 | DD2 | DVBD2 | DVDDA |
| DS2A | PMOS | `pch_18` | 0.5 | 0.15 | 3.33 | DX2 | DRQ | DD2 |
| DS2B | PMOS | `pch_18` | 0.5 | 0.15 | 3.33 | DDMP2 | DRQB | DD2 |
| DMD2N | NMOS | `nch_18` | 0.5 | 4 | 0.125 | DX2 | DVBD2N | GND |
| DRS2 | NMOS | `nch_18` | 0.5 | 0.15 | 3.33 | DX2 | DRST | DVREF2 |

## 7. ΔΣ 调制器：比较器与 SR 锁存器

比较器为 PMOS 输入 StrongARM 动态锁存结构（尾管 DLT 由时钟控制），比较 X2 与 VREF2；DLRD* 为复位管。DQ*、DQB* 构成 NOR 型 SR 锁存器，保持比较结果。

| 器件 | 类型 | 模型 | W (µm) | L (µm) | W/L | 漏极 | 栅极 | 源极 |
|---|---|---|---|---|---|---|---|---|
| DLT | PMOS | `pch_18` | 2 | 0.15 | 13.3 | DLTP | DCLKB | DVDDL |
| DLA | PMOS | `pch_18` | 2 | 0.15 | 13.3 | DLDA | DX2 | DLTP |
| DLB | PMOS | `pch_18` | 2 | 0.15 | 13.3 | DLDB | DVREF2 | DLTP |
| DLPA | PMOS | `pch_18` | 1 | 0.15 | 6.67 | DLOA | DLOB | DLDA |
| DLPB | PMOS | `pch_18` | 1 | 0.15 | 6.67 | DLOB | DLOA | DLDB |
| DLNA | NMOS | `nch_18` | 0.5 | 0.15 | 3.33 | DLOA | DLOB | GND |
| DLNB | NMOS | `nch_18` | 0.5 | 0.15 | 3.33 | DLOB | DLOA | GND |
| DLRDLOA | NMOS | `nch_18` | 0.5 | 0.15 | 3.33 | DLOA | DCLKB | GND |
| DLRDLOB | NMOS | `nch_18` | 0.5 | 0.15 | 3.33 | DLOB | DCLKB | GND |
| DLRDLDA | NMOS | `nch_18` | 0.5 | 0.15 | 3.33 | DLDA | DCLKB | GND |
| DLRDLDB | NMOS | `nch_18` | 0.5 | 0.15 | 3.33 | DLDB | DCLKB | GND |
| DQP1 | PMOS | `pch_18` | 1 | 0.15 | 6.67 | DQM | DLOA | DVDDL |
| DQP2 | PMOS | `pch_18` | 1 | 0.15 | 6.67 | DQ | DQB | DQM |
| DQN1 | NMOS | `nch_18` | 0.5 | 0.15 | 3.33 | DQ | DLOA | GND |
| DQN2 | NMOS | `nch_18` | 0.5 | 0.15 | 3.33 | DQ | DQB | GND |
| DQBP1 | PMOS | `pch_18` | 1 | 0.15 | 6.67 | DQBM | DLOB | DVDDL |
| DQBP2 | PMOS | `pch_18` | 1 | 0.15 | 6.67 | DQB | DQ | DQBM |
| DQBN1 | NMOS | `nch_18` | 0.5 | 0.15 | 3.33 | DQB | DLOB | GND |
| DQBN2 | NMOS | `nch_18` | 0.5 | 0.15 | 3.33 | DQB | DQ | GND |

## 8. ΔΣ 调制器：重定时锁存器

比较结果经反相器、时钟控制的传输门锁存器及缓冲级，在时钟边沿重定时后驱动 DAC 开关（DRQ、DRQB）。

| 器件 | 类型 | 模型 | W (µm) | L (µm) | W/L | 漏极 | 栅极 | 源极 |
|---|---|---|---|---|---|---|---|---|
| DQIP | PMOS | `pch_18` | 1 | 0.15 | 6.67 | DQI | DQ | DVDDA |
| DQIN | NMOS | `nch_18` | 0.5 | 0.15 | 3.33 | DQI | DQ | GND |
| DQBIP | PMOS | `pch_18` | 1 | 0.15 | 6.67 | DQBI | DQB | DVDDA |
| DQBIN | NMOS | `nch_18` | 0.5 | 0.15 | 3.33 | DQBI | DQB | GND |
| DRLTN | NMOS | `nch_18` | 0.5 | 0.15 | 3.33 | DRL | DCLKB | DQI |
| DRLTP | PMOS | `pch_18` | 0.5 | 0.15 | 3.33 | DRL | DCLK | DQI |
| DRLBTN | NMOS | `nch_18` | 0.5 | 0.15 | 3.33 | DRLB | DCLKB | DQBI |
| DRLBTP | PMOS | `pch_18` | 0.5 | 0.15 | 3.33 | DRLB | DCLK | DQBI |
| DRLKP | PMOS | `pch_18` | 0.5 | 2 | 0.25 | DRL | DRLB | DVDDA |
| DRLKN | NMOS | `nch_18` | 0.5 | 2 | 0.25 | DRL | DRLB | GND |
| DRLBKP | PMOS | `pch_18` | 0.5 | 2 | 0.25 | DRLB | DRL | DVDDA |
| DRLBKN | NMOS | `nch_18` | 0.5 | 2 | 0.25 | DRLB | DRL | GND |
| DRMP | PMOS | `pch_18` | 1 | 0.15 | 6.67 | DRM | DRLB | DVDDA |
| DRMN | NMOS | `nch_18` | 0.5 | 0.15 | 3.33 | DRM | DRLB | GND |
| DRQP | PMOS | `pch_18` | 1 | 0.15 | 6.67 | DRQ | DRM | DVDDA |
| DRQN | NMOS | `nch_18` | 0.5 | 0.15 | 3.33 | DRQ | DRM | GND |
| DRMBP | PMOS | `pch_18` | 1 | 0.15 | 6.67 | DRMB | DRL | DVDDA |
| DRMBN | NMOS | `nch_18` | 0.5 | 0.15 | 3.33 | DRMB | DRL | GND |
| DRQBP | PMOS | `pch_18` | 1 | 0.15 | 6.67 | DRQB | DRMB | DVDDA |
| DRQBN | NMOS | `nch_18` | 0.5 | 0.15 | 3.33 | DRQB | DRMB | GND |

晶体管合计 94 个。

## 9. 电阻

RA0–RA5 为列线分布电阻（半根列线长 12.07 mm，单位长度电阻 640 Ω/mm，分 6 段）；DRCDS 为 +18 dB 档的 R_CDS。

| 名称 | 连接节点 | 阻值 |
|---|---|---|
| RA0 | A0 – A1 | 1.287 kΩ |
| RA1 | A1 – A2 | 1.287 kΩ |
| RA2 | A2 – A3 | 1.287 kΩ |
| RA3 | A3 – A4 | 1.287 kΩ |
| RA4 | A4 – A5 | 1.287 kΩ |
| RA5 | A5 – AB | 1.287 kΩ |
| DRCDS | DXR – DXS | 92.11 kΩ |

## 10. 电容

CA0–CAB 为列线分段电容。名称含 `CP` 的电容为内部节点的寄生电容估计值（2–5 fF）。

| 名称 | 连接节点 | 容值 |
|---|---|---|
| CDCG | DC – GND | 4.9 fF |
| CFDP | FD – GND | 0.05 fF |
| CTX | FD – GND | 0.5 fF |
| CA0 | A0 – GND | 139 fF |
| CA1 | A1 – GND | 279 fF |
| CA2 | A2 – GND | 279 fF |
| CA3 | A3 – GND | 279 fF |
| CA4 | A4 – GND | 279 fF |
| CA5 | A5 – GND | 279 fF |
| CAB | AB – GND | 149 fF |
| HRCS | HRA – HRG | 2 pF |
| HRCF1 | HRG – HRM | 100 fF |
| HRCF3 | HRM – GND | 100 fF |
| HRCF2 | HRM – HRN | 100 fF |
| HRCO | HRO – GND | 50 fF |
| HRCPA | HRA – GND | 5 fF |
| HRCPG | HRG – GND | 3 fF |
| HRCPN | HRN – GND | 2 fF |
| HRCPS | HROS – GND | 2 fF |
| HRCPD | HROD – GND | 2 fF |
| HSCS | HSA – HSG | 2 pF |
| HSCF1 | HSG – HSM | 100 fF |
| HSCF3 | HSM – GND | 100 fF |
| HSCF2 | HSM – HSN | 100 fF |
| HSCO | HSO – GND | 50 fF |
| HSCPA | HSA – GND | 5 fF |
| HSCPG | HSG – GND | 3 fF |
| HSCPN | HSN – GND | 2 fF |
| HSCPS | HSOS – GND | 2 fF |
| HSCPD | HSOD – GND | 2 fF |
| HCGR | DVGR – GND | 5 fF |
| HCGS | DVGS – GND | 5 fF |
| DCXR | DXR – GND | 20 fF |
| DCXS | DXS – GND | 20 fF |
| DC1 | DX1 – GND | 90 fF |
| DCPDOC | DOC – GND | 2 fF |
| DCPDDD | DDD – GND | 2 fF |
| DCPDK1 | DK1 – GND | 2 fF |
| DCPDK0 | DK0 – GND | 2 fF |
| DC2 | DX2 – GND | 120 fF |
| DCPDGS | DGS – GND | 2 fF |
| DCPDGD | DGD – GND | 2 fF |
| DCPDD2 | DD2 – GND | 2 fF |
| DCPDQI | DQI – GND | 2 fF |
| DCPDQBI | DQBI – GND | 2 fF |
| DCPDRL | DRL – GND | 2 fF |
| DCPDRLB | DRLB – GND | 2 fF |
| DCPDRM | DRM – GND | 2 fF |
| DCPDRMB | DRMB – GND | 2 fF |
| DCPDRQ | DRQ – GND | 2 fF |
| DCPDRQB | DRQB – GND | 2 fF |
| DCPDQM | DQM – GND | 2 fF |
| DCPDQBM | DQBM – GND | 2 fF |
| DCPDLTP | DLTP – GND | 2 fF |
| DCPDLDA | DLDA – GND | 2 fF |
| DCPDLDB | DLDB – GND | 2 fF |
| DCPDLOA | DLOA – GND | 2 fF |
| DCPDLOB | DLOB – GND | 2 fF |
| DCPDQ | DQ – GND | 2 fF |
| DCPDQB | DQB – GND | 2 fF |

## 11. 电源与参考电压

| 节点 | 电压 |
|---|---|
| VDD | 3.15 V |
| VRST | 3.15 V |
| PD | 1 V |
| TXG | 0 V |
| VCOLB | 1.2 V |
| DVDDA | 1.8 V |
| DVDDH | 3.15 V |
| DVREF1 | 0.5 V |
| DVREF2 | 0.7 V |
| DDMP1 | 0.5 V |
| DDMP2 | 0.7 V |
| DVDDL | 1.8 V |

偏置电压（`DVB*`、`VBN`）按下列目标电流设定：列线偏置电流 2 µA；采样保持运放尾电流 1.25 µA（采样及 kT/C 消除阶段）、4 µA（转换阶段）；I_FS = 1.9 µA，I_fullwell = 1.25 I_FS，暗场偏置电流 0.25 I_FS。

开关与时钟信号为分段线性波形：`DCG`、`DCLK`、`DCLKB`、`DRST`、`HRF`、`HRFB`、`HRSW1`、`HRSW1B`、`HRSW2`、`HRSW3`、`HSF`、`HSFB`、`HSSW1`、`HSSW1B`、`HSSW2`、`HSSW3`、`RST`、`SEL1`、`SEL2`、`VBSH`、`VCMSH`。时序按文献 [2] Fig. 8，水平周期 8.1 µs。
