# Eye-Hand Paradigm

> A methodology about why *control* and *aesthetics* are two orthogonal axes in human-machine collaboration.
> [中文版（Chinese）](README.zh.md) · Chinese and English versions are equal in status — neither is primary.

---

## TL;DR — understand it in 30 seconds

AI is great at the **hand** (precise, pixel-level execution) but weak at the **eye** (aesthetic judgment — knowing what looks good and why). Most tools keep sharpening the hand and wonder why the results still feel soulless. That is because **control and aesthetics are orthogonal**: piling up precision can never compensate for missing taste.

The fix is a division of labor: **the human supplies the eye, the machine supplies the hand, and a "conductor" bridges them** — turning "what looks good to the eye" into rules the machine can consume.

---

## One sentence

**The shortcoming of AI was never its "hand" (precise execution), but its "eye" (aesthetic judgment).**
Piling up pixel-level tools can never compensate for the missing aesthetic judgment — because these two axes are orthogonal.

---

## The diagram

![Paradigm diagram](assets/paradigm.svg)

---

## The core claim

We decompose "human-machine collaboration" into two **orthogonal** axes:

| Axis | Who does it | Example |
|---|---|---|
| **Eye** · aesthetic goal & judgment | Human | Deciding "what is good, whose style to borrow" |
| **Hand** · precise execution | Machine | Pixel-level / topology-level deterministic operations |

**Key conclusions:**
1. Accumulating control tools (the hand) does **not** automatically produce aesthetic judgment (the eye).
2. Conversely, aesthetic judgment (the eye) cannot replace precise execution (the hand).
3. Real human-machine collaboration is not "teaching the machine aesthetics", but **"the human supplies the aesthetic goal, the machine supplies precise execution"**, bridged by a "conductor".

---

## What is the "conductor" (the bridge)

Translating "what looks good in the eye" into "rules / tags / recipes the machine can consume" — this step is the empty slot most tools leave unfilled, and the very reason this paradigm holds.

```
Human (eye) ──aesthetic goal──▶  Conductor: aesthetic structuring  ──rules/tags/recipes──▶  Machine (hand)
```

---

## Instances that verified this paradigm

> Source code is not published in principle; below we provide the **mind map and high-level framework** of the source, showing that "the method is reproducible while the implementation stays closed".
> **Mind the bar**: this repository is not a tutorial. The paradigm gives you a map and a criterion, not a shortcut. To reproduce it, you must already have the hands — native tooling, reverse engineering, local model deployment. What is impressive here is the person, not the AI, and not the tool.

| Instance | Which layer | What is published |
|---|---|---|
| Pixel-level image editing tool (FwTool) | Hand | Architecture + mind map |
| 3D part-splitting / painting console | Hand | Workflow + framework |
| Local VL model extracting a "style recipe" | Conductor | Methodology |
| Aesthetic paradigm (11 dimensions + director) | Eye (as rules) | The paradigm itself |

---

## Repository layout

```
.
├── README.md            # English overview (this file)
├── README.zh.md         # Chinese overview
├── assets/
│   └── paradigm.svg     # The paradigm diagram
├── docs/
│   ├── method.zh.md     # Methodology (Chinese)
│   ├── method.en.md     # Methodology (English)
│   ├── framework.zh.md  # Mind map / high-level framework (Chinese)
│   ├── framework.en.md  # Mind map / high-level framework (English)
│   ├── experiment.zh.md # Controlled experiment log (Chinese)
│   ├── experiment.en.md # Controlled experiment log (English)
│   ├── related-work.zh.md # Related work (Chinese)
│   ├── related-work.en.md # Related work (English)
│   ├── paper.zh.md      # Full article (Chinese)
│   └── paper.en.md      # Full article (English)
├── PAPER.md             # Paper outline / roadmap
└── LICENSE
```

---

## Disclaimer

- This repository publishes **paradigm, method, and framework** — not the full source code of any tool.
- The philosophy is "the method is reproducible, the implementation stays closed" — but **reproducing it assumes you already have the hands**. This is not a place that teaches you to build tools: if you have not grown those hands yet, do not talk about playing with AI. Grabbing an off-the-shelf model or tool is never a pass to rival the "gods" — what matters is the person, not the AI.
