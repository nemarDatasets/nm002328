# iTBS stimulation of the bilateral IFG/IPL alters the oscillatory pattern in ASD

## Dataset summary

Converted to BIDS from 6 participants (`sub-01` through `sub-06`), with 2 EEG sessions each (`ses-01`, `ses-02`; 12 `task-itbs` EEG recordings total, 5.3861 hours). `ses-01` and `ses-02` correspond to the two EEG sessions per participant in the order listed on the Zenodo `16970320` source deposit. Each recording has 50 channels sampled at 256 Hz. Individual participant ages are listed as `n/a` in `participants.tsv`. The source CARS2 file is not included in this deposit.

## Source

- Source dataset record: https://doi.org/10.5281/zenodo.16970320 (version 1)
- Converted from upstream version 1 of the Zenodo record.

- License: CC-BY-4.0
## Ethics

The study was conducted in accordance with the Declaration of Helsinki and approved by the Institutional Review Board of the Christiana Care Hospital in Delaware on 15 August 2024, IRB protocol number 44058. Informed consent was obtained from all subjects and parents involved in the study. See doi:10.3390/brainsci16020192 and PMC12938565.

## Task and event labels

- `task-itbs`: Continuous 50-channel EEG acquisition (256 Hz) recorded during the intermittent theta-burst stimulation (iTBS) protocol targeting bilateral IFG/IPL in autism spectrum disorder (ASD) (Assadi et al., *Brain Sciences*, 2026; `https://doi.org/10.3390/brainsci16020192`).
- Each `*_events.tsv` / `*_events.json` preserves the original EDF+ clinical/acquisition annotations, including stimulation markers (`start stim`, `stop stim`, `stim`), behavioral/video cues (`watch video`, `end video`, `start video`, `stop video`, `ec`, `eo looking at video`), and technical/Persyst/XLEvent markers.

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
            ├── sub-XX_ses-YY_task-itbs_events.json
            └── sub-XX_ses-YY_task-itbs_events.tsv
```

## De-identification

- Acquisition timestamps (`acq_time`) in `*_scans.tsv` are set to `n/a`.
