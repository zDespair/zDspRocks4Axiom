# World Studio

A program of its own, outside Minecraft, for whole worlds: 1,024 x 1,024 up to 32,768 x 32,768 blocks. You draw biomes, heights, rivers, towns and buildings on a map, and it writes a finished Minecraft world.

It uses the same biomes, landscapes, trees, towns and buildings as the mod. The map stays quick at every size, because only what you look at is worked out; the blocks are made when the world is written.

![World Studio in 3D, with a town, a city and a castle](images/features/world-studio.jpg)

## Starting it

1. Unpack the zip and double-click **Start zDsp World Studio**. It finds the Java that the Modrinth App brings along (17 or newer).
2. Choose size, coast, climate and how many Great Lands there are, press **Another One** until you like it, then **Make This Map**.

## Tools

| Key | Tool | What it does |
|---|---|---|
| 1 | **Biome** | Paints a biome. Hills, trees and plants come by themselves. *Type* also has the Great Lands of the [Terrain](Terrain) tool. |
| 2 | **Fill** | Gives a whole region another biome. |
| 3 | **Raise** | Raises while you hold the button. Shift lowers. In the sea it makes islands. |
| 4 | **Smooth** | Takes away bumps. |
| 5 | **Flatten** | Brings the land to the height where you started. |
| 6 | **River** | Draw a line. The water runs to the lower end and cuts its own valley. **Let Them Find Their Way** adds rivers by itself. |
| 7 | **Town** | Draw a rectangle, or paint any shape with a brush: towns, high-rise cities, harbors, gardens, tree villages, floating islands and more of the [Area Builder](Area-Builder). |
| 8 | **Build** | One click sets a castle, house, tower, ship or any other preset of [Buildings](Buildings). |
| 9 | **World** | Heights, sea, trees, rain and size of the whole map. |

- **Mouse:** right drag moves the map, the wheel zooms, Ctrl + wheel changes the brush, a right click takes the biome that is there.
- **In 3D** (Tab) shows the land from the air. Every tool works there too. Right drag looks around, W A S D flies.
- **Town brush:** set **Draw With** to **Brush** and paint the town. **Brush, Add To The Chosen One** makes it bigger, **Brush, Cut From The Chosen One** takes a part away. For towns, scenes, city blocks, high-rise cities, theme parks, gardens and tree villages.
- **River in a town:** choose the town and set **River**. Bridges come by themselves.

![Towns painted with the brush, with rivers](images/features/town-brush.jpg)

- **Towns and buildings:** click one to choose it, drag it to move it, Delete removes it. Its options are below the presets.
- Undo is Ctrl + Z. The map saves itself every minute and a half; the start window offers it again.

## Build World

- **A New World** goes straight into the saves folder of a profile. The folders of Modrinth, CurseForge and the launcher are found by themselves.
- **Only What Changed** writes just the regions of 512 x 512 blocks you changed since the last time.
- **Into A World Made In Minecraft** puts the map into a world that is there already.
- The last two replace everything in those regions, also what you have built there. The old regions are kept in `zdsp-backup` inside the world. Close the world in Minecraft first.
- Versions from 1.18.2 to 1.21.11. Minecraft 26 upgrades the world when it opens it.
- **Work At Once** sets how many regions are made at the same time, about 1 GB of memory each. You can go on drawing meanwhile.

## Good to know

- Rain valleys, single blocks and the exact place of each tree are only in the finished world. The map shows them simplified.
- A wide region of a Great Land consists of several ones side by side. **Great Land Size** under *World* says how wide each is.
- The ground below is solid: no caves and no ores.
