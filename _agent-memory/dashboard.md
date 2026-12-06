# Dashboard Agent Memory — The Macro Brief

## Last Run
- **Date:** December 6, 2026 (Sunday)
- **Edition:** Vol. I, No. 33

---

## Current Data (as of December 6, 2026)

| Indicator | Value | Direction | Source / Date |
|---|---|---|---|
| Fed Funds Rate | 3.75–4.00% (mid: 3.88%) | → HOLD (Dec 9 hike 100% odds) | FOMC Oct 28–29, 2026; next meeting Dec 9 |
| CPI (YoY) | **NO DATA** (last confirmed: 3.7% Sept) | — | Oct 2026: MoM +0.4% only; no YoY due to Oct 2025 data gap |
| CPI (MoM) | +0.4% Oct | ↑ | BLS, released Nov 10 (October data) |
| Core CPI (YoY) | 3.1% (last confirmed Sept) | ↑ | BLS, released Oct 14 (September data) |
| Shelter (YoY) | 4.2% (last confirmed Sept) | ↑ | BLS, released Oct 14 (September data) |
| Energy (YoY) | +20.4% (last confirmed Sept) | ↑ | BLS, released Oct 14 (September data) |
| Unemployment | 4.0% | ↓ | BLS, released Dec 4 (November data) |
| Payrolls | -6,000 | ↓ MISS | BLS, released Dec 4 (November data); first negative of expansion |
| GDP Q3 2026 | **+4.3% annualized** | ↑ 2ND ESTIMATE | BEA, released Nov 25; final ~Dec 18 |
| 10-Year Treasury | **5.01%** | ↑ | Dec 4, 2026 (crossed 5% threshold) |
| Retail Sales (YoY) | +6.8% | ↑ | Census, released Nov 17 (October data) |
| M2 (YoY) | 5.9% | ↑ | Fed H.6, released ~Nov 24 (October data) |
| Core PCE (YoY) | 3.3% | ↑ | BEA, released Nov 25 (October data) |
| ISM Manufacturing PMI | **55.4** | ↑ | ISM, released Dec 1 (November data); 11th expansion month |
| Jobless Claims (weekly) | **181,000** | ↓ YEAR'S LOW | DOL, released Dec 3 (week ending Nov 28) |
| Jobless Claims (4-wk avg) | **194,000** | ↓ YEAR'S LOW | DOL, released Dec 3 |
| 30-yr Mortgage Rate | **7.21%** | ↓ | Freddie Mac PMMS, Nov 26 |
| Macro Sentiment | 50 / 100 | NEUTRAL | Dashboard calculation — payrolls miss offset by claims low + 10Y 5% |

---

## CRITICAL NOTE — October CPI Data Gap
The BLS did not collect October 2025 CPI data during the federal appropriations lapse. As a result, the October 2026 CPI report (released November 10) contains monthly data (+0.4% MoM) but **no year-over-year figure**. The CPI sparkline was NOT rolled forward — it still shows September as the latest YoY data point (3.7%). Dashboard card shows "OCT: +0.4% MOM (NO YOY DATA AVAIL.)". Last confirmed YoY = September 3.7%.
**November CPI releases December 10, 2026** — this will restore YoY comparisons. ROLL FORWARD cpi sparkline at that time.

---

## Yield Curve — December 4, 2026

| Tenor | Yield |
|---|---|
| 1-Month | 4.28% |
| 3-Month | 4.35% |
| 6-Month | 4.44% |
| 1-Year | 4.56% |
| 2-Year | 4.65% |
| 5-Year | 4.72% |
| 7-Year | 4.84% |
| 10-Year | 5.01% |
| 20-Year | 5.26% |
| 30-Year | 5.37% |

- **Curve shape:** Normal overall; 30Y kink shifted — 30Y 5.37% now above 20Y 5.26% (kink resolved)
- **Gradient color:** #C41E3A (red — 10Y above 5%)
- **Badge:** ▲ Normal
- **2s10s spread:** +36 bps
- **3m10y spread:** +66 bps
- **SVG Y range:** 4.08% to 5.62%, span 1.54%, Y(v) = 30 + (5.62 - v) / 1.54 * 112
- **Polygon baseline:** y=142
- **SVG polyline coords:**
  - 1M(4.28%): (46.0, 128.5), 3M(4.35%): (96.7, 123.0), 6M(4.44%): (147.3, 115.9)
  - 1Y(4.56%): (198.0, 106.4), 2Y(4.65%): (248.7, 99.3), 5Y(4.72%): (299.3, 93.8)
  - 7Y(4.84%): (350.0, 84.3), 10Y(5.01%): (400.7, 70.8), 20Y(5.26%): (451.3, 51.1)
  - 30Y(5.37%): (502.0, 42.4)

---

## FOMC Probability Bar

