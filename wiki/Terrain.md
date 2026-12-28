# Terrain Presets

Whole landscapes in one click: mountains, canyons, islands, magic biomes. Pick a preset, set the Size, click the ground, press Enter. Colours: grass and other ground covers are one plain colour by default; tick **Noise** under a colour list to spread its colours with a pattern, or press **Block** to use a block of your choice.

Numbers are the ones you see in the preset menu (pick a **Type** first, then the preset). Pictures use one fixed seed; every click in game gives a slightly different result.

**Choosing blocks:** every list (Surface, Rock, Snow, Patches...) has **Paint With**. **Blocks** is Axiom's block list, already filled with the blocks of the colours: click an icon to change it, **+** to add, drag to reorder. **Colors** shows the colour pickers, with the icon of the block each colour becomes. Both edit the same list.

Options for any relief, in **Squares, Glitch & Walking** and **Decay**:

- **Squareness** (0 to 1) snaps land and rocks to boxes. **Square Size** is the biggest box. Rocks and trees have the same slider under Shape.
- **Glitch** (0 to 1) breaks patches into small tiles: wrong height, missing, floating, wrong colours. **Glitch Size** and the colours are yours.
- **Missing Chunks** (0 to 1) deletes square areas from top to bottom, like corrupted chunks. **Smallest Hole** and **Biggest Hole** set their size (6 to 16 at the start); **Hole Depth** 0 deletes everything, more makes a flat pit. Works with or without Glitch.
- **Walkable Steps** puts a slab on every step of one block (stairs where steps follow each other), so you can walk without jumping.
- **Decay Level** 1 to 5 sets every decay option at once.

![Squareness 0, 0.5 and 1](images/features/squareness.png)

![Missing Chunks alone and with Glitch](images/features/chunks.png)

![Glitch 0.3 and 0.8](images/features/glitch.png)

