In order to understand the pipeline and case/sample inclusion exclusion scheme it is crucial to understand the VitalDB dataset organization and collection carefully detailed in the wiki.

### Script 1: Gather Lab Glucose Data
* First all blood glucose (BG) samples were gathered from the laboratory results file.
    * There were a total of 35,358 glucose samples unevenly distributed across all 6,388 cases (some cases have more BG samples than others).

* After filtering the BG samples to those within case recording time there were 8,847 samples left taken across 3297 cases.
* Rationale for omitted samples:
    * Some of the 35,358 BG samples were recorded up to 3 months before and after the operation day.
    * Only BG samples recorded on the operation day can be used because PPG was only recorded within case time.
    * Each BG sample includes dt (time of recording standardized to casestart of 0s).
    * The following samples had to be omitted because they were outside of the case recording time.
        * Samples with a negative dt were taken before the day of operation/recording.
        * Samples with a dt higher than case time were taken after the day of operation/recording.
#### Result: 
labs_gluc_only_2.csv file
For all 8847 samples, the following data was included: BG value, dt for BG recording time, and caseend time.

### Script 2: Add case data and demographics for every BG sample.
* For each sample, patient demographic and relevant clinical data was added from the clinical information file. 
    * Opstart, opend, age, sex, preop_dm, bmi, height, and weight.
#### Result: 
labs_and_demographics.csv file
For all 8847 samples, the following data was included: BG value, dt for BG recording time, caseend time, opstart, opend, age, sex, preop_dm, bmi, height, and weight.




Only the ones 