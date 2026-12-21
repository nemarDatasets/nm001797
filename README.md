[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001797-blue)](https://doi.org/10.82901/nemar.nm001797)

# Dataset for the study Sensitive period for the plasticity of alpha activity in humans

Converted to BIDS: 14 BrainVision EEG recordings from 14 participants (sub-01 to sub-14), totalling 1.2658 hours.

- Source: https://doi.org/10.5281/zenodo.5547291 (version `Data_campus_DevCogNeurosci2021_zenodo01`)
- Companion paper: Campus et al. (2021), Developmental Cognitive Neuroscience, https://doi.org/10.1016/j.dcn.2021.100965 (PMC8167822)
- License: CC-BY-4.0 (see `LICENSE`)

## Ethics

The companion paper states: "In agreement with institutional ethics, study data are available upon request." Neither the paper nor the Zenodo record names an ethics committee, board, or approval reference. This submission does not claim an ethics exemption.

## Source subset scope

The Zenodo deposit contains 101 source EDF files plus a clinical description file. This BIDS submission converts 14 of the 101 EDF files, and all 14 converted recordings are in BrainVision format (`.vhdr`, `.vmrk`, `.eeg`). The 14 recordings were selected from the 101 EDF files as the subset converted for this submission; the source record and this repository do not document a selection criterion, and no per-subject crosswalk to the source EDF file names is included. Individual clinical tables are excluded from `participants.tsv`, so age, sex, handedness, weight and height are `n/a` for every participant.

## Recording setup

- Task: resting-state EEG (`task-task`), continuous recording.
- Sampling rate: 256.0 Hz for all 14 recordings.
- Channels: 18, 19, 20, or 21 EEG channels per recording (median 19), varying by participant. No EOG, ECG, EMG, misc or trigger channels.
- Montage: the sidecar states the extended 10/20 system for 11 recordings and `n/a` for 3 recordings (see each `*_eeg.json`).
- Total duration: 1.2658 hours across the 14 recordings.
- Events: there are no `*_events.tsv` files, because these are continuous resting-state recordings and the BrainVision marker files contain no event markers.

## Directory layout

```
dataset_description.json
participants.tsv
participants.json
CHANGES
LICENSE
README
sub-01/ ... sub-14/
    sub-XX_scans.tsv
    eeg/
        sub-XX_task-task_eeg.vhdr
        sub-XX_task-task_eeg.vmrk
        sub-XX_task-task_eeg.eeg
        sub-XX_task-task_eeg.json
        sub-XX_task-task_channels.tsv
derivatives/neuralreport/
    README.md
    dataset_description.json
    summary.json
    report.html
```

The `derivatives/neuralreport/` folder is an automatically generated quality-control and feasibility report for the raw recordings. It is not part of the raw data.
