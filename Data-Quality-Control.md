### Introduction

The PPG-NIBE dataset has been curated with strict quality control procedures, including inclusion/exclusion criteria, waveform validation, temporal alignment checks, and standardized storage. Only high-quality, time-matched PPG and clinical data are included, ensuring the dataset is reliable and ready for analysis.


##
### Data Selection Scheme
For each case the following data was chosen based on relevancy to PPG-based NIBE.

| Data Element         | Description                                                                                                                         | Purpose / Rationale                                                                                                   | VitalDB Source                    |
|----------------------|-------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------|---------------------------|
| Case ID              | Unique VitalDB random surgery case identifier (caseid; 1–6,388).                                                                    | Enables unambiguous identification of each case and ensures correct matching across data sources.                     | Clinical Information                  |
| Blood Glucose Level  | Invasively measured blood glucose level obtained via chemical blood test; includes timestamp of measurement.                      | Serves as ground-truth reference for model training and validation; timestamp enables precise temporal alignment.      | Laboratory Results  |
| Patient Demographics | Height, weight, age, sex, BMI, and diabetes diagnosis status.                                                                       | Demographic factors can influence PPG signals and have been shown to improve non-invasive blood glucose estimation in previous research [1, 2, 3].    | Clinical Information |
| PPG Waveform         | Photoplethysmography (PPG) waveform segment time-matched to the corresponding blood glucose measurement.                          | Provides the physiological signal input for analysis and modeling relative to glucose reference values.               | Waveform Data Track                  |
| Time        | Case recording endtime, operation start time, operation endtime.                          | Helpful for to ensure time-matching of vital signs.               | Clinical Information                 |

##

### References
[1] Lombardi, S., Bocchi, L., and Francia, P. 2024. Photoplethysmography and artificial intelligence for blood glucose level estimation in diabetic patients: A scoping review. IEEE Access, 12, 178982–178996. doi: 10.1109/ACCESS.2024.3508467

[2] Young, L., Wang, D., and Gong, N. 2025. Low-cost wearable edge-AI device for diabetes management. Proceedings of the Great Lakes Symposium on VLSI (GLSVLSI ’25), 238–244. https://doi.org/10.1145/3716368.3735270

[3] Monte-Moreno, E. 2011. Non-invasive estimate of blood glucose and blood pressure from a photoplethysmograph by means of machine learning techniques. Artificial Intelligence in Medicine, 53(2), 127–138. https://doi.org/10.1016/j.artmed.2011.05.001