# Fed Tracker Agent Memory
Last updated: December 26, 2026

## Push method
git add/commit/push works directly. Pre-authenticated via GitHub App. Never use urllib, MCP base64, or hardcoded tokens.

## Reliable data sources
- Fed Funds Rate & FOMC decisions: federalreserve.gov press release pages; CNBC, stockanalysis.com, maseconomics.com, stablecoininsider.org, stocktitan.net cover decisions same day
- FOMC dot plot / SEP: chase.com/investments, futunn.com, longbridge.com cover same day
- Effective rate: FRED (updates next day after FOMC action); mid-point of target range = good estimate (3.75-4.00% → 3.88%; 4.00-4.25% → 4.13%)
- Market probabilities: CME FedWatch Tool; kucoin.com (flash notes citing CME), frenzycap.com, srnnews.com, thestreet.com carry CME readings; unusualwhales.com tracks Kalshi and Polymarket same-day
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
- Bash grep/sed output can be "too large" (>2KB preview) due to long single lines — use python3 -c with re.finditer to find specific string positions.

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
- **Market odds Jan 27:** ~83% hike / ~17% hold (CME FedWatch, Dec 23; FXStreet/FinScans 82.7%)
- **FOMC History:** Dec 9 row in table (first row)
- **MEANS-FOR-YOU:** Updated for 4.00%–4.25% rate environment
- **Mortgage rate:** 7.23% (Freddie Mac PMMS Dec 10, 2026; first post-hike reading; up 2bps from 7.21%)
- **Prime rate:** 7.25% (Fed Funds upper bound + 3%)

## CME FedWatch odds evolution
- Dec 19: ~85% hike / ~15% hold (prosperity-direct.com Dec 18 update, kalkine.com early Friday; Kalshi/Polymarket ~82.5%; down 2pp from stored 87%)
- Dec 18: ~87% hike / ~13% hold (Seoul Economic Daily 87.3% CME; FXStreet ~85%; Tradingpedia >80%; Kalshi/Polymarket ~82.5%)
- Dec 17: ~82% hike / ~18% hold (CME FedWatch, Dec 17; MLQ/ChainCatcher at 82%, Reuters/Taipei Times at 81.5%, Daily Economics at 80.4%; up ~2pp from Dec 16; driven by very hot jobless claims beat: 181K vs ~195K expected)
- Dec 16: ~80% hike / ~20% hold (CME FedWatch, Dec 16 per Reuters/NewsBreak; up 4pp from Dec 12; likely driven by Retail Sales flat but ex-gas +0.5% + hot PPI core Dec 15)
- Dec 14: ~76% hike / ~24% hold (Kalshi Dec 12 via Unusual Whales; first market day after weekend; Polymarket also ~77%)
- Dec 11: ~73.5% hike / ~26.5% hold (BBX confirmed Dec 10–11; Jin10/Gate 71.2%; Reuters 69%; range 69–73.5%)
- Dec 10: ~75.8% hike / ~24.2% hold (CME FedWatch via KuCoin/Reuters, Dec 10; post-Dec 9 decision + CPI Nov data)
- Dec 9 (pre-decision): ~94.9% 25bp hike / ~5.1% 50bp / ~0% hold (Kiplinger live blog); Reuters: 93/93 economists forecast +25bp hike
- Dec 8: ~93.6% 25bp hike / ~6.4% 50bp / ~0% hold
- Dec 7: ~92.6% 25bp hike / ~7.4% 50bp / ~0% hold (unchanged from Fri Dec 5 close)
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
### December 26, 2026 (Saturday)
- Range 4.00%-4.25%; effective ~4.13%; next meeting Jan 26-27, 2027 (unchanged)
- Market odds: no fresh reading (weekend); left stored 83/17
- New FOMC row: NO; MEANS-FOR-YOU untouched. Changes: date -> Dec 26 only

### December 25, 2026 (Friday, Christmas)
- Range 4.00%-4.25%; effective ~4.13%; next meeting Jan 26-27, 2027 (unchanged)
- Market odds: reports cite ~85-86% hike (Dec 23 CME); markets closed today; left stored 83/17 (conflicting sources)
- New FOMC row: NO; MEANS-FOR-YOU untouched. Changes: date -> Dec 25 only

