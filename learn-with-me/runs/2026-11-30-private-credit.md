# Learn With Me: Private Credit, 2026-11-30 (Run 6, second Private Credit cycle)

Status: DRAFT. Internal research filing, not for publication. Nothing here has been posted or shared, and nothing has gone to Quill.

```
TOPIC:            Private Credit
RUN DATE:         2026-11-30
SOCIAL CAPITAL PIECE: "Deep Dive: Is the AI Buildout Creating a Private Credit Bubble?", https://research.socialcapital.com/p/private-credit, 2026-10-09
                  (datePublished 2026-10-09T16:11Z; sitemap lastmod 2026-10-09, so the excerpt has not been updated)
                  Supporting SC piece: "Deep Dive: The Next Trillion-Dollar Futures Market", https://research.socialcapital.com/p/financialization-of-compute, 2026-08-14
                  New SC posts since 2026-11-02 (research.socialcapital.com/sitemap.xml, checked 2026-11-30): none on private credit.
                  Adjacent only: /p/data-centers-election-day (2026-11-09), /p/anthropic (lastmod 2026-11-22),
                  /p/spacex-gets-green-light-for-up-to-1-million-ai-data-center-satellites (lastmod 2026-11-29). Not read for this topic.
KEYWORDS USED:    §3 Private Credit list (all 13 terms) + 2026-11-02 adds ("data-center lease off-ramps / force majeure",
                  "non-traded BDC redemptions", "PIK interest / maturity wall") + AI Stack carry-over "vendor guarantees / credit support"
                  (proposed 2026-11-23). Proposed adds this run: Appendix E.
SOURCES SWEPT:    see Appendix D
WHY THIS TOPIC:   rotation AI Stack (2026-11-23) -> Private Credit (this run). Baseline for "what moved" = Private Credit run of 2026-11-02.
```

Scope note: the SC deck is paywalled. Only the public excerpt was read (re-fetched 2026-11-30). Anything attributed to the deck that is not in the excerpt is **UNVERIFIED (attribution)**. Free sources only; no paid data. Bloomberg, FT and NYT originals are paywalled, so they are cited through syndication, search excerpts or third parties, and labeled that way. "Computed" means this run's arithmetic on cited figures, not a figure the source printed.

---

## 1. Summary (5 bullets)

