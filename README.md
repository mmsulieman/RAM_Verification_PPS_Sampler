
# Kebele-level PPS Village & Household Sampler (Streamlit)

### Now with One‑click Bulk Pack Export (per‑village ZIP: CSV + PDF)

This app performs:
1) **PPS village selection** at kebele level (Systematic or Independent PPS)
2) **Systematic household sampling** within each sampled village (Eligible / Non‑eligible)
3) **Bulk Pack export**: per‑village **CSV** plus **PDF field sheet** zipped for field teams

## Run locally
```bash
python -m venv .venv
# Windows
.venv\Scriptsctivate
# macOS/Linux
source .venv/bin/activate

pip install -r requirements.txt
streamlit run app.py
```

## Deploy on Streamlit Cloud
- Push this folder to GitHub
- On https://streamlit.io/cloud → **New app** → pick repo/branch and `app.py` → **Deploy**

## Inputs
- **Village frame (Excel/CSV):** `Woreda | Kebele | Village | HHs`
- **Roster (Excel/CSV):** `Woreda | Kebele | Village | Eligibility | HH_ID | Household Head Name | Phone | Other ID`
- **(Optional) Quotas (Excel/CSV):** `Woreda | Kebele | Village | nE | nNE`

## Outputs
- `Sampled_Villages.csv` and `Sampled_Villages.xlsx (Diagnostics)`
- `HH_Sample.csv` and `HH_Sample.xlsx (HH_Summary)`
- `Bulk_Pack.zip` containing folders for each Village with CSV + PDF field sheet

## Notes
- PDFs generated with `reportlab` (lightweight)
- Folder structure options: `kebele` (Kebele/Village), `woreda` (Woreda/Kebele/Village), `flat`
- Replace placeholders in `assets/` with official `wfp_logo.png` and `favicon.png`
