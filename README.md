# YouTube Kids Content Strategy: Cocomelon vs. Nick Jr. Whitespace Analysis

SIADS 699 Capstone, University of Michigan Master of Applied Data Science

## Project

Which content is associated with strong performance on Cocomelon and Nick Jr., and where is the whitespace?

A video is a **high performer** if its average daily views are at or above the median for its own channel. One interpretable logistic regression is fit per channel, using upload day, upload season, video length (duration bucket), content topic, and upload frequency (uploads per week), with upload year as a control for video age. The whitespace analysis then compares each topic's high-performer rate with its share of the channel's catalog.

## Team

| Part | Owner | Work |
|---|---|---|
| Part 1 | Iris | Data cleaning and feature engineering |
| Part 2 | Mike | Content pillars (topic modeling and labeling) |
| Part 3 | Shay | Modeling (logistic regression, evaluation, robustness, failure analysis) |
| Part 4 | Jason | Competitive (whitespace) analysis and visuals |

## How to Run

Tested with Python 3.12 on Windows. A full run takes about 15–20 minutes on a CPU. The first run also downloads the `all-mpnet-base-v2` embedding model (about 420 MB).

1. Clone the repo and open a terminal in the repo folder.
2. Create and activate a virtual environment:
   ```
   python -m venv .venv
   .venv\Scripts\activate        # Windows
   source .venv/bin/activate     # Mac/Linux
   ```
3. Install the dependencies:
   ```
   pip install -r requirements.txt
   ```
4. Open `analysis_main.ipynb` in Jupyter (`pip install jupyter`, then `jupyter notebook`) or in VS Code with the Jupyter extension. Select the `.venv` kernel.
5. Restart the kernel and run all cells top to bottom.

All file paths are relative to the repo root, so the notebook must be run from this folder.

## Pipeline and Outputs

| Step | Reads | Writes |
|---|---|---|
| Part 1: cleaning | `data/video_data_v2.csv`, `data/video_data_nickjr.csv` | `data/video_data_combined.csv`, `reports/figures/fig1_eda.png` |
| Part 2: topics | `data/video_data_combined.csv`, `data/title_embeddings_combined_v2.npy` | `data/video_data_combined_topics.csv` |
| Part 3: modeling | `data/video_data_combined_topics.csv` | `data/model_outputs/*.csv`, `reports/figures/fig2_coefficients.png` |
| Part 4: whitespace | `data/video_data_combined_topics.csv` | `data/topic_whitespace_stats.csv`, `reports/figures/fig_whitespace_poster.png` |

Title embeddings are cached in `data/title_embeddings_combined_v2.npy`. If the file is missing, Part 2 recomputes it.

Model output tables in `data/model_outputs/`:

- `coef_cocomelon.csv`, `coef_nickjr.csv`: main-model coefficients (log-odds) with 95% bootstrap confidence intervals
- `coef_nickjr_no_topic.csv`: Nick Jr. model without topic, for comparison
- `coef_side_by_side.csv`: both channels in one table
- `cv_scores.csv`: cross-validation scores for each model and the baselines
- `temporal_holdout.csv`: scores from training on the oldest 80% of videos and testing on the newest 20%
- `cutoff_robustness.csv`, `cutoff_scores.csv`: results at the median and top-25% high-performer cutoffs
- `failure_analysis_videos.csv`: the 16 most confident misclassifications

## Repo Structure

```
README.md
requirements.txt
analysis_main.ipynb
data/
  video_data_v2.csv                  raw Cocomelon data
  video_data_nickjr.csv              raw Nick Jr. data
  video_data_combined.csv            cleaned, both channels (Part 1)
  video_data_combined_topics.csv     adds topic labels (Part 2)
  title_embeddings_combined_v2.npy   cached title embeddings (Part 2)
  topic_whitespace_stats.csv         whitespace table (Part 4)
  model_outputs/                     model tables (Part 3)
reports/
  figures/                           report and poster figures
```

## Data Access Statement

The data is public video metadata (titles, descriptions, upload dates, durations, view and like counts, and channel statistics) from two YouTube channels:

- **Cocomelon – Nursery Rhymes:** all videos from February 2015 through May 16, 2026 (1,216 videos)
- **Nick Jr.:** collected August 30, 2026

The data was collected with an Apify YouTube scraper (https://apify.com), which uses the YouTube Data API v3 (https://developers.google.com/youtube/v3). The videos and their metadata belong to YouTube and to the channel owners, and their use is governed by the [YouTube Terms of Service](https://www.youtube.com/t/terms). This repo includes the data for academic, non-commercial reproduction of the analysis only. It is not licensed for redistribution or commercial use.

## Attribution

- **Embedding model:** [`sentence-transformers/all-mpnet-base-v2`](https://huggingface.co/sentence-transformers/all-mpnet-base-v2) (Apache 2.0 license), used in Part 2.
- **Topic modeling:** [BERTopic](https://maartengr.github.io/BERTopic/) (MIT license). Part 2 uses KMeans in place of HDBSCAN, following the BERTopic [clustering documentation](https://maartengr.github.io/BERTopic/getting_started/clustering/clustering.html).
- **Modeling pipeline:** the label mapping (`quick_map`), the regularization (C) grid, the logistic regression pipeline, and the 70/30 train/test split are adapted from a prior SIADS 696 Milestone II project on Cocomelon.

Code adapted from these sources is also credited with in-line comments in `analysis_main.ipynb`.
