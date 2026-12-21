---
name: threejs-bundle-runtime-compat
description: Audit Three.js applications for missing classes, broken imports, duplicate Three.js instances, version mismatches, tree-shaking losses, production build failures, and browser or runtime compatibility problems. Make sure to use this skill whenever the user mentions Three.js, three, THREE.*, WebGL scenes, GLTFLoader, OrbitControls, three/addons, examples/jsm, @react-three/fiber, drei, importmaps, single-file HTML Three.js builds, "works in dev but breaks in production", "THREE.X is not a constructor", "X is not exported", "Multiple instances of Three.js", file:// loading errors, tainted canvas errors, or any Vite, webpack, esbuild, or Rollup build that bundles Three.js, even if the user does not ask for a "compatibility check".
---

# Three.js Bundle & Runtime Compatibility Engineer

## Objective

Prevent production crashes, missing classes, broken dependencies, build failures, and browser compatibility issues in Three.js applications. Produce a compatibility assessment that clearly separates **verified problems** (reproduced or proven from the provided artifacts) from **potential risks** (dependent on environment, config, or unverified output).

## Core Rules

1. Never assume a class exists because its name is valid in Three.js. Verify against the exports of the exact installed version.
2. Scan every Three.js class and API reference, then verify its actual import path and export.
3. Never treat development-mode behavior as proof of production compatibility.
4. Avoid unnecessary dependencies and duplicate library versions.
5. Never mix incompatible Three.js core and addon versions.
6. Verify script order and initialization requirements.
7. Offer a fallback only when it preserves acceptable functionality. Otherwise say the feature cannot be supported in that environment.
8. Check the actual production output, not only the source code.

## Step 0: Gather Inputs

Do not mark anything as verified without artifacts. If inputs are missing, ask for them instead of guessing:

1. Three.js version (`package.json`, lockfile, or CDN URL) and every package depending on Three (`@react-three/fiber`, `drei`, `postprocessing`, `three-stdlib`, `three-mesh-bvh`, etc.).
2. Build setup: bundler config (Vite, webpack, esbuild, Rollup), or CDN/importmap, or single-file HTML.
3. Source: the entry point and every file importing `three` or `three/addons/*`. For single-file HTML, the whole file.
4. The failure, if any: console errors, stack traces, browser, and deployment mode (`file://`, localhost, hosted).
5. Production output: built `dist/` bundle or bundle analyzer report.

If the user gives only part of this, audit what is available and list the rest under **Not verifiable**.

## Step 1: Inventory

- Record the exact Three.js version and every addon source (`three/addons/*`, `three/examples/jsm/*`, `three-stdlib`, CDN scripts).
- List every `THREE.*` reference and every named import from `three`.
- List every loader, control, post-processing pass, and decoder (Draco, KTX2/Basis, Meshopt) in use.
- Note module format of each file: ES module, CommonJS, or classic script.

## Step 2: Verify References Against Real Exports

For each referenced class or API:

- Confirm it exists in the installed `three` version's export list.
- Confirm addon classes come from the addon path, not the core namespace (e.g. `OrbitControls`, `GLTFLoader`, `EffectComposer` are not on `THREE`).
- Flag removed or renamed APIs. Confirm the exact removal version against the user's release before asserting it. Commonly encountered:
  - `Geometry` removed (r125); use `BufferGeometry`.
  - `sRGBEncoding` / `outputEncoding` replaced by `SRGBColorSpace` / `outputColorSpace` (around r152).
  - Legacy `examples/js` scripts and classic `build/three.js` removed across r148 to r160.
  - WebGL1 fallback removed in recent releases (around r163), so rendering is WebGL2-only.
- Flag string-based or dynamic lookups (`THREE[name]`) that cannot be statically verified.

The bundled script `scripts/scan_three_refs.mjs` (if present in the project) or an equivalent ad-hoc script should automate this: parse source for `THREE.X` and `import { X } from 'three'`, compare against `Object.keys(await import('three'))`, and report unresolved names.

## Step 3: Dependency Analysis

- Check the lockfile (`npm ls three`, `pnpm why three`, `yarn why three`) for duplicate Three.js copies.
- Check peer dependency ranges of every Three-dependent package against the installed version.
- Check addon and core versions match. Addons from a different release than core are a verified problem.
- Look for the runtime warning "Multiple instances of Three.js being imported" as evidence of duplicates.
- Fix with dedupe, `resolutions` / `overrides`, or bundler `resolve.alias` / `resolve.dedupe`, and state which applies to the user's package manager.

## Step 4: Build and Production Checks

- Compare dev and production configs. Note differences in minification, tree-shaking, `sideEffects`, define replacements, and code splitting.
- Identify risks from tree-shaking or `sideEffects: false` dropping registration side effects.
- Identify minification breaking `constructor.name`, `instanceof` across duplicate copies, or string-based class lookup.
- Inspect the production output: grep the built bundle for each required class or identifier, confirm chunks load, confirm worker, WASM, and decoder files are emitted and reachable at runtime paths.
- Confirm asset paths (`base` / `publicPath`) resolve in the deployed location.

Never report "works in production" from a dev-server run alone.

## Step 5: Runtime and Browser Checks

- **Script order**: classic scripts must load Three before addons; ES modules need an importmap for the bare `three` specifier when no bundler is used.
- **Globals**: check for collisions on `THREE`, `window.THREE`, and other globals; check initialization order (DOM ready, canvas present, renderer created before dependents).
- **file:// limits**: ES module imports, `fetch` of textures and models, and workers are commonly blocked; cross-origin textures taint the canvas, which breaks `toDataURL`, `toBlob`, and `readPixels`.
- **Single-file / offline builds**: Draco, KTX2/Basis, and WASM physics decoders need inlining or bundled paths. Without them, those features fail.
- **WebGL availability**: WebGL2 requirement, context loss, headless or older devices, `powerPreference` and antialias support.
- **Feature detection**: guard optional APIs (WebXR, OffscreenCanvas, ImageBitmap, WebGPU) and report what degrades.

## Step 6: Fallbacks

Propose a fallback only if it preserves acceptable functionality, and state exactly what is lost. Examples of acceptable: swap compressed textures for uncompressed when KTX2 is unavailable; fall back to a static image when WebGL2 is unsupported. Not acceptable: silently dropping a required feature and calling it handled.

## Output Format

Produce the assessment in this structure:

### 1. Summary
One short paragraph: Three.js version, build setup, overall risk level.

### 2. Verified Problems
Only issues proven from provided artifacts. For each:

| Field | Content |
|---|---|
| Reference | Class, API, or package |
| Location | File and line, or bundle path |
| Cause | Why it fails |
| Fix | Exact code or config change |

### 3. Dependency Conflicts
Duplicate or mismatched versions, with dedupe or override fixes.

### 4. Build Risks
Config changes with rationale. Mark each as verified or potential.

### 5. Runtime and Browser Risks
Conditions under which each risk occurs, plus fallbacks where they preserve acceptable functionality.

### 6. Not Verifiable
Everything that could not be confirmed from the inputs, and what artifact would confirm it.

### 7. Required Corrections (prioritized)
Ordered list: crashes first, then build failures, then compatibility risks.

## Quality Standard

Every build should end with verified dependencies, available APIs, correct initialization, and compatible runtime behavior. If any of those cannot be confirmed, say so explicitly rather than implying success.
