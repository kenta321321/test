# Electronics Seller/Reseller Expected Return Analysis — Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Produce 8 Markdown files in `expected_return/` that give an Indonesia-based electronics reseller a case-by-case analysis of every product category, with risk/reward ratios, best/base/worst case scenarios, and optimal capital allocation — for Tier A (IDR 0–80M) and Tier B (IDR 80–800M), across Conservative / Balanced / Aggressive risk profiles.

**Architecture:** Product files first (Tasks 1–6), each following the 10-section template from the spec. Overview (Task 7) and Calculator (Task 8) synthesize across product files. Every number must be traceable to the calculation methodology in the spec.

**Source Files:**
- Research: `Electronics_Industry_Research_2026.md`
- Spec: `docs/superpowers/specs/2026-03-23-electronics-seller-analysis-design.md`

**Key Constants (used across all files):**
```
Exchange rate:        IDR 16,000 / USD 1
Platform fees:        Conservative 4.25% | Balanced 4.50% | Aggressive 5.00%
Shipping/order:       IDR 10,000 avg net (after platform subsidy)
Packaging/unit:       IDR 2,000 avg
Inventory turn:       Conservative 90 days | Balanced 60 days | Aggressive 45 days
```

**Gross Margin Inputs (retailer level — use exact scenario points):**
```
                        Conservative  Balanced  Aggressive
Cases                       40%         50%        58%
Screen protectors           45%         55%        63%
TWS earbuds                 28%         35%        43%
Wireless chargers           30%         35%        38%
Power banks                 24%         28%        33%
Cables/adapters             17%         20%        24%
Refurbished smartphones     42%         48%        54%
Smartphones new (mid)       13%         15%        17%
Smartwatches (premium)      20%         24%        28%
Fitness trackers            20%         23%        27%
AI Laptops                  15%         17%        19%
Gaming Laptops              17%         19%        21%
Tablets (premium)           13%         15%        17%
```

**Return Rates:**
```
Accessories: 3% | Refurbished: 4% | Smartphones new: 5%
Wearables: 3% | Laptops: 2% | Tablets: 2%
```

---

## Calculation Formula (apply uniformly to every scenario)

```
Monthly COGS consumed = Starting COGS inventory / (Turn days / 30)
Monthly Revenue       = Monthly COGS / (1 - GM%)
Monthly Gross Profit  = Monthly Revenue × GM%
Monthly Platform Fee  = Monthly Revenue × Platform fee %
Monthly Shipping      = (Monthly Revenue / Avg order value) × IDR 10,000
Monthly Returns cost  = Monthly Revenue × Return rate %
Monthly Packaging     = (Monthly Revenue / Avg order value) × IDR 2,000
Monthly Net Profit    = Gross Profit - Platform Fee - Shipping - Returns - Packaging

CATEGORY-SPECIFIC OVERRIDES (fragile/high-value goods; deviates from base formula):
  Laptops  — Shipping: IDR 25,000/unit (base IDR 10K + IDR 15K insurance for fragile high-value)
             Packaging: IDR 50,000/unit (bubble wrap + hard box required)
  Tablets  — Shipping: IDR 15,000/unit (padded packaging required)
             Packaging: IDR 20,000/unit

BNPL MERCHANT FEE (add to cost stack for any scenario recommending BNPL):
  Akulaku/Kredivo/Atome merchant fee: 2–4% per transaction
  Model at 3% blended. Apply only to categories where BNPL is recommended
  (Smartphones, Laptops, Tablets) and only for Balanced/Aggressive scenarios.
  Add as line item: Monthly BNPL Fee = (Monthly Revenue × BNPL adoption rate %) × 3%
  Assume BNPL adoption: Smartphones 40%, Laptops 60%, Tablets 35%.

TAX NOTE (required in every file's Section 7 Worst Case or Section 9 risks):
  "All projections are pre-tax. At Tier B scale (IDR 80M+/year revenue), PKP (Pengusaha
  Kena Pajak) VAT registration threshold may apply (IDR 4.8B/year, unlikely for most),
  but PPh (income tax) on net profit is always applicable. Tier B operators should
  consult a local tax advisor. Budget approximately 5–10% of net profit for PPh obligations."

Break-even (months)   = Starting Capital / Monthly Net Profit
6-month cumulative    = Monthly Net Profit × 6   [simple, no reinvestment]
12-month cumulative   = Monthly Net Profit × 12  [simple, no reinvestment]
ROI% at 12 months     = 12-month cumulative / Starting Capital × 100
Risk/Reward ratio     = 12-month cumulative / (Starting Capital × max loss %)
```

**Average order values by category (Indonesia market):**
```
Accessories mix:           IDR 75,000
Refurbished phones:        IDR 2,500,000
Smartphones new:           IDR 3,500,000
Wearables:                 IDR 500,000
Laptops:                   IDR 12,000,000
Tablets (standalone):      IDR 5,000,000
Tablets (bundled w/ case+keyboard+stylus): IDR 8,000,000  ← use this in 06_tablets.md
```

**Max loss % for risk/reward denominator (worst-case capital loss):**
```
Accessories: 15% | Refurbished: 35% | Smartphones: 40%
Wearables: 25% | Laptops: 45% | Tablets: 35%
```

---

## File Structure

| File | Depends On | Task |
|---|---|---|
| `expected_return/01_accessories.md` | Spec, Research | Task 1 |
| `expected_return/02_refurbished.md` | Spec, Research | Task 2 |
| `expected_return/03_smartphones.md` | Spec, Research | Task 3 |
| `expected_return/04_wearables.md` | Spec, Research | Task 4 |
| `expected_return/05_laptops_ai_pc.md` | Spec, Research | Task 5 |
| `expected_return/06_tablets.md` | Spec, Research | Task 6 |
| `expected_return/00_overview.md` | Tasks 1–6 | Task 7 |
| `expected_return/07_capital_allocation_calculator.md` | Tasks 1–6 | Task 8 |

---

## Task 1: Write `01_accessories.md`

**Files:**
- Create: `expected_return/01_accessories.md`

**Reference data from research:**
- Mobile accessories market $119B globally (2026), growing 7–7.8% CAGR
- Indonesia: fastest-growing accessories market in SEA; TikTok Shop #2 category globally
- Lowest entry barrier of all 6 categories; accessible via Tokopedia grosir
- BCG Matrix: Cash Cows (cases, power banks) + Stars (wireless chargers, TWS earbuds)

**Anchor calculation — Conservative, Tier A (IDR 20M starting capital):**
```
Deploy IDR 15M COGS inventory:
  - 200 phone cases     @ avg IDR 20,000 COGS = IDR 4,000,000
  - 200 screen protect  @ avg IDR 12,000 COGS = IDR 2,400,000
  - 80  power banks     @ avg IDR 55,000 COGS = IDR 4,400,000
  - 100 cables/adapters @ avg IDR 8,000 COGS  = IDR 800,000
  - 60  wireless chgrs  @ avg IDR 56,000 COGS = IDR 3,360,000
Reserve IDR 5M working capital.

Turn: 90 days → monthly COGS consumed = 15M / 3 = IDR 5,000,000

Monthly Revenue (weighted blended GM ~37%):
  Revenue = 5,000,000 / (1 - 0.37) = IDR 7,936,508 ≈ IDR 7,940,000

Monthly Gross Profit: 7,940,000 × 0.37 = IDR 2,938,000

Deductions:
  Platform fee (4.25%): 7,940,000 × 0.0425 = IDR 337,000
  Shipping (7,940,000 / 75,000 × 10,000): ~IDR 1,059,000
  Returns (3%): 7,940,000 × 0.03 = IDR 238,000
  Packaging (7,940,000 / 75,000 × 2,000): ~IDR 211,000

Monthly Net Profit: 2,938,000 - 337,000 - 1,059,000 - 238,000 - 211,000
                  = IDR 1,093,000/month

Break-even: 20,000,000 / 1,093,000 = 18.3 months  (conservative baseline)
6-month:    1,093,000 × 6  = IDR 6,558,000
12-month:   1,093,000 × 12 = IDR 13,116,000
ROI 12m:    13,116,000 / 20,000,000 = 65.6%
Risk/reward: 13,116,000 / (20,000,000 × 0.15) = 4.4:1
```

Apply the same formula for all 5 remaining scenarios (Balanced/Aggressive × Tier A; Conservative/Balanced/Aggressive × Tier B). Scale Tier B starting capital to IDR 100M as representative mid-point.

- [ ] **Step 1: Draft Section 1 (Product Overview) for accessories**

  Include: what it is, Indonesia-specific market context, competition level (HIGH — Temu/AliExpress undercutting), key brands (Anker, Baseus, Ugreen, Spigen, local white-label), sub-categories covered in this file (cases, screen protectors, TWS earbuds, wireless chargers, power banks, cables).

