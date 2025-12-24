This page documents each pipeline script, what it does, why samples were excluded, and the exact output produced (file names, sample counts, and key columns). To understand inclusion/exclusion rules below consult the [VitalDB dataset organization](VitalDB-Dataset).

Raw VitalDB lab results  (35,358 BG samples) 
    └─ Script 1 → labs_gluc_only_2.csv (8,847 samples)
        └─ Script 2 → labs_and_demographics.csv (8,847 samples)
            └─ Script 3 → labs_and_demographics2.csv (7,590 samples)
                └─ Script 4 → per-sample PPG CSVs (7,146 samples)
                    └─ Script 5 → recovers 141 of previously thrown-out samples (±4 min)


- `x`: row index in `labs_and_demographics2.csv`
- `y`: corresponding `caseid`

**Per-file characteristics:**
- Duration: 16 minutes
- Sampling rate: 500 Hz
- Rows per file: 480,000
- Typical file size: ~4.2 MB

---

## Script 5 — Attempt to Recover Thrown-Out Samples (±4 Minutes)

### Purpose
Attempt to recover samples discarded in Script 4 by reducing the PPG extraction window to ±4 minutes.

### Process
- Re-attempt PPG extraction for the 347 discarded samples
- Validate presence of a complete ±4-minute waveform window

### Results
- Recovered samples: **141**
- Permanently omitted samples: **206**
