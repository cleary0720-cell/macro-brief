# Dashboard Agent Memory — The Macro Brief

## Last Run
- **Date:** November 29, 2026 (Sunday)
- **Edition:** Vol. I, No. 32

---

## Current Data (as of November 29, 2026)

| Indicator | Value | Direction | Source / Date |
|---|---|---|---|
| Fed Funds Rate | 3.75–4.00% (mid: 3.88%) | → HOLD | FOMC Oct 28–29, 2026; next meeting Dec 9 |
| CPI (YoY) | **NO DATA** (last confirmed: 3.7% Sept) | — | BLS Oct 10 report: +0.4% MoM only; no YoY due to Oct 2025 data gap |
| CPI (MoM) | +0.4% Oct | ↑ | BLS, released Nov 10 (October data) |
| Core CPI (YoY) | 3.1% (last confirmed Sept) | ↑ | BLS, released Oct 14 (September data) |
| Shelter (YoY) | 4.2% (last confirmed Sept) | ↑ | BLS, released Oct 14 (September data) |
| Energy (YoY) | +20.4% (last confirmed Sept) | ↑ | BLS, released Oct 14 (September data) |
| Unemployment | 4.1% | ↓ | BLS, released Nov 6 (October data) |
| Payrolls | +165,000 | ↑ | BLS, released Nov 6 (October data) |
| GDP Q3 2026 | **+4.3% annualized** | ↑ 2ND ESTIMATE | BEA, released Nov 25; up from +3.4% advance |
| 10-Year Treasury | **4.85%** | ↓ | Nov 25, 2026 |
| Retail Sales (YoY) | +6.8% | ↑ | Census, released Nov 17 (October data) |
| M2 (YoY) | **5.9%** | ↑ | Fed H.6, released ~Nov 24 (October data); ROLLED FORWARD this run |
| Core PCE (YoY) | **3.3%** | ↑ | BEA, released Nov 25 (October data); ROLLED FORWARD this run |
| ISM Manufacturing PMI | 55.5 | ↑ | ISM, released Nov 3 (October data) |
| Jobless Claims (weekly) | 189,000 | ↓ | DOL, released Nov 26 (week ending Nov 22 — Thanksgiving week) |
| Jobless Claims (4-wk avg) | **196,000** | ↓ YEAR'S LOW | DOL, released Nov 26 |
| Continuing Claims | 1,744,000 | ↓ | DOL, released Nov 26 (through Nov 15) |
| 30-yr Mortgage Rate | **7.28%** | → | Freddie Mac PMMS, Nov 19 (last survey before Thanksgiving; no Nov 26 release confirmed) |
| Macro Sentiment | 52 / 100 | NEUTRAL | Dashboard calculation — GDP upgrade offset by PCE re-acceleration |

---

## CRITICAL NOTE — October CPI Data Gap
The BLS did not collect October 2025 CPI data during the federal appropriations lapse. As a result, the October 2026 CPI report (released November 10) contains monthly data (+0.4% MoM) but **no year-over-year figure**. The CPI sparkline was NOT rolled forward — it still shows September as the latest YoY data point (3.7%). Dashboard card shows "OCT: +0.4% MOM (NO YOY DATA AVAIL.)". Last confirmed YoY = September 3.7%.

---

## Yield Curve — November 25, 2026

| Tenor | Yield |
|---|---|
| 1-Month | 4.27% |
| 3-Month | 4.34% |
| 6-Month | 4.44% |
| 1-Year | 4.56% |
| 2-Year | 4.61% |
| 5-Year | 4.65% |
| 7-Year | 4.74% |
| 10-Year | 4.85% |
| 20-Year | 5.28% |
| 30-Year | 5.24% |

- **Curve shape:** Normal overall; 20Y kink persists for 3rd consecutive week (20Y 5.28% > 30Y 5.24%)
- **Gradient color:** #1B5E20 (green)
- **Badge:** ▲ Normal
- **2s10s spread:** +24 bps
- **3m10y spread:** +51 bps
- **SVG Y range:** 4.07% to 5.48%, span 1.41%, Y(v) = 30 + (5.48 - v) / 1.41 * 112
- **Polygon baseline:** y=142
- **Grid lines at:** 4.27% (y=130.0), 4.67% (y=98.3), 5.07% (y=66.7), 5.47% (y=35.0)
- **SVG polyline coords:**
  - 1M(4.27%): (46.0, 129.3), 3M(4.34%): (96.7, 123.7), 6M(4.44%): (147.3, 115.8)
  - 1Y(4.56%): (198.0, 106.2), 2Y(4.61%): (248.7, 102.2), 5Y(4.65%): (299.3, 99.0)
  - 7Y(4.74%): (350.0, 91.8), 10Y(4.85%): (400.7, 83.0), 20Y(5.28%): (451.3, 48.7)
  - 30Y(5.24%): (502.0, 51.9)

