# Wetland Pastoralism (adaptive husbandry)

[← all buildings](/Tarnholm/ris-wiki/wiki/buildings) · [wiki index](/Tarnholm/ris-wiki/wiki/README)

3 levels, each replacing the one before it — you upgrade in place rather than building alongside.

**Reedland Pasturing (Adaptive husbandry) → Seasonal Pasture Rotation (Adaptive husbandry) → Managed Wetland Pastures (Adaptive husbandry)**

Pictures are the game's own building art. Where a culture ships none of its own, the game falls back to another culture's, and that is what is shown here.


## Levels at a glance

| | Level | Cost | Build time | Minimum settlement | Upgrades to |
|:-:|---|---:|---:|---|---|
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/roman__farms.png" alt="" width="56"> | Reedland Pasturing (Adaptive husbandry) | 700 | 2 | town | Seasonal Pasture Rotation (Adaptive husbandry) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/roman__farms_1.png" alt="" width="56"> | Seasonal Pasture Rotation (Adaptive husbandry) | 1,400 | 3 | large town | Managed Wetland Pastures (Adaptive husbandry) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/roman__farms_2.png" alt="" width="56"> | Managed Wetland Pastures (Adaptive husbandry) | 2,800 | 4 | city | — |

Costs in denarii, build time in turns.

## Reedland Pasturing (Adaptive husbandry)

![Reedland Pasturing (Adaptive husbandry)](https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/art/roman__farms.png)

_The game ships no picture of its own for this level and shows the Farms picture instead._

**Allowing livestock to graze freely within the wetlands**

Most animals don't mind the muck. In fact, left to their own in a marshland they will do quite well feeding on the myriad nutritious plants, even going into mires that humans would find difficult to traverse. The challenges for the shepherds include keeping sight of their animals, to guard them from predators, save the unlucky animals that get stuck in the mires and occasionally having to move them out of the way of a flash flood.

Wetland pastoralism is available here because this is a wetlands region.

Note on the effects

Some levels of this building chain might have both positive and negative growth modifiers on the same building, this is due to a modding limitation. In these cases, all effects apply. So if it says +3 growth and -0.5 growth, your total growth is +2.5.

Tip: put any building in the building queue (and only that one) and look at the 'Settlement income' and 'Settlement details' tabs to see its complete effects highlighted in green and red.

| | |
|---|---|
| Cost | 700 denarii |
| Build time | 2 turns |
| Minimum settlement | town |
| Upgrades to | Seasonal Pasture Rotation (Adaptive husbandry) |

**Requirements** — all of these must hold before this level can be built.

- the region does not have the hidden resource `nobuild` (`nobuilding`)
- Government Building
- no building tagged `food` is built or queued here (`no_other_farm`)
- the region has the hidden resource `wetlands`

<details>
<summary>Show the condition as the game files write it</summary>

- `nobuilding and requires_gov and no_other_farm and hidden_resource wetlands`

</details>

**What it does**

<details>
<summary>Show 6 effects that apply only in the circumstances shown</summary>

- +1 farming level — only when `not resource livestock and not resource fish`
- +2 farming level — only when `resource livestock or resource fish`
- +1 trade income — only when `marsh_trade_animals`
- Additional +1 farming due to resources: livestock, fish — only when `resource livestock or resource fish`
- Trade bonus 10% due to resources: livestock, medicinal herbs&perfumes, papyrus, honey, wild animals — only when `marsh_trade_animals`
- From tier 2 onwards this line will gain trade bonus 10% due to resource: salt — only when `salt_building_supply`

</details>

## Seasonal Pasture Rotation (Adaptive husbandry)

![Seasonal Pasture Rotation (Adaptive husbandry)](https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/art/roman__farms_1.png)

_The game ships no picture of its own for this level and shows the Farms+1 picture instead._

**Seasonally rotating between grazing areas taking adavantage of natural resources along the way**

The shepherds living in these vast wetlands have come to understand a great deal of its seasonal patterns. They see that it is best to not overgraze areas and to regularly move their flocks to other areas, with feeding on diverse foliage also producing healthier animals. Understanding the patterns of past flood events helps these people from going where they shouldn't and grazing their animals on risky wetland pastures, reducing losses to the herds.

Wetland pastoralism is available here because this is a wetlands region.

Note on the effects

Some levels of this building chain might have both positive and negative growth modifiers on the same building, this is due to a modding limitation. In these cases, all effects apply. So if it says +3 growth and -0.5 growth, your total growth is +2.5.

Tip: put any building in the building queue (and only that one) and look at the 'Settlement income' and 'Settlement details' tabs to see its complete effects highlighted in green and red.

| | |
|---|---|
| Cost | 1,400 denarii |
| Build time | 3 turns |
| Minimum settlement | large town |
| Upgrades to | Managed Wetland Pastures (Adaptive husbandry) |

**Requirements** — all of these must hold before this level can be built.

- the region does not have the hidden resource `nobuild` (`nobuilding`)
- Government Building
- no building tagged `food` is built or queued here (`no_other_farm`)
- the region has the hidden resource `wetlands`

