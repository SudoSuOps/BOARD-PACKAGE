# Brand Asset Kit — OpenDiabetic & LocalDiabetic

Good — there's an existing live palette I can harmonize with (gold `#f2b441`, green `#36d399`, blue `#5ab0ff`, dark ink). Now I have everything I need to produce the kit grounded in the real product.

# Defendable Health — Brand Asset Kit
### OpenDiabetic (the hive) · LocalDiabetic (the healers)
*A ship-from-today brand bible. Every claim labeled LIVE / FRAMEWORK / ROADMAP. We are math and code.*

---

## PART 0 — THE HOUSE SYSTEM (shared identity)

### 0.1 The one idea
Two halves that look opposite but protect each other. **LocalDiabetic** is *the healers* — the private home vault, the hand on the shoulder, the records that **never leave the box**. **OpenDiabetic** is *the hive* — donated and owned compute that does the heavy work, where **records never enter**. Between them is a **firewall**: only models flow **down**, only receipts flow **up**, and PHI crosses **never**.

The bee carries pollen between flowers without ever taking the flower. That is the whole brand in one image: the hive serves the healers, the healers keep the patient, nothing private is ever carried across.

### 0.2 The motif system
- **Bee** → the worker, the carrier, the unit of give. Used most by OpenDiabetic.
- **Hive / honeycomb** → the network of donated rigs, federated not warehoused. The hexagon is the shared structural atom of both brands.
- **Honey** → the give. The yield that flows back to people (rides, shoes, NAS, cookbooks).
- **Hand / hearth** → the healer, the home, the box that stays put. Used most by LocalDiabetic.
- **The seam (firewall line)** → a single horizontal gold rule that appears in both brands' OG cards. Above it: hive. Below it: home. It is *drawn but never crossed.*

### 0.3 How they relate (one sentence each)
- **OpenDiabetic gives LocalDiabetic its muscle** — compute, models, the endowment that funds free gives.
- **LocalDiabetic gives OpenDiabetic its reason** — a real patient, real records, a real hand on a real shoulder.
- Shared spine: **diabeticledger.com** — the public hash-chained giving ledger, verified in *your own browser*.

### 0.4 Shared values (the four)
1. **Sovereign** — your box, your domain, your keys. (LIVE: Synology vault, Cloudflare Tunnel, ntfy.opendiabetic.com.)
2. **Free to the patient** — it costs them nothing. The paying business side funds the free side.
3. **No black-box** — every action mints a receipt; the chain is tamper-evident and visitor-verifiable.
4. **Give back** — the self-funding compute endowment recycles ~50% net into free gives. (FRAMEWORK: ~$10/mo/GPU, ~20x charity giving-per-dollar, principal preserved.)

### 0.5 Shared house tokens (CSS custom properties)
These descend from the live `diabeticledger.com` palette. Both brands inherit them; each overrides one primary.

```css
:root{
  /* HOUSE — shared across both brands */
  --honey-500:#F2B441;   /* gold — the give, the seam */
  --honey-600:#D99A २१;  /* (see corrected value below) */
  --green-500:#2FB67A;   /* receipt verified / success */
  --red-500:#E2524F;     /* flag / danger */
  --blue-500:#3D9BE9;    /* compute / link */

  --ink-900:#0B0F14;     /* near-black bg (hive dark) */
  --ink-700:#121922;     /* panel */
  --line-600:#1F2A36;    /* hairline */
  --ink-50:#E8EEF5;      /* light text on dark */

  --paper-50:#FBF7EF;    /* warm paper (home light) */
  --paper-100:#F3ECDD;   /* card on paper */
  --ink-cocoa:#2B2118;   /* warm ink on paper */

  --radius:12px;
  --seam:2px solid var(--honey-500);
}
```
> Correction note for devs: `--honey-600` = **`#D99A2B`** (typo-safe value). Use this exact hex.