---

## FOMC Probability Bar

- **Next meeting:** December 9, 2026
- **Current rate:** 3.75–4.00% (held Oct 28–29, 10-2; Cook & Hammack dissented for hike)
- **HIKE +25 bps:** ~98% (highest since post-CPI peak)
- **HOLD:** ~2%
- **CUT:** 0%
- **Source:** CME FedWatch snapshot November 25, 2026 (after Core PCE 3.3% and GDP +4.3% releases)
- **Context:** Fed entered blackout Nov 23; Core PCE 3.3% hottest since late 2023; GDP +4.3%; claims 196K 4-wk avg (year's low)

---

## Sparkline Arrays (as of November 29, 2026)

### fed-rate (12 months — unchanged this run)
months: ["Oct","Nov","Dec","Jan '26","Feb","Mar","Apr","May","Jun","Jul","Aug","Sep"]
values: [3.83,3.63,3.63,3.63,3.63,3.63,3.63,3.63,3.63,3.63,3.63,3.88]
Note: ROLL FORWARD when December 9 FOMC acts (drop "Oct", add "Dec" at new mid-rate; if +25 bps → 4.13%)

### cpi (12 months — UNCHANGED — NO YoY for October due to data gap)
months: ["Oct","Nov","Dec","Jan '26","Feb","Mar","Apr","May","Jun","Jul","Aug","Sep"]
values: [2.6,2.8,2.9,3.1,3.3,3.6,3.8,4.2,3.5,3.4,3.4,3.7]
Note: NOT rolled forward — Oct 2026 CPI has no YoY figure. ROLL FORWARD when Nov CPI released ~Dec 10

### unemployment (12 months — unchanged this run)
months: ["Nov","Dec","Jan '26","Feb","Mar","Apr","May","Jun","Jul","Aug","Sep","Oct"]
values: [4.2,4.2,4.1,4.2,4.2,4.3,4.3,4.2,4.1,4.1,4.2,4.1]
Note: Next: ROLL FORWARD when Nov jobs released ~Dec 4 (drop "Nov", add "Nov")

### treasury (12 months — UPDATED IN-PLACE this run)
months: ["Dec","Jan '26","Feb","Mar","Apr","May","Jun","Jul","Aug","Sep","Oct","Nov"]
values: [4.35,4.38,4.40,4.42,4.46,4.45,4.37,4.74,4.73,5.11,4.94,4.85]
Note: Updated "Nov" in-place from 4.92 → 4.85 (Nov 25 close — same calendar month).
Next: ROLL FORWARD when Dec data arrives (drop "Dec", add "Dec" at new value)

### retail (12 months — unchanged this run)
months: ["Dec","Jan '26","Feb","Mar","Apr","May","Jun","Jul","Aug","Sep","Oct","Nov"]
values: [4.5,4.3,4.2,4.2,4.2,4.9,6.9,6.7,5.0,6.0,6.3,6.8]
Note: Unchanged this run. Next: ROLL FORWARD when Nov retail released ~Dec 15 (drop "Dec", add "Dec" at new value)

### m2 (12 months — ROLLED FORWARD this run)
months: ["Nov","Dec","Jan '26","Feb","Mar","Apr","May","Jun","Jul","Aug","Sep","Oct"]
values: [4.3,4.4,4.5,4.6,4.6,4.7,5.6,5.5,5.4,5.7,5.7,5.9]
Note: Rolled forward Nov 29 — dropped "Oct '25" (4.2%), added "Oct" (5.9%) for October H.6 data.
Next: ROLL FORWARD when Nov H.6 released ~Dec 22–23 (drop "Nov", add "Nov")

### core-pce (12 months — ROLLED FORWARD this run)
months: ["Nov","Dec","Jan '26","Feb","Mar","Apr","May","Jun","Jul","Aug","Sep","Oct"]
values: [2.9, 3.0, 3.1, 3.1, 3.2, 3.3, 3.4, 3.3, 3.0, 3.0, 3.1, 3.3]
Note: Rolled forward Nov 29 — dropped "Oct '25" (2.8%), added "Oct" (3.3%) for October PCE data released Nov 25.
Next: ROLL FORWARD when Nov Core PCE released ~Dec 23 (drop "Nov", add "Nov")

### ism-pmi (12 months — unchanged this run)
months: ["Nov","Dec","Jan '26","Feb","Mar","Apr","May","Jun","Jul","Aug","Sep","Oct"]
values: [48.2, 47.9, 52.6, 52.4, 52.7, 52.7, 54.0, 53.3, 55.6, 54.6, 54.5, 55.5]
Note: ROLL FORWARD when Nov ISM Manufacturing released Dec 1 (drop "Nov", add "Nov")

### jobless-claims (12 months — UPDATED IN-PLACE this run)
months: ["Dec","Jan '26","Feb","Mar","Apr","May","Jun","Jul","Aug","Sep","Oct","Nov"]
values: [218, 213, 216, 211, 202, 215, 222, 203, 207, 200, 195, 196]
Note: Updated "Nov" in-place from 198 → 196 (DOL Nov 26; Thanksgiving week ending Nov 22 — 189K weekly; 196K 4-wk avg).
Next: ROLL FORWARD when Dec data arrives (drop "Dec", add "Dec" at new value)

### gdp (8 quarters — UPDATED IN-PLACE this run)
months: ["Q4 '24","Q1 '25","Q2 '25","Q3 '25","Q4 '25","Q1 '26","Q2 '26","Q3 '26"]
values: [2.3,-0.3,2.8,1.9,0.5,2.1,2.2,4.3]
Note: Updated IN-PLACE Q3 '26 from 3.4 → 4.3 (BEA second estimate, Nov 25). Final estimate ~Dec 18.
Next: ROLL FORWARD when Q4 '26 advance arrives (~Jan 29, 2027) — drop "Q4 '24", add "Q4 '26"

---

## What to Watch (Next 4 Events)

1. **Dec 1 (Mon)** — ISM Manufacturing PMI, November 2026 — ROLL FORWARD ism-pmi sparkline
2. **Dec 4 (Fri)** — Jobs Report, November 2026 (BLS) — ROLL FORWARD unemployment sparkline
3. **Dec 9 (Wed)** — FOMC Decision — if hike: ROLL FORWARD fed-rate sparkline (drop "Oct", add "Dec" at 4.13% if +25bps); update FOMC bar
4. **Dec 10 (Thu)** — CPI, November 2026 (BLS) — if YoY available: ROLL FORWARD cpi sparkline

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

## Run Log — November 29, 2026
- Fed Rate: 3.88% midpoint — HELD; Dec 9 at **~98% hike** (CME FedWatch Nov 25)
- CPI: **Oct MoM +0.4% / NO YoY** — data gap; sparkline NOT rolled (unchanged)
- Core CPI: 3.1% last confirmed Sept — no change
- Core PCE: **3.3% Oct** — ROLLED FORWARD (dropped "Oct '25"/2.8%; added "Oct"/3.3%; BEA Nov 25)
- ISM Manufacturing PMI: 55.5 — unchanged (Nov data Dec 1)
- Unemployment: 4.1% — unchanged (Nov jobs Dec 4)
- GDP: **+4.3%** (UPDATED IN-PLACE — BEA 2nd estimate Nov 25; up from +3.4% advance)
- 10-yr Treasury: **4.85%** (UPDATED IN-PLACE — Nov 25; down from 4.92%)
- Jobless Claims: 189K weekly / **196K 4-wk avg** (UPDATED IN-PLACE — DOL Nov 26 Thanksgiving week; year's low)
- Retail Sales: +6.8% — unchanged
- M2: **5.9% Oct** — ROLLED FORWARD (dropped "Oct '25"/4.2%; added "Oct"/5.9%; Fed H.6 ~Nov 24)
- 30-yr Mortgage: **7.28%** (Freddie Mac PMMS Nov 19; no Thanksgiving-week release confirmed)
- FOMC odds: CUT 0% / HOLD 2% / HIKE 98% — Dec 9; blackout started Nov 23
- Sentiment: **52/100 NEUTRAL** (unchanged — GDP upgrade to +4.3% offset by Core PCE re-acceleration to 3.3%)
- Sparklines updated in-place: treasury (4.92→4.85), jobless-claims (198→196), gdp (3.4→4.3)
- Sparklines rolled forward: m2 (Oct '25/4.2 dropped; Oct/5.9 added), core-pce (Oct '25/2.8 dropped; Oct/3.3 added)
- Unchanged: cpi, retail, fed-rate, unemployment, ism-pmi
