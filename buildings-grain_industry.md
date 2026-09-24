# Grain Industry

[← all buildings](/Tarnholm/ris-wiki/wiki/buildings) · [wiki index](/Tarnholm/ris-wiki/wiki/README)

3 levels, each replacing the one before it — you upgrade in place rather than building alongside.

**Milling District (Urban) → Brewing Quarter (Urban) → Baking Guild (Urban)**

Pictures are the game's own building art. Where a culture ships none of its own, the game falls back to another culture's, and that is what is shown here.


## Levels at a glance

| | Level | Cost | Build time | Minimum settlement | Upgrades to |
|:-:|---|---:|---:|---|---|
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/roman__mill.png" alt="" width="56"> | Milling District (Urban) | 1,500 | 3 | large town | Brewing Quarter (Urban) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/roman__brewery.png" alt="" width="56"> | Brewing Quarter (Urban) | 3,000 | 4 | city | Baking Guild (Urban) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/roman__bakery.png" alt="" width="56"> | Baking Guild (Urban) | 6,000 | 5 | large city | — |

Costs in denarii, build time in turns.

## Milling District (Urban)

![Milling District (Urban)](https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/art/roman__mill.png)

**Grain goes in, flour (and life) comes out.**

The Milling District spans entire quarters of the city, where countless grinding wheels work day and night. This industrial heartland draws grain caravans from across the realm, funnelling harvests through an intricate network of warehouses, water channels, and stone mills that never sleep. Here, master millers oversee armies of workers who sort, clean, and grind endless streams of grain into the flour that feeds tens of thousands. The district's maze of workshops, storage vaults, and transport canals forms the system that feeds its people, transforming seasonal harvests into year-round abundance. From the main mills powered by diverted rivers to the smaller neighbourhood operations serving local bakers, this milling district ensures no citizen goes without bread.

In a world fueled by grain, the mill is a quiet hero, ensuring every crumb is savoured by the grateful populace.

| | |
|---|---|
| Cost | 1,500 denarii |
| Build time | 3 turns |
| Minimum settlement | large town |
| Upgrades to | Brewing Quarter (Urban) |

**Requirements** — all of these must hold before this level can be built.

- any faction
- Local Market at Local Barter or above is built here
- the region does not have the hidden resource `nobuild` (`nobuilding`)
- the region has the grain resource
- no building tagged `urban_exploits` is built or queued here (`no_other_urban_exploits`)
- Government Building

<details>
<summary>Show the condition as the game files write it</summary>

- `factions { all, } and building_present_min_level market trader and nobuilding and resource grain and no_other_urban_exploits and requires_gov`

</details>

**What it does**

- +1 population growth

<details>
<summary>Show 3 effects that apply only in the circumstances shown</summary>

- +3 taxable income — only when `not hidden_resource irrigation_river`
- +6 taxable income — only when `hidden_resource irrigation_river`
- Additional tax bonus due to a river allowing for a watermill — only when `hidden_resource irrigation_river`

</details>

## Brewing Quarter (Urban)

![Brewing Quarter (Urban)](https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/art/roman__brewery.png)

**Where the city's flour is made ready.**

Here, all the flour from many mills comes together. No longer just a collection of workshops but a meticulously planned industrial behemoth within the city. You see vast, multi-storied structures dedicated to the advanced cleaning, sifting, and mixing of flour, ensuring a consistent quality that feeds a metropolis. Conveyor systems transport the processed flour directly into storage silos, each capable of holding enough to feed an army for a month. Workers watch over everything, making sure it all runs smoothly. This is where raw grain turns into good flour, ready to go to the city's bakeries.

It's the step between the fields and the bread people eat every day.

_Wording varies by culture: 2 versions of this description exist in the game files._

| | |
|---|---|
| Cost | 3,000 denarii |
| Build time | 4 turns |
| Minimum settlement | city |
| Upgrades to | Baking Guild (Urban) |

**Requirements** — all of these must hold before this level can be built.

- any faction
- Local Market at Local Market or above is built here
- the region does not have the hidden resource `nobuild` (`nobuilding`)
- the region has the grain resource
- Government Building

<details>
<summary>Show the condition as the game files write it</summary>

- `factions { all, } and building_present_min_level market market and nobuilding and resource grain and requires_gov`

</details>

**What it does**

<details>
<summary>Show 10 effects that apply only in the circumstances shown</summary>

