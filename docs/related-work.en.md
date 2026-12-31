---
title: Related Work
type: paper-section
tags: [eye-hand paradigm, control vs aesthetics, ControlNet, aesthetic scoring]
source: local original (literature verified 2026-12-31)
status: active
---

# Related Work: how academia sees "control vs aesthetics"

> Goal: position the claim "control and aesthetics are orthogonal" within 2026's latest research, showing it is not an isolated idea but an active direction independently corroborated by multiple parties.
> Literature verified 2026-12-31 (sources: CVPR 2026 / NeurIPS 2026 / FAccT 2026 / arXiv / NIPS 2025).

## One-line conclusion

**The latest 2026 research independently corroborates, from three directions, the same thing: control (hand) and aesthetics (eye) are two orthogonal axes and cannot substitute for each other.**

---

## 1. Direction 1 — controllable generation (ControlNet family): the extreme of the "hand", but aesthetics is a different matter

| Paper | Finding | Meaning for this paradigm |
|---|---|---|
| CVPR 2026 "x0-Supervision" | ControlNet's ε-loss is suboptimal; supervising x0 accelerates convergence and improves both quality and control fidelity | The "hand" (control) can still be optimized — but what is optimized is "control precision", not "aesthetics" |
| NIPS 2025 "CPO" | Preference optimization over control signals (vs images) has lower variance and better controllability | The "hand" problem is solved at the "control signal" layer, unrelated to "aesthetics" |
| CVPR 2026 "DIAE" | **Converts vague aesthetic instructions into explicit control signals (HSV + contour + text)**, +17.4% LAION score | ⚠️ The key one: academia is starting to "turn aesthetics into control signals" — the academic version of this paradigm's "conductor" |

**Key insight**: the ControlNet family keeps polishing the "hand" (control precision, convergence), but new work like DIAE has realized that — **no matter how strong the "hand" is, "aesthetics" must first be translated into "control signals" to be usable**. This is an independent confirmation of the "conductor" link in this paradigm.

## 2. Direction 2 — aesthetic scoring (reward models): the quantification of the "eye", but full of bias

| Paper | Finding | Meaning |
|---|---|---|
| FAccT 2026 "LAION-Aesthetics audit" | The LAION-Aesthetics Predictor (LAP) **systematically biases toward Western / realistic / male gaze** — it is not a neutral judge | Machine "eye" is biased — supporting "the eye belongs to the human" |
| NeurIPS 2026 "Beyond a Single Score" | Four aesthetic predictors score six subcultures wildly differently; **the choice of predictor is itself a stance on whose visual language is rewarded** | A single aesthetic score is unreliable; aesthetics must be decentralized and returned to humans |
| Semi-DPO (2026 report) | Uses a "jury" of five scoring models to filter data, covering multiple aesthetic dimensions | The "eye" needs multiple dimensions, not one score |

**Key insight**: academia is itself **pushing back against "replacing aesthetic judgment with AI scores"** — aesthetic predictors are culturally biased and mutually contradictory. This strongly supports the paradigm's core claim from the opposite direction: **the "eye" should not be handed to the machine; it belongs with the human.**

## 3. Direction 3 — where this paradigm sits (the gap)

Combining the above reveals a clear **gap**:

```
Academic status quo:
  - "Hand" (ControlNet family): done extremely well, but only controls precision, not aesthetics
  - "Eye" (reward-model family): tries to quantify aesthetics, but biased and contradictory
  - "Conductor" (DIAE etc.): just emerging, turning aesthetics into control signals

The gap this paradigm fills:
  - An explicit division of labor: human keeps the "eye", machine supplies the "hand", a "conductor" bridges them
  - Emphasizes "control and aesthetics are orthogonal" — accumulating tools cannot compensate for aesthetic judgment
```

**This explicit division-of-labor claim is not yet systematically proposed in academia.** That is where this paradigm can contribute as a paper / article.

---

## 4. Meaning for a paper (honest assessment)

| Conclusion | Note |
|---|---|
| The claim has academic backing | Not isolated — an active direction across multiple 2026 top venues |
| But the paradigm lacks evidence | Only Round-1 controlled experiments (single sample), far from a rigorous paper |
| Differentiated contribution is clear | "Control vs aesthetics orthogonal + eye with the human + conductor bridge" is a gap |

**Next step**: thicken the Round-1 data (multi-sample) + add "eye"-axis quantification, then combine with this related-work survey to qualify as a paper.

---

## Appendix: literature list (verified 2026-12-31)

| # | Paper | Venue | Topic |
|---|---|---|---|
| 1 | x0-Supervision for Controllable Generation | CVPR 2026 | ControlNet loss optimization |
| 2 | CPO: Condition Preference Optimization | NIPS 2025 | Control-signal preference optimization |
| 3 | DIAE: Dual-Conditioned Aesthetic Enhancement | CVPR 2026 (arXiv 2603.11556) | Aesthetics → control signals, LAION +17.4% |
| 4 | The Algorithmic Gaze of LAP | FAccT 2026 (arXiv 2601.09896) | LAION-Aesthetics bias audit |
| 5 | Beyond a Single Score | NeurIPS 2026 | Subcultural aesthetic-score bias |
| 6 | Semi-DPO (multi-jury data filtering) | 2026-05 report | Multi-dimensional aesthetic scoring |
