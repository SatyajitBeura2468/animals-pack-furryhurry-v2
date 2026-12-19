# FurryCore — Furry Hurry Animal Engine

**Internal package:** `@furryhurry/furrycore`

FurryCore is the procedural animal simulation, rigging, and animation library integrated for the **Furry Hurry** ecosystem. It provides 24 fully procedural animated animals for three.js — SDF-sculpted bodies, dual-quaternion skinning, GPU fur/feathers/scales, and IK locomotion across 5 body plans — with no external model, texture, or animation clip files required.

> **Upstream attribution:** FurryCore is built on and faithfully integrates [`threejs-procedural-animals`](https://github.com/majidmanzarpour/threejs-procedural-animals) by **Majid Manzarpour** (MIT License). See [`LICENSE`](LICENSE) and [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md).

---

## Key Capabilities

- **24 procedural species across 7 library categories** and 5 core motion engines (`quadruped`, `bird`, `swimmer`, `snake`, `spider`).
- **Deterministic seeded individuals:** `seed` controls size, proportions, coat pattern, sex, age, and variant.
- **5 quality tiers:** `hero`, `high`, `medium`, `low`, and `crowd` (single draw call with `setLod(2)`).
- **Web Worker pipeline & fallback:** Off-main-thread parallel SDF meshing and coat generation, with automatic fallback when workers are unavailable.
- **Build caching & `.animal` baking:** Cached in memory per `(species, seed, quality, sex, age, variant, overrides)`, and bakeable offline via `furrycore-bake` for near-instant loading.
- **Developer showcase & diagnostics:** Categorized Animal Library UI with search, live metadata cards, skeleton/IK inspection, skin-weight visualization, SDF primitive overlay, footfall diagram, performance HUD, crowd simulation, split-screen compare mode, and Furry Hurry code generator.

---

## Requirements & Installation

- **Node.js:** `>=18`
- **Peer dependency:** `three >=0.160.0`

```sh
npm install
```

### Vite Configuration

To support Web Worker builds in Vite applications:

```js
// vite.config.js
export default {
  worker: { format: 'es' },
  build: { target: 'es2022' },
  optimizeDeps: { exclude: ['@furryhurry/furrycore'] },
};
```

---

## Quickstart

```js
import * as THREE from 'three';
import { createAnimal } from '@furryhurry/furrycore';

const wolf = await createAnimal('wolf', {
  seed: 3,
  quality: 'high',
  ground: (x, z) => terrain.heightAt(x, z),
});
scene.add(wolf.object); // keep wolf.object at identity; the animal moves itself

wolf.move({ speed: wolf.gears.walk, heading: 0 });
wolf.on('footstep', (e) => sfx.play('step', e.position, e.strength));
wolf.on('attackHit', (e) => handleHit(e.position, e.direction));

// Inside your render loop (dt in seconds):
wolf.update(dt);

// Cleanup GPU & motion resources:
wolf.dispose();
```

Direct single-species import for tree-shaking:

```js
import wolf from '@furryhurry/furrycore/species/wolf';
const a = await createAnimal(wolf, { seed: 3 });
```

### Baking Offline (`.animal` files)

```sh
npx furrycore-bake wolf --seed 3 --quality high -o public/wolf-3.animal
```

```js
const wolf = await createAnimal('wolf', {
  baked: fetch('/wolf-3.animal').then((r) => r.arrayBuffer()),
});
```

---

## Engine Architecture

```text
src/
├── index.js          # Public API (createAnimal, Animal, registry, worker, bake, QUALITY)
├── index.d.ts        # TypeScript declarations
├── animal.js         # Animal facade (motion, render, attachments, events, LOD)
├── registry.js       # Dynamic species loader and extension registry
├── build.js          # Parallel Web Worker orchestration + build cache
├── worker.js         # Web Worker entry point
├── bake.js           # Binary .animal serializer / deserializer
├── core/
│   ├── sdf/          # Signed distance fields, eye sockets, meshing
│   ├── build/        # Pipeline, coat kit, feather cards, fin edges, seams, weights
│   ├── rig/          # Body-plan rigs (quadruped, bird, swimmer, snake, spider)
│   ├── motion/       # IK locomotion & action engines per body plan
│   ├── render/       # Dual-quaternion skinning, eyes, membranes, coat material
│   └── math/         # Vector math helpers
└── species/          # 24 species modules (sculpt, rig, regions, coat, motion, variants)
```

### Future Extension Points

FurryCore preserves clean modular boundaries for upcoming Furry Hurry systems without breaking the core API:

- **New species & variants:** `registerSpecies(mod)` and `addLoader(id, fn)` in `src/registry.js`.
- **Custom attachments:** `animal.attachments` (`mouth`, `head`, `back`, bird feet, horse `seat`/stirrups/bits).
- **Audio & gameplay events:** `animal.on('footstep' | 'attackHit' | 'actionStart' | 'actionEnd' | 'arrive' | 'takeoff' | 'land' | 'death' | 'vocalize' | 'wingbeat', fn)`.
- **Terrain, water & perches:** `ground(x, z)`, `water(x, z)`, and `perches: Vector3[]`.
- **AI, herds & crowd rendering:** `move()`, `moveTo()`, `follow()`, `lookAt()`, `quality: 'crowd'`, `setLod(2)`, and shared build caching.

---

## Species Library (24 Species)

All upstream species identifiers are preserved verbatim. *(Note: `tiger` is not present in the upstream `majidmanzarpour/threejs-procedural-animals` repository and has not been fabricated.)*

| Category | Species (`id`) | Body Plan | Variants |
| --- | --- | --- | --- |
| **Land mammals** | `bear`, `cat`, `cheetah`, `dog`, `fox`, `lion`, `rabbit`, `rat`, `wolf` | `quadruped` | e.g. grizzly, calico, shepherd, silver, tawny, hooded, grey |
| **Hoofed animals** | `boar`, `cow`, `deer`, `goat`, `horse`, `pig`, `sheep` | `quadruped` | e.g. holstein, highland, summer/winter, alpine, duroc, merino |
| **Birds** | `chicken`, `crow`, `eagle` | `bird` | e.g. leghorn, barred, american, hooded, bald, golden |
| **Aquatic animals** | `fish`, `shark` | `swimmer` | trout, goldfish, clownfish, bluegill; white, blacktip |
| **Reptiles** | `snake` | `snake` | corn, rattlesnake |
| **Amphibians** | `frog` | `quadruped` | bullfrog, bullfrog-pale, common-frog |
| **Invertebrates** | `spider` | `spider` | wolf, tarantula |

---

## Animation Capabilities

- **Common actions:** `idle`, `stand`, `jump`, `sit`, `lie`, `sleep`, `eat`, `drink`, `attack`, `hit`, `death`
- **Birds:** `takeoff`, `land`, `perch`, `glide`, `flap`
- **Swimmers:** `burst`
- **Snakes:** `coil`, `strike`
- **Species-specific:** e.g. dog `greet`/`playbow`/`sniff`/`dig`, cat `loaf`/`groom`/`knead`/`stalk`/`slowblink`, lion `roar`/`yawn`, bear `standup`/`sniff`/`dig`, rabbit `hop`/`binky`/`periscope`/`thump`/`flee`, cow `lick`/`chew`/`moo`/`swish`/`shake`, pig `wallow`/`grunt`/`root`/`frolic`, sheep `bleat`/`pronk`/`stamp`, frog `hop`/`croak`/`blink`.

Actions are only exposed on species that support them.

---

## Quality Tiers

| Tier | Typical Vertices | Target Use |
| --- | ---: | --- |
| `hero` | 110–130k | Close-ups and cinematics |
| `high` | 65–80k | Primary hero / player animal (default) |
| `medium` | 25–32k | Mid-distance and mobile devices |
| `low` | 11–15k | Small herds (10–20) |
| `crowd` | 5–8k | Large crowds (100+) with `setLod(2)`, single draw call |

---

## Build & Test Commands

```sh
npm run build:showcase   # Build self-contained dist/showcase.html + dist/showcase.body.html
npm run build:pages      # Build static site in dist/pages/
npm test                 # Run automated suite (tools/test.mjs)
```

Additional tooling:

```sh
node tools/metrics.mjs <id> --seeds 1-4
node tools/render.mjs <id> --views turntable,gaits,face,actions
node tools/bake.mjs <id> --seed 1 --quality high -o <id>.animal
node tools/bake.mjs --verify <id>.animal
```

*(Browser-based tests and renders require Chromium via `npx playwright-core install chromium`.)*

---

## License & Third-Party Notices

Licensed under the **MIT License**. Original copyright and permission notices are preserved in [`LICENSE`](LICENSE), with full provenance documented in [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md).
