# Methodology & Data Dictionary (`v1.0.0` — `2026-12-15`)

All three datasets in this repository are exported directly from the live production D1 catalog powering [GMV (`gmv.dev`)](https://gmv.dev) and published under **Creative Commons Attribution 4.0 International (CC-BY 4.0)**.

- **Snapshot timestamp:** `2026-12-15T03:41Z`
- **Live canonical hubs:**
  - [GMV Open Reports Hub](https://gmv.dev/reports)
  - [E-Commerce AI Pricing Index](https://gmv.dev/reports/ecommerce-ai-pricing-index)
  - [E-Commerce MCP & Agent Skills Landscape](https://gmv.dev/reports/ecommerce-mcp-and-agent-skills-landscape)
  - [Platform AI Ecosystem Comparison](https://gmv.dev/reports/ecommerce-platform-ai-ecosystem-comparison)
  - [Open Catalog & Verification Schema](https://gmv.dev/schema)

---

## 1. Inclusion Criteria & Editorial Independence

1. **Active e-commerce scope:** Only active tools (`status = 'active'`) serving e-commerce storefronts, marketplaces, catalog/order/inventory ops, shopping feeds, CRO, customer support, or commerce analytics are included (`N = 489` in `v1.0.0`).
2. **Zero affiliate or pay-to-play distortion:** GMV uses zero affiliate links and does not accept paid placement or sponsored overrides inside benchmark aggregates.
3. **Three-tier verification model:**
   - **`Listed`** (`135` tools): Publicly verified live product with structured catalog fields, awaiting maker/editor deep audit.
   - **`Checked`** (`303` tools): Pricing, platform evidence URLs, and permissions reviewed against official docs, app store listings, or direct founder confirmation.
   - **`Tested`** (`51` tools): Hands-on functional verification (for MCP servers and Agent Skills, schema/tool execution or container inspection).

---

## 2. Metric Definitions

- **Public Pricing (`withPublicPricing = 435`):** Tools with a verifiable free tier or numeric starting price in USD (`model` in `free`, `freemium`, `subscription`, `usage`, `one_time`). Contact-sales/custom-only entries are retained in total counts but excluded from numeric monthly medians.
- **Monthly Starting Price Median (`$29/mo`, `n = 293`):** Computed strictly over tools with a published positive monthly USD starting price; annual-only or one-time pricing is not coerced into monthly averages without explicit monthly billing.
- **AI-Native Tools (`129` / `26.4%`):** Union of Model Context Protocol servers (`mcp = 53`), Agent Skills (`skill = 61`), and autonomous store agents (`agent = 15`).
- **Platform Mapping (`453` explicitly mapped tools):** Platform associations distinguish `verified_links` (backed by a store listing or official integration doc URL) from `claim_only_links` (vendor-stated compatibility without a verifiable public app listing).
- **Write-Access Risk (`write_access_tools`):** Counts tools whose documented or verified integration requires store/account mutation scopes rather than strictly read-only scopes. Unverified entries are never assumed read-only.

---

## 3. Known Limitations

- **Self-reported & evolving SaaS tiers:** SaaS vendors change prices and trial lengths frequently. Each JSON file records `generatedAt`, and the live `https://gmv.dev/reports/*.json` endpoints refresh continuously as automated audits and founder confirmations land in [gmv.dev/changelog](https://gmv.dev/changelog).
- **Platform skew:** Shopify currently accounts for the largest share of indexed tools (`371 / 489`, `75.9%`), reflecting the density of public Shopify App Store and Sidekick/MCP integrations relative to closed enterprise ecosystems.
- **No PII:** Zero user emails, personal names, or private store telemetry are included.

---

## 4. Reproducibility & Integrity

Verify all six snapshot files against `SHA256SUMS.txt`:

```bash
shasum -a 256 -c SHA256SUMS.txt
```
