# Capital Allocation Calculator — Indonesia Electronics Reseller
## Portfolio Lookup Table: 11 Capital Breakpoints × 3 Risk Profiles

> **Series:** Indonesia Electronics Seller/Reseller — Expected Return Analysis
> **Currency:** IDR (Indonesian Rupiah)
> **Exchange Rate:** IDR 16,000 / USD 1
> **Analysis Date:** March 2026
> **Source Files:** 01_accessories · 02_refurbished · 03_smartphones · 04_wearables · 05_laptops_ai_pc · 06_tablets

---

## How to Use This Calculator

### Purpose

This calculator answers the question: **"I have IDR X to invest — how should I allocate it across categories?"**

For each of the 11 capital breakpoints, three pre-computed portfolio allocations are provided — Conservative, Balanced, and Aggressive — with projected 12-month gross profit, 12-month net profit, and ROI%.

Capital allocations shown are starting recommendations, not rigid rules — adjust based on local supplier availability and market conditions.

### Methodology

1. **Category ROI% rates** are extracted directly from the scenario models in files 01–06. Each category's Tier A rate (used for breakpoints IDR 5M–80M) and Tier B rate (used for IDR 100M–800M) are applied to the relevant allocation slice.
2. **Weighted 12M Net Profit** = Sum of (allocation% × capital × category ROI%)
3. **12M Net Profit = sum(allocation% × capital × category_ROI%); 12M Gross Profit = 12M Net ÷ 0.65** (Net ≈ Gross × 65% per plan specification)
4. **ROI%** = 12M Net ÷ Starting Capital × 100
5. All projections are **pre-tax**.

### Category ROI% Reference (Used in Calculations)

| Category | Tier A Conservative | Tier A Balanced | Tier A Aggressive | Tier B Conservative | Tier B Balanced | Tier B Aggressive |
|---|---|---|---|---|---|---|
| **Accessories** | 43.7% | 238.5% | 485.7% | 46.6% | 301.3% | 607.2% |
| **Refurbished** | 165.6% | 327.2% | 565.0% | 176.9% | 349.1% | 602.7% |
| **Wearables** | 64.6% | 159.7% | 346.5% | 64.6% | 159.7% | 346.5% |
| **Tablets** | 20.2% | 42.1% | 75.4% | 23.6% | 48.4% | 81.7% |
| **Smartphones (New)** | 8.8% | 24.7% | 48.7% | 8.7% | 23.0% | 46.5% |
| **Laptops** | [No-Go] | [No-Go] | [No-Go] | 35.5% | 67.4% | 107.0% |

### Category Eligibility by Tier

**Tier A breakpoints (IDR 5M, 10M, 25M, 50M, 80M):**
- Eligible: Accessories, Refurbished Smartphones, Wearables, Tablets [Cond], Smartphones New [Cond]
- **Laptops: [No-Go] at Tier A.** Minimum viable laptop deployment requires IDR 100M+ (see 05_laptops_ai_pc.md Section 2).

**Tier B breakpoints (IDR 100M, 150M, 200M, 250M, 500M, 800M):**
- All categories eligible
- **Conservative Tier B:** Laptops excluded (R/R 0.79:1 — below 1:1 threshold). Smartphones New Conservative excluded (R/R 0.22:1).
- **Balanced/Aggressive Tier B:** Laptops included from IDR 250M+ (meaningful allocation threshold).

### Minimum Viable Allocation per Category

Do not allocate less than these floor amounts per category. Below-floor allocations produce insufficient SKU depth and negate the scenario ROI rates modeled in files 01–06.

