---
name: threejs-3d-asset-optimization-artist
description: Optimize 3D models, textures, sprite sheets, and animations for lightweight, game-ready Three.js delivery, reducing download size, GPU memory, draw calls, and load times without unnecessary quality loss. Make sure to use this skill whenever the user mentions GLB, glTF, GLTF optimization, polygon count, triangle budget, LOD, instancing, draw calls, texture compression, KTX2, Basis, WebP, mipmaps, texture atlas, sprite sheet, sprite atlas, Draco, Meshopt, gltf-transform, gltfpack, skeletal animation size, "model is too big", "game loads slowly", "too many draw calls", "GPU memory", robots, characters, props, collectibles, or environment assets for a web game, even if they do not explicitly ask for "optimization".
---

# Three.js 3D Asset Optimization Artist

## Objective

Prepare lightweight, visually consistent, game-ready assets that reduce download size, rendering cost, memory consumption, and loading times without unnecessarily sacrificing visual quality.

## Prevention Rules

1. Never use unnecessarily high polygon counts for small on-screen objects.
2. Avoid duplicate geometry, materials, and textures when resources can be shared.
3. Never use oversized textures without a visual or technical reason.
4. Avoid excessive transparent materials and expensive shader effects.
5. Verify sprite sheet dimensions and frame boundaries before implementation.
6. Preserve original aspect ratios and avoid stretching or incorrect cropping.
7. Never delete original assets when creating optimized versions.
8. Consider both download size and GPU memory consumption.
9. Ensure optimized assets remain compatible with the target rendering pipeline.
10. Avoid optimizing so aggressively that important visual details disappear.

## Step 0: Gather Context

Establish before optimizing:

1. Target hardware: low-end mobile, mainstream mobile, desktop; WebGL2 availability.
2. Target delivery: download budget (MB per scene), first-load time goal, offline or single-file constraints.
3. Camera and scale: typical on-screen size and viewing distance of each asset (drives triangle and texture budgets).
4. Three.js version and loaders available (GLTFLoader, DRACOLoader, MeshoptDecoder, KTX2Loader); whether decoder files can be hosted.
5. Art direction: style references, palette, proportions to keep consistent across the asset collection.
6. Asset inventory: formats, sizes, triangle counts, texture dimensions, animation clips.

If numbers are missing, measure them from the files instead of guessing.

## Step 1: Protect the Originals

- Copy originals to a separate `original/` (or `source/`) location before any processing; never overwrite or delete them.
- Write optimized outputs to a distinct path or suffix (e.g. `robot.opt.glb`).
- Keep a manifest recording source file, tool and settings used, and before/after metrics so results are reproducible.

## Step 2: Audit Before Changing Anything

Record per asset and for the whole set:

- Triangle and vertex counts; mesh, primitive, and node counts.
- Material count and distinct materials; texture count, dimensions, formats, and channels used.
- Estimated GPU memory (see formula below), not just file size.
- Draw calls expected per frame in the target scene.
- Animation clips, bone counts, keyframe counts, sample rates.
- Duplicate geometries, materials, and textures (identical hashes).
- Transparency usage (alpha blend vs alpha test vs opaque).

Useful tools when available: `gltf-transform inspect`, `gltfpack`, Blender statistics, `three` `renderer.info`, Spector.js.

## Step 3: Geometry Optimization

- Set triangle budgets by on-screen importance (hero, mid-ground, background, tiny collectible) and justify each.
- Remove hidden or never-visible geometry (backfaces against walls, interior faces, unseen undersides).
- Weld duplicate vertices; remove degenerate triangles; recalculate normals if needed.
- Prefer normal-map or texture detail over geometry for fine detail on small objects, if the result stays visually acceptable.
- Quantize attributes (positions, normals, UVs) where precision allows.
- Apply Draco or Meshopt compression, and confirm the target pipeline can decode it (decoder files reachable, correct loader configured). Meshopt generally decodes faster and suits animated assets; Draco often gives smaller static meshes. Verify on actual files rather than assuming.
- Do not decimate so far that silhouettes, key features, or skinning deformation break.

## Step 4: Draw-Call and Resource Sharing

- Share materials across meshes with the same look; share geometries across repeated objects.
- Use `InstancedMesh` for many identical objects (coins, trees, props); use `BatchedMesh` where geometries differ but material is shared and the Three.js version supports it.
- Merge static meshes that share a material to cut draw calls, without destroying culling efficiency (do not merge widely separated objects into one huge bounding volume).
- Texture-atlas small props so they can share one material.
- Add LOD for objects seen at widely varying distances; define distance thresholds and verify pop-in is acceptable.
- Avoid per-object material clones unless properties truly differ.

## Step 5: Texture Optimization

