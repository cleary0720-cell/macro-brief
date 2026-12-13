# Fed Tracker Agent Memory
Last updated: December 13, 2026

## Push method
git add/commit/push works directly. Pre-authenticated via GitHub App. Never use urllib, MCP base64, or hardcoded tokens.

## Reliable data sources
- Fed Funds Rate & FOMC decisions: federalreserve.gov press release pages; CNBC, stockanalysis.com, maseconomics.com, stablecoininsider.org, stocktitan.net cover decisions same day
- FOMC dot plot / SEP: chase.com/investments, futunn.com, longbridge.com cover same day
- Effective rate: FRED (updates next day after FOMC action); mid-point of target range = good estimate (3.75-4.00% → 3.88%; 4.00-4.25% → 4.13%)
- Market probabilities: CME FedWatch Tool; kucoin.com (flash notes citing CME), frenzycap.com, srnnews.com, thestreet.com carry CME readings
- Vote breakdown: Federal Reserve press releases, stocktitan.net, reuters.com, forbes.com
- Next meeting schedule: federalreserve.gov/monetarypolicy/fomccalendars.htm (via WebSearch)
- CPI: maseconomics.com, nowflation.com, axios.com, morningstar.com cover BLS releases same day
- Mortgage rates: Freddie Mac PMMS (via streetinsider.com, morningstar.com Globe Newswire; released each Thursday; use most recent confirmed)

## Known issues
- federalreserve.gov and FRED WebFetch returns 403 in CCR — always use WebSearch
- Use extended mode for FOMC-related searches to get same-day coverage
- The FOMC-RATE section notes are VERY long (all on a single line 278); use grep -c to count occurrences before editing
- EDIT STRATEGY: Use python3 to do string replacements on the entire file (read, replace, write). This avoids the Edit tool's limitations with very long lines.
- When targeting card-specific endings (Cards 1 and 2 share similar endings), use more context (the plain-English box that follows each card) to uniquely identify the replacement target.

## Current state
- **Target range:** 4.00%–4.25% (HIKE +25bp at Dec 9, 2026 meeting; 12-0 unanimous vote)
- **Effective rate:** ~4.13% (expected; FRED will confirm Dec 10 or 11)
- **Vote:** 12-0 unanimous (Trump sent email urging no hike; committee voted unanimously)
- **Statement:** "This policy action will support the timely return of inflation to 2%"
- **SEP dot plot:** median 2027 year-end 4.6% (from 4.1% Sep); 9 members see 2 more hikes in 2027; 8 see 3 more
- **Chair Warsh:** "We're on the right track." Withheld his dot; may reform dot plot practice in 2027
- **2026 GDP forecast:** 2.9% (raised from 2.3%)
- **Core PCE 2026 forecast:** 3.3% (lowered 0.1pp)
- **CPI Nov 2026 (released Dec 10):** 3.7% YoY (first annual rate since Sep; Oct was missing due to BLS data gap); core CPI 2.9% YoY; headline −0.1% MoM; gasoline −8.6% MoM
- **Next meeting:** January 26–27, 2027 (decision Jan 27)
- **JS countdown target:** 2027-01-27T19:00:00Z
- **Market odds Jan 27:** ~75.8% hike / ~24.2% hold (CME FedWatch, Dec 10; KuCoin/Reuters)
- **FOMC History:** Dec 9 row added (first in table)
- **MEANS-FOR-YOU:** Updated for 4.00%–4.25% rate environment
- **Mortgage rate:** 7.23% (Freddie Mac PMMS Dec 10, 2026; first post-hike reading; up 2bps from 7.21%)
- **Prime rate:** 7.25% (Fed Funds upper bound + 3%)

## CME FedWatch odds evolution
- Dec 11: ~73.5% 25bp hike / ~26.5% hold / 0% cut for Jan 27, 2027 (CME FedWatch via BBX citing CME directly, Dec 10–11; slight softening post-CPI)
- Dec 10: ~75.8% 25bp hike / ~24.2% hold / 0% cut for Jan 27, 2027 (CME FedWatch via KuCoin/Reuters, Dec 10; post-Dec 9 decision + CPI Nov data)
- Dec 9 (pre-decision): ~94.9% 25bp hike / ~5.1% 50bp / ~0% hold (Kiplinger live blog); Reuters: 93/93 economists forecast +25bp hike
- Dec 8: ~93.6% 25bp hike / ~6.4% 50bp / ~0% hold
- Dec 7: ~92.6% 25bp hike / ~7.4% 50bp / ~0% hold (unchanged from Fri Dec 5 close)
- Dec 6: ~92.6% 25bp hike / ~7.4% 50bp / ~0% hold (Sunday, markets closed)
- Dec 5: ~92.6% 25bp hike / ~7.4% 50bp / ~0% hold (CME, Dec 4 close / Dec 5 weekend)
- Dec 4: ~91.5% 25bp hike / ~8.5% 50bp / ~0% hold (CME, Dec 4 post-jobs; any-hike ~100%)
- Dec 3: ~91% 25bp hike / ~9% 50bp / ~0% hold (CME, Dec 3; any-hike ~100%)
- Dec 2: ~75% 25bp hike / ~15% 50bp / ~10% hold (CME, Dec 2; any-hike ~90%)
- Dec 1: ~96% 25bp hike / ~4% 50bp / ~1% hold (CME/Kalshi, Dec 1 morning)
- Nov 30: ~99.9% 25bp hike / ~0.1% hold / 0% 50bp
- Nov 25: ~97.8% 25bp hike / ~2.2% hold / 0% 50bp (PANews/CME, Nov 25 post-PCE)

