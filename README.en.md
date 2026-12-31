# Eye-Hand Paradigm

> A methodology about why *control* and *aesthetics* are two orthogonal axes in human-machine collaboration.
> Chinese and English versions are equal in status — neither is primary.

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
├── README.md            # Chinese-English overview (this file)
├── README.en.md         # English overview
├── assets/
│   └── paradigm.svg     # The paradigm diagram
├── docs/
│   ├── method.zh.md     # Methodology (Chinese)
│   ├── method.en.md     # Methodology (English)
│   ├── framework.zh.md  # Mind map / high-level framework (Chinese)
│   └── framework.en.md  # Mind map / high-level framework (English)
└── LICENSE
```

---

## Disclaimer

- This repository publishes **paradigm, method, and framework** — not the full source code of any tool.
- The philosophy is "the method is reproducible, the implementation stays closed" — you can reproduce the paradigm in any language.
