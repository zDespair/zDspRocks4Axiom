# Schematics

Opens schematics from every Minecraft version. A block that does not exist in your game turns into the closest one, with the same shape and direction, so nothing stops with an unknown block.

![The same house as in the file, and converted to 1.16.5](images/features/schematics.jpg)

## Opening a file

1. Choose the **Schematics** tool and press **Open File**, or pick the file under **Folder** and **File**.
2. Right-click where it should stand. Axiom's own placement takes over: arrows, turning, flipping, **Enter**.

**Copy To Clipboard** puts it into Axiom's clipboard instead. Ctrl+V pastes it as often as you like.

| File | From |
|---|---|
| `.schem` | WorldEdit, FAWE, Axiom (Sponge 1, 2 and 3) |
| `.litematic` | Litematica |
| `.nbt` | Structure blocks, Create |
| `.bp` | Axiom blueprints |
| `.schematic` | Minecraft 1.12 and older |

## Which blocks are used instead

**Replaced Blocks** lists every block that was missing, what took its place and how many there are.

- Click an icon to use another block. **Leave Out** removes it, **Undo** goes back to the suggestion.
- These choices are remembered for the next files.
- **Other Blocks** changes blocks that do exist, for this file only.
- Blocks of other mods are matched by the words in their name (`walnut_stairs` becomes dark oak stairs). Look over these.
- A few small things, such as candles in 1.16.5, have nothing similar and are left out. The status line says how many.

## Making a file for an older Minecraft

1. Open the file and set **Convert To** to the version it is for (1.16.5 up to your own).
2. Check **Replaced Blocks**.
3. Press **Save As Schematic**. The opened file stays as it is.

Signs, heads and banners are written the way that version reads them. What is inside chests is left out when it crosses 1.20.5, because items are saved in another way since then. Animals, paintings and item frames are not carried over.

## Axiom's own import

With **Replace Missing Blocks There Too**, Axiom's *Import Schematic* does the same by itself: it opens the file and writes in the chat what was replaced. On at the start.
