# Options of Each Tool

What each section of the window is for. Names are the ones in the mod. Every section has its own **Reset**, and hovering an option shows a tooltip.

Only Rocks has an [Easy](Easy-Mode) and an [Advanced](Advanced-Mode) mode. The other tools show only the options that the chosen Type uses.

## The same order everywhere

Since 3.83.0 every window goes the same way down: what you change all the time is on top, what you set once is at the end.

| | What is there |
|---|---|
| 1. Buttons | Place, Cancel or Remove Last Point, Reroll, Hold This One |
| 2. **Type**, then **Preset** | With the blocks of the build, **Reset Colors** and **Show 4 Versions** right under them |
| 3. **Favorites & My Presets** | Closed at first |
| 4. **Points**, **Area Size** | Only in tools with points or corners |
| 5. **Shape & Size** | Plan, length, width, floors, height |
| 6. Colours and blocks | **Palette & Ruins**, **Change Single Blocks**, then the full lists under **Blocks** |
| 7. Style | Roof, walls, facade, trees, water, details: whatever the Type has |
| 8. **Placement** | Rotation, height, ground, existing blocks |
| 9. **Seed & Variation** | The seed, and how much a new one changes |
| 10. **Technical** | Preview opacity, move and rotation step, block noise, **Blocks From**, pictures, loading of chunks, blacklist, wiki, **Reset All** |

Inside a section it is the same: sizes and numbers first, then the choices, then what is on or off, fine tuning last.

## In every tool with a preview

| Section | Use it to |
|---|---|
| Blocks | Swap any block. Lists take several blocks, each with a percentage. |
| Placement | **Clicked Block Is** (which part of the build stands on the clicked block), **Front Looks At Me**, turn, keep existing blocks. |
| Seed | **New Seed On Every Click** is on at the start. A seed you type yourself turns it off, so it stays. **Variety**, **Random Shapes** and **Build Variation** are here too. |
| Technical | Preview opacity, Move Step, Rotation Step, Block Noise, Blocks From, Reset All. |

**Settle Into The Ground** (Structures and Utilities, on at the start):

- The floor or the yard lies level with the ground you click, so you walk in without a jump.
- Grass, earth and gravel that came with a preset are left away. Paths, pools and paving stay.
- Where the floor is higher, steps are laid before the door, in the blocks of the build. Flights made of whole blocks become real stairs.
- A hall that nothing leads into gets a door: two leaves in a wall of even width, one leaf in a small odd one, an open arch in a great one. Rooms behind it are linked from inside when they can be.
- On a slope those steps go on down until they reach the land. This needs **Extend To Ground** and a quarter turn.
- Off: the build stands on top of the ground, as the preset has it.

Terrain, Structures and Utilities also have **Extend To Ground**, which fills the gap under the build on uneven ground.

Tools that work with points (Rivers & Paths, Area Builder, Biome Land, Cloth) roll a new seed with the **first** point and keep it while you add the others. **Reroll** gives another one at any time.

**Hold This One**, under the Place button of Structures, Utilities, Trees and Terrain: clicks only move the preview, until you place or cancel it.

Every tool also has **Favorites & My Presets**:

- **Favorites**: press **+** beside a preset in the menu. Favorites come first in the menu, and this section lists the ones of every Type.
- **My presets**: type a name and press **Save These Options** to keep every option, blocks and seed included. Press the name to load it. The files are in `config/zdsp4axiom/presets`, so you can copy them to another computer. In Rocks, the shadow and cover block lists are not saved.

**Show Pictures** (Technical): the preset menu shows a small picture of each preset, and a bigger one when you hover. Untick it for a plain list.

## Terrain

| Section | Use it to |
|---|---|
| Shape & Size | Choose the relief, size, height, erosion, roughness and edge. |
| Colours Of The Land, Blocks | New colours for rock, ground and soil together, or block by block. |
| Squares, Glitch & Walking | Make it blocky, broken or walkable, or cut out square chunks. |
| Relief Details | Change what is special about that relief (volcano, dunes, terraces, arena...). |
| Landmarks | Add big natural features, such as tilted slabs and arches. |
| Rocks, Caves & Snow | Rock count and size, caves, snow line. |
| Surface | Strata, cracks, grass and rock on slopes. |
| Meadow (Plants) | Grass and flowers. |
| Decay | Pieces falling apart, in levels 1 to 5. |
| Light | Shadows painted with darker blocks. |
| Technical > Blacklist Blocks | Blocks it should never use. |

