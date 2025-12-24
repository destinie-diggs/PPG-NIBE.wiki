This page documents each pipeline script, what it does, why samples were excluded, and the exact output produced (file names, sample counts, and key columns). To understand inclusion/exclusion rules below consult the [VitalDB dataset organization](VitalDB-Dataset).

## Pipeline Summary Table

| Script | Input count | Removed / Why | Output count | Output file(s) | Key columns / output contents |
|-------|-------------|---------------|--------------|----------------|--------------------------------|
| **1. Gather BG** | 35,358 BG samples (6,388 cases) | Samples outside case time (`dt < 0` or `dt > caseend`) | **8,847** samples (3,297 cases) | `labs_gluc_only_2.csv` | `caseid`, `BG value`, `dt`, `caseend` |
| **2. Add demographics** | 8,847 | — | **8,847** | `labs_and_demographics.csv` | + `opstart`, `opend`, `age`, `sex`, `preop_dm`, `bmi`, `height`, `weight` |
| **3. Add PPG track ID** | 8,847 | 1,257 samples without `SNUADC/PLETH` PPG track | **7,590** samples (3,101 cases) | `labs_and_demographics2.csv` | + `ppg_trackid` |
| **4. Gather PPG (±8 min)** | 7,590 | 347 samples with invalid or missing ±8-minute PPG windows | **7,146** | Per-sample CSVs: `row_[x]_case[y]_ppg.csv` | 16 min @ 500 Hz → 480,000 rows per file |
| **5. Reduce window to ±4 min** | 347 (previously excluded) | Attempt recovery with shorter window | **141 recovered** (±4-min PPG) | Same naming scheme for recovered files | 8 min @ 500 Hz → 240,000 rows |


## Detailed pipeline 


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

---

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

---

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

---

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


## Script 5 — Recovery Using ±4 Minute Window

**Purpose**
Attempt to recover samples excluded in Script 4 by using a shorter window.

**Window**
- ±4 minutes (8 minutes total)

**Result**
- 141 of 347 excluded samples recovered
- Remaining 206 samples permanently excluded

---

## Reproducibility Notes

- Each script is deterministic
- Filenames encode sample identity
- All exclusion decisions are reproducible from raw VitalDB inputs
- Final dataset can be validated using the manifest file