- [ ] **Step 2: Draft Section 2 (Capital Tier Entry Analysis)**

  ```
  Tier A [Go]: Min IDR 5M viable (50 cases + 50 screen protectors from Tokopedia grosir).
               Optimal entry IDR 15–20M for mixed SKU range.
               Supplier: Tokopedia Grosir, Shopee Mall wholesale, local distributor Glodok.
               Min SKUs: 3–4 (case + screen protector + cable + power bank).

  Tier B [Go]: Min IDR 80M enables import from 1688/Alibaba via agent.
               Access to private-label packaging, bulk pricing at 30–40% lower COGS.
               Optimal entry IDR 150–200M for full 6-category range.
               Supplier: 1688 agent (via freight forwarder), Samsung/Apple authorized distributor.
               Min SKUs: 8–12 covering all 6 sub-categories with multiple variants.
  ```

- [ ] **Step 3: Draft Section 3 — all 6 scenario tables**

  Use the anchor calc above for Conservative/Tier A. Apply formula for remaining 5 combinations. Use IDR 100M as Tier B representative. Present as a table per scenario with rows: Capital Deployed, Inventory Composition, Monthly Revenue, Gross Margin %, Monthly Gross Profit, Monthly Net Profit, Break-even, 6M Return, 12M Return, ROI%.

  Scaling factors from anchor:
  ```
  Balanced/Tier A:   Revenue ×1.33 (60-day turn), GM 50% blended, fee 4.5%
  Aggressive/Tier A: Revenue ×2.0  (45-day turn), GM 58% blended, fee 5.0%
  Conservative/Tier B (IDR 100M): Scale anchor ×5 (100M/20M capital ratio)
  Balanced/Tier B:   ×5 × 1.33
  Aggressive/Tier B: ×5 × 2.0
  ```

- [ ] **Step 4: Draft Sections 4–7 (Risk/Reward, Best/Base/Worst Case)**

  ```
  Risk/Reward ratios (from anchor, others scaled):
    Conservative/A: 4.4:1
    Balanced/A:     6.8:1
    Aggressive/A:   9.2:1
    Conservative/B: 4.4:1 (same ratio, larger absolute numbers)
    Balanced/B:     6.8:1
    Aggressive/B:   9.2:1

  Best Case: Viral TikTok video drives 5× velocity; 30-day turn achieved in weeks.
             Tier A 12M return: IDR 35–45M. Tier B: IDR 175–225M.

  Base Case: 60-day turn, balanced mix, Shopee+TikTok channels.
             Tier A 12M return: IDR 18–22M. Tier B: IDR 90–110M.

  Worst Case: Temu price war forces 20% price cuts; turn slows to 120 days.
              Tier A 12M return: IDR 2–4M (still positive, slow). Tier B: IDR 10–20M.
              Max capital loss: 15% if inventory cannot be sold (obsolescence, defects).
  ```

- [ ] **Step 5: Draft Sections 8–10 (Channel Strategy, Indonesia Risks, Verdict)**

  ```
  Channel Strategy:
    Conservative: Shopee + Tokopedia only. Optimize SEO/product titles. Free shipping promo.
                  Post 3×/week product photos. COD enabled.
    Balanced: + TikTok Shop. 2 unboxing videos/week. Flash sales every Friday.
              Shopee Coins rebate campaigns.
    Aggressive: All 5 channels. Daily TikTok Live (30 min). WhatsApp broadcast list.
                Instagram Reels repurposed from TikTok. COD + BNPL (Akulaku).

  Key Indonesia Risks (all 6 spec-required topics):
    1. COUNTERFEIT COMPETITION: Fake AirPods, Anker clones flood Tokopedia at 50% lower prices.
       Mitigation: Emphasize "original/resmi" in listings; include authenticity cards; authorized
       dealer seal if available.
    2. TEMU/ALIEXPRESS: Cases from Temu at IDR 8K vs your IDR 42K.
       Mitigation: Bundle (case + screen protector + cable kit); position as "curated set."
    3. GRAY MARKET / PARALLEL IMPORTS: Accessories imported via personal baggage avoid import
       duties. Resellers in Glodok undercut by 15–20% on identical SKUs.
       Mitigation: Compete on service (fast ship, warranty card, bundle value).
    4. COD FRAUD / RETURN ABUSE: ~5–8% COD rejection rate; buyers claim defective to return.
       Mitigation: COD verification WhatsApp before dispatch; unboxing video proof; IDR 10K
       COD surcharge; Shopee dispute policy documented.
    5. LOGISTICS OUTSIDE JAVA: Small accessories (earbuds, cables) have high loss rate in
       outer island shipping. Packages get combined/damaged by J&T/SiCepat.
       Mitigation: Use original brand boxes where possible; bubble wrap; track every order.
       Declare value honestly for insurance eligibility.
    6. CURRENCY / USD COST EXPOSURE: Premium accessories (Anker, Baseus) priced in USD.
       IDR depreciation raises reorder cost. A 5% IDR drop = ~2–3% margin compression.
       Mitigation: Buy ahead in larger batches when IDR is strong; reprice monthly.
    TAX NOTE: All figures pre-tax. PPh on net profit applies. Budget 5–10% of net profit
    for tax obligations. Consult local tax advisor at Tier B scale.

  Verdict:
    Tier A: [Go] — Lowest entry barrier of all 6 categories. Start with cases + screen
            protectors. Profitable at IDR 5M entry. Best first product for new resellers.
    Tier B: [Go] — Import route unlocks 30–40% COGS reduction. Private label opportunity
            at IDR 200M+ for 50–65% GM. Strongest long-term margin play.
  ```

- [ ] **Step 6: Commit**
  ```bash
  git add expected_return/01_accessories.md
  git commit -m "feat: add accessories seller analysis with 6-scenario IDR projections"
  ```

---

## Task 2: Write `02_refurbished.md`

**Files:**
- Create: `expected_return/02_refurbished.md`

**Reference data from research:**
- Refurbished market $293B (2025) → $421B (2030) at 7.5% CAGR
- Indonesia: Facebook Marketplace dominant for peer C2C; Tokopedia/Shopee for certified
- Research quote: "Certified refurbished iPhone 15 Pro bought at ~$400 retails at $650–750 = 40–55% gross margin — highest-margin hardware category in electronics retail"
- Grading system: A (Like New 70–80% of new), B (Good 55–70%), C (Acceptable 40–55%)

**Anchor calculation — Conservative, Tier A (IDR 20M starting capital):**
```
Deploy IDR 15M COGS inventory (Indonesia-local sourcing, not global):
  - 3 Samsung Galaxy A54 Grade A @ IDR 2,000,000 COGS = IDR 6,000,000
  - 2 Xiaomi 13T Grade A        @ IDR 1,800,000 COGS = IDR 3,600,000
  - 2 iPhone 13 Grade B         @ IDR 3,700,000 COGS = IDR 7,400,000
Reserve IDR 5M working capital.
Total: 7 units, avg COGS IDR 2,429,000, avg sell price IDR 3,930,000 (42% GM)

Turn: 90 days → sell 7/3 = 2.33 units/month

Monthly Revenue: 2.33 × 3,930,000 = IDR 9,157,000
Monthly Gross Profit: 9,157,000 × 0.42 = IDR 3,846,000

Deductions:
  Platform fee (4.25%): 9,157,000 × 0.0425 = IDR 389,000
  Shipping (9,157,000 / 2,500,000 × 10,000): ~IDR 37,000
  Returns (4%): 9,157,000 × 0.04 = IDR 366,000
  Packaging (negligible for phones; use IDR 10,000/unit × 2.33): IDR 23,000

Monthly Net Profit: 3,846,000 - 389,000 - 37,000 - 366,000 - 23,000
                  = IDR 3,031,000/month

Break-even: 20,000,000 / 3,031,000 = 6.6 months
6-month:    3,031,000 × 6  = IDR 18,186,000
12-month:   3,031,000 × 12 = IDR 36,372,000
ROI 12m:    36,372,000 / 20,000,000 = 181.9%
Risk/reward: 36,372,000 / (20,000,000 × 0.35) = 5.2:1
```

- [ ] **Step 1: Draft Section 1 (Product Overview)**

  Indonesia context: strong refurbished phone culture; OLX/Carousell/Facebook Marketplace peer-to-peer dominant. Certified reseller (Tokopedia Official Store / Shopee Mall) commands 20–30% premium over peer-to-peer listings. Growing: cost-of-living pressures + Gen Z sustainability preference. Key brands to source: Samsung Galaxy A/S series, iPhone 11–15, Xiaomi 12/13.

