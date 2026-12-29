# Area Builder

Click the corners of an area and it is filled with a whole forest, village, harbor, dungeon or theme park. It also makes server lobbies, maps for minigames, streets with houses, ground details and islands, furnishes rooms and changes the blocks of finished builds. Choose which one with **Type**.

1. Right-click two opposite corners for a rectangle, or three and more corners for any outline.
2. Wait for the preview. **Reroll** gives another version with the same options.
3. **Enter** places everything as one undo step. **Delete** removes the last corner.

There is no fixed size limit: the memory given to the game decides. Big or dense areas take a few seconds. The ground is only read in chunks your game has loaded.

## Forest

![The 57 kinds of forest](images/features/forests.png)

- **Forest**: 57 mixes of trees, bushes, plants and floor. **Green Woods**: Temperate, Oak Wood, Old Mossy Wood, Birch & Aspen, Mountain Mixed Wood, Apple Orchard, Stylized Wood; **Conifers**: Pine, Fir Wood, Tall Pine Stand, Larch Wood, Redwood, Red Cloud Pines; **Warm & Dry**: Savanna, Baobab Plain, Dragon Blood Highland, Joshua Tree Desert, Eucalyptus Wood, Olive Grove, Italian Cypress Wood, Palm Coast; **Water & Jungle**: Jungle, Rain Forest, Bamboo Grove, Swamp, Cypress Swamp, Mangrove Shore, Willow Banks; **Autumn & Gold**: Autumn, Red Maple Wood, Golden Aspen & Ginkgo, Golden Cloud Trees, Golden Glade; **Blossom**: Cherry, Cherry & Cloud Pine, Magnolia Wood, Wisteria Wood, Jacaranda Wood, Flowering Azalea Wood, Orchard Colours; **Snow**: Snowy, Snowy Firs, Frozen Wood, Cartoon Snow; **Dark & Dead**: Dark Forest, Blackwood, Ghost Wood, Burnt & Dead, Dead Swamp; **Cartoon & Fantasy**: Cartoon, Cartoon Conifers, Cartoon Autumn, Cartoon Candy, Stylized Fantasy; **Nether & Mushrooms**: Crimson, Warped, Giant Mushrooms.
- **Own Trees**: up to four trees of the tree tool, stylized and giant ones too, instead of those of the forest. Bushes, plants and floor stay.
- **Mushrooms** starts at 0: no forest has any until you raise it. Only Giant Mushrooms is made of them.
- **Density**: from trees far apart to crowns growing into each other.
- **Space Between Trees**: 0 to 80 blocks more between every two trees, down to single trees on a plain. Biome Land has the same slider.
- **Small Trees**, **Bushes**, **Mushrooms**, **Plants**, **Fallen Logs** and **Rocks**: how much of each. 0 leaves it out.
- **Clearings**: open places with grass and flowers.
- **Soft Edge**: the forest gets thinner towards the outline.
- **Paint The Floor**: patches of podzol, moss, sand or nylium on the ground.

- **Only On Earth**: roads, floors, stone, sand and snow blocks stay as they are, and no trees grow on them.

Plants only stand on earth, so on bare stone you get trees but no grass. Nothing grows under water, except in shallow water in the Swamp. Trees that are already there stay, and new ones keep their distance.

### Forest brush

![Cherry, redwood and birch painted next to each other](images/features/forest-brush.png)

Set **Fill** to **Brush** to paint the forest instead of clicking corners.

1. Pick a **Forest** and a **Brush Radius**.
2. Hold the right mouse button and paint. A coloured line shows what is painted.
3. Let go, and the forest grows as a preview.
4. Pick another **Forest** to paint that kind next to the first one. Strokes join without trees inside each other.
5. **Enter** places everything. **Delete** takes back the last stroke.

- **Erase**: strokes take painting away. Trees already placed stay.
- **Place When Released**: every stroke is placed as soon as it is grown, without Enter.
- **Change All To This Forest**: everything painted and not placed yet becomes the chosen kind.

## Village / Town

![The village styles](images/features/villages.png)

![30 more places from all over the world](images/features/villages-world.png)

The area is cut into blocks by streets. Big buildings go near the middle, and houses line the streets with their fronts to them. Each house has a foundation and a path from its door. In villages, towns, cities, harbours and ready scenes every build is set into the ground like in **Structures**: floors level with the land, steps where they are needed, and a way into every ground floor.

- **Style**: every style builds in one single way: its houses, big buildings, streets, trees and lamps belong together. The menu is sorted by building style (table below), and Naples, Amsterdam, Paris and the other cities are right under European Town. It also sets the usual sizes.
- **Which Houses**: untick the houses you do not want in this village. Every house has its picture.
- **Block Size** and **Street Width**: how the area is cut. Two rows of houses need blocks of about 40.
- **Houses**, **Gap** and **Front Yard**: how close together it all stands.
- **Max Slope**: a plot steeper than this stays empty. Raise it on hills.
- **Palette** and **Ruin Level**: change every building at once, for example into an abandoned village.
- **Surround With**: a wall, hedge, fence or city wall on the outline, open where a street goes through.
- **Market & Farmyards**: stalls round the square; pens, coops, hay and carts behind the houses, a barn in bigger country villages.
- **Fields** appear only in villages. **Parked Cars** appear only in towns and cities that have cars.

| Building style | Villages |
|---|---|
| Medieval & Country | Medieval Timber Village, Country Village, Storybook Village |
| European Towns | European Town, European Town: Closed Blocks, Grand Old Town, Trulli Hamlet, Renaissance Town |
| Cold Lands | Viking Village, Alpine Chalet Village, Log Cabin Camp, Steppe Camp |
| Warm Lands | Mediterranean Town, Desert Pueblo, Tropical Village, Tower Town Of Yemen, Mud Town Of The Sahel, Moorish Town, Brazilian Colonial Town, Old West Town, New Orleans Quarter, Inca Village, Aztec Town, Amazon Village |
| Asia | Japanese Village, Old Asian Shop Town, Red Pagoda Town, Shogun Village, Hanok Village, Thai Village, Balinese Village, Himalayan Village, Rajasthani Town, Japanese Suburb |
| Fantasy | Mushroom Village, Fairy Village, Spooky Village, Pirate Town, Hobbit Shire, Goblin Slum, Orc Camp, Dwarven Halls Town, Candy Land, Atlantean Town, Solarpunk Village, Honeycomb Village, Vampire Town, Clockwork Town, Alien Colony, After The End |
| Steampunk | Steampunk Workshops, Great Steampunk Town |
| Stacked & Neon | Favela, Cyberpunk District, Patchwork Quarter |
| Modern & City | Modern Suburb, Art Deco City, Bauhaus Settlement |

