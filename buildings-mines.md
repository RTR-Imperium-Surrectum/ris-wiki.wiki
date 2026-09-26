# Mines

[← all buildings](/Tarnholm/ris-wiki/wiki/buildings) · [wiki index](/Tarnholm/ris-wiki/wiki/README)

2 levels, each replacing the one before it — you upgrade in place rather than building alongside.

**Mines (Industry) → Deep Mining Complex (Industry)**



## Levels at a glance

| | Level | Cost | Build time | Minimum settlement | Upgrades to |
|:-:|---|---:|---:|---|---|
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/roman__mines.png" alt="" width="56"> | Mines (Industry) | 5,000 | 4 | large town | Deep Mining Complex (Industry) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/roman__mines_1.png" alt="" width="56"> | Deep Mining Complex (Industry) | 12,000 | 8 | city | — |

Costs in denarii, build time in turns.

## Mines (Industry)

![Mines (Industry)](https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/art/roman__mines.png)

**Mines are needed to exploit the natural wealth of a province, although the dangerous underground work costs the lives of many slaves.**

A blessing for those who reap the riches of the Earth, and for those who tax the reapers! Mines are needed to exploit the natural wealth of a province, although the dangerous underground work costs the lives of many slaves.

Most mines are not very deep, as they are dug by back-breaking labour and follow the richest seams of ore into hillsides (drift mining), rather than having vertical mine shafts.

Note on the effects

The mining value of these Mines is 15 in provinces with gold, 12 in provinces with silver (and no gold), and 9 elsewhere. Due to a modding limitation the value shown under the effects does not reflect the actual profit of this building, which also depends on what minable resources are present and in what quantities.

Tip: To see the actual profit put this building in the building queue (and only that one) and look at the 'Settlement income' tab to see the true effect highlighted in green.

_Wording varies by culture: 4 versions of this description exist in the game files._

| | |
|---|---|
| Cost | 5,000 denarii |
| Build time | 4 turns |
| Minimum settlement | large town |
| Upgrades to | Deep Mining Complex (Industry) |

**Requirements** — all of these must hold before this level can be built.

- any faction
- the region does not have the hidden resource `nobuild` (`nobuilding`)
- Government Building
- no building tagged `heavy_ind` is built or queued here (`no_other_heavy_ind`)
- the region has the gold resource — or — the region has the silver resource — or — the region has the iron resource — or — the region has the copper resource — or — the region has the lead resource — or — the region has the tin resource — or — the region has the coal resource

<details>
<summary>Show the condition as the game files write it (the player's part)</summary>

- `factions { all, } and nobuilding and requires_gov and no_other_heavy_ind and resource gold or resource silver or resource iron or resource copper or resource lead or resource tin or resource coal`

</details>

**What it does**

> **"True income is below \| IGNORE:" on the building card.** The number the game prints after that label is this level's mining value (listed below as *mining income*, or as a *mine resource* bonus added to the mine's), and it is a multiplier, not money. Each turn the settlement earns 5 × that value × the worth of the region's minerals (each mineral's trade value times how much of it the region holds). The mod labels the raw number IGNORE because the money you actually get is written out on the card lines underneath it: *Mining income from …: +N per turn*.

- -2 public order (happiness)
- -1 population growth

<details>
<summary>Show 63 effects that apply only in the circumstances shown</summary>