- +1 population growth — only when `beer_factions`
- +2 population growth — only when `not beer_factions`
- +6 taxable income — only when `not hidden_resource irrigation_river and not beer_factions`
- +6 taxable income — only when `not hidden_resource irrigation_river and beer_factions`
- +6 taxable income — only when `hidden_resource irrigation_river and beer_factions`
- +10 taxable income — only when `hidden_resource irrigation_river and not beer_factions`
- +2 public order (happiness) — only when `beer_factions`
- +1 trade income — only when `beer_factions`
- Additional tax bonus due to a river allowing for a watermill — only when `hidden_resource irrigation_river and not beer_factions`
- Additional happiness and trade bonus, as people of your culture enjoy beer. But no watermilling tax bonus — only when `beer_factions`

</details>

## Baking Guild (Urban)

![Baking Guild (Urban)](https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/art/roman__bakery.png)

**Bread so fresh and soft, it’ll make your legions weep.**

The Baking Guild District represents a vast confederation of ovens, workshops, and distribution centers that ensures fresh bread reaches every neighborhood before dawn breaks. Master bakers coordinate enormous operations where hundreds of workers press, shape, and bake these goods in carefully timed shifts. Massive communal ovens, some large enough to bake for entire districts, dominate the skyline with their tall chimneys. Networks of apprentices and delivery carts spread out like arteries from these centres, carrying warm loaves to markets, homes, and temples across the region.

History:

In 171 BC, during the Third Macedonian War, the arrival of Greek bakers established the first professional bakers, known as the pistores, in Rome. It was in ancient Rome where bread and pastries first began to be mass-produced.

Archaeological research conducted in Britain identified five different kinds of Roman baking, including baking in the ashes, baking surrounding hot ashes, the sub testu method, and baking in earthenware vessels. The most basic method of baking was cooking in ashes. The hot ashes and tiles were used to heat the bread. The sub testu method involved baking bread underneath a hot cover or hot coals. These baking covers are typically ceramics with pie-shaped lids and foot-long sides. Although none of the examples have handles or holes at the top, some have flanges on the sides. Bread could also be cooked in earthenware vessels. Pastry cooks were known as pastillarium and bakers of sweetmeats and cakes were termed dulciarius or crustularius. These were respected professions in ancient Rome. By the end of the Republic, private bakers known as pistores used mills to mass produce bread. Trajan is said to have established a collegium pistorum to help ensure the continuous supply of bread.

_Wording varies by culture: 3 versions of this description exist in the game files._

| | |
|---|---|
| Cost | 6,000 denarii |
| Build time | 5 turns |
| Minimum settlement | large city |

**Requirements** — all of these must hold before this level can be built.

- any faction
- Local Market at Forum or above is built here
- the region does not have the hidden resource `nobuild` (`nobuilding`)
- the region has the grain resource
- Government Building

<details>
<summary>Show the condition as the game files write it</summary>

- `factions { all, } and building_present_min_level market forum and nobuilding and resource grain and requires_gov`

</details>

**What it does**

- +2 population growth

<details>
<summary>Show 8 effects that apply only in the circumstances shown</summary>

- +10 taxable income — only when `not hidden_resource irrigation_river and not beer_factions`
- +10 taxable income — only when `not hidden_resource irrigation_river and beer_factions`
- +10 taxable income — only when `hidden_resource irrigation_river and beer_factions`
- +15 taxable income — only when `hidden_resource irrigation_river and not beer_factions`
- +2 public order (happiness) — only when `beer_factions`
- +1 trade income — only when `beer_factions`
- Additional tax bonus due to a river allowing for a watermill — only when `hidden_resource irrigation_river and not beer_factions`
- Additional happiness and trade bonus, as people of your culture enjoy beer. But no watermilling tax bonus — only when `beer_factions`

</details>


<details>
<summary>What the shorthands in those conditions stand for (4)</summary>

These are the mod's own, quoted from the game files unchanged.

| Shorthand | Stands for |
|---|---|
| `beer_factions` | `not factions { greek, roman, w_hellenistic, }` |
| `no_other_urban_exploits` | `no_building_tagged urban_exploits queued` |
| `nobuilding` | `not hidden_resource nobuild` |
| `requires_gov` | `building_present governmentA or building_present governmentB or building_present governmentC or building_present governmentD or not is_player` |

</details>

<!-- TEAM-NOTES -- everything below this line is kept when the wiki is re-imported -->