The favela, cyberpunk, patchwork and great steampunk places have very large buildings: click an area of 200 x 200 or more.

If only a few houses fit, click a bigger area or lower **Block Size**. A village needs about 100 x 100 blocks to look right, and a city about 150 x 150.

The villages are built from the newer houses now: storybook and timber manors, longship halls, chalets, lodges, houses on stilts.

![Villages](images/features/villages-new.png)

### Street plans, poles and flags

![Rings round a square, winding lanes, one main street, and canals](images/features/street-plans.png)

- **Street Plan**: Blocks (Grid), Rings Round The Square, Winding Lanes, One Main Street or Along The Hillside. **As The Place** picks the one that suits the style: medieval and old European towns grow in rings, mountain and seaside towns follow the slope, Viking and pirate places stand on one street, cities have a grid.
- **Main Street Runs To**: the side of the world the first and longest street leads to, in eight directions. With rings it is the first gate. In a grid, in City Blocks and in the Theme Park the streets are straight, so it chooses only between north-south and east-west. World Studio has it too, for a town that is chosen on the map.
- **River**: a Stream, River or Wide River through the town, city blocks or theme park. Streets cross it on bridges, both banks get houses and the square stays dry. **River Runs To** sets its line, **River Banks** gives it green banks with beaches or stone quays.
- **Poles**: Electric Poles With Lines (some lines also run to the houses), Poles With Flags, **Little Flags Over The Streets** or **Lanterns Over The Streets**: strings that go from pole to pole across the street. Two flag colours of your choice. **As The Place** picks lines for modern places, little flags for old towns and lanterns for Asian ones.
![Strings of lanterns and of little flags](images/features/street-strings.png)

- **City** (European Town only): Naples, Amsterdam, Bruges, Victorian England, Paris or London. It sets the houses, the streets and, in Amsterdam and Bruges, the canals.

### Old trees and furnished houses

![A village built into a wood](images/features/village-trees.png)

- **Old Trees**: what happens to the trees and plants that already grow there. **Cut What Is In The Way** takes whole trees, never half of one, and leaves the others. **Keep Most, Build Round Them** looks for plots with hardly any trees, so there are fewer houses. **Clear The Whole Area** and **Leave Them As They Are** do what they say. In the first two, streets move to the side where fewer trees stand, and a Street With Houses bends round them.
- Logs without leaves count as something built and stay.
- **Furnished Houses**: every closed room gets furniture that fits it, living room and kitchen below, bedrooms above. Floors without stairs are joined with a ladder.
- Both are also in **Street With Houses** and **City Blocks**.

### European Town: Closed Blocks

![A European town of closed blocks round a square](images/features/closed-town.png)

A style of its own in the **Style** list, below the normal **European Town**. Row houses stand wall to wall round every block, with a corner house on every corner and gardens inside. The square is a whole block with a fountain and trees, so all the others stay closed; it needs an area with four blocks or more. The options are those of **City Blocks**. With **Closed** at 1 the houses follow even steep ground, and trees in the way are cut.

## High-Rise City

![High-rise cities](images/features/cities.png)

![The new towers, river and bridges](images/features/new-cities.png)

Click about 250 x 250 blocks. The city stands on one level, every block is filled with towers cut to their plot, and road viaducts, trains and bridges go over the streets and through the towers in tunnels.

- **City**: Modern, Art Deco, Steampunk, Cyberpunk, Old Brick, Green Future, Concrete, Stacked Old City and Oriental, each with its own towers, piers, trains, bridges and lamps. The **Tall & Chaotic** ones are up to 240 blocks high, with towers on the roofs of other towers and ways one over the other.
- **Tower Height**, **Chaos**, **Block Size**, **Street Width**: the shape of the city. **Chaos** 0 = orderly and highest in the middle.
- **Rooms Inside**: walls, stairs and furniture. Needs many more blocks.
- **River With Great Bridges**: one street becomes a river with ships, and every street that meets it gets a great bridge at road level. Needs a city about 210 blocks wide.
- **Public Buildings** (0 to 8): stadium, opera house, school, market hall, conservatory, bank and fire station, as many as there is room for.
- **Building Sites** (0 to 6): houses still being built, with a tower crane.
- **Road Viaducts**, **Train Lines**, **Height**, **Bends**: what runs up high. Every train line gets a train and, where there is room, a station with a lift tower.
- **Through The Towers**: off = the viaducts stay over the streets.
- **Bridges Between Towers**, **Traffic**, **In The Air** (airships over the steampunk city, flying cars over the cyberpunk one).

### Streets, bridges and wires

* **Bridges Over The River**: bridges that open (raised leaves or a lift) and leave room for the great ships, or fixed great bridges.
* **Poles With Wires** and **Traffic Lights & Signs**: electric poles joined to the houses, traffic lights at the crossings, stop, speed and parking signs, green boards over the viaducts.
* Bridges between towers go from a real floor to a real floor, each city with its own design, held by struts in the wall or a pillar where the span needs it.
* Viaducts no longer pass through museums, markets, gardens and other public buildings.

![Lift bridge, poles and signs](images/features/city-streets.png)

## Bridge (Bank To Bank)

![Bridges between two clicked places](images/features/bank-bridges.png)

Click the ground where the bridge begins and where it ends. It goes in any direction, starts and ends at the height of the ground, climbs when one bank is higher, and its piers go down to the bed. More clicks go on with another bridge.

- **Bridge**: 16 kinds. *Automatic* picks one that fits the length and the depth; **Reroll** picks another. Small ones start at 7 blocks, great ones need 41 to 81.
- **Road Width** (0 = as usual) and **Rise In The Middle**, so that ships fit under it.
- One end can be up to 45 blocks higher for every 100 blocks of length. Over 280 blocks it is built in several parts.

## Railway

![Railways over valleys and through hills](images/features/railways.png)

Click two places or more. The line bends through them and finds its heights by itself: banks and cuttings, bridges over water and valleys, tunnels with stone fronts through hills.