- mining income 15 — only when `resource gold`
- mining income 12 — only when `resource silver and not resource gold`
- mining income 9 — only when `not resource silver and not resource gold`
- mine resource -15 — only when `resource gold and no_other_government`
- mine resource -12 — only when `resource silver and not resource gold and no_other_government`
- mine resource -9 — only when `not resource silver and not resource gold and no_other_government`
- +4 taxable income — only when `slave_trade_building_supply`
- Mining income from coal: +75 per turn — only when `resource coal and hidden_resource qty_coal_1 and resource gold`
- Mining income from copper: +150 per turn — only when `resource copper and hidden_resource qty_copper_1 and resource gold`
- Mining income from copper: +300 per turn — only when `resource copper and hidden_resource qty_copper_2 and resource gold`
- Mining income from copper: +450 per turn — only when `resource copper and hidden_resource qty_copper_3 and resource gold`
- Mining income from gold: +225 per turn — only when `resource gold and hidden_resource qty_gold_1 and resource gold`
- Mining income from gold: +450 per turn — only when `resource gold and hidden_resource qty_gold_2 and resource gold`
- Mining income from gold: +675 per turn — only when `resource gold and hidden_resource qty_gold_3 and resource gold`
- Mining income from gold: +900 per turn — only when `resource gold and hidden_resource qty_gold_4 and resource gold`
- Mining income from iron: +75 per turn — only when `resource iron and hidden_resource qty_iron_1 and resource gold`
- Mining income from iron: +150 per turn — only when `resource iron and hidden_resource qty_iron_2 and resource gold`
- Mining income from iron: +300 per turn — only when `resource iron and hidden_resource qty_iron_4 and resource gold`
- Mining income from iron: +375 per turn — only when `resource iron and hidden_resource qty_iron_5 and resource gold`
- Mining income from lead: +75 per turn — only when `resource lead and hidden_resource qty_lead_1 and resource gold`
- Mining income from lead: +150 per turn — only when `resource lead and hidden_resource qty_lead_2 and resource gold`
- Mining income from lead: +225 per turn — only when `resource lead and hidden_resource qty_lead_3 and resource gold`
- Mining income from silver: +225 per turn — only when `resource silver and hidden_resource qty_silver_1 and resource gold`
- Mining income from silver: +450 per turn — only when `resource silver and hidden_resource qty_silver_2 and resource gold`
- Mining income from silver: +900 per turn — only when `resource silver and hidden_resource qty_silver_4 and resource gold`
- Mining income from tin: +150 per turn — only when `resource tin and hidden_resource qty_tin_1 and resource gold`
- Mining income from tin: +300 per turn — only when `resource tin and hidden_resource qty_tin_2 and resource gold`
- Mining income from tin: +450 per turn — only when `resource tin and hidden_resource qty_tin_3 and resource gold`
- Mining income from coal: +45 per turn — only when `resource coal and hidden_resource qty_coal_1 and not resource silver and not resource gold`
- Mining income from coal: +90 per turn — only when `resource coal and hidden_resource qty_coal_2 and not resource silver and not resource gold`
- Mining income from copper: +90 per turn — only when `resource copper and hidden_resource qty_copper_1 and not resource silver and not resource gold`
- Mining income from copper: +180 per turn — only when `resource copper and hidden_resource qty_copper_2 and not resource silver and not resource gold`
- Mining income from copper: +270 per turn — only when `resource copper and hidden_resource qty_copper_3 and not resource silver and not resource gold`
- Mining income from copper: +360 per turn — only when `resource copper and hidden_resource qty_copper_4 and not resource silver and not resource gold`
- Mining income from copper: +450 per turn — only when `resource copper and hidden_resource qty_copper_5 and not resource silver and not resource gold`
- Mining income from iron: +45 per turn — only when `resource iron and hidden_resource qty_iron_1 and not resource silver and not resource gold`
- Mining income from iron: +90 per turn — only when `resource iron and hidden_resource qty_iron_2 and not resource silver and not resource gold`
- Mining income from iron: +135 per turn — only when `resource iron and hidden_resource qty_iron_3 and not resource silver and not resource gold`
- Mining income from iron: +180 per turn — only when `resource iron and hidden_resource qty_iron_4 and not resource silver and not resource gold`
- Mining income from lead: +45 per turn — only when `resource lead and hidden_resource qty_lead_1 and not resource silver and not resource gold`
- Mining income from lead: +90 per turn — only when `resource lead and hidden_resource qty_lead_2 and not resource silver and not resource gold`
- Mining income from lead: +135 per turn — only when `resource lead and hidden_resource qty_lead_3 and not resource silver and not resource gold`
- Mining income from tin: +90 per turn — only when `resource tin and hidden_resource qty_tin_1 and not resource silver and not resource gold`
- Mining income from tin: +180 per turn — only when `resource tin and hidden_resource qty_tin_2 and not resource silver and not resource gold`
- Mining income from tin: +270 per turn — only when `resource tin and hidden_resource qty_tin_3 and not resource silver and not resource gold`
- Mining income from tin: +450 per turn — only when `resource tin and hidden_resource qty_tin_5 and not resource silver and not resource gold`
- Mining income from coal: +60 per turn — only when `resource coal and hidden_resource qty_coal_1 and resource silver and not resource gold`
- Mining income from coal: +120 per turn — only when `resource coal and hidden_resource qty_coal_2 and resource silver and not resource gold`
- Mining income from copper: +120 per turn — only when `resource copper and hidden_resource qty_copper_1 and resource silver and not resource gold`
- Mining income from copper: +240 per turn — only when `resource copper and hidden_resource qty_copper_2 and resource silver and not resource gold`
- Mining income from copper: +480 per turn — only when `resource copper and hidden_resource qty_copper_4 and resource silver and not resource gold`
- Mining income from iron: +120 per turn — only when `resource iron and hidden_resource qty_iron_2 and resource silver and not resource gold`
- Mining income from iron: +180 per turn — only when `resource iron and hidden_resource qty_iron_3 and resource silver and not resource gold`
- Mining income from lead: +60 per turn — only when `resource lead and hidden_resource qty_lead_1 and resource silver and not resource gold`
- Mining income from lead: +120 per turn — only when `resource lead and hidden_resource qty_lead_2 and resource silver and not resource gold`
- Mining income from lead: +180 per turn — only when `resource lead and hidden_resource qty_lead_3 and resource silver and not resource gold`
- Mining income from silver: +180 per turn — only when `resource silver and hidden_resource qty_silver_1 and resource silver and not resource gold`
- Mining income from silver: +360 per turn — only when `resource silver and hidden_resource qty_silver_2 and resource silver and not resource gold`
- Mining income from silver: +540 per turn — only when `resource silver and hidden_resource qty_silver_3 and resource silver and not resource gold`
- Mining income from tin: +120 per turn — only when `resource tin and hidden_resource qty_tin_1 and resource silver and not resource gold`
- Mining income from tin: +240 per turn — only when `resource tin and hidden_resource qty_tin_2 and resource silver and not resource gold`
- Mining income from tin: +360 per turn — only when `resource tin and hidden_resource qty_tin_3 and resource silver and not resource gold`
- Tax bonus is due to local slave trade or factionwide supply — only when `slave_trade_building_supply`

