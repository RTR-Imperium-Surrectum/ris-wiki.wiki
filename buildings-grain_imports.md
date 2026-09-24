# Grain Imports

[← all buildings](/Tarnholm/ris-wiki/wiki/buildings) · [wiki index](/Tarnholm/ris-wiki/wiki/README)

3 levels, each replacing the one before it — you upgrade in place rather than building alongside.

**Grain Imports (Food trade) → Large Grain Imports (Food trade) → Grain Import Network (Food trade)**



## Levels at a glance

| | Level | Cost | Build time | Minimum settlement | Upgrades to | Excludes |
|:-:|---|---:|---:|---|---|---|
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/roman__grain.png" alt="" width="56"> | Grain Imports (Food trade) | 2,500 | 1 | town | Large Grain Imports (Food trade) | Small Granary (Food trade) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/roman__grain_1.png" alt="" width="56"> | Large Grain Imports (Food trade) | 5,000 | 1 | large town | Grain Import Network (Food trade) | Small Granary (Food trade) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/roman__grain_2.png" alt="" width="56"> | Grain Import Network (Food trade) | 10,000 | 1 | large city | — | Small Granary (Food trade) |

Costs in denarii, build time in turns.

## Grain Imports (Food trade)

![Grain Imports (Food trade)](https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/art/roman__grain.png)

**Grain imports boost population growth, though the extra mouths don’t do trade any favors.**

To fill their bellies, we must first empty our coffers.

As the city population and prosperity increases, the local farmland alone can no longer keep pace. Thus begins the great trade in grain, as merchants arrive laden with foreign harvests, their ships groaning with sacks of wheat and rye. Of course, they don’t bring such bounty out of charity, each loaf costs dearly, and we also need the infrastructure required to store and distribute the grain.

But when bellies are full, tempers stay cool, and the governor sleeps soundly. Sure, the treasury may weep, but the people rejoice, and for now, peace reigns.

For a few extra coins, even the most rebellious citizen is content to wait in line for his ration.

| | |
|---|---|
| Cost | 2,500 denarii |
| Build time | 1 turn |
| Minimum settlement | town |
| Upgrades to | Large Grain Imports (Food trade) |

**Requirements** — all of these must hold before this level can be built.

- the region does not have the hidden resource `nobuild` (`nobuilding`)
- the settlement is yours
- Direct Rule or Homeland
- anywhere in your empire has the hidden resource `can_build_grain_imports` (`can_import_grain`)
- Small Granary (Food trade) is not built here and not `building_present food_storage queued` (`not_granary`)
- Local Market at Local Barter or above is built here
- Roads or Trading Port or River Port or above

<details>
<summary>Show the condition as the game files write it</summary>

- `nobuilding and is_player and direct_govs and can_import_grain and not_granary and building_present_min_level market trader and any_transport`

</details>

**What it does**

- +2 population growth
- +2 public order (happiness)
- -10 taxable income
- -1 trade income
- Consumes 1 grain supply point from your faction. \nAny faction starts with 1 base grain supply point. \nGrain supply points can be increased by building grain supply chain

<details>
<summary>Show 33 effects that apply only in the circumstances shown</summary>

