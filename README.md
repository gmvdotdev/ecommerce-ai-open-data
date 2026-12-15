---
license: cc-by-4.0
pretty_name: GMV E-Commerce AI Open Datasets (Pricing, MCP/Skills & Platform Benchmarks)
language:
  - en
size_categories:
  - n<1K
task_categories:
  - tabular-classification
  - feature-extraction
tags:
  - ecommerce
  - ai-tools
  - model-context-protocol
  - mcp
  - agent-skills
  - shopify
  - woocommerce
  - saas-pricing
  - benchmark
  - gmv
configs:
  - config_name: pricing_index
    data_files:
      - split: train
        path: data/ecommerce-ai-pricing-index.csv
  - config_name: mcp_skills_landscape
    data_files:
      - split: train
        path: data/ecommerce-mcp-and-agent-skills-landscape.csv
  - config_name: platform_ecosystem_comparison
    data_files:
      - split: train
        path: data/ecommerce-platform-ai-ecosystem-comparison.csv
---

# GMV E-Commerce AI Open Datasets (`ecommerce-ai-open-data`)

[![License: CC BY 4.0](https://img.shields.io/badge/License-CC_BY_4.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)
[![Snapshot](https://img.shields.io/badge/snapshot-2026--12--15-blue.svg)](https://gmv.dev/reports)
[![Catalog Size](https://img.shields.io/badge/active_tools-489-10b981.svg)](https://gmv.dev/tools)
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25220811.svg)](https://doi.org/10.5281/zenodo.25220811)

An open, machine-readable **CC-BY 4.0** benchmark collection tracking **489 active e-commerce AI tools, Model Context Protocol (MCP) servers, Agent Skills (`SKILL.md`), and autonomous store agents**, curated and published by **[GMV (`gmv.dev`)](https://gmv.dev/reports)**.

Every file is exported verbatim from GMV's independent, zero-affiliate production catalog and pairs archival reproducibility (with `SHA256SUMS.txt` and `CITATION.cff`) with live auto-updating endpoints at [`https://gmv.dev/reports`](https://gmv.dev/reports).

---

## Snapshot Highlights (`2026-12-15`)

- **Total Active E-Commerce AI Tools:** **489** (354 verified: **303 Checked** + **51 Tested**; 135 Listed)
- **Public Pricing Coverage:** **435** tools with transparent pricing · **$29/mo** median monthly starting price (`n = 293`) · **57.7%** offer a free or freemium tier · **13.4 days** average free trial (`n = 198`)
- **AI-Native Protocol & Agent Adoption:** **129** AI-native tools (**26.4%** of catalog) — **53 MCP servers**, **61 Agent Skills**, and **15 store agents**
- **Cross-Platform Footprint:** **58-column** comparative matrix across Shopify (`371` tools), WooCommerce, Amazon, BigCommerce, and TikTok Shop (28.8% multi-platform tools across the catalog)

---

## Datasets Included

| File | Size | Contents | Live Auto-Updating URL |
|---|---:|---|---|
| `data/ecommerce-ai-pricing-index.csv` | 5,567 B | 28 rows × 13 cols | [Live endpoint](https://gmv.dev/reports/ecommerce-ai-pricing-index.csv) |
| `data/ecommerce-ai-pricing-index.json` | 10,484 B | Structured JSON (10,484 B) | [Live endpoint](https://gmv.dev/reports/ecommerce-ai-pricing-index.json) |
| `data/ecommerce-mcp-and-agent-skills-landscape.csv` | 5,131 B | 30 rows × 12 cols | [Live endpoint](https://gmv.dev/reports/ecommerce-mcp-and-agent-skills-landscape.csv) |
| `data/ecommerce-mcp-and-agent-skills-landscape.json` | 11,714 B | Structured JSON (11,714 B) | [Live endpoint](https://gmv.dev/reports/ecommerce-mcp-and-agent-skills-landscape.json) |
| `data/ecommerce-platform-ai-ecosystem-comparison.csv` | 3,164 B | 5 rows × 58 cols | [Live endpoint](https://gmv.dev/reports/ecommerce-platform-ai-ecosystem-comparison.csv) |
| `data/ecommerce-platform-ai-ecosystem-comparison.json` | 51,992 B | Structured JSON (51,992 B) | [Live endpoint](https://gmv.dev/reports/ecommerce-platform-ai-ecosystem-comparison.json) |

Companion interactive reports & open methodology:
- **Pricing Index Report:** [https://gmv.dev/reports/ecommerce-ai-pricing-index](https://gmv.dev/reports/ecommerce-ai-pricing-index)
- **MCP & Agent Skills Landscape Report:** [https://gmv.dev/reports/ecommerce-mcp-and-agent-skills-landscape](https://gmv.dev/reports/ecommerce-mcp-and-agent-skills-landscape)
- **Platform AI Ecosystem Comparison:** [https://gmv.dev/reports/ecommerce-platform-ai-ecosystem-comparison](https://gmv.dev/reports/ecommerce-platform-ai-ecosystem-comparison)
- **Live Catalog Changelog & RSS:** [https://gmv.dev/changelog](https://gmv.dev/changelog) · [`/changelog.xml`](https://gmv.dev/changelog.xml)
- **Read-Only MCP Query Server:** [`https://mcp.gmv.dev`](https://gmv.dev/mcp) (`dev.gmv/gmv-mcp`)
- **Methodology & Limitations:** See [`METHOD.md`](./METHOD.md) and [`https://gmv.dev/schema`](https://gmv.dev/schema)

---

## Quick Start

### Python (`pandas`)

```python
import pandas as pd

pricing = pd.read_csv("data/ecommerce-ai-pricing-index.csv")
mcp_landscape = pd.read_csv("data/ecommerce-mcp-and-agent-skills-landscape.csv")
platforms = pd.read_csv("data/ecommerce-platform-ai-ecosystem-comparison.csv")

print(platforms[["platform_name", "active_tools", "median_monthly_usd", "mcp_capable_pct"]])
```

### DuckDB (Direct Query)

```sql
SELECT platform_name, active_tools, exclusive_tools, median_monthly_usd, ai_native_share_pct
FROM read_csv_auto('data/ecommerce-platform-ai-ecosystem-comparison.csv')
ORDER BY active_tools DESC;
```

### Verify Checksums

```bash
shasum -a 256 -c SHA256SUMS.txt
```

---

## Citation

If you use these datasets in research, journalism, newsletters, or market analyses, please attribute **GMV (`https://gmv.dev/reports`)** under **CC-BY 4.0**. See [`CITATION.cff`](./CITATION.cff).

```bibtex
@dataset{gmv_ecommerce_ai_open_data_2026,
  author       = {GMV},
  title        = {GMV E-Commerce AI Open Datasets: Pricing Index, MCP \& Agent Skills Landscape, and Platform Ecosystem Comparison},
  year         = 2026,
  month        = dec,
  version      = {1.0.0},
  publisher    = {GMV / CERN Zenodo},
  doi          = {10.5281/zenodo.25220811},
  url          = {https://gmv.dev/reports},
  note         = {Snapshot archived at https://github.com/gmvdotdev/ecommerce-ai-open-data}
}
```

## License

Released under **[Creative Commons Attribution 4.0 International (CC BY 4.0)](./LICENSE)**.
