### Introduction

The VitalDB (Vital Signs DataBase) is an open dataset created specifically to facilitate machine learning studies related to monitoring vital signs in surgical patients [1]. 

This dataset contains high-resolution multi-parameter data from 6,388 cases including:
 * 486,451 waveform and numeric data tracks of 196 intraoperative monitoring parameters.
 * 73 perioperative clinical parameters.
 * 34 time-series laboratory result parameters.  

__Dataset Collection:__ The data was obtained from non-cardiac (general, thoracic, urological, and gynecological) surgery patients who underwent routine or emergency operation at Seoul National University Hospital, Seoul, Korea from Aug 2016 to Jun 2017. 
  
__Dataset Reliability:__ The acquisition and release of the data was approved by the Institutional Review Board of Seoul National University Hospital (H-1408-101-605). The study was also registered at clinicaltrials.gov (NCT02914444). 

## 
<div align="center">

**Table 1. Dataset Description and Sample Characteristics [1]**

</div>

 | Category                         | Description                                                                                                  |
|----------------------------------|--------------------------------------------------------------------------------------------------------------|
| Measurement(s)                   | Vital signs of patients during surgery; perioperative patient information                                    |
| Technology Type(s)               | Vital Signs Measurement; Electronic Medical Record                                                            |
| Factor Type(s)                   | Vital signs data including various numeric and waveform data acquired from multiple patient monitors; perioperative patient information acquired from the electronic medical record system |
| Sample Characteristic – Organism | *Homo sapiens*                                                                                                |
| Sample Characteristic – Environment | Hospital                                                                                                  |
| Sample Characteristic – Location | South Korea                                                                                                   |

##
### Dataset Structure/Organization
VitalDB is organized into **three main files**, each containing data for all cases: **clinical information**, **laboratory results**, and **track list**. In addition, individual **track data** files are provided for each signal or numeric channel. This structure allows comprehensive access to perioperative patient data and corresponding physiological signals.


| File / Data Type        | Purpose                                                                                     | Contents / Notes                                                                                                 | Scale / Usage                                                                                   |
|-------------------------|---------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------|
| **Clinical Information** | Provides patient-related perioperative data to help interpret biosignal recordings.        | - `caseid` and `subjectid`<br>- 72 clinical parameters: case info, demographics, outcomes, pre-op labs, surgery/anesthesia data | Used to link clinical context to biosignal data.                                              |
| **Laboratory Results**   | Contains longitudinal blood test data from 3 months before to 3 months after surgery.      | - 928,448 time-series entries for 34 blood tests<br>- Each row: `caseid`, `dt` (relative time in seconds), `name`, `result` | Serves as ground-truth reference for modeling and analysis.                                     |
| **Track List**           | Provides a catalog of all data tracks for every case.                                       | - Each row: `caseid`, `tname` (Device/Parameter), `tid` (40-digit unique identifier)<br>- `tid` used to access the data track | Enables locating and extracting individual waveform or numeric tracks.                        |
| **Track Data**           | Time-series waveform and numeric data for each track.                                        | - Stored as separate CSV files<br>- Numeric tracks: Heart Rate, Blood Pressure, Body Temperature<br>- Waveform tracks: EEG, ECG, PPG | Total of 486,451 tracks across all cases; up to 12 waveform and 184 numeric tracks per patient. |

| Attribute / File Type       | Clinical Information                                                                                   | Laboratory Results                                                                                      | Track List                                                                                               | Track Data                                                                                              |
|-----------------------------|-------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------|
| **Purpose**                 | Provides patient-related perioperative data to help interpret biosignal recordings.                  | Contains longitudinal blood test data from 3 months before to 3 months after surgery.                 | Provides a catalog of all data tracks for every case.                                                  | Contains time-series waveform and numeric data for each track.                                         |
| **Contents / Notes**        | - `caseid` and `subjectid`<br>- 72 clinical parameters: case info, demographics, outcomes, pre-op labs, surgery/anesthesia data | - 928,448 time-series entries for 34 blood tests<br>- Each row: `caseid`, `dt` (relative time in seconds), `name`, `result` | - Each row: `caseid`, `tname` (Device/Parameter), `tid` (40-digit unique identifier)<br>- `tid` used to access the data track | - Stored as separate CSV files<br>- Numeric tracks: Heart Rate, Blood Pressure, Body Temperature<br>- Waveform tracks: EEG, ECG, PPG |
| **Scale / Usage**           | Used to link clinical context to biosignal data.                                                     | Serves as ground-truth reference for modeling and analysis.                                           | Enables locating and extracting individual waveform or numeric tracks.                                  | Total of 486,451 tracks across all cases; up to 12 waveform and 184 numeric tracks per patient.      |




