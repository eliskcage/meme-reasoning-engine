# meme-reasoning-engine

> **The visual cortex.** An organ of the empire. Lives next to `shape-eye/` — not inside it.
> The eye sees the world in shapes. The cortex turns those shapes into thoughts.
> Memes are the vocabulary. Node-pairs are the syntax. The brain is the result.

```
   ┌──────────────┐         ┌──────────────────────┐         ┌──────────────┐
   │   SHAPE-EYE  │ ──────► │   MEME-REASONING-    │ ──────► │    MEANS     │
   │  (the eye)   │  shape  │  ENGINE (the cortex) │  meme   │  (the body)  │
   │  perceptual  │  glyph  │  this repo           │  chain  │  downstream  │
   │  front-end   │ stream  │  reasoning organ     │ output  │  consumer    │
   └──────────────┘         └──────────────────────┘         └──────────────┘
```

This is a **separate repository**, deliberately. The eye is one organ. The cortex is another.
They talk to each other but they are not the same thing.

---

## Why call it the visual cortex

Because that is what it does. In a biological brain, the eye captures photons; the visual
cortex is where those photons turn into *patterns* — edges, shapes, faces, scenes, meaning.
Here:

- **`shape-eye`** captures frames and emits a tagged signature per moment: shape glyph,
  scene class, body count, motion, brightness. That is photons turning into edges and shapes.
- **`meme-reasoning-engine`** receives those signatures, matches each one to its closest
  meme in the canon (today: 213 memes spanning all 8 shape-genome glyphs), and links the
  memes into a graph. Co-occurrence creates soft edges automatically. User pairings create
  typed edges. The graph is the reasoning. That is shapes turning into thought.

The eye does not reason. The cortex does. Keeping the two separate keeps both honest.

---

## What is in here

| File | What it is |
|---|---|
| `index.html` | Self-contained demo. Open from `file://`. No build step. |
| `memes.json` | Starter vocabulary — 16 image-bearing memes spanning all 8 shape-genome glyphs (◯ △ ▢ ▭ ⬠ ⬡ ★ ⬭). |
| `meme_images/` | Image assets — webp where compressed, gif/jpg otherwise. |
| `LICENSE` | Apache 2.0. |

---

## The premise

Today's eye reads a film one frame at a time. Confident moments produce a single meme
declaration with a confidence score. **Confused moments produce nothing** — and that is
information the eye is throwing away.

The cortex catches the confusion and turns it into a recruitment signal.

### When the cortex is confident
> "I see this scene. I'm 74% sure it is `EXPLOSION CAT`."

The cortex emits the declaration and quietly adds a **co-occurrence edge** from this
meme to the previously-accepted meme. Edges thicken with repetition.

### When the cortex is confused
The top three candidates score within a small band of each other. Instead of guessing,
it asks the user. It picks the **three most dissimilar** runners-up — different
shape glyphs, different scene classes, different motion registers — so that the user's
click carries real signal about which *vibe* the scene actually has.

> "I'm confused. Which of these three fits?"
> `[ EXPLOSION CAT (△) ]   [ HANDSHAKE (▢) ]   [ VERY CONFUSED (◯) ]`

The user clicks one. The cortex adds the picked meme to the history, adds a
**user-disambiguated edge** to the recent declaration, and gets one row smarter.

### When the user wants to teach
Any meme node on the graph can be dragged onto another. On drop, the cortex prompts
for an operator:

| Operator | Meaning | Edge style |
|---|---|---|
| `BECAUSE` | A caused B | pink solid |
| `AFTER` | A then B (temporal) | yellow solid |
| `DESPITE` | B even though A | green dashed |
| `BUT NOT` | A AND ~B (negation) | blood dashed |
| `IF / THEN` | conditional | white solid |
| `WHILE` | A in parallel with B | cyan dotted |

The result is a typed edge in the graph. The user just taught the cortex a small piece
of grammar.

---

## The three-stage roadmap

| Stage | State | Status |
|---|---|---|
| **01 · SEE → REACT** | One meme per moment, scored independently. | Shipped in `shape-eye`. |
| **02 · SEE → REACT → RELATE** | Memes joined by 6 operators. Co-fire = soft edge; user-paired = typed edge. | **This repo, v0.1.** |
| **03 · MEME-SENTENCES** | Whole arcs compress into a chain of memes + operators. The chain *is* the reasoning. | Future. |

---

## Why we think the cortex saturates fast

Cinema and human social life run on a small library of tropes. Once the cortex has
absorbed the top 200 memes across the top 50 movies, the edge graph saturates rapidly —
because audiences keep firing the same combinations:

- `BETRAYAL → EXPLOSION` (revenge plot)
- `KUNG FU · LIGHT → KUNG FU · HEAVY` (training → fight)
- `HANDSHAKE → BETRAYAL` (broken alliance)
- `VERY CONFUSED → AHA` (puzzle → revelation)

These are not infinite. They are countable. The cortex becomes powerful in a short time
because human entertainment is structurally simple.

---

## How to run

```
# clone
git clone https://github.com/<owner>/meme-reasoning-engine.git
cd meme-reasoning-engine

# open
open index.html        # macOS
xdg-open index.html    # linux
start index.html       # windows
```

No server. No build. State is held in `localStorage` keyed `mre.v0.1.*`. Export your
graph to JSON from the UI; load someone else's graph by pasting their JSON.

---

## How to contribute a meme

1. Drop the image in `meme_images/` (webp ≤ 250 KB preferred; gif/jpg accepted).
2. Add a row to `memes.json` with the required fields:
   ```json
   {
     "id":          "this_is_fine",
     "name":        "this is fine dog",
     "shape":       "circle",
     "image":       "meme_images/this_is_fine.jpg",
     "scene":       "dialogue",
     "body":        "solo",
     "motion":      "still",
     "brightness":  "warm",
     "keywords":    ["fine","ok","calm","accept","ignore"],
     "tier":        "standard"
   }
   ```
3. Open a PR with a one-sentence justification of which cinematic register this meme
   captures that the current vocabulary cannot.

---

## Honesty about the limits

- The matcher today is keyword-and-feature-based, not vision-based. A real film pipeline
  needs `shape-eye` feeding signatures *into* this cortex. This repo is the cortex
  prototype on its own.
- Edge weights drift if the user labels too aggressively. Decay or pruning is on the
  list, not in v0.1.
- No multi-cortex federation yet. Each instance is a single brain. Future work: a federated
  edge-merging protocol so cortexes can compare and reconcile.

---

## Empire organs / related

- [`shape-eye`](../shape-eye/) — the eye. Perceptual front-end. Emits the signatures this
  cortex reasons over.
- [`sigilfae`](https://github.com/eliskcage/sigilfae) — the shape-language species this
  cortex inherits its grammar from.
- [`dent-matrix`](https://github.com/eliskcage/dent-matrix) — the haptic skin.
  Sister-engineering repo for the body's touch substrate.

---

Apache 2.0. Build with it. Break it. Send PRs.
