# Open Field Pasturing (husbandry)

[← all buildings](/Tarnholm/ris-wiki/wiki/buildings) · [wiki index](/Tarnholm/ris-wiki/wiki/README)

5 levels, each replacing the one before it — you upgrade in place rather than building alongside.

**Open Field Pasturing (Husbandry) → Enclosures (Husbandry) → Breeding Farms (Husbandry) → Great Droveways (Husbandry) → Livestock Estates (Husbandry)**

Pictures are the game's own building art. Where a culture ships none of its own, the game falls back to another culture's, and that is what is shown here.


## Levels at a glance

| | Level | Cost | Build time | Minimum settlement | Upgrades to |
|:-:|---|---:|---:|---|---|
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/roman__open_grazing_fields.png" alt="" width="56"> | Open Field Pasturing (Husbandry) | 900 | 2 | town | Enclosures (Husbandry) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/roman__enclosures.png" alt="" width="56"> | Enclosures (Husbandry) | 2,100 | 4 | large town | Breeding Farms (Husbandry) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/roman__livestock_drive.png" alt="" width="56"> | Breeding Farms (Husbandry) | 4,200 | 6 | city | Great Droveways (Husbandry) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/roman__stockbreeding_estate.png" alt="" width="56"> | Great Droveways (Husbandry) | 6,400 | 8 | large city | Livestock Estates (Husbandry) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/roman__highborn_ranches.png" alt="" width="56"> | Livestock Estates (Husbandry) | 8,500 | 10 | huge city | — |

Costs in denarii, build time in turns.

## Open Field Pasturing (Husbandry)

![Open Field Pasturing (Husbandry)](https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/art/roman__open_grazing_fields.png)

**Unenclosed fields for grazing livestock**

This region boasts many open grasslands that might have been used for growing grain but instead animal grazing has become the dominant land use. While animal husbandry is not as efficient at feeding large numbers of people, it can be very profitable. Simply letting our herds graze freely is also a very easy way of utilizing these lands.

Livestock farms are available here because it is a grassland, small island/rocky coast, river valley or floodplain region. Note that nomadic factions prefer nomadic pastoralism in grassland region instead.

Note on the effects

Some levels of this building chain might have both positive and negative growth modifiers on the same building, this is due to a modding limitation. In these cases, all effects apply. So if it says +3 growth and -0.5 growth, your total growth is +2.5.

Tip: put any building in the building queue (and only that one) and look at the 'Settlement income' and 'Settlement details' tabs to see its complete effects highlighted in green and red.

| | |
|---|---|
| Cost | 900 denarii |
| Build time | 2 turns |
| Minimum settlement | town |
| Upgrades to | Enclosures (Husbandry) |

**Requirements** — all of these must hold before this level can be built.

- the region does not have the hidden resource `nobuild` (`nobuilding`)
- Government Building
- no building tagged `food` is built or queued here (`no_other_farm`)
- `sedentary_animal_husbandry_chain`

<details>
<summary>Show the condition as the game files write it</summary>

- `nobuilding and requires_gov and no_other_farm and sedentary_animal_husbandry_chain`

</details>

**What it does**

- -2 population growth _(player only)_

<details>
<summary>Show 7 effects that apply only in the circumstances shown</summary>

- +3 farming level — only when `not resource livestock`
- +4 farming level — only when `resource livestock`
- -2 population growth — only when `not is_player and building_present_min_level sedentary_animal_husbandry open_grazing_fields`
- +1 trade income — only when `sedentary_trade_animals`
- Additional +1 farming due to resource: livestock — only when `resource livestock`
- Trade bonus 10% due to resources: livestock, sheep, horses — only when `sedentary_trade_animals`
- From tier 2 onwards this line will gain trade bonus 10% due to resource: salt — only when `salt_building_supply`

</details>

## Enclosures (Husbandry)

![Enclosures (Husbandry)](https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/art/roman__enclosures.png)

**Enclosures for managing bigger herds and supporting a meat and dairy industry**

Though open field grazing is an easy way to raise livestock putting up enclosures makes it a lot more clear what belongs to whom and it helps shelter the precious animals from predators and thieves alike. Keeping our herds penned also ensures a reliable source of meat for the town, part of which is salted and cured so that it can keep for winter or be traded to further destinations. While similarly the milk of sheep, cattle and goats is made into prized cheeses.

