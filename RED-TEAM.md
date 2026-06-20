# Red-Team Due-Diligence Audit

*A skeptic ripped the package before the room could; the board memo applied the key fixes.*

---

I have full ground truth. The firewall is real in code. The ledger math reconciles internally, but the seed-fleet income figure ($8,400 in "month 1" from one research lab) is the load-bearing problem that contradicts the entire underwriting section. I have everything I need to write the adversarial audit.

---

# RED-TEAM AUDIT: EXECUTION & IMPACT PLAYBOOK
**Auditor verdict before DonnyMack walks in: the firewall, ledger chain, and entity logic are genuinely strong and will survive scrutiny. But there are FOUR things in here that a sharp friend-with-a-checkbook will catch in the first ten minutes, and at least one of them directly contradicts your own ledger. Fix these or the "we are math and code" brand takes the hit — from your own numbers.**

Ground truth I verified myself (not taking the memo's word):
- `dl.py verify` → **OK: 14 receipts, chain_ok: true**. Confirmed.
- Ledger totals: donated $1,002,750 · earned $8,820 · given $680 · jobs $50. Internally reconciles.
- Firewall (`odc.py` lines 54–114): real. `ALLOWED_DATA_PREFIXES`, PHI marker scan, `assert_non_phi()` raises on a hit. **This is the one claim that is exactly as advertised.**

---

## A. THE CONTRADICTION THAT SINKS THE ROOM (fix first)

**Your own ledger blows up your own underwriting.** This is the single most dangerous item because it's self-inflicted and a numerate friend will find it by clicking the ledger you're handing them.

- **Ledger receipt #6** (`/ledger/ledger.json`): the seed RTX 6000 fleet earned **$8,400 in "month 1"** from one research-lab fine-tune. Annualized that's **~$100,800/yr for the whole fleet** — i.e., **~$720/yr/card across ~140 cards**.
- **UNDERWRITING §1 and COMPUTE ECON §3** underwrite the *same fleet* at **$2,350/yr/card → $329K/yr**.
- So the **public, browser-verifiable ledger shows the fleet earning roughly one-third of what the board model claims it earns.** A donor who recomputes the chain (which you're *daring* them to do — MOVE 4) lands on a number that makes the $329K/660-people headline look 3× too rich.

This is the "anti-rug-pull as growth engine" turning into the rug. **Either** the $8,400 is a real single data point and the underwriting is optimistic, **or** the ledger is seeded with illustrative numbers — in which case the ledger is not "ground truth," it's a demo, and calling it "14 receipts, chain verified, every dollar real" is the overclaim. You cannot have it both ways. Pick one and reconcile before the meeting.

## B. OVERCLAIMS — "BUILT" vs "RUNNING FOR REAL" (LIVE tags that don't hold)

The doctrine is "never overclaim." These cross the line:

1. **"Every action mints a receipt" / "every onboarding minted as a ledger receipt"** (§3, §4 Phase 1). **FALSE as stated.** `localdiabetic/14-receipts/` contains **only a README — zero actual receipts.** The receipt-minting on the *LocalDiabetic* side is FRAMEWORK, not LIVE. The 14 receipts that exist are all on the *giving* ledger (diabeticledger), and they are hand-authored seed records (donors "Frank/Grace/Anonymous," recipients "Mary/Jane/Joe's dad"), **not machine-minted from real user actions.** Tag honestly: the giving-ledger *format and chain* are LIVE; the *flow of real events into it* is ROADMAP.

2. **"~660 people served per year… from the seed fleet, every give proven on a public ledger"** (§2, §9, repeated as THE headline). The ledger proves **4 gives totaling $680 and 1 job at $50.** That's the entire give history. Leading every section with "~660/yr, ledger-proven" when the ledger shows $680 delivered is the gap between a projection and a proof. Say "**designed to sustain ~660/yr; $680 delivered and ledgered to date.**"

3. **Broken chain link — receipt #13** (`for_give: 8`). The job "set up Mary's NAS" points to **`for_give: 8`, which is an *income* record, not Mary's give (#9).** Your own showcase narrative — "*paid Joe to set up Mary's NAS*" (MOVE 3, §3) — does **not** resolve correctly in the data. `dl.py verify` only checks the hash chain, not referential integrity, so it says "OK" while a reference is wrong. **A friend who follows "their dollar" hits a dead link on the flagship example.** Fix the pointer to `9` and add a referential-integrity check to `verify`.

4. **HAT-2 model drift** (§3 vs memory). §3 says HAT-2 = "**LFM2.5-8B**" on a Jetson Orin Nano. Be certain that exact model is what's actually loaded on sigedge before printing it — a wrong model string is the kind of small false detail that makes a technical friend distrust the rest. (Verify on-box, don't assert from memory.)

5. **"$1M in RTX 6000-class compute (~140 cards / 8 rigs)"** (§3). 140 cards across 8 rigs = **17.5 cards/rig**, which is not a real machine. The ledger says "RTX 6000 fleet (8 rigs)." Either it's ~8 rigs (then it's nowhere near 140 cards) or it's ~140 cards (then it's far more than 8 rigs). **The card count and the rig count are mutually inconsistent** and a hardware person will catch it instantly. Pin the real number.

