# Metalworkers

[← all buildings](/Tarnholm/ris-wiki/wiki/buildings) · [wiki index](/Tarnholm/ris-wiki/wiki/README)

3 levels, each replacing the one before it — you upgrade in place rather than building alongside.

**Toolmakers' Workshop (Industry) → Metalwork Artisans (Industry) → Metalworking District (Industry)**

Pictures are the game's own building art. Where a culture ships none of its own, the game falls back to another culture's, and that is what is shown here.


## Levels at a glance

| | Level | Cost | Build time | Minimum settlement | Upgrades to |
|:-:|---|---:|---:|---|---|
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/roman__trader.png" alt="" width="56"> | Toolmakers' Workshop (Industry) | 2,600 | 3 | large town | Metalwork Artisans (Industry) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/roman__market.png" alt="" width="56"> | Metalwork Artisans (Industry) | 5,200 | 4 | city | Metalworking District (Industry) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/roman__forum.png" alt="" width="56"> | Metalworking District (Industry) | 7,800 | 6 | large city | — |

Costs in denarii, build time in turns.

## Toolmakers' Workshop (Industry)

![Toolmakers' Workshop (Industry)](https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/art/roman__trader.png)

_The game ships no picture of its own for this level and shows the Local Barter picture instead._

**For the basic tools that makes the world work.**

This workshop allows artisans to create tools for local use. Our artisans excel at creating household utensils, practical tools, and sometimes evene decorative items, that improve our daily life. This workshop generates modest wealth through commerce and provides employment for citizens who might otherwise turn to less productive pursuits.

The workers here have even developed the unique skill of looking extremely busy whenever tax collectors visit, while simultaneously producing just enough metal tools to keep the governor from turning the workshop into a public lavatory.

| | |
|---|---|
| Cost | 2,600 denarii |
| Build time | 3 turns |
| Minimum settlement | large town |
| Upgrades to | Metalwork Artisans (Industry) |

**Requirements** — all of these must hold before this level can be built.

- any faction
- Local Market at Local Barter or above is built here
- the region does not have the hidden resource `nobuild` (`nobuilding`)
- no building tagged `heavy_ind` is built or queued here (`no_other_heavy_ind`)
- Government Building
- the region has the iron resource — or — anywhere in your empire has the hidden resource `iron_supply_built` (`iron_building_supply`) — or — the region has the tin resource — or — the region has the copper resource — or — the region has the lead resource

<details>
<summary>Show the condition as the game files write it</summary>

- `factions { all, } and building_present_min_level market trader and nobuilding and no_other_heavy_ind and requires_gov and iron_building_supply or resource tin or resource copper or resource lead`

</details>

**What it does**

- -1 population growth _(player only)_
- -1 public order (happiness) _(player only)_

<details>
<summary>Show 11 effects that apply only in the circumstances shown</summary>

- +8 taxable income — only when `not iron_building_supply and not lead_building_supply`
- +10 taxable income — only when `iron_building_supply or lead_building_supply`
- +1 trade income — only when `tin_building_supply and not copper_building_supply`
- +1 trade income — only when `not tin_building_supply and copper_building_supply`
- +2 trade income — only when `tin_building_supply and copper_building_supply`
- Additional tax bonus due to resources: lead or iron (both can be supplied factionwide) — only when `iron_building_supply or lead_building_supply`
- Additional trade bonus due to resources: tin or copper (Having both tin and copper stacks)(both can be supplied factionwide) — only when `tin_building_supply and not copper_building_supply`
- Additional trade bonus due to resources: tin or copper (Having both tin and copper stacks)(both can be supplied factionwide) — only when `not tin_building_supply and copper_building_supply`
- Maximum trade bonus due to both resources required for bronze: tin and copper — only when `tin_building_supply and copper_building_supply`
- -1 population growth — only when `building_present_min_level artisans artisans and not is_player`
- -1 public order (happiness) — only when `building_present_min_level artisans artisans and not is_player`

</details>

## Metalwork Artisans (Industry)

![Metalwork Artisans (Industry)](https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/art/roman__market.png)

_The game ships no picture of its own for this level and shows the Local Market picture instead._

**Well-established metal work networks fuel diverse craftwork, creating specialized artisan class and a wider market reach.**

While philosophers debate whether a bronze pot exists when nobody's looking at it, our craftsmen are too busy making them to care!

Our expanded metalworks now employ dozens of skilled craftsmen creating everything from wine cups to jewelry, oil lamps to measuring weights. While nobles prefer precious metals for their adornments, these more accessible materials allow even common citizens to own metal goods. The workshop's increasingly sophisticated techniques require specialized tools and training, creating a class of master craftsmen whose skills are passed from generation to generation.

Our master craftsmen can transform a lump of imported copper into objects so beautiful that clients often ask, "Are you sure this isn't gold?" to which we reply, "Yes, absolutely certain, but we'll charge you as if it were anyway!"

| | |
|---|---|
| Cost | 5,200 denarii |
| Build time | 4 turns |
| Minimum settlement | city |
| Upgrades to | Metalworking District (Industry) |

**Requirements** — all of these must hold before this level can be built.

- any faction
- Local Market at Local Market or above is built here
- the region does not have the hidden resource `nobuild` (`nobuilding`)
- no building tagged `heavy_ind` is built or queued here (`no_other_heavy_ind`)
- Government Building
- the region has the iron resource — or — the region has the tin resource — or — the region has the copper resource — or — the region has the lead resource

<details>
<summary>Show the condition as the game files write it</summary>

- `factions { all, } and building_present_min_level market market and nobuilding and no_other_heavy_ind and requires_gov and resource iron or resource tin or resource copper or resource lead`

</details>

**What it does**

- -1 population growth _(player only)_
- -2 public order (happiness) _(player only)_

<details>
<summary>Show 12 effects that apply only in the circumstances shown</summary>

- +12 taxable income — only when `not iron_building_supply and not lead_building_supply`
- +16 taxable income — only when `iron_building_supply or lead_building_supply`
- +1 trade income — only when `not tin_building_supply and not copper_building_supply`
- +2 trade income — only when `tin_building_supply and not copper_building_supply`
- +2 trade income — only when `not tin_building_supply and copper_building_supply`
- +3 trade income — only when `tin_building_supply and copper_building_supply`
- Additional tax bonus due to resources: lead or iron (both can be supplied factionwide) — only when `iron_building_supply or lead_building_supply`
- Additional trade bonus due to resources: tin or copper (Having both tin and copper stacks)(both can be supplied factionwide) — only when `tin_building_supply and not copper_building_supply`
- Additional trade bonus due to resources: tin or copper (Having both tin and copper stacks)(both can be supplied factionwide) — only when `not tin_building_supply and copper_building_supply`
- Maximum trade bonus due to both resources required for bronze: tin and copper — only when `tin_building_supply and copper_building_supply`
- -1 population growth — only when `building_present_min_level artisans artisans+1 and not is_player`
- -2 public order (happiness) — only when `building_present_min_level artisans artisans+1 and not is_player`

</details>

## Metalworking District (Industry)

![Metalworking District (Industry)](https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/art/roman__forum.png)

_The game ships no picture of its own for this level and shows the Forum picture instead._

**Extensive metal work here sustains advanced iron, bronze, tin, copper and lead production.**

An entire disctrict of the city forever covered in soot and ringing with the clanking of hammers. While other regions brag about what comes out of their mines, we take pride over what comes out of our workshops! Our master craftsmen are now so skilled they can fashion a bronze eagle so realistic that actual eagles have attempted to mate with it (an embarrassing incident we no longer discuss in public)

Merchant ships now prioritize our harbor for their valuable cargoes of tin, copper, and other metals, feeding our sophisticated foundry operations. Master artisans, having perfected techniques through generations of knowledge, produce bronze work of such quality that distant rulers commission pieces regardless of the cost. Beyond simple tarde, this industry has transformed the identity and its international standing, attracting talented craftsmen from abroad who further enrich the metalworking traditions in the settlement. The tax revenue generated supports public works and civic improvements throughout the region, bringing benefits to all.

The regional governor recently attempted to tax our profits at a higher rate but mysteriously received a gift of a beautifully crafted bronze statue with suspiciously sharp edges and a note reading "accidents happen."

| | |
|---|---|
| Cost | 7,800 denarii |
| Build time | 6 turns |
| Minimum settlement | large city |

**Requirements** — all of these must hold before this level can be built.

- any faction
- Local Market at Forum or above is built here
- the region does not have the hidden resource `nobuild` (`nobuilding`)
- no building tagged `heavy_ind` is built or queued here (`no_other_heavy_ind`)
- Government Building
- the region has the iron resource — or — the region has the tin resource — or — the region has the copper resource — or — the region has the lead resource

<details>
<summary>Show the condition as the game files write it</summary>

- `factions { all, } and building_present_min_level market forum and nobuilding and no_other_heavy_ind and requires_gov and resource iron or resource tin or resource copper or resource lead`

</details>

**What it does**

- -2 population growth _(player only)_
- -4 public order (happiness) _(player only)_

<details>
<summary>Show 12 effects that apply only in the circumstances shown</summary>

- +18 taxable income — only when `not iron_building_supply and not lead_building_supply`
- +24 taxable income — only when `iron_building_supply or lead_building_supply`
- +2 trade income — only when `not tin_building_supply and not copper_building_supply`
- +3 trade income — only when `tin_building_supply and not copper_building_supply`
- +3 trade income — only when `not tin_building_supply and copper_building_supply`
- +4 trade income — only when `tin_building_supply and copper_building_supply`
- Additional tax bonus due to resources: lead or iron (both can be supplied factionwide) — only when `iron_building_supply or lead_building_supply`
- Additional trade bonus due to resources: tin or copper (Having both tin and copper stacks)(both can be supplied factionwide) — only when `tin_building_supply and not copper_building_supply`
- Additional trade bonus due to resources: tin or copper (Having both tin and copper stacks)(both can be supplied factionwide) — only when `not tin_building_supply and copper_building_supply`
- Maximum trade bonus due to both resources required for bronze: tin and copper — only when `tin_building_supply and copper_building_supply`
- -2 population growth — only when `building_present_min_level artisans artisans+2 and not is_player`
- -4 public order (happiness) — only when `building_present_min_level artisans artisans+2 and not is_player`

</details>


<details>
<summary>What the shorthands in those conditions stand for (7)</summary>

These are the mod's own, quoted from the game files unchanged.

| Shorthand | Stands for |
|---|---|
| `copper_building_supply` | `resource copper or hidden_resource copper_supply_built factionwide` |
| `iron_building_supply` | `resource iron or hidden_resource iron_supply_built factionwide` |
| `lead_building_supply` | `resource lead or hidden_resource lead_supply_built factionwide` |
| `no_other_heavy_ind` | `no_building_tagged heavy_ind queued` |
| `nobuilding` | `not hidden_resource nobuild` |
| `requires_gov` | `building_present governmentA or building_present governmentB or building_present governmentC or building_present governmentD or not is_player` |
| `tin_building_supply` | `resource tin or hidden_resource tin_supply_built factionwide` |

</details>

<!-- TEAM-NOTES -- everything below this line is kept when the wiki is re-imported -->
