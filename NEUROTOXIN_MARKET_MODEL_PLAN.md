# U.S. Aesthetic Neurotoxin County Market Model — Revised Plan (v2)

**Objective:** a county × brand × year model of U.S. aesthetic neurotoxin volume, anchored to manufacturer-reported national totals and allocated geographically with provider-level evidence, with quantified uncertainty per county.

This revises the v1 plan. The v1 architecture is sound — national anchors, allocation not estimation, provider directories as the backbone, FOIA demoted to a parallel track, two-model reconciliation. v2 keeps all of that and fixes the gaps.

---

## 1. What changed from v1 (summary)

1. **Two major public datasets were missing, and both are provider-level with addresses — no FOIA required:**
   - **CMS Open Payments (Sunshine Act)** — every payment (speaker fees, consulting, food & beverage) from AbbVie/Allergan, Galderma, Merz, Evolus, and Revance to physicians, and since program year 2021 also to NPs and PAs, published at recipient level with address and, on most records, the **associated product name** (e.g., "BOTOX," "DYSPORT," "JEUVEAU"). Food-and-beverage payments are a close proxy for sales-rep call activity, i.e., which accounts each manufacturer is actively working. This is a per-brand, per-provider, per-year commercial-engagement signal for the whole country, free, and it covers the cash-pay aesthetic world that claims data cannot see.
   - **Medicare Physician & Other Practitioners PUF (by Provider and Service)** — public NPI-level annual files with billed HCPCS units for J0585/J0586/J0588/J0589, with provider address. This upgrades the "CMS therapeutic subtraction" from county-level to **named-provider-level**, and doubles as a negative signal (a dermatologist billing heavy therapeutic toxin is a different business than a med spa).
