# Biopharma-Anomaly-Robustness

**Robustness Evaluation of Anomaly Detection Models under Changing Data Environments in Biopharmaceutical Manufacturing**

바이오의약품 제조공정의 데이터 환경 변화에 따른 이상탐지 모델의 강건성 평가

An undergraduate research project comparing PCA-MSPC and Isolation Forest using AI-mAb bioprocess simulation and exploratory analysis of experimental mRNA manufacturing data.

## 1. Research Background and Objective

Biopharmaceutical manufacturing involves complex interactions among process variables, including temperature, pH, dissolved oxygen, and nutrient supply.

Changes in raw materials, manufacturing conditions, and sensor data quality may reduce the reliability of anomaly detection models trained under specific operating conditions.

This study investigates whether anomaly detection models remain reliable under changing process and measurement environments.

The main objectives are to:

- Evaluate model robustness against raw material variability, missing sensor data, and increased noise.
- Compare the alarm characteristics of PCA-MSPC and Isolation Forest.
- Assess the effects and trade-offs of modified preprocessing and alarm threshold recalibration.
- Explore the stability of fault-related variable contributions under sensor outages.
- Investigate the applicability of the analytical framework to experimental mRNA manufacturing data.

## 2. Data Sources

### AI-mAb Bioprocess Simulation

- Simulator: AI-mAb Bioprocess Simulator (v0.4.0-alpha, build 78)
- Manufacturing process: CHO cell-based monoclonal antibody (mAb) production
- Baseline dataset: 260 batches
- Normal batches: 200
- Fault-assigned batches: 60
- Culture duration: 14 days
- Sampling interval: 1 hour
- Observations per batch: 337 time points
- Model inputs: 9 online sensor variables

Three simulated fault categories were evaluated:

1. Temperature Drift
2. Missed Feed (Day 7)
3. Bad Media Lot

Each fault category contained 20 batches.

Source: https://ai-mab.org/

### Experimental mRNA Manufacturing Data

Publicly available in vitro transcription (IVT) data from Ahmed et al. (2026) were used for exploratory cross-modality analysis.

- RNA constructs: eGFP and CSP
- Buffer conditions: HEPES and TRIS
- Manufacturing conditions: 4
- Observation period: 120 minutes
- Sampling interval: 30 seconds
- Model inputs: pH and temperature

Original publication: https://doi.org/10.1039/D5DD00417A

Dataset: https://zenodo.org/records/19629300

## 3. Analytical Framework

### Anomaly Detection Models

| Model | Method |
|---|---|
| PCA-MSPC | Principal Component Analysis-based Multivariate Statistical Process Control |
| Isolation Forest | Unsupervised anomaly detection based on random partitioning |

The baseline models were trained exclusively on normal batches.

Time-specific normal reference subtraction and standardization were applied before model training.

Normal batches were divided into training, validation, and test sets containing 120, 40, and 40 batches, respectively. All 60 fault-assigned batches were reserved for evaluation.

Alarm thresholds were calibrated using normal validation batches, with a target batch-level false alarm rate of 5% and a three-consecutive-hour alarm rule.

### Experimental Design

| Experiment | Objective | Evaluation condition |
|---|---|---|
| Exp. 1 | Baseline evaluation | Reference manufacturing environment |
| Exp. 2 | Process variability | Raw material variation OFF vs. ON |
| Exp. 3 | Data availability | Scattered dropout and consecutive sensor outages |
| Exp. 4 | Unseen noise environment | Simulator noise level 1.0× vs. 2.0× |
| Exp. 5 | Robustness improvement | Modified preprocessing and threshold recalibration |
| Exp. 6 | Cross-modality extension | Experimental mRNA IVT data |
| Supplementary RCA | Variable contribution analysis | Temperature Drift batches under 48-hour sensor outages |

The baseline models and alarm thresholds were frozen for Experiments 2–4. Experiment 5 retained the trained models while recalibrating the alarm thresholds. Experiment 6 used separately trained models for mRNA data.

### Evaluation Metrics

- **False Alarm Rate (FAR):** Percentage of normal batches with at least one alarm.
- **Any-alert Rate:** Percentage of fault-assigned batches with at least one alarm during the entire batch period.
- **Relative Variable Contribution:** Contribution of individual process variables to the composite PCA-MSPC anomaly score.
- **Mean Absolute Score Change:** Sensitivity of normalized anomaly scores to data perturbations in the mRNA analysis.

Fault-batch any-alert rates should not be interpreted as verified post-onset fault detection rates.

## 4. Key Findings

### Robustness under Changing Data Environments

| Evaluation condition | PCA-MSPC FAR | Isolation Forest FAR |
|---|---:|---:|
| Baseline | 10.0% | 7.5% |
| Raw material variation ON | 13.0% | 16.5% |
| Scattered dropout 20% | 14.2% | 8.3% |
| 48-hour sensor outage | 30.0% | 6.7% |
| Noise 2.0× | 100.0% | 70.0% |

Missingness results represent means across three repeated missingness realizations.

PCA-MSPC showed greater alarm sensitivity to prolonged sensor outages, while both models exhibited substantially increased false alarm rates under higher simulator noise levels.

### Robustness Improvement

The modified preprocessing pipeline combined:

1. Forward fill limited to six hours.
2. Missing-value replacement using time-specific normal training references.
3. A three-hour causal rolling median filter.