### December 24, 2026 (Thursday)
- Range 4.00%-4.25%; effective ~4.13%; next meeting Jan 26-27, 2027 (unchanged)
- Market odds: no fresh Dec 24 CME reading found (latest 83.8/16.2 Dec 21); left stored 83/17
- New FOMC row: NO; MEANS-FOR-YOU untouched. Changes: date -> Dec 24 only. Searches returned noisy/conflicting results.

### December 23, 2026 (Wednesday)
- Range 4.00%-4.25%; effective ~4.13%; next meeting Jan 26-27, 2027 (unchanged)
- Market odds: ~82.7% hike (FXStreet/FinScans/El-Balad, Dec 23) -> stored 83/17 (was 85/15); updated in 4 places
- New FOMC row: NO; MEANS-FOR-YOU untouched. Core PCE Nov released Dec 23 (not added)

### December 22, 2026 (Tuesday)
- Target range 4.00%-4.25%; effective ~4.13%; next meeting Jan 26-27, 2027 (unchanged)
- Market odds: CME FedWatch ~85% hike (Reuters/FXStreet Dec 22); matches stored 85/15, no change
- New FOMC row: NO; MEANS-FOR-YOU untouched
- Changes: date -> Dec 22 only. Next: Core PCE Nov due Dec 23

### December 21, 2026 (Monday)
- Target range 4.00%-4.25%; effective ~4.13%; next meeting Jan 26-27, 2027 (unchanged)
- Market odds: CME FedWatch ~83.8% hike / 16.2% hold (Longbridge/Phemex, Dec 21); stored 85/15 left (change <2pp threshold)
- New FOMC row: NO; MEANS-FOR-YOU untouched
- Changes: date -> Dec 21 only

### December 20, 2026 (Sunday)
- Target range 4.00%-4.25%; effective ~4.13%; next meeting Jan 26-27, 2027 (unchanged)
- Market odds: no new reading (markets closed); left at ~85/15
- New FOMC row: NO; MEANS-FOR-YOU untouched
- Changes: date -> Dec 20 only

### December 19, 2026 (Saturday)
- Target range 4.00%-4.25%; effective ~4.13%; next meeting Jan 26-27, 2027 (unchanged)
- Market odds: ~85% hike / ~15% hold (was 87/13)
- New FOMC row: NO; MEANS-FOR-YOU untouched
- Changes: date -> Dec 19; odds updated in 4 places

### December 18, 2026
- Target range 4.00%-4.25%; effective ~4.13%; next meeting Jan 26-27, 2027 (unchanged)
- Market odds: ~87% hike / ~13% hold (+5pp; single-source 87.3% CME, FXStreet 85%)
- New FOMC row: NO; MEANS-FOR-YOU untouched
- Changes: date -> Dec 18; odds updated in 4 places (3 hero + 1 history row)
- Not checked: PMMS Dec 17, GDP Q3 final

### December 10, 2026
- Target range: 4.00%–4.25% (HIKE +25bp at Dec 9, 2026; 12-0 unanimous)
- Effective rate: ~4.13% (expected; FRED not yet confirmed)
- Next meeting: January 26–27, 2027 (decision Jan 27)
- Market odds: ~75.8% hike / ~24.2% hold for Jan 27 (CME FedWatch, Dec 10)
- New FOMC row added: YES (Dec 9, 2026 — Hike +25bps, 12-0, 4.00%–4.25%)
- CPI Nov 2026 added to notes: 3.7% YoY; core 2.9%
- Changes: Date → Dec 10; rate cards updated; FOMC history row added; MEANS-FOR-YOU updated; countdown updated

### December 11, 2026
- Target range: 4.00%–4.25% (unchanged)
- Effective rate: ~4.13% (unchanged)
- Next meeting: January 26–27, 2027 (unchanged)
- Market odds: ~73.5% hike / ~26.5% hold (BBX confirmed Dec 10–11; slight softening)
- New FOMC row added: NO
- Changes: Date → Dec 11; market odds updated from 75.8% to 73.5% across all 4 occurrences

### December 12, 2026
- Target range: 4.00%–4.25% (unchanged)
- Effective rate: ~4.13% (unchanged)
- Market odds: ~73.5% (unchanged — Saturday, markets closed)
- Changes: Date → Dec 12 only