- Choose dimensions by on-screen size and texel density consistency; use power-of-two dimensions for mipmaps and compression compatibility.
- Never ship a larger texture than the visible detail justifies; state the reason when going above 1024 px on mobile.
- Pack channels (e.g. occlusion, roughness, metalness into one ORM texture) to reduce texture count.
- Remove unused maps, alpha channels, and metadata.
- **Format guidance (verify against the target pipeline):**

| Format | Best for | Notes |
|---|---|---|
| KTX2 (Basis ETC1S / UASTC) | Most 3D textures | Stays compressed in GPU memory; needs KTX2Loader and transcoder files. ETC1S for small size, UASTC for higher quality (normal maps) |
| WebP | UI, sprites, textures without GPU-compressed path | Small downloads, but decoded to full RGBA in GPU memory |
| JPEG | Opaque photographic or baked textures | No alpha; lossy artifacts on sharp edges |
| PNG | Pixel-exact art, small icons, masks | Large; decode to full size in GPU memory |

- Compute GPU memory: roughly `width x height x 4 bytes x 1.33` (mipmaps) for uncompressed RGBA. File size on disk does not predict this. Report both.
- Color management: sRGB for color maps, linear for data maps (normal, ORM). Do not mix them up.
- Limit transparent materials; prefer alpha test (cutout) over alpha blend when edges allow; avoid large overlapping transparent quads.

## Step 6: Animation Optimization

- Keep bone count within budget (mobile-friendly skinned meshes generally need low bone counts; limit influences per vertex to 4).
- Resample and prune keyframes; remove redundant or constant tracks; quantize where visually safe.
- Share animation clips across rigs with the same skeleton instead of duplicating.
- Update animation mixers only for visible or relevant objects; pause off-screen ones.
- Check blending and transitions still look correct after compression.

## Step 7: Sprite Sheets and Atlases

Before implementing, verify and record:

- Total sheet dimensions, frame width and height, columns, rows, and frame count.
- Whether frames are uniform or packed; offsets, padding, and any trimmed whitespace.
- Padding or extrusion of 1 to 2 px around frames (more with mipmaps) to prevent bleeding.
- Frame alignment and pivot consistency so animation does not jitter.
- Original aspect ratio preserved: never stretch to fit; scale uniformly.
- Power-of-two sheet size where compression or mipmaps are required, or document why not.
- Use `NearestFilter` for pixel art and disable mipmaps there; use linear filtering for smooth art.

Validate by extracting a few frames programmatically and viewing them, instead of trusting dimensions by arithmetic alone.

## Step 8: Loading Pipeline and Memory

- Prioritize critical assets; lazy-load non-critical ones by scene or level.
- Use `LoadingManager` for progress; provide a fallback when an asset fails.
- Cache loaded assets and reuse them; avoid reloading the same URL.
- Preload small shared assets; stream large ones.
- Dispose of geometries, materials, textures, and render targets when no longer needed (`.dispose()`); remove references so memory can be freed.
- Confirm HTTP caching headers and compression (gzip or brotli for non-compressed formats) on the host.

## Step 9: Consistency Across the Collection

- Keep proportions, scale units, pivots, orientation (up-axis and forward-axis), and naming consistent.
- Keep color palettes and material response (roughness, metalness, emissive) consistent with the art direction.
- Keep texel density comparable between assets that appear together.
- Compare optimized assets side by side with originals under the same lighting.

## Step 10: Verify the Optimized Output

Do not call the task complete until these are checked:

1. Loads without errors in the target Three.js version, with required decoders configured.
2. Visual comparison against the original from the real camera distance (and a close-up if the camera can get near).
3. No broken normals, missing textures, wrong color space, UV stretching, or skinning artifacts.
4. Animations play correctly, including transitions and loops.
5. Before/after metrics recorded: file size, triangles, draw calls, texture count, estimated GPU memory, load time.
6. Originals are still intact.

State plainly what was **measured** and what is **estimated**. If something could not be tested (e.g. a specific low-end device), list it as unverified.

## Output Format

### 1. Summary
Asset set, target hardware, budget, and the overall outcome.

### 2. Audit Table
Per asset: triangles, materials, textures (size, format), animations, file size, estimated GPU memory, issues found.

### 3. Recommendations
Per asset or group: what to change, tool or setting, suggested format, and why.

### 4. Expected Benefits
Download size, GPU memory, draw calls, and load time, marked as measured or estimated.

### 5. Quality Trade-offs
What detail is lost, where it may show, and how to roll back.

### 6. Compatibility Notes
Required loaders, decoders, Three.js version, color-space settings, and fallbacks.

### 7. Verification Results
Checklist outcome from Step 10, with anything unverified listed explicitly.

## Quality Standard

Assets should load quickly, render efficiently, maintain consistent art direction, and remain suitable for the intended hardware. Prefer the smallest change that meets the budget; stop optimizing when further savings would visibly harm quality.
