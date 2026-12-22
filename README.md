[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001206-blue)](https://doi.org/10.82901/nemar.nm001206)

# Infant Sibling Project: Sample Files

BIDS raw EEG subset converted from Zenodo record `10.5281/zenodo.998965` (https://doi.org/10.5281/zenodo.998965, version 1). License: `CC-BY-4.0` (official license text in `LICENSE`).

## Overview

These EEG recordings were collected through the Infant Sibling Project (ISP), a prospective longitudinal investigation examining infants at high versus low familial risk for autism spectrum disorder over the first 3 years of life, and released on Zenodo as example files for the Batch EEG Automated Processing Pipeline (BEAPP) and Harvard Automated Processing Pipeline for EEG (HAPPE).

- **Participants:** 8 participants (`sub-01` to `sub-08`), with 0 session subdirectories
- **Recordings:** 8 continuous BrainVision EEG recordings (`.vhdr`/`.vmrk`/`.eeg`), one per participant
- **Channels:** **129 channels per recording** (`E01`–`E128` plus vertex reference `E129`, all typed `EEG` with unit `µV` in `*_channels.tsv`)
- **Sampling rate:** **250 Hz** (`250.0 Hz` in sidecars and channel TSVs)
- **Duration:** **3422.0 s (`0.9506 hours`)** total (`sub-01`: 784.0 s; `sub-02`: 752.0 s; `sub-03`: 558.0 s; `sub-04`: 322.0 s; `sub-05`: 284.0 s; `sub-06`: 349.0 s; `sub-07`: 189.0 s; `sub-08`: 184.0 s)
- **Hardware & power line:** Electrical Geodesics, Inc. (EGI) 128-channel HydroCel Geodesic Sensor Net (+ vertex reference channel `E129`, zero-valued), recorded at 60 Hz mains frequency (Boston, MA)

## Scope: Included vs. Omitted Upstream Files

The upstream Zenodo archive (`10.5281/zenodo.998965`) provides **12** sample baseline `.mat` files (`baselineEEG01.mat`–`baselineEEG12.mat`, collected across 64-channel Geodesic Sensor Net v2.0 and 128-channel HydroCel Geodesic Sensor Net setups at 250 Hz and 500 Hz) and **10** auditory double-oddball `.mff.zip` files (`auditoryEEG01.mff.zip`–`auditoryEEG10.mff.zip`). This BIDS release converts **8** 129-channel, 250 Hz baseline recordings (`sub-01`–`sub-08`). The remaining 4 baseline `.mat` files and all 10 auditory `.mff.zip` archives from the upstream Zenodo release are omitted and remain available at https://doi.org/10.5281/zenodo.998965.

## Paradigm, Task Label, and Events

Baseline EEG was collected while a young child sat in a caregiver's lap watching a research assistant blow bubbles or show toys for several minutes. Because young children cannot follow explicit instructions to rest or remain still, `task-rest` is used here solely as a BIDS baseline placeholder label. No discrete stimulus events or annotations exist in these continuous baseline segments, so there are no `*_events.tsv` files and the `.vmrk` marker files contain headers only (zero `Mk` event lines). Exact acquisition dates were altered upstream for de-identification (`sub-XX_scans.tsv` sets `acq_time` to `n/a`).

## Ethics

As stated in the Zenodo source record (`10.5281/zenodo.998965`):

> "The Infant Sibling Project was carried out in accordance with the recommendations of the Institutional Review Board at Boston University and Boston Children's Hospital (#X06-08-0374), with written informed consent from all caregivers prior to their child's participation in the study."

## Citation & References

- Upstream dataset: Levin, A. R., Gabard-Durnam, L. J., Mendez Leal, A. S., O'Leary, H. M., Wilkinson, C. L., Tager-Flusberg, H., & Nelson, C. A. *Infant Sibling Project: Sample Files*. Zenodo, https://doi.org/10.5281/zenodo.998965.
- Associated ISP publications cited in the Zenodo record:
  - Levin, A. R., Varcin, K. J., O'Leary, H. M., Tager-Flusberg, H., & Nelson, C. A. (2017). EEG power at 3 months in infants at high familial risk for autism. *J. Neurodev. Disord.* 9, 1–13.
  - Seery, A., Tager-Flusberg, H., & Nelson, C. A. (2014). Event-related potentials to repeated speech in 9-month-old infants at risk for autism spectrum disorder. *J. Neurodev. Disord.* 6, 43.

## Directory layout

```
CHANGES
LICENSE
README.md
dataset_description.json
participants.json
participants.tsv
sub-01/ ... sub-08/
  sub-XX_scans.tsv
  eeg/
    sub-XX_task-rest_channels.tsv
    sub-XX_task-rest_eeg.eeg
    sub-XX_task-rest_eeg.json
    sub-XX_task-rest_eeg.vhdr
    sub-XX_task-rest_eeg.vmrk
derivatives/
  neuralreport/
    README.md
    dataset_description.json
    report.html
    summary.json
```

No `*_events.tsv` files, `sourcedata`, or conversion `code` directories are included in this release.
