# Irrigated Farming (crops)

[← all buildings](/Tarnholm/ris-wiki/wiki/buildings) · [wiki index](/Tarnholm/ris-wiki/wiki/README)

5 levels, each replacing the one before it — you upgrade in place rather than building alongside.

**Irrigation Ditches (Crops) → Basin Irrigation (Crops) → Canal Network (Crops) → Irrigation Aqueducts (Crops) → Irrigated Great Estates (Crops)**

Pictures are the game's own building art. Where a culture ships none of its own, the game falls back to another culture's, and that is what is shown here.


## Levels at a glance

| | Level | Cost | Build time | Minimum settlement | Upgrades to |
|:-:|---|---:|---:|---|---|
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/roman__irrigation_ditches.png" alt="" width="56"> | Irrigation Ditches (Crops) | 1,500 | 4 | town | Basin Irrigation (Crops) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/roman__basin_irrigation.png" alt="" width="56"> | Basin Irrigation (Crops) | 3,000 | 5 | large town | Canal Network (Crops) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/roman__canal_network.png" alt="" width="56"> | Canal Network (Crops) | 5,000 | 7 | city | Irrigation Aqueducts (Crops) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/roman__irrigation_aquaducts.png" alt="" width="56"> | Irrigation Aqueducts (Crops) | 7,500 | 9 | large city | Irrigated Great Estates (Crops) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/roman__great_estates.png" alt="" width="56"> | Irrigated Great Estates (Crops) | 10,000 | 11 | huge city | — |

Costs in denarii, build time in turns.

## Irrigation Ditches (Crops)

![Irrigation Ditches (Crops)](https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/art/roman__irrigation_ditches.png)

**Simple ditches irrigate farmland, enabling basic cultivation**

Civilization begins with irrigation, and irrigation begins with a ditch. With these channels directing precious water from nearby rivers or lakes to our fields, we are advancing beyond mere subsistence. With food to spare we may attract more people to the region. The maintenance of these waterworks should not be neglected and will cost some tax revenue.

Note: Some levels may have both positive and negative growth modifiers due to modding limitations. All effects apply, so +3 growth and -0.5 growth means +2.5 total growth.

Strategy

Irrigated farming is one of the best farming options in terms of growth potential and income. Every level slightly increases maintenance costs (tax penalty). Its farming bonus (+1 = +80 income on average & +0.5 growth) is increased if the region has grain resource, and sulphur has the same effect on tiers 3-5. Irrigated farming offers a trade bonus for cash crops (fruits, olives, grapes, papyrus, cotton, flax, dates), increased at tier 5. At tiers 4-5, the slave trade hub resource enables a tax bonus.

Availability

Irrigated farming is available only in regions with water sources (river, lake, springs, oasis). Not available in sub-arctic, alpine, oceanic, temperate and continental climates. Also not available in forest and wetlands terrain.

Limited to:

Tier 5: river valley, floodplains, grassland

Tier 4: mountain valley, plateau

Tier 3: hills

Tier 2: steppe, desert, small islands/rocky coast

Tier 1: mountains, karst terrain

| | |
|---|---|
| Cost | 1,500 denarii |
| Build time | 4 turns |
| Minimum settlement | town |
| Upgrades to | Basin Irrigation (Crops) |

**Requirements** — all of these must hold before this level can be built.

- the region does not have the hidden resource `nobuild` (`nobuilding`)
- Government Building
- no building tagged `food` is built or queued here (`no_other_farm`)
- `irrigation_chain`

<details>
<summary>Show the condition as the game files write it</summary>

- `nobuilding and requires_gov and no_other_farm and irrigation_chain`

</details>

**What it does**

- +2 farming level
- -1 taxable income _(player only)_

<details>
<summary>Show 5 effects that apply only in the circumstances shown</summary>

- +1 trade income — only when `resource fruits or resource olive_oil or resource wine or resource papyrus or resource cotton or resource flax or resource dates`
- -1 taxable income — only when `building_present_min_level irrigated_farming irrigation_ditches and not is_player`
- From tier 2 onwards this line will gain +1 farming due to resource: grain — only when `resource grain`
- From tier 3 onwards this line will gain +1 farming due to resource: sulphur — only when `sulphur_building_supply and not resource grain`
- Trade bonus due to resources: fruits, olives, grapes, papyrus, cotton, flax, dates — only when `resource fruits or resource olive_oil or resource wine or resource papyrus or resource cotton or resource flax or resource dates`

