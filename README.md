# Hi, I'm Yug

Final-year B.Tech student in Chemical Engineering (minor in Computer Science and Engineering) at **IIT Gandhinagar**, joining **Atlas Copco as a Data Scientist**.

I work on applied machine learning and data science: computer vision, forecasting, causal inference and geometric deep learning. I like projects where the result has to be checked against something real, so each one below ships with its own checks: tests, baselines or robustness analysis.

## Featured projects

### [Dropwise Condensation](https://github.com/Yugverma17/Dropwise-Condensation)
Measures the heat transfer rate of a condensing surface from ordinary video. YOLOv8s finds the droplets, a tracker follows the falling ones, and SAM gives pixel-accurate radii that become mass flow and then watts.
- **1.48 W (+/- 0.1)** estimated from video; detector reaches **0.912 mAP@0.5** on videos it never saw in training
- Sensitivity analysis showing frame rate is the one input that matters
- `PyTorch` `YOLOv8` `SAM` `OpenCV` `CVAT`

### [Pandemic Data Science](https://github.com/Yugverma17/Pandemic-Data-Science)
Four questions about COVID-19 data over 395,311 country-days: reporting forensics, probabilistic forecasting, causal analysis and hospital capacity.
- The standard z-score anomaly detector gets about **1%** of its flags right
- Renewal-model forecasts beat a persistence baseline by **23%** (Weighted Interval Score, 7 days)
- ICU demand model validated at **r = 0.94**, giving about **13 days** of warning
- `Python` `statsmodels` `double ML` `101 tests` `CI`

### [Point Cloud Denoising with Geometry-Aware Attention](https://github.com/Yugverma17/3D-point-cloud-denoising)
Patch-based denoiser that aligns each neighbourhood with PCA, then combines EdgeConv descriptors with transformer attention biased by real 3D offsets.
- Up to **86% lower Chamfer distance** than the noisy input, benchmarked on the PU-Net protocol
- Two silent bugs found and fixed, each now covered by a regression test (**38 tests**)
- `PyTorch` `EdgeConv` `Transformers`

### [Impact of Marketing Events on Stock Returns](https://github.com/Yugverma17/Impact-of-Marketing-Events-on-Stock-Returns)
Event study on 30 Indian listed firms. An automated pipeline turns **42,026** news articles into a census of **1,061** marketing events, then estimates abnormal returns against NIFTY 500 and sector indices.
- Recognition and award events show **+1.65%** CAR[-5,+5] (p = 0.037), robust to BMP and bootstrap tests
- `Python` `pandas` `statsmodels` `NLP`

## Tech

Python, SQL, C++, C, PyTorch, Docker, Kubernetes, AWS, Git, Tableau

## Contact

[LinkedIn](https://www.linkedin.com/in/yug-verma-1930a928a/)
