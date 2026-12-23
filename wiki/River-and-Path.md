# River & Path

Click points on the ground (like Axiom's Line tool) and get a river, stream, road, street, railway, trail or power line between them. Enter places it, Delete removes the last point.

**Graph:** right click an existing point to branch from it; rivers can join and split. Water volume adds up where rivers meet (two rivers 10 wide give one about 14 wide and deeper) and is shared where they split.

**Water:** real Minecraft flow (levels 1-7 down the steps, falling water at waterfalls), never above the ground: no raised banks.

| | |
|:-:|:-:|
| ![River graph](images/paths/river-graph.png)<br>**River:** two branches joining | ![Waterfall](images/paths/waterfall.png)<br>**Steps and waterfall** |
| ![Road junction](images/paths/road-junction.png)<br>**Road:** branches meet in one junction | ![Street](images/paths/street.png)<br>**Street:** sidewalks, kerbs, lamps |
| ![Rail](images/paths/rail.png)<br>**Railway:** a build, on piers down to the ground | ![Desire paths](images/paths/desire-paths.png)<br>**Desire paths** (top view): shortcuts across the grass where the roads go the long way round |

## Power Line

![Wooden poles, concrete poles, high voltage towers](images/paths/power-line.png)

Choose **Power Line** as the Type. Every point you click gets a pole, and more poles are spread evenly between them. The arms turn to face the line, and branches work too.

- **Poles**: Wooden Poles, Concrete Poles or High Voltage Towers.
- **Height** and **Distance**: size and gap. A pole grows by itself where the cable would come too close to the ground.
- **Max Range**: how far from the first point the line may go, 1,024 blocks at the start and up to 8,192. The ground is only read in chunks your game has loaded, so for very long lines raise the render distance or place it in parts.
- **Cables** and **Cable Sag**: how much the cables hang.
- **Transformers** and **Street Lights**: only on wooden and concrete poles.

The Lamp Posts & Power Lines type in [Structures](Buildings) still makes a straight row.

## Wall / Fence

![Stone wall, hedge, fence, railing, palisade, low wall and city wall](images/paths/walls.png)

Choose **Wall / Fence** as the Type and click the corners. The top stays level between two posts and steps up or down with the ground.

- **Kind**: Stone Wall, Hedge, Wooden Fence, Iron Railing, Palisade, Low Wall or City Wall. It also sets the usual sizes and blocks.
- **Height**, **Thickness** and **Post Distance**: on a steep slope, a shorter distance follows the ground better.
- **Gates Per Stretch**: openings between every two points. For a gate in an exact place, click a point close to each side of it.
- **Towers On Points** (City Wall): a round tower on every point. Untick it for a plain wall.

## Roller Coaster

![A closed circuit with a loop](images/paths/coaster.png)

Choose **Roller Coaster** as the Type and click the way round, in order. The first point is the station, then comes the lift, the big drop and hills that get lower. The track never goes under the ground.

- **Height**: top of the lift.
- **Loops**: up to 4. They only fit in long, straight stretches after the first drop.
- **Closed Circuit**: joins the last point to the first one, with three points or more.

Options in short: Type, Route (Straight / Follow Ground / Natural Route), width, depth, meander, waterfalls, rocks, vegetation, bank paint, markings, sidewalks, lamps, worn roads, desire paths (Shortcuts amount, width, their own two blocks) and every block. Each section has a **Reset** button.
