# Advanced Mode

Tick **Advanced Mode** at the top of the tool window. Everything from [Easy Mode](Easy-Mode) is still there; this page only covers what's added. Presets are a good starting point here too: apply one, then see which sliders it uses.

In Advanced Mode picking a preset doesn't apply it until you press **Apply**, so you can't wipe your settings by accident.

## Formation

How the rocks are arranged.

| Option | What it does |
|---|---|
| Layout | *Scatter* (random in a radius), *Cluster* (packed around the biggest rock), *Line / Ridge*, *Stack* (piled up), *Ring*, *Burst* (everything grows out of one center, like a crystal druse). |
| Burst Spread / Burst Base Offset | Burst only. Max angle from vertical, and how far each base sits from the center. |
| Spread Radius | Radius for Scatter and Ring, sideways jitter for Line and Stack. |
| Spacing Min / Max | Gap between neighbours. Negative = they overlap. |
| Formation Rotation | Turns the whole layout (and the Line direction). |
| Size Falloff | Positive: later rocks get smaller. Negative: they get bigger. |
| Lean To Center | Tilts every rock toward (+) or away from (-) the middle. |
| Blend Rocks | Smoothly fuses touching rocks. Ignored while Metaballs is on. |

![Layouts](images/features/layouts.png)

![Formation options](images/features/formation-options.png)

## Transform

**Rotate Step**: degrees per R / T / Y press and the snap of the gizmo rings.

## Rotation (per rock)

Yaw, Tilt and Roll for each rock, each with a Variation for randomness. This is different from Transform, which turns the whole formation.

## Shape

| Option | What it does |
|---|---|
| Base Shape | Boulder, Ellipsoid, Box, Octahedron, Dodecahedron, Icosahedron, Cylinder, Hexagonal Column, Cone, Pyramid, Wedge, Crystal, or Random Mix. |
| Roundness | Pulls the shape toward a smooth blob. |
| Facet Cuts / Facet Depth | Flat planes sliced off the rock. This is where the chiselled, low-poly look comes from. |
| Taper | Positive = thinner top, negative = thinner bottom (overhangs). |
| Flat Bottom | Cuts the underside flat so it sits well on the ground. |
| Twist / Twist Variation | Corkscrews the rock from bottom to top. |
| Bend / Bend Variation | Curves the rock sideways (horns, arched cliffs). |

![Base shapes](images/features/shapes.png)

![Shape options](images/features/shape-options.png)

![Twist](images/gifs/twist.gif) ![Bend](images/gifs/bend.gif)

## Surface Noise

| Option | What it does |
|---|---|
| Noise Type | Simplex fBm (natural bumps), Ridged, Billow, Voronoi Cells, Voronoi Edges (chiselled grooves), Turbulence, Terraced, Chipped (flat facets, like knapped flint). |
| Noise Scale | Size of the bumps in blocks. |
| Noise Strength | Same as Surface Noise in Easy Mode. |
| Octaves / Lacunarity / Gain | Usual fractal noise controls: layers of detail, how fast they shrink, how strong they stay. |
| Domain Warp | Swirls the noise. Good for eroded, melted looks. |
| Smooth Tops / Top Smoothing | Less noise on the top surfaces so they stay walkable (and the grass looks right). |

![All noise types](images/features/noise-all.png)

![Noise options](images/features/noise-options.png)

## Layers / Strata (extra)

Layer Variation, Ledge Sharpness, Layer Direction, Layer Warp (wavy bands), **Layers Follow Rock Rotation** (off = bands stay level across the whole formation) and **Layer Spiral** (turns the bands into a helix; Spiral Mountain uses this).

## Holes (alien)

Round cavities and tunnels through the whole rock. Hole Size, Hole Spacing, Hole Density. Alien Mountain is the extreme example.

![Holes](images/features/holes.png)

## Weathering

| Option | What it does |
|---|---|
| Edge Wear Passes / Amount | Knocks blocks off corners and edges. |
| Smoothing Passes | Cleans up single-block spikes and holes. |
| Pit Depth / Size / Density | Pockmarks, like tafoni or eroded limestone. |

![Weathering](images/features/weathering.png)

## Cracks (extra)

Jaggedness (how irregular the crack line is), Network Width and Network Depth.

## Top Cover (extra)

Patch Size and Edge Noise, for when Coverage is below 1.

## Shadow Gradient (extra)

| Option | What it does |
|---|---|
| Shadow Length | How far cast shadows reach (sun modes). Longer is slower. |
| Undersides / Away From Sun | Shade surfaces facing down, or facing away from the sun. |
| Crevices / Cracks | Shade tight spots. |
| Bottom-to-Top | Adds a vertical gradient, darker at the bottom. |
| Shadow Noise | Breaks up the edges of the shadow. |

## Placement (extra)

| Option | What it does |
|---|---|
| Embed Depth | How much of each rock is buried. |
| Align To Clicked Surface | Grows the rock out of the face you clicked (walls, ceilings). |
| Min Fragment Size | Loose bits smaller than this are removed. |
| Settle Loose Pieces | Pieces cut loose by cracks or erosion drop down until they rest on something. Keeps floating bits away. |
| Move Step | Blocks per move key press. |
