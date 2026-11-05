VERIFY: RESOLVED
P1-1 RESOLVED config code/f39c2bb7ec/scripts/fnirs_bids/configs/osf_pxeav.json subject_regex "/(\d+)[A-Za-z][^/]*\.snirf$", subjects_expected 53; bids/ has 53 sub-* dirs, 98 snirf, conv/subject_map.tsv 53 data rows; no duplicate (sub, ses) keys.
P1-2 RESOLVED config session_regex "/(Left|Right) Hemisphere/" with entities_from_full_path true; bids has 53 *_ses-Left_task-itbscognitive_nirs.snirf and 45 *_ses-Right_task-itbscognitive_nirs.snirf, no run entity (matches the review's tested Left 53 / Right 45); age group via group_regex "/(YOUNG|MIDDLE|OLDER)/".
Gate: STATE last line 2026-11-05T02:53:49Z gated_ok; snapshot converter_commit f39c2bb7ec.
