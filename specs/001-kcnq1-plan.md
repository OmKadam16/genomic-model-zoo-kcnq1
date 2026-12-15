# Spec 001: KCNQ1 model 3, plan

Status: PLAN, not approved. Nothing is trained. Numbers marked "to set" are decided after looking at non-test data only, as in model 2.

## Goal
Rank all 12,844 possible KCNQ1 missense variants (676 x 19) by probability of abnormal channel function, with calibration reported either way. Research use only.

## Lessons carried over from model 2
- Pre-register before opening the test; one test, used once.
- Block split (20-residue blocks, seeded) with 10-residue and 12 A buffers; report the CI by block bootstrap, since the test has about 12 independent blocks, not thousands of variants.
- Recalibrate AlphaMissense the same way before comparing calibration.
- Set the pass bar from a power calculation on non-test data, before the test is opened.
- Publish honest wording ("ranking improved, calibration not shown") if a bar is missed.

## Labels
- Primary: variant-only function score (00001320-a-1), missense only. Abnormal threshold: the authors' calibrated PS3 classes, to be mapped to a score cut-off from the data (to set, non-test data only).
- Secondary heads, reported not required: surface abundance (00001321-a-1), and the dominant-negative signal (heterozygous function minus variant-only), if the licence allows.
- Limit to state in the card: the assay is growth under drug selection in HEK293 cells, not patch clamp, so the claim is "probability of abnormal function in this assay", not disease.

## Milestones
- M0 data: attach the CSVs, AF PDB and AlphaMissense table; count missense, check reference mismatches, define labels, run `make_splits.py` (ported from model 2).
- M1 baselines on non-test data: AlphaMissense, ESM, BLOSUM, hydrophobicity.
- M2 features and model: reuse model 2 pipeline; ESM on Kaggle.
- M3 pre-registration freeze, then one-shot test.
- M4 Rust engine, MCP server, Hugging Face card with tables and figures.

## Open questions
- Licence of the three other score sets.
- Whether to add the 62-variant current set as an external check.
- Whether heterozygous / dominant-negative is worth a second model.