</details>

## Basin Irrigation (Crops)

![Basin Irrigation (Crops)](https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/art/roman__basin_irrigation.png)

**Using basins to flood and fertilize fields boosts crop yields**

As water is plentiful in this region, our farmers have begun to construct embankments around fields nearest to rivers to create basins that can be strategically flooded. Certain crops like wheat, barley and pulses thrive when they get their feet wet. The water streaming into these basins also deposits river silt, fertilizing the fields. While these basins produce food crops in bulk, higher lying fields are used for other crops. The embankments are vulnerable to erosion and need constant maintenance.

Note: Some levels may have both positive and negative growth modifiers due to modding limitations. All effects apply, so +3 growth and -0.5 growth means +2.5 total growth.

Strategy

Irrigated farming is one of the best farming options in terms of growth potential and income. Every level slightly increases maintenance costs (tax penalty). Its farming bonus (+1 = +80 income on average & +0.5 growth) is increased if the region has grain resource, and sulphur has the same effect on tiers 3-5. Irrigated farming offers a trade bonus for cash crops (fruits, olives, grapes, papyrus, cotton, flax, dates), increased at tier 5. At tiers 4-5, the slave trade hub resource enables a tax bonus.

Availability

Irrigated farming is available only in regions with water sources (river, lake, springs, oasis). Not available in sub-arctic, alpine, oceanic, temperate and continental climates. Also not available in forest and wetlands terrain.

Limited to:

Tier 5: river valley, floodplains, grassland

Tier 4: mountain valley, plateau

Tier 3: hills

Tier 2: steppe, desert, small islands/rocky coast

Tier 1: mountains, karst terrain

| | |
|---|---|
| Cost | 3,000 denarii |
| Build time | 5 turns |
| Minimum settlement | large town |
| Upgrades to | Canal Network (Crops) |

**Requirements** — all of these must hold before this level can be built.

- the region does not have the hidden resource `nobuild` (`nobuilding`)
- Government Building
- no building tagged `food` is built or queued here (`no_other_farm`)
- `irrigation_chain`
- the region does not have the hidden resource `mountains` and the region does not have the hidden resource `karst_terrain` (`irrigation_tier_2`)

<details>
<summary>Show the condition as the game files write it</summary>

- `nobuilding and requires_gov and no_other_farm and irrigation_chain and irrigation_tier_2`

</details>

**What it does**

- -2 taxable income _(player only)_

<details>
<summary>Show 7 effects that apply only in the circumstances shown</summary>

- +3 farming level — only when `not resource grain`
- +4 farming level — only when `resource grain`
- +1 trade income — only when `resource fruits or resource olive_oil or resource wine or resource papyrus or resource cotton or resource flax or resource dates`
- -2 taxable income — only when `building_present_min_level irrigated_farming basin_irrigation and not is_player`
- Additional +1 farming due to resource: grain — only when `resource grain`
- From tier 3 onwards this line will gain +1 farming due to resource: sulphur — only when `sulphur_building_supply and not resource grain`
- Trade bonus due to resources: fruits, olives, grapes, papyrus, cotton, flax, dates — only when `resource fruits or resource olive_oil or resource wine or resource papyrus or resource cotton or resource flax or resource dates`

</details>

## Canal Network (Crops)

![Canal Network (Crops)](https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/art/roman__canal_network.png)

**A large canal network enables large-scale agriculture**

The state has decreed that new irrigation works be put into place in this region. With this support, a network of canals has been built beyond anything the farmers could have managed on their own. Not any one person understands the full workings of the great network of dikes, sluices, and embankments. Our waterworks have evolved from a humble ditch into a symbol of the power of the state. And also much like the state, it has grown very expensive to maintain.

Note: Some levels may have both positive and negative growth modifiers due to modding limitations. All effects apply, so +3 growth and -0.5 growth means +2.5 total growth.

Strategy

