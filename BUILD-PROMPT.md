# OpenDiabetic + LocalDiabetic — Claude Code Build Prompt

*Paste this to Claude Code to build the front-end and back-end of both products.*

---

I now have complete ground truth across both products: the live vault (15 folders), nudge engine (`ld_remind.py`), HAT-2 helper (`ld_helper.py`), compute spine (`odc.py`/`odc_server.py`), and the live in-browser-verified ledger (`diabeticledger`). I have everything needed to write the gold-standard build prompt. Returning it as my final response.

---

```markdown
# BUILD PROMPT — OpenDiabetic (the hive) + LocalDiabetic (the healers)
## A founder-to-Claude brief to build both front-ends and both back-ends

You are building two products that form one trust system, joined by a firewall. You will produce
beautiful, accessible, honest software — and you will never overclaim. Read this whole brief before
writing code. Then build in the order at the end.

This is not a generic CRUD app. It is a privacy-first, free-to-patient system built by a Type 1
diabetic from his own scars. Treat every screen as if a 75-year-old with neuropathy and low vision
is using it one-handed from a hospital bed. That is the bar.

---

## 0) GROUND TRUTH — what already exists (do not rebuild it; wrap it)

These are LIVE, on real hardware, stdlib-only Python + one static site. Reuse them as the engines;
your job is to give them trustworthy front-ends and the missing back-end glue. Honor their data
shapes exactly.

- **LocalDiabetic Home Vault** — a 15-folder records system on the user's own box (Synology NAS):
  `00-emergency-card` `01-medications` `02-doctors-pharmacy` `03-insurance` `04-hospital-records`
  `05-labs` `06-foot-care` `07-wound-care` `08-supplies` `09-food-cookbooks` `10-appointments`
  `11-family-helpers` `12-care-packs` `13-organized-notes` `14-receipts`. Plain Markdown templates.
  Works offline, forever, no app required.
- **The Nudge** — `engine/ld_remind.py` (stdlib). Reminder engine with schedules
  (`daily@HH:MM`, `weekly@DAY,DAY@HH:MM`, `interval_days@N@HH:MM`, `once@YYYY-MM-DD@HH:MM`),
  channels `["console","file","webhook","email"]`, ack + family-escalation safety net, **every fire/ack/
  escalation mints a JSON receipt into `14-receipts/`**. Off-box channels carry ONLY the generic
  `nudge` string; the medical detail stays as a `vault_ref` pointer the user opens on the box. Runs via
  cron pushing to ntfy.opendiabetic.com (the user's own Cloudflare Tunnel) + Resend email.
- **HAT-2 helper** — `helper/ld_helper.py` (stdlib). An OPEN model on the local edge (Jetson ollama,
  LFM2.5-8B) organizes the vault on-box: preps appointment questions, restates letters in plain
  language, builds shopping lists. **It NEVER calls the hive.** Every run mints a receipt with
  `called_hive:false, left_premises:false, diagnosis_given:false` and the exact vault files touched.
  System prompt forbids diagnosis; output always ends "confirm with your clinician."
- **OpenDiabetic Compute** — `odc.py` (CLI) + `odc_server.py` (HTTP, v0.2 worker contract). Node
  registry + worker contract (register → heartbeat → lease → complete) + **hash-chained compute
  ledger** (`receipts/ledger.jsonl`). Firewall enforced in code: data refs must be typed
  `open:`/`synthetic:`/`model:`, PHI markers refused, every receipt `phi_touched:false`,
  `verify` recomputes the SHA-256 chain. A Jetson Orin Nano (`sigedge`) leases jobs autonomously via
  systemd. Endpoints: `GET /health /nodes /jobs /ledger /verify`; `POST /jobs/post` (firewall);
  bearer-gated `POST /nodes/register /nodes/heartbeat /nodes/lease /jobs/complete`.
- **diabeticledger.com** — LIVE static truth surface (`index.html` + `app.js` + `style.css` +
  `ledger.json`). Renders a hash-chained GIVING ledger (`donation → asset → income → give → job`) and
  **re-verifies every SHA-256 link IN THE VISITOR'S BROWSER via Web Crypto**, reproducing Python's
  exact canonical form (sorted keys, `separators=(",",":")`, `ensure_ascii=True`). This is the
  anti-rug-pull. Keep the in-browser verifier; never replace it with a "trust us" badge.

**The canonical hash function (both ledgers, both languages MUST match):**
`sha256( prev_hash + json.dumps(body, sort_keys=True, separators=(",",":"), ensure_ascii=True) )`,
where `body` is the receipt minus its `hash`, includes `seq` and `prev_hash`, genesis `prev_hash` =
64 zeros. Any new code that writes or verifies a receipt MUST reproduce this byte-for-byte.

---

## 1) MISSION + TONE

> **Give people what they need, not what you have.**

Privacy-first. Free to the patient — it costs them nothing, no strings, no catch. Warm but serious:
the hand on the shoulder, not a cartoon. This is dignity, not charity. The founder *is* the user —
build like his life depends on it, because someone's does.

- **The motif:** the bee and the hive. OpenDiabetic is the hive (donated compute). LocalDiabetic is
  the healers (the home vault + reminders). The bee (🐝) is a quiet recurring mark, never childish.
- **Trust made visible:** "We are math and code." No black box. Every meaningful action shows a
  receipt. The ledger verifies in the visitor's own browser. No dark patterns, ever — no fake
  urgency, no pre-checked sharing toggles, no buried PHI export, no manipulative donation nags.
- **Voice:** plain, short, human. "Time for your daily foot check." "Your records stay yours." "Follow
  your own dollar." Never clinical jargon, never marketing fluff, never a claim you can't show.

---

## 2) DESIGN LANGUAGE — "the defendable aesthetic"

Clean, honest, calm, legible. Receipts visible. Two surfaces share one system but read differently:
**LocalDiabetic = warm daylight (a kitchen, a home)**; **OpenDiabetic/Ledger = the proof vault (the
existing dark, precise ledger look).** Implement this precisely.

### Color — LocalDiabetic (light, warm, the home)
```
--paper:      #FBF7EF   /* warm off-white background, never pure #fff glare */
--surface:    #FFFFFF   /* cards */
--ink:        #1C2430   /* primary text — contrast ≥ 12:1 on paper */
--ink-soft:   #45525F   /* secondary text — still ≥ 7:1 */
--honey:      #E6A417   /* primary accent (the bee/hive), AA on dark text */
--honey-deep: #B97D08   /* honey on white for text/links — passes AA */
--sage:       #2E7D5B   /* "done / safe / verified" */
--alert:      #B3261E   /* escalation / emergency only — never decorative */
--line:       #E4DBC9   /* hairlines */
--focus:      #1B6EF3   /* focus ring — 3px, never removed */
```
### Color — OpenDiabetic + Ledger (keep the live ledger palette)
```
--bg:#0b0f14  --panel:#121922  --line:#1f2a36  --ink:#e8eef5  --muted:#8aa0b4
--gold:#f2b441  --green:#36d399  --red:#f25f5c  --blue:#5ab0ff
```
Every text/background pair must pass **WCAG 2.2 AA (4.5:1 body, 3:1 large/UI)**; targets ≥ 7:1 for
the LocalDiabetic body text given the population. Provide a **high-contrast mode** that pushes
LocalDiabetic to near-black-on-white and thickens borders.

### Typography
- System UI stack for speed and familiarity: `-apple-system, BlinkMacSystemFont, "Segoe UI", Roboto,
  Helvetica, Arial, sans-serif`. Monospace `ui-monospace` for hashes/receipts only.
- **Default body 18px on LocalDiabetic** (not 16px). Line-height 1.6. A persistent **A/A+/A++ text-
  size control** (18 / 22 / 28px) that survives reload (localStorage). Never ship text below 16px.
- Headings: clear weight jumps, generous margin, sentence case. No thin weights under 16px.

### Spacing, components, motion
- 8px spacing grid. Generous whitespace. Max content width ~720px (LocalDiabetic) / 920px (Ledger).
- **Tap targets ≥ 56×56px** on LocalDiabetic (exceeds the 44px AA floor for the elderly/neuropathy
  population), ≥ 16px between targets. Buttons are big, labeled with words (not icon-only).
- Components: Card, Big Button (primary honey / secondary outline / danger), Field with always-
  visible label + helper text, ReceiptChip (✓ + short hash + "what happened"), ReceiptDrawer,
  NudgeCard, EscalationBanner, StatusPill (live/framework/roadmap), VerifyBanner (browser-verified),
  EmergencyCard (print-optimized), CarePackRequest, DonationCard, NodeCard, LedgerRow.
- Motion: subtle, ≤ 200ms, and **fully disabled under `prefers-reduced-motion`**. No autoplay, no
  carousels, no parallax, no flashing.
- **No dark patterns:** sharing/PHI-export is opt-in, multi-step, and explained. The "off-box" state
  of any action is always shown with a plain-language label and a receipt.

---

## 3) ACCESSIBILITY — FIRST-CLASS, NON-NEGOTIABLE

This population includes elderly, low-vision, and neuropathy patients (a 75-year-old like Mary).
Accessibility is a release gate, not a nice-to-have. If a screen fails these, it does not ship.

- **WCAG 2.2 AA minimum**, AAA-leaning on contrast and text size for LocalDiabetic.
- Large default text (18px) + persistent in-app size control + OS zoom to 200% with no loss of
  content or function (reflow, no horizontal scroll).
- High-contrast mode toggle. Honor `prefers-contrast` and `prefers-color-scheme`.
- **Big tap targets (≥56px), one-handed reach** — primary actions in the lower 2/3 of the viewport on
  mobile; thumb-friendly. Forms are single-column, linear, one idea per screen.
- **Simple linear flows.** Minimal cognitive load: one primary action per screen, plain language
  (aim ≤ 6th-grade reading level), no jargon, clear "what happens next." A visible Back on every step.
- **Full screen-reader support:** semantic HTML landmarks, correct heading order, labeled controls,
  `aria-live="polite"` for nudges/receipts and `aria-live="assertive"` for escalations/emergencies,
  focus management on route change, skip-to-content link. Test with VoiceOver + NVDA.
- **Keyboard:** everything operable without a mouse; visible 3px focus ring never removed; logical tab
  order; no keyboard traps; Esc closes drawers.
- **Robustness:** works without JavaScript for the core vault read + emergency card (progressive
  enhancement); offline-first; respects `prefers-reduced-motion`; no time-limited interactions
  except the ack window, which is generous and configurable.
- Forms: errors in text (not color alone), tied to inputs via `aria-describedby`, never clear the
  user's input on error.
- **Definition of accessible-done per screen:** axe-core 0 critical violations + manual keyboard pass
  + screen-reader pass + 200% zoom pass + contrast pass.

---

## 4) LOCALDIABETIC — FRONT-END (every screen)

A warm, calm web app served **from the user's own box** (NAS), reading the 15 vault folders and
driving the Nudge + HAT-2 engines locally. Mobile-first, one-handed, large-text. **No account, no
cloud sign-in** — it's your box.

1. **Home Vault Dashboard** — the front door. Big cards: Emergency Card (always top, one tap),
   Today (next nudges + anything pending ack), Medications, Supplies (with "running low"), Appointments
   (next visit + "prep my folder"), Foot Care (daily check + streak), Family/Helpers, Care Packs,
   Receipts. Each card = title, one-line status, one big action. Bee mark, honey accents, calm.
2. **Emergency Card** — renders `00-emergency-card/EMERGENCY-CARD.md`; huge type; **Print** and **Save
   PDF**; "show on lock screen" guidance; the hypo/DKA responder instructions prominent. Works without JS.
3. **Records browser** — open any of the 15 folders, read/edit the Markdown templates in a friendly
   form view (labels + helper text), save to the box. Never uploads anywhere. Edits mint a local receipt.
4. **Medications / Supplies / Foot-care / Wound-care** — list + edit views over their folders; foot-
   care shows a daily checklist and log; supplies has a "running low → add to care pack" action.
5. **Reminders / Nudge UI** — list configured reminders (from `reminders.json`), see what's due/
   pending, **one giant tap-to-ACK button** (calls `ld_remind.py --ack <id>` via the local back-end),
   add/edit a reminder (schedule picker in plain words: "every day at 8:00", "every 2 days"), choose
   channels, set the family-escalation safety net (who, after how many minutes). Show the generic
   `nudge` text and warn (live) if it looks like PHI — never let medical detail go off-box.
6. **Care-Pack Request flow** — from `12-care-packs/CARE-PACK-REQUEST.md`: pick a need (ride, diabetic
   shoes, foot kit, wound supplies, food box, glucose supplies, pharmacy pickup, household help,
   post-hospital pack), for whom, by when, where, notes; pick a helper from `11-family-helpers`;
   submit = mints a local receipt. **Be honest:** label fulfillment "framework — not the live ride/
   shoe service yet." It organizes the ask; nothing leaves without explicit say-so.
7. **Family / Helper portal + safety net** — a generic, PHI-free view a helper can open (their own
   ntfy topic / link): "Mom's morning reminder hasn't been acknowledged — can you reach her?" Shows
   pending/escalated state, a "I've got it / mark reached" action, and the escalation receipts. Never
   shows medications, doses, or any record — only acknowledgment status.
8. **HAT-2 on-box AI helper UI** — "Help me organize" panel: Prep my appointment, Explain this letter
   in plain words, Build my shopping list. Runs the local model on the edge, writes to
   `13-organized-notes/`, shows the result with the **"organization, not medical advice — confirm with
   your clinician"** footer baked in, and surfaces the receipt (`called_hive:false, left_premises:false,
   diagnosis_given:false`). Show a clear "running on your own box, offline" indicator.
9. **Receipts view** — a readable feed of `14-receipts/*.json`: what happened, when, whether anything
   left the vault, that no diagnosis was given. Plain-language summaries + raw JSON on tap. This is the
   user's proof, on their own box.

Across all screens: a persistent **text-size control**, **high-contrast toggle**, and a small
"**Your data stays on this box**" reassurance in the footer.

---

## 5) LOCALDIABETIC — BACK-END (on the box; THE FIREWALL)

A tiny local web service on the NAS that the front-end talks to over the LAN. **No cloud. No
account. Records never leave the box.** Wrap the existing stdlib engines; don't reinvent them.

- **Vault data model:** the 15 folders are the database. Files are Markdown (human-readable) + the
  JSON receipt log in `14-receipts/`. The back-end reads/writes those files and never copies them off.
- **Reminder/nudge engine:** shell out to / import `ld_remind.py`. Endpoints (LAN-only):
  `GET /reminders` (list), `GET /pending`, `POST /reminders` (add/edit, writes `reminders.json`),
  `POST /ack {id, by}`, plus a cron/systemd timer running `ld_remind.py` every minute (already the
  live pattern). Honor the **off-box generic-only** rule and the PHI backstop refusal.
- **Sovereign delivery:** the user's OWN domain + transport. ntfy over the user's Cloudflare Tunnel
  (e.g. `ntfy.<theirdomain>`) for phone/watch; Resend for email; both carry only the generic `nudge`.
  Secrets (`RESEND_API_KEY`, `LD_WEBHOOK_URL`, helper webhook URLs) live in the box's env, never in a
  committed file. Family escalation = generic check-in to the helper's own topic.
- **On-box model:** HAT-2 via `ld_helper.py` against a local ollama endpoint on the LAN
  (`http://<edge>:11434`). The back-end exposes `POST /helper/prep-appointment` etc.; it NEVER routes
  to the hive.
- **Receipts:** every fire/ack/escalation/helper-run/edit mints a JSON receipt to `14-receipts/`.
- **THE FIREWALL (enforce structurally, not by policy):**
  - Off-box channels (`webhook`, `email`) may transmit ONLY the declared generic `nudge`/escalation
    string — never `title`, `vault_ref`, file contents, or any record. Re-scan for PHI markers before
    any off-box send and **refuse + flag** on a hit (mirror `ld_remind.scan_phi`).
  - PHI export, if ever offered, must be **explicit, user-approved, logged, receipt-backed** — never
    automatic, never a default, never a buried toggle (per `HARD-INVARIANT.md`).
  - **Fail open:** every channel isolated; a dead phone bridge can never stop the on-box log or the
    foot-check from landing. The local log is the always-works rail.

---

## 6) OPENDIABETIC — FRONT-END (the hive + the public truth surface)

Dark "proof vault" aesthetic (the live ledger palette). Three audiences: donors, node hosts, the
public.

1. **Donor portal** — donate **cash / compute / a device**, three honest paths (mirrors `MODEL.md`).
   Show the endowment math plainly ("$100 buys a GPU that earns ~$10/mo for ~5 years; ~50% net recycles
   into free gives — your seed becomes a tree"). After giving, **"watch your gift become a give"**: a
   deep link to its receipt on the ledger and the chain that follows it (`donation → asset → income →
   give → job`). Cash via Stripe (label live/roadmap honestly). No dark patterns, no fake urgency.
2. **Node onboarding ("host a rig at home")** — Frank keeps his 5090 in his living room; we route, we
   don't warehouse. Walk through register → heartbeat → lease → complete; show the worker token setup,
   the systemd snippet, and the reassurance: **"your rig only ever sees open, non-PHI work — a patient's
   records never touch it."** Surface the node's live status, jobs done, gpu-seconds donated.
3. **diabeticledger.com — the public truth surface (KEEP IT).** The hash-chained GIVING ledger,
   **verified in the visitor's browser** via Web Crypto: totals (donated / earned / given / jobs /
   gives), the chain of receipt cards color-coded by kind, a prominent **"Verify it yourself →"** button
   that recomputes every SHA-256 link, and a clear ✓ intact / ✗ broken state. "Follow your own dollar."
   No PHI ever appears here — money layer, not health layer. Link to raw `ledger.json` + source.
4. **Admin / ops** — post NON-PHI jobs (firewall-validated in the UI before submit), see nodes
   (status/heartbeat/utilization), see the compute ledger + `verify` result, append giving-ledger
   receipts (donation/asset/income/give/job) with live hash preview, and a one-click "re-verify chain."
   Every admin action that mutates a ledger shows the resulting receipt + new chain head.

Everywhere: **honest live-vs-roadmap labels** via a StatusPill — `LIVE` (compute, models, vault,
reminders, receipts, the ledger verifier) vs `FRAMEWORK / ROADMAP` (rides, shoe shipping, paid-
volunteer dispatch, the live cash rail). Never let a roadmap item read as shipped.

---

## 7) OPENDIABETIC — BACK-END (node registry, ledgers, firewall, router)

Wrap `odc.py` / `odc_server.py`; keep stdlib semantics and the exact hash chain. Add the HTTP/API
surface the front-ends need.

- **Node registry + worker contract:** the v0.2 contract is live — `register → heartbeat → lease →
  complete`. Keep bearer auth on worker mutations (`.state/worker_token`). Expose `GET /nodes` for the
  host dashboard.
- **Two hash-chained ledgers:**
  - **Compute ledger** (`receipts/ledger.jsonl`) — one `compute-receipt` per completed job,
    `phi_touched:false`, tamper-evident, `GET /ledger` + `GET /verify`.
  - **Giving ledger** (`ledger.json` behind diabeticledger.com) — `donation → asset → income → give →
    job`. Same canonical hash. Provide an append API that recomputes `prev_hash`/`hash` server-side and
    re-emits the static `ledger.json` the public verifier reads.
- **THE FIREWALL (mirror image of LocalDiabetic's):** records NEVER enter compute. On `POST /jobs/post`,
  enforce `assert_non_phi`: job `kind` in the allowed set; data ref MUST start `open:`/`synthetic:`/
  `model:` (a vault path or untyped ref is **refused 403**); PHI-marker scan refuses + flags; every
  receipt `phi_touched:false`. Donor rigs only ever see open/non-PHI work — that's what makes hosting
  in a stranger's living room safe.
- **Job router:** match queued NON-PHI jobs to available nodes (lease the next queued job; nodes
  `max_concurrent=1` today — keep it honest). The Jetson `sigedge` leases autonomously via systemd;
  preserve that.
- **Marketplace integration (roadmap-labeled):** the income leg — a node rents to research/business
  for a fee; income receipts feed the giving ledger. Build the receipt plumbing now; label the live
  marketplace billing as roadmap until it's real.
- **Receipt APIs:** `GET /ledger`, `GET /verify` (both ledgers), append endpoints for giving receipts,
  and a stable canonical-hash module shared by Python minters and the JS browser verifier so they never
  drift.

---

## 8) RECOMMENDED TECH STACK (pragmatic, honest, Cloudflare-friendly, sovereign)

Keep the local-first / no-black-box doctrine. Don't add a framework where a static file already wins.

- **diabeticledger.com (public truth surface):** KEEP AS-IS — hand-rolled static HTML/CSS/JS with the
  Web Crypto verifier, deployed on **Cloudflare Pages**. Zero build, fully auditable, verifies in-browser.
  Do not "upgrade" it into an opaque SPA.
- **OpenDiabetic donor/host/admin front-end:** **Astro** (static-first, islands only where needed) on
  **Cloudflare Pages**, styling with plain CSS variables matching the ledger palette (or Tailwind if you
  prefer — but keep the design tokens above). Light interactivity via vanilla TS / small islands.
- **OpenDiabetic API / job router / receipt append:** keep the **stdlib Python** `odc_server.py` as the
  source of truth on the NAS/rig (it's live). For any public edge surface, add thin **Cloudflare
  Workers** that proxy read-only ledger/verify and serve the static `ledger.json` — **no PHI ever
  touches the edge.** The hash module is shared/ported so Python and JS agree byte-for-byte.
- **LocalDiabetic front-end:** a tiny **local web app** served from the box. Plainest viable stack —
  static HTML + a small island framework or vanilla TS; **no cloud dependency, must work offline.**
  (If you want a component framework, Preact/Svelte are fine; avoid anything that needs a build server
  the user can't run on a NAS.)
- **LocalDiabetic back-end:** keep **stdlib Python** (`ld_remind.py`, `ld_helper.py`) + a minimal local
  HTTP wrapper (stdlib `http.server` or FastAPI if available on the box) bound to the LAN. Cron /
  systemd / Synology Scheduled Task drives the per-minute nudge tick (the live pattern).
- **Data:** the vault folders + JSON receipt logs (LocalDiabetic); `nodes.json`/`jobs.json` +
  `ledger.jsonl` + `ledger.json` (OpenDiabetic). No external DB required to start; if you add one, it
  stays on the box for LocalDiabetic and never holds PHI for OpenDiabetic.
- **Auth:** LocalDiabetic = **none** (it's your box, LAN-only). OpenDiabetic workers = **bearer token**
  (live). Admin = a single gated operator login; donor cash = Stripe (label live/roadmap honestly).
- **Delivery:** ntfy over the user's own Cloudflare Tunnel + Resend email (live). Secrets in env only.

How the existing stdlib services fit: **they ARE the back-end.** You are building the UI and the thin
API/edge glue around `ld_remind.py`, `ld_helper.py`, `odc.py`, `odc_server.py`, and the static ledger.
Do not replace them — wrap them, and never break the canonical hash or the firewall checks.

---

## 9) DELIVERABLES + BUILD ORDER

### Screen / endpoint checklist
**LocalDiabetic FE:** Dashboard · Emergency Card (print/PDF) · Records browser (15 folders) · Meds ·
Supplies · Foot-care · Wound-care · Reminders/Nudge + tap-to-ACK · Add/Edit reminder · Care-Pack
request · Family/Helper portal + safety net · HAT-2 helper panel · Receipts feed · Text-size + high-
contrast controls.
**LocalDiabetic BE:** `GET /reminders` · `GET /pending` · `POST /reminders` · `POST /ack` · per-minute
tick · `POST /helper/*` · vault read/write · receipt mint · off-box PHI guard.
**OpenDiabetic FE:** Donor portal + "watch your gift become a give" · Node onboarding · diabeticledger.com
(keep) · Admin/ops (post job, nodes, both ledgers, append receipt, verify).
**OpenDiabetic BE:** node registry · worker contract (register/heartbeat/lease/complete) · `POST
/jobs/post` (firewall) · compute ledger `GET /ledger`/`GET /verify` · giving-ledger append + re-emit
`ledger.json` · job router · shared canonical-hash module · receipt APIs.

### Build sequence (each step ships something real and receipted)
1. **Shared canonical-hash module** (Python + JS, byte-identical) + tests proving they agree. Nothing
   else is trustworthy until this is locked.
2. **diabeticledger.com polish** — it's live; make the verify flow and labels flawless and accessible.
   First public proof.
3. **LocalDiabetic Emergency Card + Dashboard read** — highest human value, works offline, no JS
   required. Accessibility-complete.
4. **Reminders/Nudge UI + tap-to-ACK + Family safety-net portal** over `ld_remind.py`. The live engine
   gets a face.
5. **HAT-2 helper panel** over `ld_helper.py` — appointment prep first (it's the founder's real use).
6. **Care-Pack flow** (organize-the-ask, fulfillment honestly roadmap-labeled).
7. **OpenDiabetic Admin/ops** over `odc_server.py` — post job (firewall), nodes, verify.
8. **Node onboarding + Donor portal** — register-a-rig walkthrough + "watch your gift become a give."
9. **Marketplace/income plumbing** (receipts now, live billing roadmap-labeled).

### Definition of Done (every meaningful action)
- ✅ Accessibility gate passes (axe-core 0 critical + keyboard + screen-reader + 200% zoom + AA
  contrast; LocalDiabetic body ≥ 18px, targets ≥ 56px).
- ✅ A **visible receipt** is shown for the action (what happened, when, whether anything left the box,
  no-diagnosis affirmed where relevant).
- ✅ The **firewall** held: LocalDiabetic sent nothing off-box but the generic string; OpenDiabetic
  refused any PHI-typed job; ledgers still `verify` ✓.
- ✅ Live-vs-roadmap labeled honestly. No overclaim.
- ✅ Works offline where it must (LocalDiabetic) / verifies in-browser (Ledger).

---

## 10) GUARDRAILS (hard, non-negotiable)

- **No diagnosis.** Organization and education only. The on-box model never diagnoses, never changes or
  suggests meds/doses. Every model output ends "confirm with your clinician." Keep the diagnosis
  backstop scan; flag and refuse if a model output trips it.
- **No PHI off-box, ever.** LocalDiabetic: records never leave the box; only the generic `nudge`/
  escalation string crosses, and only after a PHI re-scan. OpenDiabetic: records never enter compute;
  data refs must be typed `open:`/`synthetic:`/`model:`, PHI-marker scan refuses jobs, every receipt
  `phi_touched:false`. **If a feature can't honor the invariant, it doesn't ship. Full stop.**
- **Every off-box action is receipted** and hash-chained where it touches a ledger. No silent actions.
- **Honest live-vs-roadmap labeling** on every surface. LIVE: compute, models, vault, reminders, HAT-2,
  receipts, the in-browser ledger verifier. FRAMEWORK/ROADMAP: rides, shoe shipping, paid-volunteer
  dispatch, live cash/marketplace billing. Never vaporware-by-implication.
- **No dark patterns:** no pre-checked sharing, no buried PHI export, no fake urgency, no manipulative
  donation nags, no icon-only critical actions. Plain language, opt-in, reversible.
- **Clinician-escalation language** is present anywhere health content appears. We don't judge — we
  apply a declared rulebook and throw a flag if a boundary is crossed.

---

*Build it like Mary is opening it tomorrow morning, 75 years old, home from the hospital, one hand
free. Make it beautiful. Make it honest. Make every promise verifiable. We are math and code.*
```

---

**Ground-truth files this prompt was built from (all absolute):**
- `/home/swarm/Desktop/projects/localdiabetic/` — `README.md`, `WHY.md`, `MODEL.md`, `HARD-INVARIANT.md`, the 15 vault folders, `engine/ld_remind.py` (+ `reminders.json`), `helper/ld_helper.py`
- `/home/swarm/Desktop/projects/opendiabetic-compute/` — `odc.py`, `odc_server.py`, `odc_worker.py`, `COMPUTE-INVARIANT.md`, `MODEL.md`, `WHY.md`
- `/home/swarm/Desktop/projects/diabeticledger/` — `index.html`, `app.js`, `style.css`, `ledger.json` (live in-browser-verified giving ledger)

The build prompt above is the deliverable — copy-paste-ready, fully sectioned (1–10), grounded in the live stdlib engines and the canonical SHA-256 hash chain so any code an engineer or Claude Code writes will agree byte-for-byte with what is already running.
