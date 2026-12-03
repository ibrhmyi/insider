# PMITC v2.0.0 Upload Checklist (Owner Runs Every Command)

> **Never** store, commit, or paste API tokens (Kaggle, Hugging Face, Zenodo) in git or chat. Authenticate locally via CLI login or environment variables in your own shell.

---

## Folder Mapping

`python3 dataset/build/v1/upload_copies.py` builds the dereferenced upload copies under `dataset/upload/`:

| Platform | Local folder / file | Notes |
|---|---|---|
| **Hugging Face** | `dataset/upload/hf/` | Full folder tree (`data/`, `docs/`, `benchmarks/`, `notebooks/`, `README.md` with HF YAML header, `MANIFEST.json`). Target repo: `ibrhmyi/pmit`. |
| **Kaggle** | `dataset/upload/kaggle/` | Flat folder-prefixed filenames (`data__cases.parquet`, `docs__CODEBOOK.md`, …) + `dataset-metadata.json` (`id`: `brahimy/pmit-dataset`). |
| **Zenodo** | `dataset/upload/zenodo/pmitc-v2.0.0.zip` *(+ `.sha256`)* | Single CRC-checked archive (~3.93 GB) containing `pmitc-v2.0.0/<file>` for every file in `MANIFEST.json`. |

---

## Step 0: Pre-Upload Verification (Mandatory)

1. Confirm `dataset/release/MANIFEST.json` shows `"version": "2.0.0"` and `dataset/release/dataset-metadata.json` shows `"id": "brahimy/pmit-dataset"`.
2. Build fresh upload copies from the synced `dataset/release/` tree:
   ```bash
   python3 dataset/build/v1/upload_copies.py
   ```
3. Recompute and verify **every** SHA-256 across `hf/`, `kaggle/`, and the Zenodo `.zip` against `MANIFEST.json`:
   ```bash
   python3 dataset/release_prep/verify_upload.py \
     --manifest dataset/release/MANIFEST.json \
     --upload-root dataset/upload
   ```
   *(Do **not** proceed unless it prints `VERIFICATION PASSED` and exits with code 0.)*

---

## Step 1: Kaggle Upload (Private First, Then Public)

**Folder used:** `dataset/upload/kaggle/`

### 1a. Install / authenticate Kaggle CLI locally
```bash
pip install --upgrade kaggle
# Ensure ~/.kaggle/kaggle.json exists with chmod 600 (never commit it)
chmod 600 ~/.kaggle/kaggle.json
```

### 1b. Create the dataset as **PRIVATE** first
*(Kaggle `datasets create` defaults to private; never pass `--public` until preview passes.)*
```bash
kaggle datasets create \
  -p dataset/upload/kaggle \
  --dir-mode skip
```

### 1c. Verify private preview on Kaggle web UI
- Open `https://www.kaggle.com/datasets/brahimy/pmit-dataset`.
- Confirm all tables preview cleanly (no broken Parquet columns, `README` renders, licence shows **CC-BY-4.0**, zero personal names visible).

### 1d. Publish (switch from Private → Public)
- In the Kaggle UI: **Settings → Sharing → Public** (only after private preview passes).

### 1e. Future patch versions (e.g., `v2.0.1` with Zenodo DOI)
```bash
kaggle datasets version \
  -p dataset/upload/kaggle \
  -m "PMITC v2.0.1: add Zenodo concept and version DOI to dataset card" \
  --dir-mode skip
```

---

## Step 2: Hugging Face Upload

**Folder used:** `dataset/upload/hf/`

### 2a. Install / authenticate Hugging Face CLI locally
```bash
pip install --upgrade "huggingface_hub[cli]"
hf auth login
```

### 2b. Create dataset repository (private first, then make public)
```bash
hf repo create ibrhmyi/pmit --repo-type dataset --private
```

