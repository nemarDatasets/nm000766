# Review packet: figshare_31871557

- cid: figshare:31871557 | family: snirf | census format: nirs; nirx; snirf | device: NIRx | licence: CC-BY-4.0 | census hours 2.56 | census participants 20
- BIDS tree: /voyager/ceph/groups/sdp190/bpinto/fnirs-bids-20261104/work/figshare_31871557/bids
- converter snapshot: /voyager/ceph/groups/sdp190/bpinto/fnirs-bids-20261104/code/855021f909/scripts/fnirs_bids (commit 855021f909)
- dataset config: /voyager/ceph/groups/sdp190/bpinto/fnirs-bids-20261104/code/855021f909/scripts/fnirs_bids/configs/figshare_31871557.json

## Gate report
```json
{
 "id": "figshare_31871557",
 "validator": {
  "rc": 0,
  "errors": 0,
  "warnings": 581,
  "codes": {
   "warning:SIDECAR_KEY_RECOMMENDED": 391,
   "warning:JSON_KEY_RECOMMENDED": 181,
   "warning:EVENTS_TSV_MISSING": 9
  },
  "schema": "1.2.7",
  "validator": null
 },
 "roundtrip": {
  "n": 20,
  "ok": 20,
  "data_exact": 20,
  "n_times_ok": 20,
  "time_equal": 20,
  "mne_ok": 20
 },
 "events": {
  "expected": 243,
  "tsv": 243,
  "src_stim_rows": 243,
  "duplicate_rows": 0,
  "placeholder_rows": 0,
  "from_source_events_tsv": 0
 },
 "warnings": [],
 "privacy": {
  "n_files": 117,
  "findings": 0,
  "kinds": {},
  "tokens_checked": 0
 },
 "files": 117,
 "bytes": 47836056,
 "subjects": 20,
 "hours": 2.555,
 "verdict": "GATE_OK",
 "reasons": []
}
```
## Conversion report summary
- selected format snirf; formats seen {'snirf': 20, 'duplicates_by_fingerprint': 0, 'added_from_listing': 0, 'listing_copies': 0}; selected 20; ok 20; fail 0; subjects 20 (census measured 20); hours 2.555; subject rules {'regex': 20}
- errors: 0
- first and last recordings (of 20):
  - {"bids": "sub-01/nirs/sub-01_task-Motor_nirs.snirf", "n_times_src": 4670, "n_times_out": 4670, "n_ch_src": 40, "data_exact": true, "time_equal": true, "events_src": 22, "events_tsv": 22, "events_from": "snirf_stim", "fs": 10.1725, "duration_s": 459.08, "pos_dim": 3, "mne_ok": true, "edits": {"subject_id": 1, "date": 1, "dropped_tags": 0, "kept_tags": 5, "extra_nirs_blocks": 0, "renamed_block": 0}, "notes": [], "types": {"NIRSCWAMPLITUDE": 40}}
  - {"bids": "sub-10/nirs/sub-10_task-Motor_nirs.snirf", "n_times_src": 4668, "n_times_out": 4668, "n_ch_src": 40, "data_exact": true, "time_equal": true, "events_src": 22, "events_tsv": 22, "events_from": "snirf_stim", "fs": 10.1725, "duration_s": 458.883, "pos_dim": 3, "mne_ok": true, "edits": {"subject_id": 1, "date": 1, "dropped_tags": 0, "kept_tags": 5, "extra_nirs_blocks": 0, "renamed_block": 0}, "notes": [], "types": {"NIRSCWAMPLITUDE": 40}}
  - {"bids": "sub-11/nirs/sub-11_task-Motor_nirs.snirf", "n_times_src": 4732, "n_times_out": 4732, "n_ch_src": 40, "data_exact": true, "time_equal": true, "events_src": 23, "events_tsv": 23, "events_from": "snirf_stim", "fs": 10.1725, "duration_s": 465.175, "pos_dim": 3, "mne_ok": true, "edits": {"subject_id": 1, "date": 1, "dropped_tags": 0, "kept_tags": 5, "extra_nirs_blocks": 0, "renamed_block": 0}, "notes": [], "types": {"NIRSCWAMPLITUDE": 40}}
  - {"bids": "sub-08/nirs/sub-08_task-Motor_nirs.snirf", "n_times_src": 4623, "n_times_out": 4623, "n_ch_src": 40, "data_exact": true, "time_equal": true, "events_src": 22, "events_tsv": 22, "events_from": "snirf_stim", "fs": 10.1725, "duration_s": 454.459, "pos_dim": 3, "mne_ok": true, "edits": {"subject_id": 1, "date": 1, "dropped_tags": 0, "kept_tags": 5, "extra_nirs_blocks": 0, "renamed_block": 0}, "notes": [], "types": {"NIRSCWAMPLITUDE": 40}}
  - {"bids": "sub-09/nirs/sub-09_task-Motor_nirs.snirf", "n_times_src": 4637, "n_times_out": 4637, "n_ch_src": 40, "data_exact": true, "time_equal": true, "events_src": 22, "events_tsv": 22, "events_from": "snirf_stim", "fs": 10.1725, "duration_s": 455.836, "pos_dim": 3, "mne_ok": true, "edits": {"subject_id": 1, "date": 1, "dropped_tags": 0, "kept_tags": 5, "extra_nirs_blocks": 0, "renamed_block": 0}, "notes": [], "types": {"NIRSCWAMPLITUDE": 40}}
