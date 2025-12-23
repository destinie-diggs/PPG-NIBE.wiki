# VitalDB Open Dataset
## Introduction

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


## Dataset Structure/Organization
 

* __Clinical Information__ - patient-related perioperative data to help interpret biosignal data. This file consists of caseid and subjected, and 72 clinical parameters including case file information, demographic data, outcomes, preoperative laboratory data, and surgery and anesthesia related data.
* __Track list__ - each row consists of a case identifier (caseid), data track name (tname; Device name/Parameter name), and a 40-digit hexadecimal track identifier (tid) that is a unique address for an individual data track. 
    * This file is used to locate the tid for each data track for everycase. The tid then can be used to access the corresponding data track.
 
* __Track data__ -  Vital signs data includes up to 12 waveform and 184 numeric data tracks acquired from multiple anesthesia devices applied to patients during surgery. The total number of data tracks is 486,451 (average 87, range 16–129).  Each case file contains an average of 2.8 million data points.
    * Numeric data track examples: Heart Rate, Systolic and Diastolic Blood Pressure, Body Temperature.
    * Waveform data track examples: EEG, ECG, PPG.

* __Laboratory results__ - file contains 928,448 time-series data for 34 blood tests from 3 months before surgery to 3 months after surgery. Laboratory results are provided as a list of case identifier (caseid), blood test time (dt), test name (name), and value (result) for each test. Since the test time is a relative time expressed in seconds with the cases start time as a reference point, preoperative tests have negative time values.

### Time-matching

Among the parameters, “casestart” is the time the patient’s case file recording started, and the value is always “0”. All time-series data in the VitalDB dataset is anonymized in seconds using the casestart time as a reference point. 

{% comment %}
A step may require the user to perform several tasks - break those tasks down into chunks, allowing the user to scan quickly to find their place if they navigated away from this screen to perform the task.
An example might be creating a personal access token for the action to use and then storing it in secrets
For UI based tasks, include the button or options the users should click
If the task adds code, include the code in context (don't just show `needs setup` show the entire `setup` and `dependent` jobs)
{% endcomment %}

### Another task chunk

## Step 2: Do the next thing

{% comment %}
Rinse and repeat, adding steps and tasks until the tutorial is complete
{% endcomment %}

## Next steps

{% comment %}
Provide a quick recap of what has been accomplished in the quick start as a means of transitioning to next steps. Include 2-3 actionable next steps that the user take after completing the quickstart. Always link to conceptual content on the feature or product. You can also link off to other related information on docs.github.com or in GitHub Skills.
{% endcomment %}


<sub><sup>[1] Lee HC, Park Y, Yoon SB, Yang SM, Park D, Jung CW. VitalDB, a high-fidelity multi-parameter vital signs database in surgical patients. Sci Data. 2022 Jun 8;9(1):279. doi: 10.1038/s41597-022-01411-5. PMID: 35676300; PMCID: PMC9178032.</sup></sub>