### 2c. Upload the verified `hf/` directory (large Parquet files use Xet/LFS automatically)
```bash
hf upload-large-folder ibrhmyi/pmit dataset/upload/hf \
  --repo-type dataset \
  --commit-message "PMITC v2.0.0 release"
```

### 2d. Tag the release commit & switch visibility to Public
```bash
hf repo tag create ibrhmyi/pmit v2.0.0 --repo-type dataset
# After checking the Dataset Viewer in private mode:
# In HF web UI: Settings -> Change repository visibility -> Public
```

---

## Step 3: Zenodo Upload (CC-BY-4.0, Concept DOI + Version DOI)

**File used:** `dataset/upload/zenodo/pmitc-v2.0.0.zip` (and `pmitc-v2.0.0.zip.sha256`)

> **Concept DOI rule:** Zenodo automatically mints **two** DOIs on the first publication: a **Concept DOI** (`10.5281/zenodo.<CONCEPT_ID>`, always resolving to the latest version) and a **Version DOI** (`10.5281/zenodo.<VERSION_ID>`, pinned to `v2.0.0`). Publish all later versions (`v2.0.1`, etc.) using **New Version** on the same Zenodo record so every release lives under the **same Concept DOI**.

### 3a. Recommended: Zenodo Web UI (simplest and safest for 3.93 GB zip)
1. Sign in at [https://zenodo.org/](https://zenodo.org/) (or test first on [https://sandbox.zenodo.org/](https://sandbox.zenodo.org/)).
2. Click **New upload**:
   - Upload `dataset/upload/zenodo/pmitc-v2.0.0.zip` and `dataset/upload/zenodo/pmitc-v2.0.0.zip.sha256`.
   - **Resource type:** Dataset.
   - **Title:** `PMITC: Prediction-Market Informed-Trading Casebook`
   - **Version:** `2.0.0`
   - **Licence:** `Creative Commons Attribution 4.0 International (CC-BY-4.0)`.
   - **Creators:** `Yildiz, Ibrahim` (with ORCID if you have one).
   - **Related identifiers:** GitHub repo `https://github.com/ibrhmyi/pmit` (`isSupplementTo`), upstream `TimeSeventeen/Polymarket-v1` (`isDerivedFrom`).
   - Click **Publish** to mint both the Version DOI and the Concept DOI.

---

## Step 4: Post-Upload Verification Checklist

- [ ] **Hugging Face Dataset Viewer loads:** Open `https://huggingface.co/datasets/ibrhmyi/pmit`, verify the Dataset Viewer renders `cases`, `claims`, `wallets`, `markets`, `episodes`, `controls`, `kalshi_markets`, and `kalshi_market_minutes` without YAML/schema errors, and verify `load_dataset("ibrhmyi/pmit", "wallets", split="train")` works in a fresh Python session.
- [ ] **Kaggle preview works:** Open `https://www.kaggle.com/datasets/brahimy/pmit-dataset`, confirm the file list, column previews, licence badge (**CC-BY-4.0**), and rendered card all look clean; switch from **Private → Public**.
- [ ] **Zenodo DOI resolves:** Open both `https://doi.org/<ZENODO_CONCEPT_DOI>` and `https://doi.org/<ZENODO_VERSION_DOI>` in an incognito browser window; confirm they resolve to the published Zenodo record and that the displayed checksum matches `pmitc-v2.0.0.zip.sha256`.
- [ ] **Add DOI into dataset card & `CITATION.cff` as `v2.0.1`:**
  1. Insert the minted Concept DOI and Version DOI into `CITATION.cff`, `dataset/release/docs/CITATION.cff`, `dataset/release/README.md`, and `dataset/release/dataset-metadata.json`.
  2. Bump version to `2.0.1` (patch release — data tables unchanged), rebuild `MANIFEST.json` and upload copies, re-run `verify_upload.py`.
  3. Push the patch update to GitHub, Hugging Face (`v2.0.1`), and Kaggle (`kaggle datasets version`).
