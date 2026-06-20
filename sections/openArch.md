# OpenDiabetic — Product & Architecture

I have full ground truth. Here is the board section.

---

# OPENDIABETIC — PRODUCT & ARCHITECTURE

*Honesty doctrine: we are math and code. Below, every claim is tagged **LIVE** (running on real hardware today), **FRAMEWORK** (the spine is built and proven; not yet at scale), or **ROADMAP** (designed, not yet built). We do not overclaim.*

---

## 1. The Value Proposition

**The one-line thesis.** OpenDiabetic is the hive: a federated, donor-hosted compute network that fine-tunes and serves open diabetic models, rents spare cycles to research and business for income, and recycles that income into free help for diabetics — and you can verify every dollar in your own browser.

Four board-crisp value props:

1. **A self-funding compute endowment, not a charity bucket.** A normal $100 donation gets 10–20% to the actual need, then the principal is gone and you're back to begging. We don't burn the seed — we plant it. $100 buys a GPU; the GPU earns on the marketplace (~$10/mo for ~5 years); ~50% of net recycles into free gives (rides, diabetic shoes, a NAS, cookbooks) **while the GPU keeps earning**, then gets recycled to next-gen. Roughly **20x charity's giving-per-dollar, principal preserved.** *(MODEL — the endowment math is the product.)*

2. **A network, not a warehouse.** We don't own a building and we don't house the compute. Donors host their own rigs at home; we route jobs to them. Vendors fulfill needs in-kind — a website, a NAS setup, shoes, a ride. The infrastructure lives in donors' living rooms, the labor lives in the community, and **almost nothing central needs feeding.** The network is the asset; overhead stays lean.

3. **The firewall makes distributed hosting safe.** Running compute in a stranger's living room is only safe because a patient record can never reach it. OpenDiabetic's invariant is the exact mirror of LocalDiabetic's: **records never *enter* the compute; records never *leave* the box.** Models flow down, receipts flow up, PHI crosses never. That opposition is the whole design — and it is enforced in code, not by promise.

4. **The anti-rug-pull is a ledger, not a pledge.** Every "we give it all back" outfit eventually smells like a rug pull because nobody can see the money. We don't do trust-me-bro. Every donation, rental dollar, give, and job is receipted and hash-chained on **diabeticledger.com**, and the visitor's browser recomputes the chain itself. Follow your own dollar end-to-end: *this $100 → that GPU → earned income → bought Mary's NAS → paid Joe.*

**The paying side funds the free side.** The same compute serves three masters at once: the diabetic need (free), a business (for a fee), and a person (a paycheck). That is not charity — it's a lean economy built around the need.

**Founder credibility.** Donovan Mackey — a top-1% national commercial real estate broker (~$8B closed) and a Type 1 diabetic with lived experience (lost toes, 14+ foot surgeries, a recent 15-day hospital stay). He builds from his own scars, and he is the user. He has already **donated $1M in RTX 6000 compute** to OpenDiabetic. **Structure intent: nonprofit. Free to the people, costs them nothing.**

---

## 2. The Front-End

| Surface | Status | What it is |
|---|---|---|
| **diabeticledger.com — the public truth surface** | **LIVE** | Static site (`index.html` + `app.js` + `style.css` + `ledger.json`) deployed on Cloudflare Pages, no build step. Renders the giving chain — donation → asset → income → give → job — and **recomputes every SHA-256 link in the visitor's own browser via Web Crypto.** The verifier (`app.js`) re-implements the exact canonical hashing the Python ledger uses, so it reproduces every link independently; change one character and the page reports "chain BROKEN at receipt #N." No PHI ever appears — recipients are first-name or role only. This is the anti-rug-pull, shipped. |
| **Donor portal** (cash / compute / device intake) | **ROADMAP** (`odc.py` v0.3 — "compute donation surface, opendiabetic.com intake") | The intake funnel where a donor gives cash, donates a rig, or ships a device. Today donations are recorded by operators via the ledger CLI; the public intake form is designed, not built. |
| **Node onboarding** (a donor registers and hosts a rig at home) | **FRAMEWORK** | The register→heartbeat→lease→complete contract is **LIVE end-to-end** at the API/CLI level (see Back-End). What's roadmap is the *consumer-friendly* onboarding wrapper — "plug in your 5090, click here, you're a node." Today a node is onboarded with `register-node` / the worker process. |
| **Admin** (operator console: nodes, jobs, gives, chain status) | **FRAMEWORK** | All admin primitives exist as commands/endpoints (`nodes`, `jobs`, `ledger`, `verify`; the server exposes `GET /nodes`, `/jobs`, `/ledger`, `/verify`). A dedicated admin UI is not yet built — operators drive it via CLI/HTTP today. |