## CPI data
- **November 2026 (released Dec 10, 2026):** 3.7% YoY (first annual rate since September; October was missing due to BLS data gap from prior appropriations lapse)
  - Headline MoM: −0.1% (vs +0.4% October)
  - Core CPI YoY: 2.9% (highest annual rate in over a year)
  - Core CPI MoM: +0.2%
  - Gasoline: −8.6% MoM; +22.2% YoY
  - Drivers: energy led decline; gasoline plunged 8.6% but still 22.2% higher than year ago
- **September 2026:** 3.7% YoY; Core CPI 3.1% YoY (last confirmed before BLS data gap)
- **October 2026:** No YoY figure (BLS data gap due to appropriations lapse)

## ISM Services PMI data
- **November 2026 (released Dec 3, 2026):** 55.8% (up from 54.5 Oct; beat 54.5 consensus; 29th consecutive expansion)
- **October 2026:** 54.5%

## ISM Manufacturing PMI data
- **November 2026 (released Dec 1, 2026):** 55.4% (vs Oct 55.5%)
- **October 2026:** 55.5%

## October PCE data (Nov 25, 2026 release)
- **Core PCE October:** 3.3% YoY (up from 3.1% September; +0.3% MoM)
- **Headline PCE October:** 3.8% YoY (+0.3% MoM)
- **GDP Q3 2026 2nd estimate:** 4.3% annualized (revised up from 3.4% advance)

## November 2026 Jobs Report (released Dec 4, 2026)
- **NFP:** -6,000 (vs +90,000 forecast — SURPRISE MISS)
- **Unemployment:** 4.0% (down from 4.1%)
- **Labor force participation:** 61.8%
- **September revision:** -57,000 (from +60K to +3K)
- **October revision:** -21,000 (from +165K to +144K)
- **Combined revisions:** -78,000
- **3-month moving average:** 47,000/month

## Run log
### December 10, 2026
- Target range: 4.00%–4.25% (HIKE +25bp at Dec 9, 2026; 12-0 unanimous)
- Effective rate: ~4.13% (expected; FRED not yet confirmed)
- Next meeting: January 26–27, 2027 (decision Jan 27)
- Market odds: ~75.8% hike / ~24.2% hold for Jan 27 (CME FedWatch, Dec 10)
- New FOMC row added: YES (Dec 9, 2026 — Hike +25bps, 12-0, 4.00%–4.25%)
- CPI Nov 2026 added to notes: 3.7% YoY; core 2.9%
- Changes made:
  - "Last updated" → December 10, 2026
  - Card 1 rate display: 3.75% → 4.00%
  - Card 1 target range: 3.75%–4.00% → 4.00%–4.25%
  - Card 1 effective rate: 3.88% → 4.13%
  - Cards 1, 2, 3: appended Dec 9 decision note + Jan 27 odds
  - Card 2 next meeting date: "Dec 8–9, 2026" → "Jan 26–27, 2027"
  - FOMC history: Dec 9 row prepended (Hike +25bps, 12-0, 4.00%–4.25%)
  - MEANS-FOR-YOU: updated all 4 boxes for 4.00%–4.25% rate environment
  - JS countdown: 2026-12-09T19:00:00Z → 2027-01-27T19:00:00Z
- Notes: Wednesday — Day after FOMC decision. Fed hiked +25bp to 4.00%–4.25%, unanimous 12-0 vote. Trump sent email urging no hike; committee voted unanimously. New SEP: median 2027 year-end 4.6% (from 4.1%). CPI Nov released same morning: 3.7% YoY (first since Sep), core 2.9% YoY, −0.1% MoM headline. Jan 27, 2027 odds: ~75.8% hike / ~24.2% hold (CME). Freddie Mac PMMS (Dec 3): 7.21%.

