# Methodology: Control and aesthetics are two orthogonal axes

## 0. How I got here

I built a pile of HTML tools: image color-split, pixel-level erasing, crop/rotate, 3D part-splitting and painting consoles. They share one thing in common — **they all teach a tool (or an AI) how to process an image or a model precisely, down to the pixel.**

At some point I noticed something off: **I kept sharpening the "hand", while the hand is exactly what AI lacks the least.**

So I asked a more fundamental question: **can accumulating precise control produce "artistic ability"?**

The answer is no — because these are two orthogonal things.

## 1. Separate the two axes first

| Axis | Nickname | What it is | AI's status |
|---|---|---|---|
| Control precision | Hand | Doing it right and accurately (pixels, topology, coordinates) | Relatively sufficient |
| Aesthetic judgment | Eye | Knowing whether and how to do it so it is "good" | Most lacking |

**The counter-intuitive fact**: a person who truly understands composition and light can draw something good with a broken pencil; conversely, give a machine a 0.01mm-precision CNC arm and it still cannot draw a "beautiful" line.

**Because "beautiful" is a judgment problem, not a precision problem.**

## 2. What "orthogonal" means

Two orthogonal axes = progress on one axis does **not** automatically bring progress on the other:

- I pushed the "hand" to the extreme (pixel erasing, topology-level splitting), and my aesthetic ability did not rise one bit.
- Conversely, a person with taste but no tool skills cannot execute, either.

So "precision down to the pixel" is **not a staircase toward art — it is just another road.**

## 3. Where the "eye" comes from

My answer is plain: **the eye is mine, not the AI's.**

- Deciding "whether this looks good" — I do it myself.
- Deciding "whose style to borrow" — I download, collect, and copy; copying is the fastest, most effective way to train taste.
- What I want is never "an AI that learns aesthetics", but **"an AI that reliably reproduces my aesthetics".**

## 4. The slot that is actually empty: the conductor

Between the "eye" and the "hand" there is a missing conductor:

> **Translate "what looks good to the eye" into "rules / tags / recipes the machine can consume".**

This is the key, because:

- AI copies "pixels", not "the rules behind a style".
- Feeding a reference image directly (img2img) collapses as soon as you change the angle or the subject; the style is unstable.
- Breaking the reference into a "style recipe" (color / composition / lighting / material) lets it transfer to any subject.

**This conductor is the direction all my tools should really be filling.**

## 5. The paradigm, finalized

> The human supplies the "eye" (aesthetic goal and judgment), the machine supplies the "hand" (precise execution), bridged by the "conductor" (aesthetic structuring).

```
Human (eye) ──aesthetic goal──▶  Conductor: aesthetic structuring  ──rules/tags/recipes──▶  Machine (hand)
```

## 6. What this means for sharing

- **Publishable**: paradigm, method, architecture, mind map, high-level framework.
- **Not publishable**: the concrete source code (implementation details).

The philosophy: **the method is reproducible, the implementation stays closed.** But let's be blunt — what is published is a **map**, not a **car**. Reproducing it assumes you already have the hands: native tooling, reverse engineering, local model deployment. Without those hands, you see gibberish; with them, you know exactly what it is worth. This is not a place that teaches you to build tools, and it never intended to. **What is impressive here is the person, not the AI, and not the tool.**

## 7. What is still missing (an honest boundary)

This paradigm is, for now, **an empirical summary repeatedly verified by my own tools**, not a rigorous academic proof. It lacks:

- Systematic controlled experiments (a control group vs. an aesthetics group).
- A reproducible evaluation of the "conductor" step (what kind of structuring reliably improves generation quality).
- A formal comparison with other routes (ControlNet-style controllable generation, aesthetic reward models).

These are the road from "a claim that stands" to "a rigorous paper" — but for now, establishing the claim matters more than rushing to prove it.