Livestock farms are available here because it is a grassland, small island/rocky coast, river valley or floodplain region. Note that nomadic factions prefer nomadic pastoralism in grassland region instead.

Note on the effects

Some levels of this building chain might have both positive and negative growth modifiers on the same building, this is due to a modding limitation. In these cases, all effects apply. So if it says +3 growth and -0.5 growth, your total growth is +2.5.

Tip: put any building in the building queue (and only that one) and look at the 'Settlement income' and 'Settlement details' tabs to see its complete effects highlighted in green and red.

| | |
|---|---|
| Cost | 2,100 denarii |
| Build time | 4 turns |
| Minimum settlement | large town |
| Upgrades to | Breeding Farms (Husbandry) |

**Requirements** — all of these must hold before this level can be built.

- the region does not have the hidden resource `nobuild` (`nobuilding`)
- Government Building
- no building tagged `food` is built or queued here (`no_other_farm`)
- `sedentary_animal_husbandry_chain`

<details>
<summary>Show the condition as the game files write it</summary>

- `nobuilding and requires_gov and no_other_farm and sedentary_animal_husbandry_chain`

</details>

**What it does**

- -2 population growth _(player only)_

<details>
<summary>Show 9 effects that apply only in the circumstances shown</summary>

- +4 farming level — only when `not resource livestock`
- +5 farming level — only when `resource livestock`
- -2 population growth — only when `not is_player and building_present_min_level sedentary_animal_husbandry enclosures`
- +1 trade income — only when `salt_building_supply and not sedentary_trade_animals`
- +1 trade income — only when `not salt_building_supply and sedentary_trade_animals`
- +2 trade income — only when `salt_building_supply and sedentary_trade_animals`
- Additional +1 farming due to resource: livestock — only when `resource livestock`
- Trade bonus 10% due to resources: livestock, sheep, horses — only when `sedentary_trade_animals`
- Trade bonus 10% due to resource: salt — only when `salt_building_supply`

</details>

## Breeding Farms (Husbandry)

![Breeding Farms (Husbandry)](https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/art/roman__livestock_drive.png)

**Decicated breeding farms for producing high-quality livestock**

As most animal products are luxuries the best way for this region to increase its exports is to gain a reputation for the highest quality meats, cheeses, wool and riding horses. This requires dedicated breeding farms where the breeding stock with the most desirable traits is preserved from the annual slaughter and where new, ever better, generations of animals are sired.

Livestock farms are available here because it is a grassland, small island/rocky coast, river valley or floodplain region. Note that nomadic factions prefer nomadic pastoralism in grassland region instead.

Note on the effects

Some levels of this building chain might have both positive and negative growth modifiers on the same building, this is due to a modding limitation. In these cases, all effects apply. So if it says +3 growth and -0.5 growth, your total growth is +2.5.

Tip: put any building in the building queue (and only that one) and look at the 'Settlement income' and 'Settlement details' tabs to see its complete effects highlighted in green and red.

| | |
|---|---|
| Cost | 4,200 denarii |
| Build time | 6 turns |
| Minimum settlement | city |
| Upgrades to | Great Droveways (Husbandry) |

**Requirements** — all of these must hold before this level can be built.

- the region does not have the hidden resource `nobuild` (`nobuilding`)
- Government Building
- no building tagged `food` is built or queued here (`no_other_farm`)
- `sedentary_animal_husbandry_chain`

<details>
<summary>Show the condition as the game files write it</summary>

- `nobuilding and requires_gov and no_other_farm and sedentary_animal_husbandry_chain`

</details>

**What it does**

- -3 population growth _(player only)_

<details>
<summary>Show 9 effects that apply only in the circumstances shown</summary>

- +6 farming level — only when `not resource livestock`
- +7 farming level — only when `resource livestock`
- -3 population growth — only when `not is_player and building_present_min_level sedentary_animal_husbandry livestock_drive`
- +1 trade income — only when `salt_building_supply and not sedentary_trade_animals`
- +1 trade income — only when `not salt_building_supply and sedentary_trade_animals`
- +2 trade income — only when `salt_building_supply and sedentary_trade_animals`
- Additional +1 farming due to resource: livestock — only when `resource livestock`
- Trade bonus 10% due to resources: livestock, sheep, horses — only when `sedentary_trade_animals`
- Trade bonus 10% due to resource: salt — only when `salt_building_supply`

