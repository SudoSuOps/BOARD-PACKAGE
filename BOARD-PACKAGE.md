# OpenDiabetic / LocalDiabetic — BOARD PACKAGE
*Gameday. Self-funded give-back. We own it and it's defendable.*

## Contents
1. [Diabetes Market & Market Size](sections/market.md)
2. [Lifestyle, Needs & Utility](sections/lifestyle.md)
3. [Competitive Landscape & Differentiation](sections/competitive.md)
4. [OpenDiabetic — Product & Architecture](sections/openArch.md)
5. [LocalDiabetic — Product & Market Position](sections/localArch.md)
6. [The Member Kit — tools to live a great life](sections/member-kit.md)
7. [The Synology Platform — the home appliance](sections/synology-platform.md)
8. [The Edge Box & the Right-Sized Agent](sections/edge-and-agent.md)
9. [Affiliate Partnerships & the Member Benefits Card](sections/affiliate-partnerships.md)
10. [Compute Economics & Giving Capacity](sections/computeEcon.md)
11. [Giving-Capacity & Sustainability Model](sections/underwriting.md)
12. [Legal Structure & Regulatory Positioning](sections/legal.md)
13. [Red-Team Due-Diligence Audit](RED-TEAM.md)
14. [Claude Code Build Prompt (pot of gold)](BUILD-PROMPT.md)
15. [Brand Asset Kit (+ brand/svg/ logos)](brand/BRAND-KIT.md)

---

Ledger verified: 14 receipts, chain OK. The board sections are in place. I have full ground truth. Writing the playbook now — this is my return value, so I output the memo directly.

---

# EXECUTION & IMPACT PLAYBOOK
## OpenDiabetic · LocalDiabetic · DiabeticLedger
**To:** Donovan Mackey & the Founding Friends · **Re:** How we execute the give-back seamlessly, own the category, and keep it defendable · **Doctrine:** *we are math and code — LIVE vs FRAMEWORK vs ROADMAP, never overclaim.*

---

## 1. The Hook

We are not raising money, pitching a deck, or asking anyone to trust us — we already shipped it. A Type 1 diabetic who lost toes and survived 14+ foot surgeries built, on his own hardware, a sovereign vault that nudges his phone 24/7, an on-box AI that prepped his real podiatry questions, a federated compute hive whose firewall makes a patient record physically incapable of reaching a stranger's GPU, and a public giving ledger — diabeticledger.com, **14 receipts, chain verified OK today** — that lets any donor recompute every dollar in their own browser. The compute is donated ($1M, owned, no debt, no VC). The only question left in this room is **execution**: how to put real help in real hands at scale, own the category nobody else can structurally copy, and keep it ours and defendable. This playbook is that plan.

---

## 2. Executive Summary

The thesis is simple and, uniquely, **already partially proven on real silicon**: charity burns the dollar; we plant it. A donated GPU becomes a principal-preserving endowment that earns on the compute marketplace, recycles ~50% of net into free, in-kind gives (rides, diabetic shoes, supplies, a NAS, cookbooks), and is then resold to recover principal and buy next-gen silicon. The patient never pays and is never the product — a **code-enforced firewall** guarantees their records never leave their own box and never enter the compute, which is the one thing every incumbent's business model structurally forbids them from copying.

The market is enormous and under-served *by design of the paid model*: **38.1M U.S. diabetics, 589M globally, ~252M undiagnosed worldwide**, against a **$412.9B/yr U.S. cost burden** [SOURCED: CDC; IDF 11th ed. 2025; ADA 2022]. The dollars-and-lives concentrate exactly where our give-network is built to act: **foot-care/amputation prevention** (up to 85% preventable; $33K–$52K/yr Medicare per patient), **insulin/medication adherence** (rationing in ~1 in 6 insulin users), and the **cost/access barriers** (transportation, food insecurity) that break the chain of care.

What we are asking the board to adopt: **(a)** the legal structure that keeps it theirs and deductible — a **501(c)(3) parent + taxable LLC subsidiary**; **(b)** a **phased rollout** that launches a real first-user cohort and the give-network without friction; **(c)** the **market-position strategy** that makes "the defendable, sovereign, free-to-patient diabetic platform" uncopyable; and **(d)** **honesty discipline** — we retire two undefendable headline claims now ("$10/mo per $100" and "20×") and lead with the number that survives any audit: **~660 people served per year, in perpetuity, from the seed fleet, every give proven on a public ledger.**

---

