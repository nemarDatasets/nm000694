# Review packet: osf_pxeav

- cid: osf:pxeav | family: snirf | census format: nirs; snirf | device: unknown | licence: CC-BY-4.0 | census hours 93.66 | census participants unknown
- BIDS tree: /voyager/ceph/groups/sdp190/bpinto/fnirs-bids-20261104/work/osf_pxeav/bids
- converter snapshot: /voyager/ceph/groups/sdp190/bpinto/fnirs-bids-20261104/code/f39c2bb7ec/scripts/fnirs_bids (commit f39c2bb7ec)
- dataset config: /voyager/ceph/groups/sdp190/bpinto/fnirs-bids-20261104/code/f39c2bb7ec/scripts/fnirs_bids/configs/osf_pxeav.json

## Gate report
```json
{
 "id": "osf_pxeav",
 "validator": {
  "rc": 0,
  "errors": 0,
  "warnings": 2942,
  "codes": {
   "warning:SIDECAR_KEY_RECOMMENDED": 2058,
   "warning:JSON_KEY_RECOMMENDED": 883,
   "warning:TOO_FEW_AUTHORS": 1
  },
  "schema": "1.2.7",
  "validator": null
 },
 "roundtrip": {
  "n": 98,
  "ok": 98,
  "data_exact": 98,
  "n_times_ok": 98,
  "time_equal": 98,
  "mne_ok": 98
 },
 "events": {
  "expected": 1820,
  "tsv": 1820,
  "src_stim_rows": 2693,
  "duplicate_rows": 873,
  "placeholder_rows": 0,
  "from_source_events_tsv": 0
 },
 "warnings": [],
 "privacy": {
  "n_files": 594,
  "findings": 0,
  "kinds": {},
  "tokens_checked": 0
 },
 "files": 594,
 "bytes": 1133913896,
 "subjects": 53,
 "hours": 93.663,
 "verdict": "GATE_OK",
 "reasons": []
}
```
## Conversion report summary
- selected format snirf; formats seen {'snirf': 98, 'nirs': 97, 'duplicates_by_fingerprint': 0, 'added_from_listing': 0, 'listing_copies': 15}; selected 98; ok 98; fail 0; subjects 53 (census measured unknown); hours 93.663; subject rules {'bids': 98}
- errors: 0
- first and last recordings (of 98):
  - {"bids": "sub-43/ses-Left/nirs/sub-43_ses-Left_task-itbscognitive_nirs.snirf", "n_times_src": 32404, "n_times_out": 32404, "n_ch_src": 24, "data_exact": true, "time_equal": true, "events_src": 18, "events_tsv": 18, "events_from": "snirf_stim", "fs": 10.0, "duration_s": 3240.4, "pos_dim": 2, "mne_ok": true, "edits": {"subject_id": 1, "date": 1, "dropped_tags": 2, "kept_tags": 4, "extra_nirs_blocks": 0, "renamed_block": 0}, "notes": [], "types": {"NIRSCWAMPLITUDE": 24}}
  - {"bids": "sub-15/ses-Left/nirs/sub-15_ses-Left_task-itbscognitive_nirs.snirf", "n_times_src": 35694, "n_times_out": 35694, "n_ch_src": 24, "data_exact": true, "time_equal": true, "events_src": 18, "events_tsv": 18, "events_from": "snirf_stim", "fs": 10.0, "duration_s": 3569.4, "pos_dim": 2, "mne_ok": true, "edits": {"subject_id": 1, "date": 1, "dropped_tags": 2, "kept_tags": 4, "extra_nirs_blocks": 0, "renamed_block": 0}, "notes": [], "types": {"NIRSCWAMPLITUDE": 24}}
  - {"bids": "sub-38/ses-Left/nirs/sub-38_ses-Left_task-itbscognitive_nirs.snirf", "n_times_src": 32733, "n_times_out": 32733, "n_ch_src": 24, "data_exact": true, "time_equal": true, "events_src": 18, "events_tsv": 18, "events_from": "snirf_stim", "fs": 10.0, "duration_s": 3273.3, "pos_dim": 2, "mne_ok": true, "edits": {"subject_id": 1, "date": 1, "dropped_tags": 2, "kept_tags": 4, "extra_nirs_blocks": 0, "renamed_block": 0}, "notes": [], "types": {"NIRSCWAMPLITUDE": 24}}
  - {"bids": "sub-55/ses-Right/nirs/sub-55_ses-Right_task-itbscognitive_nirs.snirf", "n_times_src": 41042, "n_times_out": 41042, "n_ch_src": 24, "data_exact": true, "time_equal": true, "events_src": 18, "events_tsv": 18, "events_from": "snirf_stim", "fs": 10.0, "duration_s": 4104.2, "pos_dim": 2, "mne_ok": true, "edits": {"subject_id": 1, "date": 1, "dropped_tags": 0, "kept_tags": 4, "extra_nirs_blocks": 0, "renamed_block": 0}, "notes": [], "types": {"NIRSCWAMPLITUDE": 24}}
  - {"bids": "sub-63/ses-Right/nirs/sub-63_ses-Right_task-itbscognitive_nirs.snirf", "n_times_src": 31928, "n_times_out": 31928, "n_ch_src": 24, "data_exact": true, "time_equal": true, "events_src": 20, "events_tsv": 20, "events_from": "snirf_stim", "fs": 10.0, "duration_s": 3192.8, "pos_dim": 2, "mne_ok": true, "edits": {"subject_id": 1, "date": 1, "dropped_tags": 0, "kept_tags": 4, "extra_nirs_blocks": 0, "renamed_block": 0}, "notes": [], "types": {"NIRSCWAMPLITUDE": 24}}
