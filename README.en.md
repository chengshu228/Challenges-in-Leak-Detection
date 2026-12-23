[简体中文](https://github.com/chengshu228/Challenges-in-Leak-Detection/blob/main/README.md)　|　[**English**](https://github.com/chengshu228/Challenges-in-Leak-Detection/blob/main/README.en.md)

# AI-based leak detection in water distribution systems

**Eight supplementary workbooks index 179 peer-reviewed studies by learning method.** To decide whether two reported scores are comparable, first check what the models predict, what the sensors measure and how the data were collected.

[Review and findings](https://chengshu228.github.io/en/papers/review/) · [Paper DOI](https://doi.org/10.1061/JPSEA2/PSENG-2298) · [Download all tables](https://github.com/chengshu228/Challenges-in-Leak-Detection/archive/refs/heads/main.zip)

## Choose a workbook

| Excel file | Method | What to look for |
| --- | --- | --- |
| [S1 · SVM](Table%20S1.%20SVM.xlsx) | Support vector machines | Which features distinguish leaks from normal operation? |
| [S2 · Tree Models](Table%20S2.%20Tree%20Models.xlsx) | Tree-based models | How does sensor or feature selection affect classification? |
| [S3 · ANN](Table%20S3.%20ANN.xlsx) | Artificial neural networks | Which measurements enter the network? |
| [S4 · CNN](Table%20S4.%20CNN.xlsx) | Convolutional neural networks | How are signals arranged to expose local patterns? |
| [S5 · RNN](Table%20S5.%20RNN.xlsx) | Recurrent neural networks | How does the model use changes in pressure and flow over time? |
| [S6 · GNN](Table%20S6.%20GNN.xlsx) | Graph neural networks | How do topology and sensor locations enter the model? |
| [S7 · PINN](Table%20S7.%20PINN.xlsx) | Physics-informed neural networks | Which hydraulic constraints guide learning? |
| [S8 · Transfer Learning](Table%20S8.%20Transfer%20Learning.xlsx) | Transfer learning | How do the source and target networks, samples and operating conditions differ? |

## Compare two studies

For pressure-based detection, start with S4 or S5. Use `Task` to separate leak detection from localization. Match `Sensor`, `Data` and `Case Study`, then check `Noise Level/SNR` and the uncertainty fields before reading `Model Metrics` and `Note`. Demand fluctuations can differ sharply between a laboratory rig and a working network.

The review followed PRISMA and searched the Web of Science Core Collection and Scopus from January 2015 through May 2026, with backward and forward citation tracking. **179 counts unique papers.** A single study may contribute several rows. The workbooks summarize the literature and exclude raw pressure and flow traces.

When citing a comparison, identify the workbook alongside the review.

## Citation

**Cheng, S.**, & Louati, M. (in press). AI-based leak detection in water distribution systems: A review of challenges and future directions. Journal of Pipeline Systems Engineering and Practice. [DOI 10.1061/JPSEA2/PSENG-2298](https://doi.org/10.1061/JPSEA2/PSENG-2298) · [Research summary](https://chengshu228.github.io/en/papers/review/)
