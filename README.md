[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm000766-blue)](https://doi.org/10.82901/nemar.nm000766)

# fNIRS based dataset for motor task

## Overview

BIDS-NIRS (`BIDS 1.10.0`, `DatasetType: raw`, SNIRF 1.1) conversion of `20` continuous-wave fNIRS recording(s) across `20` participant(s) (`2.5551` hours) from `10.6084/m9.figshare.31871557.v1` (Version `1`, `CC-BY-4.0`), accompanying `10.1109/access.2024.3443066`.

- **Cohort and recordings (`20` participant(s), `20` SNIRF recording(s), `2.5551` hours):** Converts all `20` participant treadmill-walking (`task-Motor`) raw continuous-wave fNIRS SNIRF recordings from Figshare `10.6084/m9.figshare.31871557.v1`. Acquired on a NIRx NIRSport2 system at `10.1725 Hz` across `8` sources and `8` detectors (`20` source-detector pairs measured at `760.0` nm and `850.0` nm = `40` `NIRSCWAMPLITUDE` channels per SNIRF file, `units: n/a`). SNIRF `MeasurementDate` tags are coarsened to `January 1` of the recording year (`YYYY-01-01`), without altering the raw optical time-series samples. Includes `derivatives/fnirs-montage/` and a 4-file regular-Git `derivatives/neuralreport/` quality-control summary. NeuralReport QC (`derivatives/neuralreport/`): `qc_passed=True` (`20/20` SNIRF recordings loaded).
- **Omitted upstream files:** All `20` upstream `.rar` archives (`sub1..sub20`, which are unscreenable as `.rar` containers and additionally enclosed redundant native NIRx files plus shorter/checksum-damaged processed copies) and internal `upstream source (10.6084/m9.figshare.31871557.v1, not bundled here) crosswalk tables are omitted from this BIDS repository; only the `20` integrity-verified full-length raw continuous-wave BIDS SNIRF recordings are retained, while the original `.rar` packages remain archived at `https://doi.org/10.6084/m9.figshare.31871557.v1`.

## Upstream data citation and published study

- **Upstream dataset (`SourceDatasets`):** Minhas, Hamza Shabbir; Naseer, Noman; Nazeer, Hammad (2026). "fNIRS based dataset for motor task". Figshare, Version 1, https://doi.org/10.6084/m9.figshare.31871557.v1 (`CC-BY-4.0`).
- **Published study (`ReferencesAndLinks`):** Minhas, H. S., Nazeer, H., Naseer, N., et al. (2024). *Enhancing Classification Accuracy of fNIRS-BCI for Gait Rehabilitation*. *IEEE Access*, 12, 117943–117956, https://doi.org/10.1109/access.2024.3443066.

## Licence and ethics status

- **Licence recorded for this deposit:** `CC-BY-4.0` (matching the upstream release `10.6084/m9.figshare.31871557.v1` Version `1` and covering the converted BIDS-NIRS files and `derivatives/neuralreport/`; see `LICENSE`).
- **Ethics approvals recorded in `dataset_description.json`:** `"Approval of all ethical and experimental procedures and protocols was granted by the Ethical Committee, Air University under Approval No. AU/EA/2021/03/002, and performed in line with the Declaration of Helsinki."` (see `10.1109/access.2024.3443066`).
