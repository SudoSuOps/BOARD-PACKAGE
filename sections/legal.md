# Legal Structure & Regulatory Positioning

I have enough sourced material. Here is the board memo.

---

# Legal Structure & Regulatory Positioning — OpenDiabetic / LocalDiabetic

**To:** Board of Directors
**From:** Counsel (Nonprofit / Health-Tech)
**Re:** Recommended entity structure, UBIT containment, HIPAA / FDA positioning, and donation deductibility
**Honesty note:** This memo distinguishes what is **LIVE** (built on hardware today), what is **FRAMEWORK** (a legal position we can defend), and what is **ROADMAP** (not yet done). Every hard number is cited or flagged as an estimate. Where the law is genuinely unsettled, I say so.

---

## 1. The decision in one paragraph

Form a **§501(c)(3) public charity as the parent** ("Defendable Diabetic Foundation" or similar) housing **both LocalDiabetic and OpenDiabetic's mission activities**, and drop the **commercial compute-marketplace revenue into a single-member taxable for-profit LLC subsidiary** owned by the charity. This is the **hybrid parent + taxable-subsidiary** model. It is the only structure that (a) makes Donovan's $1M compute gift and all future donor gifts **tax-deductible**, (b) **quarantines UBIT and commercial-customer liability** away from the charity's exemption, and (c) lets us tell donors a clean story: *the charity is the hive's brain; the LLC is the cash register.* L3C, B-corp, and standalone for-profit all **forfeit deductibility** and are rejected. Fiscal sponsorship is the **right Day-1 bridge** while the (c)(3) determination is pending.

---

## 2. Structures compared

| Structure | Donations deductible? | Tax-exempt? | UBIT shield | Fits our firewall? | Verdict |
|---|---|---|---|---|---|
| **501(c)(3) public charity (only)** | Yes | Yes | No shield — commercial compute income hits the charity directly as UBI | Partially | **Necessary but insufficient alone** |
| **Hybrid: (c)(3) parent + taxable LLC subsidiary** | Yes (to parent) | Parent yes; sub taxable | **Yes** — commercial income earned in sub, taxed there, dividended up tax-free | Cleanly | **RECOMMENDED** |
| **L3C** | **No** | **No** | n/a | n/a | **Reject** |
| **B-corp / benefit corporation** | **No** | **No** | n/a | n/a | **Reject** |
| **Fiscal sponsorship** | Yes (via sponsor) | Via sponsor | Inherits sponsor's | Yes | **Use as Day-1 bridge only** |

**Why L3C and B-corp are out.** An L3C is taxed exactly like an LLC; **donations to an L3C are not tax-deductible** and, unless every member is itself tax-exempt, it pays tax on profits [SOURCED: LegalZoom / Wolters Kluwer — "Donations to an L3C are not tax-deductible… unless all members are tax-exempt, the L3C will need to pay taxes on its profits"]. A benefit corporation (B-corp) is **taxed as an ordinary corporation and is not tax-exempt** [SOURCED: ZenBusiness; EthixMerch — "B Corps are taxed like traditional corporations"]. Both kill the single most valuable asset we have: the ability to give Donovan a **$1M deduction** and every future donor a receipt. They are branding wrappers, not tax vehicles. We can still adopt B-corp *governance language* inside the LLC subsidiary if the board wants the optics, but it carries no tax benefit.

---

## 3. UBIT — the central risk, and how we engineer around it

### The exposure
Renting **donated GPU compute to commercial paying customers** is the textbook UBIT trigger. UBIT applies to income from a trade or business that is (1) regularly carried on and (2) **not substantially related** to the exempt purpose. Selling general-purpose compute to a business that wants "light-lift compute for a fee" is **not** substantially related to diabetes charity — the relatedness is only that the *profits* fund the mission, and the Code is explicit that **the destination of income does not make the activity related**. If earned inside the charity, this is taxed at the **flat 21% federal corporate UBIT rate**, reported on **Form 990-T**, with a filing trigger at **$1,000 of gross unrelated income** [SOURCED: Charitable Allies; YPTC — "21% flat federal corporate rate… file Form 990-T if $1,000 or more of gross unrelated income"]. Worse, if commercial compute sales grow large relative to mission, they threaten the **exemption itself** (the "commerciality" / primary-purpose problem), not just the tax bill.

### Three ways the income could be sheltered — and which one we use

