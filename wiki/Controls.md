# Controls

## Every tool with a preview

Rock Formation, Terrain, Trees, Structures and Utilities.

| Key / action | What it does |
|---|---|
| Right-click | Create the preview where you click. If there's already one, it moves there. |
| Enter | Place the preview. |
| Delete | Cancel the preview. |
| Ctrl+Z | Undo, like any Axiom edit. |
| Left-drag the gizmo | Arrows and center box move the preview, the ring turns it. |
| Arrow keys | Move forward, back, left and right, seen from where you look. |
| Page Up / Page Down | Move up / down. |
| Shift + move key | Move 5 times further. |
| R / Shift + R | Turn one way / the other way. See the table below for the step. |
| Ctrl + click on a slider | Type an exact value. |

If you changed Axiom's nudge keys, the preview follows your keys instead of the arrows.

| Tool | How R turns |
|---|---|
| Rock Formation | Rotate Step, 15° at the start. **T** tilts and **Y** rolls too. |
| Terrain | Rotation Step, 15° at the start. |
| Trees | Always 90°. |
| Structures, Utilities | Rotation Step, 90° at the start. Other angles work, but look rougher. |

The keys only work while the preview exists and you're not typing in a text field.

## River & Path

| Key / action | What it does |
|---|---|
| Right-click the ground | Add a point. |
| Right-click a point | Continue from that point, to make a branch. |
| Enter | Build the whole line. |
| Delete | Remove the last point. |

## Area Builder

| Key / action | What it does |
|---|---|
| Right-click | Add a corner. Two corners make a rectangle. |
| Enter | Place the whole area. |
| Delete | Remove the last corner. |

In Forest with **Fill** on Brush: hold the right mouse button to paint, Enter places, and Delete takes back the last stroke.

## Moving points

River & Path, Area Builder, Cloth Builder, Loft and Biome Land all let you move the points you clicked.

| Key / action | What it does |
|---|---|
| Left-click a marker | Choose that point. It turns orange. |
| Drag the arrows | Move the point. The preview follows a moment after you stop. |
| **Points** in the tool window | Move it by 1 or 5 blocks, or remove it. |

- In River & Path and Area Builder, a point moved sideways follows the ground.
- Up and down works in Cloth Builder and Loft, for Furnish Room and Palette Changer, and for roads, streets and railways with **Route** on Straight.
- Rocks, terrains, trees and buildings already have the arrows on the whole preview.
- The forest brush has no points to move.

## Cloth Builder and Loft

| Key / action | What it does |
|---|---|
| Right-click | Add a point the cloth is tied to. |
| Enter | Place the cloth. |
| Delete | Remove the last point. |

## Trees: Brush mode

Set **Mode** to Brush to plant several trees with each click.

| Key / action | What it does |
|---|---|
| Right-click | Plant trees around the click. |
| Enter | Place all waiting trees at once (with **Deferred** on). |
| Delete | Clear the waiting trees. |
| < and > in the window | Choose one waiting tree, to move or turn only that one. |

With **Deferred** off, each click places right away.

## Rock Formation only

| Key / action | What it does |
|---|---|
| Alt + right-click | In Deferred Placement: pick the closest waiting formation and edit it. |
| Enter | In Deferred Placement: place all waiting formations. |
| Delete | In Deferred Placement: remove the one you're editing and go back to the previous one. |

- **Face Player Direction** turns each new preview to where you're looking. The Rotate sliders are added on top.
- **Follow Terrain** fits the rocks to the ground again each time you move the preview. **Adapt To Terrain** does the same for metaballs and erosion.
- **Place Without Confirmation** skips the preview: right-click places right away.