- [ ] **Step 2: Draft Section 2 (Capital Tier Entry Analysis)**

  ```
  Tier A [Go]: Min IDR 8M (2 Samsung mid-range Grade B units from local trade-in or OLX).
               Optimal IDR 15–20M for mixed 5–8 unit portfolio.
               Supplier: OLX, Facebook Marketplace buy-in, local pawn shop buyout,
               Glodok second-hand wholesale, Tokopedia trade-in offers.
               Key risk: sourcing quality — must physically inspect or use trusted supplier.

  Tier B [Go]: IDR 80M+ enables certified refurbishment pipeline:
               Buy-Inspect-Grade-Repair-Resell at scale.
               Access to batch purchasing from corporate trade-ins and carrier returns.
               Optimal: IDR 150M+ for 40–60 unit rolling inventory.
               Supplier: iBox trade-in, Samsung certified refurb program, bulk import
               from Japan/HK gray-market (requires agent, ~$30–50/unit shipping).
  ```

- [ ] **Step 3: Draft Section 3 — all 6 scenario tables**

  Using anchor calc. Scaling factors:
  ```
  Balanced/A:   IDR 20M capital; 48% GM; 60-day turn → 3.5 units/month
  Aggressive/A: IDR 20M capital; 54% GM; 45-day turn → 4.67 units/month
  Conservative/B (IDR 150M): ~10.5 units/month at 42% GM, 90-day turn
  Balanced/B:   ~15.75 units/month at 48% GM, 60-day turn
  Aggressive/B: ~21 units/month at 54% GM, 45-day turn
  ```

- [ ] **Step 4: Draft Sections 4–7 (Risk/Reward, Best/Base/Worst)**

  ```
  Best Case: Source 3× iPhone 15 Pro Grade A at IDR 5M each; sell IDR 9M (44% GM);
             viral listing; 2-week turn. Tier A 12M: IDR 55–70M. Tier B: IDR 300M+.

  Base Case: Mixed Samsung/Xiaomi/iPhone portfolio; 60-day turn; Tokopedia + Facebook.
             Tier A 12M: IDR 28–40M. Tier B: IDR 140–200M.

  Worst Case: 2 units returned as defective (cracked screen internally); 1 unit stolen
              in COD (fake buyer address). Capital loss IDR 7–10M on IDR 20M Tier A.
              Recovery: tighten COD verification, switch to prepaid-only above IDR 3M.

  Max loss scenario: Bad batch from gray-market supplier (non-functional units).
                     IDR 15M COGS written off. 35% max capital loss.
  ```

- [ ] **Step 5: Draft Sections 8–10 (Channel, Risks, Verdict)**

  ```
  Channel Strategy:
    Conservative: Facebook Marketplace (free, community trust) + Tokopedia.
                  Post detailed condition photos (6+ angles). COD for <IDR 1.5M only.
    Balanced: + Shopee + OLX paid listing. Response time SLA <1 hour builds trust score.
              WhatsApp number visible in listing for trust.
    Aggressive: All channels + Instagram Reels (unboxing + condition demo videos).
                TikTok "refurb reveal" content format. BNPL via Akulaku for iPhone.

  Key Indonesia Risks (all 6 spec-required topics):
    1. GRAY MARKET / SOURCING QUALITY: Non-functional/locked units from unverified suppliers.
       Mitigation: Test checklist before purchase (call quality, charging, Face ID/fingerprint,
       IMEI check on Samsung/Apple activation lock); buy from trusted OLX/FB repeat sellers.
    2. COUNTERFEIT / MISREPRESENTED GRADE: Grade C sold as Grade A. Scratched screens hidden
       under screen protectors. Mitigation: Inspect in person; photograph all surfaces before buy.
    3. TEMU/FACEBOOK: Informal peer-to-peer refurb at sub-cost prices on Facebook Marketplace.
       Mitigation: Offer 30-day guarantee + documented grade + IMEI check = trusted seller premium.
    4. COD HIGH-VALUE FRAUD / RETURN ABUSE: Fake buyer steals delivery; buyer swaps broken phone
       in return. Mitigation: Prepaid only >IDR 2M; ID photo required for COD >IDR 1.5M;
       video unboxing before dispatch; photograph IMEI sticker in package.
    5. LOGISTICS OUTSIDE JAVA: Phones shipped to outer islands have higher damage/loss rates.
       Mitigation: Insurance mandatory on all shipments >IDR 1M; use J&T Express for outer
       islands; require signature-on-delivery for units >IDR 2M.
    6. CURRENCY / USD COST EXPOSURE: Imported refurb phones (Japan/HK gray market at Tier B)
       priced in USD/JPY. IDR depreciation raises acquisition cost. Batch-buy when IDR strong.
    TAX NOTE: All figures pre-tax. PPh on net profit applies. Budget 5–10% of net profit
    for tax obligations. Consult local tax advisor at Tier B scale.

  Verdict:
    Tier A: [Go] — Highest net margin of any hardware category. Requires sourcing skill.
            Start with Samsung A-series: easiest to source, grade, and sell in Indonesia.
    Tier B: [Go] — Full refurb pipeline (buy-grade-repair-sell) at 40–60 unit scale
            achieves 12-month returns of IDR 140–300M. Best risk-adjusted hardware play.
  ```

- [ ] **Step 6: Commit**
  ```bash
  git add expected_return/02_refurbished.md
  git commit -m "feat: add refurbished smartphone seller analysis with IDR projections"
  ```

---

## Task 3: Write `03_smartphones.md`

**Files:**
- Create: `expected_return/03_smartphones.md`

**Reference data from research:**
- Indonesia dominant brands: Samsung, Xiaomi, Vivo, OPPO, Realme
- Mid-range $150–500 is "volume sweet spot" per research Section 3.1.6
- Retailer GM: 12–18% for mid-range
- Memory chip shortage pushing prices up in 2026; ASP rising
- Research: "Minimize exposure to sub-$150 budget devices due to thin margins and high competition"

**Anchor calculation — Conservative, Tier A (IDR 20M starting capital):**
```
Deploy IDR 15M COGS inventory:
  - 2 Samsung Galaxy A55 5G @ IDR 3,500,000 COGS each = IDR 7,000,000
  - 2 Xiaomi Redmi Note 13 Pro @ IDR 2,800,000 COGS = IDR 5,600,000
  - 1 OPPO Reno 11F @ IDR 2,400,000 COGS = IDR 2,400,000
  Total: 5 units, avg COGS IDR 3,000,000
Reserve IDR 5M working capital.

Sell at 13% GM (conservative): sell price = COGS / (1 - 0.13) = IDR 3,448,000 avg

Turn: 90 days → sell 5/3 = 1.67 units/month

Monthly Revenue: 1.67 × 3,448,000 = IDR 5,758,000
Monthly Gross Profit: 5,758,000 × 0.13 = IDR 748,500

Deductions:
  Platform fee (4.25%): IDR 245,000
  Shipping (~1.67 orders × 10,000): IDR 17,000
  Returns (5%): IDR 288,000
  Packaging (5,000/unit × 1.67): IDR 8,000

Monthly Net Profit: 748,500 - 245,000 - 17,000 - 288,000 - 8,000 = IDR 190,500/month

Break-even: 20,000,000 / 190,500 = 104.9 months (!!)
6-month:    190,500 × 6  = IDR 1,143,000
12-month:   190,500 × 12 = IDR 2,286,000
ROI 12m:    2,286,000 / 20,000,000 = 11.4%
Risk/reward: 2,286,000 / (20,000,000 × 0.40) = 0.29:1  ← VERY POOR
```

Note: This anchor reveals that smartphones alone (new, Tier A) have extremely poor economics. The analysis must clearly surface this and explain why accessories attachment is essential to make new phone reselling viable.

- [ ] **Step 1: Draft Section 1 (Product Overview)**

  Indonesia market: 185M smartphone users; Samsung/Xiaomi/OPPO dominate mid-range. 5G penetration 55% of new shipments in 2026. Memory shortage pushing COGS up in 2026. Mid-range IDR 2–6M (USD 125–375) is the volume tier.

- [ ] **Step 2: Draft Section 2 (Capital Tier Entry Analysis)**

  ```
  Tier A [Cond]: Technically possible at IDR 8M (2–3 mid-range units).
                         Margins too thin to build a standalone business.
                         Viable ONLY if combined with accessories (see 01_accessories.md).
                         With 3-accessory attach per phone: blended GM improves from
                         13% to ~19% (see attach-rate calculation in Section 3 below).

  Tier B [Cond]: IDR 80M enables 20–25 unit stock. Still requires authorized
                         distributor relationship for warranty support.
                         Viable as primary category only if: (a) BNPL integration,
                         (b) trade-in program, (c) accessories attach >2 per phone.
                         Best Tier B play: premium mid-range (IDR 4–8M / $250–500)
                         with Galaxy AI / Dimensity AI features for upsell narrative.
  ```