## Rivers & Paths

| Section | Use it to |
|---|---|
| Type | River, stream, road, street, railway, trail, power line, or wall and fence. |
| Shape & Size | Width, depth, **Route** (straight, following the ground, or a natural curve), bends and slopes. For a power line: height, distance, cables and sag. |
| River | Flowing water, waterfalls, rocks, plants and banks. |
| Details | Markings, sidewalks, lamps, worn roads and desire paths. |

See [Area Builder](Area-Builder), [Cloth](Cloth-Builder) and [Loft](Loft) for the options of those tools.

## Trees, bushes and mushrooms

| Section | Use it to |
|---|---|
| Mode | Under the preset. One tree at a time, or **Brush** for many. Brush can mix several presets. |
| Shape & Size | Shape, height, trunk, crown start, lean and roots. For bushes and mushrooms their own sizes. |
| Colours | Ready colours for the whole plant. |
| Branches | Number, angle, length and levels. **Tiers** for pines, **Crown Form** for cartoon trees. |
| Crown | Width, clumps, density and hanging leaves. |
| Details | Slab and stair trim, ground around the base. |

## Palette & Ruins (Structures and Utilities)

**Palette** swaps the wood, stone and painted blocks of the whole build for a ready set, dark for dark and light for light. Glass, lights, metal and plants stay. **Original** goes back to the blocks of the preset.

![One house in 14 of the palettes](images/features/palettes.png)

**Ruin Level** goes from 0 (off) to 5. Low levels break glass, open holes and add moss. High levels leave the lower walls, with rubble round them. The seed changes where it breaks.

![Ruin levels 0 to 5](images/features/ruins.png)

Both stay on when you pick another preset.

### Palettes with their colours

![One house in 12 palettes, one castle in 12, and trees](images/features/generated-palettes.png)

- Every palette, block style and colour menu shows its colours beside the name. For a build the squares show what **its own** blocks turn into.
- **Blocks of this build** under the presets: the main blocks of what is shown now. Rest the mouse on a square for its name.
- **Generate Palettes** makes eight new ones to click on; press again for eight others. It is in Structures, Utilities, the area tools, Terrain (rock, ground and soil together, or one list), Trees, Rocks and canyons.
- **Every Copy Another Palette** (Layout & Flying) and **Every House Another** (villages and streets) give each build colours of its own.
- 29 ready palettes.

## Structures

| Section | Use it to |
|---|---|
| Shape & Size | Plan (square, L, T, U...), length, width, wings, floors and their height. |
| Walls & Windows | Windows, timber, shutters, jetty, plinth, arched windows, outside stairs. |
| Roof | Shape, pitch, eaves, ends and chimneys. |
| Additions | Stair tower, porch, bay windows and sheds. |
| Facade, Balconies | Windows, pilasters, bands and balconies of tall buildings. |
| Inside | Rooms, empty rooms behind the windows, thicker walls. |
| Depth & Relief | Deep windows, wall blocks on corners and columns, ledges. |
| Seed & Variation | How much every new seed changes: sizes, plan, roof, porch, towers. |

**Recessed Panels** (Timber Houses with a Jetty) sets the walls one block back between the beams, so the frame stands out. It's on at the start.

## Utilities

| Type | Main sections |
|---|---|
| Ship | Shape & Size, Masts & Sails, Water |
| Airship | Balloon, Ship |
| Submarine | Shape & Size, Tower & Deck, Fins & Propeller, Inside & Water |
| Road Vehicle | Vehicle, and Side by Side to park several in a row |
| Harbor & Village Parts | Piece |
| Bridge | Shape & Size, Structure, Deck & Details, Underside & Details |
| Letters & Words | Text, Blocks Of The Letters, Behind The Letters, How It Stands, Light |
| Billboard / Sign | Content & Neon, Shape & Size, LED Rows |
| Maze | Shape & Size, Layout, Details |
