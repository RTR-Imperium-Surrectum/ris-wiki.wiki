# Sulphur Industry

[← all buildings](/Tarnholm/ris-wiki/wiki/buildings) · [wiki index](/Tarnholm/ris-wiki/wiki/README)

3 levels, each replacing the one before it — you upgrade in place rather than building alongside.

**Sulphur Mine (Industry) → Extensive Sulphur Mine (Industry) → Sulphur Fumigant Exports (Industry)**

Pictures are the game's own building art. Where a culture ships none of its own, the game falls back to another culture's, and that is what is shown here.


## Levels at a glance

| | Level | Cost | Build time | Minimum settlement | Upgrades to |
|:-:|---|---:|---:|---|---|
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/roman__sulphur_1.png" alt="" width="56"> | Sulphur Mine (Industry) | 1,200 | 2 | large town | Extensive Sulphur Mine (Industry) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/roman__market.png" alt="" width="56"> | Extensive Sulphur Mine (Industry) | 3,000 | 3 | city | Sulphur Fumigant Exports (Industry) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/roman__forum.png" alt="" width="56"> | Sulphur Fumigant Exports (Industry) | 13,000 | 6 | large city | — |

Costs in denarii, build time in turns.

## Sulphur Mine (Industry)

![Sulphur Mine (Industry)](https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/art/roman__sulphur_1.png)

**Smells horrible, but very usefull.**

Sulphur, the smelly rock of the gods. It stinks, it burns, and it can be a little too “mystical” for comfort.

Miners brave toxic fumes and volcanic lava (the worst job, really) to harvest this magical substance. And once they do, sulphur finds its way into everything from medicines, to fumigants to protect crops from pests. It is even used to ritually cleanse temples, meaning they would literally smell of brimstone.

| | |
|---|---|
| Cost | 1,200 denarii |
| Build time | 2 turns |
| Minimum settlement | large town |
| Upgrades to | Extensive Sulphur Mine (Industry) |

**Requirements** — all of these must hold before this level can be built.

- any faction
- Local Market at Local Barter or above is built here
- the region does not have the hidden resource `nobuild` (`nobuilding`)
- the region has the sulphur resource
- no building tagged `heavy_ind` is built or queued here (`no_other_heavy_ind`)
- Government Building

<details>
<summary>Show the condition as the game files write it</summary>

- `factions { all, } and building_present_min_level market trader and nobuilding and resource sulphur and no_other_heavy_ind and requires_gov`

</details>

**What it does**

- +1 trade income
- +1 farming level
- -1 population growth _(player only)_
- -1 public order (happiness) _(player only)_

<details>
<summary>Show 4 effects that apply only in the circumstances shown</summary>

- +3 taxable income — only when `slave_trade_building_supply`
- Tax bonus is due to local slave trade or factionwide supply — only when `slave_trade_building_supply`
- -1 population growth — only when `not is_player and building_present_min_level sulphur_industry sulphur_1`
- -1 public order (happiness) — only when `not is_player and building_present_min_level sulphur_industry sulphur_1`

</details>

## Extensive Sulphur Mine (Industry)

![Extensive Sulphur Mine (Industry)](https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/art/roman__market.png)

_The game ships no picture of its own for this level and shows the Local Market picture instead._

**Sulphur: Deep Sulphur mine, hell itself for slaves.**

Sulphur: the stinky savior of health and crops. It’s great for keeping pests away, purifying your skin, and ensuring your fields don’t turn into a sad pile of wilted plants.

Scrapping the volcanic vents has long since exhausted all the surface deposits and the miners now have to go down into the hot underworld itself to get to the magical rock.”

| | |
|---|---|
| Cost | 3,000 denarii |
| Build time | 3 turns |
| Minimum settlement | city |
| Upgrades to | Sulphur Fumigant Exports (Industry) |

**Requirements** — all of these must hold before this level can be built.

- your faction is one of 14 factions, listed in the condition below (`advanced_crafts_factions`)
- Local Market at Local Market or above is built here
- the region does not have the hidden resource `nobuild` (`nobuilding`)
- the region has the sulphur resource
- Government Building