- Current grain points: 1 — only when `hidden_resource grain_supply_1 factionwide`
- Current grain points: 2 — only when `hidden_resource grain_supply_2 factionwide`
- Current grain points: 3 — only when `hidden_resource grain_supply_3 factionwide`
- Current grain points: 4 — only when `hidden_resource grain_supply_4 factionwide`
- Current grain points: 5 — only when `hidden_resource grain_supply_5 factionwide`
- Current grain points: 6 — only when `hidden_resource grain_supply_6 factionwide`
- Current grain points: 7 — only when `hidden_resource grain_supply_7 factionwide`
- Current grain points: 8 — only when `hidden_resource grain_supply_8 factionwide`
- Current grain points: 9 — only when `hidden_resource grain_supply_9 factionwide`
- Current grain points: 10 — only when `hidden_resource grain_supply_10 factionwide`
- Current grain points: 11 — only when `hidden_resource grain_supply_11 factionwide`
- Current grain points: 12 — only when `hidden_resource grain_supply_12 factionwide`
- Current grain points: 13 — only when `hidden_resource grain_supply_13 factionwide`
- Current grain points: 14 — only when `hidden_resource grain_supply_14 factionwide`
- Current grain points: 15 — only when `hidden_resource grain_supply_15 factionwide`
- Current grain points: 16 (maximum reached) — only when `hidden_resource grain_supply_16 factionwide`
- Of which spent on imports: 0 — only when `hidden_resource grain_imports_0 factionwide`
- Of which spent on imports: 1 — only when `hidden_resource grain_imports_1 factionwide`
- Of which spent on imports: 2 — only when `hidden_resource grain_imports_2 factionwide`
- Of which spent on imports: 3 — only when `hidden_resource grain_imports_3 factionwide`
- Of which spent on imports: 4 — only when `hidden_resource grain_imports_4 factionwide`
- Of which spent on imports: 5 — only when `hidden_resource grain_imports_5 factionwide`
- Of which spent on imports: 6 — only when `hidden_resource grain_imports_6 factionwide`
- Of which spent on imports: 7 — only when `hidden_resource grain_imports_7 factionwide`
- Of which spent on imports: 8 — only when `hidden_resource grain_imports_8 factionwide`
- Of which spent on imports: 9 — only when `hidden_resource grain_imports_9 factionwide`
- Of which spent on imports: 10 — only when `hidden_resource grain_imports_10 factionwide`
- Of which spent on imports: 11 — only when `hidden_resource grain_imports_11 factionwide`
- Of which spent on imports: 12 — only when `hidden_resource grain_imports_12 factionwide`
- Of which spent on imports: 13 — only when `hidden_resource grain_imports_13 factionwide`
- Of which spent on imports: 14 — only when `hidden_resource grain_imports_14 factionwide`
- Of which spent on imports: 15 — only when `hidden_resource grain_imports_15 factionwide`
- Of which spent on imports: 16 (maximum reached) — only when `hidden_resource grain_imports_16 factionwide`

</details>

> **Excludes:** building this rules out Small Granary (Food trade). Choose deliberately — this is not reversible by demolition in every case.

## Large Grain Imports (Food trade)

![Large Grain Imports (Food trade)](https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/art/roman__grain_1.png)

**An expanded grain network increases population growth further, but at the expense of trade income.**

A full stomach today means no riots tomorrow, even if there are less coins in our coffers!

With the city’s hunger for bread ever growing, the grain trade has taken on a life of its own. This is no longer a trickle of sacks but a well-organized river of grain from far-flung fields. Caravans roll in day and night, the markets bustle, and the granaries fill as fast as they empty.

Merchants, sensing the city’s dependence, seem to raise prices with every shipment, yet the alternative, an empty stomach, is too dangerous to contemplate. Perhaps the merchants think they’re running an empire of their own with these prices. Peace has its price, and here it’s paid in grain and gold.

The people may not notice the rising costs, but the city’s leaders certainly do. Nonetheless, the masses stay content, and isn’t that worth every coin?

| | |
|---|---|
| Cost | 5,000 denarii |
| Build time | 1 turn |
| Minimum settlement | large town |
| Upgrades to | Grain Import Network (Food trade) |

**Requirements** — all of these must hold before this level can be built.

- the region does not have the hidden resource `nobuild` (`nobuilding`)
- the settlement is yours
- Direct Rule or Homeland
- anywhere in your empire has the hidden resource `can_build_grain_imports` (`can_import_grain`)
- Small Granary (Food trade) is not built here and not `building_present food_storage queued` (`not_granary`)
- Local Market at Local Market or above is built here
- Paved Roads or Trading Port or River Port or above

<details>
<summary>Show the condition as the game files write it</summary>

- `nobuilding and is_player and direct_govs and can_import_grain and not_granary and building_present_min_level market market and any_transport_2`

</details>

**What it does**

- +4 population growth
- +4 public order (happiness)
- -20 taxable income
- -1 trade income
- Consumes 2 grain supply points from your faction. \nAny faction starts with 1 base grain supply point. \nGrain supply points can be increased by building grain supply chain

