# Fed Tracker Agent Memory
Last updated: December 9, 2026

## Push method
git add/commit/push works directly. Pre-authenticated via GitHub App. Never use urllib, MCP base64, or hardcoded tokens.

## Reliable data sources
- Fed Funds Rate & FOMC decisions: federalreserve.gov press release pages; CNBC, NPR, Fox Business cover decisions same day
- FOMC Minutes: cnbc.com, unitedstatesrealestateinvestor.com, optionspilot.app same day as release
- Effective rate: FRED (3.88% confirmed stable; updates next day after FOMC action)
- Market probabilities: CME FedWatch Tool; PANews (good for post-data reaction same day); Tradingpedia.com; fxstreet.com, 247wallst.com; BeInCrypto good for daily summaries; Memesita.com; CoinCentral; Gate.com; amana/chooseamana Twitter/Threads (direct CME Group citations); kucoin.com, tokenpost.com, binance square, econotimes.com all carry same-day CME snapshots
- Vote breakdown: Federal Reserve press releases, stocktitan.net, reuters.com
- Next meeting schedule: federalreserve.gov/monetarypolicy/fomccalendars.htm (via WebSearch)
- Core PCE: BEA Personal Income & Outlays; mlq.ai, piqmarkets.com, fxstreet.com cover release same day
- GDP estimates: BEA; foxbusiness.com, indexbox.io, mlq.ai cover BEA releases same day
- ISM Manufacturing PMI: prnewswire.com, morningstar.com, verifiedinvesting.com, ismworld.org via WebSearch
- ISM Services PMI: ismworld.org, prnewswire.com, sovereignmagazine.com, verifiedinvesting.com, mugglehead.com via WebSearch

## Known issues
- federalreserve.gov and FRED WebFetch returns 403 in CCR — always use WebSearch
- Use extended mode for FOMC-related searches to get same-day coverage
- The FOMC-RATE section notes are VERY long (all on a single line 278); use grep -c to count occurrences before editing
- EDIT STRATEGY: Use python3 to do string replacements on the entire file (read, replace, write). This avoids the Edit tool's limitations with very long lines.
- Note endings for Dec 7: ends with `2 days to decision. Next: <strong>Dec 9 (Wed): FOMC Decision</strong>.</div>` (3 occurrences = exactly the 3 card endings)

## Current state
- **Target range:** 3.75%–4.00% (HELD at Oct 27–28, 2026 meeting; 10-2 vote)
- **Effective rate:** 3.88%
- **Dissents:** Cook & Hammack (both preferred +25bp hike at October meeting)
- **Chair Warsh:** "assess cumulative tightening effects before additional action"
- **Next meeting:** December 8–9, 2026 (decision Wed Dec 9)
- **JS countdown target:** 2026-12-09T19:00:00Z (unchanged — 2pm ET = 19:00 UTC; decision TODAY)
- **FOMC History:** No new row added yet (decision at 2pm ET today Dec 9)
- **MEANS-FOR-YOU:** Not updated (rate unchanged at 3.75%–4.00% — awaiting 2pm ET decision)
- **NEXT RUN ACTION (Dec 10 morning):** FOMC decision will have been announced! +25bp expected → 4.00%–4.25%. If +25bp: (1) add Dec 9 row to FOMC history, (2) update hero rate + range to 4.00%–4.25%, (3) update effective rate (~4.13%), (4) update MEANS-FOR-YOU, (5) update JS countdown to Jan 27, 2027 T19:00:00Z, (6) roll fed-rate sparkline (drop "Oct", add "Dec" at 4.13%)
- **Next FOMC:** January 26–27, 2027 (decision Jan 27, 2027)