Irrigated farming is one of the best farming options in terms of growth potential and income. Every level slightly increases maintenance costs (tax penalty). Its farming bonus (+1 = +80 income on average & +0.5 growth) is increased if the region has grain resource, and sulphur has the same effect on tiers 3-5. Irrigated farming offers a trade bonus for cash crops (fruits, olives, grapes, papyrus, cotton, flax, dates), increased at tier 5. At tiers 4-5, the slave trade hub resource enables a tax bonus.

Availability

Irrigated farming is available only in regions with water sources (river, lake, springs, oasis). Not available in sub-arctic, alpine, oceanic, temperate and continental climates. Also not available in forest and wetlands terrain.

Limited to:

Tier 5: river valley, floodplains, grassland

Tier 4: mountain valley, plateau

Tier 3: hills

Tier 2: steppe, desert, small islands/rocky coast

Tier 1: mountains, karst terrain

| | |
|---|---|
| Cost | 5,000 denarii |
| Build time | 7 turns |
| Minimum settlement | city |
| Upgrades to | Irrigation Aqueducts (Crops) |

**Requirements** — all of these must hold before this level can be built.

- the region does not have the hidden resource `nobuild` (`nobuilding`)
- Government Building
- no building tagged `food` is built or queued here (`no_other_farm`)
- `irrigation_chain`
- `irrigation_tier_3`

<details>
<summary>Show the condition as the game files write it</summary>

- `nobuilding and requires_gov and no_other_farm and irrigation_chain and irrigation_tier_3`

</details>

**What it does**

- -3 taxable income _(player only)_

<details>
<summary>Show 6 effects that apply only in the circumstances shown</summary>

- +5 farming level — only when `not resource grain and not sulphur_building_supply`
- +6 farming level — only when `resource grain or sulphur_building_supply`
- +1 trade income — only when `resource fruits or resource olive_oil or resource wine or resource papyrus or resource cotton or resource flax or resource dates`
- -3 taxable income — only when `building_present_min_level irrigated_farming canal_network and not is_player`
- Additional +1 farming due to resources: grain, sulphur — only when `resource grain or sulphur_building_supply`
- Trade bonus due to resources: fruits, olives, grapes, papyrus, cotton, flax, dates — only when `resource fruits or resource olive_oil or resource wine or resource papyrus or resource cotton or resource flax or resource dates`

</details>

## Irrigation Aqueducts (Crops)

![Irrigation Aqueducts (Crops)](https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/art/roman__irrigation_aquaducts.png)

**Irrigation aqueducts support burgeoning estates**

Though our waterworks were already extensive, good land remained underutilised just beyond the reach of canal, sluice and waterwheel. To properly exploit this outlying land, advanced engineering was required. Aqueducts were raised to tap into even more sources of freshwater and bring it where it was lacking. The fields are increasingly worked by slaves who also maintain the vast structures watering the land.

Note: Some levels may have both positive and negative growth modifiers due to modding limitations. All effects apply, so +3 growth and -0.5 growth means +2.5 total growth.

Strategy

Irrigated farming is one of the best farming options in terms of growth potential and income. Every level slightly increases maintenance costs (tax penalty). Its farming bonus (+1 = +80 income on average & +0.5 growth) is increased if the region has grain resource, and sulphur has the same effect on tiers 3-5. Irrigated farming offers a trade bonus for cash crops (fruits, olives, grapes, papyrus, cotton, flax, dates), increased at tier 5. At tiers 4-5, the slave trade hub resource enables a tax bonus.

Availability

Irrigated farming is available only in regions with water sources (river, lake, springs, oasis). Not available in sub-arctic, alpine, oceanic, temperate and continental climates. Also not available in forest and wetlands terrain.

Limited to:

Tier 5: river valley, floodplains, grassland

Tier 4: mountain valley, plateau

Tier 3: hills

Tier 2: steppe, desert, small islands/rocky coast

Tier 1: mountains, karst terrain

| | |
|---|---|
| Cost | 7,500 denarii |
| Build time | 9 turns |
| Minimum settlement | large city |
| Upgrades to | Irrigated Great Estates (Crops) |

**Requirements** — all of these must hold before this level can be built.