## 3. What's Proven Today — Lead With Credibility

This is not a deck. The following runs on real hardware right now. *(Honesty tags: LIVE / FRAMEWORK / ROADMAP.)*

**The Vault + the Nudge to iPhone, 24/7, on a sovereign domain — LIVE.** A 15-folder records system and a stdlib-only "Nudge" reminder engine run on a Synology DS1525+ via cron, pushing dosing/foot-check/appointment/supply reminders to the founder's iPhone 24/7 over **his own** Cloudflare Tunnel to **ntfy.opendiabetic.com** (his domain, no health vendor in the path), plus Resend email, plus an **ack + family-escalation safety net** — "if you go dark, someone gets told." Every action mints a receipt; only generic, non-PHI data ever leaves the box.

**The Hive + the Edge Worker — LIVE.** A node registry and **hash-chained compute-receipt ledger** (`odc.py`/`odc_server.py`), a proven **worker contract** (register → heartbeat → lease → complete), and a dedicated **Jetson Orin Nano edge worker (sigedge)** leasing non-PHI jobs autonomously via systemd and returning tamper-evident receipts. **The firewall is enforced in code, not policy:** data refs must be `open:`/`synthetic:`/`model:`; PHI markers are refused with a 403; every receipt carries `phi_touched: false`; mutate one receipt and the chain breaks.

**HAT-2 on-box AI — LIVE.** An open model on the Jetson (ollama, LFM2.5-8B) organizes the vault **on-box** — it has already prepped the founder's real podiatry-appointment questions — and **never calls the hive; PHI never leaves the premises.** Proof you can have a genuinely useful AI helper that is sovereign by construction.

**diabeticledger.com — LIVE.** A public, hash-chained giving ledger (donation → asset → income → give → job), deployed on Cloudflare Pages, that **recomputes every SHA-256 link in the visitor's own browser via Web Crypto.** Ground-truth check run for this memo: **`dl.py verify` → OK: 14 receipts; chain_ok: true.** No PHI ever appears — recipients are first-name or role only. This is the anti-rug-pull, shipped.

**The seed — DONE.** Founder has **donated $1M in RTX 6000-class compute** (~140 cards / 8 rigs) — the income/fine-tune backbone, recorded on the ledger as the genesis asset.

*Honestly behind (the board should hear it):* no clinical-outcomes evidence base, no payer distribution, no device installed base, no research-funding scale. Our edge is not scale — it is **structure**. Most of what is LIVE runs on the founder's own box, for the founder, who is the user.

---

## 4. The Seamless Execution Plan (Phased Rollout)

The discipline: **never launch a give we can't ledger, never ship health copy that crosses the FDA claims line, never let a patient record touch the network.** Each phase has an entry gate and a ledger-provable exit.

**Phase 0 — Foundation & Bridge (Months 0–2).**
- Stand up the **fiscal-sponsor bridge** (a Model A/C 501(c)(3)) so gifts are deductible *immediately* while the 1023 is pending; **pledge/escrow the $1M gift** so it isn't stranded; confirm deduction timing with the CPA before year-end.
- File **Form 1023**; form the **taxable LLC subsidiary**; adopt **conflict-of-interest** and **claims-review** policies (the claims policy *is* our FDA control).
- Productize the two roadmap surfaces that unblock everyone else: the **donor-intake portal (opendiabetic.com)** and the **consumer node-onboarding wrapper** ("plug in your rig, click here, you're a node").

**Phase 1 — First Real User Cohort (Months 2–4).** Move from N=1 (the founder) to a **design-partner cohort of ~10–25 diabetics** sourced from the founder's network and a local clinic *relationship that stays patient-direct* (never a HIPAA business-associate contract). Ship each a **~$250 edge box + NAS vault + Nudge + HAT-2**. Harden the **Home Vault records UI** and **family/helper portal** (FRAMEWORK today) against real users. Exit gate: every onboarding minted as a ledger receipt; zero PHI crossings.

