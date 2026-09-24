# Farms

[← all buildings](/Tarnholm/ris-wiki/wiki/buildings) · [wiki index](/Tarnholm/ris-wiki/wiki/README)

5 levels, each replacing the one before it — you upgrade in place rather than building alongside.

**Farms → Farms+1 → Farms+2 → Farms+3 → Farms+4**

Pictures are the game's own building art. Where a culture ships none of its own, the game falls back to another culture's, and that is what is shown here.


## Levels at a glance

| | Level | Cost | Build time | Minimum settlement | Upgrades to |
|:-:|---|---:|---:|---|---|
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/roman__farms.png" alt="" width="56"> | [Farms](#farms) | 1,200 | 2 | town | Farms+1 |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/roman__farms_1.png" alt="" width="56"> | Farms+1 | 2,400 | 4 | large town | Farms+2 |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/roman__farms_2.png" alt="" width="56"> | Farms+2 | 4,800 | 6 | city | Farms+3 |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/roman__farms_3.png" alt="" width="56"> | Farms+3 | 7,200 | 8 | large city | Farms+4 |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/roman__farms_4.png" alt="" width="56"> | Farms+4 | 12,000 | 10 | huge city | — |

Costs in denarii, build time in turns.

## Farms

![Farms](https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/art/roman__farms.png)

_The game files carry no description for this level — every culture's entry is a placeholder, so there is nothing to quote._

| | |
|---|---|
| Cost | 1,200 denarii |
| Build time | 2 turns |
| Minimum settlement | town |
| Upgrades to | Farms+1 |

**Requirements** — all of these must hold before this level can be built.

- the region does not have the hidden resource `nobuild` (`nobuilding`)
- Government Building
- no building tagged `food` is built or queued here (`no_other_farm`)
- not: `irrigation_chain` — or — `rainfed_farming_chain` — or — `sedentary_animal_husbandry_chain` — or — the region has the hidden resource `forest` — or — the region has the hidden resource `wetlands` — or — the region has the hidden resource `mountains` — or — the region has the hidden resource `mountain_valley` — or — the region has the hidden resource `hills` — or — the region has the hidden resource `plateau` — or — the region has the hidden resource `karst_terrain` — or — the region has the hidden resource `irrigation_aquifer` — or — `nomadic_pastoralism_chain` (`disabling_farms`)
- your faction is not one of `scythian, parni, libyan, germanic` — or — the region does not have the hidden resource `nobuild` (`nobuilding`)
- no building tagged `food` is built or queued here (`no_other_farm`)
- the region has the grain resource

<details>
<summary>Show the condition as the game files write it</summary>

- `nobuilding and requires_gov and no_other_farm and not disabling_farms and not factions { scythian, parni, libyan, germanic, } or nobuilding and no_other_farm and resource grain`

</details>

**What it does**

<details>
<summary>Show 3 effects that apply only in the circumstances shown</summary>

- +1 farming level — only when `not resource grain and not resource sulphur`
- +2 farming level — only when `resource grain or resource sulphur`
- +1 trade income — only when `resource olive_oil or resource wine or resource dates or resource fruits`

</details>

## Farms+1

![Farms+1](https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/art/roman__farms_1.png)

_The game files carry no description for this level — every culture's entry is a placeholder, so there is nothing to quote._

| | |
|---|---|
| Cost | 2,400 denarii |
| Build time | 4 turns |
| Minimum settlement | large town |
| Upgrades to | Farms+2 |

**Requirements** — all of these must hold before this level can be built.

- the region does not have the hidden resource `nobuild` (`nobuilding`)
- Government Building
- not: `irrigation_chain` — or — `rainfed_farming_chain` — or — `sedentary_animal_husbandry_chain` — or — the region has the hidden resource `forest` — or — the region has the hidden resource `wetlands` — or — the region has the hidden resource `mountains` — or — the region has the hidden resource `mountain_valley` — or — the region has the hidden resource `hills` — or — the region has the hidden resource `plateau` — or — the region has the hidden resource `karst_terrain` — or — the region has the hidden resource `irrigation_aquifer` — or — `nomadic_pastoralism_chain` (`disabling_farms`)

<details>
<summary>Show the condition as the game files write it</summary>

- `nobuilding and requires_gov and not disabling_farms`

</details>

**What it does**

<details>
<summary>Show 3 effects that apply only in the circumstances shown</summary>

- +2 farming level — only when `not resource grain and not resource sulphur`
- +3 farming level — only when `resource grain or resource sulphur`
- +1 trade income — only when `resource olive_oil or resource wine or resource dates or resource fruits`

</details>

## Farms+2

![Farms+2](https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/art/roman__farms_2.png)

_The game files carry no description for this level — every culture's entry is a placeholder, so there is nothing to quote._

| | |
|---|---|
| Cost | 4,800 denarii |
| Build time | 6 turns |
| Minimum settlement | city |
| Upgrades to | Farms+3 |

**Requirements** — all of these must hold before this level can be built.

- the region does not have the hidden resource `nobuild` (`nobuilding`)
- Government Building
- not: `irrigation_chain` — or — `rainfed_farming_chain` — or — `sedentary_animal_husbandry_chain` — or — the region has the hidden resource `forest` — or — the region has the hidden resource `wetlands` — or — the region has the hidden resource `mountains` — or — the region has the hidden resource `mountain_valley` — or — the region has the hidden resource `hills` — or — the region has the hidden resource `plateau` — or — the region has the hidden resource `karst_terrain` — or — the region has the hidden resource `irrigation_aquifer` — or — `nomadic_pastoralism_chain` (`disabling_farms`)

