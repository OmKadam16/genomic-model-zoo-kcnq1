# KCNQ1 data inventory for model 3

Read 2026-12-14 from the MaveDB pages (not downloaded: the sandbox cannot reach mavedb.org, so files must be attached by hand). Gene: KCNQ1, 676 residues (MaveDB reference, untagged WT). Status tags: **verified** = read on the page; **to check** = not read yet.

## A. Harvey et al. 2026 maps on MaveDB (verified)

Paper: Harvey ML et al., "Multimodal KCNQ1 Variant-Effect Maps Define Ion Channel Mechanisms and Disease Risk", Circulation, online 2026-10-20, doi 10.1161/CIRCULATIONAHA.126.080900, PMID 42899351. Earlier preprint: PMC12724399. HEK293 landing pad, 13,403 protein-coding variants (library 13,706 variants, 97% coverage), four pooled assays.

| Score set | Assay | Variants |
|---|---|---|
| urn:mavedb:00001320-a-1 | function, variant only (growth under ML277, R-L3, ouabain, 28 days) | 13,403 |
| urn:mavedb:00001321-a-1 | surface abundance, variant only (myc tag, FACS) | 13,403 |
| urn:mavedb:00001319-a-1 | function with WT co-expressed (heterozygous) | 13,403 |
| urn:mavedb:00001322-a-1 | surface abundance with WT co-expressed | 13,403 |

- Licence: **CC0 verified for 00001320-a-1** ("no special data usage policies"). The other three: **to check** before use.
- Columns in the function set: hgvs_pro, score, SE. Scores are normalised so median synonymous = 1 and median early nonsense = 0. 1,389 variants have no score (NA); 15 start/stop losses.
- Authors' ClinGen-style calibration (maveLLR, missense, ClinVar Jan 2026 controls) on the function set, 10,957 variants with a call: PS3 strong 1,367, PS3 moderate 658, PS3 supporting 315, no evidence 1,025, BS3 supporting 1,409, BS3 moderate 6,183. So about 21% abnormal among called variants. 2,446 are NA in the calibration. The authors say function (variant-only) separated pathogenic from benign controls best of the four assays.
- Published after AlphaMissense (2023) and ESM, so those tools cannot have seen these labels.

## B. Other KCNQ1 / KCNE1 data (to check)
- urn:mavedb:00000094-a-15: normalised currents of 62 KCNQ1 missense SNVs, homozygous, published Jun 2022 (listed under a KCNQ4 experiment, so the title may be a mislabel). Small external check.
- KCNE1 maps (urn:mavedb:00000674-a/b/c, ~2,500 variants): a different gene, not for model 3.
- Classification models for KCNQ1 variants separating functional and trafficking effects (PubMed 42479828): prior model to benchmark against, **to read**.

## C. Inputs we still need (not on MaveDB)
- AlphaFold model of KCNQ1 (UniProt Q9NR82) as PDB for the spatial buffer. The monomer only; subunit contacts are not covered (same limit as model 2).
- AlphaMissense per-protein table for Q9NR82 (AlphaFold DB `AF-Q9NR82-F1-aa-substitutions.csv`).
- ClinVar missense for KCNQ1 for the concordance check.
- ESM features: computed on Kaggle with the model 2 pipeline (`esm_features.py`). KCNQ1 is 676 aa, under the 1,022-token limit, so no windowing is needed.