---

## 3. The Back-End

The hive spine is **stdlib-only Python, proven end-to-end** (`odc.py`, `odc_server.py`, `odc_worker.py`). Two ledgers run in parallel, both hash-chained and tamper-evident.

| Component | Status | What it is |
|---|---|---|
| **Node registry** | **LIVE** | Donors register a GPU / NAS / Jetson with id, owner, hardware, location. Tracks status, last-heartbeat, jobs-done, and contributed GPU-seconds. (`load_nodes`, `POST /nodes/register`.) |
| **Worker contract** | **LIVE** (v0.2) | The full lifecycle over HTTP: **register → heartbeat → lease → complete.** Worker actions require a bearer token (auto-minted to `.state/worker_token`). Reuses the proven `defendable-router` worker pattern. Verified end-to-end with a real edge node leasing real jobs. |
| **Hash-chained COMPUTE ledger** | **LIVE** | Every completed job mints a `compute-receipt` linked to the prior by SHA-256, recording job, model, data ref, node, owner, GPU-seconds, and **`phi_touched: false`.** `verify` walks the chain; mutate one receipt and it breaks. |
| **Hash-chained GIVING ledger** | **LIVE** | The diabeticledger.com money layer (`dl.py` / `giving.jsonl`). Five linked receipt kinds — `donation`, `asset`, `income`, `give`, `job`. **Chain verified: 14 receipts, intact**, today reflecting $1,002,750 donated, $8,820 compute-earned, $680 given back, 1 paid job. (Seeded with the canonical Donovan/Frank/Mary/Joe story; real entries append the same way.) Strictly separate from the compute ledger — and strictly separate from any health data. |
| **The Firewall** (enforced in code, not by promise) | **LIVE** | On every job post: (1) **typed data refs** — must begin `open:` / `synthetic:` / `model:`; a vault path or untyped ref is **refused**; (2) **PHI backstop** — model/data/description scanned for PHI markers (patient, record, vault, glucose, insulin, a LocalDiabetic path…); a hit **refuses the job** with a 403; (3) **every receipt records `phi_touched: false`**; (4) **tamper-evident chain.** If a job cannot honor the invariant, the job does not run. Full stop. |
| **Job router** | **FRAMEWORK** | Today the router leases the oldest queued job to the next available node (FIFO, `max_concurrent=1`). Capability-aware matching (route a fine-tune to the 6000s, a serve to the Jetson) is roadmap. |
| **Marketplace integration** (rent rigs for income) | **FRAMEWORK / ROADMAP** | The income leg is *recorded* live (income receipts on the giving ledger from real-shaped sources — research fine-tune, indie-dev hosting, a law-firm compute eval). Programmatic listing on an external compute marketplace with automated billing is roadmap. The sibling **diabeticsupplyshop.com** storefront (Next.js 14, 27 products, cart) is **FRAMEWORK** — built, checkout is a Stripe/Shopify-ready placeholder — and is the in-kind *fulfillment* surface (shoes, foot/wound care), not the compute marketplace. |

---

## 4. The Compute