<details>
<summary>Show 33 effects that apply only in the circumstances shown</summary>

- Current grain points: 1 — only when `hidden_resource grain_supply_1 factionwide`
- Current grain points: 2 — only when `hidden_resource grain_supply_2 factionwide`
- Current grain points: 3 — only when `hidden_resource grain_supply_3 factionwide`
- Current grain points: 4 — only when `hidden_resource grain_supply_4 factionwide`
- Current grain points: 5 — only when `hidden_resource grain_supply_5 factionwide`
- Current grain points: 6 — only when `hidden_resource grain_supply_6 factionwide`
- Current grain points: 7 — only when `hidden_resource grain_supply_7 factionwide`
- Current grain points: 8 — only when `hidden_resource grain_supply_8 factionwide`
- Current grain points: 9 — only when `hidden_resource grain_supply_9 factionwide`
- Current grain points: 10 — only when `hidden_resource grain_supply_10 factionwide`
- Current grain points: 11 — only when `hidden_resource grain_supply_11 factionwide`
- Current grain points: 12 — only when `hidden_resource grain_supply_12 factionwide`
- Current grain points: 13 — only when `hidden_resource grain_supply_13 factionwide`
- Current grain points: 14 — only when `hidden_resource grain_supply_14 factionwide`
- Current grain points: 15 — only when `hidden_resource grain_supply_15 factionwide`
- Current grain points: 16 (maximum reached) — only when `hidden_resource grain_supply_16 factionwide`
- Of which spent on imports: 0 — only when `hidden_resource grain_imports_0 factionwide`
- Of which spent on imports: 1 — only when `hidden_resource grain_imports_1 factionwide`
- Of which spent on imports: 2 — only when `hidden_resource grain_imports_2 factionwide`
- Of which spent on imports: 3 — only when `hidden_resource grain_imports_3 factionwide`
- Of which spent on imports: 4 — only when `hidden_resource grain_imports_4 factionwide`
- Of which spent on imports: 5 — only when `hidden_resource grain_imports_5 factionwide`
- Of which spent on imports: 6 — only when `hidden_resource grain_imports_6 factionwide`
- Of which spent on imports: 7 — only when `hidden_resource grain_imports_7 factionwide`
- Of which spent on imports: 8 — only when `hidden_resource grain_imports_8 factionwide`
- Of which spent on imports: 9 — only when `hidden_resource grain_imports_9 factionwide`
- Of which spent on imports: 10 — only when `hidden_resource grain_imports_10 factionwide`
- Of which spent on imports: 11 — only when `hidden_resource grain_imports_11 factionwide`
- Of which spent on imports: 12 — only when `hidden_resource grain_imports_12 factionwide`
- Of which spent on imports: 13 — only when `hidden_resource grain_imports_13 factionwide`
- Of which spent on imports: 14 — only when `hidden_resource grain_imports_14 factionwide`
- Of which spent on imports: 15 — only when `hidden_resource grain_imports_15 factionwide`
- Of which spent on imports: 16 (maximum reached) — only when `hidden_resource grain_imports_16 factionwide`

</details>

> **Excludes:** building this rules out Small Granary (Food trade). Choose deliberately — this is not reversible by demolition in every case.

## Grain Import Network (Food trade)

![Grain Import Network (Food trade)](https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/art/roman__grain_2.png)

**Vast grain imports increase the population growth, but trade suffers as food imports dominate resources.**

Nothing says great nation like importing food from a thousand miles away!

This city’s appetite has gotten even greater, and only a vast network of foreign farms can keep it from the specter of hunger. Now, entire fleets are dedicated to importing grain, an impressive logistical might that would make even a Greek philosopher scratch his head in admiration. From Alexandria’s wheat fields to the shores of Sicily, the bounty flows, nourishing every citizen, artisan, and soldier.

It’s almost enough to make one forget the astronomical costs. The coffers may be emptied and trade profits exhausted, but for a city this big, what’s a little expense if it means keeping the peace? Let the merchants smirk, for as long as the ever-hungry masses are fed, our people endures.