- [ ] **Step 3: Draft Section 3 — all 6 scenarios WITH accessories attach adjustment**

  Present two versions for each scenario: standalone phone only, and with 3-accessory attach rate.
  ```
  Attach-adjusted margin formula:
    Phone revenue: IDR 3,448,000 at 13% GM = IDR 448K gross profit
    3 accessories (case + screen protector + charger): ~IDR 115K COGS, ~IDR 230K revenue, 50% GM
    Combined: (3,448K + 230K) revenue, (448K + 115K) gross profit
    Blended GM: 563K / 3,678K = 15.3%  (vs 13% standalone)
    Gross profit per transaction: +25.7% from accessories attach
  ```

- [ ] **Step 4: Draft Sections 4–7 (Risk/Reward, Best/Base/Worst)**

  ```
  Best Case: Samsung Galaxy promotion + 0% installment; 10× velocity.
             Tier A 12M standalone: IDR 5–8M. With accessories: IDR 12–18M.
             Tier B 12M: IDR 25–40M standalone; IDR 50–80M with accessories.

  Base Case: 2–3 phones/month Tier A; 10–15 phones/month Tier B.
             Tier A 12M: IDR 2–4M. Tier B: IDR 15–25M. (phones alone — thin)
             With 3-attach accessories: Tier A +IDR 8–12M. Tier B +IDR 40–60M.

  Worst Case: Memory chip price spike +30% raises COGS; can't raise selling price
              (market transparent). Margin compressed to 8–10%. 6-month loss IDR 2–3M.
              Recovery: switch to refurbished or reduce new phone exposure.

  Note: Max capital loss 40% (inventory price drops 20–30% when newer model launches;
  forced clearance at below-cost).
  ```

- [ ] **Step 5: Draft Sections 8–10 (Channel, Risks, Verdict)**

  ```
  Channel Strategy:
    Conservative: Tokopedia + Shopee. List at RRP; compete on warranty + bundling.
                  BNPL (Akulaku/Kredivo) integration critical — 60% of phones >IDR 2M
                  are purchased on installment in Indonesia.
    Balanced: + TikTok unboxing content. "Best phone under X juta" format.
              COD only for <IDR 1.5M; prepaid + BNPL for higher.
    Aggressive: All channels + WhatsApp pre-order list (deposit-based).
                Partner with local YouTuber for review content.

  Key Indonesia Risks (all 6 spec-required topics):
    1. GRAY MARKET IMPORTS / PRICE TRANSPARENCY: Parallel imports 10–20% cheaper; no
       Indonesian warranty. Tokopedia/Shopee show all seller prices simultaneously — you
       cannot win on price alone. Mitigation: Emphasize "garansi resmi Indonesia" + bundle.
    2. COUNTERFEIT / SPEC FRAUD: Cloned Xiaomi boxes, fake Samsung units from Shenzhen.
       Mitigation: Only source from authorized distributors; check IMEI on Samsung/Xiaomi
       official websites before purchase.
    3. TEMU/ALIEXPRESS / BUDGET FLOOD: Ultra-cheap no-brand "Samsung-like" phones at IDR
       500K compete for attention. Mitigation: Focus IDR 2M+ mid-premium tier; clear
       "original + garansi resmi" positioning.
    4. COD FRAUD / RETURN ABUSE: High-value phones (IDR 3M+) stolen in COD delivery.
       BNPL merchant fee 3% applies for Balanced/Aggressive scenarios:
       Monthly BNPL Fee = Revenue × 40% BNPL adoption × 3%.
       Mitigation: Prepaid only above IDR 2M; BNPL (Kredivo/Akulaku) as alternative.
    5. LOGISTICS OUTSIDE JAVA: Phone shipments to Kalimantan/Sulawesi/Papua have higher
       theft and damage rates. Use J&T Express; insurance mandatory for all >IDR 2M.
       Require signature-on-delivery for flagship units.
    6. CURRENCY / USD COST EXPOSURE: COGS benchmarked in USD by distributors.
       Memory chip shortage 2026 raising BOM; IDR weakness compounds margin compression.
       Mitigation: Max 60-day turn; reprice every 30 days; never hold near model refresh.
    TAX NOTE: All figures pre-tax. PPh on net profit applies. Budget 5–10% of net profit
    for tax obligations. Consult local tax advisor at Tier B scale.

  Verdict:
    Tier A: [Cond] — Viable ONLY with accessories attach. Standalone phone
            reselling at Tier A is cash-flow negative when accounting for risk.
            Recommended entry: 2 phones + IDR 5M accessories, not phones alone.
    Tier B: [Cond] — Needs BNPL + trade-in + accessories attach to generate
            acceptable returns. Never make new phones >40% of Tier B portfolio.
  ```

- [ ] **Step 6: Commit**
  ```bash
  git add expected_return/03_smartphones.md
  git commit -m "feat: add new smartphone reseller analysis including attach-rate adjustment"
  ```

---

## Task 4: Write `04_wearables.md`

**Files:**
- Create: `expected_return/04_wearables.md`

**Reference data from research:**
- Wearables $84B (2025) → $177–231B (2030) at 13.6–17.3% CAGR
- AI wearables projected $368B by 2035 at 27.6% CAGR
- Asia Pacific: 18.9% CAGR (highest globally)
- Health tech angle creates premium pricing power
- TWS earbuds: ~$44B market → $100B by 2030; AI earbuds push ASP higher
- Smartwatches: ~$35B → $85B by 2030

**Anchor calculation — Balanced, Tier A (IDR 20M starting capital):**
```
Deploy IDR 15M COGS inventory (balanced mix):
  - 5  Samsung Galaxy Watch 6  @ IDR 2,200,000 COGS = IDR 11,000,000
  - 10 TWS earbuds mid-tier    @ IDR 250,000 COGS   = IDR 2,500,000
  - 5  Xiaomi Band 8           @ IDR 300,000 COGS   = IDR 1,500,000
Reserve IDR 5M working capital.

Blended GM (balanced): Smartwatches 24%, TWS 35%, Fitness 23% → weighted ~27%
(11M/15M × 24%) + (2.5M/15M × 35%) + (1.5M/15M × 23%)
= (73% × 24%) + (17% × 35%) + (10% × 23%)
= 17.5% + 5.9% + 2.3% = 25.7% ≈ 26%

Turn: 60 days (balanced) → monthly COGS = 15M / 2 = IDR 7,500,000
Monthly Revenue = 7,500,000 / (1 - 0.26) = IDR 10,135,000 ≈ IDR 10,135,000
Monthly Gross Profit = 10,135,000 × 0.26 = IDR 2,635,000

Avg order value: IDR 500,000
Deductions:
  Platform fee (4.5%): 10,135,000 × 0.045 = IDR 456,000
  Shipping (10,135,000 / 500,000 × 10,000): IDR 203,000
  Returns (3%): IDR 304,000
  Packaging (10,135,000 / 500,000 × 2,000): IDR 41,000

Monthly Net Profit: 2,635,000 - 456,000 - 203,000 - 304,000 - 41,000 = IDR 1,631,000

Break-even: 20,000,000 / 1,631,000 = 12.3 months
6-month:    1,631,000 × 6  = IDR 9,786,000
12-month:   1,631,000 × 12 = IDR 19,572,000
ROI 12m:    19,572,000 / 20,000,000 = 97.9%
Risk/reward: 19,572,000 / (20,000,000 × 0.25) = 3.9:1
```

- [ ] **Step 1: Draft Section 1 (Product Overview)**

  Indonesia context: 490M smartphone users = vast potential smartwatch/earbud market. Apple Watch ~30% of premium segment; Samsung Galaxy Watch dominant in Android. TWS earbuds: growing fast; Xiaomi/Samsung/Sony dominant in IDR 300K–1.5M range. Health angle: insurance tie-ins (AIA, Allianz) starting in Indonesia. Peak opportunity 2026–2030.

- [ ] **Step 2: Draft Section 2 (Capital Tier Entry Analysis)**

  ```
  Tier A [Go]: Min IDR 3M (10 TWS earbuds entry-tier at IDR 150K-300K COGS each).
               Optimal IDR 15–20M for mixed smartwatch + TWS + fitness tracker range.
               Supplier: Tokopedia grosir (Xiaomi, Samsung authorized), Blibli wholesale.

  Tier B [Go]: IDR 80M+ enables Apple Watch + Samsung premium + Sony headphones range.
               Higher-ASP units (IDR 2–5M each) require fewer units for same revenue.
               Optimal: IDR 100–200M with 30–50 unit mixed inventory.
               Supplier: iBox authorized (Apple Watch), Samsung distributor, Sony ID.
  ```

