# Phase 4 progress

Status: **Phase 4 implementation complete; final notebook validated.**

| Task | Status | Evidence |
|---|---|---|
| 01 Baseline/rubric | Complete | implementation/baseline.md |
| 02 Inputs/validation | Complete | implementation/task02_results.md |
| 03 DBSCAN candidates | Complete | implementation/task03_results.md |
| 04 Spatial evaluation | Complete | implementation/task04_results.md |
| 05 Temporal baselines | Complete | implementation/task05_results.md |
| 06 Isolation Forest decision/comparison | Complete | implementation/task06_results.md |
| 07 Synthesis | Complete | S7 in DMA_Phase4_Modeling.ipynb; implementation/task07_results.md |
| 08 Final validation | Complete | implementation/task08_results.md |

## Known Phase 3 starting state

The last verified Phase 3 execution passed 98 code cells, with zero error outputs and 27 saved figure outputs (14 main groups and 13 appendix figures). Later changes were markdown-only. Inspect current state rather than assuming these counts remain true. No completed Phase 4 work was established when this handoff was written.

## Update format

Date â€” task â€” status â€” files changed â€” checks and actual results â€” unresolved issues â€” next task.

2026-11-24 — Task 01 complete — baseline inventory, rubric map and protected hashes recorded. No existing Phase 4 implementation. References relocated under phase3_revision_tasks; root Phase 3 also inspected. No protected changes. Next: Task 02.

2026-11-24 — Task 02 complete — DMA_Phase4_Modeling.ipynb S1-S2 executed; all four shapes, cohort, land/radians, weekly counts, missing-district reconciliation and eligible lag assertions passed. Tables 1-3 record actual populations, excluded partial weeks and chronological dates. Design frozen before fitting; historical exploration disclosed. — Next: Task 03.

2026-11-24 — Task 03 complete — S3 executed: 28 geographic fits; weighted versus literal event fits at 1 km/50 agree for both populations. Figure 1 and Tables 4-5 inspected; spatial_assignments.csv records every candidate. No source changes. — Next: Task 04.

2026-11-24 — Task 04 complete — S4 executed: Table 6 records sampled non-noise haversine silhouettes with coverage/noise and invalid one-group cases; Table 7 compares nearby radii/density and common event IDs across precision populations. District baseline, original-unit profiles, source examples, two-panel map and equal-duration time restriction saved (Tables 8-11, Figure 2). Reference 1 km/50 remains descriptive; no optimal/stable partition claim. Full profiles and source excerpts retained. — Next: Task 05.

2026-11-24 — Task 05 complete — S5 executed: 8/12/16-week district-specific earlier-only median/MAD for focal counts, political counts and shares; all rows retain raw counts, denominator, baseline, eligibility/reason, score and direction in temporal_scores.csv. Future-data perturbation and strict earlier-history assertions passed. Tables 12-19 cover burden by block/district, common coverage, overlap, rebounds, peaks/non-alert examples and traceable records; Figure 3 preserves gaps/partial exclusion. — Next: Task 06.

2026-11-24 — Task 05 complete — Additional sensitivity evidence: Table 20 compares actual February-April 2025 eight-week upward screens across all windows. The narrow four-versus-four-week rebound tag matches no high alerts and its failure to capture prolonged troughs is explicitly disclosed; no rule was retuned to manufacture matches. — Next: Task 06.

2026-11-24 — Task 06 complete — S6 executed: district-specific earlier-only Isolation Forest, 4 candidates (2 small feature subsets x 32/auto samples), 100 trees and seed 42. Tables 21-22 document feasibility and tuning-only cutoff/choice; forest_frozen_choice.json records frozen settings. Assessment fits/cutoffs unchanged; Table 23 and Figure 4 compare common eligible weeks with 12-week MAD, Tables 24-25 trace examples. Retain MAD primary; forest experimental only, no claimed superiority or label-based metrics. — Next: Task 07.

