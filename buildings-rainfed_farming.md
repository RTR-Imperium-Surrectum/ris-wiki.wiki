# Rainfed Farming (crops)

[← all buildings](/Tarnholm/ris-wiki/wiki/buildings) · [wiki index](/Tarnholm/ris-wiki/wiki/README)

5 levels, each replacing the one before it — you upgrade in place rather than building alongside.

**Land Clearance (Crops) → Contour Furrows (Crops) → Runoff Water Collection (Crops) → Crop Rotation (Crops) → Great Estates (Crops)**

Pictures are the game's own building art. Where a culture ships none of its own, the game falls back to another culture's, and that is what is shown here.


## Levels at a glance

| | Level | Cost | Build time | Minimum settlement | Upgrades to |
|:-:|---|---:|---:|---|---|
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/roman__land_clearance.png" alt="" width="56"> | Land Clearance (Crops) | 1,200 | 3 | town | Contour Furrows (Crops) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/roman__contour_furrows.png" alt="" width="56"> | Contour Furrows (Crops) | 2,400 | 4 | large town | Runoff Water Collection (Crops) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/roman__terraces.png" alt="" width="56"> | Runoff Water Collection (Crops) | 4,200 | 6 | city | Crop Rotation (Crops) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/roman__runoff_harvesting.png" alt="" width="56"> | Crop Rotation (Crops) | 6,400 | 8 | large city | Great Estates (Crops) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/roman__rainwater_cisterns.png" alt="" width="56"> | Great Estates (Crops) | 8,600 | 10 | huge city | — |

Costs in denarii, build time in turns.

## Land Clearance (Crops)

![Land Clearance (Crops)](https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/art/roman__land_clearance.png)

**Clearing the land to make basic fields for crops**

Now that the land has been cleared and level fields created, the real work of feeding the people begins. This land can provide enough food for a modest town. But occasional droughts or heavy rainstorms may cause failed harvests. If the community seeks a more stable food supply, further improvements will be necessary.

Note: Some levels may have both positive and negative growth modifiers due to modding limitations. All effects apply, so +3 growth and -0.5 growth means +2.5 total growth.

Strategy

Rainfed farming is a good growth option but loses out to irrigated farming on higher tiers. Potential is limited for factions unable to build great estates. Its farming bonus (+1 = +80 income & +0.5 growth) is increased in particularly wet climates (oceanic, temperate, continental). When built in Northern Europe, tiers 1&2 are as good as irrigated farming at a lower price. It gains additional bonus if the region has grain or sulphur (tiers 3-5). Rainfed farming offers a trade bonus for cash crops (fruits, olives, grapes, flax), increased at tier 5. At tiers 4-5, the slave trade hub resource enables a tax bonus.

Availability

Available in regions where irrigation is not possible or unnecessary due to plentiful rainfall. Not available in desert terrain, fully arid climate, sub-arctic and alpine climates. Also not available in forest and wetlands terrain.

Limited to:

Tier 5: river valley, floodplains, grassland, mountain valley, plateau

Tier 4: hills

Tier 3: small islands/rocky coast

Tier 2: steppe, karst terrain

Tier 1: mountains

| | |
|---|---|
| Cost | 1,200 denarii |
| Build time | 3 turns |
| Minimum settlement | town |
| Upgrades to | Contour Furrows (Crops) |

**Requirements** — all of these must hold before this level can be built.

- the region does not have the hidden resource `nobuild` (`nobuilding`)
- Government Building
- no building tagged `food` is built or queued here (`no_other_farm`)
- `rainfed_farming_chain`

<details>
<summary>Show the condition as the game files write it</summary>

- `nobuilding and requires_gov and no_other_farm and rainfed_farming_chain`

</details>

**What it does**

<details>
<summary>Show 7 effects that apply only in the circumstances shown</summary>

- +1 farming level — only when `not wet_climate`
- +2 farming level — only when `wet_climate`
- +1 trade income — only when `resource fruits or resource olive_oil or resource wine or resource flax`
- Additional +1 farming due to climate with sufficient rainfall — only when `wet_climate`
- From tier 2 onwards this line will gain +1 farming due to resource: grain — only when `resource grain`
- From tier 3 onwards this line will gain +1 farming due to resource: sulphur — only when `sulphur_building_supply and not resource grain`
- Trade bonus due to resources: fruits, olives, grapes, flax — only when `resource fruits or resource olive_oil or resource wine or resource flax`

