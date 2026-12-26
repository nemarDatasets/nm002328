[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm002328-blue)](https://doi.org/10.82901/nemar.nm002328)

# iTBS stimulation of the bilateral IFG/IPL alters the oscillatory pattern in ASD

## Dataset summary

EEG converted to BIDS from 6 adolescents with autism spectrum disorder (`sub-01` to `sub-06`), with 2 EEG sessions each (`ses-01`, `ses-02`): 12 `task-itbs` recordings, 5.3861 hours in total. Each recording has 50 channels sampled at 256 Hz.

The paper recruited adolescents aged 13 to 18 years and reports a mean age of 14.8 years (SD 1.9), 3 female and 3 male. The source does not link ages or sexes to its numbered recordings, so these fields are `n/a` in `participants.tsv`.

All 12 EDF recordings of the source record were converted. Its CARS2 behavioral file and its MATLAB code are not included here.

## Sessions

- `ses-01` is the earlier and `ses-02` the later recording of each participant, ordered by the recording dates in the source EDF headers. The source file names do not give the order.
- According to the paper, EEG was recorded during the first (EEG-1) and last (EEG-2) active stimulation sessions. In the Active/Active arm there were 18 active sessions. In the Waitlist/Active arm 9 sham sessions came first, so EEG-1 was session 10 and EEG-2 was session 18.
- The source does not state which recordings belong to which arm.

## Source

- Source dataset record: https://doi.org/10.5281/zenodo.16970320 (version 1)
- Converted from upstream version 1 of the Zenodo record.

- License: CC-BY-4.0

## Ethics

The study was conducted in accordance with the Declaration of Helsinki and approved by the Institutional Review Board of the Christiana Care Hospital in Delaware on 15 August 2024, IRB protocol number 44058. Informed consent was obtained from all subjects and parents involved in the study. See doi:10.3390/brainsci16020192 and PMC12938565.

## Task and event labels

- `task-itbs`: Continuous 50-channel EEG acquisition (256 Hz) recorded during the intermittent theta-burst stimulation (iTBS) protocol targeting bilateral IFG/IPL in autism spectrum disorder (ASD) (Assadi et al., *Brain Sciences*, 2026; `https://doi.org/10.3390/brainsci16020192`).
- Each `*_events.tsv` holds the text annotations of the source EDF+ file: stimulation markers (`start stim`, `stop stim`, `stim`), video and eye-state cues (`watch video`, `stop video`, `eo looking at video`, `ec`) and system markers (Persyst, XLEvent, montage changes). Spelling is kept as in the source. Recording-start and channel-status system messages, and an analyzer marker stamped before the first sample in some files, are left out.

## Recording details

- The source record calls its contents "processed EEG data" and describes artifact rejection and filtering for the power spectra computed from them. The deposited EDF+ files are full-length recordings with all 50 inputs and the acquisition annotations, and their headers document no filtering, re-referencing or artifact removal. `DatasetType` is therefore `raw`.
- The paper reports the standard 10-20 electrode placement, impedances below 5 kilo-ohm, and 1 Hz high-pass and 70 Hz low-pass filters. The filter fields in the source EDF headers are empty, so the channel tables give the cutoffs as `n/a`. No filtering or re-referencing was applied in the conversion.
- The paper describes 21-channel EEG. The source files hold 50 channels: scalp and ear EEG plus eye, muscle, ECG, respiration, oximetry and DC inputs. Types in `*_channels.tsv` were assigned from the channel names; an auxiliary input being listed does not mean a sensor was connected.
- Channels 29 and 31 are named `F5` and `F6` in some source files and `T1` and `T2` in others. The names are kept as found.
- `sub-01_ses-01` and `sub-02_ses-01` come from discontinuous EDF+ files, each with one pause (68.96 s and 515.08 s). The samples are stored back to back, a `boundary` event marks the join, and event onsets count stored samples.

## Directory layout

```text
.
├── .bidsignore
├── .nemar/metadata.json
├── CHANGES
├── LICENSE
├── README.md
├── dataset_description.json
├── participants.json
├── participants.tsv
├── derivatives/neuralreport/
│   ├── README.md
│   ├── dataset_description.json
│   ├── report.html
│   └── summary.json
├── sub-01/
├── sub-02/
├── sub-03/
├── sub-04/
├── sub-05/
└── sub-06/
    ├── ses-01/
    └── ses-02/
        └── eeg/
            ├── sub-XX_ses-YY_task-itbs_channels.tsv
            ├── sub-XX_ses-YY_task-itbs_eeg.eeg
            ├── sub-XX_ses-YY_task-itbs_eeg.json
            ├── sub-XX_ses-YY_task-itbs_eeg.vhdr
            ├── sub-XX_ses-YY_task-itbs_eeg.vmrk
            ├── sub-XX_ses-YY_task-itbs_events.json
            └── sub-XX_ses-YY_task-itbs_events.tsv
```

## De-identification

- Recording dates and the patient fields of the source EDF headers are not carried over.
