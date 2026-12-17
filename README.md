# Suno AI Music Prompts, Genres & Audio Captions Dataset

> Structured generative AI music prompts, style tags, lyrics metadata, and captions from Suno — ZSTD Parquet.

[![Rows](https://img.shields.io/badge/rows-256-blue)](#dataset-files)
[![Format](https://img.shields.io/badge/format-Parquet%20%2B%20CSV-brightgreen)](#quick-start)
[![Updated](https://img.shields.io/badge/updated-2026-12-17-orange)](#dataset-files)

## Highlights

- **Ready-to-use ZSTD Parquet** (`256` total rows, `0.0 MB` compressed) — compact, columnar, instant analytics.
- **Instant GitHub preview**: inspect the first 1,000 rows directly in your browser at [`data/sample_1k.csv`](data/sample_1k.csv).
- **Schema & metadata**: full column definitions and row stats in [`data/schema.json`](data/schema.json).

## Dataset Files

Full Parquet files are attached to GitHub Release [`v2026.12`](https://github.com/everyinfra/suno-ai-music-prompts-captions/releases/tag/v2026.12):

| Dataset File (ZSTD Parquet) | Rows | Size | Direct Download |
| --- | --- | --- | --- |
| `SunoCaps_dataset.parquet` | 256 | 0.02 MB | [Download Parquet](https://github.com/everyinfra/suno-ai-music-prompts-captions/releases/d |

## Dataset Tables & Compression Summary

| Parquet File | Rows | Size | Key Columns |
| --- | --- | --- | --- |
| `SunoCaps_dataset.parquet` | 256 | 0.02 MB | ytid_V, Comments, Emotion, Extra_emotion, aspect_version |

## Quick Start

### DuckDB (query remote Parquet directly, zero manual download)

```python
import duckdb

url = "https://github.com/everyinfra/suno-ai-music-prompts-captions/releases/download/v2026.12/SunoCaps_dataset.parquet"
df = duckdb.sql(f"SELECT * FROM read_parquet('{url}') LIMIT 20").df()
print(df.head())
```

### Pandas / Polars (local sample or downloaded Parquet)

```python
import pandas as pd

# Preview sample included directly in this repo
sample = pd.read_csv("data/sample_1k.csv")

# Or load the full Parquet release file
# full = pd.read_parquet("SunoCaps_dataset.parquet")
```

## Schema Preview (`SunoCaps_dataset.parquet`)

| Column | Parquet Type |
| --- | --- |
| `ytid_V` | `VARCHAR` |
| `Comments` | `VARCHAR` |
| `Emotion` | `VARCHAR` |
| `Extra_emotion` | `VARCHAR` |
| `aspect_version` | `VARCHAR` |
| `caption_version` | `VARCHAR` |
| `shorth_aspect` | `VARCHAR` |
| `short_caption` | `VARCHAR` |
| `Instrumental` | `VARCHAR` |
| `aspect_list` | `VARCHAR` |
| `caption` | `VARCHAR` |
| `column11` | `VARCHAR` |
| `column12` | `VARCHAR` |
| `column13` | `VARCHAR` |
| `column14` | `VARCHAR` |
| `column15` | `VARCHAR` |
| `column16` | `VARCHAR` |
| `column17` | `VARCHAR` |

## Query Live Updates Directly from AI Agents & API

Use these Parquet files for historical baselines, and query today's live incremental records straight via [EveryInfra Unified Data API & MCP](https://everyinfra.com/?ref=g3-gh-sunoai-b&utm_source=github&utm_medium=dataset&utm_campaign=suno-ai-music-prompts-captions) — Track live AI-generated music trends across YouTube, TikTok, and Reddit via EveryInfra API.

```bash
export EVERYINFRA_API_KEY="your_key"
python3 scripts/fetch_latest.py
```


---

_Data provenance: cleaned, standardized to Parquet, sliced, and derived from public open datasets (including public Kaggle dataset miguelcivit/sunocaps and original public platform records) and enriched with reproducible refresh tooling._