### December 11, 2026
- Target range: 4.00%–4.25% (unchanged)
- Effective rate: ~4.13% (unchanged)
- Next meeting: January 26–27, 2027 (unchanged)
- Market odds: ~73.5% hike / ~26.5% hold for Jan 27 (CME FedWatch via BBX, Dec 10–11; slight softening)
- New FOMC row added: NO
- Freddie Mac PMMS: 7.23% (Dec 10 release; first post-hike reading; up 2bps from 7.21%)
- Weekly jobless claims (week ending Dec 5, released Dec 10): 193K (up from 181K prior; 4-wk avg 191,750; continuing claims 1.661M)
- Changes made:
  - "Last updated" → December 11, 2026
  - Market odds in all 3 FOMC-RATE cards: ~75.8%/24.2% → ~73.5%/26.5% (CME FedWatch, Dec 11)
  - Market odds in FOMC history Dec 9 row: ~75.8% → ~73.5%
  - MEANS-FOR-YOU: NOT updated (rate unchanged since last update)
- Notes: Thursday. No FOMC action. Minor market odds drift post-CPI. Freddie Mac PMMS confirmed 7.23% first post-hike reading.

### December 12, 2026
- Target range: 4.00%–4.25% (unchanged)
- Effective rate: ~4.13% (unchanged)
- Next meeting: January 26–27, 2027 (unchanged)
- Market odds: ~73.5% hike / ~26.5% hold for Jan 27 (unchanged; Saturday — markets closed, no new data)
- New FOMC row added: NO
- Changes made:
  - "Last updated" → December 12, 2026
  - All other data unchanged (rate, odds, countdown, MEANS-FOR-YOU)
- Notes: Saturday. No economic releases or market sessions. KuCoin cited ~76% odds (1-day old, likely Dec 11 reading) but insufficient precision to update from confirmed 73.5% BBX figure. Only date stamp updated.

### December 13, 2026
- Target range: 4.00%–4.25% (unchanged)
- Effective rate: ~4.13% (unchanged)
- Next meeting: January 26–27, 2027 (unchanged)
- Market odds: ~73.5% hike / ~26.5% hold for Jan 27 (unchanged; Sunday — markets closed, no new data)
- New FOMC row added: NO
- Changes made:
  - "Last updated" → December 13, 2026
  - All other data unchanged (rate, odds, countdown, MEANS-FOR-YOU)
- Notes: Sunday. No economic releases or market sessions. Gate.com/Jin10 cited 71.2% (Dec 11 CME reading); Unusual Whales cited 74% (Polymarket, Dec 11); Reuters cited 69%; BBX confirmed 73.5% Dec 10–11. Range of 69–74% — no material divergence from stored 73.5%. Only date stamp updated. Week ahead: PPI (Tue Dec 15), Retail Sales (Wed Dec 16), Industrial Production (Wed Dec 16), Flash PMIs (Wed Dec 16).

## NEXT RUN ACTIONS (Dec 14+)
- **Dec 14-Jan 26:** Monitor for economic data releases; update market odds for Jan 27 as new data arrives
- **Dec 15 (approx):** PPI November 2026 — watch for market odds movement
- **Dec 15 (approx):** Retail Sales November 2026 (BLS) — if released, roll retail sparkline in index.html
- **Jan 27, 2027:** Next FOMC decision day — same workflow as Dec 9/10 cycle
- **Dec 23 (approx):** Core PCE November 2026 expected (BEA Personal Income & Outlays) — if released, roll core-pce sparkline in index.html
- **Dec 22-23 (approx):** M2 November H.6 expected — if released, roll m2 sparkline in index.html
- **Dec 18 (approx):** GDP Q3 2026 final estimate (BEA) — update in-place if materially different from 4.3%
- **Dec 15 (approx):** Retail Sales November 2026 (BLS) — if released, roll retail sparkline in index.html

## Upcoming catalysts
- ~~**Dec 11 (Thu):** Freddie Mac PMMS weekly (Dec 10 reading) — DONE: 7.23%~~
- **Dec 15 (approx):** Retail Sales November 2026
- **Dec 18 (approx):** GDP Q3 2026 final estimate
- **Dec 22-23 (approx):** M2 November H.6; Core PCE November (BEA)
- **Jan 10 (Fri, approx):** Jobs Report December 2026
- **Jan 15 (Thu, approx):** CPI December 2026
- **Jan 27, 2027 (Wed):** FOMC Decision — will need same cycle: add history row, update rates, roll sparkline, update countdown to Mar 18, 2027 T18:00:00Z (or confirm next meeting date)

## FOMC Minutes highlights (Oct 27–28 meeting, released Nov 18, 2026)
- "Almost all" officials judged further rate hikes likely appropriate
- A couple floated >25bp (more than 25bp) for December
- PCE rose to 3.6% YoY through September
- AI-related debt warning: "Most participants observed that AI-related debt had grown rapidly and that much of this growth had taken place through complex and opaque financing structures"
- Cook & Hammack formally dissented, preferring +25bp at the October meeting
- NY Fed's Williams: ruled out 50bp — "conditions don't call for dramatic action"
