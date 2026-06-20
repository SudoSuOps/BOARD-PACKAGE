# Compute Economics & Giving Capacity

I now have a complete, sourced picture. Writing the board section.

---

# Compute Economics & Endowment Viability

**Prepared for: Board of Directors, OpenDiabetic**
**Standard: "We are math and code." Every hard number is cited or labeled as an estimate with its reasoning. Nothing is fabricated.**

---

## 1. Executive Finding

The self-funding compute-endowment thesis is **directionally sound but sensitive to two variables that the board must own honestly: utilization and the host's revenue share.** At realistic, independently-reported marketplace numbers, a donated GPU is a genuine income-producing asset that can preserve principal and throw off recyclable yield for ~3–5 years — meaningfully out-giving the traditional charity pass-through *over the asset's life*. But the headline "$10/mo per $100 donated" framing in our materials is a **conservative floor, not the expected case**, and the real economics depend on the *class* of card donated. The founder's $1M donation is in **RTX 6000 / RTX PRO 6000-class datacenter cards**, which is the right call — those rent at far higher utilization and price than consumer cards, and that is what makes the model real.

**Bottom line for the board:** The model works on the datacenter-class cards we actually have. It is *marginal-to-negative* on low-end consumer cards at honest utilization. Underwrite the endowment on the former; treat the latter (federated home rigs) as a community/jobs program, not a yield engine.

---

## 2. Current Market Rates (Sourced, June 2026)

### Rental income — what a GPU *earns* (host side)

The number that matters is **host payout**, which sits *below* the advertised rental rate. Vast.ai states live GPU prices are "typically about 25% above what hosts earn" [SOURCED: Vast.ai, "How Much Money Can You Earn Renting Out Your GPU"].

| GPU | Advertised rental (renter pays) | Host earns (~hr) | Source |
|---|---|---|---|
| RTX 4090 (24GB) | $0.34–$0.40/hr community floor; up to $1.60+/hr | ~$0.27–$0.48/hr | [SOURCED: Vast.ai pricing; SynpixCloud; gpuperhour.com] |
| RTX 5090 (32GB) | ~$0.99/hr on-demand (RunPod) | $0.30–$0.60/GPU-hr | [SOURCED: SynpixCloud; Vast.ai earnings article] |
| RTX 6000 Ada (48GB) | $0.79 market median, range $0.38–$0.89/hr | ~$0.60–$0.71/hr | [SOURCED: getdeploying; Thunder Compute] |
| A100 80GB | $0.67–$0.79/hr | ~$0.50–$0.63/hr | [SOURCED: Vast.ai/RunPod via IntuitionLabs] |
| H100 80GB | $1.49–$1.99/hr (marketplace) | ~$1.20–$1.60/hr | [SOURCED: IntuitionLabs; Spheron] |

Market context: the cohort median GPU price has fallen to ~$2.99/GPU-hr from >$7 in early 2024 — **rental yields are compressing, and the board should assume continued downward price pressure** [SOURCED: Thunder Compute market trends].

### Realistic utilization — the load-bearing variable

This is where most "passive GPU income" pitches lie, and we will not. Independently reported real-host figures:

- RTX 4090 at **35–50% utilization nets ~$400–$900/month after electricity**; one verified host runs **~42% utilization → ~$340/month** [SOURCED: passiveyieldlab.com / EarnifyHub aggregation].
- A 4×RTX 5090 rig at **80% utilization → $700–$1,400/month** (i.e., ~$175–$350/card/month, and 80% is an *optimistic* datacenter-grade figure) [SOURCED: Vast.ai earnings article].
- **"Verified" status is the difference between getting jobs and sitting idle"** — unverified consumer cards mostly idle [SOURCED: EarnifyHub]. **For utilization under ~60%, renting is cheaper than buying** — i.e., below that line the *owner* is subsidizing the renter [SOURCED: EarnifyHub].

[ESTIMATE: I underwrite **40% utilization for consumer cards and 55–65% for verified datacenter-class cards (RTX 6000 / A100 / H100)**, because datacenter cards have structurally higher and steadier demand than consumer cards — confirmed by every source noting consumer-card demand is lower.]

### Costs

- **Power:** RTX 6000 Ada TDP = 300W [SOURCED: Spheron]. U.S. avg residential electricity ≈ **17.65–18¢/kWh** in 2026 [SOURCED: EIA; chooseenergy.com]. At 300W continuous, full-month power ≈ 300W × 720h × $0.18 = **~$39/month** [ESTIMATE: arithmetic from sourced inputs]. In a federated home-host model the **donor pays the power**, removing this from our P&L (but it is a real cost to *them* — see §6).
- **Hardware acquisition (replacement cost):** RTX 6000 Ada 48GB ≈ **$7,000–$7,089** retail [SOURCED: gpucost.org; PNY/eBay listing].
- **Depreciation/resale:** [ESTIMATE: professional 48GB workstation cards hold value better than consumer cards; assume **~50% residual after 3 years, ~25–30% after 5 years**, based on the general pattern that prior-gen datacenter cards retain a meaningful secondary-market floor while newer silicon launches. This is an estimate, not a sourced figure — the board should treat resale as upside, not underwriting.]