## CME FedWatch odds evolution
- Dec 9: ~94.9% 25bp hike / ~5.1% 50bp / ~0% hold (Kiplinger live blog pre-decision, Dec 9 morning); Reuters: 93/93 economists forecast +25bp hike
- Dec 8: ~93.6% 25bp hike / ~6.4% 50bp / ~0% hold (CME FedWatch, Dec 8; FOMC meeting Day 1 underway; decision tomorrow Dec 9)
- Dec 7: ~92.6% 25bp hike / ~7.4% 50bp / ~0% hold (unchanged from Fri Dec 5 close — no major data today, Monday pre-meeting). Kalshi: ~97% any-hike. FOMC meeting begins tomorrow.
- Dec 6: ~92.6% 25bp hike / ~7.4% 50bp / ~0% hold (unchanged from Dec 5 close — Sunday, markets closed). Kalshi: ~97% any-hike.
- Dec 5: ~92.6% 25bp hike / ~7.4% 50bp / ~0% hold (CME, Dec 4 close / Dec 5 weekend; any-hike ~100%). Jan 2027 odds: ~57% for another +25bp hike. Markets closed (Saturday).
- Dec 4: ~91.5% 25bp hike / ~8.5% 50bp / ~0% hold (CME, Dec 4 post-jobs; any-hike ~100%). Jobs miss (-6K vs +90K) slightly reduced 50bp risk; hold still near-zero. Pre-jobs odds were 87.5%/12.5%.
- Dec 3: ~91% 25bp hike / ~9% 50bp / ~0% hold (CME, Dec 3; any-hike ~100%). Hold odds collapsed to near-zero; ISM Services PMI Nov due 10am ET (result not confirmed at update time)
- Dec 2: ~75% 25bp hike / ~15% 50bp / ~10% hold (CME, Dec 2; any-hike ~90%); Kalshi ~94% any-hike
  - 50bp risk jumped from ~4% (Mon) after ISM Nov confirmed strength; any-hike eased from ~99%
  - ISM Prices Paid dropped 5pts to 70.2 (from 75.2 Oct) may be tempering hike urgency at margin
- Dec 1: ~96% 25bp hike / ~4% 50bp / ~1% hold (CME/Kalshi, Dec 1 morning); any-hike ~99%; eased from Mon's ~99.9%; ISM Mfg PMI Nov due 10am ET (not yet available at update time)
- Nov 30: ~99.9% 25bp hike / ~0.1% hold / 0% 50bp (CME FedWatch, Nov 30; markets open — final November trading day); Treasury yields mixed
- Nov 29: ~99% 25bp hike / ~1% hold / 0% 50bp (Reuters/CME, Nov 29; Sunday — markets closed); January 2027 hike odds: ~64% (Reuters/CME)
- Nov 28: ~99% 25bp hike / ~1% hold / 0% 50bp (CME FedWatch, stable from Friday close — Saturday; markets closed)
- Nov 27: ~99% 25bp hike / ~1% hold / 0% 50bp (CME FedWatch, Nov 27; Black Friday shortened session)
- Nov 26: ~97.8% 25bp hike / ~2.2% hold (Thanksgiving — markets closed, odds unchanged from Nov 25)
- Nov 25: ~97.8% 25bp hike / ~2.2% hold / 0% 50bp (PANews/CME, Nov 25 post-PCE); Oct Core PCE HOT 3.3% YoY
- Nov 24: ~95% 25bp hike / ~5% 50bp / ~0% hold
- Nov 23: ~91.4% 25bp hike / ~8.6% hold / 0% 50bp

## ISM Services PMI data
- **November 2026 (released Dec 3, 2026):** 55.8% (up from 54.5 Oct; beat 54.5 consensus; 29th consecutive expansion)
  - New Orders: 61.9 (+6.0pts — highest since Dec 2021)
  - Business Activity: 59.4 (+5.6pts)
  - Employment: 48.9 (-2.5pts — contraction)
  - Prices Paid: 68.5 (-4.5pts; first below 70 in 5 months)
- **October 2026:** 54.5%

## ISM Manufacturing PMI data
- **November 2026 (released Dec 1, 2026):** 55.4% (vs Oct 55.5%; above 55.0 consensus; 11th consecutive expansion)
  - New orders: 56.9 (+1.4pts)
  - Employment: 54.2 (+1.8pts)
  - Production: 54.8 (-4.2pts, still expanding for 13 months)
  - Prices Paid: 70.2 (-5.0pts from 75.2; still elevated; easing from prior-month peak)
- **October 2026:** 55.5%

## October PCE data (Nov 25, 2026 release)
- **Core PCE October:** 3.3% YoY (up from 3.1% September; +0.3% MoM)
  - Above 3.2% economist consensus; highest since November 2023 (3.4%)
- **Headline PCE October:** 3.8% YoY (+0.3% MoM)
- **GDP Q3 2026 2nd estimate:** 4.3% annualized (revised up from 3.4% advance)

## November 2026 Jobs Report (released Dec 4, 2026)
- **NFP:** -6,000 (vs +90,000 forecast — SURPRISE MISS)
- **Unemployment:** 4.0% (down from 4.1%; better than forecast)
- **Labor force participation:** 61.8% (essentially unchanged)
- **September revision:** -57,000 (from +60K to +3K)
- **October revision:** -21,000 (from +165K to +144K)
- **Combined revisions:** -78,000
- **3-month moving average:** 47,000/month (vs 111,000 through October)