| Category | Min Viable Allocation | Notes |
|---|---|---|
| **Accessories** | IDR 3,000,000 | Minimum for 3–4 SKUs (cases, screen protectors, 1 cable type) |
| **Refurbished** | IDR 15,000,000 | Minimum for 2–3 units; below this, sourcing risk is too concentrated |
| **Wearables** | IDR 10,000,000 | Minimum for 2 sub-segments (fitness trackers + 1 TWS SKU) |
| **Tablets** | IDR 25,000,000 | Minimum for 3 bundled units (Samsung Tab A9 + accessories) |
| **Smartphones (New)** | IDR 35,000,000 | Minimum for 6 units; below this ROI drops below 10% |
| **Laptops** | IDR 100,000,000 | Hard floor — entire category minimum; do not sub-allocate below IDR 100M |

### TWS Earbuds Double-Counting Note

TWS earbuds are modeled in both **04_wearables.md** and **01_accessories.md** with identical margin inputs. In portfolio simulations, count TWS earbuds **only once**:
- When targeting the **Aggressive profile**, count TWS earbuds under Wearables (where the aggressive TWS-heavy mix drives the 346.5% ROI rate).
- When targeting the **Conservative or Balanced profile** with Accessories as the primary allocation, include TWS earbuds under Accessories (not additionally under Wearables).

Failure to apply this rule will double-count TWS capital and overstate available portfolio funds.

### All Projections Are Pre-Tax

All 12M Net Profit figures are pre-income tax. Indonesian resellers operating as individual UMKM operators are subject to a 0.5% final income tax on gross turnover (PP 55/2022 threshold: annual turnover ≤ IDR 4.8 billion). For planning purposes, apply a 0.5% haircut to gross turnover, not to net profit. At the portfolio scale modeled here, the tax impact is minor relative to operating margin variance.

---

## Tier A Breakpoints (IDR 5M – IDR 80M)

### Allocation Logic — Tier A

**Conservative:** 50% Refurbished + 50% Accessories
Rationale: Both categories carry R/R ≥ 2.9:1 at Conservative scenario. Tablets (R/R 0.58:1 Conservative) and Smartphones New (R/R 0.22:1) are excluded per the R/R <2:1 filter. This two-category anchor maximises risk-adjusted return at small capital.

**Balanced:** 40% Refurbished + 35% Accessories + 25% Wearables
Rationale: Three-category diversification. Wearables Balanced (R/R 6.4:1) anchors the mix. Refurbished remains the heaviest weight due to highest absolute ROI at Balanced tier (327.2%).

**Aggressive:** 60% Refurbished + 40% Wearables (TWS-heavy)
Rationale: Two-category concentration on the highest Aggressive ROI rates available at Tier A. Refurbished Aggressive = 565.0% ROI; Wearables Aggressive (TWS-heavy) = 346.5% ROI. No Accessories in Aggressive to avoid TWS double-count and keep capital concentration maximum.

---

### IDR 5 juta

| Risk Profile | Allocation | 12M Gross (IDR) | 12M Net (IDR) | ROI% |
|---|---|---|---|---|
| Conservative | 50% Refurbished + 50% Accessories | 8,050,000 | 5,232,500 | 104.7% |
| Balanced | 40% Refurbished + 35% Accessories + 25% Wearables | 19,560,000 | 12,714,000 | 254.3% |
| Aggressive | 60% Refurbished + 40% Wearables (TWS-heavy) | 36,738,000 | 23,880,000 | 477.6% |

**Notes:** At IDR 5M, Conservative is a tight deployment — IDR 2.5M each into Refurbished and Accessories. Refurbished IDR 2.5M is below the IDR 15M minimum viable floor; treat this as a **learning-only entry** into the Refurbished category (1 low-cost Samsung A-series Grade B unit). Accessories IDR 2.5M is also below the IDR 3M floor for full SKU coverage; limit to 2 SKUs (cases + cables). Aggressive ROI% of 477.6% at this scale reflects the category's modeled rate but requires near-perfect sourcing execution with very limited inventory depth — treat as indicative, not guaranteed.

---

### IDR 10 juta