</details>

## Deep Mining Complex (Industry)

![Deep Mining Complex (Industry)](https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/art/roman__mines_1.png)

These deeper Mines exploit the wealth of a region more efficiently, allowing seams of ore to be dug out even below the water table.

In addition to the miners, teams of slaves are used to lift water out of the workings using treadmill-powered waterwheels. Working in a mine like this is usually a deferred death sentence.

The wealth extracted by these mines is more than enough to make a handsome profit and pay for a constant influx of new slave labourers.

Note on the effects

The mining value of the Deep Mining Complex is 25 in provinces with gold, 20 in provinces with silver (and no gold), and 15 elsewhere. Due to a modding limitation the value shown under the effects does not reflect the actual profit of this building, which also depends on what minable resources are present and in what quantities.

Tip: To see the actual profit put this building in the building queue (and only that one) and look at the 'Settlement income' tab to see the true effect highlighted in green.

_Wording varies by culture: 3 versions of this description exist in the game files._

| | |
|---|---|
| Cost | 12,000 denarii |
| Build time | 8 turns |
| Minimum settlement | city |

**Requirements** — all of these must hold before this level can be built.

- any faction
- the region does not have the hidden resource `nobuild` (`nobuilding`)
- Government Building
- no building tagged `heavy_ind` is built or queued here (`no_other_heavy_ind`)
- the region has the gold resource — or — the region has the silver resource — or — the region has the iron resource — or — the region has the copper resource — or — the region has the lead resource — or — the region has the tin resource — or — the region has the coal resource

<details>
<summary>Show the condition as the game files write it (the player's part)</summary>

- `factions { all, } and nobuilding and requires_gov and no_other_heavy_ind and resource gold or resource silver or resource iron or resource copper or resource lead or resource tin or resource coal`

</details>

**What it does**

> **"True income is below \| IGNORE:" on the building card.** The number the game prints after that label is this level's mining value (listed below as *mining income*, or as a *mine resource* bonus added to the mine's), and it is a multiplier, not money. Each turn the settlement earns 5 × that value × the worth of the region's minerals (each mineral's trade value times how much of it the region holds). The mod labels the raw number IGNORE because the money you actually get is written out on the card lines underneath it: *Mining income from …: +N per turn*.

