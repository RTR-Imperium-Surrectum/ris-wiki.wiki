# Stone Quarry (Industry) chain

[← all buildings](/Tarnholm/ris-wiki/wiki/buildings) · [wiki index](/Tarnholm/ris-wiki/wiki/README)

3 levels, each replacing the one before it — you upgrade in place rather than building alongside.

**Stone Quarry (Industry) → Stone Cutter (Industry) → Stone Exports (Industry)**

Pictures are the game's own building art. Where a culture ships none of its own, the game falls back to another culture's, and that is what is shown here.


## Levels at a glance

| | Level | Cost | Build time | Minimum settlement | Upgrades to |
|:-:|---|---:|---:|---|---|
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/roman__stone_1.png" alt="" width="28"> | Stone Quarry (Industry) | 800 | 2 | town | Stone Cutter (Industry) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/roman__stone_2.png" alt="" width="28"> | Stone Cutter (Industry) | 1,600 | 4 | large town | Stone Exports (Industry) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/roman__stone_supply.png" alt="" width="28"> | Stone Exports (Industry) | 9,600 | 8 | city | — |

Costs in denarii, build time in turns.

## Stone Quarry (Industry)

![Stone Quarry (Industry)](https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/art/roman__stone_1.png)

**Where the earth’s bones are slowly chipped away, one stone at a time, this modest stone pit, provides materials for the local building projects.**

When the land gives you stones, build a monument... or at least a wall.

This small pit is where the earth’s bones are unearthed one chip at a time, providing the blocks and slabs that give shape to civilization itself. Here, rugged workers break the back of mountains to meet the city’s unending demand for stone.

From defensive walls to statues of pompous governors, stone is always in demand, and while it may be slow, dusty work, the stones quarried here are the seeds from which greatness grows.

Strategy

The construction bonus to walls only applies to tier 2 minor (stone) walls and above.

| | |
|---|---|
| Cost | 800 denarii |
| Build time | 2 turns |
| Minimum settlement | town |
| Upgrades to | Stone Cutter (Industry) |

**What it does**

- construction cost bonus military +5
- construction time bonus other +15
- construction cost bonus other +5
- -1 public order (happiness) _(player only)_

<details>
<summary>Show 5 effects that apply only in the circumstances shown</summary>

- construction time bonus defensive +15 — only when `building_present_min_level defenses wooden_pallisade`
- construction cost bonus defensive +10 — only when `building_present_min_level defenses wooden_pallisade`
- +2 taxable income — only when `not slave_trade_building_supply`
- +4 taxable income — only when `slave_trade_building_supply`
- -1 public order (happiness) — only when `not is_player and building_present_min_level stone_quarry stone_1`

</details>

## Stone Cutter (Industry)

![Stone Cutter (Industry)](https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/art/roman__stone_2.png)

**A significant stone quarry, supplying large amounts of building material for regional projects.**

Where mountains turn into monuments and walls rise from rubble.

This larger quarry has expanded its operations, now supplying enough stone to fuel construction projects across the region.

From roads to towering temples, there’s hardly a structure that doesn’t owe a debt to the mighty pickaxe, for stone is the backbone of civilization, after all, who needs wood when you can have a monument that lasts forever? Or at least, until the next war.

The work is still tough, but here, where rocks become roads and rubble becomes reverence, the workers feel their efforts echo through time.

Strategy

The construction bonus to walls only applies to tier 2 minor (stone) walls and above.

| | |
|---|---|
| Cost | 1,600 denarii |
| Build time | 4 turns |
| Minimum settlement | large town |
| Upgrades to | Stone Exports (Industry) |

**What it does**

- construction cost bonus military +10
- construction time bonus other +20
- construction cost bonus other +15
- -2 public order (happiness) _(player only)_

<details>
<summary>Show 5 effects that apply only in the circumstances shown</summary>

- construction time bonus defensive +25 — only when `building_present_min_level defenses wooden_pallisade`
- construction cost bonus defensive +15 — only when `building_present_min_level defenses wooden_pallisade`
- +4 taxable income — only when `not slave_trade_building_supply`
- +8 taxable income — only when `slave_trade_building_supply`
- -2 public order (happiness) — only when `not is_player and building_present_min_level stone_quarry stone_2`

</details>

## Stone Exports (Industry)

![Stone Exports (Industry)](https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/art/roman__stone_supply.png)

**Send stones far and wide, and watch the world build itself in your image. - Stone is now being exported on a large scale, building the wealth of the region one block at a time.**

Send stones across the sea and let others build their empires, while you count the gold.

The region’s stones are now renowned far and wide, carried by trade caravans and merchant ships to build empires and line your treasury. These stones are desired by all, from local governors hoping to impress the populace to foreign kings eager to build enduring monuments.

Each block sold brings back silver and glory, cementing the region’s reputation as the empire’s cornerstone.

The world may be built on stone, but your wealth is built on each block that leaves these shores. And with every shipment, your coffers grow heavier, like the stones themselves.

Strategy

The construction bonus to walls only applies to tier 2 minor (stone) walls and above.

| | |
|---|---|
| Cost | 9,600 denarii |
| Build time | 8 turns |
| Minimum settlement | city |

**What it does**

- construction cost bonus military +10
- construction time bonus other +30
- construction cost bonus other +15
- +1 trade income
- -3 public order (happiness) _(player only)_

<details>
<summary>Show 5 effects that apply only in the circumstances shown</summary>

- construction time bonus defensive +35 — only when `building_present_min_level defenses wooden_pallisade`
- construction cost bonus defensive +20 — only when `building_present_min_level defenses wooden_pallisade`
- +5 taxable income — only when `not slave_trade_building_supply`
- +10 taxable income — only when `slave_trade_building_supply`
- -3 public order (happiness) — only when `not is_player and building_present_min_level stone_quarry stone_supply`

</details>


<details>
<summary>What the shorthands in those conditions stand for (1)</summary>

These are the mod's own, quoted from the game files unchanged.

| Shorthand | Stands for |
|---|---|
| `slave_trade_building_supply` | `resource slave_trade or hidden_resource slave_supply_built factionwide` |

</details>

---

<!-- TEAM-NOTES -- everything below this line is kept when the wiki is re-imported -->

## Team notes

*Nothing yet. Click **Edit** above and write below the line -- it will survive the next import.*