- aggregates over recordings: {'data_exact': 98, 'time_equal': 98, 'mne_ok': 98, 'optodes_differ_from_first_run': 0, 'pos_dim_2': 98, 'events_from_snirf_stim': 98}

## Tree (top level + first subject; tree total 594 files)
- README
- code
- dataset_description.json
- participants.json
- participants.tsv
- sub-06
- sub-07
- sub-14
- sub-15
- sub-17
- sub-20
- sub-21
- sub-23
- sub-26
- sub-30
- sub-31
- sub-32
- sub-33
- sub-34
- sub-35
- sub-36
- sub-37
- sub-38
- sub-39
- sub-40

## dataset_description.json
```
{
  "Name": "Exploring age and hemispheric differences in cortical plasticity after iTBS using fNIRS",
  "BIDSVersion": "1.10.0",
  "DatasetType": "raw",
  "License": "CC-BY-4.0",
  "Authors": [
    "Burke, Melanie Rose"
  ],
  "ReferencesAndLinks": [
    "https://doi.org/10.17605/osf.io/pxeav",
    "https://osf.io/pxeav",
    "https://doi.org/10.1016/j.neuroscience.2025.10.006"
  ],
  "GeneratedBy": [
    {
      "Name": "fnirs_bids converter (ieeg-discovery-agent, scripts/fnirs_bids)",
      "Version": "f39c2bb7ec",
      "CodeURL": "https://github.com/bruAristimunha/ieeg-discovery-agent/tree/fnirs-bids/scripts/fnirs_bids",
      "Description": "Conversion of the public release to BIDS-NIRS for a private NEMAR copy"
    }
  ],
  "SourceDatasets": [
    {
      "DOI": "doi:10.17605/osf.io/pxeav",
      "URL": "https://osf.io/pxeav"
    }
  ],
  "HowToAcknowledge": "Please cite the original data release and the associated paper (doi:10.1016/j.neuroscience.2025.10.006)."
}

```
## participants.tsv
```
participant_id	group
sub-06	OLDER
sub-07	MIDDLE
sub-14	OLDER
sub-15	MIDDLE
sub-17	OLDER
sub-20	OLDER
sub-21	MIDDLE
sub-23	MIDDLE
sub-26	OLDER
sub-30	OLDER
sub-31	MIDDLE
sub-32	OLDER
sub-33	OLDER
sub-34	OLDER
sub-35	OLDER
sub-36	OLDER
sub-37	MIDDLE
sub-38	MIDDLE
sub-39	OLDER
sub-40	OLDER
sub-41	OLDER
sub-43	MIDDLE
sub-46	OLDER
sub-47	MIDDLE
sub-48	MIDDLE
sub-49	MIDDLE
sub-50	MIDDLE
sub-51	MIDDLE
sub-52	MIDDLE
sub-53	MIDDLE
sub-54	YOUNG
sub-55	YOUNG
sub-56	YOUNG
sub-57	YOUNG
sub-58	YOUNG
sub-59	YOUNG
sub-60	YOUNG
sub-61	YOUNG
sub-62	YOUNG
sub-63	YOUNG
sub-64	YOUNG
sub-65	YOUNG
sub-66	YOUNG
sub-67	YOUNG
sub-68	YOUNG
sub-69	YOUNG
sub-70	YOUNG
sub-71	YOUNG
sub-72	YOUNG
sub-73	YOUNG
sub-74	YOUNG
sub-75	YOUNG
sub-76	YOUNG

```
## participants.json
```
{
  "participant_id": {
    "Description": "BIDS subject label (source code kept when it is a plain code; otherwise replaced by p### to avoid identifying names)"
  },
  "group": {
    "Description": "Group as given in the source"
  }
}

```
## README
```
# Exploring age and hemispheric differences in cortical plasticity after iTBS using fNIRS

Private NEMAR copy of a public fNIRS data release, converted to BIDS-NIRS (BIDS 1.10, SNIRF). It is not for publication by this deposit; please obtain and cite the original release.

## Original description (repository metadata, shortened)

Establishing how intermittent theta burst stimulation (iTBS) affects heamodynamic responses to cognitive tasks in the brain and interacts with

## Source

- Repository: osf (osf:pxeav)
- Dataset DOI: https://doi.org/10.17605/osf.io/pxeav
- URL: https://osf.io/pxeav
- Creators (repository metadata): Burke, Melanie Rose
- Publication year: 2026
- Licence stated by the source: CC-BY-4.0 (https://creativecommons.org/licenses/by/4.0/legalcode)
- Associated paper: doi:10.1016/j.neuroscience.2025.10.006 (Exploring age and hemispheric differences in cortical plasticity after iTBS using fNIRS) [dataset config (reviewed)]

## Contents of this copy

- Recordings converted: 98 of 98 selected (snirf files in the release); subjects: 53; total duration: 93.663 h.
- fNIRS recording files found by the census, by format: {'snirf': 98, 'nirs': 97, 'listing_copies': 15}. Only the snirf files were converted.
- Other files in the release, not converted (file type: count, from the census inventory): {'mat': 249, 'nirs': 111, 'inp': 44, 'orig': 15, 'sd': 6, 'cfg': 6, 'xlsx': 5, 'log': 2, 'png': 2, 'bat': 2, 'vox': 2, 'fw_all_start': 1, 'fw_all_stop': 1, 'pdf': 1, 'docx': 1}. They stay available from the source repository.
- The source spreadsheet iTBS_fNIRS_2025.xlsx (group-level GLM results and MNI coordinates of the source-detector positions) and the Homer .nirs files (one per recording that also has a SNIRF file) are not converted.
- Tasks (BIDS task labels): itbscognitive.
- Wavelengths (census, nm): 762; 847.
- Signal type (census): raw CW intensity (Homer .nirs d); raw CW intensity (SNIRF dataType 1).
- BIDS channel types in the converted files (channel count over all runs): {'NIRSCWAMPLITUDE': 2352}. channels.tsv units are n/a unless the SNIRF file states a dataUnit.

## Participants

- participants.tsv lists the 53 converted subjects. Columns group come from the source participants.tsv or the recording file headers (53 subjects).
- group is the age group from the source folders (YOUNG 19-25, MIDDLE 45-60, OLDER 60+ years per the source README).
- Sessions Left and Right are the hemisphere (left or right DLPFC iTBS and recording) from the source folders.

## Conversion

- SNIRF files were copied object by object (signals, time, probe, stimuli and auxiliary groups unchanged). Only /nirs/metaDataTags was rewritten: SubjectID set to the BIDS label, MeasurementDate reduced to year-month-01 (or set to unknown when the tag held no date), and tags outside a technical allow-list (units, manufacturer, model, software version, measurement time of day) dropped.
- Subject labels: plain source codes are kept; other source codes (names, initials, dates in folder names) are replaced by p###. The source-file -> BIDS mapping is kept by the depositor and not included.
- No signal was filtered, resampled, cropped or rescaled. The conversion was checked by re-reading every output SNIRF and comparing samples, time vector and channel list with the source file (all equal), and by counting events independently in the source.
- 98 of 98 converted files open with mne.io.read_raw_snirf (MNE-Python).
- Original files are not included under sourcedata/ in this copy (they keep acquisition dates and source folder names that this copy removes); they remain available from the source repository.

## Optode positions

- The source files store a flat 2-D probe layout (z = 0 or 2-D arrays only). optodes.tsv gives x, y of that layout with z n/a; these are layout coordinates, not anatomical positions.
- Census position class: (b) 3D positions, subject/unstated frame.

## Events

- 1820 events over all runs, one events.tsv per run with events; trial_type is the stimulus name in the source file.
- 873 stimulus rows repeat another row exactly (the source files carry duplicate stim groups, as Homer3 exports do); each event is listed once in events.tsv. The SNIRF files keep the source stim groups.
- Stimulus names are single letters (A-L) as stored in the source files; per the source README the recordings cover attention cueing, inhibition, Corsi working memory and sequence learning before and after iTBS; the letter-to-task mapping is not stated in the release.
- Condition labels found by the census: J; I; E; F; A; B; H; C; G; D; A1; G1.

## Known gaps

- probe.snirf files in the release are probe definitions without signal data and are not converted.
- the SNIRF probe lists 6 source labels for 8 source positions (as in the source files).


```
## sample sub-06/ses-Left/nirs/sub-06_ses-Left_task-itbscognitive_nirs.json
```
{
  "TaskName": "itbscognitive",
  "SamplingFrequency": 10.0,
  "NIRSChannelCount": 24,
  "NIRSSourceOptodeCount": 8,
  "NIRSDetectorOptodeCount": 3,
  "RecordingDuration": 3643.6,
  "RecordingType": "continuous"
}

```
## sample sub-06/ses-Left/nirs/sub-06_ses-Left_task-itbscognitive_channels.tsv
```
name	type	source	detector	wavelength_nominal	units	status
S1_D1 761	NIRSCWAMPLITUDE	S1	D1	761.5	n/a	good
S2_D1 761	NIRSCWAMPLITUDE	S2	D1	761.5	n/a	good
S2_D2 761	NIRSCWAMPLITUDE	S2	D2	761.5	n/a	good
S3_D2 761	NIRSCWAMPLITUDE	S3	D2	761.5	n/a	good
S3_D3 761	NIRSCWAMPLITUDE	S3	D3	761.5	n/a	good
S4_D3 761	NIRSCWAMPLITUDE	S4	D3	761.5	n/a	good
S5_D1 761	NIRSCWAMPLITUDE	S5	D1	761.5	n/a	good
S6_D1 761	NIRSCWAMPLITUDE	S6	D1	761.5	n/a	good
S6_D2 761	NIRSCWAMPLITUDE	S6	D2	761.5	n/a	good
S7_D2 761	NIRSCWAMPLITUDE	S7	D2	761.5	n/a	good
S7_D3 761	NIRSCWAMPLITUDE	S7	D3	761.5	n/a	good
S8_D3 761	NIRSCWAMPLITUDE	S8	D3	761.5	n/a	good
S1_D1 847	NIRSCWAMPLITUDE	S1	D1	847.0	n/a	good
S2_D1 847	NIRSCWAMPLITUDE	S2	D1	847.0	n/a	good
S2_D2 847	NIRSCWAMPLITUDE	S2	D2	847.0	n/a	good
S3_D2 847	NIRSCWAMPLITUDE	S3	D2	847.0	n/a	good
S3_D3 847	NIRSCWAMPLITUDE	S3	D3	847.0	n/a	good
S4_D3 847	NIRSCWAMPLITUDE	S4	D3	847.0	n/a	good
S5_D1 847	NIRSCWAMPLITUDE	S5	D1	847.0	n/a	good
S6_D1 847	NIRSCWAMPLITUDE	S6	D1	847.0	n/a	good
S6_D2 847	NIRSCWAMPLITUDE	S6	D2	847.0	n/a	good
S7_D2 847	NIRSCWAMPLITUDE	S7	D2	847.0	n/a	good
S7_D3 847	NIRSCWAMPLITUDE	S7	D3	847.0	n/a	good
S8_D3 847	NIRSCWAMPLITUDE	S8	D3	847.0	n/a	good

```
## sample sub-06/ses-Left/nirs/sub-06_ses-Left_task-itbscognitive_events.tsv
```
onset	duration	trial_type	value
301.1	10.0	A1	1.0
723.2	10.0	B1	1.0
834.4	10.0	G1	1.0
892.3	10.0	H1	1.0
1111.0	10.0	F1	1.0
1175.3	10.0	E1	1.0
1329.2	10.0	C1	1.0
1603.7	10.0	D1	1.0
2113.4	10.0	I	1.0
2307.1	10.0	J	1.0
2512.6	10.0	G2	1.0
2574.2	10.0	H2	1.0
2718.9	10.0	F2	1.0
2780.0	10.0	E2	1.0
2920.8	10.0	C2	1.0
3196.6	10.0	D2	1.0
3303.7	10.0	A2	1.0
3623.4	10.0	B2	1.0

```
## sample sub-06/ses-Left/nirs/sub-06_ses-Left_optodes.tsv
```
name	type	x	y	z	template_x	template_y	template_z
S1	source	-98.98	24.7485	n/a	n/a	n/a	n/a
S2	source	-49.49	24.7485	n/a	n/a	n/a	n/a
S3	source	0.0	24.7485	n/a	n/a	n/a	n/a
S4	source	49.49	24.7485	n/a	n/a	n/a	n/a
S5	source	-98.98	-24.7485	n/a	n/a	n/a	n/a
S6	source	-49.49	-24.7485	n/a	n/a	n/a	n/a
S7	source	0.0	-24.7485	n/a	n/a	n/a	n/a
S8	source	49.49	-24.7485	n/a	n/a	n/a	n/a
D1	detector	-74.235	0.0	n/a	n/a	n/a	n/a
D2	detector	-24.7485	0.0	n/a	n/a	n/a	n/a
D3	detector	24.7485	0.0	n/a	n/a	n/a	n/a

```
## sample sub-06/ses-Left/nirs/sub-06_ses-Left_coordsystem.json
```
{
  "NIRSCoordinateSystem": "Other",
  "NIRSCoordinateUnits": "n/a",
  "NIRSCoordinateSystemDescription": "Only a flat 2-D probe layout (x, y; z absent or 0) is stored in the source file; z is n/a. These are layout coordinates, not anatomical positions, so no unit is given."
}

```
