# 2026_BSKY_discourse_analysis
Scripts and outputs for Bluesky analysis Dec 2024 - Jan 2026, made for master's thesis in digital humanities.


| Script | What it does |
|--------|--------------|
| `00_post_fetcher.ipynb` | Fetches posts from the Bluesky API and writes the raw corpus to JSONL. |
| `01_make_label_sample.py` | Draws a stratified, engagement-weighted sample from the corpus for manual labelling. |
| `02_label_app.py` | Streamlit app for manually assigning stance and narrative regime labels to the sample. |
| `03_train_models.py` | Trains stance and regime classifiers over sentence-transformer embeddings; outputs model files and a metrics JSON. |
| `04_apply_models.py` | Applies the trained classifiers to the full corpus; writes classified posts, monthly trends, and per-cell exemplars. |
| `05_analyse_and_plot.py` | Generates corpus-level summary tables and figures from the trends CSV. |
| `06_audit_analyse.py` | Runs keyness, temporal-term, and prolific-author analyses on the classified corpus. |
| `07_co_labels.py` | Computes regime co-labelling statistics across the classified corpus. |
| `config.py` | Shared constants: file paths, label schema, model name, and sampling and inference settings. |