# YouTube Kids Content Strategy: Cocomelon vs. Nick Jr. Whitespace Analysis

SIADS 699 Capstone

## Project
Which content and publishing characteristics are associated with above-normal video performance on Cocomelon and Nick Jr., and where is the whitespace?

A video is a "high performer" if its average daily views are at or above the median for its own channel. One interpretable logistic regression is fit per channel.

## Data
Dataset was collected via Apify. Channels: Cocomelon and Nick Jr. (Nick Jr. pulled Aug 30, 2026).

- Raw: `data/video_data_v2.csv` (Cocomelon), `data/video_data_nickjr.csv` (Nick Jr.)
- Derived: `data/video_data_combined.csv` (cleaned, both channels), `data/video_data_combined_topics.csv` (adds content pillar / show group), `data/title_embeddings_combined_v2.npy` (cached title embeddings), `data/model_outputs/` (coefficient and score tables)

## How to Run
Open `analysis_main.ipynb` and run cells top to bottom. The notebook was built in Google Colab and expects this folder in Google Drive at `MyDrive/Capstone/youtube-kids-content-strategy/`.

## Repo Structure
```
README.md
requirements.txt
analysis_main.ipynb
data/
  model_outputs/
```
