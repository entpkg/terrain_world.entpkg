# terrain_world.entpkg

Scale-invariant Frame-0 GPU hydraulic/thermal terrain erosion, conservative `(Max-Height, Min-Lipschitz)` acceleration pyramid, and exact multi-scale terrain ray-tracing package for [Entelechy](https://github.com/Fynn-3D/entelechy).

Works seamlessly at **any world size** — from compact `128m × 128m` courtyards and `256m` islands to `3km × 3km` canyons and `16km × 16km` open-world continents — and **any heightmap resolution** (`256` to `4096`).

## Installation

Clone directly into your local Entelechy package shelf and point `ENTELECHY_PACKAGES` at both the engine's built-in atom packages and your shelf directory:

```sh
git clone https://github.com/entpkg/terrain_world.entpkg
export ENTELECHY_PACKAGES="<path-to-entelechy>/packages:$PWD"
```

Reference it by name from any `.esn` scene or `.ent` document:

```text
use "terrain_world.entpkg";
```

## Dependencies

Depends only on Entelechy's built-in atom packages (`random.entpkg`, `geometry.entpkg`).

## What It Provides

### 1. Arbitrary World Size & Automatic Scale Invariance (`TerrainSpec`)

Every erosion kernel, Lipschitz normalizer, conservative pyramid radius (`r_near`, `r_far`), ray-march step floor, and horizon dissolve range derives automatically from `world_half` and `size(cmap)`:

| World Size | `world_half` | Suggested `res` | Texel Size (`cell_m`) | Pyramid Leaps (`r_near` / `r_far`) |
| --- | --- | --- | --- | --- |
| `256m × 256m` Courtyard / Island | `128.0` | `512` | `0.50 m` | `8.0 m` / `32.0 m` |
| `1km × 1km` Valley / Basin | `500.0` | `1024` | `0.98 m` | `15.6 m` / `62.5 m` |
| `3km × 3km` Open-World Canyon | `1500.0` | `2048` | `1.46 m` | `23.4 m` / `93.8 m` |
| `8km × 8km` Alpine Continent | `4000.0` | `2048` | `3.91 m` | `62.5 m` / `250.0 m` |

### 2. Frame-0 GPU Erosion & Exact MVT Pyramid (`0.000 ms/frame` runtime)

- **10-Pass Multi-Stride Hydraulic & Thermal Erosion** (`terrain_world.erode_step@1`): carves dendritic V-gullies, sharp ridges, and talus scree fans ONLY on steep unwalkable cliffs (`slope > walkable_slope`), preserving exact `0.000m` walkable floor parity so character feet never clip.
- **Geomorphology Finalizer** (`terrain_world.finalize@1`): outputs `cmap: Grid<Vec4>` (`height_m, mat_blend, exact_lipschitz, biome_pack`) and `cmap_geo: Grid<Vec4 as unorm8>` (`flow_gully, talus_scree, ridge_curv, macro_ao`).
- **2-Scale `(Max-Height, Min-Lipschitz)` Pyramid** (`terrain_world.max4_cmap@1`, `max4_pair@1`, `build_hi@1`, `pack_spec@1`): by the Mean Value Theorem, `min((p.y - macro_h) * min_lip(R), R)` yields a strictly conservative 3D Euclidean lower bound over radius `R`, eliminating both grazing-ray horizon leaks and ultra-far ridge-skip pixel jaggies.

### 3. Drop-In Sub-Graphs (`graphs/`)

- **`graphs/erode_and_build.esn`**: Wire ANY custom raw world map `raw_map: Grid<Vec4>` (`height_m, mat_blend, init_flow, biome_pack`) + `world_half` -> outputs `cmap`, `cmap_geo`, `cmap_hi`, and `spec`.
- **`graphs/generate_world.esn`**: One-node scale-invariant multi-biome world synthesizer (`biome = 0` Desert Canyon, `1` Alpine Range, `2` Volcanic Archipelago Island, `3` Karst Limestone Basin).
- **`graphs/surface_sim.esn`**: Living World Surface Physics (`256×256` texel-snapped rolling `Grid<Vec4 as f16>` around any actor across any world size) combining a real terrain-coupled 2D Shallow-Water Wave PDE (shoreline reflection, V-wakes, splash rings), persistent alternating boot footprints & roll trenches that slowly heal in the wind, and transient splash foam (`tw_sample_water_sim` & `tw_sample_ground_tracks`).

### 4. Exact Ray-Tracing, Shadows & Horizon Helpers (`kernels/terrain_trace.ent`)

- `tw_trace_cone`: quarter-resolution strictly conservative cone pre-pass (`terrain_world.cone_prepass@1`).
- `tw_trace_from`: full-resolution MVT-accelerated `loop 128` march + 5-step binary bisection (`terrain_world.trace@1`).
- `tw_sun_shadow`: 16-step soft penumbra terrain shadow accelerated by `cmap_hi`.
- `tw_horizon_fallback` & `tw_horizon_dissolve`: zero-leak dry horizon closure and seamless 100% atmospheric horizon fade.

## Drop-In Examples

### Custom World Heightmap (`erode_and_build.esn`)

```esn
use "terrain_world.entpkg";

node world_t: graph "terrain_world.entpkg/graphs/erode_and_build.esn" {
    raw_map <- my_raw_heightmap.result;
    world_half = 1500.0;
    walkable_slope = 0.64;
    min_erode_h = 8.0;
    erosion_strength = 1.0;
}
```

### Instant Scaled Biome World (`generate_world.esn`)

```esn
use "terrain_world.entpkg";

node alpine_8km: graph "terrain_world.entpkg/graphs/generate_world.esn" {
    biome = 1;
    world_half = 4000.0;
    res = 2048;
    seed = 37;
}
```

## Verification

```sh
entelechy package terrain_world.entpkg
entelechy check terrain_world.entpkg/tests/smoke.esn
entelechy replay terrain_world.entpkg/tests/smoke.replay --backend jit
entelechy replay terrain_world.entpkg/tests/smoke.replay --backend gpu
```

## License

MIT — see [LICENSE](LICENSE).