- the region does not have the hidden resource `nobuild` (`nobuilding`)
- Government Building
- no building tagged `food` is built or queued here (`no_other_farm`)
- `irrigation_chain`
- `irrigation_tier_4`
- `faction_sed_estate_farming`

<details>
<summary>Show the condition as the game files write it</summary>

- `nobuilding and requires_gov and no_other_farm and irrigation_chain and irrigation_tier_4 and faction_sed_estate_farming`

</details>

**What it does**

- -4 taxable income _(player only)_

<details>
<summary>Show 8 effects that apply only in the circumstances shown</summary>

- +7 farming level — only when `not resource grain and not sulphur_building_supply`
- +8 farming level — only when `resource grain or sulphur_building_supply`
- +1 trade income — only when `resource fruits or resource olive_oil or resource wine or resource papyrus or resource cotton or resource flax or resource dates`
- +5 taxable income — only when `slave_trade_building_supply`
- -4 taxable income — only when `building_present_min_level irrigated_farming irrigation_aquaducts and not is_player`
- Additional +1 farming due to resources: grain, sulphur — only when `resource grain or sulphur_building_supply`
- Trade bonus due to resources: fruits, olives, grapes, papyrus, cotton, flax, dates — only when `resource fruits or resource olive_oil or resource wine or resource papyrus or resource cotton or resource flax or resource dates`
- Tax bonus is due to local slave trade or factionwide supply — only when `slave_trade_building_supply`

</details>

## Irrigated Great Estates (Crops)

![Irrigated Great Estates (Crops)](https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/art/roman__great_estates.png)

**Vast, slave-worked estates that are highly productive but cause social unrest**

Over time these lands have needed much investment to make them truly profitable, and so those who can invest the most have come to acquire the land. Here on their great Latifundia, our elites see their wealth increase, thanks to thousands of slaves labouring well-watered fields stretching to the horizon. The overseers have become experts in disciplining slaves and maintaining the irrigation works built over generations. The dispossessed farmers have had no choice but to seek employment in the cities.

Note: Some levels may have both positive and negative growth modifiers due to modding limitations. All effects apply, so +3 growth and -0.5 growth means +2.5 total growth.

Strategy

Irrigated farming is one of the best farming options in terms of growth potential and income, though potential is limited for factions unable to build great estates. Every level slightly increases maintenance costs (tax penalty). Its farming bonus (+1 = +80 income on average & +0.5 growth) is increased if the region has grain resource, and sulphur has the same effect on tiers 3-5. Irrigated farming offers a trade bonus for cash crops (fruits, olives, grapes, papyrus, cotton, flax, dates), increased at tier 5. At tiers 4-5, the slave trade hub resource enables a tax bonus.

Availability

Irrigated farming is available only in regions with water sources (river, lake, springs, oasis). Not available in sub-arctic, alpine, oceanic, temperate and continental climates. Also not available in forest and wetlands terrain.

Limited to:

Tier 5: river valley, floodplains, grassland

Tier 4: mountain valley, plateau

Tier 3: hills

Tier 2: steppe, desert, small islands/rocky coast

Tier 1: mountains, karst terrain

_Wording varies by culture: 2 versions of this description exist in the game files._

| | |
|---|---|
| Cost | 10,000 denarii |
| Build time | 11 turns |
| Minimum settlement | huge city |

**Requirements** — all of these must hold before this level can be built.

- the region does not have the hidden resource `nobuild` (`nobuilding`)
- Government Building
- no building tagged `food` is built or queued here (`no_other_farm`)
- `irrigation_chain`
- `irrigation_tier_5`
- `faction_sed_estate_farming`

<details>
<summary>Show the condition as the game files write it</summary>

- `nobuilding and requires_gov and no_other_farm and irrigation_chain and irrigation_tier_5 and faction_sed_estate_farming`

</details>

**What it does**

- -1 population growth _(player only)_
- -2 public order (happiness) _(player only)_

<details>
<summary>Show 11 effects that apply only in the circumstances shown</summary>

