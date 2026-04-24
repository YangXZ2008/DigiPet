# DigiPet

A 3D AI replica of a real cat, running in the browser. See `README.md` for the full roadmap.

## Repo layout

npm-workspaces monorepo. Each package maps to one of the five components in the README.

```
packages/
├── model/     [1] 3D cat model, rig, animations (.glb assets)
├── brain/     [2] Time-inhomogeneous semi-Markov behavior engine
├── mapping/   [3] Behavior → motion translator (animation + pathfinding)
├── mocap/     [4] Real cat footage, observations, extracted state sequences
└── website/   [5] React + Three.js runtime
```

Components are intentionally decoupled — each one can be built and tested in isolation.

## Stack (planned)

- Node 24 (see `.nvmrc`)
- `website`: React + Vite + Three.js + React Three Fiber + Drei
- `brain`: plain TypeScript, table-driven (JSON parameter files)
- Hosting: Vercel or Netlify

## Commands

```bash
nvm use           # Node 24
npm install       # install all workspaces
```

Per-package scripts will be added as packages are scaffolded — currently the packages are placeholders.

## Architectural rules (from the roadmap)

- **Tier 1 brain ships first.** Hand-tuned Markov transition matrix + semi-Markov durations + time-of-day buckets. Tier 2 only swaps the parameter JSON, not the code. Don't chase Tier 3 (neural policy) — it's a research project, not the goal.
- **Model Path A before Path B.** Start with a stylized rigged model; photoreal scan is a later swap-in.
- **Keep brain and mapping decoupled.** When behavior looks wrong, it's either a brain bug or a mapping bug — the split must stay clean so they can be debugged independently.
- **Component 4 (mocap) feeds 1, 2, and 3.** Gather footage continuously in parallel with everything else; it gates the others.

## Build order

1. Scaffold `website` with a placeholder model
2. Drop stylized cat into `model` (Path A)
3. Wire `mapping` — behaviors → animations + pathfinding
4. `brain` Tier 1 — hand-tuned matrices
5. `brain` Tier 2 — re-estimate matrices from `mocap` footage

Steps 1–4 produce a shippable digital cat.

## Conventions

- Assets (`.glb`, video, photos) live inside their owning package, not at the repo root
- Brain parameters are JSON, loaded at runtime — never hardcode transition probabilities in TS

## Naming conventions

**Packages and modules**

- Workspace packages: `@digipet/<name>` — single lowercase word (`@digipet/brain`, not `@digipet/ai-brain`)
- Folder names: lowercase, no dashes (`packages/mocap`, not `packages/motion-capture`)
- TypeScript files: `kebab-case.ts` (`transition-matrix.ts`, `state-sampler.ts`)
- React components: `PascalCase.tsx` (`CatScene.tsx`, `HouseGrid.tsx`)
- Types and interfaces: `PascalCase` (`BehaviorState`, `TransitionMatrix`)
- Functions and variables: `camelCase`
- Constants: `SCREAMING_SNAKE_CASE` only for true module-level constants

**Behavior states** (must match exactly across `brain`, `mapping`, `model`)

Lowercase, single word: `sleeping`, `sitting`, `walking`, `grooming`, `eating`, `playing`, `alert`.
The canonical list lives in `@digipet/brain` as a string-literal union — import it; don't re-declare.

**Animation clip names** (must match across `model` and `mapping`)

Lowercase verb, single word: `idle`, `walk`, `run`, `sit`, `sleep`, `stretch`, `groom`, `eat`, `alert`, `jump`.
Animations are named for motion, behavior states are named for ongoing activity — don't conflate (`walk` animation, `walking` state).

**Brain parameter files** (`@digipet/brain`)

- Transition matrices by time-of-day: `P_morning.json`, `P_midday.json`, `P_evening.json`, `P_night.json`
- Duration distributions: `durations.json` (one object keyed by state)
- Tier 1 hand-tuned set lives under `params/tier1/`; Tier 2 learned set under `params/tier2/`

**Mocap assets** (`@digipet/mocap`)

- Video: `YYYY-MM-DD_HH-MM_<context>.mp4` (e.g. `2026-04-24_07-30_morning-ambient.mp4`)
- Extracted state sequences: same stem, `.states.json`
- Photos for photogrammetry: `photogrammetry/<session>/IMG_####.jpg`
- Observation notes: `observations.md` at the package root

**Locations in the house** (`@digipet/mapping`)

- `snake_case` string IDs: `windowsill_north`, `sofa_left_arm`, `food_bowl`
- Grouped by type in a single registry file, not scattered

**CSS classes** (`@digipet/website`)

BEM-style with PascalCase blocks: `Block__Element-state`.

- **Block** — `PascalCase`, matches the component name (`CatScene`, `HouseGrid`, `ControlPanel`)
- **Element** — `__PascalCase`, a part that only exists inside its block (`CatScene__Overlay`, `ControlPanel__Button`)
- **State / modifier** — `-kebab-case` suffix (`ControlPanel__Button-active`, `CatScene__Overlay-hidden`)

Rules:
- One block per file; the block class matches the filename (`CatScene.tsx` → `.CatScene`)
- Elements never stand alone — always scoped under their block (`.CatScene__Overlay`, never bare `.Overlay`)
- States never stand alone either — always attached to a block or element (`.ControlPanel-open`, not `.open`)
- Don't nest more than one element deep (`Block__Element`, not `Block__Element__SubElement`) — if you need another level, it's a new block
- Don't mix utility classes with BEM blocks in the same file; pick one per component