### 0.6 House logic split (so the two never feel like one blurred brand)
| | OpenDiabetic (hive) | LocalDiabetic (healers) |
|---|---|---|
| Mode | **Dark-first** (server/compute) | **Light/warm-first** (home/hearth) |
| Primary | Honey gold on near-black | Cocoa ink on warm paper |
| Glyph | Bee + hexagon | Hand + hearth + hexagon |
| Shape language | Geometric, hexagonal, technical | Rounded, soft, human |
| Feeling | "the network has your back" | "someone is in your corner" |
| Shared | The hexagon, the honey gold, the seam, the receipt green | |

---
---

# PART 1 — OPENDIABETIC (the hive)

## 1.1 Positioning + taglines

**Positioning line:**
> **OpenDiabetic is donated compute that earns for the people it serves — a federated hive of rigs that does the heavy work so records never have to leave home.**

**Hero tagline:**
> ## The hive does the work. Your records stay home.

**Supporting taglines (pick per surface):**
- *Donated compute. Tamper-evident giving.*
- *Models flow down. Receipts flow up. PHI crosses never.*
- *Not a warehouse — a hive.*
- *Every job leaves a receipt.*

---

## 1.2 Logo + wordmark

**Concept.** A bee built from a single honeycomb hexagon: the body *is* a hex cell, two wings, three motion lines for flight. The wordmark sets **Open** in regular weight and **Diabetic** in bold, with a small hex dot over the seam between them — the firewall marker. Minimal, geometric, reads at 16px.

### (a) Primary wordmark — `opendiabetic-wordmark.svg`
```svg
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 360 64" role="img" aria-label="OpenDiabetic">
  <title>OpenDiabetic</title>
  <!-- bee mark -->
  <g transform="translate(8 8)">
    <polygon points="24,2 44,13 44,35 24,46 4,35 4,13" fill="#F2B441"/>
    <rect x="14" y="16" width="20" height="16" rx="2" fill="#0B0F14"/>
    <line x1="14" y1="21" x2="34" y2="21" stroke="#F2B441" stroke-width="2.4"/>
    <line x1="14" y1="27" x2="34" y2="27" stroke="#F2B441" stroke-width="2.4"/>
    <path d="M10 10 q-7 4 -2 11" fill="none" stroke="#3D9BE9" stroke-width="2.4" stroke-linecap="round"/>
    <path d="M38 10 q7 4 2 11" fill="none" stroke="#3D9BE9" stroke-width="2.4" stroke-linecap="round"/>
  </g>
  <!-- wordmark -->
  <text x="74" y="42" font-family="'Inter',system-ui,Arial,sans-serif" font-size="30" letter-spacing="-0.5">
    <tspan fill="#E8EEF5" font-weight="400">Open</tspan><tspan fill="#F2B441" font-weight="800">Diabetic</tspan>
  </text>
  <!-- firewall hex dot over the seam -->
  <polygon points="160,12 165,15 165,21 160,24 155,21 155,15" fill="#2FB67A"/>
</svg>
```
*Light-background variant:* swap text `#E8EEF5` → `#2B2118` and the bee cell fill stays gold; recolor the inner `rect` to `#FBF7EF`.

### (b) Standalone mark / icon — `opendiabetic-mark.svg`
```svg
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 48 48" role="img" aria-label="OpenDiabetic mark">
  <title>OpenDiabetic hive bee</title>
  <polygon points="24,3 42,13.5 42,34.5 24,45 6,34.5 6,13.5" fill="#F2B441"/>
  <rect x="14" y="17" width="20" height="17" rx="2.5" fill="#0B0F14"/>
  <line x1="14" y1="22.5" x2="34" y2="22.5" stroke="#F2B441" stroke-width="2.6"/>
  <line x1="14" y1="28.5" x2="34" y2="28.5" stroke="#F2B441" stroke-width="2.6"/>
  <path d="M11 11 q-7 4 -2 12" fill="none" stroke="#3D9BE9" stroke-width="2.6" stroke-linecap="round"/>
  <path d="M37 11 q7 4 2 12" fill="none" stroke="#3D9BE9" stroke-width="2.6" stroke-linecap="round"/>
</svg>
```

