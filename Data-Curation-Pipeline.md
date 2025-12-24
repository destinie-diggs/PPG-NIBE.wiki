This page documents each pipeline script, what it does, why samples were excluded, and the exact output produced (file names, sample counts, and key columns). To understand inclusion/exclusion rules below consult the [VitalDB dataset organization](VitalDB-Dataset).

Raw VitalDB lab results  (35,358 BG samples) 
    └─ Script 1 → labs_gluc_only_2.csv (8,847 samples)
        └─ Script 2 → labs_and_demographics.csv (8,847 samples)
            └─ Script 3 → labs_and_demographics2.csv (7,590 samples)
                └─ Script 4 → per-sample PPG CSVs (7,146 samples)
                    └─ Script 5 → recovers 141 of previously thrown-out samples (±4 min)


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

### Script 3: Add PPG Track ID.
* Next in order to find the PPG waveform data track the corresponding track id is needed.
* There are 486,451 data tracks from all cases each with a unique 40 digit hex identifier code.
* PPG data track is labeled as SNUADC/PLETH.
* In order to add the corresponding PPG Data for each sample, the tracklist file must be searched to match the sample's caseid and find the trackid for the SNUADC/PLETH waveform.
* 1,257 sample out of the 8,847 samples had to be thrown out due to having no recorded PPG data.
* Therewere 7,590 samples remaining from 3,101 cases.
#### Result: 
labs_and_demographics2.csv file
For all 7,590 samples, the previous data was included plus the PPG tid.

### Script 4: Gather PPG Data
* Using trackid grab 16 minutes of time matched PPG data for each sample.
* Literature using VitalDB for NIBE found that the BGL did not change 8 minutes before and after the dt point, so the BG level remained constant during that time window [1]. 
* Therefore PPG data taken +/- 8 mins of the glucose sample provides stable correlated data.
* To ensure time matched PPG windows to the glucose dt time, the data track format from VitalDB had to be considered.
    * In the PPG waveform data track from VitalDB, the time column has only three values: start time (0), time interval, and end time [2]. 
    * The times of the waveform data track can be calculated in monotonic increments using the time interval value. Unlike the numeric data track, missing values are not removed but left blank in the waveform data track [2].
    * So the time interval value along with the sampling rate was used to calculate the start and end windows needed. 
* Some samples did not have valid PPG data within +/- 8 minutes of the dt time so they had to be thrown out.
* 347 samples from 347 unique cases were thrown out due to invalid PPG data for the time window.
* 7,146 samples remain.

#### Results
* For all 7,146 samples, 16 minutes of time-series PPG data sampled at 500Hz was collected and saved to a csv file.

* These files were named row_[x]_case[y]_ppg.csv, rows based on the sample index in the labs_and_demographics2.csv and case the samples corresponding case.

* Each file holds 480,000 rows of PPG data and is approximately 4.2MB.

### Script 5: For thrown out samples reduce to 8 mins.
* This script is used to verify how many samples were thrown out, and attempts to add them by reducing the sample time from +/- 8 mins to +/- 4 minutes.
* Out of the 347 samples thrown out, 141 were recovered with only 8 total minutes of PPG waveform data. 