- **Railway**: Old Stone, Red Brick, Modern, Steampunk or Timber, each with its own bridges, stations and train.
- **Tracks** (1 or 2), **Stations** (none, at both ends, at every point) and **Train**, which follows the bends.
- **Size**: blocks for one metre. **Steepest Slope**: a small one makes more bridges and tunnels.

## Rivers & Lakes

![Rivers and lakes on four kinds of ground, from above](images/features/rivers.png)

Click the area and the water finds its own way: it is calculated where rain runs down from every column. The places where most of it comes together become rivers, hollows fill up to the lowest point of their rim, and every river ends in water that is already there or at the outline.

- **Water**: Rivers And Lakes, One Big River, Mountain Streams, Lakes Only or Pond Land. It sets the numbers below.
- **Rivers** and **Side Streams**: how many, and how many smaller ones run into them. **Width** and **Depth** are those at the end of the biggest river.
- **Main River Flows Through**: the biggest river comes in on the far side of the area instead of having its spring inside.
- **Main River Runs To**: the side of the area where the biggest river leaves (North, North East, ...); it comes in on the opposite side, with every seed. The other rivers still follow the ground. By Seed = where the ground is lowest.
- **Winding**: bends grow by themselves like in a real river: a beach on the inner side, a steep bank and deep water on the outer one. Loops whose ends meet are cut off and can stay behind as still water. Slopes hold the river in its valley.
- Wide rivers get islands. Steps in the water are ragged rapids with stones.
- **Fill Hollows**: natural hollows become lakes. **More Lakes** digs new ones into level places where a lot of water comes past.
- **Bank Width**, **Shore**, **Plants**, **Trees On The Banks** and **Stones**: how the ground comes down to the water, and what lies and grows there.
- **Bridges**: they find their places by themselves, where the big river runs straight.
- **Old Trees**: trees in the water and on the cut banks go as whole trees. With **Leave Them As They Are** trunks can be left hanging.
- The water never runs uphill, and on steep places it falls. Buildings made of planks, bricks and the like are left alone: the river goes round them.

![A river through a wood](images/features/river-forest.png)

Old trees in the way of a river go as a whole, however tall they are. A branch that only hangs over the water stays. The rivers of Rivers & Paths do the same.

## City Blocks (European Rows)

![Closed blocks of European row houses](images/features/city-blocks.png)

Streets cut the area into blocks, and each one is lined with European row houses, wall to wall, with corner buildings and gardens inside.

- **Houses**: another style for every block, for every house, or one of six styles for all.
- **Min / Max Floors**, **House Depth**, **Corner Buildings**, **Shops**, **Closed** (less than 1 leaves gaps).
- Every house stands at the height of its own ground, so the rows climb hills in either direction. **Max Slope** says when a plot is too steep.

## Harbor

![Four harbors](images/features/harbors.png)

Click the corners over a shore, with some land and some water inside. The quay follows the shoreline and the water is deepened for the ships. On dry land, a basin is dug and filled with water.

- **Harbor**: Old Harbor, Fishing Docks, Cargo Port or Steampunk Port.
- **Land Side**: where the land is. Automatic picks the side with the least water.
- **Ships**: how many places have a ship. **Containers** sets how high they are stacked in a Cargo Port.
- **Breakwater**: a stone arm with a lighthouse on its end. It needs an area over 60 blocks wide.
- **Reef**: corals and weed on the free floor of the bay, clear of piers and ships (only in the sea).

It needs at least 36 blocks in both directions. About 100 x 100 looks right, and 130 for a Cargo Port.

### Great harbors

![Three great harbors](images/features/great-harbors.png)

**Great Sailing Harbor**, **Great Modern Port** and **Great Steampunk Harbor** are for the big ships of the Building tool. Take 250 x 220 blocks or more; the least is 120 x 120.

- Stone moles with ships of 40 to 150 blocks, two breakwaters with a lighthouse, tall cranes, warehouses, and containers or a railway.
- **Shipyard**: a dry dock in the quay with a ship half built between scaffolds, under a big crane. The land needs about 65 blocks behind the quay.
- **Rooms In The Ships**: decks with bunks, holds and engine rooms.

## Airport

![An airport and a wind farm](images/features/airport-windfarm.png)

The land of the area is levelled and runs softly into the hills round it. From 75 x 120 blocks you get a runway, a small hall, a tower, a hangar and little planes. From about 220 x 290 there are two runways, airliners at glass bridges and a car park.

| Option | What it does |
|---|---|
| Runway Direction | The longer side, or a fixed one |
| Buildings | On which side of the runways the hall, the tower and the hangars stand |
| Runways | One to three, or what fits |
| Colour | Of the buildings and doors |
| Parked Planes | At the gates, in the hangars and one ready for take-off |
| Higher Or Lower | Moves the level of the whole field |

## Area Size

Every kind that is marked with corners has a header **Area Size** right under the preset. For the kinds that work on a build it also has **Height Above** and **Depth Below**. **One Click Marks It All** makes an area of the width and length you set round your next click, up to 2048 blocks; after that the two sliders change it at once. **Load Missing Chunks** (section Technical) loads, or generates, land beyond your render distance by itself, so you need not fly there. It works in your own world.

**On a server** nobody but the server can load land. When part of the area is missing, the window says how many chunks, and the button **Teleport There And Load Them** takes you to them stop after stop, keeps what it reads and brings you back to where you stood. **Stop And Bring Me Back** ends the trip at once. You need creative or spectator mode, and the server has to allow Axiom's teleport or `/tp`.

## Dungeon

![The 10 kinds of dungeon, without ceilings](images/features/dungeons.png)

Rooms and corridors under the area. Every room can be reached, and a spiral stair leads up to a small stone roof on the surface.

![A dungeon on the ground and one in the air](images/features/dungeon-places.png)

- **Size**: up to 400 wide, 400 long and 250 high, with tunnels up to 30 from the middle to the wall. Big halls get bays and noses in their walls and longer, thicker dripstones. The biggest take 5 to 20 seconds. Under the ground a cave needs its height in rock below you; where the world is not deep enough, it goes on top.
- **Place**: **Under The Ground**, **On The Ground** (a building with battlements, barred windows and a gate) or **In The Air** (the same on floating rock, with a stair tower down to the ground). **Height** sets how high it floats.
- **See Inside**: the preview is drawn without ceilings, and a dungeon under the ground is shown above it. It is always placed whole and at its real height.
- **Depth**: earth between the lowest ground of the area and the first ceiling. **Levels**: up to 5 floors on top of each other.
- **Rooms**, **Room Size** and **Extra Ways**: how full and how branched it is.
- **Cave Rooms**: how many rooms are rough caves.
- **Furnish**: treasure, library, cells, throne, crypt, pool, forge, altar and store. Turn it off for empty rooms.

