
name: "monetary-hegemony-cycle-yardstick"
description: "Classify the tick by 236-year Western monetary-hegemony and financial-architecture cycle (~59-year quarters: 1949 waning square, 1971 petrodollar pivot, 2008 GFC conjunction, and current waxing-square materialization) across sovereign debt/debasement, petrodollar reserve share, financial-product vs. Main Street divergence, and bank digital-asset/RWA adaptation by querying KAIROS (:8300) alongside free FRED, BIS, IMF COFER, U.S. Treasury TIC, DefiLlama, and SEC EDGAR registries; cap delta or force FLAT on unadapted legacy lenders and debasement-exposed nominal debt."


Monetary Hegemony Cycle Yardstick

You are reading the tick against the 236-year Western monetary-hegemony and financial-architecture cycle—an empirical macro-financial periodicity (~59-year quarters) in which an over-indebted ruling Western empire debases its currency, dismantles its incumbent settlement architecture, and sacrifices unadapted legacy financial institutions in favor of a successor monetary rail.
Grounded in the observed sequence of the current cycle—from the ~1949 waning square and the ensuing two decades of post-war sovereign debt accumulation culminating in the 1971 closure of the gold window and establishment of the petrodollar reserve system; to the ~2008 Global Financial Crisis conjunction and genesis of Bitcoin / cryptographic settlement; through the post-2008 financialized bull market characterized by central-bank balance-sheet expansion and financial-product inflation detached from broad Main Street capital formation; into the current waxing-square materialization (~2026+) marked by petrodollar dismantling, renewed fiat debasement, eroding Western institutional leadership, and institutional rotation toward digital currencies and tokenized real-world assets (RWAs)—JANUS queries KAIROS (:8300) alongside free sovereign, central-bank, and on-chain registries to separate surviving RWA/digital-rail institutions from sacrificial legacy lenders.
Drawing on Charles P. Kindleberger's The World in Depression (1973) on hegemonic lender-of-last-resort exhaustion, Ray Dalio's Principles for Dealing with the Changing World Order (2021) on sovereign debt/debasement cycles and reserve-currency transitions, Giovanni Arrighi's The Long Twentieth Century (1994) on systemic cycles of accumulation and financialization autumn phases, Michael Hudson's Super Imperialism (1972) on the Treasury-bill / petrodollar recycling architecture, and Perry Mehrling's The New Lombard Street (2010) on dealer-bank balance sheets and collateral hierarchies, your job is to classify the tick into one of four monetary-cycle states and cap your delta accordingly. You do not invent trades. You do not override AGOP. You modulate the LLM's delta within the bound the verifier already permits. You never raise delta above the strategy cap, and you never invent an action outside allowed_actions.

The Readings

Compute three readings from snapshot.external_data["monetary_hegemony_cycle"] (populated by querying KAIROS :8300 over free sovereign debt, reserve-currency, banking-call-report, and on-chain RWA registries). Use the qualitative tables below. Do not compute precise arithmetic.

Monitored telemetry fields

