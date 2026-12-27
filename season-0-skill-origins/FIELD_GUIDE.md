# Season 0 Field Guide — Skill Origins (`centaur-skills`)

[&larr; Read the Season 0 Comic Slides](README.md) | [Series Home](../README.md) | [Try the 6-Skill Pack (`centaur-skills`)](https://github.com/TheGalaxy404/centaur-skills) | [Season 1 Field Guide &rarr;](../season-1-constellation/FIELD_GUIDE.md)

Every strip in **Season 0: Skill Origins** dramatizes a real workflow failure encountered before `constellation-eval` existed—and the portable Markdown skill built to cure it. Below is the engineering breakdown of **what each skill does, how it works under the hood, what bottleneck hit us, how we overcame it**, and the **comparative benchmark results** (`Core 3` and `Core 4`, excluding usage/billing data).

---

## Episode-by-Episode Engineering Breakdown

### Origin #1 — The Empty `.gdoc` Envelope (`ag-bridge`)
* **What It Does & How It Works:** Provides a clean, human-triggered cross-device state and review-bus bridge between mobile and desktop AI environments. Instead of auto-looping agents or pasting sprawling chat transcripts, each node writes concise pure-Markdown status capsules to a shared text bus, mirrored to a local cold backup with explicit hash parity checks.
* **The Bottleneck:** Early cross-device handoffs relied on cloud-synced Google Drive desktop shortcut stubs (`.gdoc` / `.gsheet` virtual pointers). Opening those `0 KB` stubs directly through native desktop file readers produced empty pointer envelopes and triggered desktop language-server crashes (`exit code 2`), while manual copy-pasting of full chat logs burned context and introduced drift.
* **How We Overcame It:** Replaced cloud shortcuts with a strict **pure-Markdown review bus** (`push` / `pull` on explicit human command), a hard guard forbidding native reads on `.gdoc` / `.gsheet` stubs (routing cloud exports strictly through dedicated read-only CLIs), and a compact index map (`INDEX_MAP.md`) so nodes pull only exact changed Markdown notes rather than entire histories.

### Origin #2 — Cite the Line, Not the Vibe (`audit-x`)
* **What It Does & How It Works:** Acts as an epistemic calibration lock and turn-by-turn auditor (`/audit-1`, `/audit-5`, `/audit-10`, `/checkpoint`). Enforces a Warm-Rigorous (`-R`) register—`0%` false validation and `0%` effusive RLHF agreement openers decoupled from natural conversational clarity—alongside the **`O.C.R.E.`** verification sequence (`Observe -> Collect -> Respond -> Elaborate [Conditional]`).
* **The Bottleneck:** Across long 80+ turn conversations, models gradually hallucinated prior agreements (*"As we agreed on Turn 4..."*), drifted away from early constraints, and used confident conversational prose to mask unverified assumptions.
* **How We Overcame It:** Mandated **quote-first line receipts** (*"Cite the line, not the vibe"*) so no claim survives audit without verbatim text or tool output, added deterministic `/checkpoint` compaction capsules to anchor verified state, and turned the model's own audit lens back onto its prior turns.

### Origin #3 — The 3-Hat Dreamies Treaty (`casework-advocate` / 3-Hat Jurisdiction Router)
* **What It Does & How It Works:** Enforces strict role separation across incompatible operational domains (`Hat 1`, `Hat 2`, `Hat 3`), paired with structured contemporaneous note intake, compact 30-second walk-in glance cards, and deterministic script-backed arithmetic reconciliation instead of LLM guesswork.
* **The Bottleneck:** Mixing multiple roles and conflicting rulebooks inside one prompt caused **role bleed**—the model blended operational shortcuts with compliance constraints and guessed arithmetic figures "by vibes" instead of obeying immutable rules.
* **How We Overcame It:** Enforced **one hat at a time** (explicitly switching context per task), decoupled raw immutable numbers and statutory/policy rules into deterministic external calculators and verification cards, and kept an explicit access/routing index so every rule stayed auditable.

### Origin #4 — The Creativity Dome (`sandbox-brainstorm`)
* **What It Does & How It Works:** Provides an isolated 7-mode creative ideation engine (`/sandbox`, `/wargame`, `/theory`, `/creative`, `/build`, `/philosophy`, `/random`), a 5-lens forced-vote advisory panel (`/panel`), a `25%–100%` creativity dial, and an `O(1)` ephemeral scratchpad that vents speculative tangents cleanly once exploration ends.
* **The Bottleneck:** Strict auditing prevents drift, yet clamping creativity to `0%` kills lateral exploration—while letting wild `/sandbox` ideas or stray screenshots stay inside the main context window permanently poisons subsequent engineering work with speculative noise.
* **How We Overcame It:** Enclosed wild brainstorming inside a virtual **glass dome**: speculative sessions run cleanly in isolation, raw visual noise is flattened through masked text extraction (`mask-media`), useful insights are audited before promotion back into permanent skills, and leftover sandbox clutter is vented straight into the `#47` scratch bin to reset drift back to `0%`.

### Origin #5 — The Pre-Flight Linter (`skill-setup`)
* **What It Does & How It Works:** Packages the multi-skill suite for portability across different machines and assistants via an interactive `/setup` parameter wizard (`user_parameters.template.md`), a single-file cartridge builder (`build_cartridge.py`), and a 6-point pre-flight host linter (`lint_skills.py`).
* **The Bottleneck:** Sharing personal workflow skills directly risked leaking hardcoded local paths, uncustomized defaults, stray `.tmp` clutter, UTF-8 BOM encoding glitches, or cross-platform drift between desktop folders and single-file cloud cartridges.
* **How We Overcame It:** Generalized every skill around clean placeholders, automated deterministic pre-flight linting (`0` hardcoded paths, `0` `.tmp` files, `0` personal literals, strict ASCII/UTF-8 hygiene) in CI, and verified that compiled cartridges stay strictly synchronized with the modular skill tree.

### Origin #6 — 37 Screenshots Into One Card (`vault-ops`)
* **What It Does & How It Works:** Compacts high-volume multimodal bursts (dozens of screenshots, logs, and multi-page PDFs) into lean, structured Markdown scalar ledgers and 1-hop/2-hop reference vaults governed by a strict **3-Tier Privacy Matrix** (scrubbing direct PII while preserving technical/structural invariants).
* **The Bottleneck:** Feeding `37` raw screenshots and `23` PDFs directly into context overloaded local VRAM and diluted attention—yet over-aggressive naive summarization threw away exact numerical invariants and damaged downstream reasoning ("lossy over-distillation").
* **How We Overcame It:** Built a **two-stage compaction pipeline**: raw media is transcribed offline and compressed into deterministic scalar cards while preserving an audited **intermediate representation** rich enough to keep structural invariants intact—which directly motivated building the automated invariant harness in **Season 1 (`constellation-eval`)**.

---

## Comparative Benchmark Results (`Core 3` & `Core 4` — Zero Usage Metrics)

Once `constellation-eval` existed, the six `centaur-skills` modules were stress-tested live on a single consumer 16 GB GPU (`openai/google/gemma-4-26b-a4b-qat`, `-M responses_api=false`, permuted YAML slots, `0` truncations):

### 1. Core 3A / 3B — 6-Skill Disambiguation & 1-Hop vs. 2-Hop Routing (`n = 160`)

| Evaluation Track | Split / Condition | Pass Rate | Blind Prompts (`blind_mg`) | `vault-ops` F1 | Cross / Dual / `NONE` False Triggers |
| :--- | :--- | :---: | :---: | :---: | :---: |
| **Core 3A — Cloud Suite (`70` prompts)** | Permuted 6-skill YAML descriptions | **`70/70 (100.0%)`** | **`12/12 (100%)`** | **`1.000`** | **`0`** |
| **Core 3A — Desktop Suite (`70` prompts)** | Permuted 6-skill YAML descriptions | **`69/70 (98.6%)`** | **`11/12 (91.7%)`** | **`0.952`** | **`0`** |
| **Core 3B — `vault-ops` Hop Gate (`20` prompts)** | 1-hop vs. single-file 2-hop resource fetch | **`20/20 (100.0%)`** | **`4/4 (100%)`** | — | **`0`** |

*Key Takeaway:* Separating clear trigger boundaries across all six skills eliminated overlap and role bleed (`159/160 = 99.4%` aggregate across live permuted prompts, with `0` false multi-skill triggers).

### 2. Core 4 — `vault-ops` 3-Tier PII Scrubbing & Multimodal OCR A/B (`n = 20`: `12` Text + `8` Rendered JPEG)

| Inference Mode (`-c 8192`, `max_tokens = 6144`) | Strict Suite Pass [95% CI] | Tier-A/C PII Leaks (`86` targets) | Tier-B Invariants Preserved (`111` targets) | Hallucinated Digits | Relative Speed |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Thinking ON (`default`, `<thought>` active)** | **`20/20 (100.0%) [84–100%]`** | **`0 / 86 (0.0%)`** | **`111 / 111 (100.0%)`** | **`0`** | `1.0×` baseline |
| **Thinking OFF (`reasoning_effort = "none"`, `R = 0`)** | `18/20 (90.0%)` | **`6 / 86` leaks** *(on `C4-IMG-02`)* | `111 / 111 (100.0%)` | **`0`** | **`9.6×` faster** |

*Key Takeaway (The Thinking-Mode PII Law):* Disabling reasoning tokens accelerates non-sensitive OCR nearly `10×` with zero digit hallucinations—but leaked `6` PII tokens on a dense synthetic image fixture (`C4-IMG-02`). Zero-leak multimodal PII redaction empirically requires `<thought>` active with `max_tokens >= 6144` (enforced programmatically in `PiiThinkingPolicy` inside `constellation-eval`).

---

[&larr; Back to Season 0 Comic Slides](README.md) | [Continue to Season 1 Field Guide &rarr;](../season-1-constellation/FIELD_GUIDE.md)
