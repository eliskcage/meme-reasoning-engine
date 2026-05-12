# meme-reasoning-engine

> A reasoning engine where the vocabulary is **memes** and the syntax is **node-pairs.**
> Memes are not decoration; they are the output layer. The engine learns how scenes
> connect by watching memes co-fire — and by asking users for help when it is confused.

This is the **output layer** for `shape-eye` (the genome-shape vision system). The eye watches
a film and emits one meme per moment. This engine takes those emissions, links them, and
turns a sequence of reactions into a **sentence of reasoning.**

---

## What is in here

| File | What it is |
|---|---|
| `index.html` | Self-contained demo. Open it from `file://`. No build step. |
| `memes.json` | Starter vocabulary — image-bearing memes drawn from `shape-eye`'s 213-meme canon, distributed across all 8 shape-genome glyphs (◯ △ ▢ ▭ ⬠ ⬡ ★ ⬭). |
| `meme_images/` | Image assets — webp where small enough, gif/jpg otherwise. |
| `LICENSE` | Apache 2.0. |

---

## The premise

Today's eye reads a film one frame at a time. Confident moments produce a single meme
declaration with a confidence score. **Confused moments produce nothing** — and that is
information the eye is throwing away.

This engine catches the confusion and turns it into a recruitment signal.

### When the engine is confident
> "I see this scene. I'm 74% sure it is `EXPLOSION CAT`."

The engine emits the declaration and quietly adds a **co-occurrence edge** from this
meme to the previously-accepted meme. Edges thicken with repetition.

### When the engine is confused
The top three candidates score within a small band of each other. Instead of guessing,
the engine asks the user. It picks the **three most dissimilar** runners-up — different
shape glyphs, different scene classes, different motion registers — so that the user's
click carries real signal about which *vibe* the scene actually has.

> "I'm confused. Which of these three fits?"
> `[ EXPLOSION CAT (△) ]   [ HANDSHAKE (▢) ]   [ VERY CONFUSED (◯) ]`

The user clicks one. The engine adds the picked meme to the history, adds a
**user-disambiguated edge** to the recent declaration, and gets one row smarter.

### When the user wants to teach
Any meme node on the graph can be dragged onto another. On drop, the engine prompts
for an operator:

| Operator | Meaning | Edge style |
|---|---|---|
| `BECAUSE` | A caused B | pink solid |
| `AFTER` | A then B (temporal) | yellow solid |
| `DESPITE` | B even though A | green dashed |
| `BUT NOT` | A AND ~B (negation) | blood dashed |
| `IF / THEN` | conditional | white solid |
| `WHILE` | A in parallel with B | cyan dotted |

The result is a typed edge in the graph. The user just taught the engine a small piece
of grammar.

---

## The three-stage roadmap

| Stage | State | Status |
|---|---|---|
| **01 · SEE → REACT** | One meme per moment, scored independently. | Shipped in `shape-eye`. |
| **02 · SEE → REACT → RELATE** | Memes joined by 6 operators. Co-fire = soft edge; user-paired = typed edge. | **This repo, v0.1.** |
| **03 · MEME-SENTENCES** | Whole arcs compress into a chain of memes + operators. The chain *is* the reasoning. | Future. |

---

## Why we think this works fast

Cinema and human social life run on a small library of tropes. Once the engine has
absorbed the top 200 memes across the top 50 movies, the edge graph saturates rapidly —
because audiences keep firing the same combinations:

- `BETRAYAL → EXPLOSION` (revenge plot)
- `KUNG FU · LIGHT → KUNG FU · HEAVY` (training → fight)
- `HANDSHAKE → BETRAYAL` (broken alliance)
- `VERY CONFUSED → AHA` (puzzle → revelation)

These are not infinite. They are countable. The engine becomes powerful in a short time
because human entertainment is structurally simple.

---

## How to run

```
# clone
git clone https://github.com/<owner>/meme-reasoning-engine.git
cd meme-reasoning-engine

# open
open index.html   # macOS
xdg-open index.html   # linux
start index.html   # windows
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
  needs the `shape-eye` perceptual stack feeding declarations *into* this engine. This
  repo is the output-layer prototype only.
- Edge weights drift if the user labels too aggressively. Decay or pruning is on the
  list, not in v0.1.
- No multi-user federation yet. Each instance is a single brain. Future work: a federated
  edge-merging protocol so meme brains can compare and reconcile.

---

## Upstream / related

- [`shape-eye`](../) — the perceptual front-end. This repo is its output layer.
- [`sigilfae`](https://github.com/eliskcage/sigilfae) — the shape-language species this
  engine inherits its grammar from.
- [`dent-matrix`](https://github.com/eliskcage/dent-matrix) — sister-engineering repo
  for the haptic-skin substrate.

---

Apache 2.0. Build with it. Break it. Send PRs.
