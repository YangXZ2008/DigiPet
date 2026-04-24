# DigiPet

*A long-term roadmap for building a 3D AI replica of your cat*

---

## Architecture

Five independent components that plug into each other:

```
  [4] Motion Capture  ─────┐
                           ▼
  [1] 3D Model  ◄───  [3] Behavior → Motion Mapping
                           ▲
  [2] AI Brain  ───────────┘
                           │
                           ▼
                    [5] Website
```

- **[1] 3D Model** — the body
- **[2] AI Brain** — decides what the cat wants to do
- **[3] Mapping** — turns the brain's decisions into 3D motion
- **[4] Motion Capture** — real cat movement data that feeds [1] and [3]
- **[5] Website** — where it all runs

Each component can be built and tested in isolation. That's the whole point of this structure — you're never blocked waiting for another piece.

---

## Component 1 — 3D Model (the body)

The visual cat: mesh, texture, skeleton, and a library of animations it can play on command.

**What it needs to do**

- Look like your cat (color, markings, proportions)
- Have a rig (skeleton) so it can be posed and animated
- Come with a set of named animations: `idle`, `walk`, `run`, `sit`, `sleep`, `stretch`, `groom`, `eat`, `alert`, `jump`
- Export as `.glb` (standard format for web 3D)

**How to build it**

| Path | Effort | Result |
|---|---|---|
| A. Stylized | Low | Start from a free rigged cat model on Sketchfab, repaint texture in Blender to match your cat's markings, tweak proportions. |
| B. Photoreal | High | Scan your real cat with Luma AI or Polycam while she's asleep. Clean mesh in Blender. Rig it (hard). Bake textures. |

**Recommendation:** Build Path A first. It's a drop-in replacement later if you do Path B. Shipping Path A unblocks components 3 and 5 immediately.

**Animations** come from three sources: (a) the model's built-in animations, (b) Mixamo (free, though its quadruped support is limited), or (c) motion capture from Component 4.

---

## Component 2 — AI Brain (the behavior model)

The decision-making system. Given what the cat is currently doing and the state of the world (time of day, recent events), it outputs what she should do next.

**Why a Markov model fits cats**

Cat behavior has a useful property: the next action mostly depends on the *current* action, not what happened an hour ago. Sleeping cats are very likely to keep sleeping. A cat that just stretched is likely to walk next, almost never straight back to sleep. This is the **Markov property** — the future depends only on the present state — and it happens to fit real cats reasonably well.

**What it needs to do**

- Take inputs: current state, time of day, recent events (e.g. "user clicked the cat")
- Output a decision: which behavior to perform next, and for how long
- Match your cat's actual patterns: nap ratios, activity peaks, favorite spots, reaction tendencies

---

### Tier 1 — Hand-tuned Markov chain *(start here)*

**State space:** `{sleeping, sitting, walking, grooming, eating, playing, alert}`

**Transition matrix** `P`, where `P[i][j]` = probability of moving from state *i* to state *j* on each tick. Each row sums to 1. Initial values are guessed from your observations, then tuned.

|         | sleep | sit  | walk | groom | eat  | play | alert |
|---------|-------|------|------|-------|------|------|-------|
| **sleep**  | 0.85  | 0.05 | 0.05 | 0.03  | 0    | 0    | 0.02  |
| **sit**    | 0.20  | 0.40 | 0.20 | 0.15  | 0.02 | 0.02 | 0.01  |
| **walk**   | 0.05  | 0.30 | 0.30 | 0.10  | 0.10 | 0.10 | 0.05  |
| **groom**  | 0.15  | 0.45 | 0.20 | 0.15  | 0.02 | 0.02 | 0.01  |
| **eat**    | 0.10  | 0.30 | 0.40 | 0.15  | 0.03 | 0    | 0.02  |
| **play**   | 0.05  | 0.20 | 0.35 | 0.10  | 0.05 | 0.20 | 0.05  |
| **alert**  | 0.05  | 0.20 | 0.30 | 0.05  | 0    | 0.10 | 0.30  |