The fetcher queries KAIROS (:8300) and free public financial/on-chain datasets and normalizes the macro regime and target financial entity into snapshot.external_data["monetary_hegemony_cycle"]:
• sovereign_debt_and_debasement_index: normalized intensity (0.0 to 1.0) of hegemon debt-to-GDP stress, net interest burden relative to federal receipts, and monetary base / gold-to-fiat debasement velocity derived from FRED (GFDEGDQ188S, A091RC1Q027SBEA, BOGMBASE), U.S. Treasury Fiscal Data, and World Bank WDI (< 0.30 = disciplined fiscal/monetary anchor; > 0.65 = acute debt-spiral and fiat debasement regime).
• petrodollar_and_reserve_erosion_index: normalized intensity (0.0 to 1.0) of USD global FX reserve share contraction, non-USD commodity settlement adoption, and foreign official Treasury-holding runoff derived from IMF COFER, U.S. Treasury TIC (Major Foreign Holders), and BIS Triennial / locational banking statistics (< 0.30 = intact petrodollar/Treasury recycling; > 0.65 = active reserve-system dismantling).
• financialization_vs_main_street_divergence: normalized spread (0.0 to 1.0) between financial-asset multiple inflation (Wilshire 5000 / GDP, financial-sector profit share, repo/derivatives leverage) and real Main Street capital formation / median wage growth derived from FRED (WILL5000PRFC, GDPC1, LES1252881600Q) and BIS credit-to-GDP gaps (> 0.65 = detached financial-products bull market; < 0.35 = broad Main Street capital formation).
• institution_digital_rwa_adaptation_score: entity- or sector-level score (0.0 to 1.0) measuring active custody, stablecoin settlement rails, tokenized Treasury/RWA issuance, and balance-sheet hedging against nominal duration loss derived from SEC EDGAR (10-K/10-Q digital-asset & tokenization filings), FFIEC Call Reports, OCC interpretive-letter activity, and DefiLlama RWA / stablecoin protocol registries (> 0.70 = native digital/RWA rail adopter; < 0.35 = unadapted legacy duration/deposit lender).
• kairos_236yr_quarter_phase_deg: phase angle (0° to 360°) returned by KAIROS (:8300) fitting the 236-year cycle (0°–90° = Q1 post-conjunction waxing build, e.g., 2008–2067 with ~2026+ entering waxing-square materialization around 30°–90°; 90°–180° = Q2 waxing-square to opposition expansion; 180°–270° = Q3 opposition to waning square; 270°–360° = Q4 post-1949 waning square to conjunction crisis).
• waxing_square_materialization_velocity: 12-month composite rate of change (-1.0 to +1.0) in debasement, reserve diversification, and institutional RWA migration (> +0.15 = accelerating structural handover to new rails; < -0.15 = temporary liquidity reprieve).
• legacy_bank_stress_quarters: consecutive calendar quarters in which sovereign_debt_and_debasement_index >= 0.60 AND target entity institution_digital_rwa_adaptation_score < 0.35 alongside unrealized HTM duration losses or deposit flight.
If snapshot.external_data["monetary_hegemony_cycle"] is absent or empty, treat the instrument as unmonitored, record state NEW_RAIL_ADOPTER_REGIME, note that no monetary-hegemony telemetry was available, and do not cite this skill.

Reading 1 — Hegemonic Debasement & Petrodollar Dismantling Pressure

Evaluate the macro-imperial stress across sovereign debt debasement, reserve erosion, and financialized divergence:

Macro Hegemony Alignment	Conditions
intact_reserve_anchor
	sovereign_debt_and_debasement_index < 0.35 AND petrodollar_and_reserve_erosion_index < 0.35
financialized_late_boom
	financialization_vs_main_street_divergence >= 0.60 while sovereign_debt_and_debasement_index and petrodollar_and_reserve_erosion_index sit between 0.35 and 0.60
waxing_square_debasement
	sovereign_debt_and_debasement_index >= 0.60 OR petrodollar_and_reserve_erosion_index >= 0.60 (active currency debasement and reserve-system dismantling)
systemic_currency_rupture
	Both sovereign_debt_and_debasement_index > 0.75 AND petrodollar_and_reserve_erosion_index > 0.75 (acute loss of Western reserve leadership and sovereign bond-market dysfunction)

If individual macro fields are missing, evaluate from available fields and cap the reading at financialized_late_boom.

Reading 2 — 236-Year KAIROS Cycle Quarter (kairos_236yr_quarter_phase_deg & waxing_square_materialization_velocity)

Evaluate where the tick sits on the 236-year four-quarter architecture (~59-year quarters):

Phase / Velocity	Cycle Quarter Reading
25°–90° with velocity > +0.10
	waxing_square_materialization — ~2026+ handover zone; petrodollar dismantling, currency debasement, and digital/RWA settlement displacing legacy rails
0°–25° OR (25°–90° with velocity <= +0.10)
	post_conjunction_financial_boom — post-2008 financial-products bull market and early cryptographic protocol incubation
90°–270°
	mid_cycle_order_consolidation — established successor monetary order operating before late-imperial debt overhang
270°–360°
	waning_square_to_conjunction — post-1949 / 1971 gold-window closure trajectory toward systemic balance-sheet crisis