</details>

## Contour Furrows (Crops)

![Contour Furrows (Crops)](https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/art/roman__contour_furrows.png)

**Digging channels along contours to improve water retention and crop yields.**

In this environment, farmers must guard against both too much and too little water. They have dug shallow channels along the natural contours of the landscape that help keep rainwater on the fields for longer. Additional channels going down the slopes drain excess water when rain is too heavy. In hilly areas, this leads to terrace agriculture. The result is more control over our fields and more consistent output.

Note: Some levels may have both positive and negative growth modifiers due to modding limitations. All effects apply, so +3 growth and -0.5 growth means +2.5 total growth.

Strategy

Rainfed farming is a good growth option but loses out to irrigated farming on higher tiers. Potential is limited for factions unable to build great estates. Its farming bonus (+1 = +80 income & +0.5 growth) is increased in particularly wet climates (oceanic, temperate, continental). When built in Northern Europe, tiers 1&2 are as good as irrigated farming at a lower price. It gains additional bonus if the region has grain or sulphur (tiers 3-5). Rainfed farming offers a trade bonus for cash crops (fruits, olives, grapes, flax), increased at tier 5. At tiers 4-5, the slave trade hub resource enables a tax bonus.

Availability

Available in regions where irrigation is not possible or unnecessary due to plentiful rainfall. Not available in desert terrain, fully arid climate, sub-arctic and alpine climates. Also not available in forest and wetlands terrain.

Limited to:

Tier 5: river valley, floodplains, grassland, mountain valley, plateau

Tier 4: hills

Tier 3: small islands/rocky coast

Tier 2: steppe, karst terrain

Tier 1: mountains

| | |
|---|---|
| Cost | 2,400 denarii |
| Build time | 4 turns |
| Minimum settlement | large town |
| Upgrades to | Runoff Water Collection (Crops) |

**Requirements** — all of these must hold before this level can be built.

- the region does not have the hidden resource `nobuild` (`nobuilding`)
- Government Building
- no building tagged `food` is built or queued here (`no_other_farm`)
- `rainfed_farming_chain`
- the region does not have the hidden resource `mountains` (`not_mountains`)

<details>
<summary>Show the condition as the game files write it</summary>

- `nobuilding and requires_gov and no_other_farm and rainfed_farming_chain and not_mountains`

</details>

**What it does**

<details>
<summary>Show 9 effects that apply only in the circumstances shown</summary>

- +2 farming level — only when `not wet_climate and not resource grain`
- +3 farming level — only when `wet_climate and not resource grain`
- +3 farming level — only when `not wet_climate and resource grain`
- +4 farming level — only when `wet_climate and resource grain`
- +1 trade income — only when `resource fruits or resource olive_oil or resource wine or resource flax`
- Additional +1 farming due to climate with sufficient rainfall — only when `wet_climate`
- Additional +1 farming due to resource: grain — only when `resource grain`
- From tier 3 onwards this line will gain +1 farming due to resource: sulphur — only when `sulphur_building_supply and not resource grain`
- Trade bonus due to resources: fruits, olives, grapes, flax — only when `resource fruits or resource olive_oil or resource wine or resource flax`

</details>

## Runoff Water Collection (Crops)

![Runoff Water Collection (Crops)](https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/art/roman__terraces.png)

**Collecting rainwater runoff from the fields for later use.**

Being dependent on the weather gods leaves many farmers wishing for insurance. Their prayers have been partially answered by constructing reservoirs that hold run-off from the fields to be used during droughts. Of course, these reserves may not be enough, especially in drier climates, yet it is a considerable improvement nonetheless.

Note: Some levels may have both positive and negative growth modifiers due to modding limitations. All effects apply, so +3 growth and -0.5 growth means +2.5 total growth.

Strategy

Rainfed farming is a good growth option but loses out to irrigated farming on higher tiers. Potential is limited for factions unable to build great estates. Its farming bonus (+1 = +80 income & +0.5 growth) is increased in particularly wet climates (oceanic, temperate, continental). When built in Northern Europe, tiers 1&2 are as good as irrigated farming at a lower price. It gains additional bonus if the region has grain or sulphur (tiers 3-5). Rainfed farming offers a trade bonus for cash crops (fruits, olives, grapes, flax), increased at tier 5. At tiers 4-5, the slave trade hub resource enables a tax bonus.

