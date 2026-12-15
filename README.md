# genomic-model-zoo-kcnq1

Model 3 of the open Genomic Model Zoo: a fast, open KCNQ1 (Kv7.1, long QT syndrome type 1) missense model. Research use only.

Status: **M0, planning.** Nothing is trained. See `specs/001-kcnq1-plan.md` and `docs/kcnq1_data_inventory.md`.

Sibling models: SCN5A (released), KCNH2 (released, https://huggingface.co/OmKadam16/kcnh2-trafficking-v3).

Method (same as model 2): pre-registered one-shot test on held-out residue blocks with a spatial buffer, comparison against AlphaMissense on the same variants, calibration reported either way, a Rust engine and an MCP server for offline use.
