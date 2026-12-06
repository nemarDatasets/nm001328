[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001328-blue)](https://doi.org/10.82901/nemar.nm001328)

# Data from: Eye coding mechanisms in early human face event-related potentials

## Dataset overview

Preprocessed, epoched Current Source Density (CSD) BioSemi ActiveTwo EEG recordings (`DatasetType: "derivative"`, `RecordingType: "epoched"`, `500.0 Hz`, `EpochLength: 1.302 s` spanning `-300` to `+1000 ms` around stimulus onset, converted from MATLAB v7.3 `.mat` arrays in `data.7z` to `IEEE_FLOAT_32` BrainVision `.vhdr/.vmrk/.eeg`) from `15` healthy adult participants (`30` runs) performing a Gaussian-bubbled face vs. noise detection task (`task-bubbledfacedetection`) at the University of Glasgow:

- Upstream Dryad / Zenodo release: Guillaume A. Rousselet, Robin A. A. Ince, Nicola J. van Rijsbergen, and Philippe G. Schyns, https://doi.org/10.5061/dryad.8m2g3 (https://doi.org/10.5061/dryad.8m2g3, `CC0-1.0`)
- Companion article: Rousselet, Ince, van Rijsbergen, & Schyns (2014), *Journal of Vision* 14(13):7, https://doi.org/10.1167/14.13.7

Total duration across all 30 epoched BrainVision files is `11.80 hours` (`11.804438 h`) measured from the headers.

## Task, `acq-face` / `acq-noise` conditions, and trial events

- `task-bubbledfacedetection` (`acq-face` from `feeg`, `acq-noise` from `neeg`): Single-trial `651`-sample (`1.302 s`) epochs concatenated in trial order. Per-run `*_events.tsv` and root `events.json` mark every `epoch_boundary` (`k * 1.302 s`) and `bubble_face_stimulus` / `bubble_noise_stimulus` onset (`+0.300 s` into each epoch) together with `response_choice` (`face` / `noise`) and `reaction_time_ms`.

## Participant count and omitted files (`sourcedata/README`)

Rousselet et al. (2014, Journal of Vision 10.1167/14.13.7) enrolled 16 healthy adults under ethics approval no. CSE00740; Dryad/Zenodo 10.5061/dryad.8m2g3 (https://doi.org/10.5061/dryad.8m2g3) distributes 15 preprocessed subject files (s1..s15 in metadata.mat and data_s1.mat..data_s15.mat), all 15 of which are included as sub-s01..sub-s15 (30 runs total across acq-face and acq-noise). Stimulus bubble-mask matrices (`fbubs`, `nbubs`, `eyebubs`), `Biosemi128_electrodelayout.tif`, `metadata.mat`, and `example.m` are omitted from the BIDS tree.

## Preprocessing and CSD unit convention

Signals were recorded on a 128-channel `BioSemi ActiveTwo` ABC cap (`50 Hz` UK mains), bandpass-filtered `1.0–30.0 Hz` (non-causal 4th-order Butterworth), epoched `-300` to `+1000 ms` (`-300` to `0 ms` baseline-corrected), cleaned of bad channels/trials (`112`–`122` channels retained per subject) and ocular ICA components, and transformed to reference-free Current Source Density (CSD). Because CSD surface-Laplacian units are not in the BIDS voltage unit enum, `units` in `*_channels.tsv` is set to `'n/a'` (with `pybv` nominal `0.1 uV` header resolution preserving exact upstream CSD `float32` values `1:1`).

## Quality-control derivatives

- `derivatives/neuralreport/` contains the 4-file automated BIDS quality-control report (`summary.json`, `report.html`, `dataset_description.json`, and `README.md`) generated during NEMAR curation; it is not upstream data.

## Licence and ethics approvals

- Licence: `CC0-1.0` (matching Dryad/Zenodo `10.5061/dryad.8m2g3` / `https://doi.org/10.5061/dryad.8m2g3`).
- Ethics approval (from Rousselet et al., 2014, https://doi.org/10.1167/14.13.7, Methods -> Subjects, recorded verbatim in `dataset_description.json` `EthicsApprovals`): "Prior to the experiment, all subjects read a study information sheet and signed an informed consent form. The experiment was approved by the local ethics committee with approval no. CSE00740."