Availability

Available in regions where irrigation is not possible or unnecessary due to plentiful rainfall. Not available in desert terrain, fully arid climate, sub-arctic and alpine climates. Also not available in forest and wetlands terrain.

Limited to:

Tier 5: river valley, floodplains, grassland, mountain valley, plateau

Tier 4: hills

Tier 3: small islands/rocky coast

Tier 2: steppe, karst terrain

Tier 1: mountains

| | |
|---|---|
| Cost | 4,200 denarii |
| Build time | 6 turns |
| Minimum settlement | city |
| Upgrades to | Crop Rotation (Crops) |

**Requirements** — all of these must hold before this level can be built.

- the region does not have the hidden resource `nobuild` (`nobuilding`)
- Government Building
- no building tagged `food` is built or queued here (`no_other_farm`)
- `rainfed_farming_chain`
- the region does not have the hidden resource `mountains` and the region does not have the hidden resource `steppe` and the region does not have the hidden resource `karst_terrain` (`rainfed_tier_3`)

<details>
<summary>Show the condition as the game files write it</summary>

- `nobuilding and requires_gov and no_other_farm and rainfed_farming_chain and rainfed_tier_3`

</details>

**What it does**

<details>
<summary>Show 12 effects that apply only in the circumstances shown</summary>

- +3 farming level — only when `not wet_climate and not resource grain and not sulphur_building_supply`
- +4 farming level — only when `wet_climate and not resource grain and not sulphur_building_supply`
- +4 farming level — only when `not wet_climate and resource grain and not sulphur_building_supply`
- +4 farming level — only when `not wet_climate and not resource grain and sulphur_building_supply`
- +4 farming level — only when `not wet_climate and resource grain and sulphur_building_supply`
- +5 farming level — only when `wet_climate and not resource grain and sulphur_building_supply`
- +5 farming level — only when `wet_climate and resource grain and not sulphur_building_supply`
- +5 farming level — only when `wet_climate and resource grain and sulphur_building_supply`
- +1 trade income — only when `resource fruits or resource olive_oil or resource wine or resource flax`
- Additional +1 farming due to climate with sufficient rainfall — only when `wet_climate`
- Additional +1 farming due to resources: grain, sulphur — only when `resource grain or sulphur_building_supply`
- Trade bonus due to resources: fruits, olives, grapes, flax — only when `resource fruits or resource olive_oil or resource wine or resource flax`

</details>

## Crop Rotation (Crops)

![Crop Rotation (Crops)](https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/art/roman__runoff_harvesting.png)

**Rotating crops replenishes the soil and ensures the most efficient landuse**

Beyond managing water resources, the soil itself also requires management. Over generations, farmers have discovered that yields improve when they alternate crops and allow fields to rest occasionally. While a field lies fallow, animals may be grazed there, giving even better results. Many wealthier landowners have started employing slave labour significantly, increasing profits but displacing free farmers.

Note: Some levels may have both positive and negative growth modifiers due to modding limitations. All effects apply, so +3 growth and -0.5 growth means +2.5 total growth.

Strategy

Rainfed farming is a good growth option but loses out to irrigated farming on higher tiers. Potential is limited for factions unable to build great estates. Its farming bonus (+1 = +80 income & +0.5 growth) is increased in particularly wet climates (oceanic, temperate, continental). When built in Northern Europe, tiers 1&2 are as good as irrigated farming at a lower price. It gains additional bonus if the region has grain or sulphur (tiers 3-5). Rainfed farming offers a trade bonus for cash crops (fruits, olives, grapes, flax), increased at tier 5. At tiers 4-5, the slave trade hub resource enables a tax bonus.

Availability

Available in regions where irrigation is not possible or unnecessary due to plentiful rainfall. Not available in desert terrain, fully arid climate, sub-arctic and alpine climates. Also not available in forest and wetlands terrain.

Limited to:

Tier 5: river valley, floodplains, grassland, mountain valley, plateau

Tier 4: hills

Tier 3: small islands/rocky coast

Tier 2: steppe, karst terrain

Tier 1: mountains

| | |
|---|---|
| Cost | 6,400 denarii |
| Build time | 8 turns |
| Minimum settlement | large city |
| Upgrades to | Great Estates (Crops) |

