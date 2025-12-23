### Introduction

For the curation of the PPG-NIBE dataset, an application-specific data selection and curation process was employed to construct a focused sub-dataset from the original VitalDB Dataset. Features were selected based on domain relevance, signal availability, and data quality, with explicit inclusion and exclusion criteria applied to ensure consistency and reproducibility.


##
### Selected Data
For each case the following data was chosen based on relevancy to PPG-based NIBE.

| Data Element         | Description                                                                                                                         | Purpose / Rationale                                                                                                   | VitalDB Source                    |
|----------------------|-------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------|---------------------------|
| Case ID              | Unique VitalDB random surgery case identifier (caseid; 1–6,388).                                                                    | Enables unambiguous identification of each case and ensures correct matching across data sources.                     | Clinical Information                  |
| Blood Glucose Level  | Invasively measured blood glucose level obtained via chemical blood test; includes timestamp of measurement.                      | Serves as ground-truth reference for model training and validation; timestamp enables precise temporal alignment.      | Laboratory Results  |
| Patient Demographics | Height, weight, age, sex, BMI, and diabetes diagnosis status.                                                                       | Demographic factors can influence PPG signals and have been shown to improve non-invasive blood glucose estimation.    | Clinical Information |
| PPG Waveform         | Photoplethysmography (PPG) waveform segment time-matched to the corresponding blood glucose measurement.                          | Provides the physiological signal input for analysis and modeling relative to glucose reference values.               | Waveform Data Track                  |
| Time        | Case recording endtime, operation start time, operation endtime.                          | Helpful for to ensure time-matching of vital signs.               | Clinical Information                 |

### Time-matching
Among the parameters, “casestart” is the time the patient’s case file recording started, and the value is always “0”. All time-series data in the VitalDB dataset is anonymized in seconds using the casestart time as a reference point. 

##

### References
[1] Lee HC, Park Y, Yoon SB, Yang SM, Park D, Jung CW. VitalDB, a high-fidelity multi-parameter vital signs database in surgical patients. Sci Data. 2022 Jun 8;9(1):279. doi: 10.1038/s41597-022-01411-5. PMID: 35676300; PMCID: PMC9178032.