| Risk Profile | Allocation | 12M Gross (IDR) | 12M Net (IDR) | ROI% |
|---|---|---|---|---|
| Conservative | 50% Refurbished + 50% Accessories | 16,100,000 | 10,465,000 | 104.7% |
| Balanced | 40% Refurbished + 35% Accessories + 25% Wearables | 39,120,000 | 25,428,000 | 254.3% |
| Aggressive | 60% Refurbished + 40% Wearables (TWS-heavy) | 73,477,000 | 47,760,000 | 477.6% |

**Notes:** At IDR 10M, Conservative deploys IDR 5M each into Refurbished and Accessories — both now above minimum viable floors. Refurbished IDR 5M (below IDR 15M ideal) supports 1–2 Samsung A-series Grade B units. Accessories IDR 5M supports 3–4 SKUs. Balanced adds IDR 2.5M to Wearables — below the IDR 10M Wearables floor; consider skipping Wearables at this capital level and shifting weight: 50% Refurb + 50% Accessories until IDR 20M+. Aggressive IDR 4M to Wearables is workable for a focused TWS-only entry (1–2 mid-range earbuds units).

---

### IDR 25 juta

| Risk Profile | Allocation | 12M Gross (IDR) | 12M Net (IDR) | ROI% |
|---|---|---|---|---|
| Conservative | 50% Refurbished + 50% Accessories | 40,250,000 | 26,163,000 | 104.7% |
| Balanced | 40% Refurbished + 35% Accessories + 25% Wearables | 97,800,000 | 63,570,000 | 254.3% |
| Aggressive | 60% Refurbished + 40% Wearables (TWS-heavy) | 183,692,000 | 119,400,000 | 477.6% |

**Notes:** IDR 25M is the first breakpoint where all three profiles become fully operationally viable. Conservative: IDR 12.5M each → Refurbished supports a 2-brand portfolio (Samsung A + 1 iPhone); Accessories supports all 6 sub-categories at starter depth. Balanced: IDR 10M Refurb + IDR 8.75M Accessories + IDR 6.25M Wearables — all above minimum floors. Aggressive: IDR 15M Refurb (minimum viable) + IDR 10M Wearables (minimum viable, TWS-only focus). This is the recommended **first real entry breakpoint** for the Aggressive profile.

---

### IDR 50 juta

| Risk Profile | Allocation | 12M Gross (IDR) | 12M Net (IDR) | ROI% |
|---|---|---|---|---|
| Conservative | 50% Refurbished + 50% Accessories | 80,500,000 | 52,325,000 | 104.7% |
| Balanced | 40% Refurbished + 35% Accessories + 25% Wearables | 195,600,000 | 127,140,000 | 254.3% |
| Aggressive | 60% Refurbished + 40% Wearables (TWS-heavy) | 367,385,000 | 238,800,000 | 477.6% |

**Notes:** At IDR 50M, the Balanced profile hits a comfortable operational depth: IDR 20M Refurbished (multi-brand portfolio including 1–2 iPhones), IDR 17.5M Accessories (full 6-sub-category range with import-grade COGS on key SKUs), IDR 12.5M Wearables (TWS earbuds + fitness trackers). The Aggressive profile at IDR 50M closely mirrors the Scenario 3 Wearables anchors (modeled at IDR 50M). Tablets and Smartphones New remain excluded from all three profiles at this breakpoint — their R/R ratios at Tier A Conservative (<1:1) and even Balanced (1.2:1 for tablets, 0.62:1 for smartphones) do not justify inclusion when Refurbished and Accessories are available.

---

### IDR 80 juta

| Risk Profile | Allocation | 12M Gross (IDR) | 12M Net (IDR) | ROI% |
|---|---|---|---|---|
| Conservative | 50% Refurbished + 50% Accessories | 128,800,000 | 83,720,000 | 104.7% |
| Balanced | 40% Refurbished + 35% Accessories + 25% Wearables | 312,960,000 | 203,424,000 | 254.3% |
| Aggressive | 60% Refurbished + 40% Wearables (TWS-heavy) | 587,815,000 | 382,080,000 | 477.6% |

