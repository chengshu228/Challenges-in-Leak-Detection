# 供水管网智能泄漏检测 · 文献补充表

**8 张 Excel 表，按学习方法索引 179 篇同行评议文献。** 如果想判断两篇论文的检测精度能否直接比较，可以先核对任务、传感器、数据来源与噪声条件，再看模型指标。

[综述与主要发现](https://chengshu228.github.io/papers/review/) · [论文 DOI](https://doi.org/10.1061/JPSEA2/PSENG-2298) · [下载全部表格](https://github.com/chengshu228/Challenges-in-Leak-Detection/archive/refs/heads/main.zip) · [English guide](#english-guide) · [Review and findings](https://chengshu228.github.io/en/papers/review/)

*Supplementary tables for AI-based leak detection in water distribution systems. Choose a method below, then compare sensing conditions and evaluation metrics across studies.*

## 按研究问题选表

| Excel 文件 | 方法 | 阅读时可以关注 |
| --- | --- | --- |
| [S1 · SVM](Table%20S1.%20SVM.xlsx) | 支持向量机 | 提取哪些特征来区分泄漏与正常工况？ |
| [S2 · Tree Models](Table%20S2.%20Tree%20Models.xlsx) | 树模型 | 不同传感器和特征组合如何影响分类？ |
| [S3 · ANN](Table%20S3.%20ANN.xlsx) | 人工神经网络 | 哪些观测量作为网络输入？ |
| [S4 · CNN](Table%20S4.%20CNN.xlsx) | 卷积神经网络 | 如何把信号组织成可学习的局部模式？ |
| [S5 · RNN](Table%20S5.%20RNN.xlsx) | 循环神经网络 | 怎样利用压力、流量随时间的变化？ |
| [S6 · GNN](Table%20S6.%20GNN.xlsx) | 图神经网络 | 模型如何利用管网拓扑与测点关系？ |
| [S7 · PINN](Table%20S7.%20PINN.xlsx) | 物理信息神经网络 | 水力学约束如何参与学习？ |
| [S8 · Transfer Learning](Table%20S8.%20Transfer%20Learning.xlsx) | 迁移学习 | 源域和目标域的管网、样本与工况有何差异？ |

## 怎样比较两项研究

以压力传感器为例，先在 `Task` 中区分泄漏检测与定位，再按 `Sensor`、`Data` 和 `Case Study` 筛选可比案例。对照 `Noise Level/SNR` 和不确定性相关列，最后阅读 `Model Metrics` 与 `Note`。实验管网和现场系统的用水波动不同，即使指标名称相同，数值也可能无法直接比较。

综述按 PRISMA 流程检索 Web of Science 核心合集和 Scopus，覆盖 2015 年 1 月至 2026 年 5 月，并追踪前后向引文。**179 是综述纳入的文献数**，各表行数不能直接相加作为论文数。这里提供文献整理表，未包含管网原始监测序列。

## 引用 · Citation

**Cheng, S.**, & Louati, M. (in press). AI-based leak detection in water distribution systems: A review of challenges and future directions. Journal of Pipeline Systems Engineering and Practice. [DOI 10.1061/JPSEA2/PSENG-2298](https://doi.org/10.1061/JPSEA2/PSENG-2298) · [中文研究介绍](https://chengshu228.github.io/papers/review/)

## English guide

The eight Excel workbooks accompany a review of 179 peer-reviewed studies. To compare two pressure-based detectors, start with [S4 for CNNs](Table%20S4.%20CNN.xlsx) or [S5 for recurrent models](Table%20S5.%20RNN.xlsx).

1. Match the `Task` and `Sensor` fields. Locating a leak and detecting its presence answer different questions.
2. Compare `Data`, `Case Study` and `Noise Level/SNR` before reading `Model Metrics`. Check `Note` for qualifications.
3. For transfer between networks, open [S8](Table%20S8.%20Transfer%20Learning.xlsx) and identify the source and target domains.

Cite the review above and identify the table you used. The review count refers to unique studies. Workbook rows can represent multiple settings from one study. Raw pressure and flow traces are outside this archive.