2. **Brand universe corrected:** add **Letybo (Hugel/Benev)**, which entered the U.S. aesthetic market after FDA approval in 2024 — small share but growing, and its absence would silently inflate the Big-5 shares. Also explicitly model **gray-market/counterfeit leakage** (FDA warned about counterfeit Botox in med spas in 2024); it is real volume at the low end that manufacturer revenue anchors will never contain, and it is one legitimate reason bottom-up may exceed top-down.
3. **A channel-capture caveat that could sink the IQVIA purchase:** Botox Cosmetic, Jeuveau, and Daxxify are sold **largely direct from manufacturer to practice** (that is what Allē/Evolus Rewards enrollment implies). IQVIA's panels are strongest on wholesaler/distributor sell-side. Before buying anything, make IQVIA answer in writing whether these five NDCs' **direct-to-office shipments** are captured, at what estimated capture rate, and in which product (DDD outlet-level vs NSP national). §6 has the exact diligence questions.
4. **Jeuveau is invisible to CMS.** It is cosmetic-only with no J-code, so the CMS therapeutic subtraction applies to Botox/Dysport/Xeomin/Daxxify only. v1 implied a uniform subtraction step; v2 makes it brand-conditional.
5. **Selection-bias correction for locators:** directory inclusion is opt-in and tier-gated, so locator counts are biased samples. v2 adds **capture–recapture estimation** across independent lists (locators × Google Places × NPPES × Yelp/RealSelf) to size the unobserved practice universe per county instead of assuming locators ≈ universe.
6. **Estimation upgraded from ad hoc exponents to a hierarchical model** (county within CBSA within state, partial pooling), which produces real credible intervals. The A–D confidence letters stay, but as a presentation layer over interval widths, not a judgment call.
7. **Geography basis made explicit:** the model estimates volume at the **place of injection**. Consumer-residence demand (what TAM questions need) is a separate derived layer using commuting/tourism adjustment. v1 conflated these.
8. **Calibration sources broadened:** AmSpa's *State of the Industry* (med-spa counts and per-location economics — the standard industry sizing source), ASDS procedure survey (dermatologists, complementing ASPS's plastic-surgeon skew), and The Aesthetic Society. Chain economics move from calibration to **holdout** so validation stays honest.
9. **Panel design, not snapshot:** scrape locators quarterly from day one and backfill history from Wayback Machine snapshots; **directory churn** (especially Dysport's, given its 6-month reorder requirement) becomes a growth/decline signal, not just a level.
10. **Practicalities added:** scraping legality and method, FOIA expectation-setting post–*Argus Leader*, budget, a 90-day roadmap with decision gates, and a standing monitoring cadence.

---

## 2. Metric ledger — define the four quantities first

These are different numbers with different geographies. Every output table states which one it is.

| # | Quantity | Unit | Geography basis | Primary anchor |
|---|----------|------|-----------------|----------------|
| M1 | Manufacturer net revenue | USD | ship-to practice | SEC filings / earnings (e.g., Botox Cosmetic U.S. $1.504B in 2025) |
| M2 | Physical volume | **vials, by SKU** | ship-to practice | Revance 1M cumulative Daxxify vials; ASP-derived for others |
| M3 | Treatments delivered | treatment episodes | place of injection | ASPS + ASDS + AmSpa triangulation |
| M4 | Consumer retail spend | USD | consumer residence (derived) | scraped price menus × M3 |

**Native units:** never sum labeled units across brands (Dysport units ≈ 2.5–3× Botox-equivalent; billing conventions differ — J0585/J0588/J0589 bill per 1 unit, J0586 per 5 units). The physical common denominator is **vials by SKU** (Botox 50/100/200U; Dysport 300/500U; Xeomin 50/100/200U; Jeuveau 100U; Daxxify 50/100U; confirm Letybo SKUs in Pass 1). Revenue→vials requires a **net-ASP-per-vial series by brand and year** — not one number, because loyalty-program changes move net price (AbbVie said exactly this about 2025). Build ASP from revenue ÷ disclosed or milestone-derived vial counts where possible; sanity-check against list prices minus typical rebate depth.

---

## 3. Data workstreams (run in parallel)

### WS1 — National control totals
As v1 Pass 1: reconstruct 2023–2026 U.S. aesthetic revenue and vials per brand from SEC filings, earnings calls, investor decks, and milestones (Botox Cosmetic U.S. revenue by year; Revance cumulative vials + account counts; Evolus revenue with Evolysse carve-out; Galderma injectables constraints; Merz is private — use its annual press releases, Hugel disclosures for Letybo, and residual logic). Output: M1 and M2 national series with stated uncertainty per brand. Botox/Jeuveau tight; Dysport/Xeomin band-estimated; Daxxify vial-anchored.

### WS2 — Manufacturer locators (backbone)
- Enumerate via ZIP-grid radius sweeps of all six locators (Allē/Botox, Dysport, Xeomin, Jeuveau, Daxxify, Letybo); record practice, address, providers, brands, tier badges, observation date.
- **Quarterly re-scrape from day one**; backfill history from Wayback where snapshots exist. Churn = signal.
- Document each locator's inclusion rule (Dysport's ≥1 order/6 months is the gold standard; determine the actual rules for Allē tiers, Evolus, Merz, Revance — v1 flagged this, v2 makes it a required deliverable, because inclusion rules define what each count *means*).
- Legality/practice: public-data scraping is generally not a CFAA problem post-*hiQ*, but ToS/contract risk exists — scrape politely (rate limits, no login-gated data), keep provenance logs, and treat this as a factual risk to note in diligence deliverables.

### WS3 — Practice universe + injector counts
- **NPPES/NPI registry** as the spine: dermatology, plastic surgery, facial plastics, and aesthetic NP/PA taxonomies, with practice addresses; join state licensure lists where useful.
- Google Places, Yelp, RealSelf, med-spa directories for the non-physician-led med-spa world; AmSpa counts as the control total for med spas.
- Tier practices 1–4 as in v1; estimate injector headcount from NPI affiliations, websites, and job postings (Indeed/LinkedIn postings for "injector"/"aesthetic RN" are also a growth signal).
- **Capture–recapture across the independent lists** to estimate per-county practices missed by all lists.
- Geocode everything to county via the Census geocoder; build a rigorous entity-resolution step (name/address normalization) — this is where most silent errors will come from, so version and audit it.