- +9 farming level — only when `not resource grain and not sulphur_building_supply`
- +10 farming level — only when `resource grain or sulphur_building_supply`
- +2 trade income — only when `resource fruits or resource olive_oil or resource wine or resource papyrus or resource cotton or resource flax or resource dates`
- +10 taxable income — only when `slave_trade_building_supply`
- -5 taxable income — only when `not slave_trade_building_supply and is_player`
- -1 population growth — only when `building_present_min_level irrigated_farming great_estates and not is_player`
- -5 taxable income — only when `not slave_trade_building_supply and building_present_min_level irrigated_farming great_estates and not is_player`
- -2 public order (happiness) — only when `building_present_min_level irrigated_farming great_estates and not is_player`
- Additional +1 farming due to resources: grain, sulphur — only when `resource grain or sulphur_building_supply`
- Trade bonus due to resources: fruits, olives, grapes, papyrus, cotton, flax, dates — only when `resource fruits or resource olive_oil or resource wine or resource papyrus or resource cotton or resource flax or resource dates`
- Tax bonus is due to local slave trade or factionwide supply — only when `slave_trade_building_supply`

</details>


<details>
<summary>What the shorthands in those conditions stand for (18)</summary>

These are the mod's own, quoted from the game files unchanged.

| Shorthand | Stands for |
|---|---|
| `faction_sed_estate_farming` | `factions { paeonia, kush, timbuktu, cappadocia, chrysaoria, cilicians, lycia, pontus, armenia, armenia_minor, colchians, iberians, sophene, commagene, egypt, acarnania, achaea, acragas, aetolia, argos, athens, boeotia, bosporan, byzantium, chersonesus, chios, cius, elis, emporion, gortyn, heraclea_pontica, issa, knossos, kydonia, lyttos, massalia, messene, miletus, olbia, pentapolis, priene, rhodes, selge, sinope, sparta, syracuse, taras, thessaly, trapezus, sarsinates, cyzicus, antigonid, bactria, cyrene, histria, epirus, lysiad, megalopolis, carmo, asta, arse, pergamon, ptolemaic, seleucid, ptolemaic_rebels, seleucid_rebels, seleucid_rebels2, mauryan, indians, volsinii, picentes, sarsinates, bruttians, lucanians, mamertines, messapians, capua, italics, arados, tyre, hasmonean, osrhoene, sidon, characene, atropatene, chorasmia, persis, parni, carthage, gades, roman, romans_julii, roman_rebels_1, roman_rebels_2, roman_senate, bithynia, cabyle, odrysians, }` |
| `irrigation_chain` | `not hidden_resource forest and not hidden_resource wetlands and not_extreme_cold and not hidden_resource oceanic and not hidden_resource temperate and not hidden_resource continental and water` |
| `irrigation_tier_2` | `not_mountains and not_karst_terrain` |
| `irrigation_tier_3` | `not_mountains and not_karst_terrain and not hidden_resource steppe and not_desert and not_small_islands` |
| `irrigation_tier_4` | `not_mountains and not_karst_terrain and not hidden_resource steppe and not_desert and not_small_islands and not_hills` |
| `irrigation_tier_5` | `not_mountains and not_karst_terrain and not hidden_resource steppe and not_desert and not_small_islands and not_hills and not hidden_resource mountain_valley and not hidden_resource plateau` |
| `no_other_farm` | `no_building_tagged food queued` |
| `nobuilding` | `not hidden_resource nobuild` |
| `not_desert` | `not hidden_resource desert` |
| `not_extreme_cold` | `not hidden_resource sub_artic and not hidden_resource alpine` |
| `not_hills` | `not hidden_resource hills` |
| `not_karst_terrain` | `not hidden_resource karst_terrain` |
| `not_mountains` | `not hidden_resource mountains` |
| `not_small_islands` | `not hidden_resource small_islands_and_rocky_coast` |
| `requires_gov` | `building_present governmentA or building_present governmentB or building_present governmentC or building_present governmentD or not is_player` |
| `slave_trade_building_supply` | `resource slave_trade or hidden_resource slave_supply_built factionwide` |
| `sulphur_building_supply` | `hidden_resource sulphur_supply_built factionwide` |
| `water` | `hidden_resource irrigation_river or hidden_resource irrigation_springs or hidden_resource irrigation_lake or hidden_resource irrigation_oasis` |

</details>

<!-- TEAM-NOTES -- everything below this line is kept when the wiki is re-imported -->