<details>
<summary>Show the condition as the game files write it</summary>

- `nobuilding and requires_gov and no_other_farm and hidden_resource wetlands`

</details>

**What it does**

- -1 population growth _(player only)_

<details>
<summary>Show 9 effects that apply only in the circumstances shown</summary>

- +3 farming level — only when `not resource livestock and not resource fish`
- +4 farming level — only when `resource livestock or resource fish`
- -1 population growth — only when `not is_player and building_present_min_level wetland_pastoralism seasonal_pastures`
- +1 trade income — only when `salt_building_supply and not marsh_trade_animals`
- +1 trade income — only when `not salt_building_supply and marsh_trade_animals`
- +2 trade income — only when `salt_building_supply and marsh_trade_animals`
- Additional +1 farming due to resources: livestock, fish — only when `resource livestock or resource fish`
- Trade bonus 10% due to resources: livestock, medicinal herbs&perfumes, papyrus, honey, wild animals — only when `marsh_trade_animals`
- Trade bonus 10% due to resource: salt — only when `salt_building_supply`

</details>

## Managed Wetland Pastures (Adaptive husbandry)

![Managed Wetland Pastures (Adaptive husbandry)](https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/art/roman__farms_2.png)

_The game ships no picture of its own for this level and shows the Farms+2 picture instead._

**Effectively managing the marsh ecosystem for sustainable pastoralism**

The peoples who live in, and with, the wetlands for generations may adapt to it to such an extent that all their social organization is based on its natural patterns. When to move the herds, when to harvest the reeds, and when to tactically move back to avoid drowning have become deeply honed instincts. And even true settlements can be supported from the wetlands when its potential is further enhanced by human management and its waterways made into avenues of trade. While the enemies of the marshland tribes find that subjugating a people so at home in such a hostile enviroment is hardly worth the trouble.

Wetland pastoralism is available here because this is a wetlands region.

Note on the effects

Some levels of this building chain might have both positive and negative growth modifiers on the same building, this is due to a modding limitation. In these cases, all effects apply. So if it says +3 growth and -0.5 growth, your total growth is +2.5.

Tip: put any building in the building queue (and only that one) and look at the 'Settlement income' and 'Settlement details' tabs to see its complete effects highlighted in green and red.

| | |
|---|---|
| Cost | 2,800 denarii |
| Build time | 4 turns |
| Minimum settlement | city |

**Requirements** — all of these must hold before this level can be built.

- the region does not have the hidden resource `nobuild` (`nobuilding`)
- Government Building
- no building tagged `food` is built or queued here (`no_other_farm`)
- the region has the hidden resource `wetlands`
- `faction_marsh_adapt_farming`

<details>
<summary>Show the condition as the game files write it</summary>

- `nobuilding and requires_gov and no_other_farm and hidden_resource wetlands and faction_marsh_adapt_farming`

</details>

**What it does**

- -2 population growth _(player only)_

<details>
<summary>Show 9 effects that apply only in the circumstances shown</summary>

- +5 farming level — only when `not resource livestock and not resource fish`
- +6 farming level — only when `resource livestock or resource fish`
- -2 population growth — only when `not is_player and building_present_min_level wetland_pastoralism managed_marshlands`
- +1 trade income — only when `salt_building_supply and not marsh_trade_animals`
- +1 trade income — only when `not salt_building_supply and marsh_trade_animals`
- +2 trade income — only when `salt_building_supply and marsh_trade_animals`
- Additional +1 farming due to resources: livestock, fish — only when `resource livestock or resource fish`
- Trade bonus 10% due to resources: livestock, medicinal herbs&perfumes, papyrus, honey, wild animals — only when `marsh_trade_animals`
- Trade bonus 10% due to resource: salt — only when `salt_building_supply`

</details>


<details>
<summary>What the shorthands in those conditions stand for (6)</summary>

These are the mod's own, quoted from the game files unchanged.

| Shorthand | Stands for |
|---|---|
| `faction_marsh_adapt_farming` | `factions { trinovantes, dumnonii, durotriges, catuvellauni, brigantes, iverni, cantiaci, getae, eravisci, crobyzi, tyragetae, insubres, scordisci, veneti_gallia, salluvii, sotiates, cisalpine_boii, cimbri, lugii, frisii, chauci, cherusci, bastarnae, langobardi, hermunduri, venedae, ambrones, asta, messapians, veneti, characene, mauri, chorasmia, triballi, suebi, }` |
| `marsh_trade_animals` | `resource livestock or resource perfumes or resource papyrus or resource honey or resource wild_animals` |
| `no_other_farm` | `no_building_tagged food queued` |
| `nobuilding` | `not hidden_resource nobuild` |
| `requires_gov` | `building_present governmentA or building_present governmentB or building_present governmentC or building_present governmentD or not is_player` |
| `salt_building_supply` | `resource salt or hidden_resource salt_supply_built factionwide` |

</details>

<!-- TEAM-NOTES -- everything below this line is kept when the wiki is re-imported -->