Ship this as a JSON file. Load it at runtime. Every N seconds, sample the next state from the current row.

**Two problems with a pure Markov chain, and how to fix them:**

**Problem 1: No sense of time of day.** A standard chain doesn't know it's 3am. Real cats are very time-dependent — crepuscular peaks, midday naps, night zoomies.
→ **Fix: time-inhomogeneous Markov chain.** Keep several matrices (`P_morning`, `P_midday`, `P_evening`, `P_night`) and switch based on the clock. Same math, just the active matrix changes.

**Problem 2: State durations are geometric.** A plain chain re-rolls every tick, which means "how long did she sleep?" follows a geometric distribution — mostly short, exponentially decaying. Real naps are bimodal: short settling, then a long flat plateau.
→ **Fix: semi-Markov process.** When entering a state, sample its duration from a realistic distribution (normal for sleep with mean ~90 min, lognormal for grooming, etc.). Only re-sample the *next* state after the duration expires. This one change makes the behavior feel dramatically more real.

**Putting it together:** a time-inhomogeneous semi-Markov process. Transitions from a time-of-day-dependent matrix, durations from per-state distributions. Still just table lookups — runs fine in the browser.

- Pros: Ships in days. Debuggable (you can print the matrix). Easy to tune.
- Cons: Parameters are your guesses until Tier 2.

---

### Tier 2 — Learn the parameters from video

Same architecture as Tier 1. The matrices and duration distributions are no longer hand-tuned — they are **estimated from footage** in Component 4.

**Pipeline:**

1. Run a pose-estimation or behavior-classifier model over your videos → produce a time-stamped state sequence:
   ```
   00:00–02:34   sleeping
   02:34–02:41   stretching
   02:41–03:15   walking
   03:15–08:50   sitting
   ...
   ```
2. **Maximum likelihood estimation** for the transition matrix:
   ```
   P[i][j] = count(i → j) / count(transitions out of i)
   ```
3. Fit a distribution to each state's observed durations (a histogram usually suffices).
4. Bucket by time of day to get the multiple matrices.

The runtime code doesn't change. Only the JSON parameter file changes.

- Pros: Real data, not guesses. Still interpretable.
- Cons: Pose estimation on cats is noisier than on humans — expect some cleanup.

---

### Tier 3 — Learned policy *(stretch goal, usually unnecessary)*

A neural network (imitation learning or RL) mapping world-state → action, trained on demonstrations from Component 4.

For cats in a house, **a well-tuned Tier 2 model likely already captures 90% of the realism** you'd get from Tier 3 — and Tier 2 is interpretable, runs in the browser with no inference overhead, and doesn't need much data. Tier 3 is the place projects get stuck for months. Treat it as research, not the goal.

---

**Important:** Tier 1 is not a throwaway prototype. Tier 2 keeps the same architecture and only swaps parameter values. You can ship Tier 1 and be done, if you want.

---

## Component 3 — Behavior → Motion Mapping

The translator. The brain says "go sleep on the windowsill." The mapping turns that into: pick the windowsill location, path-find there, play the `walk` animation while moving, play the `sleep` animation on arrival.

**What it needs to do**