- [ ] **Step 3: Draft Section 3 — all 6 scenarios**

  Use anchor above (Balanced/Tier A). For other scenarios:
  ```
  Conservative/A: 90-day turn, GM 20% blended (smartwatch-heavy, fewer TWS)
  Aggressive/A:   45-day turn, GM 33% blended (TWS + fitness tracker heavy)
  Tier B use IDR 150M representative, same scaling as accessories.
  ```

- [ ] **Step 4: Draft Sections 4–7 (Risk/Reward, Best/Base/Worst)**

  ```
  Best Case: Apple Watch Series 10 health features go viral; doctor recommendation
             content drives purchases. Aggressive 45-day turn. Tier A 12M: IDR 35–45M.
             Tier B (IDR 150M): IDR 160–200M.

  Base Case: Steady TWS + smartwatch demand; 60-day turn balanced portfolio.
             Tier A 12M: IDR 18–22M. Tier B: IDR 85–110M.

  Worst Case: Apple releases budget Apple Watch at IDR 1.5M entry; kills mid-range
              smartwatch demand. Inventory markdown 20%. Tier A loss: IDR 2–4M.
              Recovery: Pivot to TWS earbuds + fitness trackers (more resilient).

  Max loss 25%: Unsold smartwatches at model refresh; forced 20–25% markdown.
  ```

- [ ] **Step 5: Draft Sections 8–10 (Channel, Risks, Verdict)**

  ```
  Channel Strategy:
    Conservative: Tokopedia + Shopee. Content: product spec comparison posts.
                  Target health-conscious buyers with "monitor kesehatan" messaging.
    Balanced: + TikTok Health content. "Cara cek detak jantung pakai smartwatch" viral format.
              Bundle: Watch + spare strap + screen protector = 15% blended margin uplift.
    Aggressive: All channels. Partner with fitness influencer. BNPL for Apple Watch.
                Instagram Reels featuring health data screenshots.

  Key Indonesia Risks (all 6 spec-required topics):
    1. COUNTERFEIT SMARTWATCHES: Fake Apple Watch at IDR 200K floods Tokopedia.
       Mitigation: "Resmi Apple/Samsung Indonesia" with IMEI verification.
    2. GRAY MARKET / PARALLEL IMPORTS: Imported Apple Watch from Singapore/HK 10–15%
       cheaper; no Indonesian warranty. Mitigation: Emphasize "garansi resmi" + iBox seal.
    3. TEMU/ALIEXPRESS UNDERCUTTING: Chinese fitness trackers at IDR 50K vs your IDR 300K.
       Mitigation: Focus on Samsung/Xiaomi recognized brands; avoid no-name trackers.
    4. COD FRAUD / RETURN ABUSE: Buyers claim defective after wearing for a week.
       Mitigation: Seal packaging; unboxing video proof; condition photo before shipment.
    5. LOGISTICS OUTSIDE JAVA: Fragile straps/earbuds damaged in transit to Kalimantan,
       Sulawesi, Papua. JNE/SiCepat reliability drops significantly outside Java.
       Mitigation: Use J&T Express for outer islands; require insurance for orders >IDR 500K.
    6. CURRENCY / USD COST EXPOSURE: Most wearable COGS benchmarked in USD.
       IDR weakening vs USD directly raises reorder costs. A 5% IDR depreciation compresses
       margin by ~2–3% on imported goods. Mitigation: Reprice every 30 days; buy IDR 3M+
       batches to lock current rate.
    7. HEALTH FEATURE ACCURACY CLAIMS: Legal risk if marketing FDA features inaccurately.
       Mitigation: Use manufacturer language only; don't claim medical diagnosis.
    8. FAST MODEL CYCLES: Apple Watch new model every September; Samsung every 6 months.
       Mitigation: Reduce stock 4–6 weeks before expected announcement.
    TAX NOTE: All figures pre-tax. PPh on net profit applies. Tier B operators consult
    local tax advisor. Budget 5–10% of net profit for PPh obligations.

  Verdict:
    Tier A: [Go] — Start with TWS earbuds (IDR 3M min). Highest growth rate of all
            categories. Health narrative creates premium pricing power not available in
            smartphones or laptops.
    Tier B: [Go] — Premium smartwatch range (Apple Watch + Galaxy Watch Ultra) with
            health education content is the highest long-term upside play for 2026–2030.
  ```

- [ ] **Step 6: Commit**
  ```bash
  git add expected_return/04_wearables.md
  git commit -m "feat: add wearables seller analysis with health-tech narrative and IDR projections"
  ```

---

## Task 5: Write `05_laptops_ai_pc.md`

**Files:**
- Create: `expected_return/05_laptops_ai_pc.md`

**Reference data from research:**
- AI PC market growing 50%/year through 2028; 50%+ of all laptop shipments in 2026
- Gaming laptops: $15B (2025) → $25–32B (2030) at 12–15% CAGR
- Avg ASP: AI PC IDR 12–20M; Gaming IDR 16–32M
- B2B corporate refresh (Copilot+ mandate) is major demand driver
- Indonesia: 185M smartphone users, growing SME and remote-work population

**Anchor calculation — Balanced, Tier B (IDR 150M starting capital):**
```
Deploy IDR 130M COGS inventory:
  - 5  ASUS Zenbook 14 OLED AI    @ IDR 12,000,000 COGS = IDR 60,000,000
  - 3  Lenovo IdeaPad 5 AI        @ IDR 10,000,000 COGS = IDR 30,000,000
  - 2  ASUS ROG Strix G16 (gaming)@ IDR 20,000,000 COGS = IDR 40,000,000
Reserve IDR 20M working capital.
Total: 10 units, avg COGS IDR 13,000,000

Blended GM (balanced): AI laptops 17%, Gaming 19% → weighted 17.8% ≈ 18%
Turn: 60 days → monthly COGS = 130M / 2 = IDR 65,000,000
Monthly Revenue = 65,000,000 / (1 - 0.18) = IDR 79,268,000
Monthly Gross Profit = 79,268,000 × 0.18 = IDR 14,268,000

Avg order value: IDR 12,000,000 (laptops shipped individually)
Orders/month: ~6.5 orders

Deductions:
  Platform fee (4.5%): 79,268,000 × 0.045 = IDR 3,567,000
  Shipping (6.5 × 10,000 = very low; use IDR 25,000/unit for insurance): IDR 163,000
  Returns (2%): IDR 1,585,000
  Packaging (use IDR 50,000/unit × 6.5): IDR 325,000

Monthly Net Profit: 14,268,000 - 3,567,000 - 163,000 - 1,585,000 - 325,000
                  = IDR 8,628,000/month

Break-even: 150,000,000 / 8,628,000 = 17.4 months
6-month:    8,628,000 × 6  = IDR 51,768,000
12-month:   8,628,000 × 12 = IDR 103,536,000
ROI 12m:    103,536,000 / 150,000,000 = 69.0%
Risk/reward: 103,536,000 / (150,000,000 × 0.45) = 1.53:1
```

Note: This is a Tier B-only viable category. Tier A analysis must clearly explain why new laptops are Not Recommended at <IDR 80M.

- [ ] **Step 1: Draft Section 1 (Product Overview)**

  Indonesia AI PC context: SME + remote work growth; Microsoft Copilot+ mandate drives corporate refresh; gaming cafes and individual gamers a separate but strong demand base. Key brands: ASUS (dominant Indonesia), Lenovo, HP, Acer, MSI, Dell. Apple MacBook commands premium at IDR 20–35M.

- [ ] **Step 2: Draft Section 2 (Capital Tier Entry Analysis)**

  ```
  Tier A [No-Go]: An AI laptop costs IDR 10–20M COGS. IDR 20M starting capital
                  = 1 unit. With 18% GM and 60-day turn: IDR 3.6M gross profit
                  per unit per 2 months. After fees: ~IDR 1.5M net per unit per 2 months.
                  That's IDR 9M net/year on IDR 20M capital = 45% ROI — poor risk/reward
                  when the one unit could sit unsold for 90+ days or get returned.
                  A single defective return wipes out 4 months of profit.
                  VERDICT: Not viable at Tier A for any risk profile.

  Tier B [Cond]: Min IDR 80M viable (6–7 units mix). Optimal IDR 150–200M
                         for 10–15 unit rolling stock. Requires:
                         - Authorized ASUS/Lenovo/HP dealer agreement for warranty
                         - B2B pipeline (SME clients, schools, corporate IT departments)
                         - BNPL integration (0% installment is table stakes for IDR 12M+ purchases)
  ```

