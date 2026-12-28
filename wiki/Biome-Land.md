# Biome Land

Click the outline of a new land, draw regions with their own biome inside it, and set points for the height. The land grows on the ground that is already there and meets it at the outline.

![Four lands made on uneven ground](images/features/land.png)

![How to put several biomes into one land](images/features/land-steps.png)

1. Right-click the outline of the whole land: two points for a rectangle, three or more for any shape. The land itself is always a plain without trees or rocks, only grass and a few flowers.
2. Choose a biome under **Add A Biome**, then right-click where it goes, inside the land. Repeat for up to 12 regions. The list at the top shows which one your next clicks belong to; click a line to go back to it.
3. For a hill or a valley of your own, turn on **Clicks Add Height Points**, click inside the land and pull the point up or down.
4. **Enter** places everything, as one undo step. **Delete** removes the last point.

Every point can be moved with the arrows or under **Points**. Where two regions lie over each other, the later one wins.



**Points, lines and names are drawn on the screen**, over the game: always in front, always the same size, also behind hills. The chosen point is yellow; when it is out of sight, an arrow at the edge shows where it is. Click the head of another point to choose it. They show while the tool window is open. **Plan Only** shows just the lines and names, without any blocks.

![Points and names on the screen](images/features/screen-marks.png)

## Base Height

- **Fixed Base Height** (section Shape & Size): the plain between the biomes lies at the Y you set, for example 100, whatever the old ground is. Canyons, lakes and depressions go down from there, mountains and plateaus go up. At the outline the land slopes to the old ground.
- **Stay Above The Void**: without a fixed height, the land is lifted just enough when a canyon or a lake would go under the bottom of the world.
- **Hollow Inside**: only a shell of rock 20 blocks thick, for far fewer blocks.
- **Base Land** (choose The Land in the list of regions): what lies between the biomes. **Nothing** is the default: no block of it changes, neither ground, trees nor water; it only says how high the biomes start (**Fixed Base Height** sets that Y). For new land between the biomes choose a plain, hills, mountains, dunes, mesas, plateaus, a canyon, terraces and more, with blocks of your own. **Plain** with **Height Of The Base Land** at 0 is completely flat.
- **Old Water Runs In** (section Rivers & Lakes, off by default): off = ponds inside the new land disappear, rivers and seas beside it stay where they are. On = the water that is already there fills new land that lies lower.

## Biomes

Plains, Forest Hills, Pine Highlands, Birch Hills, Dark Forest, Jungle Hills, Autumn Hills, Cherry Meadow, Swamp, Savanna, Rocky Mountains, Snowy Peaks, Snowy Forest, Desert, Badlands, Volcano, Mushroom Land, Lake, Beach, Flower Meadow, Crimson Land and Warped Land.

- Mountains and volcanoes rise towards the middle of their region, so a bigger region gives a wider mountain.
- A lake never stands higher than the lowest place of its shore.

### Great Lands as regions

![Great Lands inside one outline](images/features/land-great.png)

All 153 [Great Lands](Terrain) can be a region too: **Add Plains**, **Add Ready To Build**, **Add Real Places** and **Add Fantasy Lands**, each with pictures.

- The height fits by itself: the land follows the ground at its border, is made as tall as the world and the size of the region allow, and canyons are dug in.
- **Height Of This Region** makes it lower or taller. Lands with water level their shore.
- A bigger region shows more: 150 blocks or more for mountains and canyons.

## The land that is there

- **Follow Old Land**: 0 (the default) = the old hills are levelled, so the land becomes a plain. 1 = the new land stands on the old hills.
- **Edge Width**: blocks from the outline until the land has its full height.
- **Keep Buildings**: planks, bricks, cobblestone, slabs and other built blocks stay, and the land goes flat towards them. Things made only of earth, stone, sand or terracotta count as land.
- **Clear Old Trees And Plants**: off = they stay, and higher land buries them.

## Borders and shape

- Biomes do not mix: each one keeps its ground and its trees inside its own outline. **Mix The Ground At Borders** turns patches of both grounds on.
- **Blend Width**: how wide the slope between two biomes is. **Irregular Borders**: 0 = exactly as drawn.
- **Curved Outlines**: off = straight lines from point to point.
- **Height** for the whole land, **Height Of This Region** for one region.
- **Erosion**: rain cuts valleys into the slopes.

## Plan first

![The plan with its names, and the land made from it](images/features/land-plan.png)

**Plan Only (Names, No Land)** makes nothing. Every biome, plateau, depression, landmark, town, river, bridge and height point shows as a coloured outline with its name in the middle, turned to where you look. It is quick on very big lands too.

- **Name On The Plan** gives a region a name of your own.
- **Place The Plan As Blocks** puts outlines and names into the world; your outlines stay in the tool.
- Turn **Plan Only** off and the same outlines become the real land.

## Plateaus, depressions, plains and landmarks where you want them