---

## 3. The Endowment Yield Model (per the cards we actually own)

The founder donated **$1M in RTX 6000-class compute** ≈ **~140 cards** at ~$7,000 each [ESTIMATE: $1M ÷ $7,089].

**Per-card annual model, RTX 6000 Ada, 55% utilization, host-side pricing:**

- Gross: $0.65/hr (host) × 8,760 hr × 55% = **~$3,131/yr/card** [ESTIMATE: arithmetic on sourced rate + estimated utilization]
- Less power (if we pay): –$39/mo × 12 ≈ –$468/yr
- Less marketplace/ops overhead [ESTIMATE: ~10%]: –~$313
- **Net ≈ $2,350/yr/card**, or **~$196/month/card**

Against a **$7,089 asset**, that is **~33% gross annual yield on hardware value** [ESTIMATE]. Even haircutting hard — drop utilization to 40% and price to $0.50/hr host — net lands at **~$1,250/yr/card (~$104/mo)**, still **~18% on asset value**.

**Reconciling to our public "$10/mo per $100" claim:** That figure implies ~$120/yr per $100, i.e., a ~120% annual return — which is **not** what a $7,000 card returns; it appears to describe a much cheaper consumer-card unit donation or is mislabeled. **Recommendation: the board should retire or restate the "$10/mo per $100" line.** The defensible, sourced claim is: *"A donated professional GPU nets roughly $1,250–$2,350/year for 3–5 years, of which ~50% is recycled into free gives while principal is preserved."* That is still a powerful, honest claim.

---

## 4. Endowment vs. Traditional Charity Pass-Through

**Traditional charity:** 70–85% of a donation reaches programs in *good* charities; 15–30% is overhead; best-in-class hit 99–100% [SOURCED: Howard-Fensterman / MoneyMinder / Forbes rankings]. **Critically, the dollar is spent once and gone.** A $100 gift delivers ~$75–$85 of program value, then zero.

**OpenDiabetic endowment:** The $7,089 card is **not consumed**. Over a 5-year life at the haircut case (~$1,250/yr net), it produces **~$6,250 of yield**, of which **~50% (~$3,125) recycles into free gives** while the **principal is preserved** and the card is then resold/recycled to next-gen.

**Giving-per-dollar comparison (5-year horizon, per $7,089 donated):**

| Model | Program value delivered | Principal status |
|---|---|---|
| Traditional charity | ~$5,300–$6,000 (75–85%), **one-time** | Gone |
| OpenDiabetic (haircut case) | **~$3,125 in gives over 5yr + the card still exists** + principal redeployed | Preserved |
| OpenDiabetic (base case, $2,350/yr net, 50% recycle) | **~$5,875 in gives over 5yr** + card + principal | Preserved |

**Honest read of the "~20x" claim:** The 20x figure does **not** hold on a single 5-year cycle — base case is roughly *par to ~1.1x* against a good charity's first-pass, with the decisive advantage being **principal preservation and perpetual recycling**. The 20x only emerges over *multiple decades / multiple hardware generations* where the same endowment dollar gives again and again while charity's dollar gave once. **Recommendation: reframe as "principal-preserving, perpetually-recycling giving" rather than a 20x multiplier**, which is the truthful and still-compelling claim.

---

## 5. Break-Even Stress Test

For an RTX 6000 Ada card to **cover its own power + ops** (the floor below which it loses money for the host): power $468/yr + ops needs ~$520/yr revenue → at $0.60/hr host, that's **~8.2% utilization** [ESTIMATE: arithmetic]. **Trivially clears.**

For the card to **fully amortize itself over 5 years AND fund 50% gives** (i.e., return its $7,089 cost in net-after-give over 5yr): needs ~$2,836/yr net → ~$3,824/yr gross at $0.60/hr → **~73% utilization** [ESTIMATE]. **This is the demanding bar** and is above realistic consumer-card utilization but plausible for verified datacenter cards in tight-supply windows.

**Sensitivity:** The model is robust on the *funding-gives* test (clears at modest utilization) and tight on the *full-amortization-plus-gives* test (needs high, sustained utilization). The board should plan for **gives funded, principal preserved via resale rather than via earnings amortization** — i.e., resale recovers principal, earnings fund gives. That is the structurally correct framing.

