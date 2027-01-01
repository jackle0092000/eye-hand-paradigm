# Source mind map and high-level framework (source code not published)

> This file publishes the **mind map and high-level framework** of the tools, to demonstrate "the method is reproducible while the implementation stays closed".
> It contains no complete source code that can be compiled or run directly.
> **Mind the bar**: this is not a tutorial. The framework gives you a map, not a shortcut. To reproduce it, you must already have the hands — native tooling, reverse engineering, local model deployment. What is impressive here is the person, not the AI, and not the tool.

## 1. Pixel-level image editing tool (FwTool)

### Mind map

```
FwTool
├── Input layer
│   ├── Pass-through (PNG/JPG/BMP/TIFF)
│   └── Format decode (WebP / AVIF / HEIC / JXL → PNG)
├── Edit layer
│   ├── Color-split: multi-color brush → region marking → export blocks[]
│   ├── Erase: rect / lasso multi-mark → job.json → LaMa inference
│   └── Pixel-level filter: crop / rotate / flip / brightness-contrast-saturation
├── Export layer
│   ├── Native: WebP / PNG / JPG / BMP / TIFF
│   └── External: JXL / AVIF (ffmpeg / GIMP)
└── Bridge layer
    ├── Local loopback marking page (browser ↔ local)
    └── fwtool:// protocol (web button ↔ local exe)
```

### High-level framework (architecture points, not code)

1. **Local-first**: all processing happens on-machine; images never leave the machine.
2. **Protocol bridge**: the web UI talks to a local executable via a custom protocol (`fwtool://`); the web page only "marks", execution is delegated locally.
3. **JSON as the task description**: erase/split results are saved as structured JSON (`blocks[]`, `actions[].bbox`), decoupled from the executor.
4. **Single-image processing, no batching**: process one image at a time; the less code, the better.

---

## 2. 3D part-splitting / painting console

### Mind map

```
3D split & paint
├── Input: STL / GLB / 3MF model
├── Split: by face / by connected region (topology-level, not pixel-level)
│   ├── Topology check (detect islands / non-manifold faces)
│   └── Delete blocks (remove faces by selection)
├── Color: assign colors to parts
└── Output: 3MF / STL (for printing)
```

### High-level framework (architecture points)

1. **Topology-level control**: in 3D, the "hand"'s precise execution is topology (faces / connected regions), not pixels — the same paradigm expressed in another dimension.
2. **Check before split**: run a topology check first to detect islands and defects, avoiding unprintable parts.
3. **Closed-shell with pegs** (optional, on demand): assemble split parts via peg structures.

---

## 3. Local VL extracting a "style recipe" (the conductor)

### Mind map

```
Local VL (multimodal model)
├── Input: reference image (on-machine, never leaves)
├── Extraction: look at image → output structured text
│   ├── Color (primary / contrast / luminance)
│   ├── Composition (shot / angle / negative space)
│   ├── Lighting (light direction / light-dark relation)
│   └── Material (texture / finish)
└── Output: style recipe (plain text, reusable / accumulate-able)
```

### High-level framework (architecture points)

1. **Image never leaves the machine**: the reference image only passes through the local model; the output is text (text may be uploaded, stored, and reused).
2. **The essence of the "conductor"**: turning "what looks good" (an image) into "rules the machine can consume" (a text recipe) — the most critical slot of the paradigm.
3. **Decoupled from the "hand"**: the recipe is independent of the generator, and can feed any generation tool (ComfyUI / txt2img / img2img).

---

## 4. Aesthetic paradigm (eye → rules)

### Mind map

```
Aesthetic paradigm
├── 11 dimensions (composition / color / lighting / material / mood ...)
├── Director (directs the overall direction and trade-offs)
└── Output: executable prompt / workflow assets
```

### High-level framework (architecture points)

1. **Turn aesthetics from "feeling" into "rules"**: collected reference images must be broken into tags / weights the AI can consume, not another MD for humans to read.
2. **The eye is yours; rule-making goes to the tool**: you judge "good or not"; the tool solidifies that judgment into reusable assets.