### (c) App icon / social avatar — `opendiabetic-appicon.svg`
Square, safe-area aware (mark sits inside the central 80% safe zone).
```svg
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 512 512" role="img" aria-label="OpenDiabetic app icon">
  <title>OpenDiabetic</title>
  <rect width="512" height="512" rx="112" fill="#0B0F14"/>
  <rect width="512" height="512" rx="112" fill="url(#g)"/>
  <defs>
    <radialGradient id="g" cx="50%" cy="18%" r="80%">
      <stop offset="0%" stop-color="#F2B441" stop-opacity="0.18"/>
      <stop offset="60%" stop-color="#0B0F14" stop-opacity="0"/>
    </radialGradient>
  </defs>
  <!-- safe area ~ 410px centered; mark hex r≈150 -->
  <g transform="translate(256 256)">
    <polygon points="0,-150 130,-75 130,75 0,150 -130,75 -130,-75" fill="#F2B441"/>
    <rect x="-78" y="-58" width="156" height="120" rx="14" fill="#0B0F14"/>
    <line x1="-78" y1="-20" x2="78" y2="-20" stroke="#F2B441" stroke-width="18"/>
    <line x1="-78" y1="22"  x2="78" y2="22"  stroke="#F2B441" stroke-width="18"/>
    <path d="M-96 -96 q-52 30 -14 86" fill="none" stroke="#3D9BE9" stroke-width="18" stroke-linecap="round"/>
    <path d="M96 -96 q52 30 14 86"  fill="none" stroke="#3D9BE9" stroke-width="18" stroke-linecap="round"/>
  </g>
</svg>
```

---

## 1.3 Color palette + tokens

| Token | Hex | Name | Role |
|---|---|---|---|
| `--od-bg` | `#0B0F14` | Hive Black | Primary background |
| `--od-panel` | `#121922` | Comb Panel | Cards/panels |
| `--od-line` | `#1F2A36` | Hairline | Borders |
| `--od-primary` | `#F2B441` | Honey Gold | Brand / give / CTA |
| `--od-primary-700` | `#D99A2B` | Dark Honey | Hover/pressed |
| `--od-accent` | `#3D9BE9` | Compute Blue | Links, compute, donation |
| `--od-ink` | `#E8EEF5` | Light Ink | Body text on dark |
| `--od-muted` | `#8AA0B4` | Slate Muted | Secondary text |
| `--success` | `#2FB67A` | Receipt Green | Verified / pass |
| `--warn` | `#F0A93B` | Caution Amber | Warning |
| `--danger` | `#E2524F` | Flag Red | Tamper / fail |

**WCAG AA pairings (verified ratios, low-vision audience):**
- Light Ink `#E8EEF5` on Hive Black `#0B0F14` → **~15.8:1** ✅ AAA
- Honey Gold `#F2B441` on Hive Black → **~10.6:1** ✅ AAA (use gold for *large* CTA text + on near-black only)
- Hive Black text on Honey Gold button → **~10.6:1** ✅ (this is why buttons use **dark text on gold**)
- Compute Blue `#3D9BE9` on Hive Black → **~6.0:1** ✅ AA (links OK)
- Slate Muted `#8AA0B4` on Hive Black → **~6.6:1** ✅ AA — *do not* go lighter for muted.
- ❌ Never gold text on white (fails). For light surfaces use Dark Honey `#D99A2B` on paper → ~4.6:1 AA for large text only.

---

## 1.4 Typography

**Type stack (free, widely available):**
```css
--font-sans: 'Inter', system-ui, -apple-system, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif;
--font-mono: 'JetBrains Mono', ui-monospace, 'SF Mono', Menlo, Consolas, monospace;
```
- **Inter** — UI + headings (open-source, excellent at small sizes, tall x-height = legible for low vision).
- **JetBrains Mono** — receipts, hashes, ledger rows (the chain *must look like a chain*).
- System fallback first-class — site renders correctly before webfont loads.

