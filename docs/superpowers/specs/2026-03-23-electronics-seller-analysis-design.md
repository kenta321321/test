# Design Spec: Electronics Seller/Reseller Expected Return Analysis
**Date:** 2026-03-23
**Status:** Approved (v2 — post spec-review fixes)

---

## 1. Purpose

Produce a case-by-case seller/reseller analysis of all 6 electronic product categories from `Electronics_Industry_Research_2026.md`, tailored for:

- **Market:** Indonesia (domestic) + online-only (no physical store overhead)
- **Channels:** Multi-platform online — Tokopedia, Shopee, Lazada, TikTok Shop, WhatsApp/social commerce
- **Capital Tiers:** A (IDR 0–80 juta / ~$0–5K) and B (IDR 80–800 juta / ~$5K–50K)
- **Risk Profiles:** Conservative, Balanced, Aggressive (all three modeled per tier)
- **Exchange Rate Assumption:** IDR 16,000 / USD 1

---

## 2. Output File Structure

```
expected_return/
├── 00_overview.md                     Master ranking + optimal allocation table
├── 01_accessories.md                  Cases, screen protectors, chargers, earbuds, power banks
├── 02_refurbished.md                  Certified pre-owned smartphones
├── 03_smartphones.md                  New phone reselling (mid-range focus)
├── 04_wearables.md                    Smartwatches, TWS earbuds, fitness trackers
├── 05_laptops_ai_pc.md                AI laptops, gaming laptops
├── 06_tablets.md                      iPad, Samsung Tab, budget tablets
└── 07_capital_allocation_calculator.md  IDR allocation matrix per tier + risk profile
```

---

## 3. Per-Product File Template

Each file (`01_` through `06_`) uses this structure:

### Section 1: Product Overview
- What it is, Indonesia market size, growth rate, competition level, key brands

### Section 2: Capital Tier Entry Analysis
- Tier A: Viable? Minimum inventory required, minimum SKU count, supplier options (Tokopedia grosir, Shopee Mall, 1688/Alibaba agent)
- Tier B: Viable? Minimum inventory, SKU count, supplier options

### Section 3: Scenario Analysis (3 risk profiles × 2 tiers = 6 combinations)
For each combination: Conservative / Balanced / Aggressive × Tier A / Tier B:
- Starting capital deployed (IDR)
- Inventory composition (what to buy, quantities)
- Projected monthly revenue (IDR)
- Gross margin % and IDR gross profit per month (using per-sub-category margins from Section 6)
- Monthly net profit (after platform fees per channel mix in Section 6, shipping, returns per Section 7)
- Break-even point (weeks or months)
- 6-month cumulative return (IDR)
- 12-month cumulative return (IDR)
- ROI % at 12 months

**Non-viable tier handling:** If a product category is Not Recommended for a given tier (see Section 10), the corresponding scenario rows must still appear but with a clearly labeled stub: "Not modeled — see Go/No-Go verdict in Section 10." Do not leave blank rows or omit the section entirely, as this creates structural inconsistency across files.

### Section 4: Risk/Reward Ratio
- Quantified as: Expected 12-month return / Maximum realistic downside
- Expressed as X:1 ratio with explanation

### Section 5: Best Case (top ~20% outcome)
- What conditions must be true, IDR figures, timeline

### Section 6: Base Case (most likely outcome)
- IDR figures, timeline, key assumptions

### Section 7: Worst Case (tail risk, bottom ~10% outcome)
- What can go wrong, IDR loss scenario, recovery path

### Section 8: Channel Strategy
- Which platforms to prioritize per risk profile, with per-channel fee applied (see Section 6 fee table)
- Posting frequency, content type, pricing per channel
- COD vs prepaid split for Indonesia context

### Section 9: Indonesia-Specific Risks
- Gray market / parallel imports
- Counterfeit goods (especially accessories)
- Temu/AliExpress/Pinduoduo undercutting
- COD fraud / return abuse
- Logistics complexity outside Java
- Currency (IDR vs USD cost exposure)

### Section 10: Go / No-Go Verdict
- Tier A: [Go] / [Conditional] / [No-Go] + one-line rationale
- Tier B: [Go] / [Conditional] / [No-Go] + one-line rationale

---

## 4. Overview File (`00_overview.md`)

Contains:
- Product ranking table: all 6 categories ranked by risk-adjusted 12-month return for each tier
- Top 3 picks for Tier A (under IDR 80 juta)
- Top 3 picks for Tier B (IDR 80–800 juta)
- Optimal capital allocation table — for IDR 5M / 10M / 25M / 50M / 80M / 100M / 150M / 200M / 250M / 500M / 800M starting capital
- Combined portfolio simulation: 12-month projection for a mixed portfolio
- Quick-reference risk matrix: 6 products × 3 risk profiles, using symbol notation:
  - [Go] = Recommended
  - [Cond] = Conditional
  - [No-Go] = Not Recommended

---

## 5. Capital Allocation Calculator (`07_capital_allocation_calculator.md`)

A lookup table with the following breakpoints (chosen to cover common real-world Tier A and Tier B amounts, including the IDR 80M tier boundary and common mid-Tier-B amounts):

