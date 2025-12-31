This page documents each pipeline script, what it does, why samples were excluded, and the exact output produced (file names, sample counts, and key columns). To understand inclusion/exclusion rules below consult the [VitalDB dataset organization](VitalDB-Dataset).

## Pipeline Summary Table

| Script | Input count | Removed / Why | Output count | **Cumulative samples** | Output file(s) | Key columns / output contents |
|-------|-------------|---------------|--------------|------------------------|----------------|--------------------------------|
| **1. Gather BG** | 35,358 BG samples (6,388 cases) | Samples outside case time (`dt < 0` or `dt > caseend`) | **8,847** samples (3,297 cases) | **8,847** | `1_labs_glucose_filtered.csv` | `caseid`, `BG value`, `dt`, `caseend` |
| **2. Add demographics** | 8,847 | — | **8,847** | **8,847** | `2_labs_glucose_with_demographics.csv` | + `opstart`, `opend`, `age`, `sex`, `preop_dm`, `bmi`, `height`, `weight` |
| **3. Add PPG track ID** | 8,847 | 1,257 samples without `SNUADC/PLETH` PPG track | **7,590** samples (3,101 cases) | **7,590** | `3_all_sample_data_with_ppg` | + `ppg_trackid` |
| **4. Gather PPG (±8 min)** | 7,590 | 444 samples with invalid or missing ±8-minute PPG windows | **7,146** | **7,146** | Per-sample CSVs: `PPG_8_minutes/PPG_Index_[x]_case_[y].csv` | 16 min @ 500 Hz → 480,000 rows per file |
| **5. Progressive PPG recovery (±7→±1 min)** | 444 (previously excluded) | Samples lacking valid PPG windows even at ±1 minute | **331 recovered** (0 remain excluded) | **7,477** | `PPG_7_minutes/` … `PPG_1_minutes/`, `ppg_rescue_summary_found.csv` | 2–14 min @ 500 Hz (window-dependent), one file per recovered sample |




## Pipeline Overview


## Script 1 — Gather Lab Glucose Data

**Purpose**
Extract all blood glucose (BG) measurements from VitalDB and retain only those
recorded within the surgical case recording window.

**Input**
- Raw VitalDB laboratory results

**Output**
- `1_labs_glucose_filtered.csv`

**Output rows**
- One row per valid BG sample

**Key columns**
- `caseid`
- `BG`
- `dt` (seconds relative to case start)
- `caseend`

**Inclusion criteria**
- `0 ≤ dt ≤ caseend`

**Result**
- 35,358 → 8,847 samples

**Rationale for Omissions**
- Some BG samples in VitalDB are recorded up to ~3 months before or after the operation day
- Only BG samples recorded during the operation day are usable because PPG waveform data are only recorded within the case time window
- Omitted samples include:
  - `dt < 0` (recorded before case start / operation day)
  - `dt > caseend` (recorded after case end / operation day)


## Script 2 — Add Case Data and Demographics

**Purpose**
Attach patient demographics and clinical metadata to each BG sample.

**Input**
- `1_labs_glucose_filtered.csv`
- VitalDB clinical summary files

**Output**
- `2_labs_glucose_with_demographics.csv`

**Key columns added**
- `opstart`, `opend`
- `age`, `sex`
- `preop_dm`
- `bmi`, `height`, `weight`

**Result**
- 8,847 samples (unchanged)


## Script 3 — Add PPG Track Identifier

**Purpose**
Identify the PPG waveform track (`SNUADC/PLETH`) associated with each case.

**Input**
- `2_labs_glucose_with_demographics.csv`
- VitalDB tracklist

**Output**
- `3_all_sample_data_with_ppg.csv`

**Key columns added**
- `ppg_trackid`

**Exclusion**
- Samples without a `SNUADC/PLETH` track are removed

**Result**
- 8,847 → 7,590 samples

**Rationale for inclusion**
- Prior VitalDB NIBP literature indicates BG levels remain stable for ±8 minutes around the sampling time
- PPG within this window is expected to be representative of the BG measurement

**VitalDB Waveform Format Notes**
- Waveform tracks store:
  - Start time (0)
  - Time interval
  - End time
- Missing values are retained as blanks
- Absolute timestamps are reconstructed using the time interval and sampling rate


## Script 4 — Extract PPG Waveforms (±8 minutes)

**Purpose**
Extract a time-matched PPG waveform window centered on each BG measurement.

**Window**
- ±8 minutes around BG `dt` (16 minutes total)

**Sampling rate**
- 500 Hz

**Input**
- `3_all_sample_data_with_ppg.csv`
- PPG waveform tracks

**Output**
- One CSV per sample:


## Script 5 — Progressive PPG Recovery Using ±7→±1 Minute Windows

**Purpose**  
Recover PPG samples excluded in Script 4 by progressively attempting shorter symmetric time windows around the glucose measurement timestamp.

**Input**
- `3_all_sample_data_with_ppg.csv`
- VitalDB PPG waveform tracks (`SNUADC/PLETH`)
- List of missing PPG samples identified after Script 4

**Output**
- `PPG_7_minutes/`
- `PPG_6_minutes/`
- `PPG_5_minutes/`
- `PPG_4_minutes/`
- `PPG_3_minutes/`
- `PPG_2_minutes/`
- `PPG_1_minutes/`
- `ppg_rescue_summary_found.csv`
- `ppg_rescue_remaining.csv`
- `ppg_rescue_errors.csv`
- `ppg_rescue_no_tid.csv`

**Key operations**
- Identify samples missing PPG data after Script 4
- Iterate through PPG extraction windows from ±7 minutes down to ±1 minute (500 Hz sampling rate)
- Attempt to extract time-aligned PPG centered on the glucose timestamp (`dt`)
- Validate that the full window lies within waveform bounds and contains non-null PPG data
- Save each successfully recovered sample at the *largest valid window size*
- Remove recovered samples from further iterations to prevent duplication

**Window**
- ±7, ±6, ±5, ±4, ±3, ±2, ±1 minutes (evaluated in descending order)

**Exclusion**
- Samples lacking valid PPG data even at ±1 minute are excluded
- Samples with unreadable waveform files are logged and excluded

**Result**
- Minute 7: 159 samples recovered  
- Minute 6: 12 samples recovered  
- Minute 5: 11 samples recovered  
- Minute 4: 16 samples recovered  
- Minute 3: 32 samples recovered  
- Minute 2: 39 samples recovered  
- Minute 1: 62 samples recovered  
- **Total recovered:** 331 samples  
- **Remaining unrecovered:** 113 samples  
- **Missing PPG track IDs:** 0 samples  
- **Processing errors:** 4 sample  

**Rationale for inclusion**
- Larger temporal windows preserve more physiological context when available
- Progressive reduction ensures maximal recovery without relaxing validity constraints
- Assigning each sample to the largest valid window avoids over-fragmentation of data
- Maintains reproducibility by explicitly recording the recovery window used per sample

**VitalDB Waveform Format Notes**
- Waveform tracks store:
  - Start time (0)
  - Fixed sampling interval (500 Hz)
  - End time determined by track length
- Missing waveform values are retained as blanks
- Absolute timestamps are reconstructed from the sampling rate and index position




## Reproducibility Notes

- Each script is deterministic
- Filenames encode sample identity
- All exclusion decisions are reproducible from raw VitalDB inputs
- Final dataset can be validated using the manifest file

<div align="center">

[<< Previous Page](Data-Quality-Control) | [Next Page >>](Data-Pipeline-Summary)

</div>