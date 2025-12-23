# VitalDB Open Dataset
## Introduction

The VitalDB (Vital Signs DataBase) is an open dataset created specifically to facilitate machine learning studies related to monitoring vital signs in surgical patients [^1]. 

This dataset contains high-resolution multi-parameter data from 6,388 cases including:
 * 486,451 waveform and numeric data tracks of 196 intraoperative monitoring parameters.
 * 73 perioperative clinical parameters.
 * 34 time-series laboratory result parameters.  

__Dataset Collection:__ The data was obtained from non-cardiac (general, thoracic, urologic, and gynaecologic) surgery patients who underwent routine or emergency surgery in 10 out of 31 operating rooms of Seoul National University Hospital, Seoul, Republic of Korea. 

  
__Dataset Reliability:__ The acquisition and release of the data was approved by the Institutional Review Board of Seoul National University Hospital (H-1408-101-605). The study was also registered at clinicaltrials.gov (NCT02914444). 

## Dataset Structure
<div align="center">

**Table 1. Dataset Description and Sample Characteristics [^1]**

</div>

 | Category                         | Description                                                                                                  |
|----------------------------------|--------------------------------------------------------------------------------------------------------------|
| Measurement(s)                   | Vital signs of patients during surgery; perioperative patient information                                    |
| Technology Type(s)               | Vital Signs Measurement; Electronic Medical Record                                                            |
| Factor Type(s)                   | Vital signs data including various numeric and waveform data acquired from multiple patient monitors; perioperative patient information acquired from the electronic medical record system |
| Sample Characteristic – Organism | *Homo sapiens*                                                                                                |
| Sample Characteristic – Environment | Hospital                                                                                                  |
| Sample Characteristic – Location | South Korea                                                                                                   |


## Step one: Action the user will take

{% comment %}
In one sentence, describe what the user will do in this step
Steps should break down the tasks the user will complete in sequential order
Avoid replicating conceptual information that is covered elsewhere, provide inline links instead. Only include conceptual information unique to this use case.
{% endcomment %}

### Task chunk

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

<sub><sup>Lee HC, Park Y, Yoon SB, Yang SM, Park D, Jung CW. VitalDB, a high-fidelity multi-parameter vital signs database in surgical patients. Sci Data. 2022 Jun 8;9(1):279. doi: 10.1038/s41597-022-01411-5. PMID: 35676300; PMCID: PMC9178032.</sup></sub>

[^1]: Lee HC, Park Y, Yoon SB, Yang SM, Park D, Jung CW. VitalDB, a high-fidelity multi-parameter vital signs database in surgical patients. Sci Data. 2022 Jun 8;9(1):279. doi: 10.1038/s41597-022-01411-5. PMID: 35676300; PMCID: PMC9178032.