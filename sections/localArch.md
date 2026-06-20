# LocalDiabetic — Product, Architecture & Market Position

I have the ground truth and the live ledger code. Writing the board section now.

---

# LOCALDIABETIC — "The Healers"
## Product & Architecture + Market Position

### 1. The hard need it serves — the at-home diabetic continuum

Type 1 and advanced Type 2 diabetes is not an event; it is a 24/7/365 continuum that happens **at home, between appointments**, where no clinician is watching. The failures that cost people toes, feet, and lives are mundane and relentless: a missed long-acting dose, a foot inspection skipped for a week, a podiatry follow-up that slid, a supply that ran out, a low at 3am with nobody to call. The system that exists today answers this need by **harvesting the patient** — apps that phone home, vendors that monetize the glucose stream, "free" platforms whose product is the patient's record.

LocalDiabetic serves the same continuum with the opposite invariant: **the records never leave the patient's own box.** It is the "hand on the shoulder" — a private home vault that remembers, nudges, escalates if you go dark, and helps you prepare for the appointment — without ever becoming a data-harvesting surface. This is not a hypothetical persona. The founder, **Donovan Mackey** — a top-1% national CRE broker (~$8B closed) and a Type 1 diabetic who has lost toes, endured 14+ foot surgeries, and a recent 15-day hospital stay — **is the user.** It is built from his own scars, and it runs on his own box today.

The deeper architecture is a **firewall** between two halves with deliberately opposite invariants:
- **LocalDiabetic ("the healers")** — the private home vault. **Records NEVER leave the box.**
- **OpenDiabetic ("the hive")** — donated/owned compute. **Records NEVER enter the compute.**
- The only things that cross: **models flow DOWN, receipts flow UP, PHI crosses NEVER.**

This document covers LocalDiabetic. The firewall is what makes the rest of the network safe.

---

### 2. FRONT-END (the patient-facing surfaces)

| Surface | Status | What it is |
|---|---|---|
| **Reminders to phone / watch** | **LIVE** | The Nudge engine pushes reminders to the founder's iPhone 24/7 via **ntfy** over the user's own sovereign domain (`ntfy.opendiabetic.com`), plus email. This is running on real hardware today. |
| **Ack + family/helper escalation** | **LIVE** | If a nudge isn't acknowledged, the safety net escalates — the "if you go dark, someone gets told" loop is wired and running. |
| **Home Vault records UI** | **FRAMEWORK** | The vault is a real **15-folder records system** on the NAS today (the data layer is live and organized). A polished browser/app UI on top of it is framework-stage, not a shipped consumer app. |
| **Care-pack request flow** (request shoes / NAS / a ride / a cookbook) | **ROADMAP** | The *fulfillment* side exists and is proven on the giving ledger (`give` and `job` receipts mint today). A patient-initiated **request UI** that feeds that pipeline is roadmap. |
| **Family / helper portal** | **ROADMAP** (escalation primitive is LIVE) | The escalation *mechanism* (family gets pinged on no-ack) is live. A full caregiver portal — shared view, helper roles, consented windows — is roadmap. |

**Honest framing for the board:** today the front-end that is *live on real hardware* is the **notification + ack/escalation experience** (phone, watch via ntfy, email). The records UI, care-pack request flow, and family portal are the productized surfaces we build next on top of an already-live data + nudge + escalation spine.

---

### 3. BACK-END (the spine — this is the part that is real and running)

**LIVE on a Synology DS1525+ today:**

- **The NAS vault** — a 15-folder records system on the user's own Synology. This is the sovereign data plane. Records live here and **never leave the box**.
- **The Nudge engine** — a **stdlib-only** reminder engine (no pip, no cloud dependency) running via **cron** on the NAS. It schedules and fires the continuum reminders (dosing, foot checks, appointments, supplies).
- **Sovereign delivery** — notifications go out over the user's **own Cloudflare Tunnel** to **`ntfy.opendiabetic.com`** (the user's own domain), plus **email via Resend**. No third-party health vendor sits in the path; the patient owns the channel.
- **Ack + family-escalation safety net** — every nudge expects an acknowledgment; non-ack triggers escalation to family/helper. This is the "hand on the shoulder" made into code.
- **Receipts** — **every action mints a receipt.** Crucially, only **generic, non-PHI** data goes off-box, so the receipt trail proves the system acted **without ever leaking the health record.**
- **HAT-2 — on-box AI helper** — an **open model on the edge** (Jetson, ollama, **LFM2.5-8B**) that **organizes the vault on-box**. It has already, in real life, prepped the founder's actual **podiatry-appointment questions** from his records. **HAT-2 NEVER calls the hive; PHI never leaves the premises.** This is the proof that you can have a genuinely useful AI helper that is sovereign by construction.

**How the firewall is enforced (LIVE, in code):** On the OpenDiabetic/compute side, every data reference must be `open:`, `synthetic:`, or `model:`; **PHI markers are refused**; every compute receipt carries `phi_touched: false`; and the ledger is a **tamper-evident hash chain**. The firewall is not a policy memo — it is enforced at the code boundary.