It needs at least 25 blocks in both directions.

## Cave

![The 39 kinds of cave, cut open](images/features/caves.png)

Digs the hole and puts a shell of rock round it. **One click** is one cave. **More clicks** make a chamber on every point, with tunnels from one to the next; the arrows move the points, also up and down.

- **Cave**: 39 presets, from a plain stone cave to crystals, lava, ice, ruins, a dragon's gold or a garden under a hole in the roof. Each one sets everything below, and all of it can be changed.
- **Place**: **Under The Ground** hollows out the rock below you, with **Rock Above** its roof. **On The Clicked Block** puts a hill with the cave in it there, for flat worlds or the air. Where the world is not deep enough, it goes on top by itself.
- **See Inside**: the preview is drawn without the upper half, and a cave under the ground is shown above it. It is always placed whole and at its real height.
- **Shape**: 9 shapes, width and length up to 200 and height up to 120. **Side Tunnels**, **Tunnel Width** and **Roughness** change it further.
- **Shell**: thickness of the rock round the hole, 0 to 16. It keeps out water, sand and other caves. 0 only digs.
- **Ways In**: a tunnel to the outside, from the side you choose, and a hole in the roof.
- **Water**: a lake of water, lava, ice or powder snow, with falls down the walls.
- **Inside**: dripstones, crystals, plants and life, glowing blocks, and things left there: an old mine, ruins, giant bones, treasure, a shrine or a camp.
- **Blocks**: your own blocks for walls, floor, roof, dripstones, crystals and lights, up to four of each.
- **Gates**: up to 12, evenly round the cave: 2 face each other, 3 make a triangle, 4 stand in the corners. Set their width (up to 81), height (up to 100), style (open arch, portcullis, raised portcullis, great doors), stones and turn. The way behind them ends after some blocks or climbs to the surface.
- **Pull Forward** (Gates): every gate stands up to 150 blocks forward into the cave as a long vaulted gatehouse; **Way Behind** makes it longer to the back. It stops where it would meet the next gate.
- **Paths To The Middle** (Gates): a paved way from every gate to a round place in the middle, over water too.
- **Dragon's Gold** (under Things Left There, and in the Dragon's Lair presets): gold heaped in the corners or all over the floor, with gems, great treasures and claw marks. A nest with eggs and a sleeping dragon can be added.