- **Next meeting:** December 9, 2026
- **Current rate:** 3.75–4.00% (held Oct 28–29, 10-2; Cook & Hammack dissented for hike)
- **HIKE +25 bps:** ~93%
- **HIKE +50 bps:** ~7%
- **HOLD:** 0%
- **CUT:** 0%
- **Bar setting:** CUT flex:0, HOLD flex:0, HIKE flex:100 (100%)
- **Source:** CME FedWatch snapshot December 4, 2026 (after Nov payrolls -6K, ISM 55.4, claims 181K)
- **Context:** Nov payrolls -6K (outlier); ISM 55.4 (11th month); claims 181K year's low; 10Y 5.01%

---

## Sparkline Arrays (as of December 6, 2026)

### fed-rate (12 months — UNCHANGED this run)
months: ["Oct","Nov","Dec","Jan '26","Feb","Mar","Apr","May","Jun","Jul","Aug","Sep"]
values: [3.83,3.63,3.63,3.63,3.63,3.63,3.63,3.63,3.63,3.63,3.63,3.88]
Note: ROLL FORWARD when December 9 FOMC acts (drop "Oct", add "Dec" at new mid-rate; if +25 bps → 4.13%)

### cpi (12 months — UNCHANGED — NO YoY for October due to data gap)
months: ["Oct","Nov","Dec","Jan '26","Feb","Mar","Apr","May","Jun","Jul","Aug","Sep"]
values: [2.6,2.8,2.9,3.1,3.3,3.6,3.8,4.2,3.5,3.4,3.4,3.7]
Note: NOT rolled forward — Oct 2026 CPI has no YoY figure. ROLL FORWARD when Nov CPI released Dec 10

### unemployment (12 months — ROLLED FORWARD this run)
months: ["Dec","Jan '26","Feb","Mar","Apr","May","Jun","Jul","Aug","Sep","Oct","Nov"]
values: [4.2,4.1,4.2,4.2,4.3,4.3,4.2,4.1,4.1,4.2,4.1,4.0]
Note: Rolled forward Dec 6 — dropped "Nov '25" (4.2%), added "Nov" (4.0%) for November jobs data released Dec 4.
Next: ROLL FORWARD when Dec jobs released ~Jan 8, 2027 (drop "Dec", add "Dec")

### treasury (12 months — ROLLED FORWARD this run)
months: ["Jan '26","Feb","Mar","Apr","May","Jun","Jul","Aug","Sep","Oct","Nov","Dec"]
values: [4.38,4.40,4.42,4.46,4.45,4.37,4.74,4.73,5.11,4.94,4.85,5.01]
Note: Rolled forward Dec 6 — dropped "Dec '25" (4.35%), added "Dec" (5.01%) for Dec 4 close.
Next: UPDATE IN-PLACE "Dec" if closing yield changes materially before next run

### retail (12 months — unchanged this run)
months: ["Dec","Jan '26","Feb","Mar","Apr","May","Jun","Jul","Aug","Sep","Oct","Nov"]
values: [4.5,4.3,4.2,4.2,4.2,4.9,6.9,6.7,5.0,6.0,6.3,6.8]
Note: Unchanged this run. Next: ROLL FORWARD when Nov retail released ~Dec 16 (drop "Dec", add "Dec" at new value)

### m2 (12 months — unchanged this run)
months: ["Nov","Dec","Jan '26","Feb","Mar","Apr","May","Jun","Jul","Aug","Sep","Oct"]
values: [4.3,4.4,4.5,4.6,4.6,4.7,5.6,5.5,5.4,5.7,5.7,5.9]
Note: Unchanged this run. Next: ROLL FORWARD when Nov H.6 released ~Dec 22–23 (drop "Nov", add "Nov")

### core-pce (12 months — unchanged this run)
months: ["Nov","Dec","Jan '26","Feb","Mar","Apr","May","Jun","Jul","Aug","Sep","Oct"]
values: [2.9, 3.0, 3.1, 3.1, 3.2, 3.3, 3.4, 3.3, 3.0, 3.0, 3.1, 3.3]
Note: Unchanged this run. Next: ROLL FORWARD when Nov Core PCE released ~Dec 23 (drop "Nov", add "Nov")

### ism-pmi (12 months — ROLLED FORWARD this run)
months: ["Dec","Jan '26","Feb","Mar","Apr","May","Jun","Jul","Aug","Sep","Oct","Nov"]
values: [47.9, 52.6, 52.4, 52.7, 52.7, 54.0, 53.3, 55.6, 54.6, 54.5, 55.5, 55.4]
Note: Rolled forward Dec 6 — dropped "Nov '25" (48.2), added "Nov" (55.4) for November ISM released Dec 1.
Next: ROLL FORWARD when Dec ISM released ~Jan 5, 2027 (drop "Dec", add "Dec")