2026-11-24 — Task 07 complete — S7 appended to DMA_Phase4_Modeling.ipynb; fresh-kernel execution passed. BQ1-BQ5, cross-technique comparison, four recommendations, traceability and limitations cite actual tables/figures. — Next: Task 08.

2026-11-24 — Task 08 complete — Final notebook reopened and validated: 17 cells, 7 code cells executed sequentially, zero error outputs, Tables 1-25 and Figures 1-4 present, all 19 protected hashes unchanged. Four figures visually inspected. Environment versions and limitations recorded in implementation/task08_results.md. Final all-phase integration remains separate.

2026-11-24 — Task 07 complete — S7 synthesis added and fresh-kernel execution passed; every cited Phase 4 quantity checked against Tables 5, 8-9, 14, 18 and 23. Four recommendations, cross-technique table, BQ1-BQ5 and limitations recorded. Final validation remains Task 08. — Next: Task 08.

2026-11-25 — S2 narrative revised for readability; settings and chronology preserved. Only markdown cell 1 changed; the seven executed code cells and saved outputs are unchanged.

2026-11-25 — Clarified Phase 4 data flow and aligned method explanations with Menorias Modules 7 and 9. S1/S2 name all four Phase 2 CSVs and identify the model input at each step; S3/S6 now follow the course sequence and explain geographic/time adaptations. Only markdown cells 0, 1, 4, 12 and 16 changed; seven executed code cells and saved outputs were retained. Phase 3 notebooks remain protected.

2026-11-27 — Revised the Phase 4 walkthrough using Modules 7–9. The notebook now pairs the DBSCAN plot and map with a compact radius comparison and named place, walks through an actual 12-week MAD calculation, and explains forest tuning and an individual flag. Table 23 counts 25 complete assessment weeks per district and lists the September 27 partial week separately. Existing comparison counts agree on all 120 common district-weeks. Table 26 refits the selected forest across five seeds and reports ten pairwise overlaps (Jaccard 0.774–0.963). The project-root fresh-kernel rerun passed all 23 code cells with no saved error or stderr outputs, matched 38 prior exports byte for byte, and verified all 19 protected hashes. Runtime metadata now records Python 3.12.8. MAD remains the primary screen and the forest remains experimental pending independent review.

2026-11-29 — Addressed the Phase 4 rubric review. The standalone notebook verifies four packaged CSVs with relative paths, creates its export directory, clarifies method fit and retrospective assessment, and corrects the S7 evidence links and persistence wording. Created DMA_Master_Submission.ipynb and DMA_Group7_Submission.zip with all four phases, required data, provenance and pinned dependencies. Fresh kernels in a clean package folder completed 39 standalone and 197 master code cells, with zero saved errors or stderr. Forty standalone exports and 36 master numerical exports matched the prior run byte for byte. All four Phase 4 figure images matched between the master and standalone notebooks, and all 19 protected hashes matched. The later ACLED file is aggregate data and cannot recreate the focal event cohort. Untouched evaluation still requires a later event-level export.

2026-12-08 — Updated Phase 4 in the standalone and master notebooks. The full eligible set remains primary, with the precision-1 sensitivity check. The expanded DBSCAN grid contains 56 fits, and weighted and event-row DBSCAN agree at 1 km for 50, 75 and 100 in both populations. The full-set 1 km fits give 43, 38 and 34 groups and 4.2%, 7.6% and 10.9% noise. S5 explains the MAD windows and S7 summarizes the retained 12-week reference. S6 explains pooled alert Jaccard (0.118) and seed repeatability (0.774–0.963). Figure 5 shows the same 120 paired weeks in both notebooks. Fresh-kernel runs completed 40 standalone and 131 master code cells. The checked data and provenance hashes match.

2026-12-08 — Kept the original event-level DBSCAN export and stored the 75/100 assignments in 196 population-coordinate rows. Verified that the compact export reconstructs all 254,226 added event-level assignments exactly and reran both notebooks.
