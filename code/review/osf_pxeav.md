VERDICT: FIX

# QA review: osf_pxeav (iTBS fNIRS, ages and hemispheres; SNIRF, converter 4efc8a880f, config osf_pxeav.json)

## Summary
The signal copy is sound: 98/98 SNIRF files round-trip exactly and MNE reads them. The subject and condition layout is wrong. Subjects come from the two-letter folder codes, so 4 pairs of different participants with the same code are merged: 49 subjects instead of the 53 subject numbers in the file names. The study's two design factors are dropped. Hemisphere (Left/Right DLPFC iTBS session) becomes `run-1`/`run-2`/`run-3`, and age group (YOUNG/MIDDLE/OLDER) is not recorded. The README calls the paper unconfirmed, yet the release ships its PDF and a README that cites it. All of these are config fixes.

## Findings

### P1
1. **Different participants merged into one subject**: convert.py:476-498 (`auto:folder` grouping on the bare folder name; the Labeler maps the same folder code to the same p### across parents).
   - Evidence: every recording file name starts with a subject number. There are 53 distinct numbers, each with one consistent code/age/group. 4 folder codes each cover 2 different numbers, for example the same code under `Left Hemisphere/MIDDLE` and `Left Hemisphere/OLDER`. Output: 49 subjects (53 - 4). Each merged subject holds up to 4 runs from 2 people.
   - Fix: `subject_regex` `/(\d+)[A-Za-z][^/]*\.snirf$` (the source subject number; a plain numeric code, no initials or age) plus `subjects_expected` 53. Tested on the census paths: 98 recordings, 53 subjects, every file matched.
2. **Hemisphere condition lost (shows up only as a run index)**:
   - Evidence: the source tree is `Left Hemisphere/...` and `Right Hemisphere/...`. The source README (Docs/README_iTBS_fNIRS_2025.docx) lists "Hemisphere: Left vs. Right DLPFC" as an experimental condition. Output names are `task-unknown_run-1/-2/-3`, with no hemisphere anywhere. Run numbers depend on path sort order and on the merge in finding 1; sub-p001, for example, has run-1 and run-3.
   - Fix: `session_regex` `/(Left|Right) Hemisphere/` with `entities_from_full_path: true` (convert.py:126). The flag is needed because the YOUNG.7z members' inner path has no hemisphere folder. Tested: Left 53, Right 45, no duplicate (sub, ses) keys, so no run entity is needed.

### P2
3. **Age group missing from participants.tsv**: the study's main factor (title: "age ... differences"), given by the folders `YOUNG`/`MIDDLE`/`OLDER` and in the source README (Young 19-25, Middle 45-60, Older 60+).
   - Fix: `group_regex` `/(YOUNG|MIDDLE|OLDER)/`. Tested: 23/15/15, one group per subject.
4. **README paper statement is wrong and contradicts itself**: dataset_text.py (paper link and known-gaps text).
   - Evidence: the README says "Candidate paper (census link probable, not confirmed)" and, under Known gaps, "no associated paper identified". The release contains `Paper/Miller et al (2025a).pdf`, and the source README's Citation section cites doi:10.1016/j.neuroscience.2025.10.006.
   - Fix: `paper_doi` `10.1016/j.neuroscience.2025.10.006` (evidence: source README citation and the paper PDF in the release).
5. **Task label `unknown` and undocumented events**:
   - Evidence: the source README says the tasks are attention cueing, inhibition, Corsi working memory and sequence learning, recorded before and after iTBS. Stim names are single letters (A-L), and their mapping to task and before/after is not stated in the files.
   - Fix: `task` `itbscognitive` (or a curator's choice) and an `events_note`. Mapping letters to tasks needs the authors or the paper's methods.
6. **The source states MNI coordinates but they are not used**: the `iTBS_fNIRS_2025.xlsx` sheet "MNI coordinates" (per the source README) gives MNI source-detector positions. The output only has the 2-D layout with unit n/a. This is correct as far as it goes, but it could be improved (NEEDS_CODE 1). Until then, say so in the README via `not_converted_note`.

### P3
7. The 2 "failed" files are `probe.snirf` probe definitions, not empty recordings, and one of them created label p016, which has no data. Exclude them (`exclude_regex` `(?i)/probe\.snirf$`) and drop `allow_failures`. Known gaps currently states this gap twice (the generic line plus the config line).
8. Device is given by the paper only (Artinis Oxymon Mk II, 12 channels). It could be added through `sidecar_extra` with a "paper" label; optional.
9. aux1..aux8 are present in the SNIRF files (kept), but neither the README nor nirs.json mentions them. `probe/sourceLabels` has 6 labels for 8 source positions (a source-file issue, kept unchanged); worth one line in known_gaps.
10. Authors: the paper/source README cite 4 authors, the repository lists 1 creator (validator TOO_FEW_AUTHORS). Keep the repository creators unless the curator decides otherwise.

## Checks performed
- Read the packet, the gate and conversion reports, the config, subject_map.tsv (code lengths only), the census row and the measure3 record (100 snirf, 97 nirs; every subject/hemisphere with a .nirs file also has a snirf file; I did not compare their data).
- Read the code: convert.py `select_recordings`/`entities`/`Labeler`/auto-folder subject choice/group_regex.
- Parsed the subject number, hemisphere and age group from every census path. Initials and ages in the file names were not copied here.
- Used h5py (read-only) on 2 output SNIRFs: every string dataset (metaDataTags reduced; SubjectID is the BIDS label; stim names A-L; aux names generic). No initials or ages in the output; the date day is 01. Note that the forbidden-token scan checked only 1 token, because the codes are 2 letters long, so this manual check is the only privacy evidence for the codes.
- Read the source README docx and the paper PDF (text extraction, first pages) for the design, device and citation.

## Not covered
- Did not read the meaning of stim letters A-L or the participant count stated in the paper, and did not open the xlsx sheets. Did not check every output SNIRF.

## NEEDS_CODE
1. Use the MNI coordinates stated in a source table (xlsx sheet) for optodes.tsv/coordsystem (MNI), recording the sheet as evidence.
2. Auto-folder subject grouping should use the full parent path (or warn) when the same folder name appears under different parents.

## PROPOSED_CONFIG
```json
{
  "exclude_regex": "(?i)/probe\\.snirf$",
  "entities_from_full_path": true,
  "subject_regex": "/(\\d+)[A-Za-z][^/]*\\.snirf$",
  "session_regex": "/(Left|Right) Hemisphere/",
  "group_regex": "/(YOUNG|MIDDLE|OLDER)/",
  "subjects_expected": 53,
  "subjects_evidence": "53 distinct subject numbers at the start of the recording file names (each with one consistent group); folder codes are not unique across age groups",
  "task": "itbscognitive",
  "paper_doi": "10.1016/j.neuroscience.2025.10.006",
  "events_note": "Stimulus names are single letters (A-L) as stored in the source files; per the source README the recordings cover attention cueing, inhibition, Corsi working memory and sequence learning before and after iTBS; the letter-to-task mapping is not stated in the release.",
  "participants_note": [
    "group is the age group from the source folders (YOUNG 19-25, MIDDLE 45-60, OLDER 60+ years per the source README).",
    "Sessions Left and Right are the hemisphere (left or right DLPFC iTBS and recording) from the source folders."
  ],
  "not_converted_note": "The source spreadsheet iTBS_fNIRS_2025.xlsx (group-level GLM results and MNI coordinates of the source-detector positions) and the Homer .nirs files (one per recording that also has a SNIRF file) are not converted.",
  "known_gaps": [
    "probe.snirf files in the release are probe definitions without signal data and are not converted",
    "the SNIRF probe lists 6 source labels for 8 source positions (as in the source files)"
  ]
}
```