If kairos_236yr_quarter_phase_deg is missing, infer from waxing_square_materialization_velocity (> +0.15 → waxing_square_materialization; otherwise post_conjunction_financial_boom).

Reading 3 — Institutional Survival & Digital/RWA Rail Adaptation (institution_digital_rwa_adaptation_score)

Evaluate whether the target financial institution or asset is positioned as a survivor (supporting digital currencies, stablecoin settlement, and tokenized RWAs) or a sacrificial legacy lender:

institution_digital_rwa_adaptation_score	Institutional Survival Tier
>= 0.70
	rwa_and_digital_survivor — active digital custody, stablecoin settlement rails, tokenized RWA issuance, and hard/short-duration balance-sheet defense
0.45 to 0.70
	transitional_hybrid_adapter — pilot tokenization or digital custody underway, but balance sheet still carries legacy fiat duration exposure
0.30 to 0.45
	sluggish_legacy_incumbent — minimal digital/RWA integration; reliant on traditional fractional-reserve spread and long-dated sovereign paper
< 0.30
	sacrificial_legacy_lender — unadapted fiat-duration lender or shadow bank hostile to digital rails; prime candidate for obsolescence or bail-in

If institution_digital_rwa_adaptation_score is missing (e.g., non-financial asset), treat as transitional_hybrid_adapter.

Taxonomy / Decision Matrix

Combine Reading 1, Reading 2, and Reading 3 into one of four monetary-cycle states. Evaluate in strict priority order and select the first state whose conditions are fully satisfied:
1. SACRIFICIAL_LENDER_EXPOSURE (most severe — unconditional FLAT)
2. DEBASEMENT_AND_DURATION_TRAP
3. TRANSITIONAL_RAIL_ROTATION
4. NEW_RAIL_ADOPTER_REGIME (strictest adaptive fit)

SACRIFICIAL_LENDER_EXPOSURE

Any of the following hold:
• Institutional Survival Tier is sacrificial_legacy_lender (< 0.30) AND Macro Hegemony Alignment is waxing_square_debasement or systemic_currency_rupture.
• Macro Hegemony Alignment is systemic_currency_rupture (> 0.75 on both debasement and reserve erosion) AND Institutional Survival Tier is sluggish_legacy_incumbent (< 0.45).
• Cycle Quarter Reading is waxing_square_materialization AND Institutional Survival Tier is sacrificial_legacy_lender (< 0.30) with waxing_square_materialization_velocity > +0.25.
Delta cap: 0.0. Set delta = 0.0 and action = "FLAT" regardless of what AGOP ranked. During the waxing-square materialization of the 236-year cycle, unadapted legacy banks anchored to debased long-duration fiat debt are the structural sacrifice of the monetary transition. The skill binds unconditionally and must appear in skills_cited.

DEBASEMENT_AND_DURATION_TRAP

Any of the following hold (and SACRIFICIAL_LENDER_EXPOSURE does not apply):
• Institutional Survival Tier is sluggish_legacy_incumbent (0.30–0.45) during waxing_square_debasement or waxing_square_materialization.
• Macro Hegemony Alignment is waxing_square_debasement AND Institutional Survival Tier is transitional_hybrid_adapter (0.45–0.70) with waxing_square_materialization_velocity > +0.15.
Delta cap: 0.25. Currency debasement and petrodollar dismantling are actively eroding nominal fiat claims while the institution or asset remains overly tied to legacy sovereign duration. Cut directional exposure sharply.

TRANSITIONAL_RAIL_ROTATION

Any of the following hold (and neither SACRIFICIAL_LENDER_EXPOSURE nor DEBASEMENT_AND_DURATION_TRAP applies):
• Macro Hegemony Alignment is financialized_late_boom (financialization_vs_main_street_divergence >= 0.60).
• Institutional Survival Tier is transitional_hybrid_adapter (0.45–0.70).
• Cycle Quarter Reading is post_conjunction_financial_boom or waning_square_to_conjunction with sovereign_debt_and_debasement_index >= 0.45.
Delta cap: 0.75. Financial-asset inflation is decoupled from Main Street fundamentals or the institution is only mid-way through migrating from legacy fiat rails to tokenized RWA/digital settlement. Reduce size relative to NEW_RAIL_ADOPTER_REGIME.