**Receipts as public proof (LIVE):** `diabeticledger.com` is a **live, public, hash-chained giving ledger** (`donation → hosted rig → income → give → job`) that the **visitor's own browser verifies** via Web Crypto. The chain is stdlib-minted (`dl.py`, SHA-256, sorted-key canonical JSON) and byte-for-byte re-verifiable in-browser. **No PHI ever appears on this ledger** — it is the money/giving layer, recipients are first-name or role only. Change one character and the chain breaks at that receipt. This is the **anti-rug-pull, expressed as a ledger.**

---

### 4. Hardware

The patient-side footprint is deliberately small and ownable:

- **A ~$250 edge box** — the on-box AI helper (HAT-2 class; Jetson Orin Nano-grade), running the open model that organizes the vault locally.
- **A NAS** (Synology, e.g. DS1525+) — the records vault and the cron-driven Nudge engine.
- **The user's own devices** — iPhone / watch as the notification surface, over the user's own ntfy/domain.

That's the whole stack a patient needs. No clinic server, no vendor cloud, no warehouse. **A give of "a NAS for Mary" is a real, ledgered line item** — the hardware is cheap enough that the endowment model (below) can simply *give it away*.

---

### 5. MARKET POSITION

**The category line: the hand-on-the-shoulder vs. data-harvesting health tech.**

Mainstream connected-diabetes tech is a data business wearing a care costume — the patient's glucose and behavior stream is the asset, "free" means *you are the product*, and the record lives on someone else's server forever. LocalDiabetic inverts every term:

- **Privacy-first by construction, not by promise.** Records never leave the box. PHI crosses the firewall *never*, and that boundary is enforced in code with `phi_touched: false` receipts — provable, not pinky-sworn.
- **Free to the patient, costs them nothing.** Funded by a **self-funding compute endowment**, not by selling the patient. Charity burns the $100; OpenDiabetic instead *plants* it — a donated GPU earns ~$10/mo on the marketplace for ~5 years and recycles ~50% of net into free gives (rides, diabetic shoes, a NAS, cookbooks) while the principal (the GPU) **keeps earning** and is then recycled to next-gen. ~**20× charity's giving-per-dollar, principal preserved.**
- **Federated, not warehoused.** Donors host their own rigs at home; we **route, we don't warehouse**. The firewall is precisely what makes distributed donor-hosting *safe* — donor rigs only ever see `open:`/`synthetic:`/non-PHI work. It **creates jobs** (paid neighbors like Joe set up Mary's NAS) and serves **paying business customers** (light-lift compute for a fee) — **the paying side funds the free side.**
- **Defendable, not trust-me-bro.** "We are math and code." The giving is publicly verifiable in the visitor's browser; the health side is private by design. You don't take our word for either.

**Founder credibility as moat:** built and operated by a top-1% commercial real estate broker (~$8B closed) who is himself the Type 1 patient — lived experience plus deal-and-capital discipline. He has **donated $1M in RTX 6000 compute** to seed the endowment. **Structure intent: nonprofit.**

---

### 6. LIVE vs FRAMEWORK vs ROADMAP — precise

**LIVE (on real hardware today):**
- NAS Home Vault: 15-folder records system on a Synology DS1525+.
- Stdlib Nudge engine on cron, 24/7.
- Sovereign delivery: ntfy over the user's own Cloudflare Tunnel (`ntfy.opendiabetic.com`) + Resend email.
- Ack + family-escalation safety net.
- Per-action receipts; generic-only off-box (no PHI leak).
- HAT-2 on-box AI helper (Jetson/ollama/LFM2.5-8B) organizing the vault, prepped real podiatry questions; never calls the hive.
- Firewall enforced in code on the compute side (`open:`/`synthetic:`/`model:` refs, PHI refused, `phi_touched:false`, hash-chained).
- `diabeticledger.com`: live public hash-chained giving ledger, browser-verified.
- OpenDiabetic compute spine (for completeness): node registry, hash-chained compute receipts (`odc.py`/`odc_server.py`), worker contract, a dedicated Jetson edge worker (sigedge) leasing jobs via systemd.

**FRAMEWORK (data/primitive exists; product surface in progress):**
- Patient-facing Home Vault records **UI** (the data layer is live; the polished app is not).
- Family/helper **portal** (the escalation primitive is live; the shared portal is not).

**ROADMAP (not yet built):**
- Care-pack **request flow** (the fulfillment + `give`/`job` ledgering is live; the patient-initiated request UI is roadmap).
- Full caregiver portal with consented shared views and helper roles.

---

*OpenDiabetic is the hive · LocalDiabetic is the healers · DiabeticLedger is the proof.*

---

Relevant files reviewed: `/home/swarm/Desktop/projects/diabeticledger/README.md`, `/home/swarm/Desktop/projects/diabeticledger/ledger/dl.py` (the live stdlib hash-chained giving ledger — SHA-256, sorted-key canonical JSON, `verify()` re-checks the full chain; mirrors the in-browser Web Crypto verifier).
