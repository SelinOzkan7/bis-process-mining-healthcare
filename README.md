# Process Mining in Healthcare: Brazilian Emergency Patient Treatment Analysis

An end-to-end Process Mining and Predictive Process Monitoring project analyzing clinical patient journeys in a Brazilian emergency department using the **UpFLux** healthcare event log. Developed as part of the **Business Information Systems** course at **Università degli Studi di Milano (UniMi)**.

---

## Project Overview

Emergency department workflows involve complex, high-variability clinical pathways where delays and process deviations directly impact patient safety and operational efficiency. This project applies process mining techniques to real-world Brazilian emergency healthcare event logs to uncover process bottlenecks, evaluate clinical guideline compliance, and predict adverse patient outcomes early in the treatment lifecycle.

### Key Objectives & Methodology

1. **Event Log Preprocessing & Timestamp Imputation**
   * Cleaned and structured raw healthcare event logs, resolving incomplete lifecycle records via systematic timestamp imputation.
2. **Control-Flow Discovery & Variant Analysis**
   * Extracted dominant clinical trajectories and variant distributions across patient admissions, identifying diagnostic bottlenecks and prolonged Length-of-Stay (LoS) patterns.
3. **Comparative Cohort Analysis**
   * Evaluated operational throughput, treatment pathways, and readmission risks across three high-impact clinical cohorts: **Influenza**, **Renal Colic**, and **Chest Pain**.
4. **Declarative Conformance Checking**
   * Verified clinical protocol adherence and detected process deviations using **Linear Temporal Logic (LTL)** declarative constraints.
5. **Early-Prefix Predictive Process Monitoring ($k = 4$)**
   * Built an early-prefix predictive model using multi-perspective trace encoding at prefix length $k = 4$ to flag high-risk outliers and prolonged stay cases early in the patient journey.
6. **Evidence-Based Process Redesign**
   * Formulated actionable workflow redesign recommendations aimed at reducing diagnostic delays, mitigating readmission risks, and improving emergency department throughput.

---

## Repository Contents

* **`Brazilian_Healthcare_Process_Mining_Notebook.ipynb`** — Complete Python implementation covering log preprocessing, timestamp imputation, process discovery, variant/cohort analysis, LTL conformance checking, and $k=4$ prefix predictive modeling.
* **`Brazilian_HR_Patient_Treatment_Report_30_11.pdf`** — Comprehensive technical report detailing the methodology, statistical cohort comparisons, conformance results, predictive evaluation, and process redesign proposals.
* **`Brazilian_HR_Patient_Treatment_Presentation_30_11.pdf`** — Executive slide deck summarizing key analytical findings, process visualizations, and operational recommendations.

*(Note: Update the exact file extensions/names above if your uploaded files include additional version suffixes.)*

---

## Getting Started

### Prerequisites

* Python 3.9+
* Jupyter Notebook or Google Colab
* Core libraries: `pm4py`, `pandas`, `numpy`, `scikit-learn`, `matplotlib`, `seaborn`

### Running the Analysis

1. Clone this repository:
   ```bash
   git clone [https://github.com/SelinOzkan7/bis-process-mining-healthcare.git](https://github.com/SelinOzkan7/bis-process-mining-healthcare.git)
   cd bis-process-mining-healthcare
Open Brazilian_Healthcare_Process_Mining_Notebook.ipynb in Jupyter Notebook or Google Colab.

Place the UpFLux Brazilian Healthcare event log dataset in the expected data path and run the cells sequentially.

Author
Selin Ozkan - V13840 — Exchange Student in Computer Science, Università degli Studi di Milano (Home Institution: Hacettepe University, Computer Engineering)


---