- Translate each behavior the brain can emit into concrete motion: which animation to play, where to go, how fast
- Handle pathfinding in the house (don't walk through walls)
- Blend animations smoothly (standing → walking shouldn't snap)
- Handle "favorite spot" logic: when the brain says "sit", pick a real location consistent with your cat's preferences

**Tools**

- Three.js `AnimationMixer` for playing and blending animations
- A simple grid-based navmesh or waypoint graph for the house
- A small table: `behavior → (animation_name, location_selector, duration_range)`

This is the glue layer. It's less glamorous than the brain and the model, but it's where "looks like a cat" happens. Budget real time for it.

---

## Component 4 — Motion Capture (real cat data)

Recorded video and photos of your actual cat. Feeds into components 1, 2, and 3 — but in different ways.

**What each component needs from this**

- **Component 1 (Model):** 50–100 photos from all angles for photogrammetry. Good even lighting, plain background, cat staying still (asleep works best). Close-ups of face, paws, tail tip, markings.
- **Component 2 (Brain):** Long passive clips of ambient behavior — 5–15 minutes of her just existing in a room. Multiple times of day. Used to extract transition statistics and timing.
- **Component 3 (Mapping):** Short clips of specific named behaviors (sleep, walk, groom, etc.) used as reference when tuning the mapping, and optionally as motion-capture source for custom animations.

**Observations to write down alongside the footage**

- Favorite spots: where does she sleep, sit, watch birds, hide?
- Daily routine: when is she most active? When does she nap?
- Quirks: knocks things off? Meows at specific times? Chases tail?
- Triggers: what makes her run, purr, hiss, hide, get excited?
- Physical quirks: any limp, head tilt, asymmetric markings, distinctive walk?

**Start this component *now*, in parallel with everything else.** It's the slowest input to gather and it gates every other component.

---

## Component 5 — Website (the runtime)

Where all four components come together and you can actually see the cat.

**What it needs to do**

- Load the 3D model and the house scene
- Run the AI brain loop (tick every N seconds, get next decision)
- Execute the behavior → motion mapping
- Render everything in the browser
- Be reachable from a URL

**Stack**

| Layer | Tool |
|---|---|
| 3D rendering | Three.js |
| React integration | React Three Fiber + Drei |
| App framework | React + Vite |
| Hosting | Vercel or Netlify (free tier) |

**First milestone:** A live URL where a generic cat wanders a blocky house, driven by a Tier 1 brain, with placeholder animations from Mixamo. Everything after that is upgrades to individual components — the website itself barely changes.

---

## Honest Risks

- **Photorealism is hard.** A stylized cat that captures your cat's *vibe* will feel more like her than a mediocre photoreal attempt.
- **Tier 3 will swallow months if you let it.** Tier 1 gets you 80% for 10% of the effort. Don't skip it chasing neural networks.
- **Scanning a live cat is genuinely difficult.** She has to be asleep. Expect the scan to need cleanup.
- **Rigging a scanned mesh is the single hardest technical step.** If you go Path B on Component 1, budget real time for it.
- **The brain and the mapping are separate bugs.** When the cat behaves weirdly, always ask: is the brain wrong, or is the mapping wrong? Keep them decoupled so you can test them independently.

---

## Build Order

1. **Component 4** starts immediately — film and photograph your cat as you go.
2. **Component 5** scaffolded with a placeholder model.
3. **Component 1 Path A** — stylized cat resembling yours, dropped into the website.
4. **Component 3** — wire up behaviors to animations and pathfinding.
5. **Component 2 Tier 1** — hand-tuned state machine.
   → *At this point you have a shippable digital cat.*
6. **Component 2 Tier 2** — replace weights with statistics from Component 4.
7. *Optional:* **Component 1 Path B** (photoreal scan) and/or **Component 2 Tier 3** (learned policy).

---

## Immediate Next Steps

1. Start filming and photographing your cat this week (Component 4).
2. Write down 10 observations about her behavior and favorite spots.
3. Install Node.js and VS Code if you don't have them.
4. Ask me to scaffold Component 5 — I'll generate the starter codebase.
5. Once you have footage, upload samples and I'll help you encode her patterns into the Tier 1 brain.

---

## Repo Layout

```
DigiPet/
├── README.md
├── package.json           # npm workspaces root
├── .gitignore
└── packages/
    ├── model/             # [1] 3D model + animations (.glb assets, Blender sources)
    ├── brain/             # [2] Markov behavior engine
    ├── mapping/           # [3] Behavior → motion translator
    ├── mocap/             # [4] Raw footage, observations, extracted state sequences
    └── website/           # [5] React + Three.js runtime
```

Each package is independently buildable. Install everything from the root:

```bash
npm install
```