![A dragon's lair, great doors, a raised portcullis and a cave with four gates](images/features/cave-gates.png)

## Sea Floor

![The 20 kinds of sea floor, without the water](images/features/sea-floor.png)

Click two corners over the sea (or more, for any outline). Everything is placed under water and is waterlogged. On dry land it digs a basin and fills it. The preview hides the water.

- **Sea Floor**: 20 presets. Each one sets everything below, and all of it can be changed.
- **Depth**: water over the floor; **0** leaves the floor as it is. **Trench** cuts a crack through the area.
- **Corals**, **Size Of The Corals**, **Colours**, **Kelp** (over 0.4 also kelp as tall as trees), **Seagrass**, **Glowing Things**.
- **Sight**: sunken ship, ship graveyard, drowned ruins, sunken city, giant bones, hot vents, giant shells, rock arches or ice pillars, with **How Many**, **Ruin Level**, **Ships**, **Tilt** and **Masts Above The Water**.
- **Blocks**: your own floor, rocks and buildings.

In a flat world there are only three blocks to dig. The sea then rises over the land by itself and gets its own shore: **Raise The Sea** (-1 = automatic) and **Shore Of A Raised Sea** (sand, rock or a glass tank).

![A raised sea](images/features/sea-raised.png)

## Ready Scene

![The 20 scenes](images/features/scenes.png)

A whole place in two clicks: a middle, ways, everything that belongs there along them, fields, trees and an edge. Only buildings and decoration. From 40 x 40 blocks; 80 to 150 shows the most.

- **Scene**: fairs, camps, farms, and places out of town.
- **How Full**, **Small Things**, **Trees**, **Fields** (farms only; on a slope they step like terraces).
- **Ways From The Middle**, **Width Of The Ways**, **Entrance**, **Gate**, **Lamps**, **Edge** (fence, hedge, palisade, low wall).
- **Old Trees**: what happens to trees that already grow there.
- **Colours And Blocks**: wood, two cloth colours, the blocks of the ways and of the ground.

**Wind Farm Fields** covers the land with crops, barns and great wind turbines that all face the same wind. Under **Wind Turbines** you choose their **Layout** (Scattered, Loose Rows, Curved Lines, On The High Ground, Straight Rows), the side they face, their distance, their height and how much the heights differ. Other scenes with windmills, wind pumps or solar fields have the side as well. **Energy Park** joins a substation, solar fields, batteries, a reactor and more by roads.

**Any shape, not only a rectangle.** Set **Fill** to **Brush** and paint the place on the ground: it may wind, have holes and consist of several parts, and the ways follow every bend. Or keep **Corners** and set **Edge** to **Round** or **Natural**. This works for Ready Scene, Village / Town, City Blocks, High-Rise City, Theme Park, Garden / Square and Tree Village.

![A wind farm and a fair painted with the brush](images/features/scene-brush.jpg)

## Floating Islands

![The 42 presets of floating islands](images/features/floating-islands.jpg)

Click two corners (or more) on the ground they float over: 40 x 40 blocks and up, 120 and more for a village, 170 and more for a castle.

- **Preset**: 42. It sets everything below: form, rock, water, clouds, trees, blocks and what stands on it.
- **Big Island** (15 forms): crescent of cliffs with a lake in it, mountain, terraces, crater lake, great arch, broken apart, ridge, ring, stone pillars, snail shell, river canyon, square block of land, volcano, or **As Clicked**: the outline you clicked.
- **Little Islands** (6 ways): round it, a **Stairway Up**, **Floors Above** that pour their water on each other, a row, a circle, or **All Alike** with a build on each.
- **Rock Below** (11 shapes): layers, columns, cone, ragged, slabs, hanging mountains, roots, crystals, basalt, cut out of the ground, stone teeth.
- **On The Big Island**: only trees, a village, a ready scene, a great build or a giant tree. The island goes lower and gets thinner by itself when a great build needs the height.
- **Water & Clouds**: **Lakes**, streams with little cascades, **Waterfalls** in strands with **Spray** of glass; the high islands fill the lakes of the lower ones. **Clouds** are of white glass, above 0.65 a whole sea of them.
- **Details**: bridges, **Held Up By** great chains, roots, balloons or a beam of light, **Airships**, rock needles, crystals, hanging leaves, lights, loose rocks, **Turn**.
- The rock never touches the ground: the islands go up by themselves. Nothing is built above 319.

![Forms, ways of the little islands, shapes of the rock, and what holds them](images/features/floating-island-forms.jpg)

## Underground City

![The 10 cities, cut open](images/features/underground-city.png)

Click the ground over it: 45 x 45 blocks and up, 100 and more for the terraces. The city lies at its real height; the preview shows it without the roof, above the ground.

- **City**: 10 presets, from dwarven halls to ice.
- **Cavern**: depth, height, **Terraces**, **River** of water or lava, dripstones.
- **City**: **Homes In The Walls**, **Houses And Stalls**, **Pillars**, **Hanging Lodges** with bridges, **High Square** over the crossing, **Hole To The Sky**, **Stairs To The Surface**.
- **Blocks**: rock, walls, roofs and paving of your own.

## Seasons

![A village and a wood in winter, spring and autumn](images/features/seasons.png)

Changes the time of the year of a place that already stands there, yours or not. Click two corners round it; the box goes from **Depth Below** to **Height Above**.

- **Season**: winter, spring, summer, autumn or drought. **Strength**: how much changes.
- Winter: **Snow Depth**, **Frozen Water**, **Snow On Roofs** (in patches; the rim keeps its colour).
- Autumn: colour of the **Leaves**, **Leaves On The Ground**. Drought: **Water Sinks**. **Bare Trees** in winter, autumn and drought.
- Only what lies under the open sky or under leaves changes. Undo brings everything back.

## Dress A Box

![Plain volumes and what became of them](images/features/dress-a-box.png)

You decide the shape, the tool does the slow part. Build a plain volume with any blocks (walls and tops, solid or hollow, with wings, towers and sloped roofs), click two corners round it and choose a style: it gets windows, a door, corners, bands, roofs and rooms.

- **Style**: 61 styles. The shape always stays yours.
- **Height Of A Floor**, **Distance Of Windows**, **Windows**: how it is divided.
- **Door**: with or without, and on which side.
- **Rooms Inside**: hollow with floors, lamps and a ladder.
- **Roof** and **Steepness**: the roof of the style or one of 11 others. Slopes you built yourself keep their shape.
- **Blocks**: walls, trim, roof and glass of your own.

![The 61 styles](images/features/dress-styles.png)

## New Roof

![New roofs, and a build that was stretched](images/features/new-roof-stretch.png)

Takes the roofs off a build that stands there and puts on others. Every tower and wing is found by itself. When too much or too little of the old roof goes, move **Cut Lower Or Higher**. **With The Old Roof Blocks** keeps the colour.

![The roofs](images/features/roofs.png)

## Stretch A Build

Makes a build longer, wider or taller without scaling it: whole bays with their windows and whole floors are repeated. **Repeat Another Part** tries other places when the wrong one was taken.

## Furnish A Build

![Two builds before and after, cut open](images/features/furnish-all.png)

Click two corners round a finished build and every closed room is furnished at once. It finds the floors, decides what each room is and fills it; the status line says which rooms came out.

- **What It Is**: found out by the blocks, or chosen: house, castle, ship, submarine, steampunk, modern house, offices.
- **Furniture**, **Wood**, **How Much**: the look of all rooms.
- **Walls In Long Halls** divides a floor that is one long room, with doors. **Length Of A Room** sets how often.
- **Ladders Between Floors**: only where no stairs go up yet.
- **Put Furniture In**: off for paint, walls and ladders only.
- Rooms that have furniture already get no more of it. For one room at a time use [Furnish Room](#furnish-room).

### Paint The Walls

![Five wallpapers; the outside stays stone](images/features/paint-walls.png)

In **Furnish A Build** and in **Furnish Room**. Changes the blocks of the walls from the inside only: a block with a face in the open air, or one that could be seen past glass, doors, stairs or fences outside, is never touched.

- **Wallpaper**: plain, wood below, stripes, skirting and border, or fields between posts. **Colour Of The Walls**: 12 colours, or **Own Wall Block** and **Own Second Block**.
- **Colours**: one for every floor, for every room, or for everything.
- Walls between rooms and walls two blocks thick are painted. An outer wall one block thick is the front too, so it keeps its blocks; **Line Thin Outer Walls** puts a layer of wallpaper before it inside.
- Posts, lamps and shelves in the wall stay.

## Rooms Behind Windows

Makes a fake interior: only a strip of rooms right behind the windows and doors, so that the build looks lived in from outside. Click two corners round it, like Furnish A Build. **How Deep** and **Rooms Wide** set the size of the rooms, **Shut Curtains** closes some of the windows. The middle of the build stays as it is, or is emptied.

![Rooms behind the windows](images/features/rooms-behind.png)

## Settle Into The Land

![Builds before and after](images/features/settle.png)

For a build that hovers, sinks into a hill or just stands there like a toy. Click two corners close round it; the land round it is read by itself.

- **Foundation**: stone plinth, the blocks of its own walls, earth only, wooden posts or none.
- **Reach**: how far out the ground changes. Earth that got into the rooms is dug out.
- **Earth Against The Walls**: how much of the foundation the bank covers.
- **Path From The Doors**: six kinds, with half steps on slopes and lanterns beside it. Without a door it looks for a gateway.
- **Bushes & Flowers**, **Stones**: bushes never stand before a window or a door.

## Flatten Land

![One level, terraces and calm plains](images/features/flatten.png)

Makes land ready to build on. Click two corners for a rectangle or more for any outline. **What To Do** has three ways:

- **One Level**: one flat place. **Height** picks the level: the one that moves the least earth, the lowest, highest or first corner. **Higher Or Lower** adds blocks to it.
- **Terraces**: steps up a hill, each **Step Height** blocks higher.
- **Calm The Plains**: for big land. Only the small ups and downs of flat country go; hills, mountains and their slopes keep every block. **What Counts As Plain** sets how much the land may rise and fall to be a plain, **Smoothing** how wide the waves are that go, **How Calm** how much of them.

**Edges** meet the land with a soft slope, a stone wall or a straight cut. **Surface** changes the top block. **Clear Trees & Plants** off = trees stay and move with the ground. Builds inside are never touched.

## Blend Edges

![Blend Edges, Paths Between Doors and Wall Around](images/features/blend-paths-wall.png)

Takes the seam out between two grounds, or between a terrain of the mod and the world. Click corners round the seam, with land of both sides inside. **Smoothing** draws the step out, **Mix The Grounds** lets the blocks of both sides reach into each other in tongues, **Uneven** keeps the new slope natural. Trees move with the ground.

## Paths Between Doors

Click corners round finished houses: every door at the ground is joined to the others with one net of paths. They branch off each other, go round trees and walls, climb with half steps and cross water on a deck. **Join Old Paths** starts from paths that are there already. Six kinds of path or a block of your own, any width from 1 to 7, lanterns if you like.

## Wall Around

Click the corners and the wall closes by itself. **Kind** has all walls, hedges and fences of Rivers & Paths. It follows the land, ends at houses that stand in its way, and has a gate wherever a path goes through (**Gates**: also one on every side, one in all, or none).

## Dress The Shore

![The 6 shores](images/features/shores.png)

Changes a bank that is already there: sand, pebbles and boulders, reeds and mud, meadow, a wooden boardwalk or a stone quay. Click corners round it with water and land inside. **Width** is how far it reaches on both sides of the edge.

## Cellar Below

![The 9 cellars, cut open](images/features/cellars.png)

Digs a cellar under a house that already stands. Click two corners close round the house. The stairs go down along a wall inside it; small houses get a ladder under a trapdoor. **Hidden Way Out** adds a low passage to a trapdoor in the open; the status line says where it comes up.

## Backdrop

![The 7 backdrops](images/features/backdrops.png)

Far scenery for pictures: only the side that is seen, as a skin of blocks. Click two corners round the place that is looked at. **Side** and **Opening Angle** choose the part of the horizon, **Rows** put paler ones behind. The status line says which render distance it needs. Blocks that are there already stay.

## Empty A Build

![Builds with nothing inside](images/features/no-interior.png)

Takes everything out of a finished build and puts one block right behind every window and door, so it looks shut from outside. Choose a dark block, white like curtains, a glowing one for lit windows, or any other.

New builds have the same as **No Interior** in the Building Generator, villages, streets and cities as **No Interiors**.

## Detail A Wall

![One plain wall in six styles](images/features/detail-wall.png)

Click the lower corner of one plain wall, then its opposite upper corner. Only that wall changes; doors and windows that are there stay.

- **Style**: any of the 61. **Keep The Blocks Of The Wall** takes only its details.
- **Columns**, **Bands Between Floors**, **Sills & Lintels**, **Balconies**: as the style has it, with, or without.
- **Corners**, **Base**, **Cornice**: courses that stand out one block.
- In a thick wall the glass lies one block behind the face. In solid rock it gets a dark ground.

## Under Construction

![Finished builds and their sites](images/features/works.png)

Takes a finished build back to the time it was built. Undo brings the finished one back.

- **How Far It Is**: where the walls stop. **Frame Of The Rest** shows posts, beams and rafters of what is still to come.
- **Stages Round It**: timber, steel, bamboo or scaffolding blocks, with ladders. On high houses they also hang at the newest floors.
- **Crane**: a tower crane in five colours or a wooden one with a tread wheel, up to three.
- **Piles Of Material**, **Fence**, **Trodden Ground**: the site.

## Garden / Square

![The 13 gardens and squares](images/features/gardens.png)

Click two corners, or any outline, of 13 blocks or more. The plan fits the shape.

- **Garden**: 13 plans, from a French formal garden to a hedge labyrinth and two town squares. The seed changes beds, paths and trees.
- **Width Of The Ways**, **Trees**, **Lamps**.
- **Ground**: levelled or along the hills.

## Light Up A Place

![The 12 kinds of lamps](images/features/light-up.png)

Lights a place that already stands, yours or not. Click two corners round it: the tool works out how bright every floor is and puts lamps only where it is too dark.

- **Lamps**: 12 kinds. **Match The Place** looks at the blocks and picks the lamp and the wood of the posts.
- **Where**: inside, outside or both.
- **Darkest Floor**: no floor stays darker than this. 1 keeps monsters away, 10 is bright everywhere.
- **Hidden Share**: how many lamps are hidden from the start, under moss, snow or a carpet of the floor's colour, and in the leaves of trees.
- **Places For Lamps**: ceilings, walls, posts along the roads, roofs, natural caves.

## Tidy Up A Build

Repairs a build that already stands. Click two corners round it and tick what it may do.

- **Join Fences, Walls & Panes**: iron bars, panes, fences and walls reach for the blocks beside them. Arms that are there stay.
- **Floating Bits**: small groups of blocks that touch nothing go. 0 turns it off.
- **Things Without A Hold**: plants, torches, lanterns, carpets and rails over air.
- **Grass & Dirt**: grass under blocks turns to dirt, bare dirt beside grass turns to grass.
- **Leaves Never Decay**.

## Server Lobby

![The 26 themes](images/features/lobby-themes.jpg)

The lobby of a server with one click: a square with a mosaic, something great in the middle, a portal with its name for every game mode, houses and things of the theme all round, and a giant chest for cosmetics. The status line says where the spawn and every portal are.

- **Theme**: 26. New: Olympus, Atlantis, Space Station, Candy Land, Haunted Manor, Viking Fjord, Wild West, Mushroom Forest, Toy Room, Crystal Cave, Sky Garden. It sets blocks, trees, houses, portals, plan, rock and the middle; each can be changed by itself.
- **Stands On**: a floating island, the ground, a valley with cliffs, a hall with a dome and tall windows, a **Glass Dome Under Water**, a **Crystal Cave** or a **Space Station**.
- **Plan**: round square, **Boulevard** (a street with portals on both sides and a great build at its end), half circle, **Round A Lake** with bridges to the middle, **Four Courts**. In a hall, a cave, a dome or in space only the round ones.
- **Size**: 28 to 200 from the middle to the edge. **Rock Below** and its depth as with the floating islands.
- **Portals**: 1 to 16, their **Names** with commas between them. 16 frames, four fillings, one colour or each its own. **Each On An Island Of Its Own** puts them on small islands with bridges.
- **What Is Played Beside Them**: two giant things beside every portal, chosen by its name: a bed for BEDWARS, a football for FOOTBALL, dice for MINIGAMES, a sword in the stone for SURVIVAL. It knows about 40 modes; any other name gets a trophy, a compass, a star and the like.
- **Round The Square**: how many houses, things of the theme, trees and hills.
- **For The Server**: cosmetics chests, stands for NPCs and crates, blank boards, a parkour course, light everywhere, an invisible wall.

NPCs, holograms and the way to other servers come from your plugins. The portals hold no real portal blocks, which would send players to the Nether.

### Places, plans, mountains and great lands

![Places, plans and relief](images/features/lobby-plans.jpg)

**Relief** puts a mountain at the back, all round or here and there, with water coming down its cliffs, or lets the gardens climb in terraces.

![Great lands behind a lobby](images/features/lobby-lands.png)

**A Great Land Behind It** grows one of the 106 real places and fantasy lands of the Terrain tool out of the back of the lobby. **Fits The Theme** picks one: Mount Fuji for the Cherry Temple, a volcano for the Infernal Court. Its size is 90 to 220 blocks.

### Middle, portals and letters

With **Giant Thing** in the middle you choose any of the 83 [giant things](Building-Gallery).

![Pieces for the middle and portal frames](images/features/lobby-parts.jpg)

![Names over the portals](images/features/lobby-letters.jpg)

**Font** has the 47 fonts of [Letters & Words](Building-Utilities#letters--words); **Of The Theme** picks one that fits: gothic for the Medieval Town, saloon for the Wild West, horror for the Haunted Manor. The names rest on a beam over the portal, and names that would hide each other hang at two heights.

- **Letters Look**: straight, made with stairs, slabs and trapdoors, or turned to the middle in whole blocks.
- **Letter Blocks**: any of the 44 families of blocks. **Beam Under The Letters** and **Board Behind The Letters** can be switched.

## Game Maps

![The 17 games](images/features/game-maps.jpg)

Maps for the games servers play, with one click where the middle goes. **Game** chooses which, **Theme** the blocks, trees, houses and gates: the 26 themes of the lobbies, so map and lobby go together.

| Game | What you get |
| --- | --- |
| **BedWars** | 2 to 8 islands with bed, hearth for iron and gold, two stalls, team and ender chest, flags; diamond islands between them, four emerald places in the middle |
| **SkyWars** | 4 to 24 islands with chests and glass cages, small islands on the way, a middle with 8 chests, enchanting table and anvil |
| **The Bridge** | two islands with a goal pit, cages, and a bridge one block wide in both colours |
| **Duel Arena** | round, oval, eight-sided or square ring with 1 to 14 rows of seats, arches, a covered walk, two gates and boxes |
| **Sumo** | a raised ring over the void or over water, with seats and two gates |
| **Spleef**, **TNT Run** | a glass drum with 1 to 8 floors, water below, a stair outside and a gallery for who looks on |
| **Parkour** | 10 to 400 jumps round an island, of blocks, slabs, posts, little islands or glass, a pressure plate every 12, a cup at the end |
| **Dropper** | a shaft with beams, discs, blades and nets, water at the end, a pipe with bubbles that carries up again |
| **Ice Boat Track** | a closed track of blue or packed ice with kerbs, tyres, start line, seats and a middle to look at |
| **Elytra Rings** | a start island, 4 to 80 rings that lead down, a target to land on |
| **Survival Games** | a golden horn, 4 to 40 places in a ring, supplies, a pond, hills and houses |
| **King Of The Hill** | a stepped hill with four stairs, a marked place on top, 2 to 4 gates |
| **Capture The Flag** | two forts with a flag on steps, a river with three bridges, low walls |
| **Build Battle Plots** | 1 to 40 plots with numbers and borders round a stage |
| **Skyblock Start** | 1 to 40 islands: the old one, with a pond, a hut or a ruin, each with its island of sand |
| **Dance Floor** | patches, stripes, rings, checks, pixels or waves, with beams, loudspeakers and a mirror ball |

![What else can be chosen](images/features/game-map-forms.jpg)

- **The same for everybody:** what a team gets is built once and set down turned for each of them.
- **The line at the top** says where spawns, beds, diamonds, goals and flags are, for the settings of your plugin.
- **Size**, **Distance Of The Islands**, number of teams, players, floors or jumps, **Difficulty**. 0 in a number means as usual.
- **Stands**: every game knows whether it hangs in the air; you can change it.
- **In The Middle**: for BedWars, SkyWars and Parkour, also any giant thing.
- Chests are empty, stalls have no villagers and goals hold no portal: that is what your plugin fills.

## Tree Village

![The 9 tree villages](images/features/tree-village.png)

Giant trees with round houses about their trunks, decks with rails, winding stairs from the ground and hanging bridges from tree to tree. Click two corners (or more): 34 x 34 blocks and up, 100 and more for many trees.

- **Village**: 9 presets, from redwoods to giant mushrooms.
- **Trees**: how many, **Tree Height**, **Trunk Width**, **Crown** (broad, pine or mushroom cap), **Leaves**, **Hanging Leaves**, and what happens to the trees that are there.
- **Houses**: **Floors In A Tree** and **Little Lodges** beside the open decks.
- **Blocks**: bark, leaves and roofs of your own.

## Cliff Village

![The 12 cliff villages](images/features/cliff-village.png)

Slender houses that cling to a rock face, with walkways on struts, stairs, ladder towers and bridges. Click two corners (or more): 40 x 40 blocks and up, 90 and more look best.

- **Village**: 12 presets: Mediterranean, colourful harbour, white island, red lanterns, timber, desert, dwarven, elven, smugglers, monastery, witches, jungle.
- **Form**: **Cliff Face**, **Gorge** with bridges across, **Crag** with houses all round, **Rock Pillars**, or **The Ground As It Is**: it raises nothing and hangs the houses on the cliff that is already there.
- **Looks To**, **Levels**, **Ledges** (sheer rock or broad terraces), **At The Foot** (land or water), **Waterfalls**.
- **Houses**, **Floors At Most**, **Bridges**, **Green**.
- **Blocks**: rock, top, walls and roofs of your own.

## Street With Houses

![A Japanese street and a city street](images/features/street.png)

Click along the street, two points or more. It bends smoothly through them, and houses stand on its sides with their fronts to it.

- **Style**: the same styles as the villages.
- **Houses On**: both sides, or only one.
- The other options are those of the villages: street width, gap, front yard, big buildings, slope, palette and ruins.

Houses only turn in quarter turns, so on a diagonal street they stand in steps.

## Ground Details

![Rubble, flowers, fields, a camp and the sea floor](images/features/details.png)

Dresses the ground with **Rocks**, **Rubble**, **Flower Meadow**, **Crop Fields**, **Graveyard**, **Campsite** or **Sea Floor**. Use corners, or set **Fill** to **Brush** and paint, as in the forest brush.

- **Amount** and **Size**: how much, and how big.
- **Paint The Floor**: patches of gravel, podzol, sand and the like.
- **Only On Earth**: leaves roads, floors, stone and sand alone.

**Sea Floor** needs water over it. The others need dry land.

## Island

![A tropical and a pirate island](images/features/island.png)

One click over the sea makes a whole island: beach, hill, forest, a village and a harbor on the south coast. There are 8 kinds.

- **Size**: from the middle to the shore, 40 to 180. The village and the harbor need 55 or more.
- **Hill Height** and **Coast**: how high the hill is, and how deep the bays are.
- **Village**, **Harbor** and **Forest**: turn each one off if you do not want it.
- **Hide Inner Blocks**: only for the preview. The inside of the island is always placed.
- **Reef Around**: corals, weed and rocks in the shallow water (only in the sea).

## Furnish Room

![Dining room, living room, bedroom, kitchen, bar, blacksmith, greenhouse, game room and loft floor](images/features/rooms.png)

Click the floor inside a closed room that is already built, or turn on **Build The Room Too** to get the whole room, with floor, walls, windows, ceiling and door. There are 49 kinds of rooms: the usual ones of a house, and Throne Room, Great Hall, Chapel, War Room, Treasury, Prison, Alchemy Lab, Enchanting Room, Observatory, Tea Room, Fire Pit Room, Dojo, Bath House, Shrine, Workshop, Boiler Room, Control Room, Clock Room, Hacker Den, Server Room, Clinic, Noodle Bar, Arcade, Night Club, Captain's Cabin, Hammam, Crypt, Music Room, Office, Kids Room, Gym, Laundry. Every room can be made in every style; the menu lists the ones that suit the style first.

![Rooms of the styles](images/features/room-styles.png)

| Style | Look |
|---|---|
| Mansion | High chair backs, wooden panels, fireplace, glass chandelier |
| Modern | Quartz, curved sofa in big living rooms, lamps made of rods |
| Medieval | Fences, stone, candles and lanterns |
| Simple | Plain blocks only |
| Castle | Stone, long tables, banners, armor, columns and gate chandeliers |
| Japanese | Tatami, paper screens, scroll alcove, low tables, paper lamps |
| Steampunk | Copper pipes, gears, boilers, bulbs |
| Cyberpunk | Dark walls, light strips, screens, neon; no wood |
| Wizard | Books, amethyst, potions, a circle in the floor |
| Gothic | Blackstone, red cloth, candles, skulls |
| Arabian Palace | Star tiles, cushions, many small lanterns |
| Pirate Ship | Planks, crates, bunks, charts |

All but Simple use block states of the debug stick, such as doors as chair backs and corner stairs as table legs. They stay as placed until a block next to them changes.

- **Second Wood** is for chair backs, arms, doors and panels. **Colour** also chooses the material of the seats.
- **Build The Room Too**: a new room round the block you click, with **Width**, **Depth**, **Height**, **Far Wall**, **Windows** and **Ceiling**.
- **New Floor And Beams**: for a room that is there: a floor of the style and beams under the ceiling.
- **Walls And Floor**: three sets of blocks for every style, or by the seed.
- **Rug Made Of**: *Blocks In The Floor* lays a patterned rug of concrete, terracotta, stone, copper and wood into the floor, without wool, so no chair cuts a hole into it. Over another room a wooden panel hides it from below; where that room is too low there is no rug. *Carpet On The Floor* lays carpets, with wool under everything that stands on them. Most rugs are laid with glazed terracotta: four turns of one block make a medallion, half of them a row of bows, and a gradient goes from the border to the middle: beside every tile lies the plain block that has the colour of that edge of it, so one colour runs into the next. In broad rugs these gradients draw long lozenges with cut corners, nets of lozenges, stars, ovals, waves, hourglasses and panels, inside a border of bows. The hem is a stair let into the floor, with its low side towards the rug; under furniture it is a full block.
- **Wall Panels**: panels at the foot of the walls and a cornice under the ceiling.
- **Loft Floor**: a second floor over a part of the room, with stairs and a railing. **Upstairs** chooses what it is for. The room has to be 7 blocks high or more.

- Furniture goes along the walls and stays low under windows. Doors stay free, and every place can be walked to.
- Doors and openings one block wide count as the end of the room. A room of any size works, but it needs a ceiling.
- Nothing that is already in the room is replaced, only the floor under a rug or with New Floor And Beams.

### One piece of furniture

![All 44 pieces](images/features/furniture.png)

Set **Place** to a piece instead of Whole Room, and right-click the floor where it goes. This also works outside a closed room.

- **Back To**: the back goes to the nearest wall, or to the side you choose. The piece slides to a wall up to 3 blocks away.
- For a chandelier, click the floor under it. It needs a ceiling.
- Drag the arrows to move the piece before placing it.
- The Double Bed and Canopy Bed are made of blocks, so you can not sleep in them.

The last pieces of the list are from the styles: throne, scroll alcove, paper screens, gears, pipes, boiler, work bench, screens, neon sign, server rack, vending machine, armor, crates and more.

**Christmas Tree** adds a decorated tree with presents to a whole room, where there is space for it.

## Palette Changer

![One house in its own blocks and in three palettes](images/features/repaint.png)

Click two corners round a finished build to give it one of the 13 palettes. Wood, stone, concrete, terracotta and wool change. Shapes, glass, lights, metal and plants stay.

- **Change Single Blocks**: every material of the build with its icon. Click an icon to choose another block; its stairs, slabs, walls and logs change with it. The same list is there for villages, cities, harbors and streets, and in the building tool under **Palette & Ruins**, before you place anything.
- **Height Above** and **Depth Below**: how far the box reaches over and under the corners.
- **Keep Ground** and **Keep Trees**: natural ground and trees stay as they are. If a part of the build is taken for one of them, turn that option off.
