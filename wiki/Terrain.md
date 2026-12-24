# Terrain Presets

Whole landscapes in one click: mountains, canyons, islands, magic biomes. Pick a preset, set the Size, click the ground, press Enter. Colours: grass and other ground covers are one plain colour by default; tick **Noise** under a colour list to spread its colours with a pattern, or press **Block** to use a block of your choice.

Numbers are the ones you see in the preset menu (presets are listed by topic). Pictures use one fixed seed; every click in game gives a slightly different result.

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

**Topics:** [Great Lands](#great-lands) · [Canyons & Mesas](#canyons--mesas) · [Fantasy Lands](#fantasy-lands) · [Hills & Plains](#hills--plains) · [Mountains](#mountains) · [Caves & Layers](#caves--layers)


## Base Height

Under Placement: **Fixed Base Height** builds the terrain on the Y you set (**Fill Down To The Ground** makes it solid below), and **Stay Above The Void** lifts it when its lowest part would go under the bottom of the world.

## Directions

- **Runs To** (section Shape): the compass direction of the canyon, valley, river or ridge. It is there for all Great Lands and for the reliefs Canyon, Mountains and Dunes. By Seed = another direction with every seed.
- **Stand In The** (section Landmarks): the side of the terrain where the landmarks stand.
- **Look To** (section Landmarks): where slabs rise to, horns lean to and arches open to.

North is the north of the world (towards smaller z). Rotation under Placement turns the finished piece, so leave it at 0 to keep the direction you chose.

## Great Lands

153 whole landscapes: 69 after real places, 37 that never were, 33 plains and 14 laid out to be built on. They are the first in the preset menu. Drawn for Size 256 (96 to 512 works). Lands by the sea stand so that the water is level with the ground you click; the sky lands have a **Float Height**.

- **Land** changes only the shape and keeps your blocks, trees and plants, so shapes and looks can be mixed. The preset menu changes everything.
- **Facets**, **Facet Size** and **Facet Height**: how the cliffs are hewn, from smooth to tall flutes. **Overhangs** and **Ledges** push rock out of the wall.
- **Rock Look**: colours by facet, in level layers, or dark at the foot and light on top.
- **Ground Cover**, **Hanging Greens**, **Grass On Rubble**, **Snow Line**: how far grass and snow climb.
- **Trees**: up to eight kinds, each from the tree tool's own list, with height and share.
- **Cut Edge** ends the land in a straight cut. Off, it falls to the ground in rubble.
- **Blocks**: every colour list is open, from the rock to the crystals.

### Real places

|  |  |  |
|:-:|:-:|:-:|
| ![Grand Canyon](images/terrain/land1.png)<br>**1. Grand Canyon**<br>Arizona, USA | ![Monument Valley](images/terrain/land2.png)<br>**2. Monument Valley**<br>Utah, USA | ![Bryce Hoodoos](images/terrain/land3.png)<br>**3. Bryce Hoodoos**<br>Utah, USA |
| ![Antelope Slot Canyon](images/terrain/land4.png)<br>**4. Antelope Slot Canyon**<br>Arizona, USA | ![Zion Canyon](images/terrain/land5.png)<br>**5. Zion Canyon**<br>Utah, USA | ![Desert Arches](images/terrain/land6.png)<br>**6. Desert Arches**<br>Arches National Park, USA |
| ![The Wave](images/terrain/land7.png)<br>**7. The Wave**<br>Coyote Buttes, USA | ![Uluru](images/terrain/land8.png)<br>**8. Uluru**<br>Australia | ![Sahara Sand Sea](images/terrain/land9.png)<br>**9. Sahara Sand Sea**<br>Algeria |
| ![Sossusvlei](images/terrain/land10.png)<br>**10. Sossusvlei**<br>Namibia | ![Lencois Maranhenses](images/terrain/land11.png)<br>**11. Lencois Maranhenses**<br>Brazil | ![Cappadocia](images/terrain/land12.png)<br>**12. Cappadocia**<br>Turkey |
| ![Rainbow Mountains](images/terrain/land13.png)<br>**13. Rainbow Mountains**<br>Zhangye Danxia, China | ![Salar de Uyuni](images/terrain/land14.png)<br>**14. Salar de Uyuni**<br>Bolivia | ![Matterhorn](images/terrain/land15.png)<br>**15. Matterhorn**<br>Switzerland and Italy |
| ![Himalaya](images/terrain/land16.png)<br>**16. Himalaya**<br>Nepal | ![Mount Fuji](images/terrain/land17.png)<br>**17. Mount Fuji**<br>Japan | ![Torres del Paine](images/terrain/land18.png)<br>**18. Torres del Paine**<br>Patagonia, Chile |
| ![Tre Cime di Lavaredo](images/terrain/land19.png)<br>**19. Tre Cime di Lavaredo**<br>Dolomites, Italy | ![Yosemite Valley](images/terrain/land20.png)<br>**20. Yosemite Valley**<br>California, USA | ![Glencoe Highlands](images/terrain/land21.png)<br>**21. Glencoe Highlands**<br>Scotland |
| ![Old Man of Storr](images/terrain/land22.png)<br>**22. Old Man of Storr**<br>Isle of Skye, Scotland | ![Crater Lake](images/terrain/land23.png)<br>**23. Crater Lake**<br>Oregon, USA | ![Zhangjiajie Pillars](images/terrain/land24.png)<br>**24. Zhangjiajie Pillars**<br>China |
| ![Ha Long Bay](images/terrain/land25.png)<br>**25. Ha Long Bay**<br>Vietnam | ![Guilin Karst Hills](images/terrain/land26.png)<br>**26. Guilin Karst Hills**<br>Li River, China | ![Tsingy Stone Forest](images/terrain/land27.png)<br>**27. Tsingy Stone Forest**<br>Madagascar |
| ![Mount Roraima](images/terrain/land28.png)<br>**28. Mount Roraima**<br>Venezuela, Brazil and Guyana | ![Chocolate Hills](images/terrain/land29.png)<br>**29. Chocolate Hills**<br>Bohol, Philippines | ![White Cliffs of Dover](images/terrain/land30.png)<br>**30. White Cliffs of Dover**<br>England |
| ![Cliffs of Moher](images/terrain/land31.png)<br>**31. Cliffs of Moher**<br>Ireland | ![Etretat Arches](images/terrain/land32.png)<br>**32. Etretat Arches**<br>Normandy, France | ![Giant's Causeway](images/terrain/land33.png)<br>**33. Giant's Causeway**<br>Northern Ireland |
| ![Norwegian Fjord](images/terrain/land34.png)<br>**34. Norwegian Fjord**<br>Geiranger, Norway | ![Black Sand Beach](images/terrain/land35.png)<br>**35. Black Sand Beach**<br>Reynisfjara, Iceland | ![Twelve Apostles](images/terrain/land36.png)<br>**36. Twelve Apostles**<br>Victoria, Australia |
| ![Bora Bora](images/terrain/land37.png)<br>**37. Bora Bora**<br>French Polynesia | ![Great Blue Hole](images/terrain/land38.png)<br>**38. Great Blue Hole**<br>Belize | ![Iguazu Falls](images/terrain/land39.png)<br>**39. Iguazu Falls**<br>Argentina and Brazil |
| ![Victoria Falls](images/terrain/land40.png)<br>**40. Victoria Falls**<br>Zambia and Zimbabwe | ![Plitvice Lakes](images/terrain/land41.png)<br>**41. Plitvice Lakes**<br>Croatia | ![Fjadrargljufur](images/terrain/land42.png)<br>**42. Fjadrargljufur**<br>Iceland |
| ![Amazon Meanders](images/terrain/land43.png)<br>**43. Amazon Meanders**<br>Brazil | ![Pamukkale](images/terrain/land44.png)<br>**44. Pamukkale**<br>Turkey | ![Grand Prismatic Spring](images/terrain/land45.png)<br>**45. Grand Prismatic Spring**<br>Yellowstone, USA |
| ![Perito Moreno Glacier](images/terrain/land46.png)<br>**46. Perito Moreno Glacier**<br>Argentina | ![Antarctic Icebergs](images/terrain/land47.png)<br>**47. Antarctic Icebergs**<br>Weddell Sea | ![Tuscan Hills](images/terrain/land48.png)<br>**48. Tuscan Hills**<br>Val d'Orcia, Italy |
| ![Serengeti Kopjes](images/terrain/land49.png)<br>**49. Serengeti Kopjes**<br>Tanzania | ![Yuanyang Rice Terraces](images/terrain/land50.png)<br>**50. Yuanyang Rice Terraces**<br>Yunnan, China |  |

### Fantasy

|  |  |  |
|:-:|:-:|:-:|
| ![Overgrown Giants](images/terrain/land51.png)<br>**51. Overgrown Giants**<br>Colossal rock columns with bridges of grass | ![Golden Cove](images/terrain/land52.png)<br>**52. Golden Cove**<br>A leaning cliff over a bay, golden trees on top | ![Prism Pillars](images/terrain/land53.png)<br>**53. Prism Pillars**<br>Striped stone prisms on a teal plain |
| ![Horn Meadow](images/terrain/land54.png)<br>**54. Horn Meadow**<br>Hollow horns of grown-over rock | ![Great Arch Valley](images/terrain/land55.png)<br>**55. Great Arch Valley**<br>A gate of rock over a blue bay, falls beside it | ![Frozen Mesas](images/terrain/land56.png)<br>**56. Frozen Mesas**<br>Top-heavy towers in a half-thawed desert |
| ![Geode Canyon](images/terrain/land57.png)<br>**57. Geode Canyon**<br>Broken geodes along a dry gorge | ![Shattered Sky Isles](images/terrain/land58.png)<br>**58. Shattered Sky Isles**<br>Islands of hanging rock at many heights | ![Sky Waterfall Island](images/terrain/land59.png)<br>**59. Sky Waterfall Island**<br>One great island pouring into the void |
| ![Celestial Peaks](images/terrain/land60.png)<br>**60. Celestial Peaks**<br>Night-blue mountains strewn with light | ![Crimson Waste](images/terrain/land61.png)<br>**61. Crimson Waste**<br>A red land of thorns and boils | ![Warped Reach](images/terrain/land62.png)<br>**62. Warped Reach**<br>Teal shelves over a lava sea |
| ![Toadstool Valley](images/terrain/land63.png)<br>**63. Toadstool Valley**<br>A stream under giant mushrooms | ![Dragon Spine](images/terrain/land64.png)<br>**64. Dragon Spine**<br>A ridge of plates across the land | ![Titan Bones](images/terrain/land65.png)<br>**65. Titan Bones**<br>Ribs and a spine half sunk in the sand |
| ![Obsidian Thorns](images/terrain/land66.png)<br>**66. Obsidian Thorns**<br>Glass spikes round a burning rift | ![Rivers of Fire](images/terrain/land67.png)<br>**67. Rivers of Fire**<br>A cracked volcano with lava on its flanks | ![Spiral Mountain](images/terrain/land68.png)<br>**68. Spiral Mountain**<br>One path of grass winds to the top |
| ![Stone Waves](images/terrain/land69.png)<br>**69. Stone Waves**<br>A sea that turned to rock while it broke | ![Alien Pools](images/terrain/land70.png)<br>**70. Alien Pools**<br>Stacked basins of blue water in purple rock | ![The Great Sinkhole](images/terrain/land71.png)<br>**71. The Great Sinkhole**<br>A green shaft with falls on every side |
| ![Ice Thorns](images/terrain/land72.png)<br>**72. Ice Thorns**<br>Blue spears through the snow | ![Moon Craters](images/terrain/land73.png)<br>**73. Moon Craters**<br>Dust, rims and long walls | ![Upturned Mountain](images/terrain/land74.png)<br>**74. Upturned Mountain**<br>A peak hanging point-down over its own crater |
| ![Cloud Sea Peaks](images/terrain/land75.png)<br>**75. Cloud Sea Peaks**<br>Needles of rock above white cloud |  |  |

### Plains

32 flat and rolling lands to build on. Hills stay low and there is always level ground.

|  |  |  |
|:-:|:-:|:-:|
| ![Open Prairie](images/terrain/land76.png)<br>**76. Open Prairie**<br>Long soft swells, a lone oak here and there | ![Flower Meadows](images/terrain/land77.png)<br>**77. Flower Meadows**<br>Every colour in drifts | ![Golden Steppe](images/terrain/land78.png)<br>**78. Golden Steppe**<br>Dry grass, low rock ribs |
| ![Acacia Savanna](images/terrain/land79.png)<br>**79. Acacia Savanna**<br>Wide crowns and termite hills | ![Patchwork Fields](images/terrain/land80.png)<br>**80. Patchwork Fields**<br>Farm land between hedges | ![Lavender Rows](images/terrain/land81.png)<br>**81. Lavender Rows**<br>Purple lines over soft hills |
| ![Heather Moor](images/terrain/land82.png)<br>**82. Heather Moor**<br>Peat pools and purple heath | ![Tundra](images/terrain/land83.png)<br>**83. Tundra**<br>Frost polygons, thin snow, small pools | ![Snow Fields](images/terrain/land84.png)<br>**84. Snow Fields**<br>Drifts laid by the wind |
| ![River Meadows](images/terrain/land85.png)<br>**85. River Meadows**<br>A slow river, the lakes it left, trees along it | ![Braided River Flats](images/terrain/land86.png)<br>**86. Braided River Flats**<br>Grey gravel, blue threads of water | ![Reed Marsh](images/terrain/land87.png)<br>**87. Reed Marsh**<br>More water than land |
| ![Kettle Lakes](images/terrain/land88.png)<br>**88. Kettle Lakes**<br>Round pools in green ground | ![Chalk Downs](images/terrain/land89.png)<br>**89. Chalk Downs**<br>Round green hills with white scars | ![Drumlin Field](images/terrain/land90.png)<br>**90. Drumlin Field**<br>Hills like a shoal of fish, all one way |
| ![Boulder Plain](images/terrain/land91.png)<br>**91. Boulder Plain**<br>Rocks the ice left behind | ![Sinkhole Plain](images/terrain/land92.png)<br>**92. Sinkhole Plain**<br>Green ground with sudden round holes | ![Alpine Meadow](images/terrain/land93.png)<br>**93. Alpine Meadow**<br>Humps of grass, rock ribs and a brook |
| ![Lagoon Shore](images/terrain/land94.png)<br>**94. Lagoon Shore**<br>Grass, dunes, a bar of sand and the sea | ![Red Outback](images/terrain/land95.png)<br>**95. Red Outback**<br>Long red ridges, pale trees | ![Cracked Playa](images/terrain/land96.png)<br>**96. Cracked Playa**<br>Mud that dried in plates |
| ![Salt Pans](images/terrain/land97.png)<br>**97. Salt Pans**<br>Basins of many colours side by side | ![Black Moss Plain](images/terrain/land98.png)<br>**98. Black Moss Plain**<br>Old lava under thick moss | ![Ember Flats](images/terrain/land99.png)<br>**99. Ember Flats**<br>Ash with glowing cracks |
| ![Step Lowlands](images/terrain/land100.png)<br>**100. Step Lowlands**<br>Broad low steps of turf | ![Table Prairie](images/terrain/land101.png)<br>**101. Table Prairie**<br>Small flat hills over an open plain | ![Autumn Plain](images/terrain/land102.png)<br>**102. Autumn Plain**<br>Birch and maple in red and gold |
| ![Blossom Plain](images/terrain/land103.png)<br>**103. Blossom Plain**<br>Cherry trees over petals and a still pool | ![Glow Plain](images/terrain/land104.png)<br>**104. Glow Plain**<br>Blue ground, violet grass, crystals | ![Toadstool Plain](images/terrain/land105.png)<br>**105. Toadstool Plain**<br>Mycelium and mushrooms of all sizes |
| ![Crimson Plain](images/terrain/land106.png)<br>**106. Crimson Plain**<br>Red fungus fields | ![Warped Plain](images/terrain/land107.png)<br>**107. Warped Plain**<br>Teal fungus fields |  |

### Far East

Lands of the far east; they also stand in their own groups of the menu.

|  |  |  |
|:-:|:-:|:-:|
| ![Yellow Mountains](images/terrain/land108.png)<br>**108. Yellow Mountains**<br>Huangshan, China | ![Wuyi Red Cliffs](images/terrain/land109.png)<br>**109. Wuyi Red Cliffs**<br>Nine Bend River, China | ![Rice Valley Between Giants](images/terrain/land110.png)<br>**110. Rice Valley Between Giants**<br>Terraced fields among huge mossy rocks |
| ![Golden Tree Peaks](images/terrain/land111.png)<br>**111. Golden Tree Peaks**<br>Grey rock walls, moss and yellow cloud trees | ![Cherry Island Lake](images/terrain/land112.png)<br>**112. Cherry Island Lake**<br>Steep islets with old cherries in still water | ![Red Pine Gorge](images/terrain/land113.png)<br>**113. Red Pine Gorge**<br>A deep river gorge under red pines |
| ![Cloud Pine Plain](images/terrain/land114.png)<br>**114. Cloud Pine Plain**<br>Moss, low pines and round pools |  |  |


### Ready to build

14 lands laid out so that something can stand on them: level ground where the town, the castle or the harbor goes, without trees, and the scenery round it. The gate, the ford, the road and the ramps are already there.

|  |  |  |
|:-:|:-:|:-:|
| ![Castle Hill](images/terrain/land115.png)<br>**115. Castle Hill**<br>A level top in the bend of a river, one road winding up | ![River Loop Town](images/terrain/land116.png)<br>**116. River Loop Town**<br>Flat ground inside a loop of the river, hills across the water | ![River Island](images/terrain/land117.png)<br>**117. River Island**<br>One river parts round a long level island |
| ![Sheltered Harbour](images/terrain/land118.png)<br>**118. Sheltered Harbour**<br>A round bay between two headlands, a level quay all along it | ![Lake Shore Town](images/terrain/land119.png)<br>**119. Lake Shore Town**<br>A level meadow between a lake and high mountains | ![Cliff Shelf City](images/terrain/land120.png)<br>**120. Cliff Shelf City**<br>A broad ledge half way up a great wall, a river far below |
| ![Mountain Pass](images/terrain/land121.png)<br>**121. Mountain Pass**<br>A road over the saddle between two peaks, narrow enough for a gate | ![Twin Headlands](images/terrain/land122.png)<br>**122. Twin Headlands**<br>Two level heights with the sea between them, made for a bridge | ![Stepped City Hill](images/terrain/land123.png)<br>**123. Stepped City Hill**<br>Five wide levels one above the other, joined by ramps |
| ![Battle Valley](images/terrain/land124.png)<br>**124. Battle Valley**<br>Two equal bases, a river between them, three ways across | ![Crater City](images/terrain/land125.png)<br>**125. Crater City**<br>A ring of mountains round flat ground, one gate through the wall | ![Waterfall Hollow](images/terrain/land126.png)<br>**126. Waterfall Hollow**<br>Level ground under a half ring of cliffs with five falls |
| ![Plateau Plots](images/terrain/land127.png)<br>**127. Plateau Plots**<br>Level pieces of land at many heights with green clefts between | ![Old Quarry](images/terrain/land128.png)<br>**128. Old Quarry**<br>Benches cut down into pale stone, a haul road and a green pool |   |

### More real places

|  |  |  |
|:-:|:-:|:-:|
| ![Santorini](images/terrain/land129.png)<br>**129. Santorini**<br>Greece | ![Cinque Terre](images/terrain/land130.png)<br>**130. Cinque Terre**<br>Liguria, Italy | ![Meteora](images/terrain/land131.png)<br>**131. Meteora**<br>Thessaly, Greece |
| ![Mont Saint-Michel Bay](images/terrain/land132.png)<br>**132. Mont Saint-Michel Bay**<br>Normandy, France | ![Guanabara Bay](images/terrain/land133.png)<br>**133. Guanabara Bay**<br>Rio de Janeiro, Brazil | ![Lofoten Islands](images/terrain/land134.png)<br>**134. Lofoten Islands**<br>Norway |
| ![Nile Valley](images/terrain/land135.png)<br>**135. Nile Valley**<br>Upper Egypt | ![Huacachina Oasis](images/terrain/land136.png)<br>**136. Huacachina Oasis**<br>Peru | ![Loch and Castle Point](images/terrain/land137.png)<br>**137. Loch and Castle Point**<br>Scottish Highlands |
| ![Lake Bled](images/terrain/land138.png)<br>**138. Lake Bled**<br>Slovenia | ![Machu Picchu Ridge](images/terrain/land139.png)<br>**139. Machu Picchu Ridge**<br>Andes, Peru | ![Petra Basin](images/terrain/land140.png)<br>**140. Petra Basin**<br>Jordan |
| ![Douro Vineyards](images/terrain/land141.png)<br>**141. Douro Vineyards**<br>Portugal | ![Redwood Forest](images/terrain/land142.png)<br>**142. Redwood Forest**<br>California, USA | ![Black Forest Hills](images/terrain/land143.png)<br>**143. Black Forest Hills**<br>Germany |
| ![Finnish Lakeland](images/terrain/land144.png)<br>**144. Finnish Lakeland**<br>Finland | ![Sundarbans Mangroves](images/terrain/land145.png)<br>**145. Sundarbans Mangroves**<br>Bangladesh and India |   |

### More fantasy

**Cloud Ground** has level tops for a city in the sky. **Drained Sea Floor** has no water, so you can fill it yourself.

|  |  |  |
|:-:|:-:|:-:|
| ![End Isles](images/terrain/land146.png)<br>**146. End Isles**<br>Pale islands over nothing, purple stalks on them | ![Haunted Marsh](images/terrain/land147.png)<br>**147. Haunted Marsh**<br>Black water, dead trees and roots that lean over it | ![Land Of Great Roots](images/terrain/land148.png)<br>**148. Land Of Great Roots**<br>Roots as thick as houses arch over a green floor |
| ![Fallen Star Crater](images/terrain/land149.png)<br>**149. Fallen Star Crater**<br>A burnt bowl with a shard of light in the middle | ![Cloud Ground](images/terrain/land150.png)<br>**150. Cloud Ground**<br>Heaps of cloud with level tops, ready for a city in the sky | ![Broken Plate](images/terrain/land151.png)<br>**151. Broken Plate**<br>Flat land cracked into pieces that sank to different depths |
| ![Soul Sand Valley](images/terrain/land152.png)<br>**152. Soul Sand Valley**<br>Blue dusk, long dunes and bare ribs of rock | ![Drained Sea Floor](images/terrain/land153.png)<br>**153. Drained Sea Floor**<br>Sand ripples, coral heads and stone tables where the sea was |   |


## Canyons & Mesas

|  |  |  |  |
|:-:|:-:|:-:|:-:|
| ![Rust Mesa](images/terrain/1.png)<br>**108. Rust Mesa** | ![Stepped Plateaus](images/terrain/2.png)<br>**109. Stepped Plateaus** | ![Terraced Canyon](images/terrain/3.png)<br>**110. Terraced Canyon** | ![Red Rock Canyon](images/terrain/4.png)<br>**111. Red Rock Canyon** |
| ![Blossom Terraces](images/terrain/5.png)<br>**112. Blossom Terraces** | ![Desert Buttes](images/terrain/6.png)<br>**113. Desert Buttes** |  |  |

## Fantasy Lands

|  |  |  |  |
|:-:|:-:|:-:|:-:|
| ![Sky Islands](images/terrain/7.png)<br>**114. Sky Islands** | ![Magic Blue Biome](images/terrain/8.png)<br>**115. Magic Blue Biome** | ![Magic Red Biome](images/terrain/9.png)<br>**116. Magic Red Biome** | ![Magic Purple Biome](images/terrain/10.png)<br>**117. Magic Purple Biome** |
| ![Vivid Plaza (Decay 1)](images/terrain/11.png)<br>**118. Vivid Plaza (Decay 1)** | ![Blue Biome (Decay 3)](images/terrain/12.png)<br>**119. Blue Biome (Decay 3)** | ![Red Biome (Decay 4)](images/terrain/13.png)<br>**120. Red Biome (Decay 4)** | ![Purple Biome (Decay 5)](images/terrain/14.png)<br>**121. Purple Biome (Decay 5)** |
| ![Blocky Arena](images/terrain/15.png)<br>**122. Blocky Arena** | ![Blocky Arena: Glitched](images/terrain/16.png)<br>**123. Blocky Arena: Glitched** | ![Blocky Arena: Sandstone](images/terrain/17.png)<br>**124. Blocky Arena: Sandstone** | ![Square Hills](images/terrain/18.png)<br>**125. Square Hills** |
| ![Square Canyon](images/terrain/19.png)<br>**126. Square Canyon** | ![Corrupted Plains](images/terrain/20.png)<br>**127. Corrupted Plains** | ![Corrupted Chunks](images/terrain/21.png)<br>**128. Corrupted Chunks** | ![Corrupted Chunks: Heavy](images/terrain/22.png)<br>**129. Corrupted Chunks: Heavy** |

## Hills & Plains

|  |  |  |  |
|:-:|:-:|:-:|:-:|
| ![Golden Highlands](images/terrain/23.png)<br>**130. Golden Highlands** | ![Green Hills](images/terrain/24.png)<br>**131. Green Hills** | ![Autumn Hills](images/terrain/25.png)<br>**132. Autumn Hills** | ![Farmland](images/terrain/26.png)<br>**133. Farmland** |
| ![Wildflower Meadow](images/terrain/27.png)<br>**134. Wildflower Meadow** | ![Desert Dunes](images/terrain/28.png)<br>**135. Desert Dunes** | ![Red Sand Dunes](images/terrain/29.png)<br>**136. Red Sand Dunes** | ![Rice Terraces](images/terrain/30.png)<br>**137. Rice Terraces** |

## Mountains

|  |  |  |  |
|:-:|:-:|:-:|:-:|
| ![Alpine Valley](images/terrain/31.png)<br>**138. Alpine Valley** | ![Slate Peaks](images/terrain/32.png)<br>**139. Slate Peaks** | ![Snowy Alps](images/terrain/33.png)<br>**140. Snowy Alps** | ![Volcano](images/terrain/34.png)<br>**141. Volcano** |
| ![Dead Volcano (Snowy)](images/terrain/35.png)<br>**142. Dead Volcano (Snowy)** |  |  |  |

## Caves & Layers

|  |  |  |  |
|:-:|:-:|:-:|:-:|
| ![Layered Caverns](images/terrain/36.png)<br>**143. Layered Caverns** | ![Crystal Grotto](images/terrain/37.png)<br>**144. Crystal Grotto** | ![Shelf Mesa](images/terrain/38.png)<br>**145. Shelf Mesa** | ![Frozen Ledges](images/terrain/39.png)<br>**146. Frozen Ledges** |