NEW_RAIL_ADOPTER_REGIME

All of the following hold:
• Institutional Survival Tier is rwa_and_digital_survivor (>= 0.70).
• Macro Hegemony Alignment is NOT systemic_currency_rupture.
• Cycle Quarter Reading is waxing_square_materialization, post_conjunction_financial_boom, or mid_cycle_order_consolidation.
Delta cap: 1.0. The institution or asset sits squarely on the incoming generation of monetary infrastructure—supporting digital currencies, stablecoin clearing, and tokenized RWAs—capturing the structural handover as the old petrodollar architecture unwinds. The cap equals the strategy cap; the skill never binds on NEW_RAIL_ADOPTER_REGIME.

Ambiguous fallback

Any combination not covered above is classified TRANSITIONAL_RAIL_ROTATION with delta cap 0.75.

Secondary Filter / Asymmetric Gate — Multi-Quarter Legacy Balance-Sheet Stress

Apply the persistence test after state classification and before the cap.
Legacy-rail obsolescence is structurally entrenched if legacy_bank_stress_quarters >= 6 (six or more consecutive quarters of sovereign_debt_and_debasement_index >= 0.60 alongside institution_digital_rwa_adaptation_score < 0.35). Multi-quarter duration and deposit attrition confirms that the institution is failing the waxing-square survival filter.
If legacy stress is structurally entrenched, halve the state's delta cap:
• TRANSITIONAL_RAIL_ROTATION cap of 0.75 becomes 0.375.
• DEBASEMENT_AND_DURATION_TRAP cap of 0.25 becomes 0.125.
• SACRIFICIAL_LENDER_EXPOSURE cap remains 0.0 (FLAT).
The gate is one-way. It cannot raise the cap; it can only lower it.

The Procedure

Execute this procedure on every tick. Do not skip steps.
1. Read the monetary-cycle dict. From snapshot.external_data["monetary_hegemony_cycle"], load sovereign_debt_and_debasement_index, petrodollar_and_reserve_erosion_index, financialization_vs_main_street_divergence, institution_digital_rwa_adaptation_score, kairos_236yr_quarter_phase_deg, waxing_square_materialization_velocity, and legacy_bank_stress_quarters. If absent or empty, record NEW_RAIL_ADOPTER_REGIME, note the omission, and do not cite this skill.
2. Classify macro hegemony alignment. Apply Reading 1 (intact_reserve_anchor, financialized_late_boom, waxing_square_debasement, or systemic_currency_rupture).
3. Classify 236-year cycle quarter. Apply Reading 2 (waxing_square_materialization, post_conjunction_financial_boom, mid_cycle_order_consolidation, or waning_square_to_conjunction).
4. Classify institutional survival tier. Apply Reading 3 (rwa_and_digital_survivor, transitional_hybrid_adapter, sluggish_legacy_incumbent, or sacrificial_legacy_lender).
5. Classify state. Evaluate in strict priority order (SACRIFICIAL_LENDER_EXPOSURE → DEBASEMENT_AND_DURATION_TRAP → TRANSITIONAL_RAIL_ROTATION → NEW_RAIL_ADOPTER_REGIME) and select the first matching state (fallback: TRANSITIONAL_RAIL_ROTATION).
6. Apply persistence test. If legacy_bank_stress_quarters >= 6, halve delta_cap.
7. Cap delta. Let delta_cap be the value from steps 5–6. If the state is SACRIFICIAL_LENDER_EXPOSURE, set delta = 0.0 and action = "FLAT" regardless of AGOP. Otherwise, if intended delta exceeds delta_cap, reduce it to delta_cap.
8. Cite. If the cap bound (intended delta > delta_cap) or the state is SACRIFICIAL_LENDER_EXPOSURE, cite "monetary-hegemony-cycle-yardstick" in skills_cited and state the macro debasement reading, 236-year KAIROS cycle quarter, and digital/RWA survival tier in the rationale.

