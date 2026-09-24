# Agroforestry

[← all buildings](/Tarnholm/ris-wiki/wiki/buildings) · [wiki index](/Tarnholm/ris-wiki/wiki/README)

2 levels, each replacing the one before it — you upgrade in place rather than building alongside.

**Orchards (Rural) → Fruit Dryer (Rural)**

Pictures are the game's own building art. Where a culture ships none of its own, the game falls back to another culture's, and that is what is shown here.


## Levels at a glance

| | Level | Cost | Build time | Minimum settlement | Upgrades to |
|:-:|---|---:|---:|---|---|
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/roman__agroforestry_1.png" alt="" width="56"> | Orchards (Rural) | 1,000 | 3 | town | Fruit Dryer (Rural) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/roman__agroforestry_2.png" alt="" width="56"> | Fruit Dryer (Rural) | 4,500 | 5 | large town | — |

Costs in denarii, build time in turns.

## Orchards (Rural)

![Orchards (Rural)](https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/art/roman__agroforestry_1.png)

**Orchards of offerings, snacks, and maybe a little profit.**

These orchards yield a rich harvest of figs, apples, olives, and other fruits that make gods and mortals alike thankful (and slightly sticky).

Farmers tend to the trees with care, knowing that each apple might end up as an offering at the temple or as the main course of a family feast.

In good years, surplus fruit is sold, turning nature’s bounty into jingly coin.

| | |
|---|---|
| Cost | 1,000 denarii |
| Build time | 3 turns |
| Minimum settlement | town |
| Upgrades to | Fruit Dryer (Rural) |

**Requirements** — all of these must hold before this level can be built.

- any faction
- the region does not have the hidden resource `nobuild` (`nobuilding`)
- the region has the fruits resource
- no building tagged `rural_exploits` is built or queued here (`no_other_rural_exploits`)
- Government Building

<details>
<summary>Show the condition as the game files write it</summary>

- `factions { all, } and nobuilding and resource fruits and no_other_rural_exploits and requires_gov`

</details>

**What it does**

- +1 population health

## Fruit Dryer (Rural)

![Fruit Dryer (Rural)](https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/art/roman__agroforestry_2.png)

**Drying fruit for road trips, winters, and long speeches.**

Here, the fruit dryer extends the lifespan of figs, dates, and other fruity treats, ensuring the taste of summer lasts long after the harvest.

These dried fruits serve soldiers, travelers, and winter hoarders who find joy in a touch of sweetness during the colder months, or when the bread starts tasting like straw.

| | |
|---|---|
| Cost | 4,500 denarii |
| Build time | 5 turns |
| Minimum settlement | large town |

**Requirements** — all of these must hold before this level can be built.

- any faction
- the region does not have the hidden resource `nobuild` (`nobuilding`)
- the region has the fruits resource
- Government Building

<details>
<summary>Show the condition as the game files write it</summary>

- `factions { all, } and nobuilding and resource fruits and requires_gov`

</details>

**What it does**

- +1 farming level
- +1 population health
- +1 trade income


<details>
<summary>What the shorthands in those conditions stand for (3)</summary>

These are the mod's own, quoted from the game files unchanged.

| Shorthand | Stands for |
|---|---|
| `no_other_rural_exploits` | `no_building_tagged rural_exploits queued` |
| `nobuilding` | `not hidden_resource nobuild` |
| `requires_gov` | `building_present governmentA or building_present governmentB or building_present governmentC or building_present governmentD or not is_player` |

</details>

<!-- TEAM-NOTES -- everything below this line is kept when the wiki is re-imported -->
