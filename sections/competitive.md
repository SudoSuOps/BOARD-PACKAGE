# Competitive Landscape & Differentiation

I have enough sourced data to write a board-grade section. Writing it now.

---

# Competitive Landscape & Differentiation

## 0. Framing: the market, the gap

Diabetes is a $412.9 billion/year direct-and-indirect cost burden in the U.S., consuming roughly 1 in 4 U.S. health-care dollars, with the average diagnosed patient incurring ~$19,736 in annual medical spend [SOURCED: ADA, *Economic Costs of Diabetes in the U.S. in 2022*]. Every incumbent below is a real business with real traction; none of them solve the problem OpenDiabetic/LocalDiabetic is built for. The entire incumbent field shares one structural fact: **the patient is never the customer, the patient's data is the asset, and "free to the patient" is always someone else's loss-leader, never a permanent endowment.** That is the seam we cut along.

A note on honesty doctrine — *we are math and code.* Where incumbent metrics are firm, they are cited. Where we describe OpenDiabetic, we label **LIVE** (running on hardware today), **FRAMEWORK** (built, designed, not yet at scale), or **ROADMAP** (intended). We do not borrow incumbent scale to flatter ours.

---

## 1. Digital Chronic-Care Platforms (Teladoc/Livongo, Omada, Virta, Vida)

**Model.** B2B2C. They sell per-member-per-month (PMPM) or outcomes-based contracts to employers and health plans, wrapping connected devices + coaching + an app around the diabetic.

| Player | Scale / traction | Who pays |
|---|---|---|
| **Teladoc / Livongo** | ~1.2M chronic-care members (Sept 2024) [SOURCED: Healthcare Dive / MobiHealthNews] | Employers & health plans |
| **Omada Health** | $190M TTM revenue (to Mar 2025); 679K members enrolled, 1M+ supported since launch; IPO'd May 2025 at ~$1.1–1.2B [SOURCED: Renaissance Capital; Healthcare Dive; TechTarget] | Employers & health plans |
| **Virta Health** | >$160M annualized revenue (Sept 2025), 80%+ YoY growth; covers 12M+ lives across ~550 employers/plans/gov [SOURCED: Virta/BusinessWire] | Employers, plans, gov |
| **Vida Health** | ~$270M raised lifetime; privately held [SOURCED: Crunchbase / MobiHealthNews] | Employers & health plans |

**Where they are genuinely strong (state this plainly to the board):**
- Real clinical results. Virta's diabetes-reversal program is priced at ~$2,808/member yr-1 and reports 90% yr-1 / 74% yr-2 retention [SOURCED: Sacra/Virta] — outcomes good enough that payers renew.
- Distribution. They are already inside the benefits stack of thousands of employers; that channel is hard to dislodge.
- Capital and clinical staff we do not have.

**Structural weakness:**
1. **The patient is the product, not the customer.** Coverage is contingent on the patient's employer or plan keeping the contract. Change jobs, lose coverage → lose the program. There is no permanent right to the service.
2. **Data centralization is the business model.** Their PHI flows *into* their cloud — that is how coaching, ML, and PMPM billing work. The patient cannot have sovereignty because sovereignty would break the model.
3. **Cost structure scales with headcount.** Coaching is human-labor-bound; margins fight gravity. Teladoc's $6.6B Livongo impairment [SOURCED: Healthcare Dive] is the cautionary tale of paying for chronic-care growth that didn't compound.
4. **GLP-1 disruption risk.** Their case-mix is shifting toward drug-adjacent programs; the durable moat is unproven.

**Our cut:** they rent the patient a service that ends when the payer leaves. We give the patient an *owned* vault (records never leave the box) and a *funded-in-perpetuity* give network — no PMPM, no employer gate, nothing to cancel.

---

## 2. CGM / Devices (Dexcom, Abbott FreeStyle Libre)

**Model.** Razor-and-blade hardware. Sell sensors (consumable) on recurring revenue, increasingly reimbursed through pharmacy/DME benefits.