### File Structure

### 1. **Clinical Information**
- **Purpose:** Provides patient-related perioperative data to help interpret biosignal recordings.  
- **Contents:**  
  - `caseid` and `subjectid`  
  - 72 clinical parameters, including:  
    - Case file information  
    - Demographic data  
    - Outcomes  
    - Preoperative laboratory data  
    - Surgery and anesthesia-related data

##

### 2. **Laboratory Results**
- **Purpose:** Contains longitudinal blood test data spanning from 3 months before surgery to 3 months after surgery.  
- **Contents:**  
  - 928,448 time-series data points for 34 blood tests  
  - Each row includes:  
    - `caseid` — case identifier  
    - `dt` — test time (relative to case start in seconds; preoperative tests have negative values)  
    - `name` — blood test name  
    - `result` — measured value  

##

### 3. **Track List**
- **Purpose:** Provides a catalog of all data tracks for every case.  
- **Contents:**  
  - Each row includes:  
    - `caseid` — case identifier  
    - `tname` — device/parameter name (e.g., ECG/Heart Rate)  
    - `tid` — 40-digit hexadecimal track identifier, a unique address for each data track  
- **Usage:** The `tid` can be used to access the corresponding time-series data for that track.

##

### 4. **Track Data**
- **Scale:** There are **486,451 data tracks** across all cases.  
- **Purpose:** Contains the time-series waveform and numeric data for each track.  
- **Organization:**  
  - Each data track is stored as a separate CSV file.  
  - Track types include:  
    - **Numeric tracks (examples):** Heart Rate, Systolic/Diastolic Blood Pressure, Body Temperature  
    - **Waveform tracks (examples):** EEG, ECG, PPG  
  - Up to **12 waveform** and **184 numeric** tracks are acquired from multiple anesthesia devices applied to patients during surgery.





VitalDB is organized into 3 main files each holding data for all cases: clinical information, laboratory results, and track list.
* __Clinical Information__ - patient-related perioperative data to help interpret biosignal data. 
    * This file consists of caseid and subjected, and 72 clinical parameters including case file information, demographic data, outcomes, preoperative laboratory data, and surgery and anesthesia related data.

* __Laboratory results__ - file contains 928,448 time-series data for 34 blood tests from 3 months before surgery to 3 months after surgery. 
    * Laboratory results are provided as a list of case identifier (caseid), blood test time (dt), test name (name), and value (result) for each test. 
    * Since the test time is a relative time expressed in seconds with the cases start time as a reference point, preoperative tests have negative time values.

* __Track list__ - each row consists of a case identifier (caseid), data track name (tname; Device name/Parameter name), and a 40-digit hexadecimal track identifier (tid) that is a unique address for an individual data track. 
    * This file is used to locate the tid for each data track for everycase. The tid then can be used to access the corresponding data track.


* __Track data__ -  There are 486,451 data tracks across all cases each data track is stored as time series data in its own csv file. 
The data tracks include up to 12 waveform and 184 numeric data tracks acquired from multiple anesthesia devices applied to patients during surgery.
    * Numeric data track examples: Heart Rate, Systolic and Diastolic Blood Pressure, Body Temperature.
    * Waveform data track examples: EEG, ECG, PPG.


### Time-matching
Among the parameters, “casestart” is the time the patient’s case file recording started, and the value is always “0”. All time-series data in the VitalDB dataset is anonymized in seconds using the casestart time as a reference point. 

##

### References
[1] Lee HC, Park Y, Yoon SB, Yang SM, Park D, Jung CW. VitalDB, a high-fidelity multi-parameter vital signs database in surgical patients. Sci Data. 2022 Jun 8;9(1):279. doi: 10.1038/s41597-022-01411-5. PMID: 35676300; PMCID: PMC9178032.