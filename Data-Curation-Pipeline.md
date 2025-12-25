This page documents each pipeline script, what it does, why samples were excluded, and the exact output produced (file names, sample counts, and key columns). To understand inclusion/exclusion rules below consult the [VitalDB dataset organization](VitalDB-Dataset).

## Pipeline Summary Table

| Script | Input count | Removed / Why | Output count | Output file(s) | Key columns / output contents |
|-------|-------------|---------------|--------------|----------------|--------------------------------|
| **1. Gather BG** | 35,358 BG samples (6,388 cases) | Samples outside case time (`dt < 0` or `dt > caseend`) | **8,847** samples (3,297 cases) | `labs_gluc_only_2.csv` | `caseid`, `BG value`, `dt`, `caseend` |
| **2. Add demographics** | 8,847 | — | **8,847** | `labs_and_demographics.csv` | + `opstart`, `opend`, `age`, `sex`, `preop_dm`, `bmi`, `height`, `weight` |
| **3. Add PPG track ID** | 8,847 | 1,257 samples without `SNUADC/PLETH` PPG track | **7,590** samples (3,101 cases) | `labs_and_demographics2.csv` | + `ppg_trackid` |
| **4. Gather PPG (±8 min)** | 7,590 | 347 samples with invalid or missing ±8-minute PPG windows | **7,146** | Per-sample CSVs: `row_[x]_case[y]_ppg.csv` | 16 min @ 500 Hz → 480,000 rows per file |
| **5. Reduce window to ±4 min** | 347 (previously excluded) | Attempt recovery with shorter window | **141 recovered** (±4-min PPG) | Same naming scheme for recovered files | 8 min @ 500 Hz → 240,000 rows |



## Pipeline Overview


## Script 1 — Gather Lab Glucose Data

**Purpose**
Extract all blood glucose (BG) measurements from VitalDB and retain only those
recorded within the surgical case recording window.

**Input**
- Raw VitalDB laboratory results

**Output**
- `labs_gluc_only_2.csv`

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
- `labs_gluc_only_2.csv`
- VitalDB clinical summary files

**Output**
- `labs_and_demographics.csv`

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
- `labs_and_demographics.csv`
- VitalDB tracklist

**Output**
- `labs_and_demographics2.csv`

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
- `labs_and_demographics2.csv`
- PPG waveform tracks

**Output**
- One CSV per sample:


## Script 5 — Progressive PPG Recovery Using ±7→±1 Minute Windows

### Purpose
Recover PPG samples that were excluded in Script 4 by progressively attempting shorter symmetric time windows around the glucose measurement timestamp. This approach maximizes sample recovery while ensuring that each sample is resolved using the **largest valid temporal context** available and is only saved once.

---

### Method
1. Identify rows missing PPG data after Script 4.
2. Iterate through PPG extraction windows in descending order:
   - ±7, ±6, ±5, ±4, ±3, ±2, ±1 minutes (500 Hz sampling rate).
3. For each window size:
   - Attempt to extract time-aligned PPG data centered on the glucose timestamp (`dt`).
   - Verify that the full window lies within the PPG track bounds.
   - Ensure the center PPG value is non-null.
   - Save valid samples to a window-specific directory (`PPG_<N>_minutes/`).
   - Remove successfully recovered samples from further iterations to prevent duplication.
4. Record all outcomes in structured CSV summary files.

---

### Window Sizes Evaluated
- ±7 minutes  
- ±6 minutes  
- ±5 minutes  
- ±4 minutes  
- ±3 minutes  
- ±2 minutes  
- ±1 minute  

---

### Outputs
- `PPG_<N>_minutes/` — recovered PPG samples grouped by window size  
- `ppg_rescue_summary_found.csv` — mapping of recovered rows to the window size used  
- `ppg_rescue_remaining.csv` — rows still missing after all recovery attempts  
- `ppg_rescue_errors.csv` — rows with read or processing errors  
- `ppg_rescue_no_tid.csv` — rows without associated PPG track IDs  

---

### Results Summary
| Window Size | Samples Recovered |
|------------|------------------:|
| ±7 minutes | 121 |
| ±6 minutes | 11 |
| ±5 minutes | 8 |
| ±4 minutes | 13 |
| ±3 minutes | 28 |
| ±2 minutes | 32 |
| ±1 minute  | 49 |

- **Total recovered:** 262 samples  
- **Remaining unrecovered:** 84 samples  
- **Rows skipped (missing PPG track IDs):** 0  
- **Errors encountered:** 1  

---

### Outcome
This progressive window recovery strategy significantly improves data retention compared to the fixed ±4 minute approach used previously. A total of **262 samples** were successfully recovered while maintaining temporal alignment and reproducibility. The remaining unrecovered samples likely lack sufficient contiguous PPG data even at minimal window sizes.



## Reproducibility Notes

- Each script is deterministic
- Filenames encode sample identity
- All exclusion decisions are reproducible from raw VitalDB inputs
- Final dataset can be validated using the manifest file
