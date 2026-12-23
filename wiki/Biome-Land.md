# Biome Land

Click the outline of a new land, draw regions with their own biome inside it, and set points for the height. The land grows on the ground that is already there and meets it at the outline.

![Four lands made on uneven ground](images/features/land.png)

1. Right-click the outline: two points for a rectangle, three or more for any shape. Choose its **Biome**.
2. Press **New Region**, choose a biome and click the outline of the region inside the land. Repeat for up to 12 regions.
3. For a hill or a valley of your own, turn on **Clicks Add Height Points**, click inside the land and pull the point up or down.
4. **Enter** places everything, as one undo step. **Delete** removes the last point.

Every point can be moved with the arrows or under **Points**. Where two regions lie over each other, the later one wins.

## Biomes

Plains, Forest Hills, Pine Highlands, Birch Hills, Dark Forest, Jungle Hills, Autumn Hills, Cherry Meadow, Swamp, Savanna, Rocky Mountains, Snowy Peaks, Snowy Forest, Desert, Badlands, Volcano, Mushroom Land, Lake, Beach, Flower Meadow, Crimson Land and Warped Land.

- Mountains and volcanoes rise towards the middle of their region, so a bigger region gives a wider mountain.
- A lake never stands higher than the lowest place of its shore.

## The land that is there

- **Follow Old Land**: 1 = the new hills stand on the old ones. 0 = the old land is smoothed first.
- **Edge Width**: blocks from the outline until the land has its full height.
- **Keep Buildings**: planks, bricks, cobblestone, slabs and other built blocks stay, and the land goes flat towards them. Things made only of earth, stone, sand or terracotta count as land.
- **Clear Old Trees And Plants**: off = they stay, and higher land buries them.

## Borders and shape

- **Blend Width** and **Irregular Borders**: how one biome changes into the next.
- **Curved Outlines**: off = straight lines from point to point.
- **Height** for the whole land, **Height Of This Region** for one region.
- **Erosion**: rain cuts valleys into the slopes.
- **Biomes By Themselves**: splits the first region into up to 12 places of a theme. Regions you draw stay as they are.

The land can be up to 384 blocks long. A very high and big one is refused with a message.