**Price-collapse risk:** With cohort median already down from >$7 to ~$2.99/hr [SOURCED: Thunder Compute], a further halving of host rates would push consumer cards underwater and cut datacenter-card yield ~50%. **This is the single largest threat to the thesis** and must be monitored quarterly.

---

## 6. Is the Federated Home-Hosted Model Economically Real?

**Partially — and only if honestly scoped.**

- **The firewall makes it safe** (donor rigs only ever see open/synthetic/model work; PHI never crosses; tamper-evident receipts confirm `phi_touched:false`). This is a genuine, built differentiator [GROUND TRUTH: live in odc.py / odc_server.py].
- **Economically, the donor absorbs power and hardware risk**, which is exactly why it works for *us* — but it means the donor's personal P&L on a consumer card at 40% utilization (~$340/mo gross, minus their own ~$30–40/mo power) is thin [SOURCED: 4090 host figures]. **Federated home hosting is best positioned as a community/jobs/mission program, not as the yield engine.**
- **The yield engine is the founder's datacenter-class fleet**, where verified utilization and per-hour rates are 2–3x consumer cards.
- **The jobs claim is real and valuable** (paid volunteers setting up donor NAS/rigs) but is a *cost center funded by* the paying-business compute side — the cross-subsidy logic ("paying side funds the free side") is sound and matches how the marketplace actually clears.

**Verdict:** The federation is real as a *trust-and-distribution mechanism*. The *endowment yield* is real on datacenter cards. Do not conflate the two in board materials.

---

## 7. Recommendations to the Board

1. **Underwrite the endowment on the datacenter-class fleet we own** ($1M RTX 6000-class), not on consumer home rigs.
2. **Restate two public claims** to survive diligence: drop/correct "$10/mo per $100"; reframe "20x" as "principal-preserving, perpetually-recycling giving."
3. **Treat resale as the principal-recovery mechanism and earnings as the give-funding mechanism** — separate the two in the model.
4. **Monitor host rental rates quarterly**; build the budget on the haircut case (40–55% util, $0.50–$0.65/hr host), bank the base case as upside.
5. **Position federated home-hosting as community/jobs/mission**, with any donor yield framed honestly as modest.

---

## Sources

- [Vast.ai — RTX 4090 pricing](https://vast.ai/pricing/gpu/RTX-4090)
- [Vast.ai — How Much Money Can You Earn Renting Out Your GPU](https://vast.ai/article/how-much-money-can-you-earn-renting-out-your-gpu-on-vast-ai)
- [Vast.ai — GPU Hosting Earnings Calculator](https://vast.ai/hosting/calculator)
- [SynpixCloud — RTX 4090 / RTX 5090 cloud rental pricing 2026](https://www.synpixcloud.com/blog/rtx-4090-cloud-rental-worth-it)
- [gpuperhour.com — RTX 4090 rates](https://gpuperhour.com/rent/rtx-4090)
- [getdeploying — RTX 6000 Ada cloud pricing](https://getdeploying.com/gpus/nvidia-rtx-6000-ada)
- [Thunder Compute — RTX PRO 6000 pricing & market trends (June 2026)](https://www.thundercompute.com/blog/nvidia-rtx-pro-6000-pricing)
- [Thunder Compute — AI GPU Rental Market Trends June 2026](https://www.thundercompute.com/blog/ai-gpu-rental-market-trends)
- [Spheron — RTX 6000 Ada specs & cloud pricing; GPU Cloud Pricing 2026](https://www.spheron.network/blog/nvidia-rtx-6000-ada-generation-guide/)
- [IntuitionLabs — H100 rental prices across 15+ providers](https://intuitionlabs.ai/articles/h100-rental-prices-cloud-comparison)
- [gpucost.org — RTX 6000 Ada price & specs / buy vs rent](https://gpucost.org/gpu/rtx-6000-ada)
- [PNY/eBay — RTX 6000 Ada 48GB retail listing](https://www.ebay.com/p/6058201433)
- [EarnifyHub — Make money renting out your GPU 2026 (utilization, verification)](https://earnifyhub.com/learning-guides/make-money-renting-out-gpu-2026)
- [Passive Yield Lab — Cloud GPU rental real earnings 2026](https://passiveyieldlab.com/blog/cloud-gpu-rental-passive-income-2026/)
- [Howard-Fensterman — Nonprofit overhead explained](https://howard-fensterman-charities.com/what-percentage-of-your-donation-goes-to-the-cause-nonprofit-overhead-explained/)
- [MoneyMinder — Best nonprofits by charitable commitment](https://moneyminder.com/blog/25-best-nonprofits-to-donate-to/)
- [EIA — Electricity Monthly Update / residential rates 2026](https://www.eia.gov/electricity/monthly/update/end-use.php)
- [Choose Energy — Electricity rates by state June 2026](https://www.chooseenergy.com/electricity-rates-by-state/)
