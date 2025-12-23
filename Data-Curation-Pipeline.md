* First all blood glucose (BG) samples were gathered from the laboratory results file.
    * There were a total of 35,358 glucose samples unevenly distributed across all 6,388 cases (some cases have more BG samples than others).

* Next sample must be filtered to only include those within the case recording time:
    * Some of these samples were recorded up to 3 months before and after the operation day (data was recorded within case time on this day). 
    * Only BG samples recorded on the operation day can be used because PPG was only recorded within case time.
    * Each BG sample includes dt (time of recording standardized to casestart of 0s).
    * The following samples had to be omitted because they were outside of the case recording time.
        * Samples with a negative dt were taken before the day of operation/recording.
        * Samples with a dt higher than case time were taken after the day of operation/recording.

After filtering the BG samples to those within case recording time there were 8,847 samples left taken across 3297 cases.



Only the ones 