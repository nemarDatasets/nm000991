[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm000991-blue)](https://doi.org/10.82901/nemar.nm000991)

# "A single cortical circuit implements fast and slow visual search": minimally processed data

## What this dataset is

Intracranial EEG from 19 epilepsy patients performing a visual search task with pop-out and search trials (Pagnotta et al.; data described by the authors as minimally processed). One continuous 1000 Hz recording per patient. Participant labels are the patient codes of the source file names. This is derived data: the authors notch-filtered the line frequency and its harmonics and downsampled the recordings acquired at 5000 Hz.

## Source and license

- Source record: https://zenodo.org/records/24424681 (concept doi:10.5281/zenodo.24424680)
- License on the source record: CC-BY 4.0
- Preprint: https://doi.org/10.64898/2026.09.09.750509

## Conversion for NEMAR

Each `*_postproc_raw.fif` was written to BrainVision without further processing. Task events come from the source `vst_events/*_events_slama.npy` with the event names of the source `VST_readme.txt`; sample ranges listed in `vst_badtrials/*_bad_epochs_samples.npy` are given as `bad_segment` rows in `events.tsv`. Electrode positions are the source `vst_elec/*_elec_mni.mat` structures (MNI space, mm), listed in full in `electrodes.tsv`.

Amplitude scale: every source header declares volts. In 7 files (CP16, CP17, CP19, CP21, CP23, CP24, OS12) the stored numbers are volts and were multiplied by 1e6. In 12 files (IR32, IR35, IR39, IR41, IR43, IR44, IR45, IR57, IR63, IR66, IR71, IR72) the stored numbers are already microvolts (median channel s.d. between 20 and 77) although the header declares volts; these were written unchanged. After conversion every recording has a median channel s.d. between 20 and 76 uV.

## Known limitations

- This replaces a first conversion in which different patients were merged into one subject, 12 recordings were a factor 1e6 too large, and events and electrode positions were missing.
- Channel names are those of the source files; in some files they differ from the electrode labels (for example bipolar pairs or a `POL ...-Ref` naming), so not every channel can be matched to a row of `electrodes.tsv`.
- Channel type is SEEG or ECOG where the source electrode structure lists the contact under `depths` or `surface`; otherwise OTHER.
- The reference, the acquisition system per patient and the power-line frequency per patient are not stated in the source files (`n/a`). The preprint reports Nihon Kohden and NicoletOne/Atlas systems at three clinical sites, 18 of 19 patients recorded at North American sites with 60 Hz line frequency.
- The source anatomy spreadsheets (`vst_anatomy_location`) are not included. No participant demographics are provided.

## Ethics

> All patients provided written informed consent to participate in this study, which was approved by the Institutional Review Boards of the participating hospitals, as well as the Committee for the Protection of Human Subjects at the University of California, Berkeley. In Norway, the study was also approved by the Regional Committees for Medical and Health Research Ethics.

Source of this statement: Pagnotta et al., bioRxiv preprint doi:10.64898/2026.09.09.750509 (JATS full text), checked verbatim on 2026-11-28.

## How to cite

Cite the Zenodo record (doi:10.5281/zenodo.24424680) and Pagnotta et al., 'A single cortical circuit implements fast and slow visual search' (preprint doi:10.64898/2026.09.09.750509).