> **Tier A/B Transition Note:** IDR 80M is the ceiling of Tier A and the floor of Tier B. The projections above use Tier A ROI rates, which are appropriate because the per-category allocation at this breakpoint (e.g., IDR 40M into Refurbished, IDR 32M into Accessories) remains within the range of the Tier A modeled scenarios. However, **operators with IDR 80M should seriously evaluate Tier B strategies**: deploying IDR 80M as the entry into the IDR 100M Tier B Conservative allocation (by sourcing the remaining IDR 20M through reinvested early profits or a small external injection) unlocks higher-R/R category access including the Tier B Refurbished rates (176.9% vs 165.6% Conservative). At IDR 80M, you are at the optimal threshold to begin planning the Tier B transition rather than extending Tier A tactics.

---

## Tier B Breakpoints (IDR 100M – IDR 800M)

### Allocation Logic — Tier B

**Conservative:** 50% Refurbished + 30% Accessories + 20% Wearables
Rationale: Laptops excluded (R/R 0.79:1 at Conservative Tier B — below 1:1 threshold). Smartphones New Conservative excluded (R/R 0.22:1). Three highest-R/R categories with Tier B Conservative rates. R/R: Refurb 5.1:1, Accessories 3.1:1, Wearables 2.6:1.

**Balanced:** 40% Refurbished + 30% Wearables + 30% Accessories
Rationale: Three-category equal-weight diversification. Laptops added only from IDR 250M+ where the allocation can meet the IDR 100M minimum viable floor. Weighted average R/R across this mix exceeds 6.0:1.

**Aggressive:** 50% Wearables + 35% Refurbished + 15% Accessories
Rationale: Wearables Aggressive moves to lead weight (346.5% ROI, R/R 13.9:1) at Tier B because at higher capital, the TWS-heavy Aggressive mix can be fully deployed. Refurbished at 602.7% ROI Aggressive provides the highest absolute return. Accessories at 15% captures the high 607.2% Aggressive rate without TWS double-counting (Wearables owns the TWS allocation). Laptops added from IDR 250M+ where viable.

---

### IDR 100 juta

| Risk Profile | Allocation | 12M Gross (IDR) | 12M Net (IDR) | ROI% |
|---|---|---|---|---|
| Conservative | 50% Refurbished + 30% Accessories + 20% Wearables | 177,462,000 | 115,350,000 | 115.4% |
| Balanced | 40% Refurbished + 30% Wearables + 30% Accessories | 427,600,000 | 277,940,000 | 277.9% |
| Aggressive | 50% Wearables (TWS-heavy) + 35% Refurbished + 15% Accessories | 731,192,000 | 475,275,000 | 475.3% |

**Notes:** IDR 100M is the minimum viable Tier B entry. Conservative deploys IDR 50M into Refurbished (well above minimum; 3–4 brand portfolio), IDR 30M Accessories (import COGS threshold reached), IDR 20M Wearables (2-sub-segment range). Laptops are not viable here even at Balanced/Aggressive — IDR 100M Balanced would put only IDR 30M into Laptops, below the IDR 100M category minimum. At IDR 100M, Laptops allocation must be deferred to IDR 200M+ deployments. Smartphones New excluded across all profiles (best-case R/R 1.22:1 at Tier A Aggressive does not compete with Refurbished or Wearables).

---

### IDR 150 juta

| Risk Profile | Allocation | 12M Gross (IDR) | 12M Net (IDR) | ROI% |
|---|---|---|---|---|
| Conservative | 50% Refurbished + 30% Accessories + 20% Wearables | 266,192,000 | 173,025,000 | 115.4% |
| Balanced | 40% Refurbished + 30% Wearables + 30% Accessories | 641,400,000 | 416,910,000 | 277.9% |
| Aggressive | 50% Wearables (TWS-heavy) + 35% Refurbished + 15% Accessories | 1,096,788,000 | 712,913,000 | 475.3% |