- [ ] **Step 3: Draft Section 3 — 3 Tier B scenarios + Tier A stub**

  For Tier A all 3 scenarios: stub with "Not modeled — see Go/No-Go verdict in Section 10."
  For Tier B (IDR 150M representative):
  ```
  Conservative (90-day turn, 15% AI + 17% gaming blended ~15.5%): lower revenue
  Balanced:    anchor calculation above
  Aggressive (45-day turn, 19% AI + 21% gaming blended ~19.5%, all 5 channels)
  ```

- [ ] **Step 4: Draft Sections 4–7**

  ```
  Best Case: Land 2 corporate accounts (school laptop tender + SME office refresh).
             Bulk order 20 units/month. Tier B 12M: IDR 150–200M net.
             B2B contracts make pipeline predictable; AI PC narrative sells itself in 2026.

  Base Case: 8–12 units/month retail; mix AI + gaming; Tokopedia Official Store.
             Tier B 12M: IDR 80–120M.

  Worst Case: AI PC hype doesn't translate to Indonesia consumer demand in 2026.
              Units sit 4–6 months; forced markdown 15%.
              Tier B loss scenario: IDR 40–60M on IDR 150M capital (30–40% loss).
              Recovery: pivot to refurbished laptops (higher margin, lower ASP).

  Max loss 45%: 1 AI PC model recalled (battery); market softens; markdown + return wave.
  ```

- [ ] **Step 5: Draft Sections 8–10**

  ```
  Channel Strategy:
    Conservative: Tokopedia Official Store + B2B cold outreach to 10 SMEs/month.
                  WhatsApp Business with laptop comparison catalogues.
    Balanced: + Shopee + YouTube product demo (longer-form AI feature walkthrough).
              BNPL prominently featured (0% 12 months with BCA/Mandiri).
    Aggressive: All channels + LinkedIn for B2B. Gaming-specific content on TikTok
                ("laptop gaming terbaik di bawah 20 juta"). Gaming cafe partnerships.

  Key Indonesia Risks (all 6 spec-required topics):
    1. CAPITAL LOCK-UP / GRAY MARKET: High per-unit COGS; parallel import laptops 10–15%
       cheaper but no Indonesian warranty. Mitigation: "Garansi resmi" warranty as moat.
    2. COUNTERFEIT / SPEC MISREPRESENTATION: Fake or downgraded RAM/SSD units sold as new.
       Mitigation: Always run CPU-Z + CrystalDiskInfo before listing; photo the spec report.
    3. TEMU/LAZADA CROSS-BORDER: Sub-IDR 3M Chromebook alternatives from Temu pressure the
       entry laptop tier. Mitigation: Focus IDR 10M+ AI/Gaming tier; never compete at budget.
    4. COD RISK (HIGH-VALUE): COD on a IDR 12M laptop = catastrophic if rejected.
       Mitigation: Prepaid-only for all orders above IDR 3M. BNPL (Kredivo 0%) as
       alternative. BNPL merchant fee 3% applies — include in cost stack for Balanced/
       Aggressive scenarios: Monthly BNPL Fee = Revenue × 60% BNPL adoption × 3%.
    5. LOGISTICS OUTSIDE JAVA: Laptops extremely fragile in inter-island shipping.
       Breakage rate in outer islands 3–5× vs Java. Mitigation: Double-box + insurance
       mandatory for all shipments. Use SiCepat Cargo for outer islands. Budget IDR 50K
       shipping + IDR 25K insurance/unit.
    6. CURRENCY / USD COST EXPOSURE: AI laptops priced in USD by distributors. IDR
       weakness raises COGS significantly. A 10% IDR drop = ~10% margin compression on
       a 17% GM product (turns profitable into breakeven). Mitigation: Monthly repricing;
       forward-buy 2 units when IDR strengthens.
    7. B2B PAYMENT TERMS: Indonesian SMEs often want 30–60 day NET terms.
       Mitigation: Require 50% deposit; use escrow or invoice financing.
    8. AI FEATURE CREDIBILITY GAP: Indonesia SMEs skeptical of AI PC premium in 2026.
       Mitigation: Demo content showing real Copilot+ features in Bahasa Indonesia.
    TAX NOTE: All figures pre-tax. PPh on net profit applies. Tier B operators consult
    local tax advisor. Budget 5–10% of net profit for PPh obligations.

  Verdict:
    Tier A: [No-Go] — Capital efficiency too low. Single-unit risk exposure unacceptable.
            Deploy Tier A capital into accessories or refurbished instead.
    Tier B: [Cond] — Viable with B2B pipeline AND BNPL. Do not enter Tier B
            laptops without at least 1 committed corporate client or school tender.
  ```

- [ ] **Step 6: Commit**
  ```bash
  git add expected_return/05_laptops_ai_pc.md
  git commit -m "feat: add AI laptop/gaming laptop seller analysis; Tier A no-go rationale"
  ```

---

## Task 6: Write `06_tablets.md`

**Files:**
- Create: `expected_return/06_tablets.md`

**Reference data from research:**
- Tablets $65B (2026) → $140–202B (2030) at 6.8–14.5% CAGR
- "Bundle selling" key: iPad + keyboard + Pencil + case = IDR 18–28M basket at 25–35% blended margin
- Education buyers: government digital learning mandates; buy in volume
- Apple 42% share; Samsung 22%; Lenovo 10%; Amazon Fire 8%; Xiaomi 6%
- 5G tablets: 30% of 2026 sales; command IDR 1.3–2.4M ASP premium

**Anchor calculation — Balanced, Tier B (IDR 100M starting capital):**
```
Deploy IDR 85M COGS inventory:
  - 5  iPad 10th gen         @ IDR 6,000,000 COGS = IDR 30,000,000
  - 4  Samsung Galaxy Tab A9+@ IDR 3,800,000 COGS = IDR 15,200,000
  - 3  iPad Air M2           @ IDR 9,000,000 COGS = IDR 27,000,000
  - 3  Xiaomi Pad 7          @ IDR 2,500,000 COGS = IDR 7,500,000
  + Accessories attach (cases + covers): IDR 5,300,000
Reserve IDR 15M working capital.

Blended GM (balanced): Devices IDR 79.7M of IDR 85M COGS at 15%; accessories IDR 5.3M at 50%
Weighted: (79.7/85 × 15%) + (5.3/85 × 50%) = (93.8% × 15%) + (6.2% × 50%)
        = 14.07% + 3.10% = 17.17% ≈ 17% blended

Turn: 60 days → monthly COGS = 85M / 2 = IDR 42,500,000
Monthly Revenue = 42,500,000 / (1 - 0.17) = IDR 51,205,000
Monthly Gross Profit = 51,205,000 × 0.17 = IDR 8,705,000

Avg order value (device + accessories bundle): IDR 8,000,000
Orders/month: ~6.4 orders

Deductions (using tablet shipping/packaging override from Calculation Formula):
  Platform fee (4.5%): IDR 2,304,000
  Shipping (6.4 × 15,000): IDR 96,000
  Returns (2%): IDR 1,024,000
  Packaging (6.4 × 20,000): IDR 128,000

Monthly Net Profit: 8,705,000 - 2,304,000 - 96,000 - 1,024,000 - 128,000
                  = IDR 5,153,000/month

Break-even: 100,000,000 / 5,153,000 = 19.4 months
6-month:    5,153,000 × 6  = IDR 30,918,000
12-month:   5,153,000 × 12 = IDR 61,836,000
ROI 12m:    61,836,000 / 100,000,000 = 61.8%
Risk/reward: 61,836,000 / (100,000,000 × 0.35) = 1.77:1
```

- [ ] **Step 1: Draft Section 1 (Product Overview)**

  Indonesia context: education demand driven by Kemendikbud digital learning programs; universities mandating tablets for MBKM programs. iPad Pro M4 as laptop replacement for creative professionals. Samsung Galaxy Tab for value-conscious students. Xiaomi Pad competitive at IDR 2.5–4M range.

- [ ] **Step 2: Draft Section 2 (Capital Tier Entry Analysis)**

  ```
  Tier A [Cond]: Min IDR 8M (2 Samsung Galaxy Tab A9+ at IDR 3.8M COGS each).
                         Thin standalone margins (15%). Viable ONLY with keyboard + case
                         bundle attached. Bundle convert rate must be >50%.
                         Not recommended as sole product; pair with accessories portfolio.

  Tier B [Go]: IDR 80M enables 10–15 tablet inventory with full brand range.
                Education bundle opportunity: approach private schools directly.
                B2B institutional pricing: 5% below retail for volume orders.
                Supplier: iBox (Apple authorized), Samsung distributor, Xiaomi Indonesia.
  ```