<details>
<summary>Show the condition as the game files write it</summary>

- `nobuilding and requires_gov and not disabling_farms`

</details>

**What it does**

<details>
<summary>Show 3 effects that apply only in the circumstances shown</summary>

- +3 farming level — only when `not resource grain and not resource sulphur`
- +4 farming level — only when `resource grain or resource sulphur`
- +1 trade income — only when `resource olive_oil or resource wine or resource dates or resource fruits`

</details>

## Farms+3

![Farms+3](https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/art/roman__farms_3.png)

_The game files carry no description for this level — every culture's entry is a placeholder, so there is nothing to quote._

| | |
|---|---|
| Cost | 7,200 denarii |
| Build time | 8 turns |
| Minimum settlement | large city |
| Upgrades to | Farms+4 |

**Requirements** — all of these must hold before this level can be built.

- the region does not have the hidden resource `nobuild` (`nobuilding`)
- Government Building
- not: `irrigation_chain` — or — `rainfed_farming_chain` — or — `sedentary_animal_husbandry_chain` — or — the region has the hidden resource `forest` — or — the region has the hidden resource `wetlands` — or — the region has the hidden resource `mountains` — or — the region has the hidden resource `mountain_valley` — or — the region has the hidden resource `hills` — or — the region has the hidden resource `plateau` — or — the region has the hidden resource `karst_terrain` — or — the region has the hidden resource `irrigation_aquifer` — or — `nomadic_pastoralism_chain` (`disabling_farms`)

<details>
<summary>Show the condition as the game files write it</summary>

- `nobuilding and requires_gov and not disabling_farms`

</details>

**What it does**

<details>
<summary>Show 3 effects that apply only in the circumstances shown</summary>

- +4 farming level — only when `not resource grain and not resource sulphur`
- +5 farming level — only when `resource grain or resource sulphur`
- +1 trade income — only when `resource olive_oil or resource wine or resource dates or resource fruits`

</details>

## Farms+4

![Farms+4](https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/art/roman__farms_4.png)

_The game files carry no description for this level — every culture's entry is a placeholder, so there is nothing to quote._

| | |
|---|---|
| Cost | 12,000 denarii |
| Build time | 10 turns |
| Minimum settlement | huge city |

**Requirements** — all of these must hold before this level can be built.

- the region does not have the hidden resource `nobuild` (`nobuilding`)
- Government Building
- not: `irrigation_chain` — or — `rainfed_farming_chain` — or — `sedentary_animal_husbandry_chain` — or — the region has the hidden resource `forest` — or — the region has the hidden resource `wetlands` — or — the region has the hidden resource `mountains` — or — the region has the hidden resource `mountain_valley` — or — the region has the hidden resource `hills` — or — the region has the hidden resource `plateau` — or — the region has the hidden resource `karst_terrain` — or — the region has the hidden resource `irrigation_aquifer` — or — `nomadic_pastoralism_chain` (`disabling_farms`)

<details>
<summary>Show the condition as the game files write it</summary>

- `nobuilding and requires_gov and not disabling_farms`

</details>

**What it does**

<details>
<summary>Show 3 effects that apply only in the circumstances shown</summary>

- +5 farming level — only when `not resource grain and not resource sulphur`
- +6 farming level — only when `resource grain or resource sulphur`
- +1 trade income — only when `resource olive_oil or resource wine or resource dates or resource fruits`

</details>


<details>
<summary>What the shorthands in those conditions stand for (11)</summary>

These are the mod's own, quoted from the game files unchanged.

| Shorthand | Stands for |
|---|---|
| `disabling_farms` | `irrigation_chain or rainfed_farming_chain or sedentary_animal_husbandry_chain or hidden_resource forest or hidden_resource wetlands or highland_pastoralism_chain or hidden_resource irrigation_aquifer or nomadic_pastoralism_chain` |
| `highland_pastoralism_chain` | `hidden_resource mountains or hidden_resource mountain_valley or hidden_resource hills or hidden_resource plateau or hidden_resource karst_terrain` |
| `irrigation_chain` | `not hidden_resource forest and not hidden_resource wetlands and not_extreme_cold and not hidden_resource oceanic and not hidden_resource temperate and not hidden_resource continental and water` |
| `no_other_farm` | `no_building_tagged food queued` |
| `nobuilding` | `not hidden_resource nobuild` |
| `nomadic_pastoralism_chain` | any one of 3 alternatives — too long to quote here |
| `not_extreme_cold` | `not hidden_resource sub_artic and not hidden_resource alpine` |
| `rainfed_farming_chain` | any one of 2 alternatives — too long to quote here |
| `requires_gov` | `building_present governmentA or building_present governmentB or building_present governmentC or building_present governmentD or not is_player` |
| `sedentary_animal_husbandry_chain` | any one of 4 alternatives — too long to quote here |
| `water` | `hidden_resource irrigation_river or hidden_resource irrigation_springs or hidden_resource irrigation_lake or hidden_resource irrigation_oasis` |

</details>

<!-- TEAM-NOTES -- everything below this line is kept when the wiki is re-imported -->