![A plateau, a depression and a plain; an arch on one point, pillars and spires inside outlines](images/features/land-areas.png)

Choose one under **Add An Area** and right-click its outline inside the land: two points make a rectangle, three or more any irregular shape. An area may lie over several biomes; up to 24 fit into one land.

- **Plateau** and **Depression**: **Height** or **Depth** in blocks, **Slope Width** (1 = a cliff) and **Flatness**.
- **Sub-Plateaus Around** and **Sub-Depressions Around**: tables round the main one, each at another height, stepping down to the land (or up to it). The number is how many blocks they reach out. **Levels Inside** does the same inside the outline.
- **Worn Edge**: gullies and ledges in the edge, crags of the Rocks tool in the slope and fallen blocks at its foot.
- **Plain**: levels the land to its average height.
- **Landmarks**: 15 great ones, shown below, and the smaller pieces of the Terrain tool. One point puts one landmark right there; an outline spreads **How Many** inside it.

![A plateau with sub-plateaus and a depression with sub-depressions](images/features/land-sub.png)

A deep depression beside water of the old land fills with that water. For a lake use the Lake biome.

### The great landmarks

![The 15 great landmarks](images/features/landmarks.png)

The ground rises towards them, their rock follows the biome, soil and plants lie on every ledge and vines hang from the edges.

- **Size** goes up to 4, and **Height Or Depth** stretches them up to 5 times: upwards, or downwards for the Great Sinkhole, the Canyon Rift and the Impact Crater. They always stay inside the world.
- **Sea Stacks** also stand in water. **Hot Spring** and the holes dig into the land.

## Towns, rivers and bridges on the new land

They are in the same list, **Add An Area**.

- **Town**: click its outline and choose a style or a European city. **Level The Ground Under Towns** flattens the hills there a little. More options are in the Area Builder.
- **River**: click along its way, two points or more. It runs from the higher end to the lower one and winds between your points. **Bridges By Themselves** puts a bridge where it runs straight, about one for every 130 blocks.
- **Rivers By Themselves** and **Lakes By Themselves** (above the list of regions): rivers that find their own way over the finished land, from the hills to the lowest places and the outline, with bridges if you like. They do not show in the plan.
- **Biggest River Runs To**: the side of the land where the biggest of these rivers leaves, whatever the seed.
- **Runs To** (in a biome with canyons, mountains, hills, dunes, plateaus or a Great Land): the compass direction its canyon, river, valley or ridges run to. A canyon then always goes through the middle of the region.
- **Look To** (in an area for landmarks, and under Landmarks): where an arch opens, a rock leans, the water falls or a rift runs to. Landmarks that look the same from all sides do not have it.
- **Bridge**: click both ends. It lies along the grid. Six styles.

![Two lands with rivers that found their own way](images/features/land-rivers.png)

## Effects from the Terrain tool

![Landmarks, glitch and missing chunks, decay, a canyon with strata, plateaus with pillars, rocks and snow](images/features/land-effects.png)

The sections below the biome list change the whole land. To change only one biome, click it in the list and tick **Own Effects For ...**: the same sections then belong to that region.

- **Relief** (beside the biome): another shape for the same biome, such as a savanna with canyons or a forest on plateaus.
- **Own Ground / Soil / Rock Block**: your blocks instead of those of the biome.
- **Shape Details**: roughness, ridge sharpness and terraces.
- **Squares, Glitch & Walking**: boxes, broken tiles, missing chunks, and slabs on every step. **Hole Depth** 0 deletes everything down to the end of the world.
- **Landmarks**: slabs, arches, horns, rock towers and pillars, up to 12 of each.
- **Rocks, Caves & Snow**: caves are also cut into the old land; the preview shows only their mouths.
- **Surface**: weathering, rock on slopes, strata, soil patches, rock rims, smooth rocks.
- **Meadow (Plants)**: 19 plant sets. **Decay**: levels 1 to 5.

Effects fade out at the outline and keep away from lakes, lava and buildings. Floating Islands, Layered Caves, the arena and baked shadows are only in the Terrain tool.

## Big lands

![A land of 1024 x 1024 blocks](images/features/land-big.png)

A land can be up to 1024 x 1024 blocks.

- **Reading**: only loaded chunks can be read. The window says how much is done; fly over the rest. What was read stays when you move points. After you change the world under it, press **Read The Land Again**.
- **Placing**: Enter places the loaded part. Fly to the rest and press Enter again until the window says that everything is placed. Every part is an undo step of its own. Change no options in between.
- **Preview**: over about 550 x 550 blocks the trees are left out of it, but they are placed. You can change this under Seed.
- **Relief Width** makes hills and mountains wider. Use it together with **Height**.
- The highest mountains are pressed down softly under the top of the world.
- A land of this size takes about 10 seconds to make and up to 1 GB of memory. Give the game 6 GB or more.
