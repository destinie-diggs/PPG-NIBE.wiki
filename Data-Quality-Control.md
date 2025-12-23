### Introduction

The PPG-NIBE dataset has been curated with strict quality control procedures, including inclusion/exclusion criteria, waveform validation, temporal alignment checks, and standardized storage. Only high-quality, time-matched PPG and clinical data are included, ensuring the dataset is reliable and ready for analysis.


##
### Quality Control for the Curated Dataset
During the creation of this curated dataset, several quality control steps were applied to ensure the data are reliable, consistent, and ready for downstream analysis:
| QC Step                     | Purpose                                                                                   | Implementation                                                                                               |
|------------------------------|-------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------|
| Data Provenance              | Ensure data reliability and traceability                                                  | All data obtained from the published VitalDB dataset; each case identified by unique `caseid`.             |
| Inclusion Criteria           | Retain only relevant samples and features                                                | Samples included based on application-specific criteria; incomplete or irrelevant data excluded.            |
| Missing Data Handling        | Prevent incomplete data from biasing results                                             | Rows with missing PPG waveforms or blood glucose measurements were removed; timestamps verified for alignment. |
| Signal Quality               | Ensure physiological signals are valid and usable                                        | Waveform segments checked for expected length and numeric integrity; NaNs and artifacts removed.            |
| Temporal Alignment           | Match signals with reference measurements                                                | PPG waveforms time-matched to blood glucose measurement timestamps.                                         |
| Standardization & Organization | Facilitate reproducibility and programmatic access                                      | Consistent file naming (`row_<X>_case_<Y>ppg.csv`) and directory structure enforced.                        |
| Validation Checks            | Verify completeness and detect processing errors                                         | Scripts confirm expected rows exist; summary statistics generated for discarded and valid samples.         |
| Documentation & Transparency | Allow users to understand and reproduce the dataset                                      | All preprocessing and QC steps documented; scripts provided for reproducing the curated dataset.          |


##

### References
[1] Lombardi, S., Bocchi, L., and Francia, P. 2024. Photoplethysmography and artificial intelligence for blood glucose level estimation in diabetic patients: A scoping review. IEEE Access, 12, 178982–178996. doi: 10.1109/ACCESS.2024.3508467

[2] Young, L., Wang, D., and Gong, N. 2025. Low-cost wearable edge-AI device for diabetes management. Proceedings of the Great Lakes Symposium on VLSI (GLSVLSI ’25), 238–244. https://doi.org/10.1145/3716368.3735270

[3] Monte-Moreno, E. 2011. Non-invasive estimate of blood glucose and blood pressure from a photoplethysmograph by means of machine learning techniques. Artificial Intelligence in Medicine, 53(2), 127–138. https://doi.org/10.1016/j.artmed.2011.05.001