## C. LEGAL / REGULATORY / OWNERSHIP — underweighted risks to "we own it and it's defendable"

The LEGAL section is genuinely strong (the (c)(3)+taxable-LLC, UBIT quarantine, and HIPAA/FDA framing are correct and well-sourced). Gaps that still threaten "defendable":

1. **Private benefit / the founder IS the sole beneficiary today.** §3 admits "most of what is LIVE runs on the founder's own box, for the founder, who is the user." A 501(c)(3) cannot operate for the **private benefit of an insider.** Donovan donating $1M of hardware and then being the #1 recipient of the charity's services is a **private-benefit / inurement optic** the IRS and any diligent friend will flag. Mitigation isn't in the memo: the founder must be served as *one of a class* (the design-partner cohort), documented, and ideally **recused from receiving charity-funded gives** once it's operational. **Add this; it's a real 1023 risk.**

2. **The $1M deduction is asserted, not secured.** LEGAL §6 itself flags related-use + qualified appraisal as *open items*. But the EXECUTION memo §1/§2/§3 repeatedly states "**donated $1M**, no debt, no VC" as settled fact and as the emotional hook. If the appraisal comes in below $1M (used GPUs in a falling market — COMPUTE ECON says cohort prices fell from >$7 to $2.99/hr; resale values are collapsing), the headline number shrinks **and** the deduction with it. **Stop printing "$1M" as a closed fact until the appraisal lands.** Say "~$1M at acquisition; appraisal pending."

3. **UBIT $1,000 threshold is already tripped — today.** Ledger receipts #6/#8 show **$8,700 of commercial compute income** ($8,400 research lab + $300 law firm) earned **before the taxable LLC exists.** That income, earned in the founder's hands / pre-structure, is **unrelated-business income with no subsidiary to quarantine it** and no entity to file the 990-T. The memo treats UBIT as a future-state design problem; the ledger says the trade is **already running**. Phase 0 "form the LLC" needs to be **Phase -1, retroactive to first commercial dollar**, or the first 990-T is already a cleanup exercise.

4. **"Joe gets paid to set up Mary's NAS" is unmanaged worker-classification + liability risk.** Paid micro-jobs dispatched to community members entering **elderly diabetics' homes** (Mary is 75, per the ledger) to handle their devices is: (a) a 1099/W-2 classification question, (b) a **background-check / negligent-dispatch liability** the charity now owns, (c) a data-access moment where a "helper" is one folder away from the PHI the whole firewall exists to protect. None of this is in §8's risk table. **Add: worker classification, background checks, and a helper-access boundary (the helper sets up the box but is contractually/technically walled from the vault contents).**

