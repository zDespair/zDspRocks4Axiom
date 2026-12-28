# Easy Mode (Rocks)

This page is only about Rocks. For the others, see [Options of Each Tool](Tool-Options).

This is what you see when you open the Rocks tool. If you only use presets and tweak a few things, you never need to leave it. Everything below is in the same order as in the tool window.

Hover any option in game to see a short tooltip.

## Top of the window

- **Place / Cancel / Reroll**: same as Enter, Delete and a new seed. Only shown while there's a preview.
- **Preset**: numbered like the [Presets](Presets) page. In Easy Mode it's applied as soon as you pick it.
- **Advanced Mode**: under the preset, shows everything. See [Advanced Mode](Advanced-Mode).

## Size

- **Scale**: makes the whole formation bigger or smaller. **1.0** resets it.
- **Rock Count**: how many rocks per placement. Some presets are a single rock by default (Badlands, Yardangs, Slanted Rocks...). Raise this to get a whole row or field.
- Height, Width and Length, each with a Min and Max. Every rock gets a random size between the two. These are the values at Scale 1.0, in blocks.

## Shadow Gradient

Swaps the darker parts of the rock for other blocks. The classic test is red wool → orange wool → yellow wool, but in practice it's things like tuff → andesite → stone.

- **Use Shadow Blocks**: on / off.
- Block list: works like Axiom's Noise Painter blocks. The top of the list goes in the darkest spots.
- **Shadow Amount**: how much of the rock gets shaded.
- **Gradient Dither**: mixes blocks at the border between two steps. 0 gives hard bands.
- **Light Direction**:
  - *Top-down*: undersides and overhangs get dark.
  - *Sun: world direction*: light from a compass direction (0 = south, 90 = east). **Sun Angle**, **Sun Height**, **Cast Shadows**.
  - *Sun: relative to player*: same, but the angle is measured from where you were looking when you right-clicked (0 = sun behind you). **Recalculate From View** takes your current view without right-clicking again.
  - *Geometry (ambient occlusion)*: no sun at all, just the shape. Hollows, cracks and gaps between rocks get dark. **Occlusion Radius** sets how far it looks.

![Shadow modes](images/features/shadow-modes.png)

![Sun angle](images/gifs/sun-angle.gif)

## Top Cover (grass)

Puts a block on the flat, upward-facing parts of the rock. Grass is the obvious one, but moss, snow, podzol or anything else works.

- **Use Top Cover**: on / off.
- Block list: click **+** to add a block, click a block to change it, and set a percentage for each one. They're mixed at random. **Add Active Block** adds whatever is in your Active Block slot.
- **Protect From Cracks**: same as the one in Cracks.
- **Cover Mode**: *Replace surface* turns the top blocks of the rock into the cover (grass block). *Add layer on top* puts it one block above (moss carpet, snow layer).
- **Cover Depth**: how many blocks deep (1 = just the grass).
- **Max Slope**: steeper parts stay bare rock.
- **Coverage**: below 1 you get patches instead of a full carpet.

![Top cover](images/features/top-cover.png)

## Formation

- **Surface Noise**: how rough the surface is, in blocks. 0 is smooth.

![Surface Noise](images/gifs/noise-strength.gif)

- **Metaballs**: the rocks melt into each other with soft bridges instead of just touching.
  - **Metaball Radius**: rocks closer than this start to merge.
  - **Metaball Threshold**: lower makes everything fatter and more merged. 0.50 keeps a lone rock at its normal size.
  - **Metaball Blobs** / **Blob Size**: extra round lumps stuck on the rocks.
  - **Adapt To Terrain**: the rocks also melt into the real ground under the preview. More on this in [FAQ](FAQ).

![Metaballs](images/features/metaballs.png)

![Metaball Radius](images/gifs/metaball-radius.gif)

## Layers

Sedimentary bands with small ledges, like a cliff made of stacked rock.

- **Layer Thickness**: thickness of each band.
- **Ledge Depth**: how far each band is pushed in.
- **Layer Tilt**: 0 is flat, higher values tip the bands.

## Cracks

- **Crack Count**: 0 turns them off. The rest only shows when it's above 0:
  - **Crack Orientation**: Random, Vertical, Horizontal or Follow Layers.
  - **Crack Width**, **Crack Length**, **Crack Depth** (0 = through the whole rock).
- **Crack Network**: a web of thin cracks, like dry mud or plates. **Network Cell Size** is the size of the plates.
- **Protect Top Cover From Cracks**: keeps the grass on top in one piece.

![Layers and cracks](images/features/layers-cracks.png)

## Erosion (slow)

All off by default. Each one makes generation slower, especially on big presets.

- **Adapt To Terrain**: erosion uses the real terrain as its ground, so debris and sediment end up on it.
- **Thermal (Talus)**: loose blocks slide down steep parts and pile up at the bottom. *Iterations* = how many times it runs, *Talus Steepness* = the steepest slope that stays (1 = 45°).
- **Hydraulic (Rain)**: rain carves little gullies and leaves sediment at the foot. *Rain Amount*, *Erosion Strength*, *Deposit Sediment*.
- **Wind (Sandblast)**: eats away one side of the rock, mostly near the ground. *Wind Direction* (0 = blowing south), *Strength*, *Passes*, *Low Focus*.
- **Coastal (Wave Notch)**: cuts a notch around the base like waves do. *Water Level* (blocks above the ground), *Notch Height*, *Notch Depth*.

![Erosion types](images/features/erosion.png)

![Thermal erosion](images/gifs/thermal-erosion.gif)

## Transform (preview)

- **Face Player Direction**: on by default. The preview turns to match where you're looking when you right-click.
- **Rotate Yaw / Pitch / Roll**: turns the whole formation. Same as the gizmo rings and the R / T / Y keys.
- **Reset Rotation**: back to 0 / 0 / 0.

## Placement

- **Deferred Placement**: every right-click adds another formation. Edit any of them before placing all with Enter. See [Getting Started](Getting-Started).
- **Place Without Confirmation**: right-click places right away, no preview.
- **Follow Terrain**: each rock sits on the ground under it. Turn it off for floating stuff.
- **Extend To Ground**: fills the gap under the formation down to the terrain, like Axiom's own option. **Extend Max Depth** limits how far down.
- **Height Offset**: places the formation this many blocks above the click (floating islands).
- **Replace**: what the rocks can overwrite: *Air only*, *Air + replaceable* (plants, water, snow) or *Everything*.

## Seed

- **Seed**: same seed + same settings = same rock.
- **New**: rolls a new seed.
- **New Seed On Every Click**: every right-click and every placement gets a new seed.

## Technical

- **Preview Opacity**: how solid the preview looks.
- **Move Step**, **Rotate Step**: how far one press of a key moves or turns the preview.
- **Blocks From**: only blocks that exist in this Minecraft version, in every tool.
- **Show Pictures**: small pictures in the menus.
- **Wiki**: opens this wiki.
- **Reset All**: every option back to default. Your block lists for shadow and cover are kept.
