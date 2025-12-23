### Introduction

For the curation of the PPG-NIBE dataset, an application-specific data selection and curation process was employed to construct a focused sub-dataset from the original VitalDB Dataset. Features were selected based on domain relevance, signal availability, and data quality, with explicit inclusion and exclusion criteria applied to ensure consistency and reproducibility.

__Dataset Collection:__ The data was obtained from non-cardiac (general, thoracic, urological, and gynecological) surgery patients who underwent routine or emergency operation at Seoul National University Hospital, Seoul, Korea from Aug 2016 to Jun 2017. 
  

## 
<div align="center">

**Table 1. Dataset Description and Sample Characteristics [1]**

</div>


##
### Selected Data
For each case the following data was chosen based on relevancy.

| Data Element            | Description                                                                                                                         | Purpose / Rationale                                                                                                   |
|-------------------------|-------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------|
| Case ID                 | Unique VitalDB random surgery case identifier (caseid; 1–6,388).                                                                    | Enables unambiguous identification of each case and ensures correct matching across data sources.                     |
| Blood Glucose Level     | Invasively measured blood glucose level obtained via chemical blood test; includes timestamp of measurement.                      | Serves as ground-truth reference for model training and validation; timestamp enables precise temporal alignment.      |
| Patient Demographics    | Height, weight, age, sex, BMI, and diabetes diagnosis status.                                                                       | Demographic factors can influence PPG signals and have been shown to improve non-invasive blood glucose estimation.    |
| PPG Waveform            | Photoplethysmography (PPG) waveform segment time-matched to the corresponding blood glucose measurement.                          | Provides the physiological signal input for analysis and modeling relative to glucose reference values.               |

* __Case ID__ - in VitalDB random surgery case identifiers (caseid) were assigned to the cases (1–6,388).
    * This datapoint was included in order to easily identify each case to ensure the correct data is matched.
* __Blood glucose level__ - invasively measured blood glucose level using chemical blood test.
    * This datapoint can be used as the reference ground truth blood glucose level for model training and verification.
    * The time at which each blood glucose level was taken is also included to ensure time matching of data.

* __Patients Demographics__ - height, weight, age, sex, bmi, diabetes diagnosis status. 
    * Research suggests including patient demographic info along with physiological data can improve results for NIBE methods as these factors can influence one's PPG signal readings [1]. 

* __PPG Waveform__ - time-matched to the lab glucose sample.

### Time-matching
Among the parameters, “casestart” is the time the patient’s case file recording started, and the value is always “0”. All time-series data in the VitalDB dataset is anonymized in seconds using the casestart time as a reference point. 

##

### References
[1] Lee HC, Park Y, Yoon SB, Yang SM, Park D, Jung CW. VitalDB, a high-fidelity multi-parameter vital signs database in surgical patients. Sci Data. 2022 Jun 8;9(1):279. doi: 10.1038/s41597-022-01411-5. PMID: 35676300; PMCID: PMC9178032.