5. **NEMT / rides to dialysis** (MOVE 1, Phase 2) quietly puts you in **non-emergency medical transport**, a regulated, insured, liability-heavy category in most states. "Route to a rideshare vendor" doesn't fully offload it if you're the one arranging medical transport for a patient who then gets hurt. Flag and insure, or stay strictly in-kind gift-card form.

## D. MARKET / IMPACT NUMBERS STATED AS FACT WITHOUT CLEAN SOURCING

The MARKET section is well-sourced. The problems are in the EXECUTION memo where sourced numbers get **bent into impact claims**:

1. **"up to 85% preventable" / "preventive foot care cuts amputations 49–85%" / "single annual visit cuts high-level amputation risk up to 66% over 6 years"** (§2, MOVE 1, Phase 2). These ranges are cited to "PMC9748709; ScienceDirect" but are **applied to *our* gives as if our care-pack delivers that reduction.** Delivering shoes + a ride does **not** equal the clinical-trial outcome of a managed foot-care *program*. This is the FDA/claims line bleeding into impact copy: "**preventive foot care reduces amputations up to 85% [in the literature]**" is fine; "**this is where the 49–85% amputation-prevention leverage gets delivered**" (Phase 2) implies *you* produce that number. **Soften to "aims to enable the preventive care the literature associates with…"** — and note §3 itself admits "no clinical-outcomes evidence base." You can't claim the outcome and disclaim the evidence base in the same memo.

2. **"~1 in 4 at the Yale center" ration insulin** (MOVE 2). The widely-cited Yale figure is **~1 in 4 (25%)** in a specific clinic sample; presented next to the national 17% it's used to inflate. Keep it but label it as a single-center sample, not a rate to generalize.

3. **ADA "$52M of Information"** (§5 table, COMPETITIVE). Cited to thejdca.org (a watchdog), not ADA's own 990. Fine as a directional jab, but if Breakthrough T1D / ADA people are in the founder's friend network, a contestable swipe at a peer charity sourced to a critic site is an **unforced reputational risk.** Either source it to the ADA 990 line item directly or drop the specific dollar figure.

## E. WHERE THE GIVE-BACK IS TIMID (you asked for bold — these are too small)

1. **$680 given, $8,820 earned.** The ledger shows you've recycled **7.7% of earnings into gives**, not the "~50%" the model promises. Bold move: **commit the 50% on-ledger now** — push a give receipt that brings realized gives to ~$4,400 (50% of $8,820) before the meeting, so the *demonstrated* recycle rate matches the *stated* doctrine. Right now the doctrine is aspirational and the ledger proves the gap.

2. **"~660 people/yr" is the conservative number, and you lead with it — correct for diligence, but the BOLD give-back move is being left on the table:** the founder is self-funded and explicitly *not* raising. Then **why is the give-pool capped at 50% of net?** With no investor return to service and principal recovered at resale, a self-funded give-back foundation among close friends could credibly run **70–80% of net to gives** and still preserve principal via resale. The 50/50 split is a *for-profit reinvestment* instinct in a *give-back* body. Bold = "**we recycle 75% because we have no one to pay back but the patients.**"

3. **"1,000 Sovereign Vaults" is the right size of bold — but it's ROADMAP labeled as a flagship.** Make it a **dated, ledgered, public counter starting at the real number (currently ~1–3 real vaults: the founder + cohort).** Boldness here is *starting the counter honestly at single digits in public*, not announcing 1,000.

## F. THINGS THAT WOULD EMBARRASS THE FOUNDER (specific)

