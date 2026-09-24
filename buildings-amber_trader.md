# Amber Trader

[← all buildings](/Tarnholm/ris-wiki/wiki/buildings) · [wiki index](/Tarnholm/ris-wiki/wiki/README)

3 levels, each replacing the one before it — you upgrade in place rather than building alongside.

**Amber Collectors (Urban) → Amber Merchants' Exchange (Urban) → Amber Exports (Urban)**

Pictures are the game's own building art. Where a culture ships none of its own, the game falls back to another culture's, and that is what is shown here.


## Levels at a glance

| | Level | Cost | Build time | Minimum settlement | Upgrades to |
|:-:|---|---:|---:|---|---|
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/roman__amber_1.png" alt="" width="56"> | Amber Collectors (Urban) | 2,000 | 3 | large town | Amber Merchants' Exchange (Urban) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/roman__amber_2.png" alt="" width="56"> | Amber Merchants' Exchange (Urban) | 4,000 | 5 | city | Amber Exports (Urban) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/roman__amber_supply.png" alt="" width="56"> | Amber Exports (Urban) | 12,000 | 8 | large city | — |

Costs in denarii, build time in turns.

## Amber Collectors (Urban)

![Amber Collectors (Urban)](https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/art/roman__amber_1.png)

**Where nature's precious resin changes hands, one shiny bead at a time. This modest amber trader has set up shop, dealing in small quantities of this golden treasure.**

They say amber is the tears of the gods, but for us, it’s just a shiny business.

This small trader deals in amber, the golden fossilized resin prized for its beauty and mystical properties.

It may be modest in size, but for those seeking protection from evil spirits or a little extra shine in their wardrobe, amber is worth every coin.

The trader knows the worth of each dazzling piece, even if the gods might shed more "tears" in jealousy.

| | |
|---|---|
| Cost | 2,000 denarii |
| Build time | 3 turns |
| Minimum settlement | large town |
| Upgrades to | Amber Merchants' Exchange (Urban) |

**Requirements** — all of these must hold before this level can be built.

- any faction
- Local Market at Local Barter or above is built here
- the region does not have the hidden resource `nobuild` (`nobuilding`)
- the region has the amber resource
- no building tagged `urban_exploits` is built or queued here (`no_other_urban_exploits`)
- Government Building

<details>
<summary>Show the condition as the game files write it</summary>

- `factions { all, } and building_present_min_level market trader and nobuilding and resource amber and no_other_urban_exploits and requires_gov`

</details>

**What it does**

- +2 trade income
- +1 public order (happiness)

## Amber Merchants' Exchange (Urban)

![Amber Merchants' Exchange (Urban)](https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/art/roman__amber_2.png)

**A larger operation, trading amber as prized as gold in far-off markets, bringing in greater quantities of this precious fossilized resin.**

Gold or amber? One can be spent, the other flaunted. You choose.

With expanded trade routes and connections deep into the amber-rich lands of the north, this trader is now handling larger quantities of the prized resin.

Amber amulets, jewelry, and carvings find their way into the homes of the wealthy, and the traders themselves grow richer with each deal.

The gods may weep, but the traders certainly won't.

| | |
|---|---|
| Cost | 4,000 denarii |
| Build time | 5 turns |
| Minimum settlement | city |
| Upgrades to | Amber Exports (Urban) |

**Requirements** — all of these must hold before this level can be built.

- any faction
- Local Market at Local Market or above is built here
- the region does not have the hidden resource `nobuild` (`nobuilding`)
- the region has the amber resource
- Government Building

<details>
<summary>Show the condition as the game files write it</summary>

- `factions { all, } and building_present_min_level market market and nobuilding and resource amber and requires_gov`

</details>

**What it does**

- +3 trade income
- +1 population growth
- +2 public order (happiness)

## Amber Exports (Urban)

![Amber Exports (Urban)](https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/art/roman__amber_supply.png)

**An amber empire that stretches across seas and land, glowing with wealth, enriching the region as the golden resin flows outward.**

The tears of the gods? Or the tears of those who can’t afford it?

With amber demand booming, exports have begun to pour out of the region, bound for the courts of kings and the palaces of the wealthiest, giving a culture conversion bonus in all your settlements.

The amber trade has grown so lucrative that other regions now look on with envy, while the coffers of this land grow fuller with each shipment of golden resin.

| | |
|---|---|
| Cost | 12,000 denarii |
| Build time | 8 turns |
| Minimum settlement | large city |

**Requirements** — all of these must hold before this level can be built.

- any faction
- Local Market at Forum or above is built here
- the region does not have the hidden resource `nobuild` (`nobuilding`)
- the region has the amber resource
- anywhere in your empire does not have the hidden resource `amber_supply_built` (`not_amber_supply_built`)
- Direct Rule or Homeland

<details>
<summary>Show the condition as the game files write it</summary>

- `factions { all, } and building_present_min_level market forum and nobuilding and resource amber and not_amber_supply_built and direct_govs`

</details>

**What it does**

- +4 trade income
- +1 population growth
- +3 public order (happiness)


<details>
<summary>What the shorthands in those conditions stand for (5)</summary>

These are the mod's own, quoted from the game files unchanged.

| Shorthand | Stands for |
|---|---|
| `direct_govs` | `building_present governmentC or building_present governmentD` |
| `no_other_urban_exploits` | `no_building_tagged urban_exploits queued` |
| `nobuilding` | `not hidden_resource nobuild` |
| `not_amber_supply_built` | `not hidden_resource amber_supply_built factionwide` |
| `requires_gov` | `building_present governmentA or building_present governmentB or building_present governmentC or building_present governmentD or not is_player` |

</details>

<!-- TEAM-NOTES -- everything below this line is kept when the wiki is re-imported -->
