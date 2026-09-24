# Incense Trader

[← all buildings](/Tarnholm/ris-wiki/wiki/buildings) · [wiki index](/Tarnholm/ris-wiki/wiki/README)

4 levels, each replacing the one before it — you upgrade in place rather than building alongside.

**Incense Resin Collectors (Urban) → Incense Trader (Urban) → Incense Caravan (Urban) → Incense Exports (Urban)**

Pictures are the game's own building art. Where a culture ships none of its own, the game falls back to another culture's, and that is what is shown here.


## Levels at a glance

| | Level | Cost | Build time | Minimum settlement | Upgrades to |
|:-:|---|---:|---:|---|---|
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/roman__incense_1.png" alt="" width="56"> | Incense Resin Collectors (Urban) | 2,000 | 3 | large town | Incense Trader (Urban) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/roman__incense_2.png" alt="" width="56"> | Incense Trader (Urban) | 5,000 | 5 | city | Incense Caravan (Urban) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/roman__incense_3.png" alt="" width="56"> | Incense Caravan (Urban) | 10,000 | 8 | large city | Incense Exports (Urban) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/roman__incense_supply.png" alt="" width="56"> | Incense Exports (Urban) | 19,000 | 12 | huge city | — |

Costs in denarii, build time in turns.

## Incense Resin Collectors (Urban)

![Incense Resin Collectors (Urban)](https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/art/roman__incense_1.png)

**A modest incense trader has set up shop, enough to perfume a few temples and homes.**

Without incense, how would we speak to the gods? Or cover the smell of those who can't bathe daily?

A modest stall where aromas of distant lands find eager buyers. The trade of incense is a delicate art, one that is appreciated by priests and perfume makers alike.

In this small establishment, exotic scents from distant lands are bartered, with traders making just enough to keep their incense burning… and their noses clear.

Incense not only perfumes the temples but also lines the pockets of those cunning enough to control its flow. Yet, a small operation like this is but a whiff of what could be.

| | |
|---|---|
| Cost | 2,000 denarii |
| Build time | 3 turns |
| Minimum settlement | large town |
| Upgrades to | Incense Trader (Urban) |

**Requirements** — all of these must hold before this level can be built.

- any faction
- Local Market at Local Barter or above is built here
- the region does not have the hidden resource `nobuild` (`nobuilding`)
- the region has the incense resource
- no building tagged `urban_exploits` is built or queued here (`no_other_urban_exploits`)
- Government Building

<details>
<summary>Show the condition as the game files write it</summary>

- `factions { all, } and building_present_min_level market trader and nobuilding and resource incense and no_other_urban_exploits and requires_gov`

</details>

**What it does**

- +2 trade income
- +1 public order (happiness)

## Incense Trader (Urban)

![Incense Trader (Urban)](https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/art/roman__incense_2.png)

**A significant incense trader now fills the streets with exotic scents and heavier purses.**

If the gods desire more incense, who are we to deny them? And if we profit in the process, so be it.

A hub for the finest incense, where the scent of profits fills the air. As trade expands, so does the aroma!

This larger incense trading operation has secured more trade routes and now moves vast quantities of the sacred scent, perfuming the wealthier homes and grander temples of the city.

The city smells sweeter, and the coin purse heavier, but with great aroma comes greater taxes.

| | |
|---|---|
| Cost | 5,000 denarii |
| Build time | 5 turns |
| Minimum settlement | city |
| Upgrades to | Incense Caravan (Urban) |

**Requirements** — all of these must hold before this level can be built.

- any faction
- Local Market at Local Market or above is built here
- the region does not have the hidden resource `nobuild` (`nobuilding`)
- the region has the incense resource
- Government Building

<details>
<summary>Show the condition as the game files write it</summary>

- `factions { all, } and building_present_min_level market market and nobuilding and resource incense and requires_gov`

</details>

**What it does**

- +3 trade income
- +1 population growth
- +2 public order (happiness)

## Incense Caravan (Urban)

![Incense Caravan (Urban)](https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/art/roman__incense_3.png)

**A large-scale incense trading hub now thrives, perfuming both temples and pockets with vast profits.**

They say wealth smells sweet, but this is absurd.

The incense trade has exploded in this region, with a vast network of traders and suppliers now funneling the finest fragrances from distant lands into every corner of the city. Nobles and priests alike clamor for the best, while traders revel in the wealth that flows as steadily as the incense smoke.

The sheer scale of this operation may turn heads, just try not to sneeze.

| | |
|---|---|
| Cost | 10,000 denarii |
| Build time | 8 turns |
| Minimum settlement | large city |
| Upgrades to | Incense Exports (Urban) |

**Requirements** — all of these must hold before this level can be built.

- any faction
- Local Market at Forum or above is built here
- the region does not have the hidden resource `nobuild` (`nobuilding`)
- the region has the incense resource
- Government Building

<details>
<summary>Show the condition as the game files write it</summary>

- `factions { all, } and building_present_min_level market forum and nobuilding and resource incense and requires_gov`

</details>

**What it does**

- +4 trade income
- +2 population growth
- +3 public order (happiness)

## Incense Exports (Urban)

![Incense Exports (Urban)](https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/art/roman__incense_supply.png)

**Incense is now being exported far and wide, enriching the region with each fragrant shipment.**

Gold for scent? A fair exchange!

The incense trade has grown beyond local needs, and now the finest resins and aromatic goods are being exported across the Mediterranean, giving a happiness bonus in all your settlements.

The wealth flows in as fast as the incense flows out, making the region rich on the fragrance that perfumes the palaces and temples of distant lands.

This has become the land where incense travels far and wide, filling foreign lands with sacred smoke.

| | |
|---|---|
| Cost | 19,000 denarii |
| Build time | 12 turns |
| Minimum settlement | huge city |

**Requirements** — all of these must hold before this level can be built.

- any faction
- Local Market at Large Forum or above is built here
- the region does not have the hidden resource `nobuild` (`nobuilding`)
- the region has the incense resource
- anywhere in your empire does not have the hidden resource `incense_supply_built` (`not_incense_supply_built`)
- Direct Rule or Homeland

<details>
<summary>Show the condition as the game files write it</summary>

- `factions { all, } and building_present_min_level market great_forum and nobuilding and resource incense and not_incense_supply_built and direct_govs`

</details>

**What it does**

- +5 trade income
- +2 population growth
- +4 public order (happiness)


<details>
<summary>What the shorthands in those conditions stand for (5)</summary>

These are the mod's own, quoted from the game files unchanged.

| Shorthand | Stands for |
|---|---|
| `direct_govs` | `building_present governmentC or building_present governmentD` |
| `no_other_urban_exploits` | `no_building_tagged urban_exploits queued` |
| `nobuilding` | `not hidden_resource nobuild` |
| `not_incense_supply_built` | `not hidden_resource incense_supply_built factionwide` |
| `requires_gov` | `building_present governmentA or building_present governmentB or building_present governmentC or building_present governmentD or not is_player` |

</details>

<!-- TEAM-NOTES -- everything below this line is kept when the wiki is re-imported -->
