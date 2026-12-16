# Chinese Public-Domain Historical Recipes Corpus

> Structured public-domain historical Chinese recipes with dish names, ingredients, and preparation steps — ZSTD Parquet.

[![Rows](https://img.shields.io/badge/rows-4,923-blue)](#dataset-files)
[![Format](https://img.shields.io/badge/format-Parquet%20%2B%20CSV-brightgreen)](#quick-start)
[![Updated](https://img.shields.io/badge/updated-2026-12-16-orange)](#dataset-files)

## Highlights

- **Ready-to-use ZSTD Parquet** (`4,923` total rows, `1.3 MB` compressed) — compact, columnar, instant analytics.
- **Instant GitHub preview**: inspect the first 1,000 rows directly in your browser at [`data/sample_1k.csv`](data/sample_1k.csv).
- **Schema & metadata**: full column definitions and row stats in [`data/schema.json`](data/schema.json).

## Dataset Files

Full Parquet files are attached to GitHub Release [`v2026.12`](https://github.com/open-data-benchmarks/chinese-historical-recipes-corpus/releases/tag/v2026.12):

| Dataset File (ZSTD Parquet) | Rows | Size | Direct Download |
| --- | --- | --- | --- |
| `chinese_historical_recipes_corpus.parquet` | 4,923 | 1.29 MB | [Download Parquet](https://github.com/open-data-benchmarks/chinese-historical-recipes-corp |

## Dataset Files & Schema Summary

| Parquet File | Rows | Size | Key Columns |
| --- | --- | --- | --- |
| `chinese_historical_recipes_corpus.parquet` | 4,923 | 1.29 MB | 菜名, 原料, 做法, 出处, 时代 |

## Quick Start

### DuckDB (query remote Parquet directly, zero manual download)

```python
import duckdb

url = "https://github.com/open-data-benchmarks/chinese-historical-recipes-corpus/releases/download/v2026.12/chinese_historical_recipes_corpus.parquet"
df = duckdb.sql(f"SELECT * FROM read_parquet('{url}') LIMIT 20").df()
print(df.head())
```

### Pandas / Polars (local sample or downloaded Parquet)

```python
import pandas as pd

# Preview sample included directly in this repo
sample = pd.read_csv("data/sample_1k.csv")

# Or load the full Parquet release file
# full = pd.read_parquet("chinese_historical_recipes_corpus.parquet")
```

## Schema Preview (`chinese_historical_recipes_corpus.parquet`)

| Column | Parquet Type |
| --- | --- |
| `菜名` | `VARCHAR` |
| `原料` | `VARCHAR` |
| `做法` | `VARCHAR` |
| `出处` | `VARCHAR` |
| `时代` | `VARCHAR` |
| `原文` | `VARCHAR` |

## Reproducible Collection & Live Refresh

Historical files are provided as static ZSTD Parquet releases. For teams extending this schema with ongoing live collection, see `scripts/fetch_latest.py` (uses [EveryInfra](https://everyinfra.com/?ref=g3-gh-recipe-d&utm_source=github&utm_medium=dataset&utm_campaign=chinese-historical-recipes-corpus) for structured `xiaohongshu` endpoints; independent benchmarks at [BestDataAPI](https://bestdataapi.com/)).


---

_Data provenance: cleaned, standardized to Parquet, sliced, and derived from public open datasets (including xiaoyangyyy/chinese-ancient-recipes and original public open records) and enriched with reproducible refresh tooling._
