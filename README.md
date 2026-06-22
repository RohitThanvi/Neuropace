# NeuroPace Worker

<p align="center">
  <img src="https://img.shields.io/badge/Platform-Edge%20AI-1B3A6B?style=for-the-badge" alt="Platform">
  <img src="https://img.shields.io/badge/Accuracy-93.0%25-success?style=for-the-badge" alt="Accuracy">
  <img src="https://img.shields.io/badge/ROC--AUC-0.950-blueviolet?style=for-the-badge" alt="ROC-AUC">
</p>

---

## Technical Overview

NeuroPace Worker is an on-device, real-time edge system designed to predict the Cognitive Load Index (CLI) and mitigate acute workplace accidents resulting from undetected cognitive fatigue. By combining peripheral autonomic signals with central nervous system metrics, the platform operates entirely local to the wearable hardware, bypassing cloud reliance in radio-frequency (RF)-noisy industrial and clinical environments.

---

## Core System Architecture

### 1. Parallel Multi-Branch Late Fusion (TCAN-v4)
Physiological signals operate across distinct biological time scales and physical domains. Rather than implementing early feature flattening which corrupts cross-signal relationships, the network treats cardiorespiratory, electrodermal, and thermal signal pathways in independent processing tracks.
* **Temporal Tracking:** Each pathway utilizes 1D causal convolutions with exponentially dilated filters (dilation factors: $1, 2, 4, 8$) to preserve strict chronological context.
* **Cross-Signal Attention:** Disjointed feature maps are dynamically fused via a 4-head cross-signal attention layer to capture simultaneous multi-modal indicators (e.g., sympathetic surges paired with cardiorespiratory variance).
* **Hardware Plug-and-Play:** This parallel structure isolates peripheral noise, providing a native, clean integration layer for the proposed 2-channel dry behind-the-ear EEG clip during bench testing.

### 2. Causal Baseline-Anchored Calibration
To resolve look-ahead bias (data leakage) common in global signal scaling architectures, the system enforces a strict causal normalization filter.
* **Anchor Protocol:** The network isolates the initial 5 minutes (300 seconds) of a subject’s resting-state baseline to extract subject-specific reference parameters ($\mu$ and $\sigma$).
* **Streaming Validity:** All subsequent real-time feature windows are evaluated solely as statistical deviations from this initial anchor state, ensuring mathematical validity for streaming deployment in the field.

### 3. Computational Optimization
* **Event-Driven Tokenizer:** A sparse tokenization layer emits a computational token only when a feature deviates by more than $0.5\sigma$ from its 30-second rolling mean, cutting on-device compute overhead by 60–70%.
* **Post-Training Quantization (PTQ):** The model graph is compressed into an 8-bit integer (INT8) representation, shrinking memory consumption for real-time edge execution on ARM Cortex microarchitectures while retaining 99.1% of baseline AUC performance.

---

## Validation Performance Metrics

The system was evaluated using Leave-One-Subject-Out (LOSO) cross-validation across 15 operational participant tracks to simulate performance on entirely unseen subjects.

| Pipeline Setup & Model Configuration | Target Accuracy | Mean F1-Score | ROC-AUC |
| :--- | :---: | :---: | :---: |
| Schmidt et al. (2018) – Wrist Baseline | 88.33% | 85.00% | 0.852 |
| Schmidt et al. (2018) – Chest Strap (ECG/RESP) | **93.12%** | **91.47%** | **0.925** |
| **NeuroPace Worker (TCAN-v4 Late Fusion Edge)** | **93.00% ($\pm$0.10)** | **0.903 ($\pm$0.14)** | **0.950 ($\pm$0.11)** |

> **The Artifact Paradox:** While standard textbooks assume heart rate variability metrics drop under acute stress, the WESAD protocol utilizes the Trier Social Stress Test (TSST), introducing vocal and speech mechanics. Speech-Induced Sinus Arrhythmia and vocal high-frequency resonance shifts mathematically alter cardiorespiratory wave dynamics. The TCAN-v4 architecture successfully handles this noise by mapping the cardiovascular fluctuations contextually alongside continuous, unpolluted sympathetic surges from the electrodermal branch.

---

## Strategic Roadmap

### 1. Sensor Transduction Mapping
Moving from medical-grade references (Empatica E4) to low-power consumer hardware (Muse 2 EEG and Grove GSR) introduces high skin-electrode impedance and motion noise floors. A shallow neural mapping framework—the **Sensor Transduction Calibration Layer**—is being trained on comparative Bland-Altman distributions to map high-impedance inputs directly into clean, normalized feature boundaries.

### 2. Intervention Cascades
When the personalized CLI threshold drops past safe operating bounds, the edge runtime coordinates an automated 3-tier safety alert response:
* **Tier 1:** Localized wrist/finger-ring haptic warning.
* **Tier 2:** Integration-ready auxiliary safety harness pulse.
* **Tier 3:** Low-bandwidth supervisor mobile dashboard alert.
