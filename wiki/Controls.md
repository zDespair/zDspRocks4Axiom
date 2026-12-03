# Controls

![Keys](images/features/keys.png)

| Key / action | What it does |
|---|---|
| Right-click | Create the preview where you click. If there's already one, it moves there. |
| Enter | Place the preview (all waiting formations too, in Deferred Placement). |
| Delete | Cancel the preview. In Deferred Placement it removes the one you're editing and goes back to the previous one. |
| Ctrl+Z | Undo, like any Axiom edit. |
| Left-drag the gizmo | Arrows / center box move the preview, rings rotate it. |
| Arrow keys | Move along X / Z. |
| Page Up / Page Down | Move up / down. |
| Shift + move key | Move 5 times further. |
| R / T / Y | Rotate yaw / pitch / roll by the Rotate Step (15° by default). Shift goes the other way. |
| Click on a waiting formation | Deferred Placement only: left or right click on it to edit it. The one under the cursor is highlighted. |
| Alt + right-click | Deferred Placement only: pick the waiting formation closest to where you click and edit it. |
| Ctrl + click on a slider | Type an exact value (normal ImGui behaviour). |

A few notes:

- The keys only work while the preview exists and you're not typing in a text field.
- With **Face Player Direction** on, each new preview turns to face the way you're looking. The Rotate sliders are added on top.
- With **Follow Terrain** on, moving the preview sideways re-fits the rocks to the ground at the new spot. Same thing for metaballs and erosion with **Adapt To Terrain**.
- **Place Without Confirmation** skips the preview completely: right-click places right away. The gizmo and Deferred Placement don't apply then.

![Rotate](images/features/rotation.png)