| Player | Scale | Who pays |
|---|---|---|
| **Dexcom** | $4.66B revenue 2025 (+16% YoY); ~3.5M users globally; ~44.7% U.S. CGM share [SOURCED: Medical Device Network; GlobalData via Medical Device Network] | Insurers, Medicare, patients (copay) |
| **Abbott FreeStyle Libre** | ~$6.8B Diabetes Care revenue 2024; ~7M users worldwide; ~48.5% U.S. CGM share [SOURCED: Abbott investor materials via Drug Delivery Business / Fierce Biotech] | Insurers, Medicare, patients (copay) |

**Where they are strong:** These are the best businesses in the field. Hardware that materially improves outcomes, massive installed base, and a runway — only ~10M of 500M+ diabetics worldwide use CGM today [SOURCED: Abbott/Fierce Biotech]. We do not compete with them; ideally we *route around* their cost for the patient and *consume their data on-box*.

**Structural weakness (relative to our mission, not their P&L):**
1. **They are not a care system or a safety net.** A sensor doesn't book the podiatry appointment, doesn't pay for the diabetic shoes, doesn't get the patient to dialysis.
2. **Their data leaves the patient's control** — uploaded to vendor clouds and partner apps as a default of using the product.
3. **Cost is a barrier, not a gift.** Copays and coverage gaps exclude exactly the underserved population our give network targets.

**Our cut:** the CGM is an *input* to a LocalDiabetic vault the patient owns; HAT 2 (LIVE — Jetson/ollama, LFM2.5-8B) organizes that data **on-box, PHI never leaving premises.** We add the missing layer — sovereignty, on-box intelligence, and material gives (rides/shoes/supplies) — that a device vendor structurally will not build.

---

## 3. Diabetes Apps (mySugr, One Drop, Cecelia Health)

**Model.** Consumer self-management app, mostly monetized by being acquired into a strategic's funnel.

- **mySugr** — >3.5M users globally, ~half U.S.; acquired by **Roche** (reported $75–100M) and now part of Roche's diabetes-services strategy [SOURCED: DiaTribe; Healthcare Dive; TechCrunch].
- **One Drop** — AI-driven self-management + coaching; acquired into the **LifeScan (J&J-lineage)** portfolio. [ESTIMATE: positioned as a device/strategic data asset; specific acquisition terms not confirmed in current public sources — flagged for diligence rather than asserted.]
- **Cecelia Health** — virtual clinician-led coaching sold B2B to plans/pharma; smaller, services-led.

**Where they are strong:** clean consumer UX, large registered-user counts, and proven exit value *to a strategic* — which is precisely the tell.

**Structural weakness:**
1. **The exit thesis IS the weakness.** These apps' end-state is to be bought by a Roche or a J&J — i.e., to become a data on-ramp to a pharma/device cloud. The user's data is the acquisition rationale.
2. **No money flows to the patient.** Free apps monetize attention/data; they don't fund a ride to the clinic.
3. **Centralized by construction.** Cloud sync is the product.

**Our cut:** mySugr's value to Roche was its *users' data*. LocalDiabetic's invariant is the literal inverse — **records never leave the box**, so there is no data asset to sell and no acquirer-funnel incentive. We are structurally unsellable in the way they are sellable, by design. That is the anti-rug-pull, enforced in code.

---

## 4. Big Nonprofits (ADA, Breakthrough T1D / JDRF)

**Model.** Donation-funded research + advocacy + information. Donors give; the org spends annually.

| Org | FY24 revenue | Research grants FY24 | Largest spend |
|---|---|---|---|
| **American Diabetes Association** | $157M (+8% YoY) [SOURCED: thejdca.org / ADA 990] | $25M (~16%) [SOURCED: thejdca.org] | **Information: $52M (33%)** |
| **Breakthrough T1D (JDRF)** | $262M (+17%, highest since 2001) [SOURCED: thejdca.org] | $104M (40%) [SOURCED: thejdca.org] | Research grants |

**Where they are strong:** brand, lobbying weight, decades of research funding, and — for Breakthrough T1D — genuinely large research deployment ($104M in one year). We are not a research foundation and should not pretend to be one.