1. **Handing friends a ledger you dare them to recompute, where the flagship example (#13 → income, not Mary) resolves wrong.** Highest embarrassment-per-second in the deck.
2. **The 140-cards / 8-rigs arithmetic** (17.5 cards/rig) in front of anyone technical.
3. **Leading with "$1M donated, 14 receipts, every dollar real"** when 4 of the donations and all 4 gives are **seed/demo records with placeholder donors** ("Anonymous," "Frank," "Grace") — if a friend asks "who's Grace and did she really give $500?", the honest answer undercuts "every receipt is real."
4. **"Type 1 diabetic who lost toes and survived 14+ foot surgeries"** opening (§1) — powerful and true, but pairing raw personal medical history with a charity the founder personally benefits from reinforces the private-benefit optic in C1. Keep the story; separate it cleanly from the beneficiary role.
5. **§3 prints the founder's real domain/infra** (`ntfy.opendiabetic.com`, his Cloudflare Tunnel, his iPhone). In a give-back foundation memo shared with outsiders, that's an operational-security overshare about the founder's personal health-alerting endpoint.

---

## PRIORITIZED PUNCH-LIST (fix in this order before the room)

**P0 — contradictions/false-resolves that break "math and code" (do tonight):**
1. **Reconcile ledger #6 ($8,400/mo) against the $2,350/yr-card underwriting.** Pick the real number; restate the seed-fleet yield and the "~660" headline to match the ledger. (§A)
2. **Fix receipt #13 `for_give: 8 → 9`** and add a **referential-integrity check** to `dl.py verify` so it fails on dangling links, not just hash breaks. (§B3)
3. **Resolve 140 cards vs 8 rigs.** State the one true count. (§B5)
4. **Stop stating "$1M donated" as closed fact** → "~$1M at acquisition, appraisal pending." (§C2)

**P1 — overclaims and live-tag honesty (before printing the memo):**
5. Re-tag: LocalDiabetic receipt-minting = **FRAMEWORK** (14-receipts/ is empty); giving-ledger *flow* = ROADMAP, *format/chain* = LIVE. (§B1)
6. Reword every "~660 served, ledger-proven" → "**designed for ~660/yr; $680 delivered to date.**" (§B2)
7. Verify HAT-2's actual loaded model on sigedge before printing "LFM2.5-8B." (§B4)
8. Soften all amputation/foot-care % claims from "we deliver" to "literature associates." (§D1)

**P2 — legal/risk gaps that threaten "defendable" (before the legal friend reads it):**
9. Add **private-benefit mitigation**: founder served as one of a class, recused from charity-funded gives. (§C1)
10. Move UBIT/LLC formation to **retroactive-to-first-commercial-dollar**; note the $8,700 already earned needs a 990-T home. (§C3)
11. Add to §8 risk table: **worker classification + background checks + helper-vault access boundary** for paid micro-jobs in patients' homes; **NEMT liability** for rides. (§C4, C5)

**P3 — boldness and polish:**
12. Push gives to **50% (or commit 75%) of earnings on-ledger now** so demonstrated recycle ≥ stated doctrine. (§E1, E2)
13. Re-source or drop the **ADA "$52M Information"** swipe; redact the founder's personal `ntfy`/tunnel endpoint from outside-facing copy. (§D3, F5)
14. Launch the "1,000 Vaults" counter **at the real single-digit number, publicly.** (§E3)

**The brand survives all of this if you fix it before the room. It does not survive a friend recomputing your ledger and landing on a number that's 3× under your headline, or following "your dollar" to a broken link. The firewall and the chain are real and excellent — make the *numbers on top of them* as honest as the code underneath.**

Source artifacts verified: `/home/swarm/Desktop/projects/diabeticledger/ledger.json` (records #6, #13), `/home/swarm/Desktop/projects/diabeticledger/ledger/dl.py` (verify checks hash-chain only), `/home/swarm/Desktop/projects/localdiabetic/14-receipts/` (README only, no receipts), `/home/swarm/Desktop/projects/localdiabetic/HARD-INVARIANT.md`, `/home/swarm/Desktop/projects/opendiabetic-compute/odc.py` (firewall lines 54–114, confirmed real).