### December 13, 2026
- Target range: 4.00%–4.25% (unchanged)
- Market odds: ~73.5% (unchanged — Sunday, markets closed)
- Changes: Date → Dec 13 only

### December 14, 2026
- Target range: 4.00%–4.25% (unchanged)
- Effective rate: ~4.13% (unchanged)
- Next meeting: January 26–27, 2027 (unchanged)
- Market odds: ~76% hike / ~24% hold (Kalshi Dec 12 via Unusual Whales; Polymarket also ~77%)
- New FOMC row added: NO
- Economic releases Dec 14: Pending Home Sales (November); Fed's Musalem on CNBC; no major macro
- Changes:
  - "Last updated" → December 14, 2026
  - Market odds updated: 73.5%/26.5% → 76%/24% (Kalshi Dec 12) across all 4 occurrences (3 hero cards + 1 history row)
  - MEANS-FOR-YOU: NOT updated (rate unchanged)
- Notes: Monday. First market day after weekend. Kalshi Dec 12 showed 76% hike / 24% hold (Unusual Whales); Polymarket showed ~77%. Modest drift upward from stored 73.5% BBX Dec 11 figure. No major economic releases today; PPI tomorrow (Dec 15), Retail Sales/Industrial Production/Flash PMIs Wednesday (Dec 16).

### December 17, 2026
- Target range: 4.00%–4.25% (unchanged)
- Effective rate: ~4.13% (unchanged)
- Next meeting: January 26–27, 2027 (unchanged)
- Market odds: ~82% hike / ~18% hold (CME FedWatch, Dec 17; MLQ/ChainCatcher 82%, Reuters 81.5%, Daily Economics 80.4%; +2pp from stored 80%)
- New FOMC row added: NO
- Economic releases Dec 17: Initial jobless claims week ending Dec 12 — 181,000 (huge beat vs ~195K expected; down 14K from prior week revised to 195K); 4-week avg 187,000 (57-year low; note: cyberattacks on 17 state unemployment systems may have distorted figures); continuing claims +30K to 1.683M
- Freddie Mac PMMS Dec 17: Not yet indexed — last confirmed Dec 10 at 7.23%
- Changes:
  - "Last updated" → December 17, 2026
  - Market odds updated: 80%/20% → 82%/18% (CME FedWatch Dec 17) across all 4 occurrences
  - MEANS-FOR-YOU: NOT updated (rate unchanged)
- Notes: Thursday. Very strong jobless claims beat likely pushed hike odds higher. 4-week avg at 57-year low. Mortgage rate not yet updated (Dec 17 PMMS not indexed yet — check Dec 18 if available; last reading 7.23% Dec 10). No new FOMC statements of note today.

### December 16, 2026
- Target range: 4.00%–4.25% (unchanged)
- Effective rate: ~4.13% (unchanged)
- Next meeting: January 26–27, 2027 (unchanged)
- Market odds: ~80% hike / ~20% hold (CME FedWatch, Dec 16 per Reuters/NewsBreak; +4pp from stored 76%)
- New FOMC row added: NO
- Economic releases Dec 16: Retail Sales November 2026 — headline flat ($748.7B, 0.0% MoM), +6.2% YoY; ex-gas +0.5%; gas stations -$3.59B (fuel prices fell); 9 of 13 categories rose; Industrial Production Nov (data not yet in search results); US Flash PMI Dec (scheduled 14:45 UTC, not yet released)
- Changes:
  - "Last updated" → December 16, 2026
  - Market odds updated: 76%/24% → 80%/20% (CME FedWatch Dec 16) across all 4 occurrences (3 hero cards bold + 1 history row plain)
  - MEANS-FOR-YOU: NOT updated (rate unchanged)
- Notes: Wednesday. Retail Sales flat headline due to gas station decline; ex-gas +0.5% (solid underlying consumer). Hot PPI core Dec 15 (+0.4% vs +0.2% expected) + firm ex-gas retail likely pushed odds to 80%. US Flash PMI Dec and Industrial Production Nov not yet available at run time. CNBC/NRF private Retail Monitor showed +3.4% YoY — softest in 18 months — but Census Bureau's official measure is the authoritative figure.