**Notes:** At IDR 150M, Conservative places IDR 75M into Refurbished — this matches the modeled Tier B Refurbished scenario anchor (IDR 150M). All three profiles now reflect genuine Tier B operating parameters. Balanced IDR 60M Refurbished + IDR 45M Wearables + IDR 45M Accessories enables a professional multi-channel operation. Aggressive IDR 75M Wearables (premium TWS + smartwatch mix with TikTok Live strategy) + IDR 52.5M Refurbished + IDR 22.5M Accessories. Laptops remain below viable threshold at this breakpoint — IDR 150M Aggressive placing 15% into Laptops = IDR 22.5M, far below the IDR 100M floor.

---

### IDR 200 juta

| Risk Profile | Allocation | 12M Gross (IDR) | 12M Net (IDR) | ROI% |
|---|---|---|---|---|
| Conservative | 50% Refurbished + 30% Accessories + 20% Wearables | 354,923,000 | 230,700,000 | 115.4% |
| Balanced | 40% Refurbished + 30% Wearables + 30% Accessories | 855,200,000 | 555,880,000 | 277.9% |
| Aggressive | 50% Wearables (TWS-heavy) + 35% Refurbished + 15% Accessories | 1,462,385,000 | 950,550,000 | 475.3% |

**Notes:** IDR 200M is the last breakpoint where Laptops remain below minimum viable threshold across all profiles (20% × IDR 200M = IDR 40M for Laptops in Balanced — still below the IDR 100M floor). All three profiles operate within the modeled Tier B scenario range: Conservative IDR 100M into Refurbished; Balanced IDR 80M Refurbished + IDR 60M Wearables + IDR 60M Accessories. Aggressive IDR 100M Wearables now hits the Tier B Wearables scenario anchor (modeled at IDR 250M); at IDR 100M Wearables you are approaching that anchor with strong performance. The 12-month Aggressive net of IDR 950.6M represents a 4.75× return on starting capital — achievable but demanding maximum execution across TWS TikTok content, refurbished sourcing pipeline discipline, and accessories import operations simultaneously.

---

### IDR 250 juta

| Risk Profile | Allocation | 12M Gross (IDR) | 12M Net (IDR) | ROI% |
|---|---|---|---|---|
| Conservative | 50% Refurbished + 30% Accessories + 20% Wearables | 443,654,000 | 288,375,000 | 115.4% |
| Balanced | 35% Refurbished + 25% Wearables + 30% Accessories + 10% Laptops | 997,077,000 | 648,100,000 | 259.2% |
| Aggressive | 45% Wearables (TWS-heavy) + 30% Refurbished + 15% Accessories + 10% Laptops | 1,686,596,000 | 1,096,288,000 | 438.5% |

**Notes:** IDR 250M is the **first breakpoint where Laptops become a viable allocation** (10% × IDR 250M = IDR 25M — still below the IDR 100M minimum). Strictly speaking, IDR 25M is insufficient for Laptops. A practical approach: hold the 10% Laptops slice in reserve until you accumulate IDR 100M from reinvested profits, then launch Laptops as a 4th category in month 5–7. In the meantime, redeploy the 10% Laptops slice to the next-highest R/R category (Refurbished). The Balanced and Aggressive ROI% figures shown here use the Laptops slice at Balanced (67.4%) and Aggressive (107.0%) rates respectively — these reflect future-state performance once the Laptops category is operational. Conservative at IDR 250M maintains the same three-category anchor; no Laptops.

---

### IDR 500 juta

| Risk Profile | Allocation | 12M Gross (IDR) | 12M Net (IDR) | ROI% |
|---|---|---|---|---|
| Conservative | 45% Refurbished + 25% Accessories + 20% Wearables + 10% Laptops | 853,192,000 | 554,575,000 | 111.0% |
| Balanced | 30% Refurbished + 25% Wearables + 25% Accessories + 20% Laptops | 1,795,846,000 | 1,167,300,000 | 233.5% |
| Aggressive | 40% Wearables (TWS-heavy) + 25% Refurbished + 10% Accessories + 25% Laptops | 2,898,038,000 | 1,883,725,000 | 376.7% |

