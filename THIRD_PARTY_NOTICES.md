# Third-Party Notices

FurryCore (`@furryhurry/furrycore`) incorporates and adapts the procedural animal engine and showcase architecture from the upstream open-source project listed below.

## three.js Procedural Animals

- **Original project name:** `three.js Procedural Animals` (`procedural-animals`)
- **Original author:** Majid Manzarpour and procedural-animals contributors
- **Upstream repository:** https://github.com/majidmanzarpour/threejs-procedural-animals
- **Upstream branch imported:** `main`
- **License:** MIT License (preserved in [`LICENSE`](LICENSE))
- **Imported components:**
  - `src/animal.js`, `src/bake.js`, `src/build.js`, `src/index.js`, `src/index.d.ts`, `src/registry.js`, `src/worker.js`
  - `src/core/` (SDF sculpting, meshing, build pipeline, weights, skinning, fur/feather/scale materials, rigs, locomotion and action systems)
  - `src/species/` (all 24 procedural species modules, variants, coats, sculpts, rigs and behaviours)
  - `showcase/` (interactive 3D showcase, camera rig, world, debug views, footfall diagram, crowd/compare modes, code generator and build scripts)
  - `tools/` (baking CLI, automated tests, metrics, harness, rendering and threshold utilities)
  - `docs/AUTHORING.md` and `llms.txt`

### MIT License Notice

```
MIT License

Copyright (c) 2026 Majid Manzarpour and procedural-animals contributors

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

## Runtime & Development Dependencies

- **three.js** (`>=0.160.0` peer dependency) — MIT License
- **esbuild** (build tooling) — MIT License
- **playwright-core** (browser testing & rendering tools) — Apache-2.0 License
