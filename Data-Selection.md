### Introduction

For the curation of the PPG-NIBE dataset, an application-specific data selection and curation process was employed to construct a focused sub-dataset from the original VitalDB Dataset. Features were selected based on domain relevance, signal availability, and data quality, with explicit inclusion and exclusion criteria applied to ensure consistency and reproducibility.


##
### Selected Data
For each case the following data was chosen based on relevancy to PPG-based NIBE.

| Data Element         | Description                                                                                                                         | Purpose / Rationale                                                                                                   | VitalDB Source                    |
|----------------------|-------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------|---------------------------|
| Case ID              | Unique VitalDB random surgery case identifier (caseid; 1–6,388).                                                                    | Enables unambiguous identification of each case and ensures correct matching across data sources.                     | Clinical Information                  |
| Blood Glucose Level  | Invasively measured blood glucose level obtained via chemical blood test; includes timestamp of measurement.                      | Serves as ground-truth reference for model training and validation; timestamp enables precise temporal alignment.      | Laboratory Results  |
| Patient Demographics | Height, weight, age, sex, BMI, and diabetes diagnosis status.                                                                       | Demographic factors can influence PPG signals and have been shown to improve non-invasive blood glucose estimation in previous research [1, 2, 3].    | Clinical Information |
| PPG Waveform         | Photoplethysmography (PPG) waveform segment time-matched to the corresponding blood glucose measurement.                          | Provides the physiological signal input for analysis and modeling relative to glucose reference values.               | Waveform Data Track                  |
| Time        | Case recording endtime, operation start time, operation endtime.                          | Helpful for to ensure time-matching of vital signs.               | Clinical Information                 |

used for BG prediction also incorporate demographic information,
which plays a crucial role in model performance due to the broader
metabolic context of diabetes and its impact on an individual’s
blood

[1] Sara Lombardi, Leonardo Bocchi, and Piergiorgio Francia. 2024. Photoplethys- mography and artificial intelligence for blood glucose level estimation in diabetic patients: A scoping review. IEEE Access 12 (2024), 178982–178996.

[2] Luke Young, Danling Wang, and Na Gong. 2025. Low-Cost Wearable Edge-AI Device for Diabetes Management. In Proceedings of the Great Lakes Symposium on VLSI 2025 (GLSVLSI '25). Association for Computing Machinery, New York, NY, USA, 238–244. https://doi.org/10.1145/3716368.3735270

[3] Monte-Moreno E. Non-invasive estimate of blood glucose and blood pressure from a photoplethysmograph by means of machine learning techniques. Artif Intell Med. 2011 Oct;53(2):127-38. doi: 10.1016/j.artmed.2011.05.001. Epub 2011 Jun 22. PMID: 21696930.

### Time-matching
Among the parameters, “casestart” is the time the patient’s case file recording started, and the value is always “0”. All time-series data in the VitalDB dataset is anonymized in seconds using the casestart time as a reference point. 

##

### References
[1] Lee HC, Park Y, Yoon SB, Yang SM, Park D, Jung CW. VitalDB, a high-fidelity multi-parameter vital signs database in surgical patients. Sci Data. 2022 Jun 8;9(1):279. doi: 10.1038/s41597-022-01411-5. PMID: 35676300; PMCID: PMC9178032.