| Starting Capital (IDR) | Conservative Mix | Balanced Mix | Aggressive Mix |
|---|---|---|---|
| 5 juta | ... | ... | ... |
| 10 juta | ... | ... | ... |
| 25 juta | ... | ... | ... |
| 50 juta | ... | ... | ... |
| 80 juta (Tier A ceiling / Tier B floor) | ... | ... | ... |
| 100 juta | ... | ... | ... |
| 150 juta | ... | ... | ... |
| 200 juta | ... | ... | ... |
| 250 juta | ... | ... | ... |
| 500 juta | ... | ... | ... |
| 800 juta | ... | ... | ... |

Each cell shows: product allocation % breakdown + projected 12-month gross profit + ROI %.

---

## 6. Calculation Methodology

### Revenue Model
- Monthly revenue = (units sold/month) × (avg selling price IDR)
- Units sold estimated from inventory turn target: **60–90 day maximum stock turn** (sourced from Risk Register R-12 in the research report as the recommended operational ceiling for inventory obsolescence risk; used here as the upper-bound assumption for base case velocity, not a measured market average — conservative scenarios use 90-day turns, aggressive scenarios use 45-day turns)

### Cost Stack (per unit)
```
Cost of Goods (COGS)
+ Platform commission (per channel mix — see fee table below)
+ Shipping subsidy / ongkir (est. IDR 8,000–15,000/order)
+ Returns/COD rejection rate (per category — see Section 7)
+ Packaging (IDR 1,000–5,000/unit)
= Total landed cost per unit sold
```

### Per-Platform Fee Table
| Platform | Commission | Notes |
|---|---|---|
| Shopee | 3–6% | Blended avg 4.5% |
| Tokopedia | 3–5% | Blended avg 4% |
| Lazada | 4–7% | Blended avg 5.5% |
| TikTok Shop | 3–5% + creator fees | Model at 5% total blended |
| WhatsApp/direct | 0% | No platform fee; add COD logistics cost |

**Blended platform fee per risk profile:**
- Conservative (Shopee + Tokopedia only): 4.25% blended
- Balanced (Shopee + Tokopedia + TikTok Shop): 4.5% blended
- Aggressive (all 5 platforms active): 5.0% blended

### Gross Margin by Sub-Category (Retailer Level, from Research Section 11.2)

**Accessories — modeled per sub-category, not as a single blended range:**
| Sub-Category | Retailer GM Range | Used in Scenario Model |
|---|---|---|
| Protective cases | 35–60% | Conservative 40%, Balanced 50%, Aggressive 58% |
| Screen protectors | 40–65% | Conservative 45%, Balanced 55%, Aggressive 63% |
| TWS earbuds (premium) | 25–45% | Conservative 28%, Balanced 35%, Aggressive 43% |
| Wireless chargers | 28–40% | Conservative 30%, Balanced 35%, Aggressive 38% |
| Power banks | 22–35% | Conservative 24%, Balanced 28%, Aggressive 33% |
| Cables/adapters | 15–25% | Conservative 17%, Balanced 20%, Aggressive 24% |

**Other categories:**
| Category | Retailer GM Range | Used in Scenario Model |
|---|---|---|
| Certified refurbished smartphones | 40–55% | Conservative 42%, Balanced 48%, Aggressive 54% |
| Smartphones new (mid-range $300–800) | 12–18% | Conservative 13%, Balanced 15%, Aggressive 17% |
| Wearables — smartwatches (premium) | 18–30% | Conservative 20%, Balanced 24%, Aggressive 28% |
| Wearables — TWS earbuds | 25–45% | Same as Accessories TWS table above |
| Wearables — fitness trackers | 18–28% | Conservative 20%, Balanced 23%, Aggressive 27% |
| AI Laptops (Copilot+) | 14–20% | Conservative 15%, Balanced 17%, Aggressive 19% |
| Gaming Laptops | 16–22% | Conservative 17%, Balanced 19%, Aggressive 21% |
| Tablets (premium — iPad, Samsung Tab) | 12–18% | Conservative 13%, Balanced 15%, Aggressive 17% |

**Note on TWS earbuds placement:** TWS earbuds appear in both `01_accessories.md` (as an accessories sub-category) and `04_wearables.md` (as a wearable sub-segment per research Section 3.5.2). Both files will model them using identical margin inputs. The capital allocation calculator (`07_`) will treat them as a single SKU type to avoid double-counting in portfolio simulations.

---

## 7. Constraints & Assumptions

- No physical store overhead (online-only)
- Supplier: domestic (Tokopedia grosir, Shopee Mall) for Tier A; import-capable (1688 agent, freight forwarder) for Tier B
- No employees assumed for Tier A; 1–2 for Tier B (not modeled as fixed cost — kept pre-tax)
- All projections are pre-tax
- Return / COD rejection rates by category:
  | Category | Return Rate |
  |---|---|
  | Accessories | 3% |
  | Refurbished smartphones | 4% |
  | Smartphones (new) | 5% |
  | Wearables | 3% |
  | Laptops | 2% |
  | Tablets | 2% |
  - The 3–8% range in the cost stack formula refers to the spread across all categories and risk profiles; 8% is not assigned to any specific category. Use the per-category rates above as the authoritative inputs.

---

## 8. Out of Scope

- B2B enterprise / government tenders
- Physical store operations
- Private label / white-label brand building (mentioned as future opportunity only)
- Manufacturing or importing at container scale
- Capital tiers C ($50K+) and D ($500K+)
- Color-coded or HTML-formatted output (all files are plain Markdown; use [Go] / [Cond] / [No-Go] symbol notation throughout)