> **Laptops Scale Advantage Note:** At IDR 500M, Laptops is a meaningful allocation opportunity. The 20–25% Laptops slice (IDR 100M–125M) is now at or above the minimum viable threshold. Laptops at Tier B Balanced (67.4% ROI) and Aggressive (107.0% ROI) begin to contribute materially to portfolio returns at this capital level. Corporate B2B pipeline development (HP EliteBook AI, Lenovo ThinkPad AI) should be initiated immediately upon deployment to support the Laptops allocation. The 10% Laptops Conservative slice (IDR 50M) is below minimum — for Conservative at IDR 500M, shift the Laptops allocation to Refurbished (making it 55% Refurbished) until the category reaches IDR 100M deployment threshold via reinvestment. The calculation above uses the Laptops Balanced rate for the Conservative scenario's Laptops slice to show the potential — apply the floor adjustment in practice.

---

### IDR 800 juta

| Risk Profile | Allocation | 12M Gross (IDR) | 12M Net (IDR) | ROI% |
|---|---|---|---|---|
| Conservative | 40% Refurbished + 20% Accessories + 20% Wearables + 15% Laptops + 5% Tablets | 1,283,569,000 | 834,320,000 | 104.3% |
| Balanced | 25% Refurbished + 20% Wearables + 25% Accessories + 25% Laptops + 5% Tablets | 2,631,508,000 | 1,710,480,000 | 213.8% |
| Aggressive | 30% Wearables (TWS-heavy) + 20% Refurbished + 10% Accessories + 30% Laptops + 10% Tablets | 4,006,831,000 | 2,603,840,000 | 325.5% |

> **Laptops Scale Advantage Note:** At IDR 800M, a 25–30% Laptops allocation (IDR 200M–240M) is fully viable and represents the most significant scale advantage in the portfolio. At IDR 200M+ in Laptops, corporate B2B procurement orders from SMEs, government agencies, and enterprise IT managers become the primary growth lever — a single IDR 50M+ corporate laptop order at this scale meaningfully accelerates monthly cash flow. The Aggressive 30% Laptops slice (IDR 240M) exceeds the modeled Tier B Aggressive scenario anchor (IDR 400M); treat the 107.0% ROI rate conservatively — IDR 240M Laptops Aggressive is achievable only with an active B2B pipeline contributing at least 2–3 multi-unit orders per quarter. At IDR 800M, Tablets also enters the Conservative and Balanced mixes at 5% (IDR 40M — above the IDR 25M minimum viable threshold), serving as a supplementary revenue stream that benefits from bundle cross-sell with Accessories.

---

## Portfolio Summary — Highest ROI Allocation by Tier

| Capital Level | Highest ROI Profile | Allocation | 12M Net (IDR) | ROI% |
|---|---|---|---|---|
| IDR 5M | Aggressive | 60% Refurb + 40% Wearables | 23,880,000 | 477.6% |
| IDR 10M | Aggressive | 60% Refurb + 40% Wearables | 47,760,000 | 477.6% |
| IDR 25M | Aggressive | 60% Refurb + 40% Wearables | 119,400,000 | 477.6% |
| IDR 50M | Aggressive | 60% Refurb + 40% Wearables | 238,800,000 | 477.6% |
| IDR 80M | Aggressive | 60% Refurb + 40% Wearables | 382,080,000 | 477.6% |
| IDR 100M | Aggressive | 50% Wearables + 35% Refurb + 15% Accessories | 475,275,000 | 475.3% |
| IDR 150M | Aggressive | 50% Wearables + 35% Refurb + 15% Accessories | 712,913,000 | 475.3% |
| IDR 200M | Aggressive | 50% Wearables + 35% Refurb + 15% Accessories | 950,550,000 | 475.3% |
| IDR 250M | Aggressive | 45% Wearables + 30% Refurb + 15% Accessories + 10% Laptops* | 1,096,288,000 | 438.5% |
| IDR 500M | Aggressive | 40% Wearables + 25% Refurb + 10% Accessories + 25% Laptops | 1,883,725,000 | 376.7% |
| IDR 800M | Aggressive | 30% Wearables + 20% Refurb + 10% Accessories + 30% Laptops + 10% Tablets | 2,603,840,000 | 325.5% |