**Structural weakness — and this is the heart of our differentiation:**
1. **The charity dollar burns once.** A donated $100 is spent and gone; next year requires a fresh $100. There is no principal, no compounding.
2. **Direct patient gives are a small fraction of spend.** ADA's single largest category is *Information* at $52M/33% [SOURCED: thejdca.org] — pamphlets and programs, not a ride to dialysis or a pair of diabetic shoes in a patient's hands.
3. **Trust is asserted, not proven.** Donors take an annual report on faith; there is no per-dollar, tamper-evident public trace from "donation" to "this specific patient received this specific thing."

**Our cut — the compute endowment:** OpenDiabetic does not burn the $100. Charity spends it; **OpenDiabetic buys a GPU that earns ~$10/mo on the compute marketplace for ~5 years, recycling ~50% of net into free gives, with principal preserved and the GPU recycled to next-gen hardware** [FRAMEWORK: model designed and the ledger is LIVE; marketplace earn-rate is an operating assumption, not yet a multi-year track record]. The structural result is **~20× giving-per-dollar vs. burn-once charity** [ESTIMATE: a single donated dollar that recurs as earnings across a ~5-year asset life and recycles principal generates many multiples of a one-time grant; the 20× headline is an internal model output to be validated against realized marketplace revenue, not a measured result]. And every step — donation → hosted rig → income → give → job — is recorded on **diabeticledger.com, a LIVE public hash-chained giving ledger verified in the visitor's own browser via Web Crypto.** We don't ask donors to trust the annual report; we let them verify the chain themselves.

---

## 5. The Differentiation, Stated for the Board

Every incumbent above is structurally forced into at least one of: (a) the patient isn't the customer, (b) the patient's data is the monetized asset, or (c) the funding burns once and trust is asserted, not proven. OpenDiabetic/LocalDiabetic is architected so that **none of those are possible**, and the architecture is enforced in code, not policy.

**The firewall (LIVE).** Two halves with opposite invariants:
- **LocalDiabetic ("the healers")** — a private home vault on the patient's *own* box (Synology NAS). **Records NEVER leave the box.** Today this is a 15-folder records system + a stdlib "Nudge" reminder engine running on a DS1525+ via cron, pushing 24/7 reminders to the founder's phone over a sovereign domain (his own Cloudflare Tunnel), plus email and an ack + family-escalation safety net. Every action mints a receipt; only generic, non-PHI data ever goes off-box.
- **OpenDiabetic ("the hive")** — donated/owned compute (GPU/Jetson/NAS). **Records NEVER enter compute.** Today this is a node registry + hash-chained compute-receipt ledger (odc.py/odc_server.py), a worker contract (register→heartbeat→lease→complete), and a dedicated edge worker on a Jetson Orin Nano leasing jobs autonomously via systemd. The firewall is enforced in code: data refs must be `open:/synthetic:/model:`, PHI markers are refused, every receipt carries `phi_touched:false`, chain is tamper-evident.
- **Only models flow down; receipts flow up; PHI crosses NEVER.** This is the one thing no centralized incumbent can copy without dismantling their own business model.

**Five points of differentiation:**

1. **Data sovereignty — records never leave the box.** The inverse of mySugr/One Drop/Livongo, whose value depends on data centralization. There is no data asset to sell, lose, or be breached at scale. **(LIVE.)**

2. **Free-to-patient, funded by a compute endowment.** Not a payer-contingent loss-leader (digital chronic care) and not burn-once charity (ADA/Breakthrough T1D). A self-funding asset preserves principal and compounds. **(FRAMEWORK; ledger LIVE.)** Founder has already donated $1M in RTX 6000 compute as the seed.

3. **The give network — material help, not information.** Rides, diabetic shoes, supplies, NAS hardware, cookbooks delivered in-kind via a *federated* network: donors host their own rigs at home (we route, not warehouse), vendors fulfill in-kind. Contrast ADA's largest line being $52M of *Information* [SOURCED: thejdca.org]. The firewall is what makes distributed donor-hosting safe — donor rigs only ever see open/non-PHI work. **(FRAMEWORK.)**

4. **Edge / on-box AI.** HAT 2 is LIVE: an open model on a Jetson (ollama, LFM2.5-8B) organizes the vault on-box — it prepped the founder's real podiatry-appointment questions — and **never calls the hive.** The CGM/app incumbents send data to the cloud to get intelligence; we bring intelligence to the data. **(LIVE.)**