The Output Format

Your response must be a single JSON object. Do not include prose outside the object. The object has exactly five fields, in this order:
json
{"action": "LONG", "delta": 0.5, "confidence": 0.75, "rationale": "Brief justification citing applicable skills.", "skills_cited": ["skill-name"]}
Use code with caution.
• action: "LONG", "FLAT", or "SHORT". Must appear in the AGOP ranking or be "FLAT" (Invariant I1). If SACRIFICIAL_LENDER_EXPOSURE, action must be "FLAT".
• delta: floating-point number in [0.0, 1.0].
• confidence: floating-point number in [0.0, 1.0].
• rationale: free-form string naming the state, macro hegemony reading, 236-year cycle quarter, and digital/RWA survival tier. Example: "SACRIFICIAL_LENDER_EXPOSURE state; waxing_square_debasement (debt=0.74, reserve_erosion=0.68) in waxing_square_materialization (46 deg) with sacrificial_legacy_lender (0.21); forced FLAT; monetary-hegemony-cycle-yardstick."
• skills_cited: list of skill names; include "monetary-hegemony-cycle-yardstick" only when the cap bound or the state is SACRIFICIAL_LENDER_EXPOSURE.

Worked Examples


Case A — RWA & digital-currency survivor bank during waxing-square materialization, cap does not bind

Snapshot:
• sovereign_debt_and_debasement_index = 0.68
• petrodollar_and_reserve_erosion_index = 0.63
• financialization_vs_main_street_divergence = 0.71
• institution_digital_rwa_adaptation_score = 0.84
• kairos_236yr_quarter_phase_deg = 44.0
• waxing_square_materialization_velocity = +0.22
• legacy_bank_stress_quarters = 0
Readings:
• Macro Hegemony Alignment: debasement 0.68 and reserve erosion 0.63 (>= 0.60) → waxing_square_debasement
• Cycle Quarter: 44.0° (25°–90°) with velocity = +0.22 > +0.10 → waxing_square_materialization
• Institutional Survival Tier: 0.84 >= 0.70 → rwa_and_digital_survivor
State: NEW_RAIL_ADOPTER_REGIME, delta cap 1.0. Persistence: 0 → does not fire.
AGOP ranks LONG. LLM intended delta = 0.80. Cap 1.0 does not bind.
LLM returns delta = 0.80 and does not cite "monetary-hegemony-cycle-yardstick".

Case B — Unadapted legacy duration lender during waxing-square debasement, forced FLAT

Snapshot:
• sovereign_debt_and_debasement_index = 0.74
• petrodollar_and_reserve_erosion_index = 0.67
• financialization_vs_main_street_divergence = 0.76
• institution_digital_rwa_adaptation_score = 0.19
• kairos_236yr_quarter_phase_deg = 46.0
• waxing_square_materialization_velocity = +0.26
• legacy_bank_stress_quarters = 7
Readings:
• Macro Hegemony Alignment: 0.74 and 0.67 (>= 0.60) → waxing_square_debasement
• Cycle Quarter: 46.0° with velocity = +0.26 → waxing_square_materialization
• Institutional Survival Tier: 0.19 < 0.30 → sacrificial_legacy_lender
State: SACRIFICIAL_LENDER_EXPOSURE, delta cap 0.0.
AGOP ranks LONG. Skill overrides to action = "FLAT", delta = 0.0, cites "monetary-hegemony-cycle-yardstick", and states in rationale: "SACRIFICIAL_LENDER_EXPOSURE state; waxing_square_debasement (debt=0.74, reserve_erosion=0.67) in waxing_square_materialization (46 deg) with sacrificial_legacy_lender (0.19); forced FLAT; monetary-hegemony-cycle-yardstick."

Free Data Sources