<details>
<summary>Show the condition as the game files write it</summary>

- `advanced_crafts_factions and building_present_min_level market market and nobuilding and resource sulphur and requires_gov`

</details>

**What it does**

- +1 trade income
- +2 farming level
- -1 population growth _(player only)_
- -1 public order (happiness) _(player only)_

<details>
<summary>Show 4 effects that apply only in the circumstances shown</summary>

- +8 taxable income — only when `slave_trade_building_supply`
- Tax bonus is due to local slave trade or factionwide supply — only when `slave_trade_building_supply`
- -1 population growth — only when `not is_player and building_present_min_level sulphur_industry sulphur_1`
- -1 public order (happiness) — only when `not is_player and building_present_min_level sulphur_industry sulphur_1`

</details>

## Sulphur Fumigant Exports (Industry)

![Sulphur Fumigant Exports (Industry)](https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/art/roman__forum.png)

_The game ships no picture of its own for this level and shows the Forum picture instead._

**A site that supplies the empire with Sulphur for its crops.**

This region is the sulphur supplier of the empire, making sure everyone who can afford it can benefit from its magic. On the great estates and on the farms of the more learned farmers the use of fumigants to protoct the crops from pests is rapidly catching on and experiments are being run on using sulphur to enrich the soil itself.

Meanwhile the miners here, many of them children and the enslaved, breathe poisonous fumes and dig into active volcanoes to make this all possible. Still, the land prospers, and that’s what matters, right?

| | |
|---|---|
| Cost | 13,000 denarii |
| Build time | 6 turns |
| Minimum settlement | large city |

**Requirements** — all of these must hold before this level can be built.

- your faction is one of 14 factions, listed in the condition below (`advanced_crafts_factions`)
- Local Market at Forum or above is built here
- the region does not have the hidden resource `nobuild` (`nobuilding`)
- the region has the sulphur resource
- anywhere in your empire does not have the hidden resource `sulphur_supply_built` (`not_sulphur_supply_built`)
- Direct Rule or Homeland

<details>
<summary>Show the condition as the game files write it</summary>

- `advanced_crafts_factions and building_present_min_level market forum and nobuilding and resource sulphur and not_sulphur_supply_built and direct_govs`

</details>

**What it does**

- +2 trade income
- +2 farming level
- -2 population growth _(player only)_
- -2 public order (happiness) _(player only)_
- (Faction) Crop farms (tier 3-5) gain +1 farming (income & growth) (does not stack with local grain or sulphur)

<details>
<summary>Show 4 effects that apply only in the circumstances shown</summary>

- +10 taxable income — only when `slave_trade_building_supply`
- Tax bonus is due to local slave trade or factionwide supply — only when `slave_trade_building_supply`
- -2 population growth — only when `not is_player and building_present_min_level sulphur_industry sulphur_1`
- -1 public order (happiness) — only when `not is_player and building_present_min_level sulphur_industry sulphur_1`

</details>


<details>
<summary>What the shorthands in those conditions stand for (7)</summary>

These are the mod's own, quoted from the game files unchanged.

| Shorthand | Stands for |
|---|---|
| `advanced_crafts_factions` | `factions { carthaginian, eastern, anatolian, egyptian, iranian, indian, greek, w_hellenistic, e_hellenistic, roman, ethiopian, arab, libyan, iberian, }` |
| `direct_govs` | `building_present governmentC or building_present governmentD` |
| `no_other_heavy_ind` | `no_building_tagged heavy_ind queued` |
| `nobuilding` | `not hidden_resource nobuild` |
| `not_sulphur_supply_built` | `not hidden_resource sulphur_supply_built factionwide` |
| `requires_gov` | `building_present governmentA or building_present governmentB or building_present governmentC or building_present governmentD or not is_player` |
| `slave_trade_building_supply` | `resource slave_trade or hidden_resource slave_supply_built factionwide` |

</details>

<!-- TEAM-NOTES -- everything below this line is kept when the wiki is re-imported -->