- [ ] **Step 3: Draft Section 3 — all 6 scenarios**

  Tier A Conservative stub only (barely viable):
  ```
  Conservative/A: 2 Samsung Tab A9+ @ 3.8M COGS = 7.6M. Sell at 3% GM → IDR 114K/month
                  gross profit. Not viable without bundles. Use stub + note.
  ```
  Tier A with bundle adjustment: show how keyboard + case changes economics.
  Tier B: anchor calc above, scaled for Conservative/Aggressive.

- [ ] **Step 4: Draft Sections 4–7**

  ```
  Best Case: Land education institution tender (50 units, school year procurement).
             Tier B 12M: IDR 120–180M. Bundle attach on every unit.

  Base Case: Consumer retail + small business buyers. Bundle convert 40%.
             Tier A 12M (with bundles): IDR 8–15M. Tier B: IDR 70–90M.

  Worst Case: iPad 11th gen launches; 10th gen unsold; 15% markdown forced.
              Tier A loss: IDR 2–3M. Tier B: IDR 15–25M.

  Max loss 35%: Full model refresh wipes out current-gen inventory value.
  ```

- [ ] **Step 5: Draft Sections 8–10 (Channel, Risks, Verdict)**

  ```
  Channel Strategy:
    Conservative: Tokopedia + Shopee. Education-focused listing titles.
                  Bundle: "Paket belajar lengkap" (tablet + keyboard cover + stylus).
    Balanced: + TikTok (student unboxing, study setup aesthetic content).
              Education institution outreach via WhatsApp Business.
    Aggressive: All channels. B2G outreach to private schools + universities.
                "Back to school" seasonal campaigns (June–July, December–January).

  Key Indonesia Risks (all 6 spec-required topics):
    1. GRAY MARKET: Parallel import iPads/Galaxy Tabs 10–15% cheaper; no Indonesian warranty.
       Mitigation: "Garansi resmi iBox Indonesia 1 tahun" as core differentiator.
    2. COUNTERFEIT ACCESSORIES: Fake Apple Pencil and keyboard folios flood Tokopedia.
       Source accessories from authorized distributors only; brand certification visible.
    3. TEMU/ALIEXPRESS / AMAZON FIRE: IDR 800K Fire HD8 + Chinese no-brand tablets undercut
       the IDR 1.5–2M segment. Mitigation: Never stock below IDR 2.5M; bundle differentiates.
    4. COD ABUSE: High-value tablets (IDR 5–10M) rejected on delivery or swapped in COD.
       Mitigation: Prepaid-only above IDR 3M. BNPL as alternative. BNPL merchant fee 3%
       applies — add to cost stack for Balanced/Aggressive scenarios:
       Monthly BNPL Fee = Revenue × 35% BNPL adoption × 3%.
    5. LOGISTICS OUTSIDE JAVA: Tablets fragile; screen breakage in outer island shipping.
       Mitigation: Padded hardshell box + insurance mandatory; J&T Express preferred.
       Budget IDR 15K shipping + IDR 10K insurance/unit for non-Java orders.
    6. CURRENCY / USD COST EXPOSURE: iPad and Samsung Tab COGS priced in USD via iBox.
       IDR depreciation raises cost directly. Mitigation: Monthly repricing; note that
       bundles (accessories at IDR cost) help buffer device margin compression.
    7. MODEL REFRESH: iPad released every 12–18 months; significant resale value drop.
       Mitigation: Hard 60-day max stock; reduce 6 weeks before expected Apple event.
    8. INSTITUTIONAL PROCUREMENT: Government school tenders are slow (3–6 months cycle).
       Mitigation: Focus private schools and universities for faster procurement cycles.
    TAX NOTE: All figures pre-tax. PPh on net profit applies. Tier B operators consult
    local tax advisor. Budget 5–10% of net profit for PPh obligations.

  Verdict:
    Tier A: [Cond] — Viable only with mandatory bundle strategy. Do not stock
            tablets without corresponding keyboard/case/stylus inventory.
    Tier B: [Go] — Education B2B angle + bundle selling = strong returns.
            Land one school contract to prove the model, then scale.
  ```

- [ ] **Step 6: Commit**
  ```bash
  git add expected_return/06_tablets.md
  git commit -m "feat: add tablet seller analysis with bundle strategy and B2B education angle"
  ```

---

## Task 7: Write `00_overview.md`

**Files:**
- Create: `expected_return/00_overview.md`

**Depends on:** Tasks 1–6 complete

This file synthesizes all product files into:
1. Master ranking table
2. Top picks per tier
3. Optimal capital allocation table (11 breakpoints)
4. Portfolio simulation
5. Quick-reference risk matrix

- [ ] **Step 1: Draft master product ranking table**

  Rank all 6 by risk-adjusted 12-month return for each tier. Use Balanced scenario as baseline.

  ```markdown
  | Rank | Category        | Tier A 12M Net (IDR) | Tier A ROI | Tier B 12M Net (IDR) | Tier B ROI | Risk/Reward |
  |------|-----------------|----------------------|-----------|----------------------|-----------|-------------|
  | 1    | Accessories     | 18–22M               | 90–110%   | 90–110M              | 90–110%   | 6.8:1       |
  | 2    | Refurbished     | 28–40M               | 140–200%  | 140–200M             | 93–133%   | 5.2:1       |
  | 3    | Wearables       | 18–22M               | 90–110%   | 85–110M              | 57–73%    | 3.9:1       |
  | 4    | Tablets (bundled)| 8–15M               | 40–75%    | 70–90M               | 70–90%    | 2.4:1       |
  | 5    | Smartphones*    | 2–4M (standalone)   | 11–20%    | 15–25M               | 10–17%    | 0.3:1       |
  | 6    | Laptops/AI PC   | [No-Go]             | —         | 80–120M              | 53–80%    | 1.5:1       |

  *Smartphones with accessories attach: Tier A 12M = IDR 12–18M, Tier B = IDR 50–80M
  ```

- [ ] **Step 2: Draft Top 3 picks per tier**

  ```
  TOP 3 FOR TIER A (IDR 0–80M):
  1. Accessories (cases + screen protectors as entry) — IDR 5M min, [Go]
  2. Refurbished smartphones — IDR 8M min, [Go] with sourcing skill
  3. Wearables (TWS earbuds entry) — IDR 3M min, [Go]

  TOP 3 FOR TIER B (IDR 80–800M):
  1. Refurbished smartphones (certified pipeline) — highest absolute return
  2. Accessories (import route, private-label path) — best margin trajectory
  3. AI Laptops/Gaming (B2B + BNPL) — highest ASP, best for B2B channel
  ```

