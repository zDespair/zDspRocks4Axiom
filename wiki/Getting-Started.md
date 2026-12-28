# Getting Started

All tools work the same way. Learn one and you know the others.

| Tool | What it makes | Presets |
|---|---|---|
| Rocks | Rocks, cliffs, mountains, arches, floating islands | [Presets](Presets) |
| Terrain | Whole landscapes, arenas, glitched land | [Terrain](Terrain) |
| Rivers & Paths | Rivers, roads, streets, railways, power lines and walls between points you click | [Rivers & Paths](River-and-Path) |
| Area Builder | A whole forest, village, city, harbor, dungeon or theme park in the area you click | [Area Builder](Area-Builder) |
| Cloth | Awnings, sails, curtains, flags, tents and carpets between the points you click | [Cloth](Cloth-Builder) |
| Biome Land | New land with regions of different biomes, on the ground that is there | [Biome Land](Biome-Land) |
| Loft | Pipes, tunnels, columns, curved sofas, roofs and hulls through the points you click | [Loft](Loft) |
| Trees | Trees, bushes, mushrooms | [Trees](Trees) |
| Buildings: Structures | Houses, towers, temples, city, steampunk, lamp posts | [Structures](Buildings) |
| Buildings: Utilities | Ships, airships, spaceships, cars, bridges, signs, mazes | [Utilities](Building-Utilities) |

![Terrain, trees, buildings, airships](images/features/tools.png)

## Any tool in five steps

1. Open Axiom's editor and pick the tool in the tool bar.
2. Choose a **Type** (if the tool has one) and then a **Preset**. The numbers match the ones in this wiki.
3. **Right-click** the ground. A see-through preview appears.
4. Move it with the gizmo or the arrow keys, turn it with **R** (Shift + R goes back). Right-click again for another version. Change any slider and the preview follows.
5. Press **Enter** to place it, or **Delete** to cancel. **Ctrl+Z** undoes it.

Rivers & Paths and Area Builder are the exceptions: each click adds a point or a corner, and Enter builds it all.

## Useful in every tool

- Every window has the same order: what you change most on top, **Technical** at the very end. See [Options of Each Tool](Tool-Options).
- **Blocks From** (section Technical) limits all blocks to one Minecraft version.
- **Reset** in a section puts only that section back to the preset.
- **Seed**: every click rolls a new one, so every click gives another result. Found one you like? Tick **Hold This One** and clicks only move it. The same seed with the same settings gives the same result.
- **Block Noise / Noise** is off at the start, so each part uses one block. Turn it on to mix the blocks of a list.
- Fronts of buildings face north. Turn them with the rotation.

## Your first rock

1. Open Axiom's editor and pick the **Rocks** tool (the mountain icon).
2. Choose the block you want in Axiom's **Active Block** slot. Stone, andesite, tuff, whatever. The whole rock is made of it unless you turn on shadows or top cover.
3. Pick a **Preset** at the top of the tool window. Boulder Cluster is a safe start.
4. **Right-click** the ground. A see-through preview appears after a moment. Big presets can take a few seconds; the status line tells you when it's done.
5. Not happy with it? Right-click again for a new one, or press **Reroll**.
6. Press **Enter** to place it. **Ctrl+Z** undoes it like any other Axiom edit.

![New seed on every click](images/gifs/seed-reroll.gif)

## Moving and rotating before you place

Once the preview is there you can move it and turn it as much as you want. Nothing is placed until you press Enter.

- Drag the **gizmo** arrows and rings with the left mouse button, the same way as Axiom's Shape and Stamp tools.
- Or use the keyboard: arrow keys and Page Up / Page Down to move, **R**, **T** and **Y** to rotate (hold Shift to go the other way).
- Right-clicking somewhere else makes another one there. The gizmo and the arrow keys move the one you have.

All the keys are listed on the [Controls](Controls) page.

## Rocks: Easy or Advanced?

The tool opens in **Easy Mode**. It shows the options you'll actually use most of the time: preset, scale, size, rock count, layers, cracks, erosion, top cover, shadows and placement. Tick **Advanced Mode** under the preset when you want to build your own shapes from scratch.

- [Easy Mode](Easy-Mode)
- [Advanced Mode](Advanced-Mode)

**Reset All** (section Technical, at the end) puts every option back to default if you get lost.

## Rocks: bigger or smaller

Use **Scale**. It multiplies everything (sizes, spacing, noise, layers, cracks) without touching the sliders, so you can go back with the **1.0** button. A Scale of 2 on Alpine Peak gets you a mountain around 250-300 blocks tall, so keep an eye on the status line.

![Scale](images/gifs/scale.gif)

## Rocks: placing many formations at once

Turn on **Deferred Placement** in the Placement section. Every right-click then adds a new formation and the old ones stay waiting as faint previews. Select any of them again (Alt + right-click on it, or **Edit** in the list), fix it, and press Enter once to place them all. One Ctrl+Z undoes the whole batch.