1. **Volunteer-labor exception (§513(a)(1)).** Income is *not* UBI if **substantially all (IRS treats this as ~85%) of the work is performed without compensation** [SOURCED: GiftLaw Pro / Calvin University — "substantially all = 85% or more… uncompensated members"]. **This partially fits our federated model** — donors host their own rigs at home, unpaid. **But do not lean on it for the commercial side**, because we also *pay* volunteers (Joe gets paid to set up Mary's NAS) and we serve paying customers; the moment compensated labor or automated commercial throughput dominates, the exception collapses. Treat §513(a)(1) as support for the *charitable free-give operations*, not as the UBIT shield for the marketplace.

2. **Passive rent exception (§512(b)(3)).** Rent from **real** property is generally excluded from UBTI — **but the exclusion is lost** where (a) more than 50% of rent is for **personal property**, (b) **substantial services** are provided to the lessee, or (c) the property is **debt-financed** or **leased to a controlled entity** [SOURCED: IRS, "Exclusion of rent from real property"; Freeman Law]. GPU compute is **personal property** and we provide **substantial services** (scheduling, the worker contract, lease/heartbeat/complete orchestration — all LIVE in `odc.py`). So the passive-rent exception **does not save us**. Do not represent compute revenue as "passive rent."

3. **Taxable for-profit subsidiary — the one we use.** Spin the **commercial compute marketplace into a wholly-owned taxable LLC** (the charity is sole member; the LLC elects C-corp treatment, or is treated as a regarded corporation, so its activities are **not attributed to the parent**). The LLC pays ordinary corporate tax **on its own net profit**, and distributes **dividends up to the charity tax-free** (dividends are excluded from UBTI under §512(b)(1)). This is the standard, defensible architecture for "nonprofit with a real commercial line." It **caps UBIT exposure at the sub's actual margin** (and on our economics — ~$10/mo per GPU, ~50% recycled — the taxable margin is small), and critically it **protects the parent's exemption** by keeping the commercial trade or business legally separate.

> **One caution the board must respect:** the subsidiary must be **genuinely separate** — its own books, its own decisions, arm's-length contracts with the parent, no commingling. If the charity micromanages it as a mere instrumentality, the IRS can disregard the separation and attribute the income back. Counsel will paper this properly.

> **Firewall + UBIT synergy (LIVE):** our code-enforced data firewall (`phi_touched:false` on every compute receipt; data refs must be `open:`/`synthetic:`/`model:`; PHI markers refused) means the **taxable subsidiary never touches PHI** — which independently keeps the *commercial* leg out of HIPAA scope and makes the entity split clean. The firewall is not just privacy hygiene; it is **structural tax and regulatory containment**.

---

## 4. HIPAA — why LocalDiabetic likely sits *outside* covered-entity status, and the lines

HIPAA's obligations attach to **covered entities** (health plans, clearinghouses, and **healthcare providers who transmit health information electronically** in a standard transaction) and their **business associates** [SOURCED: HHS; HIPAA Journal — covered-entity definition]. **We are none of these.**

**Why LocalDiabetic is defensibly outside HIPAA (FRAMEWORK):**
- LocalDiabetic is a **tool a person uses to organize THEIR OWN records on THEIR OWN box** (the user's Synology NAS). The individual managing **their own** health information is **not a covered entity** — HIPAA regulates *providers/plans/clearinghouses*, not patients holding their own records. Records **NEVER leave the box** (LIVE invariant).
- We are **not a provider** (we don't diagnose or treat), **not a plan**, **not a clearinghouse**, and we do **not transmit PHI in a HIPAA standard transaction** on anyone's behalf.

**Where the lines are — and they are real:**
- **PHR vendor / FTC Health Breach Notification Rule:** Vendors of **personal health records** can be pulled into a parallel regime — they must **report breaches of unsecured identifiable health information to the FTC** [SOURCED: HHS PHR guidance]. *Our mitigation:* the architecture is **on-box and sovereign** — we are not a cloud PHR holding user data; the user holds it. We should still confirm we never become a "PHR vendor" by storing identifiable records off-box. The **firewall guarantees this** (generic-only off-box; no PHI off premises).
- **Business-associate trap:** A party that offers a PHR **on behalf of a covered entity** can become a **business associate** [SOURCED: HHS PHR guidance]. *Therefore: never sign a contract that has us handling PHI for a clinic, hospital, or insurer.* The instant we do work *for* a provider touching their patients' PHI, we're in scope. Keep all relationships **patient-direct**.
- **State law** (e.g., Florida) may impose its own privacy/data-breach duties independent of HIPAA. Counsel will map this for the operating state.

**Bottom line:** LocalDiabetic's "your records, your box, never leaves" design is the **single strongest HIPAA-avoidance fact pattern available** — but it must be *maintained* contractually and architecturally. The OpenDiabetic compute side is **categorically clean** because, by code, **PHI never enters it**.

---

## 5. FDA — staying out of medical-device regulation

The risk is being deemed **Software as a Medical Device (SaMD)**. The exit is the **General Wellness** policy: software **"intended for maintaining or encouraging a healthy lifestyle and unrelated to the diagnosis, cure, mitigation, prevention, or treatment of a disease"** is **not a device** [SOURCED: Akin; Latham; FDA 2026 General Wellness guidance]. Two conditions: (1) general-wellness intent only, and (2) **very low risk** to user safety [SOURCED: Faegre Drinker / Kendall PC, 2026 guidance].

**Where we sit:** LocalDiabetic **organizes records and issues reminders/"nudges"** and helps the user **prep their own questions for their own podiatry appointment** (LIVE). It is **organization + education + adherence-nudging — not diagnosis, not dosing, not treatment recommendation.** Notably, FDA's own examples of *exempt* general-wellness software include tools that **record food consumption and alert the user, a provider, or a family member** of activity [SOURCED: NYSSTLC] — which maps closely to our reminder + **family-escalation safety net**.

**The hard line — and it is a *claims* line, not a *code* line:** FDA classification **shifts based on labeling, marketing, and claims** [SOURCED: FDA guidance summaries]. A single sentence like "detects your blood-sugar danger" or "tells you when to adjust insulin" **moves us into device territory**. **Marketing discipline is a board-level compliance control here.** Rules for all copy, decks, and the website:
- ✅ "Organize your records," "remember your appointments," "prep your questions," "never miss a refill."
- ❌ "Diagnose," "detect," "predict your A1C," "adjust your insulin," "treat," "clinical decision support."
The "Nudge" must remain a **reminder engine**, never a **clinical decision-support engine** (CDS is a separately scrutinized category under the 2026 guidance). This is a **FRAMEWORK** position we can hold indefinitely **so long as the product stays organizational/educational** — which is exactly what is LIVE today.

---

## 6. Charitable deductibility of compute / device donations

This is where the (c)(3) parent earns its keep, and where the **donor type drives the answer**.

**Donovan's $1M RTX 6000 compute gift (individual donor):**
- If the hardware is **long-term capital-gain property** (held >1 yr, would yield LT gain if sold), an individual generally deducts **fair market value**, limited to **30% of AGI**, with a **5-year carryforward** of the excess [SOURCED: Fidelity Charitable; Congress.gov R46178 — "30% of AGI… carried forward up to five subsequent years"].
- **But** tangible personal property is subject to the **"related use" rule (§170(e)(1)(B))**: if the donated property's use is **unrelated** to the charity's exempt purpose, the deduction drops from FMV to **cost basis**. *Mitigation:* the GPUs are used by OpenDiabetic **to run the mission's compute** — argue **related use** to preserve FMV. Where the same GPUs sit inside the **taxable commercial subsidiary**, related-use is weaker and the deduction is more likely **basis-limited**. **This is a reason to title mission-compute in the charity and commercial-throughput in the LLC.**
- [ESTIMATE: because much donated compute is recently purchased, FMV ≈ basis anyway, so the basis-vs-FMV fight is often economically small — but it must be appraised. Gifts of property **over $5,000 require a qualified appraisal**; counsel/CPA to handle Form 8283.]

**Corporate donors:**
- Corporate property gifts are generally **capped at adjusted basis (cost), not FMV** [SOURCED: The Tax Adviser, "Deducting corporate charitable contributions"].
- The **enhanced deduction** (basis + 50% of appreciation, capped at 2× basis) exists for **computers/inventory donated to qualifying schools or nonprofits** under §170(e) — a potential upside for *corporate hardware donors* routing through us [SOURCED: search synthesis of §170(e)(3)].

**New 2026 floors the board must know (OBBBA, permanent):**
- **Individuals who itemize:** only contributions **exceeding 0.5% of AGI** are deductible [SOURCED: GT Law; Taft; CAPTRUST]. On a large gift like Donovan's, this floor is **economically trivial**.
- **C-corporations:** only contributions **exceeding 1% of taxable income** are deductible (and still capped at 10% of taxable income) [SOURCED: Rehmann; ABA — "C corporations… floor equal to 1% of taxable income"]. This matters for **corporate** in-kind compute donors and should be in our donor materials.

**Why this section is the whole ballgame:** under L3C or B-corp, **every number above is zero** — no deduction at all. Only the (c)(3) (or a fiscal sponsor) makes these gifts deductible.

---

## 7. Splitting OpenDiabetic vs LocalDiabetic across the entities

The two halves have **opposite invariants** (PHI-never-leaves vs PHI-never-enters), which maps naturally onto the structure:

| Function | Entity | Rationale |
|---|---|---|
| **LocalDiabetic** (home vault, Nudge, on-box model, family safety net) | **Charity (parent)** — as a **free charitable program**, no fee to beneficiaries | Pure exempt activity (relieving the sick/distressed); **no PHI ever touches the org** (it stays on the user's box); no UBIT, strongest HIPAA/FDA posture. |
| **OpenDiabetic — mission compute** (running free gives, the giving ledger, recycling GPUs into rides/shoes/NAS) | **Charity (parent)** | Substantially related to exempt purpose; supports **related-use** deduction for donated mission GPUs. |
| **OpenDiabetic — commercial marketplace** (selling light-lift compute to paying business customers) | **Taxable LLC subsidiary** (wholly owned by charity) | The only UBIT-generating line. Quarantine it here; tax the margin at the sub; dividend net up tax-free; protect the parent's exemption. |
| **Paid-volunteer job creation** (Joe paid to set up Mary's NAS) | **Charity (parent)** as program expense | Charitable program cost (job creation + service to beneficiaries); not a commercial sale. |

The **code-enforced firewall** is what makes this split legally robust: because the commercial subsidiary's compute provably **never sees PHI** (`phi_touched:false`, refs restricted to `open:`/`synthetic:`/`model:`), the taxable leg is clean of HIPAA exposure, and the federated donor-rig model stays safe (donor home rigs only ever process non-PHI work). **The firewall is simultaneously a privacy control, a tax-containment boundary, and an entity boundary.**

---

## 8. Recommendation & sequencing

**Recommended structure:** **501(c)(3) public charity parent + wholly-owned taxable LLC subsidiary for the commercial compute marketplace.**

**Rationale, restated for the record:**
1. **Deductibility** — the only structure that lets Donovan deduct his $1M gift and lets us issue donor receipts (L3C/B-corp give $0).
2. **UBIT containment** — the marketplace is the one unrelated trade or business; isolating it in a taxable sub caps the tax at the sub's margin and **shields the exemption**. Volunteer-labor and passive-rent exceptions **do not reliably cover commercial compute**, so we don't rely on them.
3. **Regulatory posture** — charity holds the PHI-adjacent (but PHI-free-to-the-org) LocalDiabetic program; the firewall keeps the commercial sub categorically out of HIPAA; FDA risk is managed by **claims discipline**, a governance control the board adopts now.
4. **Mission integrity / anti-rug-pull** — fits the LIVE public giving ledger (diabeticledger.com): donations into the charity, commercial earnings through the sub, gives back out, all hash-chained and browser-verifiable.

**Sequencing (board action items):**
1. **Now (bridge):** operate under a **fiscal sponsor** (a "Model A/C" 501(c)(3)) so gifts are deductible **immediately** while the (c)(3) application is pending. Donovan's $1M gift should route through the sponsor or be **pledged/escrowed** pending determination so it isn't stranded. *(Confirm the gift's deduction timing with the CPA before year-end.)*
2. **File Form 1023** for the (c)(3); adopt **conflict-of-interest** and **claims-review** policies (the latter is our FDA control).
3. **Form the LLC subsidiary**; paper **arm's-length** services/IP-license agreements between charity and sub; separate books; the sub bears the **990-T / corporate tax** exposure.
4. **Standing controls:** (a) marketing/claims sign-off before any public health language ships; (b) **no contract that makes us a HIPAA business associate**; (c) annual UBIT review of the parent to confirm no commercial creep into the charity; (d) qualified appraisal + Form 8283 for in-kind hardware gifts over $5,000.

**What I am NOT representing:** I have not opined on the specific operating state's nonprofit and privacy statutes, nor finalized the related-use position on Donovan's specific units — both require the appraisal and state-law pass before the gift closes. Those are the two open items before execution.

---

## Sources

- [Unrelated Business Income Tax (UBIT) — 2026 guide, 21% rate, $1,000 990-T trigger — Charitable Allies](https://charitableallies.org/unrelated-business-taxable-income-what-nonprofits-need-to-know-for-2026-filing/)
- [Nonprofit Unrelated Business Income — YPTC](https://www.yptc.com/nonprofit-unrelated-business-income-ubi-your-top-questions-answered/)
- [UBIT exceptions — volunteer labor "substantially all = 85%" — GiftLaw Pro / Calvin University](https://giftplanning.calvin.edu/giftlawpro/glawpro_subsection.jsp?CC=7&SS=1&SS2=3)
- [Exclusion of rent from real property from UBTI (personal-property / substantial-services / debt-financed / controlled-entity carve-outs) — IRS](https://www.irs.gov/charities-non-profits/exclusion-of-rent-from-real-property-from-unrelated-business-taxable-income)
- [UBIT rules, modifications and exceptions — Freeman Law](https://freemanlaw.com/tax-exemption-and-unrelated-business-income-tax-ubit-rules-modifications-and-exceptions-part-2-of-3/)
- [Covered Entities and Business Associates — HHS.gov](https://www.hhs.gov/hipaa/for-professionals/covered-entities/index.html)
- [What Are Covered Entities Under HIPAA? (2026) — HIPAA Journal](https://www.hipaajournal.com/covered-entities-under-hipaa/)
- [Personal Health Records and the HIPAA Privacy Rule / FTC breach notification — HHS](https://www.hhs.gov/sites/default/files/ocr/privacy/hipaa/understanding/special/healthit/phrs.pdf)
- [New FDA Guidance Clarifies Exemptions for Digital Health Software — Akin Gump](https://www.akingump.com/en/insights/alerts/new-fda-guidance-clarifies-exemptions-for-digital-health)
- [FDA 2026 General Wellness & CDS guidance — Faegre Drinker](https://www.faegredrinker.com/en/insights/publications/2026/1/key-updates-in-fdas-2026-general-wellness-and-clinical-decision-support-software-guidance)
- [General Wellness vs. Medical Device (food-logging / family-alert example) — NYS Science & Technology Law Center](https://nysstlc.syr.edu/general-wellness-v-medical-device-considerations/)
- [FDA loosens regulatory approach to certain digital health tools — Latham & Watkins](https://www.lw.com/en/insights/fda-issues-updated-guidance-loosening-regulatory-approach-to-certain-digital-health-tools)
- [Deducting corporate charitable contributions (basis cap) — The Tax Adviser](https://www.thetaxadviser.com/issues/2026/jan/deducting-corporate-charitable-contributions/)
- [IRC §170 — Charitable contributions and gifts — Cornell LII](https://www.law.cornell.edu/uscode/text/26/170)
- [Charitable deduction limitations — 30% AGI for appreciated property, 5-year carryforward — Fidelity Charitable](https://www.fidelitycharitable.org/faqs/all/charitable-deduction-limitations.html)
- [The Charitable Deduction for Individuals — Congress.gov CRS R46178](https://www.congress.gov/crs-product/R46178)
- [New Limitations on Charitable Deductions Take Effect 2026 (OBBBA 0.5% individual / 1% corporate floors) — Greenberg Traurig](https://www.gtlaw.com/en/insights/2025/10/new-limitations-on-charitable-deductions-take-effect-in-2026)
- [OBBB charitable rules for individuals and corporations — Rehmann](https://www.rehmann.com/resource/obbb-a-guide-for-individuals-corporations/)
- [What Is an L3C — taxed as LLC, donations not deductible — LegalZoom](https://www.legalzoom.com/articles/what-is-an-l3c)
- [What is an L3C — Wolters Kluwer](https://www.wolterskluwer.com/en/expert-insights/what-is-l3c-low-profit-limited-liability-company)
- [Benefit Corporation vs. L3C (B-corp taxed as ordinary corporation, not exempt) — ZenBusiness](https://www.zenbusiness.com/benefit-corporation-vs-l3c/)

*This memo is structural counsel for board decision-making, not a tax opinion. Before the $1M gift closes, obtain (1) a qualified appraisal of the donated hardware, (2) a related-use determination, and (3) a state-law (nonprofit + privacy) review for the entity's home state.*