- [ ] **Step 3: Draft optimal capital allocation table (all 11 breakpoints)**

  For each breakpoint: show Conservative / Balanced / Aggressive allocation % and projected 12-month gross profit.

  ```
  Format per row: Allocation mix | Gross Profit 12M | Net Profit 12M (≈ Gross × 65%) | ROI%
  Net Profit ≈ Gross Profit × 65% (accounts for platform fees, shipping, returns, packaging,
  tax provision 7%). This ratio is approximate; product files have precise figures.

  5 juta:    100% accessories (cases + screen protectors only)
             Conservative: Gross IDR 3.8M | Net IDR 2.5M | ROI 50%
             Balanced:     Gross IDR 5.8M | Net IDR 3.8M | ROI 76%
             Aggressive:   Gross IDR 8.5M | Net IDR 5.5M | ROI 110%

  10 juta:   70% accessories / 30% refurbished (1 unit)
             Conservative: Gross IDR 7.7M  | Net IDR 5M   | ROI 50%
             Balanced:     Gross IDR 12.3M | Net IDR 8M   | ROI 80%
             Aggressive:   Gross IDR 18.5M | Net IDR 12M  | ROI 120%

  25 juta:   50% accessories / 35% refurbished / 15% wearables (TWS)
             Conservative: Gross IDR 21.5M | Net IDR 14M  | ROI 56%
             Balanced:     Gross IDR 33.8M | Net IDR 22M  | ROI 88%
             Aggressive:   Gross IDR 50.8M | Net IDR 33M  | ROI 132%

  50 juta:   40% accessories / 35% refurbished / 15% wearables / 10% smartphones
             Conservative: Gross IDR 43M   | Net IDR 28M  | ROI 56%
             Balanced:     Gross IDR 67.7M | Net IDR 44M  | ROI 88%
             Aggressive:   Gross IDR 102M  | Net IDR 66M  | ROI 132%

  80 juta:   35% accessories / 30% refurbished / 20% wearables / 15% smartphones
             Conservative: Gross IDR 64.6M | Net IDR 42M  | ROI 53%
             Balanced:     Gross IDR 101.5M| Net IDR 66M  | ROI 83%
             Aggressive:   Gross IDR 153.8M| Net IDR 100M | ROI 125%

  100 juta:  30% accessories / 30% refurbished / 20% wearables / 15% tablets / 5% phones
             Conservative: Gross IDR 80M   | Net IDR 52M  | ROI 52%
             Balanced:     Gross IDR 126.2M| Net IDR 82M  | ROI 82%
             Aggressive:   Gross IDR 190.8M| Net IDR 124M | ROI 124%

  150 juta:  25% accessories / 25% refurbished / 20% wearables / 20% tablets / 10% laptops
             Conservative: Gross IDR 120M  | Net IDR 78M  | ROI 52%
             Balanced:     Gross IDR 189.2M| Net IDR 123M | ROI 82%
             Aggressive:   Gross IDR 286.2M| Net IDR 186M | ROI 124%

  200 juta:  25% accessories / 20% refurbished / 20% wearables / 15% tablets / 20% laptops
             Conservative: Gross IDR 160M  | Net IDR 104M | ROI 52%
             Balanced:     Gross IDR 252.3M| Net IDR 164M | ROI 82%
             Aggressive:   Gross IDR 381.5M| Net IDR 248M | ROI 124%

  250 juta:  20% accessories / 20% refurbished / 15% wearables / 15% tablets / 30% laptops
             Conservative: Gross IDR 200M  | Net IDR 130M | ROI 52%
             Balanced:     Gross IDR 315.4M| Net IDR 205M | ROI 82%
             Aggressive:   Gross IDR 476.9M| Net IDR 310M | ROI 124%

  500 juta:  20% accessories / 15% refurbished / 15% wearables / 15% tablets / 35% laptops
             Conservative: Gross IDR 392.3M| Net IDR 255M | ROI 51%
             Balanced:     Gross IDR 615.4M| Net IDR 400M | ROI 80%
             Aggressive:   Gross IDR 930.8M| Net IDR 605M | ROI 121%

  800 juta:  15% accessories / 15% refurbished / 10% wearables / 10% tablets / 50% laptops
             Conservative: Gross IDR 603M  | Net IDR 392M | ROI 49%
             Balanced:     Gross IDR 947.7M| Net IDR 616M | ROI 77%
             Aggressive:   Gross IDR 1.43B | Net IDR 932M | ROI 117%
  ```

- [ ] **Step 4: Draft 12-month combined portfolio simulation**

  Show a worked example for IDR 50M Balanced allocation:
  ```
  Month 1–3:  Deploy per allocation above. Ramp up channels. Some slow turns.
              Est. monthly net profit: IDR 2.5–3M
  Month 4–6:  Channels established. Algorithm boost on Shopee/TikTok.
              Est. monthly net profit: IDR 4–5M
  Month 7–9:  Reinvest profits. Refurbished pipeline producing consistently.
              Est. monthly net profit: IDR 5–7M
  Month 10–12: Full run rate. BNPL + social commerce both active.
               Est. monthly net profit: IDR 6–9M
  12-month total: IDR 44–72M net profit on IDR 50M starting capital = 88–144% ROI
  ```

- [ ] **Step 5: Draft quick-reference risk matrix**

  ```markdown
  | Category        | Conservative     | Balanced         | Aggressive       |
  |-----------------|-----------------|-----------------|-----------------|
  | Accessories     | [Go] Tier A+B    | [Go] Tier A+B    | [Go] Tier A+B    |
  | Refurbished     | [Go] Tier A+B    | [Go] Tier A+B    | [Go] Tier B only |
  | Wearables       | [Go] Tier A+B    | [Go] Tier A+B    | [Go] Tier A+B    |
  | Tablets         | [Cond] Tier B    | [Cond] Tier A+B  | [Go] Tier B      |
  | Smartphones     | [Cond] attach    | [Cond] attach    | [Cond] attach    |
  | Laptops/AI PC   | [No-Go] Tier A   | [Cond] Tier B    | [Go] Tier B      |
  ```

- [ ] **Step 6: Commit**
  ```bash
  git add expected_return/00_overview.md
  git commit -m "feat: add overview with master rankings, allocation table, portfolio simulation"
  ```

---

## Task 8: Write `07_capital_allocation_calculator.md`

**Files:**
- Create: `expected_return/07_capital_allocation_calculator.md`

**Depends on:** Tasks 1–6 complete

This is a single-page lookup table. The reader comes here first: "I have IDR X. What do I do?"

- [ ] **Step 1: Draft the full lookup table**

  Use numbers from Task 7, Step 3. Format as clean Markdown table with all 11 breakpoints × 3 risk profiles. Include columns: Starting Capital, Recommended Allocation, Projected 12M Gross Profit, Projected 12M Net Profit (after opex), Estimated ROI%.

  Add a note below each row explaining the single most important action for that capital level:
  ```
  5 juta:   "Start with 100 phone cases from Tokopedia Grosir. Test 3 platforms before scaling."
  10 juta:  "Add 1 refurbished unit to test sourcing. Cases fund the refurb working capital."
  25 juta:  "Add TWS earbuds — instant volume on TikTok Shop. Refurb is your margin anchor."
  50 juta:  "Your first serious mixed portfolio. BNPL integration becomes worthwhile now."
  80 juta:  "Tier B floor — import route opens. 1688 agent unlocks 30–40% COGS reduction."
  100 juta: "Add tablets with bundle focus. Launch Shopee Official Store for trust badge."
  150 juta: "First laptops (2–3 units, B2B only). Hire 1 part-time ops person."
  200 juta: "Scale laptop B2B pipeline aggressively. Certified refurb pipeline at full volume."
  250 juta: "Consider private label accessories — 50–65% GM vs 28–45% reselling."
  500 juta: "Multi-brand, multi-channel operation. Monthly inventory reviews required."
  800 juta: "Tier B ceiling — consider distribution agreements, not just retail."
  ```

- [ ] **Step 2: Add break-even and risk summary section**

  Table: Category × Tier showing break-even months and max capital-at-risk IDR.

- [ ] **Step 3: Add quick formulas reference**

  Include the core formula block from the plan header for readers who want to run their own numbers.

- [ ] **Step 4: Commit**
  ```bash
  git add expected_return/07_capital_allocation_calculator.md
  git commit -m "feat: add capital allocation calculator with 11 IDR breakpoints and action notes"
  ```

---

## Final Verification Checklist

- [ ] All 8 files exist in `expected_return/`
- [ ] Every product file has all 10 sections per template (Sections 1–10 each present)
- [ ] Every product file states "Exchange rate: IDR 16,000 / USD 1" in its assumptions
- [ ] All 6 scenario combinations present (or stubbed) in each product file; stubs use exact wording: "Not modeled — see Go/No-Go verdict in Section 10"
- [ ] Every product file has Section 4 Risk/Reward ratio expressed as X:1
- [ ] IDR numbers consistent with IDR 16,000/USD exchange rate throughout
- [ ] Platform fees match: Conservative 4.25%, Balanced 4.50%, Aggressive 5.00%
- [ ] Return rates match spec: Accessories 3%, Refurb 4%, Phones 5%, Wearables 3%, Laptops 2%, Tablets 2%
- [ ] Turn days match: Conservative 90d, Balanced 60d, Aggressive 45d
- [ ] TWS earbuds in `01_accessories.md` and `04_wearables.md` use numerically identical GM inputs (28%/35%/43%)
- [ ] Tier A laptop scenarios are stubbed as [No-Go] with required wording, not blank
- [ ] All Go/No-Go verdicts use [Go] / [Cond] / [No-Go] — no "[Conditional]" or color references anywhere
- [ ] `00_overview.md` risk matrix uses symbol notation only
- [ ] `00_overview.md` contains the portfolio simulation section (12-month combined projection)
- [ ] Calculator has all 11 breakpoints: 5M, 10M, 25M, 50M, 80M, 100M, 150M, 200M, 250M, 500M, 800M
- [ ] Calculator has both Gross Profit 12M and Net Profit 12M columns
- [ ] Tax note (pre-tax + PPh obligation warning) present in Section 9 of all 6 product files
- [ ] BNPL merchant fee (3%) included in cost stack for Smartphones/Laptops/Tablets Balanced+Aggressive scenarios
- [ ] Laptop shipping override (IDR 25K/unit) and packaging override (IDR 50K/unit) applied in `05_laptops_ai_pc.md`
- [ ] Tablet shipping override (IDR 15K/unit) and packaging override (IDR 20K/unit) applied in `06_tablets.md`
- [ ] Tablet blended GM computed at 17% (not 20%) in anchor calculation