## Run log
### December 9, 2026
- Target range: 3.75%–4.00% (AWAITING 2pm ET decision — expected +25bp → 4.00%–4.25%)
- Effective rate: 3.88% (pre-decision)
- Next meeting: January 26–27, 2027 (decision Jan 27)
- Market odds: ~94.9% 25bp hike / ~5.1% 50bp / ~0% hold (Kiplinger live blog, pre-decision morning); Reuters: 93/93 economists forecast +25bp
- New FOMC row added: NO (decision at 2pm ET — morning update only)
- Changes made:
  - "Last updated" → December 9, 2026
  - Appended Dec 9 FOMC DECISION DAY entry to all 3 hero card notes
- Notes: Wednesday — FOMC DECISION DAY. Decision at 2pm ET (19:00 UTC). Markets open. CME FedWatch pre-decision: ~94.9% 25bp / ~5.1% 50bp / ~0% hold (Kiplinger). Reuters poll (Dec 2): 93/93 economists forecast +25bp hike → 4.00%–4.25%. New dots + SEP released. Warsh press conference 2:30pm ET. MEANS-FOR-YOU not updated (pre-decision). FOMC countdown JS unchanged (Dec 9 19:00 UTC — still counting down to today's decision). CPI Nov 2026 due Thu Dec 10 — first post-decision data. NEXT RUN (Dec 10): add Dec 9 FOMC history row, update rates, roll sparkline, update countdown to Jan 27 T19:00:00Z.

### December 8, 2026
- Target range: 3.75%–4.00% (unchanged — FOMC meeting Day 1 of 2; decision tomorrow Dec 9)
- Effective rate: 3.88%
- Next meeting: December 8–9, 2026 (decision Dec 9, Wed)
- Market odds: ~93.6% 25bp hike / ~6.4% 50bp / ~0% hold (CME FedWatch, Dec 8)
- New FOMC row added: NO
- Changes made:
  - "Last updated" → December 8, 2026
  - Appended Dec 8 Tuesday entry to all 3 hero card notes
- Notes: Tuesday — FOMC meeting Day 1 of 2 (meeting underway). Decision tomorrow Wed Dec 9 at 2pm ET. Markets open. CME FedWatch updated: ~93.6% 25bp / ~6.4% 50bp / ~0% hold (up slightly from 92.6% yesterday). Fed blackout in effect. 1 day to decision. MEANS-FOR-YOU not updated (rate unchanged). FOMC countdown JS unchanged (Dec 9 19:00 UTC). CPI Nov 2026 due Thu Dec 10 — first post-decision data point.

## CME FedWatch odds (Dec 8 update)
- Dec 8: ~93.6% 25bp hike / ~6.4% 50bp / ~0% hold (CME FedWatch, Dec 8; sources: btcc.com, coingabbar.com, wisevoter.com)

### December 7, 2026
- Target range: 3.75%–4.00% (unchanged — HOLD at Oct meeting)
- Effective rate: 3.88%
- Next meeting: December 8–9, 2026 (decision Dec 9, Wed)
- Market odds: ~92.6% 25bp hike / ~7.4% 50bp / ~0% hold (CME, unchanged from Fri Dec 5 close — no major data today); Kalshi ~97%
- New FOMC row added: NO
- Changes made:
  - "Last updated" → December 7, 2026
  - Appended Dec 7 Monday entry to all 3 hero card notes
- Notes: Monday — markets open. FOMC meeting begins TOMORROW (Tue Dec 8), decision Wed Dec 9 at 2pm ET. No major economic data released today. CME odds unchanged at ~92.6% 25bp / ~7.4% 50bp / ~0% hold (from Fri Dec 5 close). Fed blackout period in effect. 2 days to FOMC decision. MEANS-FOR-YOU not updated (rate unchanged). FOMC countdown JS unchanged (Dec 9 19:00 UTC). CPI Nov 2026 due Thu Dec 10 — first post-decision data point.

### December 6, 2026
- Target range: 3.75%–4.00% (unchanged — HOLD at Oct meeting)
- Effective rate: 3.88%
- Next meeting: December 8–9, 2026 (decision Dec 9, Wed)
- Market odds: ~92.6% 25bp hike / ~7.4% 50bp / ~0% hold (CME, unchanged from Dec 5 close — Sunday, markets closed); Kalshi ~97%
- New FOMC row added: NO
- Changes made:
  - "Last updated" → December 6, 2026
  - Appended Dec 6 Sunday entry to all 3 hero card notes
- Notes: Sunday — markets closed. No new economic data today. CME odds stable at ~92.6% 25bp / ~7.4% 50bp / ~0% hold (unchanged from Friday Dec 5 close). Kalshi: ~97% any-hike. 3 days to FOMC decision. MEANS-FOR-YOU not updated (rate unchanged). FOMC countdown JS unchanged (Dec 9 19:00 UTC). CPI Nov 2026 due Thu Dec 10 — first post-hike data point.

### December 5, 2026
- Target range: 3.75%–4.00% (unchanged — HOLD at Oct meeting)
- Effective rate: 3.88%
- Next meeting: December 8–9, 2026 (decision Dec 9, Wed)
- Market odds: ~92.6% 25bp hike / ~7.4% 50bp / ~0% hold (CME, Dec 4 close / Dec 5 weekend)
- New FOMC row added: NO
- Changes made:
  - "Last updated" → December 5, 2026
  - Appended Dec 5 Saturday entry to all 3 hero card notes
- Notes: Saturday — markets closed. No new data today. ISM Services PMI Nov confirmed from Dec 3: 55.8 (up from 54.5; new orders 61.9 highest since Dec 2021; prices paid 68.5 first below 70 in 5 months). CME odds updated from 91.5% to 92.6% 25bp hike (7.4% 50bp, 0% hold). Jan 2027 odds ~57% for another hike. 4 days to FOMC decision. MEANS-FOR-YOU not updated (rate unchanged). FOMC countdown JS unchanged (Dec 9 19:00 UTC).

### December 4, 2026
- Target range: 3.75%–4.00% (unchanged — HOLD at Oct meeting)
- Effective rate: 3.88%
- Next meeting: December 8–9, 2026 (decision Dec 9, Wed)
- Market odds: ~91.5% 25bp hike / ~8.5% 50bp / ~0% hold (CME, Dec 4 post-jobs; any-hike ~100%)
- New FOMC row added: NO
- Changes made:
  - "Last updated" → December 4, 2026
  - Appended Dec 4 Friday Jobs Report entry to all 3 hero card notes
- Notes: Friday — JOBS REPORT DAY. November 2026 NFP: -6K (vs +90K forecast); unemployment 4.0% (better than 4.1%). Prior months revised down combined -78K (Sep: -57K to +3K; Oct: -21K to +144K). 3-month avg: 47K/month. Post-report CME odds: 91.5% 25bp / 8.5% 50bp / 0% hold. 5 days to FOMC decision. MEANS-FOR-YOU not updated (rate unchanged). ISM Services PMI Nov result (released Dec 3) confirmed at 55.8 but noted "not confirmed at update time" in Dec 3 run.

### December 3, 2026
- Target range: 3.75%–4.00% (unchanged — HOLD at Oct meeting)
- Effective rate: 3.88%
- Next meeting: December 8–9, 2026 (decision Dec 9, Wed)
- Market odds: ~91% 25bp hike / ~9% 50bp / ~0% hold (CME, Dec 3; any-hike ~100%)
- New FOMC row added: NO
- Changes made:
  - "Last updated" → December 3, 2026
  - Appended Dec 3 Thursday entry to all 3 hero card notes
- Notes: Thursday — markets open. Fed blackout period in effect. ISM Services PMI for November was due today at 10am ET — actual result not confirmed at update time (not indexed in search). Jobs Report Nov is due TOMORROW Friday Dec 4 (consensus ~90K NFP, unemployment 4.1%). CME odds shifted notably from Dec 2: hold collapsed from ~10% to near-0%; any-hike now ~100%; 25bp vs 50bp debate. 6 days to FOMC decision.

## Upcoming catalysts
- **Dec 9 (Wed):** FOMC Decision — if hike +25bp: rate → 4.00%–4.25%; roll fed-rate sparkline (drop "Oct", add "Dec" at 4.13%); add Dec row to FOMC history table; update MEANS-FOR-YOU; update JS countdown to Jan 27, 2027 meeting
- **Dec 10 (Thu):** CPI, November 2026 (BLS) — if YoY available: ROLL FORWARD cpi sparkline (drop "Oct", add "Nov")

## FOMC Minutes highlights (Oct 27–28 meeting, released Nov 18, 2026)
- "Almost all" officials judged further rate hikes likely appropriate
- A couple floated >25bp (more than 25bp) for December
- PCE rose to 3.6% YoY through September (boosted by rapid energy price increase)
- AI-related debt warning: "Most participants observed that AI-related debt had grown rapidly and that much of this growth had taken place through complex and opaque financing structures"
- Cook & Hammack formally dissented, preferring +25bp at the October meeting
- NY Fed's Williams: ruled out 50bp — "conditions don't call for dramatic action"