- -4 public order (happiness)
- -2 population growth

<details>
<summary>Show 63 effects that apply only in the circumstances shown</summary>

- mining income 25 — only when `resource gold`
- mining income 20 — only when `resource silver and not resource gold`
- mining income 15 — only when `not resource silver and not resource gold`
- mine resource -25 — only when `resource gold and no_other_government`
- mine resource -20 — only when `resource silver and not resource gold and no_other_government`
- mine resource -15 — only when `not resource silver and not resource gold and no_other_government`
- +8 taxable income — only when `slave_trade_building_supply`
- Mining income from coal: +125 per turn — only when `resource coal and hidden_resource qty_coal_1 and resource gold`
- Mining income from copper: +250 per turn — only when `resource copper and hidden_resource qty_copper_1 and resource gold`
- Mining income from copper: +500 per turn — only when `resource copper and hidden_resource qty_copper_2 and resource gold`
- Mining income from copper: +750 per turn — only when `resource copper and hidden_resource qty_copper_3 and resource gold`
- Mining income from gold: +375 per turn — only when `resource gold and hidden_resource qty_gold_1 and resource gold`
- Mining income from gold: +750 per turn — only when `resource gold and hidden_resource qty_gold_2 and resource gold`
- Mining income from gold: +1125 per turn — only when `resource gold and hidden_resource qty_gold_3 and resource gold`
- Mining income from gold: +1500 per turn — only when `resource gold and hidden_resource qty_gold_4 and resource gold`
- Mining income from iron: +125 per turn — only when `resource iron and hidden_resource qty_iron_1 and resource gold`
- Mining income from iron: +250 per turn — only when `resource iron and hidden_resource qty_iron_2 and resource gold`
- Mining income from iron: +500 per turn — only when `resource iron and hidden_resource qty_iron_4 and resource gold`
- Mining income from iron: +625 per turn — only when `resource iron and hidden_resource qty_iron_5 and resource gold`
- Mining income from lead: +125 per turn — only when `resource lead and hidden_resource qty_lead_1 and resource gold`
- Mining income from lead: +250 per turn — only when `resource lead and hidden_resource qty_lead_2 and resource gold`
- Mining income from lead: +375 per turn — only when `resource lead and hidden_resource qty_lead_3 and resource gold`
- Mining income from silver: +375 per turn — only when `resource silver and hidden_resource qty_silver_1 and resource gold`
- Mining income from silver: +750 per turn — only when `resource silver and hidden_resource qty_silver_2 and resource gold`
- Mining income from silver: +1500 per turn — only when `resource silver and hidden_resource qty_silver_4 and resource gold`
- Mining income from tin: +250 per turn — only when `resource tin and hidden_resource qty_tin_1 and resource gold`
- Mining income from tin: +500 per turn — only when `resource tin and hidden_resource qty_tin_2 and resource gold`
- Mining income from tin: +750 per turn — only when `resource tin and hidden_resource qty_tin_3 and resource gold`
- Mining income from coal: +75 per turn — only when `resource coal and hidden_resource qty_coal_1 and not resource silver and not resource gold`
- Mining income from coal: +150 per turn — only when `resource coal and hidden_resource qty_coal_2 and not resource silver and not resource gold`
- Mining income from copper: +150 per turn — only when `resource copper and hidden_resource qty_copper_1 and not resource silver and not resource gold`
- Mining income from copper: +300 per turn — only when `resource copper and hidden_resource qty_copper_2 and not resource silver and not resource gold`
- Mining income from copper: +450 per turn — only when `resource copper and hidden_resource qty_copper_3 and not resource silver and not resource gold`
- Mining income from copper: +600 per turn — only when `resource copper and hidden_resource qty_copper_4 and not resource silver and not resource gold`
- Mining income from copper: +750 per turn — only when `resource copper and hidden_resource qty_copper_5 and not resource silver and not resource gold`
- Mining income from iron: +75 per turn — only when `resource iron and hidden_resource qty_iron_1 and not resource silver and not resource gold`
- Mining income from iron: +150 per turn — only when `resource iron and hidden_resource qty_iron_2 and not resource silver and not resource gold`
- Mining income from iron: +225 per turn — only when `resource iron and hidden_resource qty_iron_3 and not resource silver and not resource gold`
- Mining income from iron: +300 per turn — only when `resource iron and hidden_resource qty_iron_4 and not resource silver and not resource gold`
- Mining income from lead: +75 per turn — only when `resource lead and hidden_resource qty_lead_1 and not resource silver and not resource gold`
- Mining income from lead: +150 per turn — only when `resource lead and hidden_resource qty_lead_2 and not resource silver and not resource gold`
- Mining income from lead: +225 per turn — only when `resource lead and hidden_resource qty_lead_3 and not resource silver and not resource gold`
- Mining income from tin: +150 per turn — only when `resource tin and hidden_resource qty_tin_1 and not resource silver and not resource gold`
- Mining income from tin: +300 per turn — only when `resource tin and hidden_resource qty_tin_2 and not resource silver and not resource gold`
- Mining income from tin: +450 per turn — only when `resource tin and hidden_resource qty_tin_3 and not resource silver and not resource gold`
- Mining income from tin: +750 per turn — only when `resource tin and hidden_resource qty_tin_5 and not resource silver and not resource gold`
- Mining income from coal: +100 per turn — only when `resource coal and hidden_resource qty_coal_1 and resource silver and not resource gold`
- Mining income from coal: +200 per turn — only when `resource coal and hidden_resource qty_coal_2 and resource silver and not resource gold`
- Mining income from copper: +200 per turn — only when `resource copper and hidden_resource qty_copper_1 and resource silver and not resource gold`
- Mining income from copper: +400 per turn — only when `resource copper and hidden_resource qty_copper_2 and resource silver and not resource gold`
- Mining income from copper: +800 per turn — only when `resource copper and hidden_resource qty_copper_4 and resource silver and not resource gold`
- Mining income from iron: +200 per turn — only when `resource iron and hidden_resource qty_iron_2 and resource silver and not resource gold`
- Mining income from iron: +300 per turn — only when `resource iron and hidden_resource qty_iron_3 and resource silver and not resource gold`
- Mining income from lead: +100 per turn — only when `resource lead and hidden_resource qty_lead_1 and resource silver and not resource gold`
- Mining income from lead: +200 per turn — only when `resource lead and hidden_resource qty_lead_2 and resource silver and not resource gold`
- Mining income from lead: +300 per turn — only when `resource lead and hidden_resource qty_lead_3 and resource silver and not resource gold`
- Mining income from silver: +300 per turn — only when `resource silver and hidden_resource qty_silver_1 and resource silver and not resource gold`
- Mining income from silver: +600 per turn — only when `resource silver and hidden_resource qty_silver_2 and resource silver and not resource gold`
- Mining income from silver: +900 per turn — only when `resource silver and hidden_resource qty_silver_3 and resource silver and not resource gold`
- Mining income from tin: +200 per turn — only when `resource tin and hidden_resource qty_tin_1 and resource silver and not resource gold`
- Mining income from tin: +400 per turn — only when `resource tin and hidden_resource qty_tin_2 and resource silver and not resource gold`
- Mining income from tin: +600 per turn — only when `resource tin and hidden_resource qty_tin_3 and resource silver and not resource gold`
- Tax bonus is due to local slave trade or factionwide supply — only when `slave_trade_building_supply`

</details>


<details>
<summary>What the shorthands in those conditions stand for (5)</summary>

| Shorthand | Stands for |
|---|---|
| `no_other_government` | `no_building_tagged government queued` |
| `no_other_heavy_ind` | `no_building_tagged heavy_ind queued` |
| `nobuilding` | `not hidden_resource nobuild` |
| `requires_gov` | `building_present governmentA or building_present governmentB or building_present governmentC or building_present governmentD` |
| `slave_trade_building_supply` | `resource slave_trade or hidden_resource slave_supply_built factionwide` |

</details>

<!-- TEAM-NOTES -- everything below this line is kept when the wiki is re-imported -->