**Phase 2 — Stand Up the Give-Network (Months 3–6).** Operationalize the **care-pack request flow** (ROADMAP → LIVE): patient requests a ride / shoes / supplies / NAS / cookbook → routed to **vendors who fulfill in-kind** → **paid micro-job** dispatched (Joe sets up Mary's NAS, $50) → every step a `give`/`job` receipt. Sign the first **in-kind vendor partners** (therapeutic-shoe supplier, NEMT/rideshare for clinic transport, NAS distributor). This is where the **49–85% amputation-prevention** leverage gets delivered — getting the patient to the annual podiatry + primary visit.

**Phase 3 — Federated Node & Donor Onboarding (Months 4–9).** Open the donor portal: cash, compute, or device. Onboard **federated donor-hosted rigs** through the LIVE register→lease rails — the firewall is what makes a stranger's living-room GPU safe (it only ever sees open/non-PHI work). Scope federation honestly as **reach + community + jobs**, not the yield engine (donor consumer cards net thin).

**Phase 4 — Marketplace Billing & Sustaining Revenue (Months 6–12).** Wire the **business edge-pack / compute-for-a-fee** billing (FRAMEWORK today — the worker contract and node registry are LIVE; automated billing is the gap). This is the swing factor between the base and upside give-funding case. The paying side funds the free side.

**The org/ops to run it (lean by design — federated, not warehoused):** a small core — Executive Director, a part-time CFO/CPA for 990/990-T + appraisal, a field-ops coordinator dispatching paid micro-jobs, and a marketing/claims sign-off owner (the FDA control). No datacenter, no building, no salaried field army — **community labor and donor-hosted infrastructure are the org chart.**

---

## 5. Market-Position Strategy — Own the Category

**The category line we own: "the defendable, sovereign, free-to-patient diabetic platform."** Every incumbent is structurally forced into at least one fatal compromise; we are architected so none are possible, **and the architecture is enforced in code, not asserted in a policy memo.** That is what makes the position uncopyable.

| Incumbent class | Their structural lock-in | Our cut |
|---|---|---|
| **Digital chronic-care** (Teladoc/Livongo, Omada, Virta) | Patient isn't the customer; coverage dies when the employer/plan leaves; data centralization *is* the business model | An **owned** vault that nothing can cancel; records never leave the box |
| **CGM/devices** (Dexcom, Abbott) | A sensor doesn't book the podiatry visit, buy the shoes, or get the patient to dialysis; data uploads to vendor cloud by default | The CGM is an *input* to a vault the patient owns; HAT-2 makes it intelligent **on-box** |
| **Apps** (mySugr→Roche, One Drop→LifeScan) | The exit thesis *is* the weakness — the user's data is the acquisition rationale | We are **structurally unsellable**: records never leave the box, so there is no data asset to sell |
| **Big nonprofits** (ADA, Breakthrough T1D) | The charity dollar burns once; trust is asserted via an annual report; largest ADA line is **$52M of *Information*** [SOURCED: thejdca.org], not a ride to dialysis | Principal-preserving endowment + **material gives** + a chain donors verify themselves |

**The narrative that makes it uncopyable — three words an incumbent cannot say:**
1. **"Your records never leave your box."** (mySugr/Livongo's value *depends* on the opposite.)
2. **"Free forever, funded by a compute endowment — not your employer's contract, not a burn-once grant."**
3. **"Don't trust us — recompute the chain in your own browser."** (ADA asks you to trust a report.)

**The moat is the founder + the firewall.** A top-1% national CRE broker (~$8B closed) who is himself the Type 1 patient, building from his own scars — lived experience plus deal-and-capital discipline — paired with an invariant that no centralized competitor can adopt without dismantling their own P&L.

---

## 6. Big, Impactful Moves (Think Big, Not Timid)

Five flagship plays that put real help in real hands at scale and define the brand:

**MOVE 1 — "Feet First": the amputation-prevention flagship.** Aim the give-network at the single highest-stakes, highest-cost complication. **Free diabetic shoes + free rides to the annual podiatry visit + on-box HAT-2 foot-photo triage + daily self-exam nudges**, bundled as one "Feet First" care-pack. The evidence: preventive foot care cuts amputations 49–85%; a single annual primary + podiatry visit cuts high-level amputation risk up to **66% over 6 years** [SOURCED: PMC9748709; ScienceDirect]. This is where we save the most feet and the most dollars — and it's the most defensible, most photogenic give-back story we have.

**MOVE 2 — "End the Ration": the insulin/supply-gap flagship.** 17% of insulin users ration; ~1 in 4 at the Yale center [SOURCED: Diabetes Care 2025; Yale 2024]. Route donated/subsidized supplies with **predictive reorder nudges that flag a low supply *before* a skipped dose**, every fulfillment a ledger receipt. The brand line: *we don't lecture about adherence — we remove the cost trigger and prove it.*

**MOVE 3 — "1,000 Sovereign Vaults": the scale flagship.** A public, ledger-tracked campaign to put **1,000 free home vaults + edge boxes** in diabetics' hands in Year 1 — each one a NAS give + a paid local setup job (Mary's NAS, Joe's $50). The counter sits on diabeticledger.com, browser-verifiable. One number, one chain, the whole give-back made watchable.

**MOVE 4 — "Watch Your Dollar": the trust flagship.** Make the browser-verified ledger the marketing centerpiece, not a footnote. A donor follows **their own dollar** end-to-end: *this $100 → that GPU → earned income → bought Mary's NAS → paid Joe.* No other give-back outfit can offer this. It is the anti-rug-pull as a growth engine.

**MOVE 5 — "Open the Hive": the federation + jobs flagship.** Recruit donors to host rigs at home and neighbors to earn paid setup work — a national datacenter's worth of compute with **no building and no record ever leaving a home**, plus real jobs in the community. The firewall is the headline that makes "compute in a stranger's living room" trustworthy.

---

## 7. Ownership & Legal Structure — Keep It Theirs, Keep It Defendable

**The decision in one line (per counsel):** Form a **501(c)(3) public charity as the parent** housing both LocalDiabetic and OpenDiabetic mission activities, and drop the **commercial compute-marketplace revenue into a wholly-owned taxable LLC subsidiary.** *The charity is the hive's brain; the LLC is the cash register.*

**Why this and nothing else:**
- It makes the **$1M gift and all future donor gifts tax-deductible** (L3C and B-corp give **$0** deduction — rejected as branding wrappers, not tax vehicles).
- It **quarantines UBIT.** Renting donated compute to paying businesses is the textbook UBIT trigger (not substantially related; taxed at 21%, 990-T at $1,000 gross). The volunteer-labor (§513(a)(1)) and passive-rent (§512(b)(3)) exceptions **do not reliably cover commercial compute** (GPUs are personal property + we provide substantial services), so we **don't rely on them** — we isolate the trade in a taxable sub, tax the (small) margin there, dividend net up tax-free, and **protect the parent's exemption.** Caution counsel will paper: the sub must be **genuinely separate** (own books, arm's-length contracts, no commingling).
- The **code-enforced firewall doubles as tax + regulatory containment:** because the commercial sub provably never touches PHI (`phi_touched:false`), the commercial leg is categorically out of HIPAA scope and the entity split stays clean.

**HIPAA — the strongest avoidance fact pattern available.** LocalDiabetic is a tool a person uses to organize **their own** records on **their own** box; we are **not** a provider, plan, or clearinghouse, and we do not transmit PHI in a standard transaction. **The rule the board adopts: never sign a contract that has us handle PHI for a clinic/hospital/insurer** (that makes us a business associate). Keep every relationship patient-direct. The on-box, never-leaves design must be *maintained* architecturally — the firewall guarantees it.

**FDA — a claims line, not a code line.** We hold the **General Wellness** exemption by staying organizational/educational. FDA's own *exempt* examples include software that records consumption and **alerts the user or a family member** — which maps to our nudge + family-escalation. **Board-level compliance control:** marketing sign-off on all health copy. ✅ "organize your records," "remember your appointments," "prep your questions," "never miss a refill." ❌ "diagnose," "detect," "predict your A1C," "adjust your insulin," "treat," "clinical decision support." The Nudge stays a **reminder engine, never a clinical-decision-support engine.**

**Deductibility of the hardware gift.** Title **mission-compute in the charity** to support the **related-use** argument and preserve FMV; commercial-throughput cards sit in the LLC. Gifts over $5,000 need a **qualified appraisal + Form 8283**. New 2026 OBBBA floors (0.5% AGI individual / 1% taxable-income corporate) are economically trivial on a gift this size but belong in donor materials.

**Open items before the gift closes (counsel flagged, not yet done):** (1) qualified appraisal of the donated units, (2) related-use determination, (3) state-law nonprofit + privacy pass for the operating state.

---

## 8. Risks to Seamless Execution + Mitigations

| Risk | Severity | Mitigation |
|---|---|---|
| **FDA claims drift** — one wrong sentence ("detects your danger") moves us into device territory | High | Board-level **claims sign-off** on all copy; Nudge stays a reminder engine; the line is documented in §7 |
| **HIPAA scope creep** — signing a clinic/insurer contract makes us a business associate | High | **Standing rule: no PHI-handling-for-a-provider contract**; all relationships patient-direct; firewall keeps PHI off-network |
| **UBIT / exemption creep** — commercial compute grows into the charity | High | Quarantine all marketplace revenue in the taxable LLC; annual UBIT review of the parent; keep sub genuinely separate |
| **Compute-rate collapse** — cohort median already fell >$7 → ~$2.99/GPU-hr [SOURCED: Thunder Compute]; a further halving cuts yield ~50% | High | **Budget on the haircut case (40–55% util, $0.50–$0.65/hr host)**, bank base as upside; monitor host rates quarterly; **resale recovers principal, earnings fund gives** (never amortize the card from earnings) |
| **Over-claiming in materials** — "$10/mo per $100" and "20×" don't survive diligence | Medium | **Retire both now**; lead with "principal-preserving, perpetually-recycling giving — ~660 people served/yr from the seed, ledger-proven" |
| **Federation mis-scoped as a yield engine** — donor consumer cards net thin | Medium | Scope federation as **reach + community + jobs**; underwrite the endowment on the owned datacenter fleet only |
| **Key-person concentration** — founder is the user, the face, and the seed | Medium | Document the system (it's stdlib + ledgered, not tribal); build the design-partner cohort to de-risk N=1; recruit an ED |
| **Vendor/give fulfillment fails to scale** | Medium | Federated in-kind model (vendors fulfill, we route); start with 2–3 anchor vendors; every give ledgered so gaps are visible |

---

## 9. 12-Month Roadmap with Impact Milestones

*Impact figures are the conservative-to-base, audit-ready numbers — the seed fleet alone, principal preserved. Lead externally with these, not the upside.*

| Quarter | Execution milestone | Impact milestone (ledger-proven) |
|---|---|---|
| **Q1 (M0–3)** | Fiscal-sponsor bridge live; $1M gift escrowed; 1023 filed; LLC formed; claims/COI policies adopted; donor-intake + node-onboarding portals shipped | First **design-partner cohort onboarded (~10–25 patients)**; zero PHI crossings; every onboarding a receipt |
| **Q2 (M3–6)** | Give-network operational (care-pack request → vendor → paid micro-job); first 2–3 in-kind vendors signed; "Feet First" + "End the Ration" flagships launched | **~150–200 people served; first ~50–80 paid micro-jobs; first foot-care/shoe + supply gives delivered** |
| **Q3 (M6–9)** | Federated donor-rig onboarding open; marketplace/business edge-pack billing wired; "1,000 Sovereign Vaults" counter live | **~350–450 cumulative served; ~150 paid jobs; first federated donor rigs online; "Watch Your Dollar" donor journeys live** |
| **Q4 (M9–12)** | Sustaining-revenue legs (rental + edge-packs + resale) all flowing; annual UBIT review; first 990/990-T cycle | **~660 people served (base case); ~175–330 paid jobs created; ~$165K+ recycled into gives; principal 100% preserved; chain publicly verifiable** |

**Year-1 headline impact (base case, seed fleet, in perpetuity thereafter):** **~660 diabetics served · ~175–330 community jobs created · ~$165K recycled into material gives · $0 of principal spent · every dollar verifiable in a browser.** Conservative downside still sustains **~350 people/yr + ~175 jobs/yr, forever** — the model gives *less* in the downside, never *nothing*.

---

**The win condition, restated:** *We own it and it's defendable.* It is owned through the 501(c)(3)/LLC structure and the donated principal; it is defendable through the firewall enforced in code, the browser-verified ledger, the claims discipline, and the honesty doctrine. The hive is the engine, the healers are the hand on the shoulder, the ledger is the proof — and most of it is already running on real hardware. The job now is execution.

*OpenDiabetic is the hive · LocalDiabetic is the healers · DiabeticLedger is the proof.*

---

**Live ground-truth verification run for this memo (2026-06-20):** `python3 /home/swarm/Desktop/projects/diabeticledger/ledger/dl.py verify` → **OK: 14 receipts**; `chain_ok: true`. Board sections synthesized: MARKET, LIFESTYLE, COMPETITIVE, LEGAL, COMPUTEECON, OPENARCH, LOCALARCH, UNDERWRITING. Source artifacts: `/home/swarm/Desktop/projects/diabeticledger/`, `/home/swarm/Desktop/projects/opendiabetic-compute/`, `/home/swarm/Desktop/projects/localdiabetic/`, `/home/swarm/Desktop/projects/diabetic-supply-shop/`, `/home/swarm/Desktop/projects/opendiabetic-board/sections/`.