**Requirements** — all of these must hold before this level can be built.

- the region does not have the hidden resource `nobuild` (`nobuilding`)
- Government Building
- no building tagged `food` is built or queued here (`no_other_farm`)
- `rainfed_farming_chain`
- `rainfed_tier_4`
- `faction_sed_estate_farming`

<details>
<summary>Show the condition as the game files write it</summary>

- `nobuilding and requires_gov and no_other_farm and rainfed_farming_chain and rainfed_tier_4 and faction_sed_estate_farming`

</details>

**What it does**

<details>
<summary>Show 14 effects that apply only in the circumstances shown</summary>

- +5 farming level — only when `not wet_climate and not resource grain and not sulphur_building_supply`
- +6 farming level — only when `wet_climate and not resource grain and not sulphur_building_supply`
- +6 farming level — only when `not wet_climate and resource grain and not sulphur_building_supply`
- +6 farming level — only when `not wet_climate and not resource grain and sulphur_building_supply`
- +6 farming level — only when `not wet_climate and resource grain and sulphur_building_supply`
- +7 farming level — only when `wet_climate and not resource grain and sulphur_building_supply`
- +7 farming level — only when `wet_climate and resource grain and not sulphur_building_supply`
- +7 farming level — only when `wet_climate and resource grain and sulphur_building_supply`
- +1 trade income — only when `resource fruits or resource olive_oil or resource wine or resource flax`
- +5 taxable income — only when `slave_trade_building_supply`
- Additional +1 farming due to climate with sufficient rainfall — only when `wet_climate`
- Additional +1 farming due to resources: grain, sulphur — only when `resource grain or sulphur_building_supply`
- Trade bonus due to resources: fruits, olives, grapes, flax — only when `resource fruits or resource olive_oil or resource wine or resource flax`
- Tax bonus is due to local slave trade or factionwide supply — only when `slave_trade_building_supply`

</details>

## Great Estates (Crops)

![Great Estates (Crops)](https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/art/roman__rainwater_cisterns.png)

**Endless farmlands now stretch across the landscape enriching the elite and the country**

Over time the farms in this region have come together to form extensive Latifundia. This process has not always been pretty, many nobles have engaged in subterfuge, threats, and bribery to expand their holdings. The fields are sown with both grain and cash crops and worked by cheap slaves, the natural byproduct of our conquests. The result is a highly productive, and highly taxable, agricultural sector. Nearly every year brings a bountiful harvest to support our large urban population.

Note: Some levels may have both positive and negative growth modifiers due to modding limitations. All effects apply, so +3 growth and -0.5 growth means +2.5 total growth.

Strategy

Rainfed farming is a good growth option but loses out to irrigated farming on higher tiers. Potential is limited for factions unable to build great estates. Its farming bonus (+1 = +80 income & +0.5 growth) is increased in particularly wet climates (oceanic, temperate, continental). When built in Northern Europe, tiers 1&2 are as good as irrigated farming at a lower price. It gains additional bonus if the region has grain or sulphur (tiers 3-5). Rainfed farming offers a trade bonus for cash crops (fruits, olives, grapes, flax), increased at tier 5. At tiers 4-5, the slave trade hub resource enables a tax bonus.

Availability

Available in regions where irrigation is not possible or unnecessary due to plentiful rainfall. Not available in desert terrain, fully arid climate, sub-arctic and alpine climates. Also not available in forest and wetlands terrain.

Limited to:

Tier 5: river valley, floodplains, grassland, mountain valley, plateau

Tier 4: hills

Tier 3: small islands/rocky coast

Tier 2: steppe, karst terrain

Tier 1: mountains

_Wording varies by culture: 2 versions of this description exist in the game files._

| | |
|---|---|
| Cost | 8,600 denarii |
| Build time | 10 turns |
| Minimum settlement | huge city |

**Requirements** — all of these must hold before this level can be built.

- the region does not have the hidden resource `nobuild` (`nobuilding`)
- Government Building
- no building tagged `food` is built or queued here (`no_other_farm`)
- `rainfed_farming_chain`
- `rainfed_tier_5`
- `faction_sed_estate_farming`

<details>
<summary>Show the condition as the game files write it</summary>

- `nobuilding and requires_gov and no_other_farm and rainfed_farming_chain and rainfed_tier_5 and faction_sed_estate_farming`

</details>

**What it does**

