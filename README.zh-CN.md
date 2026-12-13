# cis-readout-repro

[English](README.md) | 中文

本仓库收录相机 CMOS 图像传感器（CIS）读出电路的晶体管级复现。复现以公开发表的论文为依据，覆盖从像素、列线到模数转换器的完整读出链，并以原文报告的指标逐项验证。

每个子目录对应一款传感器，包含晶体管级原理图、器件参数表及主要性能结果。

| 目录 | 传感器 | 读出架构 | 参考文献 | 状态 |
|---|---|---|---|---|
| [A1](A1/) | Sony A1（IMX610） | 列并行消 kT/C 采样保持 + 二阶连续时间 ΔΣ ADC | Okada et al., ISSCC 2021；JSSC 2021 | 已完成 |
| [A9III](A9III/) | Sony A9 III | 像素级单斜率 ADC，全局快门 | Kainuma et al., ISSCC 2025；Sakakibara et al., JSSC 2025 | 已完成 |
| [A7V](A7V/) | Sony A7 V | 列并行单斜率 ADC，双转换增益与数字 CDS | Sony US 8,749,424 B2；相机实测 | 已完成 |
| [Hung2023](Hung2023/) | Sony 730 万像素堆叠样片 | 列并行增益自适应单斜率 ADC，S&H 衰减与双转换增益 | Hung et al., VLSI 2023 | 已完成 |

如果这个项目对你有帮助，欢迎点一个 ⭐ Star。

## 许可协议

[MIT](LICENSE)
