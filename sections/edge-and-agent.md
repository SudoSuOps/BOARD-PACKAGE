# The Edge Box & the Right-Sized Agent

*One box if we can. A small, focused model that adds value — not complexity.*
*Anchored to what's proven: a Jetson Orin Nano running an 8B model on-box today.*

---

## The edge box: collapse it to one appliance where we can

The member kit shouldn't be a pile of gear. The win is **one box that does storage AND
compute** — the vault and the private helper in a single appliance the member plugs in once.

| Option | Storage | CPU | GPU / AI | Best for | Status |
|---|---|---|---|---|---|
| **Phone only** | — | — | (cloud-free reminders) | The free on-ramp, everyone | **LIVE** |
| **Synology NAS** | ✅ big | ✅ | iGPU / light | The vault + dashboard + camera platform | **LIVE** |
| **Jetson Orin Nano (~$250)** | small (NVMe) | ✅ | ✅ CUDA, low-power | A dedicated private-AI "bee" alongside the NAS | **LIVE** (runs LFM2.5-8B today) |
| **Mac mini (M4 / M4 Pro)** | NVMe 256GB–2TB | ✅ Apple Silicon | ✅ **unified memory** 16–64GB + Neural Engine (MLX / ollama) | The turnkey "it just works" one-box; native to the members' iPhone + Watch | **CANDIDATE** (strong) |
| **Minisforum / mini-PC** | NVMe + SATA | ✅ AMD Ryzen | ✅ Radeon iGPU + Ryzen-AI NPU; OCuLink eGPU option | Value x86 all-in-one; flexible, upgradable | **CANDIDATE** |
| **Zima-class (ZimaCube / ZimaBoard 2)** | ✅ bays + NVMe | ✅ x86 | ✅ slot for a GPU | Storage-forward all-in-one: vault + helper in ONE box | **CANDIDATE** (eval next) |

### Unified memory — why the small box punches up

The reason a tiny, silent, low-power box can run a real model is **unified memory**: on
Apple Silicon (and modern AMD APUs) the CPU, GPU, and AI engine share one memory pool, so
the model isn't bottlenecked by a small discrete-GPU VRAM. A **Mac mini M4 with 24–32GB**
runs an 8B helper comfortably and stretches to larger models — **no separate graphics card,
near-silent, ~10–30W.** That collapses "storage + CPU + GPU" into a single appliance the
size of a sandwich. It is the cleanest expression of the one-stop-shop box.

**The pick, by member:** phone (free) → NAS (the vault platform) → **a unified-memory mini
(Mac mini / Minisforum) as the turnkey all-in-one** for members who want one quiet box that
does everything → Jetson where ultra-low-power/cost matters → Zima-class where big local
storage bays lead. We default each member to the **simplest box that meets their need** — and
the Mac mini is the strongest "it just works, and it's already in your Apple world" answer.

> Honest line: the **Jetson + 8B is proven today**. Mac mini / Minisforum / Zima are
> **strong candidates we evaluate next** (clean the rig, benchmark a small model, confirm
> power/thermals) before any member gets one. We never ship hardware we haven't walked.

> Honest note: the Jetson path is **proven today**; the Zima-class all-in-one is a
> **next-up evaluation** (clean the rig, benchmark a small model, confirm thermals/power)
> before we ship it to a member. We don't put a member on hardware we haven't walked.

## The agent: small, focused, and it ships value — not complexity

The temptation in AI is to reach for the biggest model. For this job that's backwards. The
member's helper does **organization, not diagnosis**: plain-language a letter, build a
shopping list from a food plan, prep questions for the podiatrist, tidy the records. That is
a **small-model job**, and a small model does it faster, cheaper, and fully private on a
$200–$250 box.

**The right size (the sweet spot):**
- **1–3B** (Llama 3.2 3B, Qwen2.5 3B, Gemma 2 2B, LFM2): snappy on modest hardware/CPU —
  great for templating, lists, reminders, light plain-language. The default for the lean box.
- **7–8B** (LFM2.5-8B — *what we run on the Jetson today*, Llama 3.1 8B, Qwen2.5 7B): better
  at organizing a messy document and prepping questions. The sweet spot where the box has the
  RAM/GPU. **We do not go bigger** — a 70B needs a datacenter and is **no better** at the
  simple job. Bigger = cost, heat, latency, and complexity with no member win.

**The right type — one agent, not a swarm:** on the member's box, a **single focused
"Diabetic Life Organizer"** with tight guardrails (never diagnoses, always says "confirm
with your clinician," writes a receipt for every action) and a few tools (read a vault file,
write an organized note, build a list). That's it. **No multi-agent sprawl on the edge** —
that's complexity that breaks at 2am in a stranger's kitchen. Reliability > cleverness.

## The architecture principle that keeps it simple

**Simplicity lives on the edge; complexity lives in the hive — where it's safe.**

- **On the member's box:** one small model, one focused agent, doing real organization on the
  member's own data. Simple, private, reliable. (This is HAT 2 — proven today.)
- **In the hive (OpenDiabetic compute):** the heavy lifts — fine-tuning the open diabetic
  models, hosting bigger open models, running research workloads, multi-agent pipelines. Big
  and complex, but it **never touches a record** (the firewall). The hive does the hard work
  so the edge can stay simple.

That split is the whole design: the member gets a quiet box that just helps; the complexity
that makes the models good is carried by the donated compute, out of the member's way and out
of reach of their data. **Right-sized hardware, right-sized intelligence, real-world utility.**