### jobless-claims (12 months — UPDATED IN-PLACE this run)
months: ["Dec","Jan '26","Feb","Mar","Apr","May","Jun","Jul","Aug","Sep","Oct","Nov"]
values: [218, 213, 216, 211, 202, 215, 222, 203, 207, 200, 195, 194]
Note: Updated "Nov" in-place from 196 → 194 (DOL Dec 3; week ending Nov 28 — 181K weekly; 194K 4-wk avg).
Next: ROLL FORWARD when Dec data arrives (drop "Dec", add "Dec" at new value)

### gdp (8 quarters — unchanged this run)
months: ["Q4 '24","Q1 '25","Q2 '25","Q3 '25","Q4 '25","Q1 '26","Q2 '26","Q3 '26"]
values: [2.3,-0.3,2.8,1.9,0.5,2.1,2.2,4.3]
Note: GDP final estimate due ~Dec 18. ROLL FORWARD when Q4 '26 advance arrives (~Jan 29, 2027) — drop "Q4 '24", add "Q4 '26"

---

## What to Watch (Next 4 Events)

1. **Dec 9 (Wed)** — FOMC Decision — if hike: ROLL FORWARD fed-rate sparkline (drop "Oct", add "Dec" at 4.13% if +25bps or 4.38% if +50bps); update FOMC bar; update fomc-subtitle current rate
2. **Dec 10 (Thu)** — CPI, November 2026 (BLS) — if YoY available: ROLL FORWARD cpi sparkline (drop "Oct", add "Nov"); update CPI indicator card
3. **Dec 16 (Tue)** — Retail Sales, November 2026 (Census) — ROLL FORWARD retail sparkline
4. **Dec 18 (Thu)** — GDP Q3 Final (BEA) — UPDATE IN-PLACE Q3 '26 value if revised
5. **Dec 23 (Wed)** — Core PCE November + GDP Q3 Final (BEA) — ROLL FORWARD core-pce sparkline; ROLL FORWARD gdp if Q3 final significantly revised

---

## Push method
git add/commit/push works directly. Pre-authenticated via GitHub App.
NOTE: Fed Tracker agent also pushes to main — pull --rebase before push if rejected.

## Reliable data sources
- Fed Funds Rate: WebSearch → stocktitan.net, cnbc.com
- CPI / Core CPI / Shelter / Energy: WebSearch → cnbc.com, wsj.com
- Core PCE: WebSearch → bea.gov snippets, cnbc.com, stocktitan.net
- ISM PMI: WebSearch → prnewswire.com, textileworld.com, industrytoday.com
- Jobless Claims: WebSearch → fxstreet.com, ctasc.com, verifiedinvesting.com, qz.com
- Unemployment: WebSearch → roberthalf.com, cnbc.com
- GDP: WebSearch → indexbox.io, bondstats.org, advisorperspectives.com
- 10-yr Treasury / Yield Curve: WebSearch → etftrends.com (Treasury yields snapshot), treasury.gov snippets
- Retail Sales: WebSearch → census.gov snippets, programbusiness.com, proinvestorinsights.substack.com
- M2: WebSearch → FRED snippets, tradingeconomics.com, fxmacrodata.com
- FOMC odds: WebSearch "CME FedWatch [meeting date] probability" → CNBC, biggo.com/finance, centralbank.watch
- Mortgage rate: WebSearch "Freddie Mac PMMS" → globenewswire.com, wrenews.com, unitedstatesrealestateinvestor.com

## Run Log — December 6, 2026
- ISM Manufacturing PMI: **55.4** — ROLLED FORWARD (dropped "Nov '25"/48.2; added "Nov"/55.4; ISM Dec 1)
- Unemployment: **4.0%** — ROLLED FORWARD (dropped "Nov '25"/4.2%; added "Nov"/4.0%; BLS Dec 4)
- Payrolls: **-6,000** — first negative of expansion; ISM Employment index contradicts (highest since 2022)
- 10-yr Treasury: **5.01%** — ROLLED FORWARD (dropped "Dec '25"/4.35; added "Dec"/5.01; Dec 4 close)
- Jobless Claims: 181K weekly / **194K 4-wk avg** — UPDATED IN-PLACE "Nov" 196→194 (DOL Dec 3; year's low)
- FOMC Bar: Updated to 100% hike (CUT 0%, HOLD 0%, HIKE 100%); 93% +25bps / 7% +50bps
- Macro Sentiment: 52 → **50** / 100 NEUTRAL
- Footer: "November 2026" → "December 2026"
- Fed Rate note: Updated to reflect Dec 4 100% hike odds
- CPI: NO CHANGE (data gap persists; Nov CPI releases Dec 10)
- GDP: NO CHANGE (unchanged at +4.3%; final estimate ~Dec 18)
- Retail Sales: NO CHANGE (unchanged at +6.8%; Nov retail releases ~Dec 16)
- M2: NO CHANGE (unchanged at 5.9%; Nov H.6 releases ~Dec 22–23)
- Core PCE: NO CHANGE (unchanged at 3.3%; Nov Core PCE releases ~Dec 23)