1. **Project Jupiter is now priced in the mid-80s, and the banks are selling.** SC said Jupiter "later traded at 89 to 91 cents" (SC, https://research.socialcapital.com/p/private-credit, 2026-10-09). HSBC sold "a roughly $300 million piece" "at prices in the mid-80s" (Bloomberg, https://www.bloomberg.com/news/articles/2026-11-16/hsbc-sold-300-million-troubled-data-center-loan-at-discount, 2026-11-16; lede only, paywalled). Reuters Breakingviews puts that sale at "around 85% of face value" and adds that ING auctioned $25M of Jupiter inside a $500M portfolio and SocGen sought to sell $300M of other Oracle-project debt (Breakingviews, https://www.breakingviews.com/40925ca4af2b/columns/considered-view/banks-are-canary-data-centre-debt-mine-2026-11-25/, 2026-11-25). An independent analyst reads the Bloomberg evaluated prices (BVAL) at **85.5** (loans A and B) and **88.4** (C and D) on Nov 24 (Crossvol Research, https://newsletter.crossvolresearch.com/p/oracle-data-center-loan-project-jupiter-ai-credit, 2026-11-24; secondary, terminal data not read by us).
2. **Two official reports now size the off-balance-sheet layer, and their numbers differ.** The Fed counts advanced-computing debt issuance at "more than $680 billion by October 2026," about 5x 2023's $130B. It puts outstanding public debt above $1.1T and off-balance-sheet obligations at more than $3T: not-yet-commenced leases above $1T plus take-or-pay and residual-value guarantees above $2T, across seven firms (Fed FSR, https://www.federalreserve.gov/publications/files/financial-stability-report-20261113.pdf, 2026-11-13; information as of 2026-10-28). The ECB's figure for big-tech off-balance-sheet commitments is "more than USD 4 trillion" as of Q2 2026 (ECB FSR box, https://www.ecb.europa.eu/press/financial-stability-publications/fsr/focus/2026/html/ecb.fsrbox202611_03~4fd1449eaa.en.html, Nov 2026). LSEG puts 2026 AI-related debt issuance above $500B (LSEG, https://www.lseg.com/en/insights/data-analytics/data-center-financing-will-the-growth-continue, 2026-11-24). The Economist's figure was ~$850bn (tracker row of 2026-10-26).
3. **Lenders price the contract, not "AI."** CoreWeave's unsecured 9.75% 2031 notes (144A line) last traded at **76.01**, a **17.24%** YTM (FINRA TRACE via Kilambi, https://news.kilambi.com/leverage/bond/u2069eac4/, trade 2026-11-27). The same day it started syndicating a $4.3B six-year loan backed by GPUs under a Meta contract: SOFR+325 bp at 98.50–99, "expected to get investment-grade ratings" (Bloomberg, https://www.bloomberg.com/news/articles/2026-11-30/coreweave-kicks-off-sale-of-4-3-billion-chip-loan-tied-to-meta, 2026-11-30; takeaways only). Apollo and Goldman priced ~$44B of notes for SpaceX GPUs, "oversubscribed and upsized" and "the largest GPU financing executed to date" (Apollo PR, https://ir.apollo.com/news-events/press-releases/detail/662/apollo-and-goldman-sachs-announce-pricing-of-44-billion, 2026-11-20).
4. **The BDC redemption queue eased, but the bigger problem is that inflows collapsed.** Non-listed BDCs raised $1.5B in Q3 (−87% y/y) and returned $5.6B, for **$4.1B net outflows**, the "third consecutive quarter" of outflows. Requests fell to 11.5% of NAV from 12.5%, and the unmet backlog fell to $8.2B (Stanger, https://www.rastanger.com/news/non-listed-bdc-net-outflows-surpass-4-billion-in-q3-as-fundraising-continues-to-decline, 2026-11-06). The Fed says requests "trended lower… though they remained elevated" and that "Net flows stayed negative… as inflows have slowed notably" (Fed FSR, 2026-11-13).
5. **BIS's newer direct-loan data still shows no AI/tech premium.** BIS's September Quarterly Review finds tech-firm direct loans "do not differ markedly" from non-tech loans on spreads ("about 6 percentage points"). It also finds spread dispersion narrowed, with the IQR going from 3.25 to 1.75 pp, while "borrower fundamentals weakened" (BIS QR, https://www.bis.org/publications/qr-202609/financing-digital-economy-role-private-credit, 2026-09-14). SC's "how little extra lenders appear to charge" holds for direct loans. The stress shows up in project, structured and unsecured paper (bullets 1 and 3).

## 2. What moved since last Private Credit run (2026-11-02)

- **Hyperion slipped again.** The Beignet 6.581% 2049 notes last traded at **90.94** on Nov 30 (YTM 7.41%, +222 bp), down from 92.94 on Oct 30. The median N-PORT fund mark was 102.06 at Jun 30 (FINRA TRACE + N-PORT via Kilambi, https://news.kilambi.com/leverage/bond/076912aa2/, accessed 2026-11-30). S&P moved Meta to negative outlook. The reason is leasing: lease obligations rose to **$355.7B** from ~$279B, and adjusted leverage is forecast at 1.3x by 2028 against a 1.0x downgrade threshold (S&P, https://www.spglobal.com/ratings/en/regulatory/article/-/view/sourceId/101715788, 2026-10-30). Beignet and Sopaipilla followed to negative on Nov 2 (S&P research titles via alacrastore, https://www.alacrastore.com/s-and-p-credit-research/Research-Update-Sopaipilla-Investor-LLC-Outlook-Revised-To-Negative-From-Stable-Following-Similar-Action-On-Meta-Platforms-Inc-3653385, 2026-11-02; title only).
- **Excalibur edged up.** QTS Fayetteville 5.7% 2036 last printed at **88.25** and 88.36 on Nov 20 (FINRA TRACE via Kilambi, https://news.kilambi.com/leverage/issuer/qts/, data as of 2026-11-21), against "below 87" (FT, 2026-10-15). That this bond is "Project Excalibur" ($4.6B, 5.70% due 2036, Microsoft tenant) comes from Atlas Peak Research (https://www.atlaspeakresearch.com/datacenters/campus/qts-atlanta-south-campus-fayetteville-project-excalibur, as of 2026-11-24; secondary).
- **Data-center securitization stalled.** Data-center ABS and CMBS total $21.9B YTD, 18.6% behind 2025. There was "no pricing… for a fourth consecutive week" to Nov 20, and the last deal (ECORE 2026-1, Oct 20) printed its single-A class at T+325, "the widest five-year single-A print of 2026" (CREFC, https://www.crefc.org/cre/cre/content/News/Items/Research_and_Data/2026/CREFC_CMBS_ACMBS_and_Data_Center_New_Issue_Weekly_11_23_26.aspx, 2026-11-23).
- **Jupiter's permit timeline slipped.** The Dec 7 air-permit hearing, cited last run (NYT via FinancialMarkets, 2026-10-19), "was vacated on Nov. 6" and has not been rescheduled (Las Cruces Sun-News, https://www.lcsun-news.com/story/news/local/county/2026/11/06/project-jupiter-dec-7-air-quality-permit-public-hearing-vacated/92647602007/, 2026-11-06; search excerpt only, fetch blocked).
- **CoreWeave Q3 (open question 1 from last run) is answered.** Net interest was $846M, slightly below the $860–940M interest-expense guide. GAAP operating income was $207M; Q4 interest is guided at $1.05–1.15B (CoreWeave PR, https://investors.coreweave.com/news/news-details/2026/CoreWeave-Reports-Strong-Third-Quarter-2026-Results/default.aspx, 2026-11-10; already in tracker from the 2026-11-23 run). The guide was framed as gross interest expense and the result as net interest, so the two are not strictly like-for-like. Operating income still does not cover interest.
- **IPO window.** Anthropic priced at $83.00 on Nov 18 (Anthropic, https://www.anthropic.com/news/anthropic-prices-initial-public-offering, 2026-11-18) and closed below that price on Nov 24. Kalshi odds of an OpenAI IPO announcement by June 2027 fell to ~28% from above 50% earlier in November (CNBC, https://www.cnbc.com/2026/11/25/openai-ipo-odds-2027-prediction-markets.html, 2026-11-25).
- **Default measures diverge.** Proskauer reports 2.41% for Q3, down from 2.51% (Proskauer, https://www.proskauer.com/report/proskauers-private-credit-default-index-reveals-rate-of-241-for-q3-2026, 2026-10-27). Fitch's page title reads "US private credit default rate eases modestly to 6.2% in October 2026" (Fitch, https://www.fitchratings.com/research/corporate-finance/fitch-ratings-us-private-credit-default-rate-eases-modestly-to-6-2-in-october-2026-16-11-2026, 2026-11-16; title/URL only, page access restricted). The Fed says the private-credit default rate reached "the upper end of its short historical distribution" and calls PIK usage "elevated" (Fed FSR, 2026-11-13).

## 3. Gaps by flag type

### Flag 1: Stale snapshot / market moved
- **P14 (H) Jupiter: 89–91 → mid-80s, with banks exiting.** See summary bullet 1. Crossvol's BVAL history suggests SC's 89–91 range matched FT's report of bank indications on **Sept 18**, and that all four loans were at 85.00–85.31 by Sept 24, with a low of 83.75 on Sept 30. If so, the figure was already stale when SC published on Oct 9 (Crossvol, 2026-11-24; single secondary, **UNVERIFIED** against the terminal). Crossvol also reads the loans at SOFR+250, with about 516 bp of the ~855 bp discount margin above Oracle's 5-year CDS (339 bp), which it attributes to completion risk.
- **P15 (M) "Largest private credit deal on record" overtaken.** SC/UBS: the $35B Anthropic chip vehicle (SC, 2026-10-09). Apollo calls the ~$44B SpaceX GPU notes "the largest GPU financing executed to date" (Apollo PR, 2026-11-20). Whether that counts as "private credit" or as a 144A/notes deal is not stated: **UNVERIFIED (classification)**.
- **P16 (M) Hyperion and Meta.** SC's maturity mismatch (2049 bonds vs four-year leases) is now joined by a rating-path risk. Meta is on negative outlook because of these leases (S&P, 2026-10-30), and Hyperion trades at 90.94 (Kilambi, 2026-11-30).
- **P17 (M) CoreWeave ">16%" seed now verified.** 17.24% YTM at 76.01 on the 9.75% 2031 144A line (Kilambi, trade 2026-11-27). The seed figure is overtaken.

### Flag 2: Sourcing discrepancy
- **P18 (M) Size of AI debt.** Four figures cover overlapping scopes: >$680B issuance by Oct (Fed), >$500B 2026 issuance (LSEG), ~$850bn borrowed YTD (Economist, 2026-10-19), and LSEG's own $279B of hyperscaler bonds YTD. On-balance-sheet debt of the seven largest AI firms is "expected to exceed $800 billion before year's end" (Gov. Barr, https://www.federalreserve.gov/newsevents/speech/barr20261116a.htm, 2026-11-16). All are recorded and none is picked. The definitions differ: "advanced computing" vs "AI-related" vs hyperscaler-only.
- **P19 (M) Off-balance-sheet total.** The Fed says >$3T across 7 firms, undiscounted (2026-11-13). The ECB says >$4T and includes Anthropic and contingent commitments (Nov 2026). UBS's earlier ~$3.5T was an "adjusted obligations" figure net of cash (2026-09-29). The ECB extracted its figures with an AI agent and then "cross-checked manually." The Fed notes undiscounted commitments "are not directly comparable" with debt.
- **P20 (L) Jupiter price: trades vs evaluated marks.** NYT reported trades at "about 80" (via FinancialMarkets, 2026-10-19). Crossvol's BVAL low was 83.75 (2026-11-24). Bloomberg reports the HSBC sale at mid-80s (2026-11-16). Trade prints and evaluated prices are different measures, and BVAL scores Loans C and D at 1 of 10 for input quality (Crossvol).
- **P21 (L) Default rates.** Proskauer 2.41% (quarterly, its loan index), Fitch 6.2% (TTM, its own population; title only), and the Fed's "upper end" (no figure in text). These measure different things and are not comparable.
- **P22 (L) Stanger Q2 request rate.** Last run recorded 12.7% (same-store, AltsWire 2026-10-02). Stanger's Nov 6 release says 12.5% for Q2. Both are recorded; the difference is probably the fund set.

### Flag 3: Missing mechanism
- **P23 (H) The transmission runs through contract seniority.** This answers the SC teaser "Two AI financings depended on tenant payments… Why?" Lenders price the offtake contract and its counterparty, not the borrower's AI exposure:
  - the same issuer, CoreWeave, pays ~17% unsecured but SOFR+325 on a Meta-backed loan expected to be rated IG (Kilambi 2026-11-27; Bloomberg 2026-11-30)
  - Compute Labs counts >$10B of GPU loans closed Aug 10–Oct 1 at ~6–10% all-in, and says lenders give GPUs "almost no value once those contracts end" (Compute Labs, https://www.computelabs.ai/research/where-the-gpu-credit-crunch-actually-is, 2026-11-23; secondary compilation)
  - the Fed adds that GPU makers "often provide a guaranteed residual value of the GPU collateral" and that the riskier SPE tranches sit with HY funds, life insurers and BDCs (Fed FSR, 2026-11-13)

  This extends P8 (2026-11-02).
- **P24 (M) Wealth-channel mechanism: inflows, not only withdrawals.** SC frames the risk as withdrawals exceeding new money. The Q3 data show requests easing while fundraising fell 87%, so net outflows widened to $4.1B and aggregate NAV fell 2.4% q/q to $119.3B (Stanger, 2026-11-06). Proration persists: BCRED accepted 49.9% of Q3 tenders and ASIF 38.2% of $1.35B requested, while Golub and BlackRock PCF paid 100% (CrowdfundedWealth compilation of SC TO-I/A filings, https://www.crowdfundedwealth.com/articles/q4-2026-redemption-tender-deadlines-non-traded-reit-bdc-interval, Nov 2026; Kitalpha, https://dwkitalpha.com/gate-watch/ares-strategic-income-fund, filing 2026-11-17; secondary of EDGAR, filings not opened).

### Flag 4: Missing counter-evidence
- **P25 (M) The stress is in the plumbing, not the system.** The ECB puts data centres at about 1.2% of euro-area banks' corporate exposures, with 12 institutions having "material" AI-linked private-credit exposure (via Breakingviews, 2026-11-25). The Fed notes the largest technology firms "may absorb losses," mitigating effects on the rest of the system, while their true exposure is "substantially larger" than on-balance-sheet liabilities (Fed FSR, 2026-11-13). Fewer Fed survey respondents "cited risks related to private credit" than in spring, while AI financing rose to top risk (Fed FSR, 2026-11-13). Stanger: "valuations have held," and its NL BDC index returned +2.2% in Q3 (Stanger, 2026-11-06).
- **P26 (L) BIS direct-loan pricing** (summary bullet 5) supports SC's "little extra" claim for direct loans. It complicates last run's P2 "stale" call: that call holds for project, structured and unsecured paper, not for direct loans.

### Flag 5: Single-constraint framing
- **P27 (M) The constraint stack added a political layer.** On top of last run's P13 stack (duration and rates, power and permits, off-ramps, lender caps, PIK wall), Breakingviews and LSEG now cite post-midterm data-centre moratorium risk. Texas and Wisconsin "elected governors who support data centre moratoriums" (Breakingviews, 2026-11-25), and LSEG cites "moratoriums or tighter restrictions" after "the Democrats' midterm sweep" (LSEG, 2026-11-24). NBER lists "tenant concentration, technological obsolescence, execution delays, and uncertain residual values" as distinct risks (Van Nieuwerburgh, NBER w35865, https://www.nber.org/papers/w35865, Oct 2026). The ECB adds a chip-life mismatch: market intelligence puts AI-equipment economic life at "between one and three years," while accounting lives rose to six (ECB FSR box, Nov 2026).

### Leads (no usable primary source yet, so not flags)
- **Partly resolved:** SC's "$22 billion to more than $1 trillion" tech lending is **verified**: "Aggregate borrowing by tech firms rose from around $22 billion (22% of total private credit) in 2010 to over $1 trillion (44%) by 2025" (BIS QR, 2026-09-14). SC's "$96 billion in 2010 to $2.4 trillion in 2025": BIS gives "almost $2.5 trillion as of 2025" outstanding, and $22B at 22% implies ~$100B in 2010 (computed). The exact $96B / $2.4T is still **UNVERIFIED**.
- Data-center bonds ~46% junk in 2026 (~$37B of ~$80B by mid-Oct) appears only in secondary blogs: **UNVERIFIED**.
- Goldman: $250B 2026 / $420B 2027 hyperscaler gross debt plus $300B project finance comes via a third-party "research vault" summary and investinglive. Not primary: **UNVERIFIED**.
- PitchBook Q3 new-issue LBO direct-lending spread 520 bp (from 494) is a search summary only (fetch timed out): **UNVERIFIED**.
- Kalshi/Hyperliquid OpenAI signals are market sentiment, not fundamentals (CNBC, 2026-11-25).
- Still open from last run: Apollo xAI 99/106, Argentum $5B, and the CME compute-futures launch were not re-checked this run.

## 4. Open questions
1. Does CoreWeave's Meta-backed $4.3B loan price inside talk (SOFR+325, 98.5–99), and does it receive IG ratings?
2. Does ING clear its Jupiter slice, and at what price? Does any BDC or insurer N-PORT/10-Q disclose a Jupiter mark?
3. Q4 tender results (BCRED expires Dec 1, ADS Dec 14, OCIC/OTIC Dec 31): does proration ease or widen?
4. When is Jupiter's air-permit hearing rescheduled, and does the force-majeure period extend further?
5. Will S&P act on Meta (downgrade trigger: adjusted leverage >1.0x)? That would pass straight through to Beignet and Sopaipilla.

---

## Appendix A: Comparison rubric

| # | Social Capital said (quote + URL + date) | Public sources add (claim + URL + date) | Gap flag | Sev | Verified? |
|---|---|---|---|---|---|
| 1 | "Project Jupiter… later traded at 89 to 91 cents" (research.socialcapital.com/p/private-credit, 2026-10-09) | HSBC ~$300M sold mid-80s (bloomberg.com, 2026-11-16); ~85% (breakingviews.com, 2026-11-25); BVAL 85.5/88.4 (crossvolresearch.com, 2026-11-24); hearing vacated (lcsun-news.com, 2026-11-06) | 1 Market moved | H | Y (secondary; BVAL not read directly) |
| 2 | "Two AI financings depended on tenant payments… Why?" (SC, 2026-10-09) | CRWV unsecured 17.24% (kilambi, 2026-11-27) vs Meta-backed SOFR+325, IG expected (bloomberg.com, 2026-11-30); >$10B GPU loans 6–10% (computelabs.ai, 2026-11-23); GPU residual-value guarantees (federalreserve.gov FSR, 2026-11-13) | 3 Missing mechanism | H | Y (Bloomberg takeaways only) |
| 3 | "$35 billion vehicle… largest private credit deal on record" (SC, 2026-10-09) | ~$44B SpaceX GPU notes, "largest GPU financing executed to date" (ir.apollo.com, 2026-11-20) | 1 Market moved | M | Y (classification UNVERIFIED) |
| 4 | "major private credit funds paid out more in withdrawals than they raised… for the first time" (SC, 2026-10-09) | Q3: $1.5B raised (−87%), $5.6B returned, $4.1B net out, 3rd straight qtr; requests 11.5% (rastanger.com, 2026-11-06); "inflows have slowed notably" (Fed FSR, 2026-11-13) | 3 Missing mechanism + 1 Market moved | M | Y |
| 5 | BIS: 6.2 vs 6.1 pp → "how little extra lenders appear to charge for AI risk" (SC, 2026-10-09) | Tech vs non-tech direct loans "about 6 percentage points", dispersion narrowed (bis.org QR, 2026-09-14); Fed: PC new-issue spreads "widened modestly… relatively low" (FSR, 2026-11-13) | 4 Counter-evidence (to our own P2) | L | Y |
| 6 | "Meta's Hyperion bonds run to 2049 against leases renewed every four years" (SC, 2026-10-09) | 90.94 / 7.41% (kilambi, 2026-11-30); Meta negative outlook, leases $355.7B (spglobal.com, 2026-10-30); Beignet negative (alacrastore title, 2026-11-02) | 1 Market moved | M | Y |
| 7 | S&P: ~$870B 2026 capex, debt/leases fill the gap (SC, 2026-10-09) | Issuance >$680B (Fed, 2026-11-13) vs >$500B (lseg.com, 2026-11-24); off-BS >$3T (Fed) vs >$4T (ecb.europa.eu, Nov 2026) | 2 Sourcing discrepancy | M | Y (both sides); $870B still UNVERIFIED |
| 8 | "if AI takes longer to pay off, AI borrowers may face revenue shortfalls when their loans come due" (SC, 2026-10-09) | Default rate "upper end", PIK elevated (Fed FSR, 2026-11-13); Proskauer 2.41% (2026-10-27); Fitch 6.2% (title, 2026-11-16) | 2 Sourcing discrepancy | L | Partly (Fitch title only) |
| 9 | Maturity mismatch as the structural issue (SC, 2026-10-09) | Political/moratorium risk (breakingviews.com 2026-11-25; lseg.com 2026-11-24); chip life 1–3 yrs vs 6-yr accounting (ECB, Nov 2026); NBER risk list (nber.org w35865, Oct 2026) | 5 Single-constraint | M | Y |
| 10 | "lending to U.S. software and technology companies… $22 billion to more than $1 trillion" (SC, 2026-10-09) | "$22 billion (22%)… in 2010 to over $1 trillion (44%) by 2025" (bis.org QR, 2026-09-14) | (lead resolved) | L | Y |

## Appendix B: Open-gap verification (Private Credit tracker items and 2026-11-02 gaps)

| Item | Result this run | Source, URL, date |
|---|---|---|
| Jupiter price (~80, P1) | **Updated**: mid-80s sale; BVAL 85.5/88.4 | Bloomberg 2026-11-16 (lede); Breakingviews 2026-11-25; Crossvol 2026-11-24 |
| Hyperion price | **Updated**: 92.94 → 90.94 (YTM 7.41%) | Kilambi/TRACE, https://news.kilambi.com/leverage/bond/076912aa2/, trade 2026-11-30 |
| Excalibur price | **Updated**: "below 87" → 88.25 / 88.36 | Kilambi/TRACE, https://news.kilambi.com/leverage/issuer/qts/, trades 2026-11-20 |
| CoreWeave bond yield ">16%" | **VERIFIED / overtaken**: 17.24% YTM at 76.01 | Kilambi/TRACE, https://news.kilambi.com/leverage/bond/u2069eac4/, trade 2026-11-27 |
| CoreWeave Q3 interest vs guide (OQ1) | **Answered** (from 2026-11-23 tracker): net interest $846M; GAAP op inc $207M | CoreWeave PR, 2026-11-10 |
| CoreWeave contract duration, SC "about three" (P4, OQ4) | **Carried**: no new free source; SC basis still UNVERIFIED | CoreWeave 10-K FY2025 |
| AI vs non-AI spread like-for-like (P2, OQ3) | **Partly resolved**: BIS QR Sept 2026 tech vs non-tech ~6 pp, no marked difference; still no AI-specific (vs tech) update | BIS QR, 2026-09-14 |
| Non-traded BDC flows (P3, OQ5) | **Updated**: Q3 net outflow $4.1B; requests 11.5%; Q4 tenders open | Stanger, 2026-11-06; Fed FSR, 2026-11-13 |
| AI borrowing / off-BS | **New comparators**: Fed >$680B / >$1.1T / >$3T; ECB >$4T; LSEG >$500B | see P18/P19 |
| Chip-backed debt "trillion-dollar market" | **Carried** (no newer sizing); new deals: SpaceX ~$44B, CoreWeave $4.3B | Apollo PR 2026-11-20; Bloomberg 2026-11-30 |
| OpenAI IPO timing | **Updated**: Altman ruled out 2026; Kalshi ~28% by Jun 2027 | CNBC, 2026-11-25 |
| PIK / maturity wall (P10) | **Reinforced**: Fed "elevated usage of PIK" | Fed FSR, 2026-11-13 |
| Data-center ABS/CMBS | **Updated**: $21.9B YTD, −18.6%; 4 weeks no pricing | CREFC, 2026-11-23 |
| Junk share AI | **Still UNVERIFIED** (secondary ~46%) | blogs only |
| AI Stack carry-over A3 "vendor guarantees" | **Extended**: Fed FSR names GPU residual-value guarantees; NVIDIA $118.0B max guarantee exposure carried from 2026-11-23 | Fed FSR 2026-11-13; NVIDIA CFO commentary 2026-11-17 |

## Appendix C: Chart captions for Quill (DRAFT, not handed off)

- `DRAFT — Project Jupiter loans, one year of marks | ~97 at launch (Nov 2025) → ~91 (Aug 26) → 85.0–85.3 (Sept 24) → 83.75 low (Sept 30) → 85.5 / 88.4 (Nov 24); HSBC sold ~$300M at mid-80s; evaluated prices, not trades | Data: Crossvol Research (Bloomberg BVAL, secondary), https://newsletter.crossvolresearch.com/p/oracle-data-center-loan-project-jupiter-ai-credit, 2026-11-24; Bloomberg, https://www.bloomberg.com/news/articles/2026-11-16/hsbc-sold-300-million-troubled-data-center-loan-at-discount, 2026-11-16`
- `DRAFT — Same borrower, two prices: CoreWeave | unsecured 9.75% 2031 at 76.01 (17.24% YTM) vs new Meta-backed 6-yr loan at SOFR+325, 98.5–99, IG expected | Data: FINRA TRACE via Kilambi, https://news.kilambi.com/leverage/bond/u2069eac4/, 2026-11-27; Bloomberg, https://www.bloomberg.com/news/articles/2026-11-30/coreweave-kicks-off-sale-of-4-3-billion-chip-loan-tied-to-meta, 2026-11-30`
- `DRAFT — What sits off the balance sheet | Fed: debt vs leases yet to start (>$1T) vs guarantees & contract commitments (>$2T), 7 firms, undiscounted; ECB comparator >$4T | Data: Federal Reserve FSR Box 2.2 Fig. C, https://www.federalreserve.gov/publications/files/financial-stability-report-20261113.pdf, 2026-11-13; ECB FSR, https://www.ecb.europa.eu/press/financial-stability-publications/fsr/focus/2026/html/ecb.fsrbox202611_03~4fd1449eaa.en.html, Nov 2026`
- `DRAFT — Non-listed BDCs: the tap closed | Q3 2026 raised $1.5B (−87% y/y) vs returned $5.6B; net outflow $4.1B, third straight quarter; requests 12.5% → 11.5% of NAV | Data: Robert A. Stanger & Co., https://www.rastanger.com/news/non-listed-bdc-net-outflows-surpass-4-billion-in-q3-as-fundraising-continues-to-decline, 2026-11-06`
- `DRAFT — AI data-center paper, late November | Hyperion 90.94 (Nov 30), Excalibur 88.25 (Nov 20), Jupiter ~85.5 (Nov 24, evaluated), CoreWeave 2031 76.01 (Nov 27); different instruments and dates, label each | Data: FINRA TRACE via Kilambi (https://news.kilambi.com/leverage/bond/076912aa2/, https://news.kilambi.com/leverage/issuer/qts/, https://news.kilambi.com/leverage/bond/u2069eac4/); Crossvol, 2026-11-24`
- `DRAFT — Data-center securitization stalls | ABS+CMBS $21.9B YTD vs $26.9B in all of 2025; four weeks with no pricing to Nov 20 | Data: CREFC, https://www.crefc.org/cre/cre/content/News/Items/Research_and_Data/2026/CREFC_CMBS_ACMBS_and_Data_Center_New_Issue_Weekly_11_23_26.aspx, 2026-11-23`

## Appendix D: Sources swept (checklist)

| Source | Status this run |
|---|---|
| Social Capital | Re-read the Private Credit excerpt (curl, 2026-11-30); sitemap checked; no new Private Credit post |
| UBS | Search excerpts only (2026-11-02 daily; private-credit page). No new UBS page read; the 2026-09-29 "Webs of AI debt" is carried |
| PitchBook | **FAILED**: the BSL-vs-private-credit article fetch timed out; Q3 spread 520 bp is a search summary only (UNVERIFIED) |
| S&P Global | Read the Meta outlook research update (2026-10-30). Beignet/Sopaipilla Nov 2 known by title only (alacrastore) |
| BIS | Read QR Sept 2026, "Financing the digital economy: the role of private credit" (2026-09-14). Bulletin 140 carried |
| Bloomberg | Paywalled: 2026-11-16 (HSBC) lede and 2026-11-30 (CoreWeave $4.3B) takeaways via search; 2026-11-20 ING via Crossvol |
| McKinsey / Wood Mackenzie | Not swept (no Private Credit keyword relevance) |
| NBER | w35865 "Financing the AI Buildout" abstract (Oct 2026) |
| Goldman Sachs | Search results only via third-party summaries: UNVERIFIED |
| LSEG | Read "Data centre financing: Will the growth continue?" (2026-11-24) |
| Company filings | Apollo PR (2026-11-20); Anthropic pricing PR (2026-11-18); CoreWeave Q3 PR carried; SC TO-I/A tender results via secondary compilers (EDGAR not opened) |
| Others | Fed FSR PDF (2026-11-13) read in full text; Gov. Barr speech (2026-11-16); ECB FSR box (Nov 2026); Reuters Breakingviews (2026-11-25); Stanger (2026-11-06); Proskauer (2026-10-27); CREFC (2026-11-23); Kilambi/TRACE (three pages); Crossvol (2026-11-24); Compute Labs (2026-11-23); Atlas Peak; CNBC (2026-11-25); CrowdfundedWealth and Kitalpha (secondary of EDGAR) |
| **Failures** | PitchBook timeout; Fitch "Access Restricted" (title only); Las Cruces Sun-News 302/blocked (search excerpt only); Bloomberg paywall. KBRA, Axios (87% survey figure) and IPO Cheat Sheet seen in search only and not used for numbers |

## Appendix E: Keyword change log (proposed, 2026-11-30)
- ADD (Private Credit) "bank loan sell-downs / secondary loan sales": Bloomberg 2026-11-16; Breakingviews 2026-11-25; Crossvol 2026-11-24. Produced verified gap P14.
- ADD (Private Credit) "contract-backed vs unsecured (seniority)": Kilambi/TRACE 2026-11-27; Bloomberg 2026-11-30; Compute Labs 2026-11-23. Produced verified gap P23.
- ADD (Private Credit) "Fed/ECB financial stability report AI": Fed FSR 2026-11-13; ECB FSR Nov 2026. Produced P18/P19.
- CONFIRM (Private Credit) "vendor guarantees / credit support" (proposed in AI Stack run 2026-11-23): Fed FSR 2026-11-13; NVIDIA 2026-11-17.
- ADD (Private Credit) "data-center moratorium / permitting" (overlaps Elec & Chips): Breakingviews 2026-11-25; LSEG 2026-11-24.
- No retirements. This is the second Private Credit run, and retirement needs three consecutive zero-hit runs. "Junk-bond share AI" had secondary-only hits.
- Not edited: the brief mirror's keyword log. This run's scope was the memo and tracker only.

## Appendix F: Living tracker
History rows for this run are appended to `learn-with-me/tracker.md` under "History: 2026-11-30 run (Private Credit)". No earlier rows were changed.