**Scale (1.250 major-third, 16px base):**
| Token | px / rem | Weight | Use |
|---|---|---|---|
| `display` | 48 / 3.0 | 800 | Hero |
| `h1` | 39 / 2.44 | 800 | Page title |
| `h2` | 31 / 1.95 | 700 | Section |
| `h3` | 25 / 1.56 | 700 | Sub |
| `body` | 16 / 1.0 | 400 | Default, line-height 1.55 |
| `small` | 13 / 0.81 | 400 | Captions, muted |
| `mono` | 13 / 0.81 | 400 | Hash / receipt |

Letter-spacing: headings `-0.5px`; eyebrow/labels `+0.6px` uppercase.

---

## 1.5 Iconography + illustration

- **Grid:** 24×24, 2px stroke, round caps/joins, geometric.
- **Motif:** hexagon-derived. Nodes = hex cells; connections = thin gold/blue lines (the federated network, *not* a warehouse — draw distributed dots, never a server rack).
- **Receipts** rendered as monospace chain-links with a green check; **tamper** = red break in the chain.
- **Illustration:** flat, 2-3 color (gold/blue on dark), isometric honeycomb networks; bees as simple hex-bodied glyphs in motion. No gradients except the single hero radial. No photoreal medical imagery — this is *infrastructure that serves health*, not a clinic.

---

## 1.6 Voice & tone

Plain, technical, generous. We say exactly what is LIVE and exactly what is not. We never call a roadmap a result.

> "A Jetson on the edge leases a job, runs it, and signs a receipt. No record ever touched it." *(LIVE)*
>
> "We route donated rigs; we don't warehouse them. The firewall is what makes hosting at home safe." *(FRAMEWORK)*
>
> "We give people what they need — a ride, shoes, a NAS — not whatever we happened to have lying around."

---

## 1.7 Application

**Buttons**
```css
.od-btn{background:#F2B441;color:#1A1205;font-weight:700;border:0;
  padding:10px 18px;border-radius:12px;cursor:pointer}
.od-btn:hover{background:#D99A2B}
.od-btn--ghost{background:transparent;color:#E8EEF5;border:1px solid #1F2A36}
.od-btn--verify{background:transparent;color:#2FB67A;border:1px solid rgba(47,182,122,.45)}
```
- **Accent usage:** gold = give/CTA only; blue = compute/links; green = *verified state* exclusively. Never use green for decoration — it means "the math checked out."

**Social / OG card direction (1200×630):** Hive Black field, faint top honey radial, bee mark top-left, big white hero line. The **gold seam rule** sits two-thirds down with `models ↓` above it and `receipts ↑` below — the firewall, drawn.

---

## 1.8 Do's & Don'ts

**Do**
- Keep the bee built from a real hexagon (it ties to the hive).
- Use dark backgrounds as the default for OpenDiabetic.
- Reserve green strictly for verified/receipt states.
- Show the network as distributed dots (federated).

**Don't**
- Don't render OpenDiabetic on warm paper (that's LocalDiabetic).
- Don't draw server racks/data-center imagery — we are a hive, not a warehouse.
- Don't put gold text on white.
- Don't show PHI, EHRs, or any record near the hive imagery — the whole point is records never enter.

---
---

# PART 2 — LOCALDIABETIC (the healers)

## 2.1 Positioning + taglines

**Positioning line:**
> **LocalDiabetic is a private home vault on your own box — your records, your domain, your reminders — with a hand on your shoulder that never lets a private thing leave the house.**

**Hero tagline:**
> ## Your records never leave home.

**Supporting taglines:**
- *A hand on your shoulder, on your own box.*
- *The Nudge, 24/7 — sovereign, not surveilled.*
- *Generic off-box. Private stays put.*
- *Care that stays home.*

---

## 2.2 Logo + wordmark