### WS4 — Open Payments brand-engagement layer *(new)*
For each of the six manufacturers × each recipient provider × year: total F&B payment count/value (call-activity proxy), speaker/consulting payments (KOL/high-volume flag), associated product names. Join to WS3 by NPI. Outputs: per-county per-brand engagement intensity; an independent check on locator counts; identification of heavily-worked accounts that should get higher volume weights. Published annually (~June for the prior year); 2021+ includes NPs/PAs — exactly the med-spa injector population.

### WS5 — CMS therapeutic layer *(upgraded)*
- Medicare provider-level PUF: NPI-level J0585/J0586/J0588/J0589 units → provider-level therapeutic toxin map (suppression below 11 beneficiaries — treat small cells accordingly).
- Medicaid State Drug Utilization (state × NDC × quarter) as the state-level therapeutic cross-check, as v1.
- Use: (a) subtract therapeutic volume from any all-channel purchase data; (b) flag counties whose toxin throughput is medically driven; (c) **not applicable to Jeuveau** (no J-code) and to Letybo.

### WS6 — Commercial data purchase (decision gate)
Ask IQVIA (and Symphony Health as competitor quote) for: NDC × month × outlet-ZIP (DDD-style outlet data) or the finest available geography, for the six brands, with class-of-trade splits. **Written diligence questions before any purchase:**
1. Are **manufacturer-direct shipments to offices/med spas** captured for these NDCs, and at what estimated capture rate per brand?
2. Can aesthetic office/med-spa class of trade be separated from hospital/neurology (therapeutic) channels?
3. What geography survives licensing (ZIP3? county? metro?) and at what price?

If direct-sales capture is weak — plausible for Botox Cosmetic, Jeuveau, and Daxxify — the data may cover Dysport/Xeomin better than the market leaders, which inverts its value. Buy only what the answers justify. Note: prescription-claims products (Xponent-type, Komodo, Definitive) will *not* see cash-pay aesthetics; only sell-in/shipment data helps. Supplement with expert-network calls (distributor and manufacturer commercial alumni) to pin channel structure — cheap relative to the dataset and de-risks the purchase.

### WS7 — Pricing and consumer layer
As v1 §15 (scraped $/unit menus by brand and market) plus: Groupon deal "bought" counters (purchased-volume observations by metro), RealSelf pricing, and optionally Placer.ai/SafeGraph foot traffic for med-spa chains as an intensity proxy. Output: `AvgRetailPrice(brand, market)` and the M1→M4 margin bridge.

### WS8 — FOIA (parallel, demoted — unchanged strategy, calibrated expectations)
Keep v1's three-request FDA ladder (schema first → existing aggregates → redacted raw with ZIP3/state/region fallback). Set expectations: post-*Food Marketing Institute v. Argus Leader* (2019), Exemption 4 lets agencies withhold commercial data far more easily, and CBER's lot-distribution reporting may not contain sub-national geography at all — which is precisely why request #1 (does FDA even possess geography?) comes first. Keep the staged state-records survey from v1 §17. Treat any FOIA yield as a bonus validation layer, never the critical path.

---

## 4. Estimation architecture

### 4.1 Allocation model
Replace fixed exponents with a **hierarchical Bayesian allocation**: national brand totals (WS1, treated as hard constraints) allocated to states, then CBSAs, then counties, with partial pooling at each level. County-level covariates: locator presence/tier per brand (WS2), practice universe and intensity (WS3), Open Payments engagement (WS4), therapeutic subtraction (WS5), demographics (v1 §13 list — as second-stage covariates, not drivers), price level (WS7). State-level marginals get disciplined first against ASPS/ASDS regional shares and any purchased data; only then does county allocation run — preserving v1's state-first stability logic. Partial pooling handles sparse rural counties naturally and yields **credible intervals per county × brand**.

### 4.2 Brand share
Per-practice brand probabilities as v1 §20, now with Open Payments associated-product signals and award/tier badges as ordinal weights. Cross-locator overlap ("brand breadth") stays as an intensity covariate.