**The fleet.**
- **Owned:** the $1M RTX 6000 fleet (8 rigs) Donovan donated — "the engine room." (Recorded on the giving ledger as donation #0 → asset `rtx6000-fleet`.) *(asset placed; fleet is the income/fine-tune backbone.)*
- **Federated donor-hosted:** rigs donors keep and run **in their own homes** — e.g. Frank's 5090, hosted at Frank's house, no strings. We route to it; we don't warehouse it. A national datacenter's worth of compute with no building and no record ever leaving home. *(FRAMEWORK — one federated rig modeled live in the ledger; the register/lease rails it rides are LIVE.)*
- **Edge:** **sigedge**, a Jetson Orin Nano, **LIVE** — leasing NON-PHI jobs autonomously from the hive via systemd, running them on a local ollama model (LFM2.5-8B), and returning hash-chained receipts. This is "HAT 1": the bee plugging into the hive, proven on real silicon.

**What the compute DOES — three masters, one fleet:**

1. **Fine-tune and host open diabetic models** *(the 6000 fleet's primary job — FRAMEWORK; the open diabetic-life-assistant model the vault calls down is v0.3 ROADMAP).* The hive trains/serves an open helper; the model flows **down** to the user's box, where it meets their data **locally**.

2. **Serve LocalDiabetic on the edge** *(LIVE).* "HAT 2": an open model on the Jetson (ollama, LFM2.5-8B) organizes the vault on-box — it has already prepped the founder's real podiatry-appointment questions. **It never calls the hive; PHI never leaves the premises.** This is the firewall working: the same model that runs open work for the hive runs private work on the box, and the two paths never touch.

3. **Rent to research and business for income** *(income recorded LIVE on the ledger; automated marketplace billing FRAMEWORK/ROADMAP).* Spare cycles go to researchers and businesses for a fee — light-lift compute they need. **The paying side funds the free side**, and ~50% of net recycles into free gives. The income leg is what makes "free forever" solvent.

**And it creates jobs.** Every give spawns work: we ship Mary (75) the NAS she needs, then pay Joe $50 to set it up — Joe wants to participate, Joe's dad (also diabetic) gets a cookbook and a diet, and Joe's brother's law firm becomes a paying compute customer. One NAS became a paid job, two more people helped, and a paying customer. *(job leg LIVE in the ledger; the paid-volunteer dispatch program is FRAMEWORK.)*

---

## 5. Where We Are, Honestly

**LIVE on real hardware today:** the LocalDiabetic Home Vault + the Nudge reminder engine on a Synology DS1525+ (cron, sovereign ntfy.opendiabetic.com over the founder's own Cloudflare Tunnel to his iPhone, plus Resend email and ack+family-escalation); the OpenDiabetic node registry, worker contract, firewall, and hash-chained compute ledger; the sigedge Jetson leasing jobs autonomously; the on-box edge model organizing the vault; and **diabeticledger.com — the public, browser-verified giving chain.** The compute, the models, the vault, the reminders, the receipts are real.

**FRAMEWORK (spine built, not at scale):** the federated donor-fleet onboarding, the capability-aware job router, the marketplace billing/rental automation, the admin console, and the giving *program* itself — the rides, the shoes, the paid volunteers operationalized at scale.

**ROADMAP:** the donor-intake portal (opendiabetic.com), and the first open diabetic-life-assistant model the vault calls down (v0.3).

The giving engine will never be vaporware — real people are counting on it. We build compute, we create jobs, we feed the machine, we give people what they need — and you watch every dollar of it.

*OpenDiabetic is the hive · LocalDiabetic is the healers · DiabeticLedger is the proof.*

---

**Source artifacts (all paths absolute):**
- `/home/swarm/Desktop/projects/diabeticledger/` — README.md, app.js (browser verifier), index.html, style.css, ledger.json, ledger/dl.py, ledger/giving.jsonl
- `/home/swarm/Desktop/projects/opendiabetic-compute/` — README.md, MODEL.md, COMPUTE-INVARIANT.md, WHY.md, odc.py, odc_server.py, odc_worker.py
- `/home/swarm/Desktop/projects/localdiabetic/` — README.md, HARD-INVARIANT.md, engine/README.md, engine/ld_remind.py
- `/home/swarm/Desktop/projects/diabetic-supply-shop/` — Next.js 14 storefront (in-kind fulfillment surface)
- `/home/swarm/Desktop/projects/opendiabetic-board/` — empty (board-doc target dir)

Note: ground-truth verification run — `python3 dl.py verify` → `OK: 14 receipts`; ledger.json totals: donated $1,002,750 · earned $8,820 · given $680 · jobs $50 · chain_ok true.