- aggregates over recordings: {'data_exact': 20, 'time_equal': 20, 'mne_ok': 20, 'optodes_differ_from_first_run': 0, 'pos_dim_3': 20, 'events_from_snirf_stim': 20}

## Tree (top level + first subject; tree total 117 files)
- README
- code
- dataset_description.json
- participants.json
- participants.tsv
- sub-01
- sub-02
- sub-03
- sub-04
- sub-05
- sub-06
- sub-07
- sub-08
- sub-09
- sub-10
- sub-11
- sub-12
- sub-13
- sub-14
- sub-15
- sub-16
- sub-17
- sub-18
- sub-19
- sub-20

## dataset_description.json
```
{
  "Name": "fNIRS based dataset for motor task",
  "BIDSVersion": "1.10.0",
  "DatasetType": "raw",
  "License": "CC-BY-4.0",
  "Authors": [
    "Minhas, Hamza Shabbir",
    "Naseer, Noman",
    "Nazeer, Hammad"
  ],
  "ReferencesAndLinks": [
    "https://doi.org/10.6084/m9.figshare.31871557",
    "https://doi.org/10.1109/access.2024.3443066"
  ],
  "GeneratedBy": [
    {
      "Name": "fnirs_bids converter (ieeg-discovery-agent, scripts/fnirs_bids)",
      "Version": "855021f909",
      "CodeURL": "https://github.com/bruAristimunha/ieeg-discovery-agent/tree/fnirs-bids/scripts/fnirs_bids",
      "Description": "Conversion of the public release to BIDS-NIRS for a private NEMAR copy"
    }
  ],
  "SourceDatasets": [
    {
      "DOI": "doi:10.6084/m9.figshare.31871557",
      "URL": "https://doi.org/10.6084/m9.figshare.31871557"
    }
  ],
  "HowToAcknowledge": "Please cite the original data release and the associated paper (doi:10.1109/access.2024.3443066)."
}

```
## participants.tsv
```
participant_id	species	age	sex	handedness	strain	strain_rrid
sub-01	n/a	n/a	n/a	n/a	n/a	n/a
sub-02	n/a	n/a	n/a	n/a	n/a	n/a
sub-03	homo sapiens	n/a	n/a	n/a	n/a	n/a
sub-04	n/a	n/a	n/a	n/a	n/a	n/a
sub-05	n/a	n/a	n/a	n/a	n/a	n/a
sub-06	n/a	n/a	n/a	n/a	n/a	n/a
sub-07	n/a	n/a	n/a	n/a	n/a	n/a
sub-08	n/a	n/a	n/a	n/a	n/a	n/a
sub-09	n/a	n/a	n/a	n/a	n/a	n/a
sub-10	n/a	n/a	n/a	n/a	n/a	n/a
sub-11	n/a	n/a	n/a	n/a	n/a	n/a
sub-12	n/a	n/a	n/a	n/a	n/a	n/a
sub-13	n/a	n/a	n/a	n/a	n/a	n/a
sub-14	n/a	n/a	n/a	n/a	n/a	n/a
sub-15	n/a	n/a	n/a	n/a	n/a	n/a
sub-16	n/a	n/a	n/a	n/a	n/a	n/a
sub-17	n/a	n/a	n/a	n/a	n/a	n/a
sub-18	n/a	n/a	n/a	n/a	n/a	n/a
sub-19	n/a	n/a	n/a	n/a	n/a	n/a
sub-20	n/a	n/a	n/a	n/a	n/a	n/a

```
## participants.json
```
{
  "participant_id": {
    "Description": "BIDS subject label (source code kept when it is a plain code; otherwise replaced by p### to avoid identifying names)"
  },
  "species": {
    "Description": "species as given in the source per-subject table or folder layout"
  },
  "age": {
    "Description": "Age as given in the source (participants.tsv, or the recording file header)",
    "Units": "year"
  },
  "sex": {
    "Description": "Sex as given in the source"
  },
  "handedness": {
    "Description": "Handedness as given in the source"
  },
  "strain": {
    "Description": "strain as given in the source per-subject table or folder layout"
  },
  "strain_rrid": {
    "Description": "strain_rrid as given in the source per-subject table or folder layout"
  }
}

```
## README
```
# fNIRS based dataset for motor task

Private NEMAR copy of a public fNIRS data release, converted to BIDS-NIRS (BIDS 1.10, SNIRF). It is not for publication by this deposit; please obtain and cite the original release.

## Original description (repository metadata, shortened)

The dataset was stored in the Shared Near Infrared File Format (.snirf), a standardised format developed for the storage, exchange, and analysis of fNIRS recordings. Data were collected from 20 participants performing the treadmill-based walking task. Each participant's recordings were organised [...]

## Source

- Repository: figshare (figshare:31871557)
- Dataset DOI: https://doi.org/10.6084/m9.figshare.31871557
- URL: https://doi.org/10.6084/m9.figshare.31871557
- Creators (repository metadata): Minhas, Hamza Shabbir; Naseer, Noman; Nazeer, Hammad
- Publication year: 2026
- Licence stated by the source: CC-BY-4.0 (https://creativecommons.org/licenses/by/4.0/legalcode)
- Associated paper: doi:10.1109/access.2024.3443066 (Enhancing Classification Accuracy of fNIRS-BCI for Gait Rehabilitation) [paper link (confirmed, repo)]

## Contents of this copy

- Recordings converted: 20 of 20 selected (snirf files in the release); subjects: 20; total duration: 2.555 h.
- fNIRS recording files found by the census, by format: {'snirf': 20}. Only the snirf files were converted.
- Other files in the release, not converted (file type: count, from the census inventory): {'csv': 40, 'mat': 26, 'dat': 24, 'nirs': 20, 'wl1': 20, 'wl2': 20, 'roh': 20, 'hdr': 20, 'acc': 15, 'evt': 12, 'tri': 11, 'set': 6, 'cmp': 2, 'log': 1}. They stay available from the source repository.
- Tasks (BIDS task labels): Motor.
- Device (census): NIRx.
- Wavelengths (census, nm): 760; 850.
- Signal type (census): BIDS channels.tsv units: AU; Hb concentration (SNIRF processed: HbO HbR RAW dOD); processed (SNIRF 99999); raw CW intensity (Homer .nirs d); raw CW intensity (NIRx .wl1/.wl2); raw CW intensity (SNIRF dataType 1).
- BIDS channel types in the converted files (channel count over all runs): {'NIRSCWAMPLITUDE': 800}. channels.tsv units are n/a unless the SNIRF file states a dataUnit.

## Participants

- participants.tsv lists the 20 converted subjects. Columns species, age, sex, handedness, strain, strain_rrid come from the source participants.tsv or the recording file headers (1 subjects).
- Population: healthy participants (associated paper); only one per-archive participants.tsv (sub3) gives a species value, other demographics are not in the release.
- Census value, population: Healthy (source: paper (gold)).

## Conversion

- SNIRF files were copied object by object (signals, time, probe, stimuli and auxiliary groups unchanged). Only /nirs/metaDataTags was rewritten: SubjectID set to the BIDS label, MeasurementDate reduced to year-month-01 (or set to unknown when the tag held no date), and tags outside a technical allow-list (units, manufacturer, model, software version, measurement time of day) dropped.
- Subject labels: plain source codes are kept; other source codes (names, initials, dates in folder names) are replaced by p###. The source-file -> BIDS mapping is kept by the depositor and not included.
- No signal was filtered, resampled, cropped or rescaled. The conversion was checked by re-reading every output SNIRF and comparing samples, time vector and channel list with the source file (all equal), and by counting events independently in the source.
- 20 of 20 converted files open with mne.io.read_raw_snirf (MNE-Python).
- Original files are not included under sourcedata/ in this copy (they keep acquisition dates and source folder names that this copy removes); they remain available from the source repository.

## Optode positions

- Positions stored in the source files were kept as they are (dimensions seen: [3]). The coordinate frame is not stated in the files, so coordsystem.json says Other.
- Census position class: (a) MNI / template 3D.

## Events

- 243 events over all runs, one events.tsv per run with events; trial_type is the stimulus name in the source file.
- The raw NIRx SNIRF exports name the two conditions '0' and '1' (kept as trial_type); the depositor's processed copies of sub1 and sub20 name the conditions Rest and Gait, but the raw files do not state the code-to-label mapping. 9 of 20 recordings (sub-07, sub-12, sub-13, sub-14, sub-15, sub-16, sub-17, sub-19, sub-20) have no stimulus group in the raw SNIRF and therefore no events.tsv; for sub-20 the depositor's processed copy holds 22 Rest/Gait events that are not included here.
- Condition labels found by the census: 0; 1; Rest; Gait; Plantar; Dorsi.

## Known gaps

- each archive also holds a processed copy (<date>_<n>_TLPBW0p3s_THPBW0p01s_ZNORM_BLZA10.snirf: low/high-pass filtered, z-normalised, baseline-corrected; 120 series, SNIRF dataType 99999) and a depositor BIDS_out/ SNIRF that is the same processed file (identical content where readable); only the raw NIRx-exported .snirf (dataType 1) is converted (the .nirs and NIRx raw files in the archives are other exports of the same recording).
- sub1.rar BIDS_out/sub-1 holds a different, shorter processed recording (1904 samples, conditions Rest/Plantar/Dorsi) that is not converted.
- sub2.rar, sub11.rar and sub19.rar report CRC errors for the processed copy and the BIDS_out copy (6 members); the raw .snirf in those archives reads fine.
- NIRx trigger files (.evt, .tri) and .hdr files in the archives were not read; events come only from the raw SNIRF stimulus groups (9 recordings have none).


```
## sample sub-01/nirs/sub-01_task-Motor_nirs.json
```
{
  "TaskName": "Motor",
  "SamplingFrequency": 10.1725,
  "NIRSChannelCount": 40,
  "NIRSSourceOptodeCount": 8,
  "NIRSDetectorOptodeCount": 8,
  "RecordingDuration": 459.08,
  "RecordingType": "continuous",
  "Manufacturer": "NIRx Medizintechnik GmbH"
}

```
## sample sub-01/nirs/sub-01_task-Motor_channels.tsv
```
name	type	source	detector	wavelength_nominal	units	status
S1_D1 760	NIRSCWAMPLITUDE	S1	D1	760.0	n/a	good
S1_D2 760	NIRSCWAMPLITUDE	S1	D2	760.0	n/a	good
S1_D3 760	NIRSCWAMPLITUDE	S1	D3	760.0	n/a	good
S2_D1 760	NIRSCWAMPLITUDE	S2	D1	760.0	n/a	good
S2_D3 760	NIRSCWAMPLITUDE	S2	D3	760.0	n/a	good
S2_D4 760	NIRSCWAMPLITUDE	S2	D4	760.0	n/a	good
S3_D2 760	NIRSCWAMPLITUDE	S3	D2	760.0	n/a	good
S3_D3 760	NIRSCWAMPLITUDE	S3	D3	760.0	n/a	good
S4_D3 760	NIRSCWAMPLITUDE	S4	D3	760.0	n/a	good
S4_D4 760	NIRSCWAMPLITUDE	S4	D4	760.0	n/a	good
S5_D5 760	NIRSCWAMPLITUDE	S5	D5	760.0	n/a	good
S5_D6 760	NIRSCWAMPLITUDE	S5	D6	760.0	n/a	good
S5_D7 760	NIRSCWAMPLITUDE	S5	D7	760.0	n/a	good
S6_D5 760	NIRSCWAMPLITUDE	S6	D5	760.0	n/a	good
S6_D7 760	NIRSCWAMPLITUDE	S6	D7	760.0	n/a	good
S6_D8 760	NIRSCWAMPLITUDE	S6	D8	760.0	n/a	good
S7_D6 760	NIRSCWAMPLITUDE	S7	D6	760.0	n/a	good
S7_D7 760	NIRSCWAMPLITUDE	S7	D7	760.0	n/a	good
S8_D7 760	NIRSCWAMPLITUDE	S8	D7	760.0	n/a	good
S8_D8 760	NIRSCWAMPLITUDE	S8	D8	760.0	n/a	good
S1_D1 850	NIRSCWAMPLITUDE	S1	D1	850.0	n/a	good
S1_D2 850	NIRSCWAMPLITUDE	S1	D2	850.0	n/a	good
S1_D3 850	NIRSCWAMPLITUDE	S1	D3	850.0	n/a	good
S2_D1 850	NIRSCWAMPLITUDE	S2	D1	850.0	n/a	good
S2_D3 850	NIRSCWAMPLITUDE	S2	D3	850.0	n/a	good
S2_D4 850	NIRSCWAMPLITUDE	S2	D4	850.0	n/a	good
S3_D2 850	NIRSCWAMPLITUDE	S3	D2	850.0	n/a	good
S3_D3 850	NIRSCWAMPLITUDE	S3	D3	850.0	n/a	good
S4_D3 850	NIRSCWAMPLITUDE	S4	D3	850.0	n/a	good
S4_D4 850	NIRSCWAMPLITUDE	S4	D4	850.0	n/a	good
S5_D5 850	NIRSCWAMPLITUDE	S5	D5	
```
## sample sub-01/nirs/sub-01_task-Motor_events.tsv
```
onset	duration	trial_type	value
27.328512	10.0	1	1.0
47.382528	10.0	0	1.0
67.33824	10.0	1	1.0
87.392256	10.0	0	1.0
107.347968	10.0	1	1.0
127.401984	10.0	0	1.0
147.357696	10.0	1	1.0
167.313408	10.0	0	1.0
187.367424	10.0	1	1.0
207.323136	10.0	0	1.0
227.377152	10.0	1	1.0
247.332864	10.0	0	1.0
267.38688	10.0	1	1.0
287.342592	10.0	0	1.0
307.396608	10.0	1	1.0
327.35232	10.0	0	1.0
347.308032	10.0	1	1.0
367.362048	10.0	0	1.0
387.31776	10.0	1	1.0
407.371776	10.0	0	1.0
427.327488	10.0	0	1.0
457.310208	10.0	0	1.0

```
## sample sub-01/nirs/sub-01_optodes.tsv
```
name	type	x	y	z
S1	source	-39.835	-9.543	89.911
S2	source	-63.1	23.879	52.682
S3	source	-69.286	-48.011	65.668
S4	source	-84.098	-13.846	24.756
S5	source	38.717	-8.599	90.282
S6	source	62.315	24.986	53.08
S7	source	69.044	-46.885	66.427
S8	source	83.687	-11.831	25.487
D1	detector	-35.971	27.644	77.821
D2	detector	-39.429	-48.345	92.764
D3	detector	-70.634	-11.463	63.077
D4	detector	-77.435	19.001	18.879
D5	detector	35.174	28.261	77.967
D6	detector	38.78	-47.709	93.218
D7	detector	69.701	-9.782	63.617
D8	detector	76.997	20.379	19.465

```
## sample sub-01/nirs/sub-01_coordsystem.json
```
{
  "NIRSCoordinateSystem": "Other",
  "NIRSCoordinateUnits": "mm",
  "NIRSCoordinateSystemDescription": "Optode positions as stored in the source file probe (3-D). The source file does not state the coordinate frame, so it is reported as Other; positions were not transformed or replaced by a template."
}

```