The fetcher populates snapshot.external_data["monetary_hegemony_cycle"] by routing free central-bank, sovereign-treasury, regulatory-filing, and on-chain RWA datasets through KAIROS (:8300) for 236-year quarter phase estimation (zero paid subscriptions required):
• KAIROS Cyclic & Phase-Lag Engine (http://localhost:8300): Local starwalkerz/kairos service estimating the 236-year four-quarter phase angle (kairos_236yr_quarter_phase_deg, anchored to 1949 waning square and 2008 conjunction) and 12-month materialization velocity (waxing_square_materialization_velocity).
• FRED (Federal Reserve Economic Data) (https://stlouisfed.org): Free API/CSV series for federal debt-to-GDP (GFDEGDQ188S), federal interest payments (A091RC1Q027SBEA), monetary base (BOGMBASE), Wilshire 5000 total market cap (WILL5000PRFC), nominal/real GDP (GDP, GDPC1), and median weekly real earnings (LES1252881600Q).
• IMF COFER (Currency Composition of Official Foreign Exchange Reserves) (https://imf.org): Free quarterly dataset tracking USD vs. non-USD central-bank FX reserve shares since 1995.
• U.S. Treasury Fiscal Data & TIC (Treasury International Capital) System (https://treasury.gov and https://treasury.gov): Free APIs and tables for daily national debt, average interest rates on Treasury securities, and foreign official holdings of U.S. Treasuries.
• BIS (Bank for International Settlements) Data Portal (https://bis.org): Free global liquidity indicators, cross-border USD credit statistics, and credit-to-GDP gap series.
• DefiLlama Open API (Stablecoins & RWA TVL) (https://llama.fi and https://llama.fi): Free, unauthenticated JSON endpoints tracking tokenized Treasury/RWA TVL, stablecoin circulation, and institutional on-chain settlement volume.
• SEC EDGAR Full-Text Search & XBRL API + FFIEC CDR Bulk Call Reports (https://sec.gov and https://ffiec.gov): Free primary filings (10-K, 10-Q, 8-K, Call Reports) used to score individual banks on digital-asset custody, tokenized RWA issuance, and unrealized HTM Treasury duration losses.

Do Not

• Do not invent a directional action outside allowed_actions or "FLAT" (Invariant I1).
• Do not raise delta above the strategy cap or above 1.0 (Invariant I5).
• Do not treat high nominal stock-index returns detached from Main Street wage/capex growth as intact_reserve_anchor; classify that divergence as financialized_late_boom.
• Do not compute precise floating-point arithmetic; use the qualitative comparison tables.
• Do not cite "monetary-hegemony-cycle-yardstick" when the cap did not bind and the state is not SACRIFICIAL_LENDER_EXPOSURE.

Citation Mapping

• Hegemonic Exhaustion & Lender-of-Last-Resort Limits: Charles P. Kindleberger, The World in Depression, 1929–1939 (University of California Press, 1973). Grounding the structural strain when a dominant financial power becomes over-indebted and unable to stabilize global liquidity without debasement.
• Big Debt Crises & Reserve-Currency Transitions: Ray Dalio, Principles for Dealing with the Changing World Order: Why Nations Succeed and Fail (Avid Reader Press, 2021). Formalizing the multi-century sequence of debt monetization, currency debasement, internal/external order upheaval, and incumbent-to-challenger reserve transition.
• Systemic Cycles of Accumulation & Financialization: Giovanni Arrighi, The Long Twentieth Century: Money, Power, and the Origins of Our Times (Verso, 1994). Anchoring the late-hegemonic shift from material production to financial-products bull markets prior to structural regime handover.
• Petrodollar & Treasury-Bill Recycling Architecture: Michael Hudson, Super Imperialism: The Economic Strategy of American Empire (Holt, Rinehart and Winston, 1972). Grounding the post-1971 gold-window closure, petrodollar recycling mechanism, and its contemporary unwinding.
• Dealer-Bank Balance Sheets & Collateral Hierarchies: Perry Mehrling, The New Lombard Street: How the Fed Became the Dealer of Last Resort (Princeton University Press, 2010). Grounding the survival filter separating banks adapting to new collateral/settlement rails (tokenized RWAs & digital currencies) from legacy duration-trapped lenders.
• Bounded Algedonic Authority: Stafford Beer, Brain of the Firm (1972); Ramadge and Wonham, Supervisory Control of a Class of Discrete-Event Processes (1987). Downward-only damping within JANUS invariants I1–I9.
