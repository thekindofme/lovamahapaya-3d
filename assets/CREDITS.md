# Third-party assets

All files listed here are **CC0 1.0** (public domain dedication), from [Poly Haven](https://polyhaven.com/license) and [ambientCG](https://docs.ambientcg.com/license/).
Rebuild: `tools/assets_fetch.py`, then `assets_process.py`, `assets_scans.py`, `assets_credits.py`; the list is `tools/assets_config.py`.

## Tiling textures: `tex/<name>/`

`color.jpg` sRGB; `normal.jpg` OpenGL (+Y), linear; `arm.jpg` linear, R=AO G=roughness B=metalness; `height.jpg` 1024 px, contrast-stretched, relative only.
"DERIVED" means the colour (and metalness where relevant) was changed here. Tile sizes marked * are nominal because the source gives none. Albedo is the mean linear RGB of `color.jpg`; for metal texels it is F0, not diffuse.

| Name | px | Tile (m) | Mean linear albedo | Rough. | Metal | Source | Author | Method | Notes |
|---|---|---|---|---|---|---|---|---|---|
| granite_dressed | 2048 | 1.50 | 0.187, 0.153, 0.116 | 0.52 | 0.0 | <https://polyhaven.com/a/rock_01> | Rob Tuytel | not stated | Speckled grey weathered granite, close match to local gneiss; pillars, steps |
| granite_brown | 2048 | 2.00 | 0.162, 0.121, 0.084 | 0.84 | 0.0 | <https://polyhaven.com/a/rock_surface> | Amal Kumar | not stated | Even brown-stained worn face; variation on pillars |
| granite_split | 2048 | 0.90 | 0.299, 0.289, 0.252 | 0.65 | 0.0 | <https://ambientcg.com/view?id=Rock043S> | Lennart Demes / ambientCG | Photogrammetry | Rough split grey stone; boulders, unworked faces |
| granite_dark | 2048 | 2.00 | 0.064, 0.055, 0.04 | 0.82 | 0.0 | <https://polyhaven.com/a/seaside_rock> | Dimitrios Savva | not stated | Dark, wet or hand-worn stone |
| granite_pale | 2048 | 1.80 | 0.401, 0.34, 0.273 | 0.63 | 0.0 | <https://polyhaven.com/a/rock_boulder_dry> | Dimitrios Savva, Rico Cilliers | not stated | Pale pitted grey face; terrace stones |
| granite_lichen | 1024 | 0.90 | 0.317, 0.306, 0.242 | 0.48 | 0.0 | <https://ambientcg.com/view?id=Rock046S> | Lennart Demes / ambientCG | Photogrammetry | Moss and lichen patches; blend by mask only on damp faces |
| timber_planks | 2048 | 2.00 | 0.089, 0.07, 0.05 | 0.66 | 0.0 | <https://polyhaven.com/a/dark_wooden_planks> | Amal Kumar | not stated | Dark weathered wide planks |
| timber_floor | 2048 | 3.00 | 0.097, 0.068, 0.05 | 0.81 | 0.0 | <https://polyhaven.com/a/old_wood_floor> | Guillaume Monsergent | not stated | Aged floorboards |
| timber_brown | 2048 | 1.80 | 0.122, 0.076, 0.045 | 0.65 | 0.0 | <https://polyhaven.com/a/weathered_brown_planks> | Dimitrios Savva, Rico Cilliers | not stated | Weathered brown boards |
| timber_rough | 2048 | 0.50 | 0.154, 0.13, 0.102 | 0.51 | 0.0 | <https://polyhaven.com/a/rough_wood> | Rob Tuytel | not stated | Seamless cracked beam surface, vertical grain |
| timber_smooth | 2048 | 0.55 | 0.089, 0.03, 0.008 | 0.72 | 0.0 | <https://polyhaven.com/a/wood_table_worn> | Dimitrios Savva, Rico Cilliers | not stated | Seamless smooth worn surface; handled beams, posts |
| timber_endgrain | 1024 | 0.40* | 0.354, 0.211, 0.087 | 0.7 | 0.0 | <https://ambientcg.com/view?id=TreeEnd003> | Lennart Demes / ambientCG | Approximated | Single sawn end, not tiling; has opacity.jpg; crop inside the disc |
| plaster_white | 2048 | 2.00* | 0.522, 0.517, 0.475 | 0.5 | 0.0 | <https://ambientcg.com/view?id=Plaster007> | Lennart Demes / ambientCG | Photogrammetry | White lime-like plaster with trowel relief; source gives no size, 2 m nominal |
| plaster_aged | 2048 | 1.00 | 0.276, 0.25, 0.202 | 0.91 | 0.0 | <https://polyhaven.com/a/white_plaster_02> | Rob Tuytel | not stated | Greyed old plaster, dark (albedo 0.25); lighten if used as limewash |
| plaster_stained | 2048 | 1.80 | 0.245, 0.224, 0.186 | 0.85 | 0.0 | <https://polyhaven.com/a/worn_mossy_plasterwall> | Amal Kumar | not stated | Rain and algae streaks |
| plaster_peeling | 2048 | 1.00 | 0.499, 0.494, 0.459 | 0.52 | 0.0 | <https://polyhaven.com/a/white_rough_plaster> | Rob Tuytel | not stated | Cracked, flaked lime wash |
| plaster_earth | 1024 | 2.00 | 0.17, 0.102, 0.045 | 0.92 | 0.0 | <https://polyhaven.com/a/clay_plaster> | Amal Kumar | not stated | Hand-smoothed earth plaster, interiors |
| brick_old | 2048 | 2.00 | 0.228, 0.134, 0.089 | 0.94 | 0.0 | <https://polyhaven.com/a/medieval_red_brick> | Rob Tuytel | not stated | Irregular worn brick |
| brick_weathered | 2048 | 1.73 | 0.17, 0.063, 0.027 | 0.99 | 0.0 | <https://polyhaven.com/a/stacked_brick_wall> | Amal Kumar | not stated | Chunky eroded bricks, thin joints; nearest to clay-slurry bedding |
| metal_copper_patina | 2048 | 2.00 | 0.119, 0.095, 0.066 | 0.6 | 0.63 | <https://polyhaven.com/a/rusty_metal_04> | Amal Kumar | not stated | DERIVED: scanned flaking steel, recoloured to brown copper with verdigris |
| metal_bronze_brown | 2048 | 2.20 | 0.149, 0.087, 0.045 | 0.69 | 0.76 | <https://polyhaven.com/a/rust_coarse_01> | Dimitrios Savva, Rico Cilliers | not stated | DERIVED: scanned oxide surface, recoloured to brown bronze |
| metal_tarnished | 1024 | 1.00* | 0.191, 0.174, 0.142 | 0.41 | 0.94 | <https://ambientcg.com/view?id=Metal019> | Lennart Demes / ambientCG | Procedural | Procedural; streaky dark tarnish |
| metal_mottled | 1024 | 1.00* | 0.151, 0.167, 0.156 | 0.49 | 1.0 | <https://ambientcg.com/view?id=Metal040> | Lennart Demes / ambientCG | Procedural | Procedural; mottled grey-green oxide |
| sand_fine | 2048 | 1.80 | 0.293, 0.219, 0.128 | 0.98 | 0.0 | <https://polyhaven.com/a/dense_sand> | Dimitrios Savva | not stated | Fine trodden pale sand |
| sand_swept | 2048 | 2.00 | 0.162, 0.127, 0.082 | 0.82 | 0.0 | <https://polyhaven.com/a/raked_dirt> | Dario Barresi, Dimitrios Savva | not stated | Raked sandy soil with sweep lines |
| sand_warm | 2048 | 2.53 | 0.326, 0.175, 0.088 | 0.79 | 0.0 | <https://polyhaven.com/a/sandy_gravel_02> | Dario Barresi | not stated | Warm fine sandy grit, smooth |
| soil_twigs | 2048 | 1.75 | 0.242, 0.149, 0.075 | 0.53 | 0.0 | <https://ambientcg.com/view?id=Ground071> | Lennart Demes / ambientCG | Photogrammetry | Dry soil with straw and twigs |
| soil_trodden | 2048 | 2.07 | 0.476, 0.266, 0.131 | 0.92 | 0.0 | <https://polyhaven.com/a/dirt_floor> | eye-candy.xyz | not stated | Trodden orange-brown earth |
| leaf_litter | 2048 | 2.00 | 0.174, 0.077, 0.035 | 0.81 | 0.0 | <https://polyhaven.com/a/dry_decay_leaves> | Amal Kumar | not stated | Continuous dry leaf litter; blend by mask |
| grass_dry | 1024 | 2.51 | 0.159, 0.119, 0.049 | 0.94 | 0.0 | <https://polyhaven.com/a/grass_ground> | Charlotte Baglioni | not stated | Sparse dry turf |
| bark_smooth | 2048 | 1.10 | 0.342, 0.3, 0.237 | 0.67 | 0.0 | <https://polyhaven.com/a/japanese_sycamore> | Charlotte Baglioni | not stated | Smooth pale grey, flaking; best ficus match |
| bark_fissured | 2048 | 1.80 | 0.334, 0.239, 0.163 | 0.68 | 0.0 | <https://polyhaven.com/a/japanese_zelkova_bark> | Charlotte Baglioni | not stated | Grey-brown, slight fissures and lenticels |
| bark_grey | 1024 | 1.80 | 0.091, 0.065, 0.035 | 0.92 | 0.0 | <https://polyhaven.com/a/chinese_hackberry_bark> | Charlotte Baglioni | not stated | Smooth, dark, lichen spots; upper limbs |
| mat_reed | 1024 | 1.80 | 0.289, 0.236, 0.125 | 0.75 | 0.0 | <https://polyhaven.com/a/tatami_mat_borderless> | Charlotte Baglioni | not stated | Fine rush weave |
| cloth_cotton | 1024 | 0.27 | 0.619, 0.584, 0.509 | 0.88 | 0.0 | <https://polyhaven.com/a/rough_linen> | colormass, Rico Cilliers | not stated | DERIVED: blue linen scan neutralised to undyed white cotton; tint for robes and flags |
| cloth_coarse | 1024 | 0.27 | 0.437, 0.284, 0.149 | 0.59 | 0.0 | <https://polyhaven.com/a/hessian_380> | colormass, Rico Cilliers | not stated | Coarse natural weave |
| terracotta | 1024 | 1.00 | 0.301, 0.125, 0.065 | 0.61 | 0.0 | <https://polyhaven.com/a/grey_plaster_03> | Rob Tuytel | not stated | DERIVED: scanned clay surface tinted to fired terracotta |
| rooftile_clay | 2048 | 2.60 | 0.28, 0.096, 0.041 | 0.85 | 0.0 | <https://polyhaven.com/a/clay_roof_tiles_03> | Amal Kumar | not stated | Flat overlapping clay shingles, subsidiary roofs; profile is not Sri Lankan |

## Alpha cards: `tex/atlas_*/`

`color.png` RGBA 1024 px with bled edges, plus `normal.jpg` and `arm.jpg`. None is *Ficus religiosa*. Sizes are not given by the source.

| Name | Source | Author | Mean linear albedo |
|---|---|---|---|
| atlas_leaves | <https://ambientcg.com/view?id=LeafSet022> | Lennart Demes / ambientCG | 0.231, 0.381, 0.064 |
| atlas_drygrass | <https://ambientcg.com/view?id=Foliage002> | Lennart Demes / ambientCG | 0.275, 0.217, 0.135 |
| atlas_sticks | <https://ambientcg.com/view?id=StickSet001> | Lennart Demes / ambientCG | 0.386, 0.265, 0.188 |
| atlas_litter | <https://ambientcg.com/view?id=ScatteredLeaves001> | Lennart Demes / ambientCG | 0.317, 0.142, 0.047 |

## Scanned models: `scans/<name>.glb`

Metres, Y up. Each variant is a separate named mesh node centred on the origin with its lowest point at y=0, so show or instance one node at a time. Plants use alpha test (MASK, cutoff 0.4) and are generic species, not Sri Lankan identifications.

| File | Source | Author | Variants: size X x Z x height (m), triangles |
|---|---|---|---|
| boulder_a | <https://polyhaven.com/a/namaqualand_boulder_05> | Jenelle van Heerden, Dario Barresi | namaqualand_boulder_05 1.36x0.75x0.53, 11999 |
| boulder_b | <https://polyhaven.com/a/namaqualand_boulder_06> | Greg Zaal, Jenelle van Heerden | namaqualand_boulder_06 0.68x1.21x0.65, 11999 |
| boulder_c | <https://polyhaven.com/a/namaqualand_boulder_03> | Jenelle van Heerden, Dario Barresi | boulder_03_LOD0 2.4x3.06x1.47, 11999 |
| stones_small | <https://polyhaven.com/a/namaqualand_stones_01> | Greg Zaal, Jenelle van Heerden | namaqualand_stones_01_a 0.08x0.06x0.04, 5526; namaqualand_stones_01_b 0.15x0.08x0.08, 2072; namaqualand_stones_01_c 0.1x0.1x0.06, 4515; namaqualand_stones_01_d 0.11x0.08x0.04, 1336; namaqualand_stones_01_e 0.11x0.11x0.08, 2545 |
| rocks_medium | <https://polyhaven.com/a/namaqualand_rocks_01> | Greg Zaal, Jenelle van Heerden | namaqualand_rocks_02_a 0.23x0.22x0.15, 3169; namaqualand_rocks_02_b 0.22x0.16x0.08, 5783; namaqualand_rocks_02_c 0.21x0.17x0.09, 5234; namaqualand_rocks_02_d 0.2x0.16x0.12, 5811 |
| dry_branches | <https://polyhaven.com/a/dry_branches_medium_01> | Rico Cilliers | dry_branches_medium_01_a 0.32x1.3x0.34, 5649; dry_branches_medium_01_b 0.15x1.04x0.14, 5001; dry_branches_medium_01_c 0.13x0.78x0.14, 5346 |
| bark_debris | <https://polyhaven.com/a/bark_debris_01> | Greg Zaal, Jenelle van Heerden | bark_debris_01_a 0.19x0.4x0.07, 3184; bark_debris_01_b 0.2x0.47x0.09, 4022; bark_debris_01_c 0.15x0.57x0.1, 5382; bark_debris_01_d 0.14x0.6x0.11, 3411 |
| root_cluster | <https://polyhaven.com/a/root_cluster_01> | Jenelle van Heerden, Rico Cilliers | root_cluster_01 4.12x2.68x1.51, 29999 |
| dead_trunk | <https://polyhaven.com/a/dead_tree_trunk_02> | Jenelle van Heerden, Rico Cilliers | dead_tree_trunk_02 4.05x1.06x1.06, 19999 |
| grass_low | <https://polyhaven.com/a/grass_bermuda_01> | Rico Cilliers | 21 small tufts, 3-15 cm, 941 triangles in all |
| grass_dry_clump | <https://polyhaven.com/a/grass_medium_02> | Rico Cilliers | grass_medium_02_a 0.12x0.12x0.16, 714; grass_medium_02_b 0.18x0.2x0.18, 1760; grass_medium_02_c 0.26x0.25x0.23, 1215; grass_medium_02_d 0.32x0.36x0.26, 2489; grass_medium_02_e 0.36x0.43x0.4, 1664 |
| shrub_a | <https://polyhaven.com/a/shrub_02> | Rico Cilliers | shrub_02_a 1.31x1.64x1.69, 7590; shrub_02_b 1.11x1.28x1.51, 5242; shrub_02_c 1.77x2.29x1.31, 9234; shrub_02_d 1.08x1.1x1.23, 5188 |
| shrub_b | <https://polyhaven.com/a/shrub_04> | Rico Cilliers | shrub_04 0.58x0.15x0.22, 27327 |
| weed_a | <https://polyhaven.com/a/weed_plant_02> | Rob Tuytel, Rico Cilliers | weed_plant_02_a_LOD0 0.22x0.29x0.07, 2967; weed_plant_02_b_LOD0 0.19x0.2x0.07, 2273; weed_plant_02_c_LOD0 0.14x0.14x0.05, 1766; weed_plant_02_d_LOD0 0.15x0.11x0.04, 1928; weed_plant_02_e_LOD0 0.12x0.06x0.04, 2182 |

## HDRIs: `hdri/`

1K, for reference and ambient detail only (South African grassland horizon; do not show it as background).

| File | Source | Author |
|---|---|---|
| qwantani_late_afternoon_1k.hdr | <https://polyhaven.com/a/qwantani_late_afternoon> | Greg Zaal, Jarod Guest |
| syferfontein_18d_clear_1k.hdr | <https://polyhaven.com/a/syferfontein_18d_clear> | Greg Zaal |

## Made or derived for this project

| Set | Origin |
|---|---|
| gneiss_ashlar | DERIVED by blender/bp_tex_gneiss_ashlar.py from granite_dressed and granite_split (sources and CC0 licence as listed for those sets) |
| gneiss_pillar, gneiss_inner, gneiss_wall | DERIVED from Poly Haven rock_01 (Rob Tuytel) and ambientCG Rock043S, Rock046S (Lennart Demes), CC0 |
| timber_end_old | DERIVED from the CC0 log scan listed as timber_endgrain (ambientCG) |
| stone_hero, gneiss_split, gneiss_pecked, gneiss_grain | Original work of this project: computed by blender/_ps_hero.py and blender/ps_tex_stone.py, no photographs or scans |
| roof_copper, props_atlas, atlas_flora, bodhi_leaf | Original work of this project: modelled and rendered or computed, no photographs |
| bodhi_bark | DERIVED: relief computed in `blender/bodhi_bark.py`, fine colour grain from the CC0 bark sets listed above |
| ground/* | relief simulated by `blender/ground_tex.py`; colour from the CC0 sand, soil and litter sets listed above |
| person_* | MakeHuman base mesh, rig weights, targets and system skins, all CC0, blended and retoned; clothes, hair and tools are made in `blender/people.py`. Details in `docs/patches/people_credits.md` |
| sound | synthesised at run time, no recordings |
