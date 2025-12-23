## Introduction
The PPG-NIBE dataset has been curated with strict quality control procedures, including inclusion/exclusion criteria, waveform validation, temporal alignment checks, and standardized storage. 

Only high-quality, time-matched PPG and clinical data are included, ensuring the dataset is reliable and ready for analysis.

## Quality Control Assurances
The following quality control (QC) steps were applied to ensure the curated dataset is reliable, consistent, and reproducible.

| Data Provenance | Inclusion Criteria | Missing Data Handling | Signal Quality | Temporal Alignment | Standardization & Organization | Validation Checks | Documentation & Transparency |
|-----------------|-----------------|--------------------|---------------|-----------------|------------------------------|-----------------|-----------------------------|
| **Purpose:** Ensure data reliability and traceability.<br>**Implementation:** All data were obtained from the published VitalDB dataset. Each case is identified by a unique `caseid` to guarantee correct matching across data sources. | **Purpose:** Retain only samples and features relevant to the application.<br>**Implementation:** Samples were included based on application-specific criteria. Incomplete or irrelevant data were excluded. | **Purpose:** Prevent incomplete data from biasing results.<br>**Implementation:** Cases with missing PPG waveform data or missing blood glucose measurements were removed. Timestamps were verified to ensure proper temporal alignment. | **Purpose:** Ensure physiological signals are valid and usable.<br>**Implementation:** Waveform segments were checked for expected length and numeric integrity. Any segments containing NaNs or obvious artifacts were removed. | **Purpose:** Match physiological signals with reference measurements.<br>**Implementation:** PPG waveforms were time-matched to corresponding blood glucose measurement timestamps. | **Purpose:** Facilitate reproducibility and programmatic access.<br>**Implementation:** Consistent file naming (`row_<X>_case_<Y>ppg.csv`) and directory structure were enforced. | **Purpose:** Verify completeness and detect processing errors.<br>**Implementation:** Automated scripts confirm that all expected rows exist. Summary statistics of valid and discarded samples were generated for transparency. | **Purpose:** Allow users to understand and reproduce the dataset.<br>**Implementation:** All preprocessing and QC steps are fully documented in this repository. Scripts are provided to reproduce the curated dataset from the raw data. |


### 1. **Data Provenance**
- **Purpose:** Ensure data reliability and traceability.  
- **Implementation:**  
  - All data were obtained from the published VitalDB dataset.  
  - Each case is identified by a unique caseid to guarantee correct matching across data sources.

##

### 2. **Inclusion Criteria**
- **Purpose:** Retain only samples and features relevant to the application.  
- **Implementation:**  
  - Samples were included based on application-specific criteria.  
  - Incomplete or irrelevant data were excluded.

##

### 3. **Missing Data Handling**
- **Purpose:** Prevent incomplete data from biasing results.  
- **Implementation:**  
  - Cases with missing PPG waveform data or missing blood glucose measurements were removed.  
  - Timestamps were verified to ensure proper temporal alignment.

##

### 4. **Signal Quality**
- **Purpose:** Ensure physiological signals are valid and usable.  
- **Implementation:**  
  - Waveform segments were checked for expected length and numeric integrity.  
  - Any segments containing NaNs or obvious artifacts were removed.

##

### 5. **Temporal Alignment**
- **Purpose:** Match physiological signals with reference measurements.  
- **Implementation:**  
  - PPG waveforms were time-matched to corresponding blood glucose measurement timestamps.

##

### 6. **Standardization & Organization**
- **Purpose:** Facilitate reproducibility and programmatic access.  
- **Implementation:**  
  - Consistent file naming (`row_<X>_case_<Y>ppg.csv`) and directory structure were enforced.

##

### 7. **Validation Checks**
- **Purpose:** Verify completeness and detect processing errors.  
- **Implementation:**  
  - Automated scripts confirm that all expected rows exist.  
  - Summary statistics of valid and discarded samples were generated for transparency.

##

### 8. **Documentation & Transparency**
- **Purpose:** Allow users to understand and reproduce the dataset.  
- **Implementation:**  
  - All preprocessing and QC steps are fully documented in this repository.  
  - Scripts are provided to reproduce the curated dataset from the raw data.

##

### References
[1] Lombardi, S., Bocchi, L., and Francia, P. 2024. Photoplethysmography and artificial intelligence for blood glucose level estimation in diabetic patients: A scoping review. IEEE Access, 12, 178982–178996. doi: 10.1109/ACCESS.2024.3508467

[2] Young, L., Wang, D., and Gong, N. 2025. Low-cost wearable edge-AI device for diabetes management. Proceedings of the Great Lakes Symposium on VLSI (GLSVLSI ’25), 238–244. https://doi.org/10.1145/3716368.3735270

[3] Monte-Moreno, E. 2011. Non-invasive estimate of blood glucose and blood pressure from a photoplethysmograph by means of machine learning techniques. Artificial Intelligence in Medicine, 53(2), 127–138. https://doi.org/10.1016/j.artmed.2011.05.001