</details>

## Great Droveways (Husbandry)

![Great Droveways (Husbandry)](https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/art/roman__stockbreeding_estate.png)

**Annual drive of cattle and other livestock to the cities for consumption**

As this region has come to produce great quantities of meat, an offical route has developed to bring the livestock to the slaughterhouses near the great cities so that the rich can have their meat fresh. Anually great herds of cattle, pigs and even poultry such as geese, are marched down this road like a great hooved and feathered army. An army sent not to conquer but to grace the tables of our urban elites.

Livestock farms are available here because it is a grassland, small island/rocky coast, river valley or floodplain region. Note that nomadic factions prefer nomadic pastoralism in grassland region instead.

Note on the effects

Some levels of this building chain might have both positive and negative growth modifiers on the same building, this is due to a modding limitation. In these cases, all effects apply. So if it says +3 growth and -0.5 growth, your total growth is +2.5.

Tip: put any building in the building queue (and only that one) and look at the 'Settlement income' and 'Settlement details' tabs to see its complete effects highlighted in green and red.

| | |
|---|---|
| Cost | 6,400 denarii |
| Build time | 8 turns |
| Minimum settlement | large city |
| Upgrades to | Livestock Estates (Husbandry) |

**Requirements** — all of these must hold before this level can be built.

- the region does not have the hidden resource `nobuild` (`nobuilding`)
- Government Building
- no building tagged `food` is built or queued here (`no_other_farm`)
- `sedentary_animal_husbandry_chain`
- the region does not have the hidden resource `small_islands_and_rocky_coast` (`not_small_islands`)
- `faction_sed_estate_farming`

<details>
<summary>Show the condition as the game files write it</summary>

- `nobuilding and requires_gov and no_other_farm and sedentary_animal_husbandry_chain and not_small_islands and faction_sed_estate_farming`

</details>

**What it does**

- -5 population growth _(player only)_

<details>
<summary>Show 9 effects that apply only in the circumstances shown</summary>

- +9 farming level — only when `not resource livestock`
- +10 farming level — only when `resource livestock`
- -5 population growth — only when `not is_player and building_present_min_level sedentary_animal_husbandry stockbreeding_estate`
- +1 trade income — only when `salt_building_supply and not sedentary_trade_animals`
- +1 trade income — only when `not salt_building_supply and sedentary_trade_animals`
- +2 trade income — only when `salt_building_supply and sedentary_trade_animals`
- Additional +1 farming due to resource: livestock — only when `resource livestock`
- Trade bonus 10% due to resources: livestock, sheep, horses — only when `sedentary_trade_animals`
- Trade bonus 10% due to resource: salt — only when `salt_building_supply`

</details>

## Livestock Estates (Husbandry)

![Livestock Estates (Husbandry)](https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/art/roman__highborn_ranches.png)

**Elite ranches that produce luxury animal goods for significant profit.**

Where once the Saltus was a word to describe the rough land of herdsmen it has now come to mean the greatest ranches of our most refined nobles. Our noblity no longer just feed from the trough, they have monopolized it as their great livestock estates now dot the once wild countryside. Pigs are raised in great numbers and are brought either live or cured into the cities. Cattle are in ever greater demand as well and this region has risen to meet it. Other estates breed cavalry horses for our armies and some estates even specialize in farming wild game such as boar, deer, rabbits and fowl for the most gourmet banquets.

Livestock farms are available here because it is a grassland, small island/rocky coast, river valley or floodplain region. Note that nomadic factions prefer nomadic pastoralism in grassland region instead.

Note on the effects

Some levels of this building chain might have both positive and negative growth modifiers on the same building, this is due to a modding limitation. In these cases, all effects apply. So if it says +3 growth and -0.5 growth, your total growth is +2.5.

Tip: put any building in the building queue (and only that one) and look at the 'Settlement income' and 'Settlement details' tabs to see its complete effects highlighted in green and red.