- -2 public order (happiness) _(player only)_

<details>
<summary>Show 15 effects that apply only in the circumstances shown</summary>

- +6 farming level — only when `not wet_climate and not resource grain and not sulphur_building_supply`
- +7 farming level — only when `wet_climate and not resource grain and not sulphur_building_supply`
- +7 farming level — only when `not wet_climate and resource grain and not sulphur_building_supply`
- +7 farming level — only when `not wet_climate and not resource grain and sulphur_building_supply`
- +7 farming level — only when `not wet_climate and resource grain and sulphur_building_supply`
- +8 farming level — only when `wet_climate and not resource grain and sulphur_building_supply`
- +8 farming level — only when `wet_climate and resource grain and not sulphur_building_supply`
- +8 farming level — only when `wet_climate and resource grain and sulphur_building_supply`
- +2 trade income — only when `resource fruits or resource olive_oil or resource wine or resource flax`
- +10 taxable income — only when `slave_trade_building_supply`
- -2 public order (happiness) — only when `building_present_min_level rainfed_farming rainwater_cisterns and not is_player`
- Additional +1 farming due to climate with sufficient rainfall — only when `wet_climate`
- Additional +1 farming due to resources: grain, sulphur — only when `resource grain or sulphur_building_supply`
- Trade bonus due to resources: fruits, olives, grapes, flax — only when `resource fruits or resource olive_oil or resource wine or resource flax`
- Tax bonus is due to local slave trade or factionwide supply — only when `slave_trade_building_supply`

</details>


<details>
<summary>What the shorthands in those conditions stand for (15)</summary>

These are the mod's own, quoted from the game files unchanged.

| Shorthand | Stands for |
|---|---|
| `faction_sed_estate_farming` | `factions { paeonia, kush, timbuktu, cappadocia, chrysaoria, cilicians, lycia, pontus, armenia, armenia_minor, colchians, iberians, sophene, commagene, egypt, acarnania, achaea, acragas, aetolia, argos, athens, boeotia, bosporan, byzantium, chersonesus, chios, cius, elis, emporion, gortyn, heraclea_pontica, issa, knossos, kydonia, lyttos, massalia, messene, miletus, olbia, pentapolis, priene, rhodes, selge, sinope, sparta, syracuse, taras, thessaly, trapezus, sarsinates, cyzicus, antigonid, bactria, cyrene, histria, epirus, lysiad, megalopolis, carmo, asta, arse, pergamon, ptolemaic, seleucid, ptolemaic_rebels, seleucid_rebels, seleucid_rebels2, mauryan, indians, volsinii, picentes, sarsinates, bruttians, lucanians, mamertines, messapians, capua, italics, arados, tyre, hasmonean, osrhoene, sidon, characene, atropatene, chorasmia, persis, parni, carthage, gades, roman, romans_julii, roman_rebels_1, roman_rebels_2, roman_senate, bithynia, cabyle, odrysians, }` |
| `no_other_farm` | `no_building_tagged food queued` |
| `nobuilding` | `not hidden_resource nobuild` |
| `not_hills` | `not hidden_resource hills` |
| `not_karst_terrain` | `not hidden_resource karst_terrain` |
| `not_mountains` | `not hidden_resource mountains` |
| `not_small_islands` | `not hidden_resource small_islands_and_rocky_coast` |
| `rainfed_farming_chain` | any one of 2 alternatives — too long to quote here |
| `rainfed_tier_3` | `not_mountains and not hidden_resource steppe and not_karst_terrain` |
| `rainfed_tier_4` | `not_mountains and not hidden_resource steppe and not_karst_terrain and not_small_islands` |
| `rainfed_tier_5` | `not_mountains and not hidden_resource steppe and not_karst_terrain and not_small_islands and not_hills` |
| `requires_gov` | `building_present governmentA or building_present governmentB or building_present governmentC or building_present governmentD or not is_player` |
| `slave_trade_building_supply` | `resource slave_trade or hidden_resource slave_supply_built factionwide` |
| `sulphur_building_supply` | `hidden_resource sulphur_supply_built factionwide` |
| `wet_climate` | `hidden_resource continental or hidden_resource temperate or hidden_resource oceanic or hidden_resource mediterranean or hidden_resource humid_sub_tropical` |

</details>

<!-- TEAM-NOTES -- everything below this line is kept when the wiki is re-imported -->