5. **Tamper-evident public receipts.** diabeticledger.com is a LIVE hash-chained giving ledger, verified in the visitor's browser. Where ADA and Breakthrough T1D ask donors to trust an annual report, we publish a chain anyone can independently verify. The anti-rug-pull as a ledger. **(LIVE.)**

**Where we are honestly behind (the board should hear this):** we have no clinical-outcomes evidence base (Virta does), no payer distribution (Omada/Teladoc do), no device hardware or installed base (Dexcom/Abbott do), and no research-funding scale (Breakthrough T1D deployed $104M in FY24 [SOURCED: thejdca.org]). We are pre-scale: most of what is LIVE runs on the founder's own hardware, for the founder, who is himself a Type 1 diabetic building from his own scars. Our edge is not scale — it is **structure**: an architecture that makes patient sovereignty, perpetual free funding, and provable trust the *default*, which every incumbent's business model structurally forbids.

---

## Sources

- ADA, *Economic Costs of Diabetes in the U.S. in 2022* — https://diabetesjournals.org/care/article/47/1/26/153797 ; ADA press — https://diabetes.org/newsroom/press-releases/new-american-diabetes-association-report-finds-annual-costs-diabetes-be
- Teladoc/Livongo enrollment & impairment — https://www.mobihealthnews.com/news/teladoc-health-absorbs-chronic-care-company-livongo-185b-merger ; https://www.healthcaredive.com/news/teladoc-records-66b-impairment-charge-on-livongo-acquisition-spurring-re/622793/
- Omada Health revenue/members/IPO — https://www.renaissancecapital.com/IPO-Center/News/111213 ; https://www.healthcaredive.com/news/omada-health-q2-2025-public-earnings-debut-glp1/757233/ ; https://www.techtarget.com/virtualhealthcare/news/366628698/Omada-Health-revenue-jumps-49-year-over-year-post-IPO
- Virta Health revenue/lives/pricing — https://www.businesswire.com/news/home/20250922820925/en/ ; https://sacra.com/c/virta-health/
- Vida Health funding — https://www.crunchbase.com/organization/vida-health ; https://www.mobihealthnews.com/news/vida-health-adds-110m-funding-its-chronic-condition-management-platform
- Dexcom 2025 revenue/users/share — https://www.medicaldevice-network.com/news/dexcom-reports-2025-revenue-of-4-bn-yet-2026-outlook-lags-analyst-expectations/
- Abbott FreeStyle Libre revenue/users/share — https://www.drugdeliverybusiness.com/abbott-diabetes-spurs-growth-q4-2024/ ; https://www.fiercebiotech.com/medtech/abbott-raises-financial-forecasts-after-strong-diabetes-cgm-device-sales
- mySugr users/acquisition — https://diatribe.org/diabetes-app-mysugr-passes-one-million-registered-users ; https://www.healthcaredive.com/news/roche-buys-digital-diabetes-management-platform-mysugr/446425/ ; https://techcrunch.com/2017/07/07/diabetes-platform-mysugr-exits-to-roche-for-as-much-as-100m
- ADA FY24 financials — https://www.thejdca.org/publications/report-library/archived-reports/2025-reports/ada-financial-overview-t1d-still-second-fiddle.html ; https://diabetes.org/sites/default/files/2025-10/2024-IRS-Form-990-American-Diabetes-Association-Public-Disclosure-10-24-25.pdf
- Breakthrough T1D (JDRF) FY24 financials — https://www.thejdca.org/publications/report-library/archived-reports/2025-reports/blockbuster-fundraising-year-for-breakthrough-t1d-2024-financial-overview.html ; https://www.thejdca.org/publications/report-library/archived-reports/2025-reports/breakthrough-t1d-2024-how-money-was-used.html

*Note on labeling: figures marked [SOURCED] are drawn from the cited public documents above. Figures marked [ESTIMATE] are internal model outputs with stated reasoning and must be validated against realized data before external use — specifically the ~20× giving-per-dollar headline and the One Drop/LifeScan acquisition terms, which current public sources did not confirm.*
