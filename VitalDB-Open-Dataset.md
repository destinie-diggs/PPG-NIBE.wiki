## Introduction

The VitalDB (Vital Signs DataBase) is an open dataset created specifically to facilitate machine learning studies related to monitoring vital signs in surgical patients [1]. 

This dataset contains high-resolution multi-parameter data from 6,388 cases including:
 * 486,451 waveform and numeric data tracks of 196 intraoperative monitoring parameters.
 * 73 perioperative clinical parameters.
 * 34 time-series laboratory result parameters.  

__Dataset Collection:__ The data was obtained from non-cardiac (general, thoracic, urological, and gynecological) surgery patients who underwent routine or emergency operation at Seoul National University Hospital, Seoul, Korea from Aug 2016 to Jun 2017. 
  
__Dataset Reliability:__ The acquisition and release of the data was approved by the Institutional Review Board of Seoul National University Hospital (H-1408-101-605). The study was also registered at clinicaltrials.gov (NCT02914444). 


### Dataset Collection: 
The data was obtained from non-cardiac (general, thoracic, urological, and gynecological) surgery patients who underwent routine or emergency operation at Seoul National University Hospital, Seoul, Korea from Aug 2016 to Jun 2017. 
  
### Dataset Reliability: 
The acquisition and release of the data was approved by the Institutional Review Board of Seoul National University Hospital (H-1408-101-605). The study was also registered at clinicaltrials.gov (NCT02914444). 

## Dataset Structure/Organization
* VitalDB is organized into **three main files**, each containing data for all cases: **clinical information**, **laboratory results**, and **track list**. 

* In addition, individual **track data** files are provided for each signal or numeric channel.

* This structure allows comprehensive access to perioperative patient data and corresponding physiological signals.

##

<div align="center">

**Table 1. Dataset File Description**

</div>

| Attribute / File Type       | Clinical Information                                                                                   | Laboratory Results                                                                                      | Track List                                                                                               | Track Data                                                                                              |
|-----------------------------|-------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------|
| **Purpose**                 | Provides patient-related perioperative data to help interpret biosignal recordings.                  | Contains longitudinal blood test data from 3 months before to 3 months after surgery.                 | Provides a catalog of all data tracks for every case.                                                  | Contains time-series waveform and numeric data for each track.                                         |
| **Contents / Notes**        | - `caseid` and `subjectid`<br>- 72 clinical parameters: case info, demographics, outcomes, pre-op labs, surgery/anesthesia data | - 928,448 time-series entries for 34 blood tests<br>- Each row: `caseid`, `dt` (relative time in seconds), `name`, `result` | - Each row: `caseid`, `tname` (Device/Parameter), `tid` (40-digit unique identifier)<br>- `tid` used to access the data track | - Stored as separate CSV files<br>- Numeric tracks: Heart Rate, Blood Pressure, Body Temperature<br>- Waveform tracks: EEG, ECG, PPG |
| **Scale / Usage**           | Used to link clinical context to biosignal data.                                                     | Serves as ground-truth reference for modeling and analysis.                                           | Enables locating and extracting individual waveform or numeric tracks.                                  | Total of 486,451 tracks across all cases; up to 12 waveform and 184 numeric tracks per patient.      |

##

### Time-matching:
Among the parameters, “casestart” is the time the patient’s case file recording started, and the value is always “0”. All time-series data in the VitalDB dataset is anonymized in seconds using the casestart time as a reference point. 

##



### References
[1] Lee HC, Park Y, Yoon SB, Yang SM, Park D, Jung CW. VitalDB, a high-fidelity multi-parameter vital signs database in surgical patients. Sci Data. 2022 Jun 8;9(1):279. doi: 10.1038/s41597-022-01411-5. PMID: 35676300; PMCID: PMC9178032.