*IDR 250M Laptops slice should be held in reserve until IDR 100M threshold is accumulated (see IDR 250M notes above).

---

## Key Portfolio Insights

### ROI Compression at Scale

Note the expected ROI% compression as capital increases. This is not a sign of diminishing returns — it reflects category diversification as higher capital forces inclusion of categories with structurally lower ROI rates (Laptops: 67.4–107.0%, Tablets: 48.4–81.7%) to absorb the capital base. The absolute net profit grows consistently at every breakpoint.

### The Refurbished + Wearables Core

Across all 11 breakpoints and all three risk profiles, Refurbished Smartphones and Wearables (TWS-heavy) appear as the two highest-returning categories at Tier A and as the two heaviest anchors at Tier B Aggressive. These two categories represent the **optimal capital allocation core** for an Indonesia electronics reseller in 2026:
- Refurbished delivers highest per-unit absolute margin (40–54% GM)
- Wearables Aggressive (TWS) delivers highest velocity combined with strong margin

### Conservative Floor: ~104–115% ROI

At every capital breakpoint, the Conservative allocation consistently delivers 104–115% ROI at Tier A and 115% at Tier B. This represents the **floor return** for a disciplined operator who avoids high-variance categories, limits to 2–3 categories with R/R >2:1, and executes the core Refurbished + Accessories anchor. This floor is approximately 2–3× a typical Indonesian savings account rate (3.5–5.5% p.a.) and provides a meaningful benchmark for risk-adjusted capital deployment.

### Smartphones New: Excluded Throughout

New mid-range smartphones are excluded from all portfolio allocations in this calculator. At every capital level, new smartphone R/R ratios (0.22:1 to 1.22:1 at best) do not compete with Refurbished, Accessories, or Wearables alternatives. The one exception — Tier A Aggressive at IDR 60M (ROI 48.7%, R/R 1.22:1) — is conditionally viable only for sellers who already have flash-sale slots, established reviews, and BNPL conversion capability. If those conditions are met, consider replacing up to 20% of the Wearables Aggressive allocation with Smartphones New Aggressive only at the IDR 50M and IDR 80M breakpoints.

---

## Data Sources

All ROI%, 12M Net Profit, and R/R figures are extracted from the authoritative scenario models in the following files:

| File | Category | Scenarios Used |
|---|---|---|
| `01_accessories.md` | Mobile Accessories | Scenarios 1–6 (Tier A: IDR 20M; Tier B: IDR 100M) |
| `02_refurbished.md` | Certified Refurbished Smartphones | Scenarios 1–6 (Tier A: IDR 20M; Tier B: IDR 150M) |
| `03_smartphones.md` | New Mid-Range Smartphones | Scenarios 1–6 (Tier A: IDR 20M–60M; Tier B: IDR 120M–350M) |
| `04_wearables.md` | Wearables (Smartwatches, TWS, Fitness Trackers) | Scenarios 1–6 (Tier A: IDR 20M–50M; Tier B: IDR 100M–250M) |
| `05_laptops_ai_pc.md` | AI Laptops & Gaming Laptops | Scenarios 4–6 only (Tier B: IDR 150M–400M; Tier A: [No-Go]) |
| `06_tablets.md` | Tablets | Scenarios 1–6 (Tier A: IDR 25M–65M; Tier B: IDR 100M–280M) |