| | |
|---|---|
| Cost | 10,000 denarii |
| Build time | 1 turn |
| Minimum settlement | large city |

**Requirements** — all of these must hold before this level can be built.

- the region does not have the hidden resource `nobuild` (`nobuilding`)
- the settlement is yours
- Direct Rule or Homeland
- anywhere in your empire has the hidden resource `can_build_grain_imports` (`can_import_grain`)
- Small Granary (Food trade) is not built here and not `building_present food_storage queued` (`not_granary`)
- Local Market at Local Market or above is built here
- Trading Port or River Port or above

<details>
<summary>Show the condition as the game files write it</summary>

- `nobuilding and is_player and direct_govs and can_import_grain and not_granary and building_present_min_level market market and water_transport`

</details>

**What it does**

- population growth +6 to +8
- happiness +6 to +8
- -20 taxable income
- trade base income -3 to -2
- Consumes 3 grain supply points from your faction. \nAny faction starts with 1 base grain supply point. \nGrain supply points can be increased by building grain supply chain
- Consumes 4 grain supply points from your faction. \nAny faction starts with 1 base grain supply point. \nGrain supply points can be increased by building grain supply chain

<details>
<summary>Show 66 effects that apply only in the circumstances shown</summary>

- Current grain points: 1 — only when `hidden_resource grain_supply_1 factionwide`
- Current grain points: 2 — only when `hidden_resource grain_supply_2 factionwide`
- Current grain points: 3 — only when `hidden_resource grain_supply_3 factionwide`
- Current grain points: 4 — only when `hidden_resource grain_supply_4 factionwide`
- Current grain points: 5 — only when `hidden_resource grain_supply_5 factionwide`
- Current grain points: 6 — only when `hidden_resource grain_supply_6 factionwide`
- Current grain points: 7 — only when `hidden_resource grain_supply_7 factionwide`
- Current grain points: 8 — only when `hidden_resource grain_supply_8 factionwide`
- Current grain points: 9 — only when `hidden_resource grain_supply_9 factionwide`
- Current grain points: 10 — only when `hidden_resource grain_supply_10 factionwide`
- Current grain points: 11 — only when `hidden_resource grain_supply_11 factionwide`
- Current grain points: 12 — only when `hidden_resource grain_supply_12 factionwide`
- Current grain points: 13 — only when `hidden_resource grain_supply_13 factionwide`
- Current grain points: 14 — only when `hidden_resource grain_supply_14 factionwide`
- Current grain points: 15 — only when `hidden_resource grain_supply_15 factionwide`
- Current grain points: 16 (maximum reached) — only when `hidden_resource grain_supply_16 factionwide`
- Of which spent on imports: 0 — only when `hidden_resource grain_imports_0 factionwide`
- Of which spent on imports: 1 — only when `hidden_resource grain_imports_1 factionwide`
- Of which spent on imports: 2 — only when `hidden_resource grain_imports_2 factionwide`
- Of which spent on imports: 3 — only when `hidden_resource grain_imports_3 factionwide`
- Of which spent on imports: 4 — only when `hidden_resource grain_imports_4 factionwide`
- Of which spent on imports: 5 — only when `hidden_resource grain_imports_5 factionwide`
- Of which spent on imports: 6 — only when `hidden_resource grain_imports_6 factionwide`
- Of which spent on imports: 7 — only when `hidden_resource grain_imports_7 factionwide`
- Of which spent on imports: 8 — only when `hidden_resource grain_imports_8 factionwide`
- Of which spent on imports: 9 — only when `hidden_resource grain_imports_9 factionwide`
- Of which spent on imports: 10 — only when `hidden_resource grain_imports_10 factionwide`
- Of which spent on imports: 11 — only when `hidden_resource grain_imports_11 factionwide`
- Of which spent on imports: 12 — only when `hidden_resource grain_imports_12 factionwide`
- Of which spent on imports: 13 — only when `hidden_resource grain_imports_13 factionwide`
- Of which spent on imports: 14 — only when `hidden_resource grain_imports_14 factionwide`
- Of which spent on imports: 15 — only when `hidden_resource grain_imports_15 factionwide`
- Of which spent on imports: 16 (maximum reached) — only when `hidden_resource grain_imports_16 factionwide`
- Current grain points: 1 — only when `hidden_resource grain_supply_1 factionwide`
- Current grain points: 2 — only when `hidden_resource grain_supply_2 factionwide`
- Current grain points: 3 — only when `hidden_resource grain_supply_3 factionwide`
- Current grain points: 4 — only when `hidden_resource grain_supply_4 factionwide`
- Current grain points: 5 — only when `hidden_resource grain_supply_5 factionwide`
- Current grain points: 6 — only when `hidden_resource grain_supply_6 factionwide`
- Current grain points: 7 — only when `hidden_resource grain_supply_7 factionwide`
- Current grain points: 8 — only when `hidden_resource grain_supply_8 factionwide`
- Current grain points: 9 — only when `hidden_resource grain_supply_9 factionwide`
- Current grain points: 10 — only when `hidden_resource grain_supply_10 factionwide`
- Current grain points: 11 — only when `hidden_resource grain_supply_11 factionwide`
- Current grain points: 12 — only when `hidden_resource grain_supply_12 factionwide`
- Current grain points: 13 — only when `hidden_resource grain_supply_13 factionwide`
- Current grain points: 14 — only when `hidden_resource grain_supply_14 factionwide`
- Current grain points: 15 — only when `hidden_resource grain_supply_15 factionwide`
- Current grain points: 16 (maximum reached) — only when `hidden_resource grain_supply_16 factionwide`
- Of which spent on imports: 0 — only when `hidden_resource grain_imports_0 factionwide`
- Of which spent on imports: 1 — only when `hidden_resource grain_imports_1 factionwide`
- Of which spent on imports: 2 — only when `hidden_resource grain_imports_2 factionwide`
- Of which spent on imports: 3 — only when `hidden_resource grain_imports_3 factionwide`
- Of which spent on imports: 4 — only when `hidden_resource grain_imports_4 factionwide`
- Of which spent on imports: 5 — only when `hidden_resource grain_imports_5 factionwide`
- Of which spent on imports: 6 — only when `hidden_resource grain_imports_6 factionwide`
- Of which spent on imports: 7 — only when `hidden_resource grain_imports_7 factionwide`
- Of which spent on imports: 8 — only when `hidden_resource grain_imports_8 factionwide`
- Of which spent on imports: 9 — only when `hidden_resource grain_imports_9 factionwide`
- Of which spent on imports: 10 — only when `hidden_resource grain_imports_10 factionwide`
- Of which spent on imports: 11 — only when `hidden_resource grain_imports_11 factionwide`
- Of which spent on imports: 12 — only when `hidden_resource grain_imports_12 factionwide`
- Of which spent on imports: 13 — only when `hidden_resource grain_imports_13 factionwide`
- Of which spent on imports: 14 — only when `hidden_resource grain_imports_14 factionwide`
- Of which spent on imports: 15 — only when `hidden_resource grain_imports_15 factionwide`
- Of which spent on imports: 16 (maximum reached) — only when `hidden_resource grain_imports_16 factionwide`

</details>

> **Excludes:** building this rules out Small Granary (Food trade). Choose deliberately — this is not reversible by demolition in every case.


<details>
<summary>What the shorthands in those conditions stand for (7)</summary>

| Shorthand | Stands for |
|---|---|
| `any_transport` | `building_present_min_level river_port river_port1 or building_present_min_level port_buildings port or building_present_min_level hinterland_roads roads` |
| `any_transport_2` | `building_present_min_level river_port river_port1 or building_present_min_level port_buildings port or building_present_min_level hinterland_roads paved_roads` |
| `can_import_grain` | `hidden_resource can_build_grain_imports factionwide` |
| `direct_govs` | `building_present governmentC or building_present governmentD` |
| `nobuilding` | `not hidden_resource nobuild` |
| `not_granary` | `not building_present food_storage and not building_present food_storage queued` |
| `water_transport` | `building_present_min_level river_port river_port1 or building_present_min_level port_buildings port` |

</details>

<!-- TEAM-NOTES -- everything below this line is kept when the wiki is re-imported -->
