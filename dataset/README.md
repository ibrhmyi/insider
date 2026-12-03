# PMIT Dataset (`dataset/`)

This directory contains the complete **PMIT Dataset v2.0.0** build pipeline, pre-registered protocol, frozen v2 coverage merge, automated test suite, and release package.

- **Start here:** [`release/README.md`](release/README.md) (full dataset card, table counts, benchmark ranges, and limitations).
- **Protocol & schema:** [`PROTOCOL.md`](PROTOCOL.md) (v1.0 + amendments `A1`–`A70`), [`release/docs/CODEBOOK.md`](release/docs/CODEBOOK.md), [`release/docs/DATASHEET.md`](release/docs/DATASHEET.md).
- **Rebuilding the full 3.93 GB package from scratch:** [`release/docs/REBUILD.md`](release/docs/REBUILD.md) (~7 hours, ~45 GB working disk).
- **Licence-conservative rebuild script:** [`release_safe/scripts/rebuild_data_api_fills.py`](release_safe/scripts/rebuild_data_api_fills.py) (re-fetches `data_api_v2` fills directly from the public Polymarket Data API).
- **Distribution:**
  - Hugging Face (full 3.93 GB): https://huggingface.co/datasets/ibrhmyi/pmit
  - Kaggle (full 3.93 GB): https://www.kaggle.com/datasets/brahimy/pmit-dataset
  - Zenodo (core 264 MB archive + DOI): https://doi.org/10.5281/zenodo.24785363
- **Audit logs:** Independent reviews are in [`logs/review_v15.md`](logs/review_v15.md), [`logs/review_v2_merge.md`](logs/review_v2_merge.md), and [`logs/review_v20.md`](logs/review_v20.md).