**Types:** [Mountains & Peaks](#mountains--peaks) · [Canyons, Mesas & Red Rock](#canyons-mesas--red-rock) · [Karst & Stone Pillars](#karst--stone-pillars) · [Deserts & Dry Lands](#deserts--dry-lands) · [Coasts & Islands](#coasts--islands) · [Rivers, Lakes & Waterfalls](#rivers-lakes--waterfalls) · [Snow & Ice](#snow--ice) · [Plains & Meadows](#plains--meadows) · [Farmland, Hills & Forests](#farmland-hills--forests) · [Land To Build On](#land-to-build-on) · [Fantasy Lands](#fantasy-lands) · [Nether & End Lands](#nether--end-lands) · [Sky Islands](#sky-islands) · [Glitch & Decay](#glitch--decay)


## Base Height

Under Placement: **Fixed Base Height** builds the terrain on the Y you set (**Fill Down To The Ground** makes it solid below), and **Stay Above The Void** lifts it when its lowest part would go under the bottom of the world.

## Directions

- **Runs To** (section Shape & Size): the compass direction of the canyon, valley, river or ridge. It is there for all Great Lands and for the reliefs Canyon, Mountains and Dunes. By Seed = another direction with every seed.
- **Stand In The** (section Landmarks): the side of the terrain where the landmarks stand.
- **Look To** (section Landmarks): where slabs rise to, horns lean to and arches open to.

North is the north of the world (towards smaller z). Rotation under Placement turns the finished piece, so leave it at 0 to keep the direction you chose.

## Great Lands

153 whole landscapes: 69 after real places, 37 that never were, 33 plains and 14 laid out to be built on. Drawn for Size 256 (96 to 2048 works). Lands by the sea stand so that the water is level with the ground you click; the sky lands have a **Float Height**.

- **Land** changes only the shape and keeps your blocks, trees and plants, so shapes and looks can be mixed. The preset menu changes everything.
- **Facets**, **Facet Size** and **Facet Height**: how the cliffs are hewn, from smooth to tall flutes. **Overhangs** and **Ledges** push rock out of the wall.
- **Rock Look**: colours by facet, in level layers, or dark at the foot and light on top.
- **Ground Cover**, **Hanging Greens**, **Grass On Rubble**, **Snow Line**: how far grass and snow climb.
- **Trees**: up to eight kinds, each from the tree tool's own list, with height and share.
- **Cut Edge** ends the land in a straight cut. Off, it falls to the ground in rubble.
- **Blocks**: every colour list is open, from the rock to the crystals.

## Mountains & Peaks

|  |  |  |
|:-:|:-:|:-:|
| ![Matterhorn](images/terrain/land15.png)<br>**1. Matterhorn**<br>Switzerland and Italy | ![Himalaya](images/terrain/land16.png)<br>**2. Himalaya**<br>Nepal | ![Mount Fuji](images/terrain/land17.png)<br>**3. Mount Fuji**<br>Japan |
| ![Torres del Paine](images/terrain/land18.png)<br>**4. Torres del Paine**<br>Patagonia, Chile | ![Tre Cime di Lavaredo](images/terrain/land19.png)<br>**5. Tre Cime di Lavaredo**<br>Dolomites, Italy | ![Rainbow Mountains](images/terrain/land13.png)<br>**6. Rainbow Mountains**<br>Zhangye Danxia, China |
| ![Old Man of Storr](images/terrain/land22.png)<br>**7. Old Man of Storr**<br>Isle of Skye, Scotland | ![Glencoe Highlands](images/terrain/land21.png)<br>**8. Glencoe Highlands**<br>Scotland | ![Yosemite Valley](images/terrain/land20.png)<br>**9. Yosemite Valley**<br>California, USA |
| ![Crater Lake](images/terrain/land23.png)<br>**10. Crater Lake**<br>Oregon, USA | ![Yellow Mountains](images/terrain/land108.png)<br>**11. Yellow Mountains**<br>Huangshan, China | ![Cloud Sea Peaks](images/terrain/land75.png)<br>**12. Cloud Sea Peaks**<br>Needles of rock above white cloud |

## Canyons, Mesas & Red Rock

|  |  |  |
|:-:|:-:|:-:|
| ![Grand Canyon](images/terrain/land1.png)<br>**1. Grand Canyon**<br>Arizona, USA | ![Zion Canyon](images/terrain/land5.png)<br>**2. Zion Canyon**<br>Utah, USA | ![Antelope Slot Canyon](images/terrain/land4.png)<br>**3. Antelope Slot Canyon**<br>Arizona, USA |
| ![Monument Valley](images/terrain/land2.png)<br>**4. Monument Valley**<br>Utah, USA | ![Bryce Hoodoos](images/terrain/land3.png)<br>**5. Bryce Hoodoos**<br>Utah, USA | ![Desert Arches](images/terrain/land6.png)<br>**6. Desert Arches**<br>Arches National Park, USA |
| ![The Wave](images/terrain/land7.png)<br>**7. The Wave**<br>Coyote Buttes, USA | ![Uluru](images/terrain/land8.png)<br>**8. Uluru**<br>Australia | ![Cappadocia](images/terrain/land12.png)<br>**9. Cappadocia**<br>Turkey |
| ![Wuyi Red Cliffs](images/terrain/land109.png)<br>**10. Wuyi Red Cliffs**<br>Nine Bend River, China | ![Red Pine Gorge](images/terrain/land113.png)<br>**11. Red Pine Gorge**<br>A deep river gorge under red pines | ![Petra Basin](images/terrain/land140.png)<br>**12. Petra Basin**<br>Jordan |

## Karst & Stone Pillars

|  |  |  |
|:-:|:-:|:-:|
| ![Zhangjiajie Pillars](images/terrain/land24.png)<br>**1. Zhangjiajie Pillars**<br>China | ![Guilin Karst Hills](images/terrain/land26.png)<br>**2. Guilin Karst Hills**<br>Li River, China | ![Ha Long Bay](images/terrain/land25.png)<br>**3. Ha Long Bay**<br>Vietnam |
| ![Tsingy Stone Forest](images/terrain/land27.png)<br>**4. Tsingy Stone Forest**<br>Madagascar | ![Mount Roraima](images/terrain/land28.png)<br>**5. Mount Roraima**<br>Venezuela, Brazil and Guyana | ![Chocolate Hills](images/terrain/land29.png)<br>**6. Chocolate Hills**<br>Bohol, Philippines |
| ![Rice Valley Between Giants](images/terrain/land110.png)<br>**7. Rice Valley Between Giants**<br>Terraced fields among huge mossy rocks | ![Golden Tree Peaks](images/terrain/land111.png)<br>**8. Golden Tree Peaks**<br>Grey rock walls, moss and yellow cloud trees | ![Overgrown Giants](images/terrain/land51.png)<br>**9. Overgrown Giants**<br>Colossal rock columns with bridges of grass |
| ![Meteora](images/terrain/land131.png)<br>**10. Meteora**<br>Thessaly, Greece |  |  |

## Deserts & Dry Lands

|  |  |  |
|:-:|:-:|:-:|
| ![Sahara Sand Sea](images/terrain/land9.png)<br>**1. Sahara Sand Sea**<br>Algeria | ![Sossusvlei](images/terrain/land10.png)<br>**2. Sossusvlei**<br>Namibia | ![Lencois Maranhenses](images/terrain/land11.png)<br>**3. Lencois Maranhenses**<br>Brazil |
| ![Huacachina Oasis](images/terrain/land136.png)<br>**4. Huacachina Oasis**<br>Peru | ![Nile Valley](images/terrain/land135.png)<br>**5. Nile Valley**<br>Upper Egypt | ![Salar de Uyuni](images/terrain/land14.png)<br>**6. Salar de Uyuni**<br>Bolivia |
| ![Cracked Playa](images/terrain/land96.png)<br>**7. Cracked Playa**<br>Mud that dried in plates | ![Salt Pans](images/terrain/land97.png)<br>**8. Salt Pans**<br>Basins of many colours side by side | ![Red Outback](images/terrain/land95.png)<br>**9. Red Outback**<br>Long red ridges, pale trees |
| ![Acacia Savanna](images/terrain/land79.png)<br>**10. Acacia Savanna**<br>Wide crowns and termite hills | ![Serengeti Kopjes](images/terrain/land49.png)<br>**11. Serengeti Kopjes**<br>Tanzania | ![Golden Steppe](images/terrain/land78.png)<br>**12. Golden Steppe**<br>Dry grass, low rock ribs |

## Coasts & Islands

|  |  |  |
|:-:|:-:|:-:|
| ![White Cliffs of Dover](images/terrain/land30.png)<br>**1. White Cliffs of Dover**<br>England | ![Cliffs of Moher](images/terrain/land31.png)<br>**2. Cliffs of Moher**<br>Ireland | ![Etretat Arches](images/terrain/land32.png)<br>**3. Etretat Arches**<br>Normandy, France |
| ![Giant's Causeway](images/terrain/land33.png)<br>**4. Giant's Causeway**<br>Northern Ireland | ![Black Sand Beach](images/terrain/land35.png)<br>**5. Black Sand Beach**<br>Reynisfjara, Iceland | ![Twelve Apostles](images/terrain/land36.png)<br>**6. Twelve Apostles**<br>Victoria, Australia |
| ![Norwegian Fjord](images/terrain/land34.png)<br>**7. Norwegian Fjord**<br>Geiranger, Norway | ![Lofoten Islands](images/terrain/land134.png)<br>**8. Lofoten Islands**<br>Norway | ![Bora Bora](images/terrain/land37.png)<br>**9. Bora Bora**<br>French Polynesia |
| ![Great Blue Hole](images/terrain/land38.png)<br>**10. Great Blue Hole**<br>Belize | ![Lagoon Shore](images/terrain/land94.png)<br>**11. Lagoon Shore**<br>Grass, dunes, a bar of sand and the sea | ![Mont Saint-Michel Bay](images/terrain/land132.png)<br>**12. Mont Saint-Michel Bay**<br>Normandy, France |
| ![Guanabara Bay](images/terrain/land133.png)<br>**13. Guanabara Bay**<br>Rio de Janeiro, Brazil | ![Cherry Island Lake](images/terrain/land112.png)<br>**14. Cherry Island Lake**<br>Steep islets with old cherries in still water | ![Golden Cove](images/terrain/land52.png)<br>**15. Golden Cove**<br>A leaning cliff over a bay, golden trees on top |
| ![Santorini](images/terrain/land129.png)<br>**16. Santorini**<br>Greece | ![Cinque Terre](images/terrain/land130.png)<br>**17. Cinque Terre**<br>Liguria, Italy |  |

## Rivers, Lakes & Waterfalls

|  |  |  |
|:-:|:-:|:-:|
| ![Iguazu Falls](images/terrain/land39.png)<br>**1. Iguazu Falls**<br>Argentina and Brazil | ![Victoria Falls](images/terrain/land40.png)<br>**2. Victoria Falls**<br>Zambia and Zimbabwe | ![Plitvice Lakes](images/terrain/land41.png)<br>**3. Plitvice Lakes**<br>Croatia |
| ![Fjadrargljufur](images/terrain/land42.png)<br>**4. Fjadrargljufur**<br>Iceland | ![Amazon Meanders](images/terrain/land43.png)<br>**5. Amazon Meanders**<br>Brazil | ![Pamukkale](images/terrain/land44.png)<br>**6. Pamukkale**<br>Turkey |
| ![Grand Prismatic Spring](images/terrain/land45.png)<br>**7. Grand Prismatic Spring**<br>Yellowstone, USA | ![Lake Bled](images/terrain/land138.png)<br>**8. Lake Bled**<br>Slovenia | ![Loch and Castle Point](images/terrain/land137.png)<br>**9. Loch and Castle Point**<br>Scottish Highlands |
| ![Finnish Lakeland](images/terrain/land144.png)<br>**10. Finnish Lakeland**<br>Finland | ![Sundarbans Mangroves](images/terrain/land145.png)<br>**11. Sundarbans Mangroves**<br>Bangladesh and India | ![River Meadows](images/terrain/land85.png)<br>**12. River Meadows**<br>A slow river, the lakes it left, trees along it |
| ![Braided River Flats](images/terrain/land86.png)<br>**13. Braided River Flats**<br>Grey gravel, blue threads of water | ![Reed Marsh](images/terrain/land87.png)<br>**14. Reed Marsh**<br>More water than land | ![Kettle Lakes](images/terrain/land88.png)<br>**15. Kettle Lakes**<br>Round pools in green ground |

## Snow & Ice

|  |  |  |
|:-:|:-:|:-:|
| ![Perito Moreno Glacier](images/terrain/land46.png)<br>**1. Perito Moreno Glacier**<br>Argentina | ![Antarctic Icebergs](images/terrain/land47.png)<br>**2. Antarctic Icebergs**<br>Weddell Sea | ![Snow Fields](images/terrain/land84.png)<br>**3. Snow Fields**<br>Drifts laid by the wind |
| ![Tundra](images/terrain/land83.png)<br>**4. Tundra**<br>Frost polygons, thin snow, small pools | ![Frozen Mesas](images/terrain/land56.png)<br>**5. Frozen Mesas**<br>Top-heavy towers in a half-thawed desert | ![Ice Thorns](images/terrain/land72.png)<br>**6. Ice Thorns**<br>Blue spears through the snow |

## Plains & Meadows

|  |  |  |
|:-:|:-:|:-:|
| ![Open Prairie](images/terrain/land76.png)<br>**1. Open Prairie**<br>Long soft swells, a lone oak here and there | ![Flower Meadows](images/terrain/land77.png)<br>**2. Flower Meadows**<br>Every colour in drifts | ![Alpine Meadow](images/terrain/land93.png)<br>**3. Alpine Meadow**<br>Humps of grass, rock ribs and a brook |
| ![Chalk Downs](images/terrain/land89.png)<br>**4. Chalk Downs**<br>Round green hills with white scars | ![Heather Moor](images/terrain/land82.png)<br>**5. Heather Moor**<br>Peat pools and purple heath | ![Drumlin Field](images/terrain/land90.png)<br>**6. Drumlin Field**<br>Hills like a shoal of fish, all one way |
| ![Boulder Plain](images/terrain/land91.png)<br>**7. Boulder Plain**<br>Rocks the ice left behind | ![Sinkhole Plain](images/terrain/land92.png)<br>**8. Sinkhole Plain**<br>Green ground with sudden round holes | ![Step Lowlands](images/terrain/land100.png)<br>**9. Step Lowlands**<br>Broad low steps of turf |
| ![Table Prairie](images/terrain/land101.png)<br>**10. Table Prairie**<br>Small flat hills over an open plain | ![Autumn Plain](images/terrain/land102.png)<br>**11. Autumn Plain**<br>Birch and maple in red and gold | ![Blossom Plain](images/terrain/land103.png)<br>**12. Blossom Plain**<br>Cherry trees over petals and a still pool |
| ![Cloud Pine Plain](images/terrain/land114.png)<br>**13. Cloud Pine Plain**<br>Moss, low pines and round pools |  |  |

## Farmland, Hills & Forests

|  |  |  |
|:-:|:-:|:-:|
| ![Yuanyang Rice Terraces](images/terrain/land50.png)<br>**1. Yuanyang Rice Terraces**<br>Yunnan, China | ![Tuscan Hills](images/terrain/land48.png)<br>**2. Tuscan Hills**<br>Val d'Orcia, Italy | ![Patchwork Fields](images/terrain/land80.png)<br>**3. Patchwork Fields**<br>Farm land between hedges |
| ![Lavender Rows](images/terrain/land81.png)<br>**4. Lavender Rows**<br>Purple lines over soft hills | ![Douro Vineyards](images/terrain/land141.png)<br>**5. Douro Vineyards**<br>Portugal | ![Machu Picchu Ridge](images/terrain/land139.png)<br>**6. Machu Picchu Ridge**<br>Andes, Peru |
| ![Redwood Forest](images/terrain/land142.png)<br>**7. Redwood Forest**<br>California, USA | ![Black Forest Hills](images/terrain/land143.png)<br>**8. Black Forest Hills**<br>Germany |  |

## Land To Build On

|  |  |  |
|:-:|:-:|:-:|
| ![Castle Hill](images/terrain/land115.png)<br>**1. Castle Hill**<br>A level top in the bend of a river, one road winding up | ![Stepped City Hill](images/terrain/land123.png)<br>**2. Stepped City Hill**<br>Five wide levels one above the other, joined by ramps | ![Plateau Plots](images/terrain/land127.png)<br>**3. Plateau Plots**<br>Level pieces of land at many heights with green clefts between |
| ![Cliff Shelf City](images/terrain/land120.png)<br>**4. Cliff Shelf City**<br>A broad ledge half way up a great wall, a river far below | ![Crater City](images/terrain/land125.png)<br>**5. Crater City**<br>A ring of mountains round flat ground, one gate through the wall | ![Waterfall Hollow](images/terrain/land126.png)<br>**6. Waterfall Hollow**<br>Level ground under a half ring of cliffs with five falls |
| ![Battle Valley](images/terrain/land124.png)<br>**7. Battle Valley**<br>Two equal bases, a river between them, three ways across | ![Mountain Pass](images/terrain/land121.png)<br>**8. Mountain Pass**<br>A road over the saddle between two peaks, narrow enough for a gate | ![River Loop Town](images/terrain/land116.png)<br>**9. River Loop Town**<br>Flat ground inside a loop of the river, hills across the water |
| ![River Island](images/terrain/land117.png)<br>**10. River Island**<br>One river parts round a long level island | ![Lake Shore Town](images/terrain/land119.png)<br>**11. Lake Shore Town**<br>A level meadow between a lake and high mountains | ![Sheltered Harbour](images/terrain/land118.png)<br>**12. Sheltered Harbour**<br>A round bay between two headlands, a level quay all along it |
| ![Twin Headlands](images/terrain/land122.png)<br>**13. Twin Headlands**<br>Two level heights with the sea between them, made for a bridge | ![Old Quarry](images/terrain/land128.png)<br>**14. Old Quarry**<br>Benches cut down into pale stone, a haul road and a green pool |  |

## Fantasy Lands

|  |  |  |
|:-:|:-:|:-:|
| ![Prism Pillars](images/terrain/land53.png)<br>**1. Prism Pillars**<br>Striped stone prisms on a teal plain | ![Horn Meadow](images/terrain/land54.png)<br>**2. Horn Meadow**<br>Hollow horns of grown-over rock | ![Great Arch Valley](images/terrain/land55.png)<br>**3. Great Arch Valley**<br>A gate of rock over a blue bay, falls beside it |
| ![Geode Canyon](images/terrain/land57.png)<br>**4. Geode Canyon**<br>Broken geodes along a dry gorge | ![Celestial Peaks](images/terrain/land60.png)<br>**5. Celestial Peaks**<br>Night-blue mountains strewn with light | ![Toadstool Valley](images/terrain/land63.png)<br>**6. Toadstool Valley**<br>A stream under giant mushrooms |
| ![Toadstool Plain](images/terrain/land105.png)<br>**7. Toadstool Plain**<br>Mycelium and mushrooms of all sizes | ![Glow Plain](images/terrain/land104.png)<br>**8. Glow Plain**<br>Blue ground, violet grass, crystals | ![Spiral Mountain](images/terrain/land68.png)<br>**9. Spiral Mountain**<br>One path of grass winds to the top |
| ![Stone Waves](images/terrain/land69.png)<br>**10. Stone Waves**<br>A sea that turned to rock while it broke | ![Dragon Spine](images/terrain/land64.png)<br>**11. Dragon Spine**<br>A ridge of plates across the land | ![Titan Bones](images/terrain/land65.png)<br>**12. Titan Bones**<br>Ribs and a spine half sunk in the sand |
| ![Upturned Mountain](images/terrain/land74.png)<br>**13. Upturned Mountain**<br>A peak hanging point-down over its own crater | ![The Great Sinkhole](images/terrain/land71.png)<br>**14. The Great Sinkhole**<br>A green shaft with falls on every side | ![Land Of Great Roots](images/terrain/land148.png)<br>**15. Land Of Great Roots**<br>Roots as thick as houses arch over a green floor |
| ![Fallen Star Crater](images/terrain/land149.png)<br>**16. Fallen Star Crater**<br>A burnt bowl with a shard of light in the middle | ![Haunted Marsh](images/terrain/land147.png)<br>**17. Haunted Marsh**<br>Black water, dead trees and roots that lean over it | ![Broken Plate](images/terrain/land151.png)<br>**18. Broken Plate**<br>Flat land cracked into pieces that sank to different depths |
| ![Alien Pools](images/terrain/land70.png)<br>**19. Alien Pools**<br>Stacked basins of blue water in purple rock | ![Moon Craters](images/terrain/land73.png)<br>**20. Moon Craters**<br>Dust, rims and long walls | ![Drained Sea Floor](images/terrain/land153.png)<br>**21. Drained Sea Floor**<br>Sand ripples, coral heads and stone tables where the sea was |

![Spider Web Forest](images/features/spider-forest.png)

**Spider Web Forest**: bare dead trees tied together with great webs, cocoons under the branches and sheets of web on the ground. **Cobwebs**, by the tree options, sets how many, and works on every land with trees.

## Nether & End Lands

|  |  |  |
|:-:|:-:|:-:|
| ![Crimson Waste](images/terrain/land61.png)<br>**1. Crimson Waste**<br>A red land of thorns and boils | ![Warped Reach](images/terrain/land62.png)<br>**2. Warped Reach**<br>Teal shelves over a lava sea | ![Soul Sand Valley](images/terrain/land152.png)<br>**3. Soul Sand Valley**<br>Blue dusk, long dunes and bare ribs of rock |
| ![Rivers of Fire](images/terrain/land67.png)<br>**4. Rivers of Fire**<br>A cracked volcano with lava on its flanks | ![Obsidian Thorns](images/terrain/land66.png)<br>**5. Obsidian Thorns**<br>Glass spikes round a burning rift | ![Ember Flats](images/terrain/land99.png)<br>**6. Ember Flats**<br>Ash with glowing cracks |
| ![Black Moss Plain](images/terrain/land98.png)<br>**7. Black Moss Plain**<br>Old lava under thick moss | ![Crimson Plain](images/terrain/land106.png)<br>**8. Crimson Plain**<br>Red fungus fields | ![Warped Plain](images/terrain/land107.png)<br>**9. Warped Plain**<br>Teal fungus fields |
| ![End Isles](images/terrain/land146.png)<br>**10. End Isles**<br>Pale islands over nothing, purple stalks on them |  |  |

## Sky Islands

|  |  |  |
|:-:|:-:|:-:|
| ![Sky Waterfall Island](images/terrain/land59.png)<br>**1. Sky Waterfall Island**<br>One great island pouring into the void | ![Shattered Sky Isles](images/terrain/land58.png)<br>**2. Shattered Sky Isles**<br>Islands of hanging rock at many heights | ![Cloud Ground](images/terrain/land150.png)<br>**3. Cloud Ground**<br>Heaps of cloud with level tops, ready for a city in the sky |

## Glitch & Decay

|  |  |  |
|:-:|:-:|:-:|
| ![Magic Blue Biome](images/terrain/8.png)<br>**1. Magic Blue Biome** | ![Magic Red Biome](images/terrain/9.png)<br>**2. Magic Red Biome** | ![Magic Purple Biome](images/terrain/10.png)<br>**3. Magic Purple Biome** |
| ![Vivid Plaza (Decay 1)](images/terrain/11.png)<br>**4. Vivid Plaza (Decay 1)** | ![Blue Biome (Decay 3)](images/terrain/12.png)<br>**5. Blue Biome (Decay 3)** | ![Red Biome (Decay 4)](images/terrain/13.png)<br>**6. Red Biome (Decay 4)** |
| ![Purple Biome (Decay 5)](images/terrain/14.png)<br>**7. Purple Biome (Decay 5)** | ![Square Hills](images/terrain/18.png)<br>**8. Square Hills** | ![Square Canyon](images/terrain/19.png)<br>**9. Square Canyon** |
| ![Corrupted Plains](images/terrain/20.png)<br>**10. Corrupted Plains** | ![Corrupted Chunks](images/terrain/21.png)<br>**11. Corrupted Chunks** | ![Corrupted Chunks: Heavy](images/terrain/22.png)<br>**12. Corrupted Chunks: Heavy** |
| ![Blocky Arena](images/terrain/15.png)<br>**13. Blocky Arena** | ![Blocky Arena: Glitched](images/terrain/16.png)<br>**14. Blocky Arena: Glitched** | ![Blocky Arena: Sandstone](images/terrain/17.png)<br>**15. Blocky Arena: Sandstone** |