Alarm thresholds were subsequently recalibrated using normal validation data.

| PCA-MSPC evaluation condition | Original FAR | Modified FAR |
|---|---:|---:|
| 48-hour sensor outage | 30.0% | 9.2% |
| Noise 2.0× | 100.0% | 67.5% |

Although the modified method reduced false alarms in PCA-MSPC, it also reduced alarm occurrence in some fault categories. Isolation Forest exhibited increased false alarm rates under certain missingness conditions.

These findings highlight the trade-off between reducing unnecessary alarms and preserving fault-related information.

### Supplementary Root Cause Analysis (RCA)

An exploratory PCA-based variable contribution analysis was performed using 20 Temperature Drift batches and three missingness realizations, resulting in 60 paired analysis windows.

The proportion of windows in which the temperature variable ranked among the five largest contributors decreased from 98.3% to 83.3% after sensor outages were applied.

Variable contributions indicate mathematical contributions to anomaly scores rather than verified causal root causes.

### Cross-Modality Extension

The analytical framework was applied to experimental mRNA IVT data using Leave-One-Condition-Out (LOCO) evaluation.

Changes in manufacturing conditions, missingness, and added measurement noise influenced normalized anomaly scores.

This analysis demonstrates the exploratory applicability of the framework beyond mAb manufacturing, rather than validated fault detection performance or direct transfer of trained model parameters.

## 5. Reproducibility

The study preserves the following research artifacts:

- Jupyter notebooks for Experiments 1–6 and supplementary RCA
- Simulation manifests and experimental configuration files
- Batch-level dataset split records
- Fixed random seeds
- Frozen baseline models and alarm thresholds
- Experimental result tables and visualization outputs

### Software Environment

- Python
- Jupyter Notebook
- NumPy
- pandas
- scikit-learn
- Matplotlib
- joblib
- openpyxl

### Recommended Execution Order

1. Obtain the required AI-mAb simulation datasets and experimental mRNA dataset.
2. Configure the input data paths in the analysis notebooks.
3. Run Experiment 1 to establish the baseline models and alarm thresholds.
4. Run Experiments 2–5 using the corresponding datasets and saved baseline model.
5. Run Experiment 6 using the experimental mRNA IVT dataset.
6. Run supplementary RCA using the baseline model, batch split records, and Experiment 3 results.

Large raw datasets may require separate acquisition. Exact reproduction requires matching input datasets, simulator settings, random seeds, and compatible software versions.

## 6. Limitations

- The primary mAb analysis relies on simulated rather than commercial manufacturing data.
- Exact fault onset times were not fully available, preventing verified post-onset detection rate and detection delay evaluation.
- Raw material variation and noise experiments used independently generated simulation cohorts.
- Missingness repetitions represent different masks applied to the same batches rather than independent manufacturing replicates.
- The effects of individual preprocessing components and threshold recalibration were not isolated.
- Experimental mRNA data contained only four manufacturing conditions and lacked verified normal/fault labels.
- Variable contribution rankings do not establish causal root causes.

## 7. Industrial Implications

The findings suggest that reliable data-driven biopharmaceutical manufacturing requires more than satisfactory model performance under baseline conditions.

Robustness evaluation should account for expected process variability, sensor data quality, and changes in operating environments.

Potential applications include:

- Process Analytical Technology (PAT)
- Manufacturing Science and Technology (MSAT)
- Technology transfer and scale-up
- Process monitoring and deviation investigation
- Digital twin-based manufacturing analytics

The proposed framework is intended as an exploratory foundation for further validation using real manufacturing data.

## 8. Research Contribution and AI Disclosure

The project focuses on experimental design, simulation-based evaluation, comparative statistical and machine learning analysis, data quality assessment, and interpretation of model robustness in biopharmaceutical manufacturing.

Generative AI was used to assist with coding, debugging, visualization, literature review, interpretation review, and manuscript preparation. AI-assisted work is distinguished from original research contributions, and final research claims remain the responsibility of the author.

## 9. References

1. FDA. (2004). PAT — A Framework for Innovative Pharmaceutical Development, Manufacturing, and Quality Assurance.
2. ICH. Q8(R2): Pharmaceutical Development.
3. Nomikos, P., & MacGregor, J. F. (1995). Multivariate SPC charts for monitoring batch processes. Technometrics. https://doi.org/10.1080/00401706.1995.10485888
4. Liu, F. T., Ting, K. M., & Zhou, Z.-H. (2008). Isolation Forest. IEEE International Conference on Data Mining. https://doi.org/10.1109/ICDM.2008.17
5. AI-mAb Bioprocess Simulator. https://ai-mab.org/
6. Ahmed et al. (2026). Digital Discovery. https://doi.org/10.1039/D5DD00417A
7. Ahmed et al. (2026). Experimental IVT dataset. Zenodo. https://zenodo.org/records/19629300
8. Fulber et al. (2026). Biotechnology and Bioengineering. https://doi.org/10.1002/bit.70196

## 10. Project Information

**Research fields:** Biopharmaceutical Manufacturing, Biomedical Engineering, Applied Statistics, Machine Learning, and Process Monitoring

**Keywords:** PCA-MSPC, Isolation Forest, Anomaly Detection, Robustness, AI-mAb, mRNA, PAT, MSAT, Root Cause Analysis

This repository is intended for academic research, reproducibility, and educational purposes. Third-party datasets and software remain subject to their respective usage conditions.