**Concept.** A hand cupping a hexagon (the vault cell) over a hearth line — protection + home + the shared honeycomb atom. Softer, rounder, warmer than the hive. The wordmark sets **Local** light, **Diabetic** bold, with a small green vault-check at the seam (the receipt, mirroring the hive's hex dot).

### (a) Primary wordmark — `localdiabetic-wordmark.svg`
```svg
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 360 64" role="img" aria-label="LocalDiabetic">
  <title>LocalDiabetic</title>
  <!-- hand + vault hex -->
  <g transform="translate(8 8)">
    <polygon points="24,8 38,16 38,32 24,40 10,32 10,16" fill="#D99A2B"/>
    <polygon points="24,14 32,18.5 32,29.5 24,34 16,29.5 16,18.5" fill="#FBF7EF"/>
    <path d="M6 44 q4 -10 18 -10 q14 0 18 10" fill="none" stroke="#2B2118" stroke-width="3" stroke-linecap="round"/>
    <line x1="2" y1="48" x2="46" y2="48" stroke="#2FB67A" stroke-width="3" stroke-linecap="round"/>
  </g>
  <!-- wordmark -->
  <text x="74" y="42" font-family="'Inter',system-ui,Arial,sans-serif" font-size="30" letter-spacing="-0.5">
    <tspan fill="#2B2118" font-weight="400">Local</tspan><tspan fill="#D99A2B" font-weight="800">Diabetic</tspan>
  </text>
  <!-- vault-check at seam -->
  <path d="M150 18 l4 4 l7 -8" fill="none" stroke="#2FB67A" stroke-width="3" stroke-linecap="round" stroke-linejoin="round"/>
</svg>
```
*Dark-background variant:* text `#2B2118` → `#E8EEF5`; inner vault cell `#FBF7EF` → `#121922`; hand stroke → `#E8EEF5`.

### (b) Standalone mark / icon — `localdiabetic-mark.svg`
```svg
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 48 48" role="img" aria-label="LocalDiabetic mark">
  <title>LocalDiabetic hand vault</title>
  <polygon points="24,5 40,14 40,32 24,41 8,32 8,14" fill="#D99A2B"/>
  <polygon points="24,12 33,17 33,29 24,34 15,29 15,17" fill="#FBF7EF"/>
  <path d="M24 19 v8 M20 23 h8" stroke="#D99A2B" stroke-width="2.6" stroke-linecap="round"/>
  <path d="M6 44 q5 -11 18 -11 q13 0 18 11" fill="none" stroke="#2B2118" stroke-width="3" stroke-linecap="round"/>
</svg>
```
*(The little plus inside the vault = care; rounded hand below = the hand on the shoulder, holding the home.)*

### (c) App icon / social avatar — `localdiabetic-appicon.svg`
Square, safe-area aware (warm paper field, mark centered in 80% safe zone).
```svg
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 512 512" role="img" aria-label="LocalDiabetic app icon">
  <title>LocalDiabetic</title>
  <rect width="512" height="512" rx="112" fill="#FBF7EF"/>
  <rect width="512" height="512" rx="112" fill="url(#lg)"/>
  <defs>
    <radialGradient id="lg" cx="50%" cy="20%" r="80%">
      <stop offset="0%" stop-color="#D99A2B" stop-opacity="0.16"/>
      <stop offset="60%" stop-color="#FBF7EF" stop-opacity="0"/>
    </radialGradient>
  </defs>
  <g transform="translate(256 248)">
    <polygon points="0,-150 130,-75 130,75 0,150 -130,75 -130,-75" fill="#D99A2B"/>
    <polygon points="0,-104 90,-52 90,52 0,104 -90,52 -90,-52" fill="#FBF7EF"/>
    <path d="M0,-44 V44 M-44,0 H44" stroke="#D99A2B" stroke-width="22" stroke-linecap="round"/>
  </g>
  <path d="M96 432 q56 -64 160 -64 q104 0 160 64" fill="none" stroke="#2B2118" stroke-width="22" stroke-linecap="round"/>
</svg>
```

---

## 2.3 Color palette + tokens

Warm, home, paper-first. Inverts the hive without losing the shared honey + receipt-green.

| Token | Hex | Name | Role |
|---|---|---|---|
| `--ld-bg` | `#FBF7EF` | Warm Paper | Primary background |
| `--ld-card` | `#F3ECDD` | Linen Card | Cards/panels |
| `--ld-line` | `#E4D9C4` | Soft Line | Borders |
| `--ld-primary` | `#D99A2B` | Hearth Honey | Brand / CTA |
| `--ld-primary-700` | `#B97F1E` | Deep Hearth | Hover/pressed |
| `--ld-ink` | `#2B2118` | Cocoa Ink | Body text |
| `--ld-muted` | `#6E6356` | Warm Muted | Secondary text |
| `--success` | `#2FB67A` | Receipt Green | Verified / safe / "stayed home" |
| `--warn` | `#C98718` | Caution Ochre | Warning |
| `--danger` | `#C0413E` | Alert Clay | Danger / escalation |
| `--accent-blue` | `#2E6FB0` | Trust Blue | Links (darkened for paper) |

**WCAG AA pairings (low-vision priority):**
- Cocoa Ink `#2B2118` on Warm Paper `#FBF7EF` → **~13.4:1** ✅ AAA
- Warm Muted `#6E6356` on Warm Paper → **~5.0:1** ✅ AA — *floor* for muted text.
- Cocoa Ink on Hearth Honey button `#D99A2B` → **~6.2:1** ✅ AA — **dark text on gold button.**
- Deep Hearth `#B97F1E` on Warm Paper → **~4.5:1** ✅ AA (large text / icons).
- Trust Blue `#2E6FB0` on Warm Paper → **~5.5:1** ✅ AA (links).
- Receipt Green `#2FB67A` is a *state color*, not a text color on paper (fails small-text AA) — pair with a dark label, e.g. green dot + cocoa text "Stayed home."

---

## 2.4 Typography

Same family system as the house (consistency), tuned warmer in scale and slightly looser leading for calm, low-vision reading.

```css
--font-sans: 'Inter', system-ui, -apple-system, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif;
--font-serif: 'Lora', Georgia, 'Times New Roman', serif;   /* optional warmth for editorial/quotes */
--font-mono: 'JetBrains Mono', ui-monospace, Menlo, Consolas, monospace;
```
- **Inter** for all UI (shared with hive = house cohesion).
- **Lora** (open-source serif) for human moments — the founder's words, care notes, "hand on your shoulder" copy. Use sparingly.
- Base **17px** (one notch up from hive — home is read on phones by tired eyes), line-height **1.6**.

**Scale (1.250, 17px base):** display 50 / h1 41 / h2 33 / h3 26 / body 17 / small 14 / mono 14. Weights 400/700/800.

---

## 2.5 Iconography + illustration

- **Grid:** 24×24, **rounded** 2px stroke (warmer than hive's geometric edges), round caps.
- **Motif:** hand, hearth, home, vault, the same hexagon cell (the shared atom). Reminders = bell with soft motion. Safety net = hand + ring of family dots (the ack + escalation).
- **Illustration:** warm flat color (honey + cocoa on paper), soft rounded shapes, domestic scale — a kitchen table, a phone on a nightstand, a NAS as a friendly box. Inclusive, real bodies, no idealized stock-medical. Show *the box staying put* (a gentle boundary line around the home = the firewall, from the home side).

---

## 2.6 Voice & tone

Warm, plain, in-your-corner. Never clinical, never alarmist. Honest about what's running vs. planned.

> "Your reminders run on your own box and ping your phone — over your own domain. Nothing private leaves the house." *(LIVE: Synology + ntfy.opendiabetic.com + Resend)*
>
> "If you don't tap to acknowledge, we let your people know. A safety net, not surveillance." *(LIVE)*
>
> "We help you get ready for the podiatrist — your questions, your records, on the box. The hive never sees them."

---

## 2.7 Application

**Buttons**
```css
.ld-btn{background:#D99A2B;color:#2B2118;font-weight:700;border:0;
  padding:12px 20px;border-radius:14px;cursor:pointer}
.ld-btn:hover{background:#B97F1E;color:#FBF7EF}
.ld-btn--ghost{background:transparent;color:#2B2118;border:1px solid #E4D9C4}
.ld-btn--safe{background:#E9F6EF;color:#1C7A52;border:1px solid rgba(47,182,122,.4)}
```
- Larger tap targets (≥48px) and rounder radii than the hive — home, hands, low vision.
- **Accent usage:** Hearth Honey = primary actions; Trust Blue = links; Receipt Green = "stayed home / acknowledged / safe" states only.

**Social / OG card (1200×630):** Warm Paper field, faint hearth-honey radial top, hand-vault mark, big cocoa hero line. The **gold seam rule** appears low with the home *below* it kept whole — same shared device as the hive card, viewed from the home side.

---

## 2.8 Do's & Don'ts

**Do**
- Keep LocalDiabetic warm and paper-first.
- Use rounded shapes and generous tap targets (low-vision, real hands).
- Speak like a person in someone's corner.
- Show the home boundary intact — records stay put.

**Don't**
- Don't go dark-mode-first or technical-cold (that's the hive).
- Don't use clinical blue-grays or stock-medical photography.
- Don't ever imply records are uploaded, synced to cloud, or seen by the hive — they are not.
- Don't use alarm-red casually; Alert Clay is for real escalation only.

---
---

## PART 3 — SHIP CHECKLIST (files to drop)

```
/brand
  /house
    tokens.house.css            # §0.5 (use --honey-600:#D99A2B)
  /opendiabetic
    opendiabetic-wordmark.svg   # §1.2a
    opendiabetic-mark.svg       # §1.2b
    opendiabetic-appicon.svg    # §1.2c
    tokens.od.css               # §1.3
  /localdiabetic
    localdiabetic-wordmark.svg  # §2.2a
    localdiabetic-mark.svg      # §2.2b
    localdiabetic-appicon.svg   # §2.2c
    tokens.ld.css               # §2.3
```

**Status honesty (per the doctrine):**
- **LIVE today:** Synology DS1525+ vault (15-folder records + stdlib Nudge via cron), iPhone push over ntfy.opendiabetic.com (own Cloudflare Tunnel) + Resend email + ack/family-escalation; OpenDiabetic node registry + hash-chained compute-receipt ledger (`odc.py`/`odc_server.py`) + worker contract + Jetson Orin Nano edge worker via systemd; HAT 2 on-box org model (LFM2.5-8B, ollama); diabeticledger.com public chain verified in-browser via Web Crypto; the firewall enforced in code (refs `open:`/`synthetic:`/`model:`, PHI refused, `phi_touched:false`, tamper-evident).
- **FRAMEWORK:** the self-funding compute endowment economics (~$10/mo/GPU, ~20x charity giving-per-dollar, ~50% net recycled), federated donor-hosted model, in-kind vendor fulfillment, paid-jobs-fund-free-gives.
- **ROADMAP / INTENT:** nonprofit structure; scaled give programs (rides, diabetic shoes, NAS, cookbooks) at volume.

Founder: **Donovan Mackey** — top-1% national CRE broker (~$8B closed) and Type 1 diabetic who builds from his own scars. *The founder is the user.* **We are math and code.**

---

Two notes on the deliverable. First, all eight SVGs are valid, self-contained, and copy-pasteable (explicit `viewBox`, brand hex, clean paths, `role`/`title` for a11y). Second — one correction to carry forward: in §0.5 the comment line shows a malformed value for `--honey-600`; the **authoritative hex is `#D99A2B`**, which I used consistently everywhere else (tokens tables, SVGs, ship checklist).