### December 15, 2026
- Target range: 4.00%–4.25% (unchanged)
- Effective rate: ~4.13% (unchanged)
- Next meeting: January 26–27, 2027 (unchanged)
- Market odds: ~75% hike / ~25% hold (Kalshi Dec 15; down ~1pp from Dec 12 reading — below 2pp threshold, not updated)
- New FOMC row added: NO
- Economic releases Dec 15: PPI November 2026 (BLS) — headline -0.1% MoM, 5.7% YoY; core (ex food/energy/trade) +0.4% MoM (beat +0.2% expected), 4.9% YoY; October revised to 6.3% YoY from 6.5%
- Changes: "Last updated" → December 15, 2026 only
- Notes: PPI core hot (+0.4% vs +0.2% expected) but headline softer. Market odds ~75% (Kalshi) — only 1pp change from stored 76%, below 2pp update threshold. No odds update made.

## NEXT RUN ACTIONS (Dec 18+)
- **Dec 17 (Thu):** ~~Weekly jobless claims~~ DONE — 181K (57-year low; +2pp odds → 82%); ~~Market odds UPDATED to 82%/18%~~
- **Dec 17 (Thu):** Freddie Mac PMMS Dec 17 — NOT YET INDEXED; check Dec 18 (last: 7.23% Dec 10)
- **Dec 16 (Wed, pending):** Industrial Production Nov — not found in search results; check Dec 18
- **Dec 18 (Thu, approx):** GDP Q3 2026 final estimate (BEA) — update if materially different from 4.3%
- **Dec 18 (Thu, approx):** GDP Q3 2026 final estimate (BEA) — update if materially different from 4.3%
- **Dec 22-23 (approx):** Core PCE November 2026 (BEA Personal Income & Outlays); M2 November H.6
- **Jan 10 (Fri, approx):** Jobs Report December 2026
- **Jan 15 (Thu, approx):** CPI December 2026
- **Jan 27, 2027 (Wed):** FOMC Decision — will need same cycle: add history row, update rates, roll sparkline, update countdown to Mar 18, 2027 T18:00:00Z (or confirm next meeting date)

## Jobless claims data
- **Week ending Dec 12, 2026 (released Dec 17):** 181,000 initial claims (beat ~195K expected; down 14K from prior week revised to 195K)
  - 4-week moving average: 187,000 (57-year low since June 1969)
  - Continuing claims: +30K to 1.683M (week ending Dec 5)
  - Caveat: cyberattacks on 17 state unemployment systems may have distorted; Citigroup economist says claims may rebound
  - Prior week: 195K (revised up 2K from 193K)

## PPI data
- **November 2026 (released Dec 15, 2026):** Headline -0.1% MoM, +5.7% YoY (down from 6.3% Oct revised)
  - Core (ex food/energy/trade services) MoM: +0.4% (beat +0.2% expected)
  - Core YoY: 4.9%
  - Goods MoM: -1.4% (gasoline led decline)
  - Services MoM: +0.5%
  - October revised: 6.3% YoY (from 6.5%)
  - Next release: January 14, 2027 (December PPI)

## Upcoming catalysts
- **Dec 15 (Tue):** ~~PPI November 2026~~ DONE
- **Dec 16 (Wed):** Retail Sales November 2026; Industrial Production; Flash PMIs
- **Dec 17 (Thu):** Freddie Mac PMMS weekly; Jobless Claims
- **Dec 18 (Thu, approx):** GDP Q3 2026 final estimate
- **Dec 22-23 (approx):** M2 November H.6; Core PCE November (BEA)
- **Jan 10 (Fri, approx):** Jobs Report December 2026
- **Jan 15 (Thu, approx):** CPI December 2026
- **Jan 27, 2027 (Wed):** FOMC Decision — will need same cycle as Dec 9/10

## FOMC Minutes highlights (Oct 27–28 meeting, released Nov 18, 2026)
- "Almost all" officials judged further rate hikes likely appropriate
- A couple floated >25bp (more than 25bp) for December
- PCE rose to 3.6% YoY through September
- AI-related debt warning: "Most participants observed that AI-related debt had grown rapidly and that much of this growth had taken place through complex and opaque financing structures"
- Cook & Hammack formally dissented, preferring +25bp at the October meeting
- NY Fed's Williams: ruled out 50bp — "conditions don't call for dramatic action"
