<center># A Machine Learning Framework for Measles Detection and Localized Outbreak Risk Prediction in Bangladesh</center>
## System Architecture

<p align="center">
  <img src="Workflow2.jpg" alt="System Architecture" width="400">
</p>


[![Domain](https://img.shields.io/badge/Domain-Public%20Health%20%26%20Epidemiology-orange)](#overview)
[![Focus](https://img.shields.io/badge/Focus-Point--of--Care%20Screening%20%26%20Outbreak%20Risk-blue)](#novelty--contributions)
[![Explainability](https://img.shields.io/badge/Explainability-SHAP-green)](#key-results)

## Overview

In high-density and resource-constrained settings across Bangladesh, delays in central laboratory confirmation (RT-PCR and IgM serology) can slow frontline measles containment. This work introduces a non-invasive, point-of-care machine learning framework that provides immediate measles case screening and localized outbreak risk estimation using routinely collected surveillance data—supporting timely contact tracing and targeted ring vaccination within 24 hours.

> **Note:** This repository provides a public overview and experimental summary of the research. Source code, private datasets, and internal pipelines are not publicly distributed.

---

## Novelty & Contributions

- **Bangladesh-Specific Surveillance Modeling:** Addresses the lack of localized ML-based measles surveillance frameworks tailored to Bangladesh's administrative hierarchy, vaccination schedule, and epidemiological dynamics.
- **Dual-Level Risk Assessment:** Bridges individual clinical triage (case-level screening at initial presentation) and spatial public health surveillance (unit-week outbreak risk estimation across 461 Upazila/Municipality/City Corporation units).
- **Pre-Laboratory Point-of-Care Readiness:** Designed strictly around routine intake indicators—avoiding reliance on delayed laboratory or post-diagnosis records so predictions are actionable at the time of clinic presentation.
- **Interpretable Frontline Decision Support:** Integrates explainable AI (SHAP) to surface key epidemiological, immunization, and symptom-duration drivers behind risk predictions rather than outputting opaque scores.

---

## Key Results

### 1. Case-Level Measles Screening (Unseen Test Set)

| Metric | Result |
| :--- | :---: |
| **ROC-AUC** | **0.8489** |
| **PR-AUC** | **0.9024** |
| **Accuracy** | **0.7928** |
| **Sensitivity (Recall)** | **0.8830** |
| **Specificity** | **0.6269** |
| **Precision** | **0.8132** |
| **F1-Score** | **0.8467** |
| **MCC** | **0.5332** |
| **Brier Score** | **0.1474** |

### 2. Localized Outbreak Risk Estimation (`UPZMUNCC` Administrative Level)

Evaluated across **461 administrative units** (`10,142` unit-week observations; `7.3%` outbreak prevalence):

| Metric | Result |
| :--- | :---: |
| **OOF ROC-AUC** | **0.8956** |
| **OOF PR-AUC** | **0.5175** |
| **OOF Accuracy** | **0.9268** |
| **Sensitivity** | **0.4980** |
| **Specificity** | **0.9607** |
| **F1-Score** | **0.4993** |
| **MCC** | **0.4599** |

### 3. Primary Risk Drivers

Explainability analysis identified **epidemiological timing**, **measles vaccination dose history**, **patient age**, **fever duration**, and **geographic context** as the strongest contributors to predicted risk.

---

## Authors

- **Tahmid Tamjid Turag** — Department of Computer Science, American International University-Bangladesh (AIUB) (`23-50625-1@student.aiub.edu`)
- **Md. Uswataul Hasan Nibir** — Department of Computer Science, American International University-Bangladesh (AIUB) (`23-50638-1@student.aiub.edu`)

---

## Citation

```bibtex
@inproceedings{turag2026measles,
  title={A Machine Learning Framework for Measles Detection and Localized Outbreak Risk Prediction in Bangladesh},
  author={Turag, Tahmid Tamjid and Nibir, Md. Uswataul Hasan},
  institution={American International University-Bangladesh (AIUB)},
  year={2026}
}