### 4.3 Two models, honest reconciliation
- **Model A (top-down)** and **Model B (bottom-up)** as v1 §19. Bottom-up's weakest parameter — treatments per injector per day — gets grounded in AmSpa per-location economics and expert calls rather than assumption.
- **Holdout discipline:** med-spa chain location economics (v1 §18 list) are *held out* and used only to score the models, never to fit them. Report the holdout error; it is the single most persuasive credibility exhibit for a PE audience.
- Expected reconciliation gaps have named causes: gray-market leakage (bottom-up high at the low end), tourism metros (see 4.4), therapeutic contamination.

### 4.4 Supply-side vs demand-side geographies
Primary output is place-of-injection (M1–M3). A derived **consumer-residence layer** redistributes volume using commuting-zone and tourism adjustments (Manhattan, Miami Beach, Scottsdale inject far more than their residents consume). TAM and per-capita-spend questions use the residence layer; site-selection and competitive questions use the injection layer.

### 4.5 Confidence reporting
County grades A–D as v1 §21, but mapped from posterior interval width plus data-coverage flags (number of independent sources observed in-county). Publish the intervals, not just the letters.

---

## 5. Validation stack

| Check | Source | What it constrains |
|---|---|---|
| National procedures | ASPS + ASDS + Aesthetic Society | M3 total and regional shares |
| Med-spa universe & economics | AmSpa State of the Industry | WS3 counts; Model B parameters |
| Chain P&Ls (holdout) | v1 §18 platform list | County-level accuracy score |
| Therapeutic intensity | Medicare PUF + Medicaid SDU | Aesthetic/medical split |
| Demand geography | Google Trends (state/metro), Groupon counters | Relative demand sanity |
| Account counts | Revance/Evolus disclosed customer counts | Locator coverage rates |

---

## 6. Risks

- **IQVIA capture gap on direct-sold brands** — mitigated by the written diligence gate (WS6) before spend.
- **Locator selection bias** — mitigated by capture–recapture and Open Payments cross-checks.
- **Entity resolution errors** silently corrupting counts — mitigated by versioned, audited matching with manual QA samples.
- **Scraping ToS exposure** — low legal risk for public pages, but document provenance and rate-limit.
- **Gray-market volume** — explicitly modeled as a residual, disclosed in outputs.
- **ASP opacity** (rebates/loyalty) — carry ASP as a distribution, not a point, in revenue↔vial conversion.

## 7. Budget signal

Locators + practice universe + Open Payments + CMS + model: primarily labor and modest compute/scraping cost. IQVIA-class data: expect five to low-six figures — hence the decision gate. Expert calls: low four figures each, high leverage on WS6.

---

## 8. 90-day roadmap

**Weeks 1–3:** WS1 national truth set v1; first full scrape of all six locators (snapshot clock starts); Open Payments + Medicare PUF pulls; IQVIA/Symphony RFQs sent.
**Weeks 4–7:** Practice universe + entity resolution + geocoding; capture–recapture coverage estimates; FOIA request #1 filed; pricing scrape begins. *Gate 1:* IQVIA answers → buy / narrow / skip.
**Weeks 8–11:** State-level model reconciled to ASPS/ASDS; county allocation v1; Model B v1; chain-holdout scoring.
**Weeks 12–13:** Reconciliation, confidence grading, deliverable: county × brand × year tables (M1–M4 clearly labeled) + methodology memo + holdout-error exhibit.

## 9. Standing monitoring cadence

- **Quarterly:** locator re-scrapes (churn panel); manufacturer earnings (AbbVie, Evolus, Revance/successor, Galderma, Hugel) → refresh WS1 anchors.
- **Annually:** Open Payments release (~June); Medicare PUF release; ASPS/ASDS/AmSpa reports; Medicaid SDU updates.
- **Event-driven:** FOIA responses; FDA actions (counterfeit alerts, new approvals — watch additional Korean toxin entrants); new loyalty-program or locator-policy changes (they redefine what directory counts mean, so log them with effective dates).
