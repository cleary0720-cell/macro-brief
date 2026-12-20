# Dashboard Agent Memory
Last updated: December 20, 2026

## Push method
git add/commit/push works directly. Pre-authenticated via GitHub App. Never use urllib, MCP base64, or hardcoded tokens.

## Reliable data sources
- Fed Funds Rate: federalreserve.gov / CME FedWatch via WebSearch
- CPI: bls.gov — WebSearch "BLS CPI November 2026 site:bls.gov"
- Core CPI / Shelter / Energy: bls.gov CPI detailed tables
- Core PCE: bea.gov Personal Income and Outlays release — WebSearch "BEA Core PCE November 2026"
- ISM PMI: ismworld.org — WebSearch "ISM Manufacturing PMI December 2026 site:ismworld.org"
- Jobless Claims: dol.gov / bls.gov — WebSearch "initial jobless claims DOL December 2026"
- Unemployment: bls.gov Employment Situation
- GDP: bea.gov — WebSearch "BEA GDP Q3 2026 final"
- 10-yr Treasury / Yield Curve: treasury.gov daily yield curve rates — WebSearch "treasury.gov daily yield curve December 2026"
- Retail Sales: census.gov — WebSearch "census retail sales November 2026 site:census.gov"
- M2: federalreserve.gov H.6 release
- FOMC odds: CME FedWatch via WebSearch "CME FedWatch January 2027 FOMC odds"

## Known issues
- October 2025 appropriations lapse caused a CPI data gap: October 2026 CPI had no YoY figure (BLS couldn't collect Oct 2025 data). This is now FULLY RESOLVED as of November 2026 CPI (released December 10, 2026).
- treasury.gov yield curve data: use WebSearch to get current rates; direct fetch may be blocked.
- Most financial data sites 403 on direct WebFetch — use WebSearch instead.
- *.workers.dev Cloudflare Workers are blocked in CCR as of Sep 23, 2026.

## Run log
### December 13, 2026 (Vol. I, No. 34)
- Fed Rate: 4.00–4.25% (effective 4.13%) — HIKED Dec 9 +25bps (12-0 vote; dot plot median 2027: 4.6%)
- CPI: 3.7% headline / Core 2.9% / Shelter 3.7% / Energy +13.9% — November 2026 (BLS, Dec 10; YoY restored)
- Core PCE: 3.3% (October 2026, BEA Nov 25) — November due Dec 23
- ISM PMI: 55.4 (November, Dec 1 release) — 11th expansion month; Dec due Jan 5, 2027
- Jobless Claims: 193K weekly (wk ending Dec 5) / 192K 4-wk avg (DOL, Dec 10)
- Unemployment: 4.0% (November 2026, BLS Dec 4)
- GDP: +4.3% Q3 2026 second estimate (BEA, Nov 25); final estimate Dec 18
- 10-yr Treasury: 4.88% (Dec 11) — fell from 5.01% after hike+CPI combo
- Retail Sales: +6.8% YoY (October, Census Nov 17); November due Dec 16
- M2: 5.9% (October, Fed H.6, Nov 24); November due ~Dec 22-23
- FOMC odds: CUT 0% / HOLD 24% / HIKE 76% — next meeting: January 26-27, 2027
- Sentiment: 48 / CAUTION
- Notes: Dec 9 FOMC hike unanimous 12-0; core CPI first sub-3% since spring; bond market 10Y fell post-hike as relief at core CPI improvement; 2s10s narrowed to +14bps; 3m10y +51bps; Freddie Mac PMMS 7.23% (Dec 10)

## Sparkline arrays after Dec 13 update
- fed-rate: months ["Nov","Dec","Jan '26","Feb","Mar","Apr","May","Jun","Jul","Aug","Sep","Dec"], values [3.63,3.63,3.63,3.63,3.63,3.63,3.63,3.63,3.63,3.63,3.88,4.13]
- cpi: months ["Nov","Dec","Jan '26","Feb","Mar","Apr","May","Jun","Jul","Aug","Sep","Nov"], values [2.8,2.9,3.1,3.3,3.6,3.8,4.2,3.5,3.4,3.4,3.7,3.7]
- unemployment: months ["Dec","Jan '26","Feb","Mar","Apr","May","Jun","Jul","Aug","Sep","Oct","Nov"], values [4.2,4.1,4.2,4.2,4.3,4.3,4.2,4.1,4.1,4.2,4.1,4.0] (no change)
- gdp: months ["Q4 '24","Q1 '25","Q2 '25","Q3 '25","Q4 '25","Q1 '26","Q2 '26","Q3 '26"], values [2.3,-0.3,2.8,1.9,0.5,2.1,2.2,4.3] (no change until Dec 18 final)
- treasury: months ["Jan '26","Feb","Mar","Apr","May","Jun","Jul","Aug","Sep","Oct","Nov","Dec"], values [4.38,4.40,4.42,4.46,4.45,4.37,4.74,4.73,5.11,4.94,4.85,4.88]
- retail: months ["Dec","Jan '26","Feb","Mar","Apr","May","Jun","Jul","Aug","Sep","Oct","Nov"], values [4.5,4.3,4.2,4.2,4.2,4.9,6.9,6.7,5.0,6.0,6.3,6.8] (no change — Nov data Dec 16)
- m2: months ["Nov","Dec","Jan '26","Feb","Mar","Apr","May","Jun","Jul","Aug","Sep","Oct"], values [4.3,4.4,4.5,4.6,4.6,4.7,5.6,5.5,5.4,5.7,5.7,5.9] (no change — Nov data Dec 22-23)
- core-pce: months ["Nov","Dec","Jan '26","Feb","Mar","Apr","May","Jun","Jul","Aug","Sep","Oct"], values [2.9,3.0,3.1,3.1,3.2,3.3,3.4,3.3,3.0,3.0,3.1,3.3] (no change — Nov data Dec 23)
- ism-pmi: months ["Dec","Jan '26","Feb","Mar","Apr","May","Jun","Jul","Aug","Sep","Oct","Nov"], values [47.9,52.6,52.4,52.7,52.7,54.0,53.3,55.6,54.6,54.5,55.5,55.4] (no change — Dec due Jan 5)
- jobless-claims: months ["Jan '26","Feb","Mar","Apr","May","Jun","Jul","Aug","Sep","Oct","Nov","Dec"], values [213,216,211,202,215,222,203,207,200,195,194,192]

## December 20, 2026 run (PARTIAL update)
- Updated only: Retail Sales (Nov +6.2% YoY, flat MoM, Census Dec 16; sparkline rolled), Jobless claims (wk Dec 12: 181K, 4-wk avg 187K; sparkline Dec value 192->187), tickers, What to Watch (past dates removed).
- NOT refreshed (no verifiable source this run): full 10-maturity yield curve (treasury.gov not fetched; secondary report had 10Y 4.98%, 2Y 4.81% on Dec 18), CME FedWatch odds (only Polymarket/Kalshi ~74% Jan hike), analysis/sentiment/snapshots.
- GDP Q3 third estimate is Dec 23 (not Dec 18). Core PCE Nov and M2 Nov also pending (Dec 23ish).
- advisorperspectives.com not resolvable from CCR.
