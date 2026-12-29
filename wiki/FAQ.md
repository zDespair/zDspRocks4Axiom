# FAQ

**The preview takes a long time.**
Big presets (Tepui, Mountain Ridge, Uluru) are hundreds of thousands of blocks, and erosion adds more work on top. The status line shows when it's generating, and the preview fills in over a few frames once it's done. Lower the Scale while you try things out, then scale up for the final one.

**"Formation too large" / "Rocks too large to generate".**
There's a size limit so the game doesn't run out of memory. Lower the Scale, the sizes or the Rock Count.

**What does Adapt To Terrain do?**
It reads the real ground around the preview. With Metaballs on, the rocks melt into that ground with a soft base instead of sitting on it. With erosion on, scree, sediment and the wave line follow the real terrain instead of a flat floor. It's read again every time you move the preview, and it only runs when metaballs or erosion are on, so it costs nothing otherwise. Formations waiting in Deferred Placement aren't in the world yet, so they don't count as terrain.

![Adapt To Terrain](images/features/adapt-to-terrain.png)

**How do I make floating rocks or islands?**
Turn off Follow Terrain and Extend To Ground, then use Height Offset or Page Up. Floating Island Base is made for this.

**Grass shows up on the sides.**
Lower **Max Slope** in Top Cover. 50° is the default; around 30° keeps it on the flat parts only.

**Cracks cut my grass.**
Keep **Protect Top Cover From Cracks** on (it's on by default).

**The icon is a pencil and there's no gizmo.**
See [Installation](Installation). The tool still works with the keyboard.

**Do I need it on the server?**
No. It's client-side. It places blocks through Axiom, so the same rules apply as for any Axiom edit on that server.

**Forge / NeoForge?**
Fabric only.

**The preset numbers changed.**
The numbers start again in every Type. The [Presets](Presets) page always matches the latest version.

## Can I limit the blocks to one Minecraft version?

Yes. **Blocks From**, under **Technical** at the end of every tool, limits colours, block lists, searches and presets to the blocks of one version (1.16.5 to 26.4.1). Newer blocks are replaced by the closest older one of the same shape; a few small plants and candles have none and are left out. The choice is shared by all tools and remembered.

## Does the copper change colour?

No. Every tool always places waxed copper, even if you pick the normal one.

**How big can it be?** There is no fixed limit any more. Sliders grow when you pull them to the end, Ctrl+click types any number, and the memory given to the game decides what fits.

**A schematic from a newer version does not open.** Use the [Schematics](Schematics) tool: missing blocks are replaced by similar ones.
