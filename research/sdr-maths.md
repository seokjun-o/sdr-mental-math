# What maths does a tech SDR actually do?

Research for [issue #2](https://github.com/seokjun-o/sdr-mental-math/issues/2) (map: [#1](https://github.com/seokjun-o/sdr-mental-math/issues/1)). Gathered 2026-12-18.

**Short answer:** An SDR's maths is mostly about **pricing** (monthly↔annual, per seat, discounts) on calls and in emails, and about **their own numbers** (meetings vs quota, activity→meeting funnel, commission) when planning. Nearly all of it is multiplication or division by 12, by a seat count, or by a "nice" percentage. That suits mental maths well, as long as the drill numbers are rounded the way real price lists and quotas are. ARR, pipeline coverage and growth % are things SDRs need to *understand*, but they work them out less often. In the drills they fit best as simple versions.

## Sources and how much to trust them

| Source | What it gives | Trust |
|---|---|---|
| [Bridge Group, 2025 SDR Models & Metrics Report](https://www.bridgegroupinc.com/research/2025-sdr-models-metrics-report-the-bridge-group) | SDR comp, quota, attainment, activity (351 B2B companies, 10th edition) | High: the standard benchmark survey for SDRs. Summary page only, since the full report is gated |
| [Gong Labs, "Insights from 300M cold calls"](https://www.gong.io/resources/labs/the-hidden-power-of-cold-calling-insights-from-300m-calls/) | Connect rate, set rate | Medium-high: first-party platform data, but published by a vendor |
| [Salesforce, pipeline coverage](https://www.salesforce.com/blog/sales/pipeline-coverage/) | Coverage formula, critique of the 3x rule | Medium-high: first-party CRM vendor |
| [ChartMogul MRR](https://chartmogul.com/saas-metrics/mrr/) / [ARR](https://chartmogul.com/saas-metrics/arr/) | Metric definitions, normalising plans, how discounts are treated | Medium-high: subscription-analytics vendor whose product computes these metrics |
| SEC 10-K filings: [PagerDuty FY26](https://www.sec.gov/Archives/edgar/data/1568100/000156810026000012/pd-20260131.htm), [SailPoint FY26](https://www.sec.gov/Archives/edgar/data/2030781/000203078126000003/sail-20260131.htm) | How public SaaS companies actually define ARR | High: audited filings (ARR itself is a non-GAAP metric) |
| [Salesforce Sales Cloud pricing](https://www.salesforce.com/sales/pricing/) | Real per-user/month price points | High: first-party price list |
| [SaaS Capital growth benchmarks](https://www.saas-capital.com/research/private-saas-company-growth-rate-benchmarks/) | Typical SaaS growth % | High: annual survey of more than 1,000 private B2B SaaS companies |
| [SaaStr on Vendr discount data](https://www.saastr.com/vendr-the-average-saas-discount-is-about-10-and-trending-down) | Average negotiated discount | Medium: secondary write-up of Vendr data from around Q2 2023. Vendr's own page returned 403 |

## The calculations

Each entry gives the definition (with its source), typical number ranges, and whether it works as mental maths.

### 1. Monthly ↔ annual price (MRR ↔ ARR)

- **Definition.** MRR is "the normalized, predictable revenue a subscription business expects each month", calculated as the payment divided by the number of months in the billing interval. So a $60 annual prepay counts as $5 MRR ([ChartMogul MRR](https://chartmogul.com/saas-metrics/mrr/)). The run-rate ARR is **MRR × 12** ([ChartMogul ARR](https://chartmogul.com/saas-metrics/arr/)).
- **Caveat: public companies define ARR differently.** PagerDuty: "the annualized recurring revenue of all active contracts at the end of a reporting period". SailPoint: "dividing the active contract value by the number of days of the contract and then multiplying by 365" (10-Ks above). A survey of 10-K filings found ARR is "rarely simple calculation of monthly price x 12" for public companies ([Ordway](https://ordwaylabs.com/wp-content/uploads/2023/07/ARR-Public-Company-SaaS-and-Cloud-Report-July-2023-Exec-Summary.pdf)). For an SDR quoting a price, ×12 / ÷12 is the right model.
- **Ranges.** List prices are quoted per user per month and billed annually. For example, Salesforce Sales Cloud is $25 / $100 / $195 / $395 / $550 per user/month ([pricing page](https://www.salesforce.com/sales/pricing/)). Typical drill range: $10 to $600 per seat/month, and annual deals from about $1k to $500k.
- **Mental maths:** Yes, and this is the most useful drill. ×12 = ×10 + ×2. ÷12 is harder, so use numbers that divide cleanly.

### 2. Price per seat ↔ total contract value

- **Definition.** Total = seats × price per seat × months (or × 12 for annual). Per seat = total ÷ seats. Pricing is per user per month ([Salesforce pricing](https://www.salesforce.com/sales/pricing/)). Multi-year: Annual Recurring Revenue = total contract value ÷ number of years ([ChartMogul ARR](https://chartmogul.com/saas-metrics/arr/)).
- **Ranges.** 5 to 500 seats. Contract terms of 1, 2 or 3 years.
- **Mental maths:** Yes when the seat counts are round (10, 25, 50, 100, 250). Something like 37 seats × $195 × 12 needs a calculator. A drill can use "nice" seats and prices that are a multiple of 5.

### 3. Discount %

- **Definition.** Discounted price = list × (1 − d). Discount % = (list − net) ÷ list. A 20% discount on a $10 plan gives $8 MRR, and MRR should reflect the price actually paid, not the list price ([ChartMogul MRR](https://chartmogul.com/saas-metrics/mrr/)).
- **Ranges.** Vendr's average negotiated SaaS discount was about **10%** and falling in 2023 ([SaaStr/Vendr](https://www.saastr.com/vendr-the-average-saas-discount-is-about-10-and-trending-down)). Realistic drill range: 5 to 30%, in steps of 5. Also "annual prepay saves X%" style offers (e.g. 2 months free = 16.7%).
- **Mental maths:** Yes for 5, 10, 15, 20, 25 and 50%. Reverse problems ("$80 after 20% off, what was the list?") are a good harder tier.

### 4. Quota attainment %

- **Definition.** Attainment = actual ÷ quota × 100. SDR quota is usually counted in **meetings held / opportunities**, not revenue. The Bridge Group's global median monthly quota is **10 Stage-0 meetings held** (16.0 introductory, 10.4 semi-qualified, 9.0 fully qualified models) and **6 Stage-1 converted** ([Bridge Group 2025](https://www.bridgegroupinc.com/research/2025-sdr-models-metrics-report-the-bridge-group)).
- **Ranges.** Quota of 6 to 20 meetings/month. In 2025, **60% of SDRs were at quota**, the lowest in the series. Attainment values in drills: 40 to 150%.
- **Mental maths:** Yes. Small whole numbers ("7 of 10", "13 of 16") and "how many more meetings to hit 100% / 120%?"

### 5. Funnel / conversion rates (dials → conversations → meetings → opportunities)

- **Definition.** Rate = next-stage count ÷ previous-stage count. Gong: **connect rate** = answered calls ÷ dials, 5.4% for the average rep and 13.3% top-quartile. **Set rate** (conversations → meeting booked) is 4.6% average and 16.7% top-quartile. Gong's illustration is that 800 dials/month gives about 2 meetings for the average rep and about 18 for the top rep ([Gong Labs, 300M+ calls](https://www.gong.io/resources/labs/the-hidden-power-of-cold-calling-insights-from-300m-calls/)). Bridge Group: 10 meetings held → 6 converted means about **60% held→opportunity**. The median SDR does **112 activities/day** (44 phone, 41 email, 19 LinkedIn, 8 other) and has about **4.1 quality conversations/day** ([Bridge Group 2025](https://www.bridgegroupinc.com/research/2025-sdr-models-metrics-report-the-bridge-group)).
- **Typical SDR use.** Working backwards: "To book 10 meetings at a 5% set rate I need 200 conversations, which at a 5% connect rate is 4,000 dials."
- **Mental maths:** Yes when the rates are round (5%, 10%, 20%, 25%, 50%). Chained backwards problems make a good "hard" tier. The real rates (5.4%, 13.3%) are calculator territory, so round them.

### 6. Pipeline coverage ratio

- **Definition.** The simple form is pipeline ÷ quota (e.g. "3x"). Salesforce's per-rep version is: coverage = annual quota ÷ win rate ÷ (365 ÷ sales-cycle days). Example: $100k quota, 25% win rate, 60-day cycle → $65,757 of pipeline. "The 3x pipeline coverage ratio works only when your win rate is exactly 33% and your sales cycle is exactly one year." Win rates of 10% and 50% imply 10x and 2x coverage ([Salesforce](https://www.salesforce.com/blog/sales/pipeline-coverage/)).
- **Ranges.** 2x to 5x is common. Raw pipeline sourced per SDR is a median of **$3.78M/year**, with the middle 50% between $1.9M and $6.4M ([Bridge Group 2025](https://www.bridgegroupinc.com/research/2025-sdr-models-metrics-report-the-bridge-group)).
- **Mental maths:** The simple version (pipeline ÷ target, or target ÷ win rate) works. The cycle-adjusted Salesforce formula doesn't, and it is mostly an AE or manager calculation rather than something an SDR works out.

### 7. Commission / OTE split

- **Definition.** OTE = base + variable at 100% attainment. Bridge Group 2025: median SDR **OTE $80k**, split **68:32** (**$55k base / $25k variable**). OTE has been unchanged since 2022 ([Bridge Group 2025](https://www.bridgegroupinc.com/research/2025-sdr-models-metrics-report-the-bridge-group)).
- **Derived SDR maths** (my construction, not from a source): variable per meeting = annual variable ÷ annual meeting quota, e.g. $25k ÷ 120 ≈ $208. Monthly variable = $25k ÷ 12 ≈ $2,083. Payout = variable × attainment %, often with accelerators above 100%. The page doesn't describe how variable pay is paid out, so plans vary by company.
- **Ranges.** OTE $60k to $100k. Variable 25 to 40% of OTE. Per-meeting bounties of about $50 to $300.
- **Mental maths:** Yes for split percentages and attainment × variable with round numbers. Dividing by 12 needs pre-chosen numbers.

### 8. Growth %

- **Definition.** Growth % = (new − old) ÷ old × 100, for example year-over-year ARR growth, or a prospect's headcount growth used as a talking point.
- **Ranges.** The median private B2B SaaS company grew **22%** in 2025, down from 25% in 2024 (survey of more than 1,000 companies; [SaaS Capital](https://www.saas-capital.com/research/private-saas-company-growth-rate-benchmarks/)). Drill range: −20% to +100%.
- **Mental maths:** Yes when old values are round (100k → 125k). Reverse problems ("grew 25% to $500k, what was it before?") are a hard tier.

## Realistic for mental maths: summary

| Calculation | Who uses it, when | Mental? |
|---|---|---|
| Monthly ↔ annual (×12 / ÷12) | SDR on calls and in emails | Yes, core |
| Seats × price | SDR on calls | Yes, with round seats |
| Discount % (forward and reverse) | SDR on calls | Yes, core |
| Quota attainment, gap to quota | SDR planning | Yes, core |
| Funnel rates / working backwards | SDR planning | Yes, with round rates |
| Commission / OTE split | SDR planning | Yes, with round numbers |
| Growth % | SDR research and talk tracks | Yes, with round numbers |
| Pipeline coverage (simple) | Mostly AE / manager | Yes, simple version only |
| Pipeline coverage (cycle-adjusted), 10-K-style ARR | Finance / RevOps | No, calculator |

## Surprises and gaps

- **SDR quota is meetings, not dollars.** The median is 10 meetings held per month (down 40% since 2018). Dollar maths shows up in prospect pricing conversations, not in the SDR's own quota.
- **The "3x coverage rule" is a special case.** Salesforce itself says it holds only at a 33% win rate and a 1-year cycle.
- **"ARR = MRR × 12" is the practitioner shortcut, not the GAAP or filing definition.** Public companies use contract-based definitions that differ from one another.
- **Real benchmark rates are ugly** (5.4%, 4.6%, 13.3%). The drills should round them to friendly values; this is a design decision for the problem catalogue.
- **Gaps:** The full Bridge Group report is gated (summary only). Vendr's primary discount page blocked fetching, so the 10% figure comes from a secondary write-up. No primary source describes standard SDR commission payout mechanics.