_Wording varies by culture: 2 versions of this description exist in the game files._

| | |
|---|---|
| Cost | 8,500 denarii |
| Build time | 10 turns |
| Minimum settlement | huge city |

**Requirements** — all of these must hold before this level can be built.

- the region does not have the hidden resource `nobuild` (`nobuilding`)
- Government Building
- no building tagged `food` is built or queued here (`no_other_farm`)
- `sedentary_animal_husbandry_chain`
- the region does not have the hidden resource `small_islands_and_rocky_coast` and the region does not have the hidden resource `floodplains_delta` (`sedentary_animal_husbandry_tier_5`)
- `faction_sed_estate_farming`

<details>
<summary>Show the condition as the game files write it</summary>

- `nobuilding and requires_gov and no_other_farm and sedentary_animal_husbandry_chain and sedentary_animal_husbandry_tier_5 and faction_sed_estate_farming`

</details>

**What it does**

- -7 population growth _(player only)_
- -1 public order (happiness) _(player only)_

<details>
<summary>Show 10 effects that apply only in the circumstances shown</summary>

- +11 farming level — only when `not resource livestock`
- +12 farming level — only when `resource livestock`
- -7 population growth — only when `not is_player and building_present_min_level sedentary_animal_husbandry highborn_ranches`
- +1 trade income — only when `salt_building_supply and not sedentary_trade_animals`
- +2 trade income — only when `not salt_building_supply and sedentary_trade_animals`
- +3 trade income — only when `salt_building_supply and sedentary_trade_animals`
- Additional +1 farming due to resource: livestock — only when `resource livestock`
- Trade bonus 10% due to resources: livestock, sheep, horses — only when `sedentary_trade_animals`
- Trade bonus 10% due to resource: salt — only when `salt_building_supply`
- -1 public order (happiness) — only when `not is_player and building_present_min_level sedentary_animal_husbandry highborn_ranches`

</details>


<details>
<summary>What the shorthands in those conditions stand for (10)</summary>

These are the mod's own, quoted from the game files unchanged.

| Shorthand | Stands for |
|---|---|
| `faction_sed_estate_farming` | `factions { paeonia, kush, timbuktu, cappadocia, chrysaoria, cilicians, lycia, pontus, armenia, armenia_minor, colchians, iberians, sophene, commagene, egypt, acarnania, achaea, acragas, aetolia, argos, athens, boeotia, bosporan, byzantium, chersonesus, chios, cius, elis, emporion, gortyn, heraclea_pontica, issa, knossos, kydonia, lyttos, massalia, messene, miletus, olbia, pentapolis, priene, rhodes, selge, sinope, sparta, syracuse, taras, thessaly, trapezus, sarsinates, cyzicus, antigonid, bactria, cyrene, histria, epirus, lysiad, megalopolis, carmo, asta, arse, pergamon, ptolemaic, seleucid, ptolemaic_rebels, seleucid_rebels, seleucid_rebels2, mauryan, indians, volsinii, picentes, sarsinates, bruttians, lucanians, mamertines, messapians, capua, italics, arados, tyre, hasmonean, osrhoene, sidon, characene, atropatene, chorasmia, persis, parni, carthage, gades, roman, romans_julii, roman_rebels_1, roman_rebels_2, roman_senate, bithynia, cabyle, odrysians, }` |
| `no_other_farm` | `no_building_tagged food queued` |
| `nobuilding` | `not hidden_resource nobuild` |
| `not_floodplains` | `not hidden_resource floodplains_delta` |
| `not_small_islands` | `not hidden_resource small_islands_and_rocky_coast` |
| `requires_gov` | `building_present governmentA or building_present governmentB or building_present governmentC or building_present governmentD or not is_player` |
| `salt_building_supply` | `resource salt or hidden_resource salt_supply_built factionwide` |
| `sedentary_animal_husbandry_chain` | any one of 4 alternatives — too long to quote here |
| `sedentary_animal_husbandry_tier_5` | `not_small_islands and not_floodplains` |
| `sedentary_trade_animals` | `resource sheep or resource livestock or resource horses` |

</details>

<!-- TEAM-NOTES -- everything below this line is kept when the wiki is re-imported -->
