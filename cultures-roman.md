# Roman

[← all cultures](/Tarnholm/ris-wiki/wiki/cultures) · [all factions](/Tarnholm/ris-wiki/wiki/factions) · [wiki index](/Tarnholm/ris-wiki/wiki/README)

Internal token `roman`, localised from `ROMAN`. **14** factions · **39** of 1,306 provinces at the campaign start · **69** building levels · **3** units

<details>
<summary>Where these answers come from</summary>

**Who is in a culture** is descr_sm_factions.txt, the only file that assigns one. **What a culture lets you build and raise** is read off export_descr_buildings.txt: the word `culture` appears in no `requires` expression in that file, but the engine's faction list takes a culture token as readily as a faction token, and the 22 culture tokens are exactly the tokens in those lists that are not factions and are not `all`. Negated clauses count — blocking something is an effect. **What its settlements look like** comes from descr_cultures.txt and descr_sm_settlements.txt, which disagree about how far up the ladder some cultures go; both are stated. Where nothing in the mod conditions on a culture, the section says so with the number of clauses that were examined.

</details>

## The factions in it

**14** of the 239 factions in descr_sm_factions.txt are Roman. Between them they hold **39** of the 1,306 settlements the campaign file places — **3.0%** of the map at turn 0. 3 of them cannot be played and are documented together on [factions you cannot play](/Tarnholm/ris-wiki/wiki/factions-non-playable).

<details>
<summary>The 14 factions</summary>

| Faction | Provinces at the start | Default belief |
|---|---:|---|
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/symbols/romans_julii.png" alt="" width="24" height="24" style="vertical-align:middle"> [Rome](/Tarnholm/ris-wiki/wiki/factions-romans_julii) | 26 | <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/italic.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [**Italic**](/Tarnholm/ris-wiki/wiki/religions-italic) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/symbols/bruttians.png" alt="" width="24" height="24" style="vertical-align:middle"> [Bruttians](/Tarnholm/ris-wiki/wiki/factions-bruttians) | 2 | <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/italic.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [**Italic**](/Tarnholm/ris-wiki/wiki/religions-italic) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/symbols/lucanians.png" alt="" width="24" height="24" style="vertical-align:middle"> [Lucanians](/Tarnholm/ris-wiki/wiki/factions-lucanians) | 2 | <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/italic.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [**Italic**](/Tarnholm/ris-wiki/wiki/religions-italic) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/symbols/messapians.png" alt="" width="24" height="24" style="vertical-align:middle"> [Messapians](/Tarnholm/ris-wiki/wiki/factions-messapians) | 2 | <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/italic.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [**Italic**](/Tarnholm/ris-wiki/wiki/religions-italic) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/symbols/samnites.png" alt="" width="24" height="24" style="vertical-align:middle"> [Samnites](/Tarnholm/ris-wiki/wiki/factions-samnites) | 2 | <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/italic.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [**Italic**](/Tarnholm/ris-wiki/wiki/religions-italic) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/symbols/capua.png" alt="" width="24" height="24" style="vertical-align:middle"> [Capua](/Tarnholm/ris-wiki/wiki/factions-capua) | 1 | <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/italic.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [**Italic**](/Tarnholm/ris-wiki/wiki/religions-italic) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/symbols/mamertines.png" alt="" width="24" height="24" style="vertical-align:middle"> [Mamertines](/Tarnholm/ris-wiki/wiki/factions-mamertines) | 1 | <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/italic.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [**Italic**](/Tarnholm/ris-wiki/wiki/religions-italic) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/symbols/picentes.png" alt="" width="24" height="24" style="vertical-align:middle"> [Picentes](/Tarnholm/ris-wiki/wiki/factions-picentes) | 1 | <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/italic.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [**Italic**](/Tarnholm/ris-wiki/wiki/religions-italic) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/symbols/sarsinates.png" alt="" width="24" height="24" style="vertical-align:middle"> [Sarsinates](/Tarnholm/ris-wiki/wiki/factions-sarsinates) | 1 | <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/italic.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [**Italic**](/Tarnholm/ris-wiki/wiki/religions-italic) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/symbols/volsinii.png" alt="" width="24" height="24" style="vertical-align:middle"> [Volsinii](/Tarnholm/ris-wiki/wiki/factions-volsinii) | 1 | <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/italic.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [**Italic**](/Tarnholm/ris-wiki/wiki/religions-italic) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/symbols/italics.png" alt="" width="24" height="24" style="vertical-align:middle"> [Italics](/Tarnholm/ris-wiki/wiki/factions-italics) | — | <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/italic.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [**Italic**](/Tarnholm/ris-wiki/wiki/religions-italic) |
| [Roman Rebels](/Tarnholm/ris-wiki/wiki/factions-non-playable) | — | <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/italic.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [**Italic**](/Tarnholm/ris-wiki/wiki/religions-italic) |
| [Roman Rebels](/Tarnholm/ris-wiki/wiki/factions-non-playable) | — | <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/italic.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [**Italic**](/Tarnholm/ris-wiki/wiki/religions-italic) |
| [S.P.Q.R.](/Tarnholm/ris-wiki/wiki/factions-non-playable) | — | <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/italic.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [**Italic**](/Tarnholm/ris-wiki/wiki/religions-italic) |

</details>

## What its factions believe

descr_sm_factions.txt gives every faction a `default religion`. All 14 Roman factions carry the same one. Culture and belief are separate axes in RIS: a culture does not fix a belief.

| Belief | Factions | Who |
|---|---:|---|
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/italic.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [**Italic**](/Tarnholm/ris-wiki/wiki/religions-italic) | 14 | Rome, Bruttians, Lucanians, Messapians, Samnites, Capua, Mamertines, Picentes, Sarsinates, Volsinii, Italics, Roman Rebels, Roman Rebels, The Roman Senate |

## What its settlements look like

descr_sm_settlements.txt gives this culture its own strategy-map buildings: **6** of the 6 rungs have a block, with **19** wall models between them, drawn from the `roman` model set.

Every rung of the ladder has a block, so nothing is missing between the two files for this culture.

<details>
<summary>What is drawn at each size (6)</summary>

| Size | Buildings model | Wall models | UI card |
|---|---|---:|---|
| [Village](/Tarnholm/ris-wiki/wiki/sizes-village) | `roman_village_buildings.CAS` | — | `graeco-roman_village.tga` |
| [Town](/Tarnholm/ris-wiki/wiki/sizes-town) | `roman_town_buildings.CAS` | 3 | `graeco-roman_town.tga` |
| [Large town](/Tarnholm/ris-wiki/wiki/sizes-large_town) | `roman_large_town_buildings.CAS` | 3 | `graeco-roman_large_town.tga` |
| [City](/Tarnholm/ris-wiki/wiki/sizes-city) | `roman_city_buildings.CAS` | 4 | `graeco-roman_city.tga` |
| [Large city](/Tarnholm/ris-wiki/wiki/sizes-large_city) | `roman_large_city_buildings.CAS` | 4 | `graeco-roman_large_city.tga` |
| [Huge city](/Tarnholm/ris-wiki/wiki/sizes-huge_city) | `roman_huge_city_buildings.CAS` | 5 | `graeco-roman_huge_city.tga` |

</details>

descr_cultures.txt declares a settlement card of its own for **6** sizes, from the `roman` UI art family, and none of those files is in the mod folder — they resolve into the base game's packed data, which these pages do not read.

Its fort and watchtower are drawn from the same `roman` art, with the `watchtower_roman.CAS` watchtower model.

## How far its settlements can grow

descr_cultures.txt gives this culture the ladder [Village](/Tarnholm/ris-wiki/wiki/sizes-village) < [Town](/Tarnholm/ris-wiki/wiki/sizes-town) < [Large town](/Tarnholm/ris-wiki/wiki/sizes-large_town) < [City](/Tarnholm/ris-wiki/wiki/sizes-city) < [Large city](/Tarnholm/ris-wiki/wiki/sizes-large_city) < [Huge city](/Tarnholm/ris-wiki/wiki/sizes-huge_city), topping out at **Huge city**.
Every one of the 22 cultures declares the same six rungs with the same population figures, so this is not something that tells one culture from another. The numbers are on the [settlement size pages](/Tarnholm/ris-wiki/wiki/sizes).

Its unrest factors are squalor rate **2300**, overcrowding rate **500**, capital distance multiplier **0.2**, which is what all 22 cultures declare.

## What it lets you build

### Government levels — 0

_No government level names this culture. All 4 levels of the 4 government chains were checked._

### Other building levels — 69

<details>
<summary>The 69 levels</summary>

| | Level | Chain |
|:-:|---|---|
|  | [**Academy (Civic)**](/Tarnholm/ris-wiki/wiki/buildings-academic) | [Academies](/Tarnholm/ris-wiki/wiki/buildings-academic) |
|  | [**Acropolis of Athens**](/Tarnholm/ris-wiki/wiki/buildings-temples_unique) | [Unique Buildings](/Tarnholm/ris-wiki/wiki/buildings-temples_unique) |
|  | [**Breeding Farms (Husbandry)**](/Tarnholm/ris-wiki/wiki/buildings-sedentary_animal_husbandry) | [Open Field Pasturing (husbandry)](/Tarnholm/ris-wiki/wiki/buildings-sedentary_animal_husbandry) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/roman__temple_unique_sp2.png" alt="" width="32"> | [**Capitoline Temple of Jupiter Optimus Maximus**](/Tarnholm/ris-wiki/wiki/buildings-temples_unique) | [Unique Buildings](/Tarnholm/ris-wiki/wiki/buildings-temples_unique) |
|  | [**Court of Law (Civic)**](/Tarnholm/ris-wiki/wiki/buildings-justice_court) | [Justice System](/Tarnholm/ris-wiki/wiki/buildings-justice_court) |
|  | [**Crop Rotation (Crops)**](/Tarnholm/ris-wiki/wiki/buildings-rainfed_farming) | [Rainfed Farming (crops)](/Tarnholm/ris-wiki/wiki/buildings-rainfed_farming) |
|  | [**Dockyard**](/Tarnholm/ris-wiki/wiki/buildings-port_buildings) | [Ports](/Tarnholm/ris-wiki/wiki/buildings-port_buildings) |
|  | [**Drainage Pumps (Crops)**](/Tarnholm/ris-wiki/wiki/buildings-marsh_reclamation) | [Marshland Reclamation Farming (crops)](/Tarnholm/ris-wiki/wiki/buildings-marsh_reclamation) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/roman__enclosures.png" alt="" width="32"> | [**Enclosures (Husbandry)**](/Tarnholm/ris-wiki/wiki/buildings-sedentary_animal_husbandry) | [Open Field Pasturing (husbandry)](/Tarnholm/ris-wiki/wiki/buildings-sedentary_animal_husbandry) |
|  | [**Epic Stone Wall**](/Tarnholm/ris-wiki/wiki/buildings-defenses) | [Walls](/Tarnholm/ris-wiki/wiki/buildings-defenses) |
|  | [**Extensive Sulphur Mine (Industry)**](/Tarnholm/ris-wiki/wiki/buildings-sulphur_industry) | [Sulphur Industry](/Tarnholm/ris-wiki/wiki/buildings-sulphur_industry) |
|  | [**Fine Glassware Artisans (Urban)**](/Tarnholm/ris-wiki/wiki/buildings-glass_production) | [Glass Industry](/Tarnholm/ris-wiki/wiki/buildings-glass_production) |
|  | [**Garum Factory (Urban)**](/Tarnholm/ris-wiki/wiki/buildings-salted_fish) | [Fish Salting Industry](/Tarnholm/ris-wiki/wiki/buildings-salted_fish) |
|  | [**Glassware Workshop (Urban)**](/Tarnholm/ris-wiki/wiki/buildings-glass_production) | [Glass Industry](/Tarnholm/ris-wiki/wiki/buildings-glass_production) |
|  | [**Great Academy (Civic)**](/Tarnholm/ris-wiki/wiki/buildings-academic) | [Academies](/Tarnholm/ris-wiki/wiki/buildings-academic) |
|  | [**Great Bathhouse (Sanitation)**](/Tarnholm/ris-wiki/wiki/buildings-health) | [Sanitation](/Tarnholm/ris-wiki/wiki/buildings-health) |
|  | [**Great Droveways (Husbandry)**](/Tarnholm/ris-wiki/wiki/buildings-sedentary_animal_husbandry) | [Open Field Pasturing (husbandry)](/Tarnholm/ris-wiki/wiki/buildings-sedentary_animal_husbandry) |
|  | [**Great Estates (Crops)**](/Tarnholm/ris-wiki/wiki/buildings-rainfed_farming) | [Rainfed Farming (crops)](/Tarnholm/ris-wiki/wiki/buildings-rainfed_farming) |
|  | [**Great Forum**](/Tarnholm/ris-wiki/wiki/buildings-market) | [Traders](/Tarnholm/ris-wiki/wiki/buildings-market) |
|  | [**Great Mint (Civic)**](/Tarnholm/ris-wiki/wiki/buildings-centralized_mint) | [Centralized Mint](/Tarnholm/ris-wiki/wiki/buildings-centralized_mint) |
|  | [**Great Theatre (Leisure)**](/Tarnholm/ris-wiki/wiki/buildings-theatres) | [Theatre & Music](/Tarnholm/ris-wiki/wiki/buildings-theatres) |
|  | [**Great Treasury**](/Tarnholm/ris-wiki/wiki/buildings-capital_treasury) | [Capital Treasury](/Tarnholm/ris-wiki/wiki/buildings-capital_treasury) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/roman__highways.png" alt="" width="32"> | [**Highways**](/Tarnholm/ris-wiki/wiki/buildings-hinterland_roads) | [Roads](/Tarnholm/ris-wiki/wiki/buildings-hinterland_roads) |
|  | [**Hippodrome (Leisure)**](/Tarnholm/ris-wiki/wiki/buildings-racing_stadium) | [Racing & Athletics](/Tarnholm/ris-wiki/wiki/buildings-racing_stadium) |
|  | [**Huge Hippodrome (Leisure)**](/Tarnholm/ris-wiki/wiki/buildings-racing_stadium) | [Racing & Athletics](/Tarnholm/ris-wiki/wiki/buildings-racing_stadium) |
|  | [**Imperial Treasury**](/Tarnholm/ris-wiki/wiki/buildings-capital_treasury) | [Capital Treasury](/Tarnholm/ris-wiki/wiki/buildings-capital_treasury) |
|  | [**Irrigated Great Estates (Crops)**](/Tarnholm/ris-wiki/wiki/buildings-irrigated_farming) | [Irrigated Farming (crops)](/Tarnholm/ris-wiki/wiki/buildings-irrigated_farming) |
|  | [**Irrigation Aqueducts (Crops)**](/Tarnholm/ris-wiki/wiki/buildings-irrigated_farming) | [Irrigated Farming (crops)](/Tarnholm/ris-wiki/wiki/buildings-irrigated_farming) |
|  | [**Karahunj**](/Tarnholm/ris-wiki/wiki/buildings-temples_unique) | [Unique Buildings](/Tarnholm/ris-wiki/wiki/buildings-temples_unique) |
|  | [**Kogaionon**](/Tarnholm/ris-wiki/wiki/buildings-temples_unique) | [Unique Buildings](/Tarnholm/ris-wiki/wiki/buildings-temples_unique) |
|  | [**Large Forum**](/Tarnholm/ris-wiki/wiki/buildings-market) | [Traders](/Tarnholm/ris-wiki/wiki/buildings-market) |
|  | [**Large Stone Wall**](/Tarnholm/ris-wiki/wiki/buildings-defenses) | [Walls](/Tarnholm/ris-wiki/wiki/buildings-defenses) |
|  | [**Livestock Estates (Husbandry)**](/Tarnholm/ris-wiki/wiki/buildings-sedentary_animal_husbandry) | [Open Field Pasturing (husbandry)](/Tarnholm/ris-wiki/wiki/buildings-sedentary_animal_husbandry) |
|  | [**Local Mint (Civic)**](/Tarnholm/ris-wiki/wiki/buildings-autonomous_mint) | [Local Mint](/Tarnholm/ris-wiki/wiki/buildings-autonomous_mint) |
|  | [**Lowland Deforestation (Crops)**](/Tarnholm/ris-wiki/wiki/buildings-shifting_cultivation) | [Forest Clearance Farming (crops)](/Tarnholm/ris-wiki/wiki/buildings-shifting_cultivation) |
|  | [**Magnificent Court of Law (Civic)**](/Tarnholm/ris-wiki/wiki/buildings-justice_court) | [Justice System](/Tarnholm/ris-wiki/wiki/buildings-justice_court) |
|  | [**Marble Exports (Industry)**](/Tarnholm/ris-wiki/wiki/buildings-marble_production) | [Marble Extraction](/Tarnholm/ris-wiki/wiki/buildings-marble_production) |
|  | [**Marble Quarry (Industry)**](/Tarnholm/ris-wiki/wiki/buildings-marble_production) | [Marble Extraction](/Tarnholm/ris-wiki/wiki/buildings-marble_production) |
|  | [**Marsh Drainage Channels (Crops)**](/Tarnholm/ris-wiki/wiki/buildings-marsh_reclamation) | [Marshland Reclamation Farming (crops)](/Tarnholm/ris-wiki/wiki/buildings-marsh_reclamation) |
|  | [**Murex Snail Collectors (Industry)**](/Tarnholm/ris-wiki/wiki/buildings-purple_dye_production) | [Purple Dye Industry](/Tarnholm/ris-wiki/wiki/buildings-purple_dye_production) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/roman__open_grazing_fields.png" alt="" width="32"> | [**Open Field Pasturing (Husbandry)**](/Tarnholm/ris-wiki/wiki/buildings-sedentary_animal_husbandry) | [Open Field Pasturing (husbandry)](/Tarnholm/ris-wiki/wiki/buildings-sedentary_animal_husbandry) |
|  | [**Paradise of Daphne**](/Tarnholm/ris-wiki/wiki/buildings-temples_unique) | [Unique Buildings](/Tarnholm/ris-wiki/wiki/buildings-temples_unique) |
|  | [**Parchment Exports (Urban)**](/Tarnholm/ris-wiki/wiki/buildings-hides_industry) | [Hides Industry](/Tarnholm/ris-wiki/wiki/buildings-hides_industry) |
|  | [**Parchment Maker (Urban)**](/Tarnholm/ris-wiki/wiki/buildings-hides_industry) | [Hides Industry](/Tarnholm/ris-wiki/wiki/buildings-hides_industry) |
|  | [**Persepolis**](/Tarnholm/ris-wiki/wiki/buildings-temples_unique) | [Unique Buildings](/Tarnholm/ris-wiki/wiki/buildings-temples_unique) |
|  | [**Pillars of Herakles**](/Tarnholm/ris-wiki/wiki/buildings-temples_unique) | [Unique Buildings](/Tarnholm/ris-wiki/wiki/buildings-temples_unique) |
|  | [**Purple Dye Exports (Industry)**](/Tarnholm/ris-wiki/wiki/buildings-purple_dye_production) | [Purple Dye Industry](/Tarnholm/ris-wiki/wiki/buildings-purple_dye_production) |
|  | [**Purple Dye Factory (Industry)**](/Tarnholm/ris-wiki/wiki/buildings-purple_dye_production) | [Purple Dye Industry](/Tarnholm/ris-wiki/wiki/buildings-purple_dye_production) |
|  | [**Purple Dye Works (Industry)**](/Tarnholm/ris-wiki/wiki/buildings-purple_dye_production) | [Purple Dye Industry](/Tarnholm/ris-wiki/wiki/buildings-purple_dye_production) |
|  | [**Reclaimed land Estates (Crops)**](/Tarnholm/ris-wiki/wiki/buildings-marsh_reclamation) | [Marshland Reclamation Farming (crops)](/Tarnholm/ris-wiki/wiki/buildings-marsh_reclamation) |
|  | [**Reclaimed Woodland Estates (Crops)**](/Tarnholm/ris-wiki/wiki/buildings-shifting_cultivation) | [Forest Clearance Farming (crops)](/Tarnholm/ris-wiki/wiki/buildings-shifting_cultivation) |
|  | [**Reclamation Embankments (Crops)**](/Tarnholm/ris-wiki/wiki/buildings-marsh_reclamation) | [Marshland Reclamation Farming (crops)](/Tarnholm/ris-wiki/wiki/buildings-marsh_reclamation) |
|  | [**River Diversion Dyke (Crops)**](/Tarnholm/ris-wiki/wiki/buildings-marsh_reclamation) | [Marshland Reclamation Farming (crops)](/Tarnholm/ris-wiki/wiki/buildings-marsh_reclamation) |
|  | [**Rotational Grove Fields (Crops)**](/Tarnholm/ris-wiki/wiki/buildings-shifting_cultivation) | [Forest Clearance Farming (crops)](/Tarnholm/ris-wiki/wiki/buildings-shifting_cultivation) |
|  | [**Sanctuary of Asklepios**](/Tarnholm/ris-wiki/wiki/buildings-temples_unique) | [Unique Buildings](/Tarnholm/ris-wiki/wiki/buildings-temples_unique) |
|  | [**Small School (Civic)**](/Tarnholm/ris-wiki/wiki/buildings-academic) | [Academies](/Tarnholm/ris-wiki/wiki/buildings-academic) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/roman__treasury.png" alt="" width="32"> | [**Small Treasury**](/Tarnholm/ris-wiki/wiki/buildings-capital_treasury) | [Capital Treasury](/Tarnholm/ris-wiki/wiki/buildings-capital_treasury) |
|  | [**State Mint (Civic)**](/Tarnholm/ris-wiki/wiki/buildings-centralized_mint) | [Centralized Mint](/Tarnholm/ris-wiki/wiki/buildings-centralized_mint) |
|  | [**Stonehenge**](/Tarnholm/ris-wiki/wiki/buildings-temples_unique) | [Unique Buildings](/Tarnholm/ris-wiki/wiki/buildings-temples_unique) |
|  | [**Sulphur Fumigant Exports (Industry)**](/Tarnholm/ris-wiki/wiki/buildings-sulphur_industry) | [Sulphur Industry](/Tarnholm/ris-wiki/wiki/buildings-sulphur_industry) |
|  | [**The Carnac Stones**](/Tarnholm/ris-wiki/wiki/buildings-temples_unique) | [Unique Buildings](/Tarnholm/ris-wiki/wiki/buildings-temples_unique) |
|  | [**The Oracle of Amon at Siwa**](/Tarnholm/ris-wiki/wiki/buildings-temples_unique) | [Unique Buildings](/Tarnholm/ris-wiki/wiki/buildings-temples_unique) |
|  | [**The Oracle of Delphi**](/Tarnholm/ris-wiki/wiki/buildings-temples_unique) | [Unique Buildings](/Tarnholm/ris-wiki/wiki/buildings-temples_unique) |
|  | [**The Oracle of Dodona**](/Tarnholm/ris-wiki/wiki/buildings-temples_unique) | [Unique Buildings](/Tarnholm/ris-wiki/wiki/buildings-temples_unique) |
|  | [**The Second Temple of Yahweh at Jerusalem**](/Tarnholm/ris-wiki/wiki/buildings-temples_unique) | [Unique Buildings](/Tarnholm/ris-wiki/wiki/buildings-temples_unique) |
|  | [**The Temple of Anahita at Ecbatana**](/Tarnholm/ris-wiki/wiki/buildings-temples_unique) | [Unique Buildings](/Tarnholm/ris-wiki/wiki/buildings-temples_unique) |
|  | [**The Tophet of Carthage**](/Tarnholm/ris-wiki/wiki/buildings-temples_unique) | [Unique Buildings](/Tarnholm/ris-wiki/wiki/buildings-temples_unique) |
|  | [**Theatre (Leisure)**](/Tarnholm/ris-wiki/wiki/buildings-theatres) | [Theatre & Music](/Tarnholm/ris-wiki/wiki/buildings-theatres) |
|  | [**Treasury**](/Tarnholm/ris-wiki/wiki/buildings-capital_treasury) | [Capital Treasury](/Tarnholm/ris-wiki/wiki/buildings-capital_treasury) |

</details>

### What it blocks — 5

**5** building levels are written so that being Roman rules them out: [**Farms**](/Tarnholm/ris-wiki/wiki/buildings-farms), [**Farms+1**](/Tarnholm/ris-wiki/wiki/buildings-farms), [**Farms+2**](/Tarnholm/ris-wiki/wiki/buildings-farms), [**Farms+3**](/Tarnholm/ris-wiki/wiki/buildings-farms), [**Farms+4**](/Tarnholm/ris-wiki/wiki/buildings-farms).

## What it lets you raise

**3** unit types name this culture in a recruitment gate, out of the 744 distinct units the mod's 29,752 `recruit` lines name. These are the ones open to a Roman faction *because* it is Roman — a faction's own roster and the regional units it can raise where it holds the right province are on its own page.

| | Unit | Raised at |
|:-:|---|---|
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/cards/naval_bireme.png" alt="" width="41" height="56"> | [**Biremes**](/Tarnholm/ris-wiki/wiki/units-naval_bireme) | [**Trade Port**](/Tarnholm/ris-wiki/wiki/buildings-port_buildings), [**Shipwright**](/Tarnholm/ris-wiki/wiki/buildings-port_buildings), [**Dockyard**](/Tarnholm/ris-wiki/wiki/buildings-port_buildings) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/cards/naval_quinquireme.png" alt="" width="41" height="56"> | [**Quinquiremes**](/Tarnholm/ris-wiki/wiki/units-naval_quinquireme) | [**Shipwright**](/Tarnholm/ris-wiki/wiki/buildings-port_buildings), [**Dockyard**](/Tarnholm/ris-wiki/wiki/buildings-port_buildings) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/cards/naval_trireme.png" alt="" width="41" height="56"> | [**Triremes**](/Tarnholm/ris-wiki/wiki/units-naval_trireme) | [**Trade Port**](/Tarnholm/ris-wiki/wiki/buildings-port_buildings), [**Shipwright**](/Tarnholm/ris-wiki/wiki/buildings-port_buildings), [**Dockyard**](/Tarnholm/ris-wiki/wiki/buildings-port_buildings) |



## Numbers keyed on it

**112** numeric effects are granted specifically because a settlement's owner is Roman.

<details>
<summary>The 112 effects</summary>

| Effect | Where |
|---|---|
| can recruit diplomat | [**Academy (Civic)**](/Tarnholm/ris-wiki/wiki/buildings-academic) |
| diplomat limit 1 to +4 | [**Academy (Civic)**](/Tarnholm/ris-wiki/wiki/buildings-academic) |
| Italic belief +2 | [**Academy (Civic)**](/Tarnholm/ris-wiki/wiki/buildings-academic) |
| Italic belief +2 | [**Amber Exports (Urban)**](/Tarnholm/ris-wiki/wiki/buildings-amber_trader) |
| Italic belief +5 | [**Amphitheatre (Leisure)**](/Tarnholm/ris-wiki/wiki/buildings-amphitheatres) |
| Italic belief +2 | [**Aqueduct (Sanitation)**](/Tarnholm/ris-wiki/wiki/buildings-health) |
| Italic belief +3 | [**Arena (Leisure)**](/Tarnholm/ris-wiki/wiki/buildings-amphitheatres) |
| public order (happiness) +2 | [**Awesome Temple**](/Tarnholm/ris-wiki/wiki/buildings-temples_standard) |
| Italic belief +8 | [**Awesome Temple**](/Tarnholm/ris-wiki/wiki/buildings-temples_standard) |
| taxable income +10 to +15 | [**Baking Guild (Urban)**](/Tarnholm/ris-wiki/wiki/buildings-grain_industry) |
| population growth +2 | [**Brewing Quarter (Urban)**](/Tarnholm/ris-wiki/wiki/buildings-grain_industry) |
| taxable income +6 to +10 | [**Brewing Quarter (Urban)**](/Tarnholm/ris-wiki/wiki/buildings-grain_industry) |
| public order (happiness) +4 to +6 | [**Capitoline Temple of Jupiter Optimus Maximus**](/Tarnholm/ris-wiki/wiki/buildings-temples_unique) |
| Italic belief +8 | [**Colosseum (Leisure)**](/Tarnholm/ris-wiki/wiki/buildings-amphitheatres) |
| public order (happiness) +2 | [**Court of Law (Civic)**](/Tarnholm/ris-wiki/wiki/buildings-justice_court) |
| public order (law) +3 to +5 | [**Court of Law (Civic)**](/Tarnholm/ris-wiki/wiki/buildings-justice_court) |
| Aeolian belief +1 | [**Court of Law (Civic)**](/Tarnholm/ris-wiki/wiki/buildings-justice_court) |
| Arcadian belief +1 | [**Court of Law (Civic)**](/Tarnholm/ris-wiki/wiki/buildings-justice_court) |
| Armenian belief +1 | [**Court of Law (Civic)**](/Tarnholm/ris-wiki/wiki/buildings-justice_court) |
| Bosporan belief +1 | [**Court of Law (Civic)**](/Tarnholm/ris-wiki/wiki/buildings-justice_court) |
| Cappadocian belief +1 | [**Court of Law (Civic)**](/Tarnholm/ris-wiki/wiki/buildings-justice_court) |
| Carian belief +1 | [**Court of Law (Civic)**](/Tarnholm/ris-wiki/wiki/buildings-justice_court) |
| Cilician belief +1 | [**Court of Law (Civic)**](/Tarnholm/ris-wiki/wiki/buildings-justice_court) |
| Dorian belief +1 | [**Court of Law (Civic)**](/Tarnholm/ris-wiki/wiki/buildings-justice_court) |
| Epirote belief +1 | [**Court of Law (Civic)**](/Tarnholm/ris-wiki/wiki/buildings-justice_court) |
| Greco-Bactrian belief +1 | [**Court of Law (Civic)**](/Tarnholm/ris-wiki/wiki/buildings-justice_court) |
| Indian belief +1 | [**Court of Law (Civic)**](/Tarnholm/ris-wiki/wiki/buildings-justice_court) |
| Ionian belief +1 | [**Court of Law (Civic)**](/Tarnholm/ris-wiki/wiki/buildings-justice_court) |
| Iranian belief +1 | [**Court of Law (Civic)**](/Tarnholm/ris-wiki/wiki/buildings-justice_court) |
| Italic belief +1 | [**Court of Law (Civic)**](/Tarnholm/ris-wiki/wiki/buildings-justice_court) |
| Judaean belief +1 | [**Court of Law (Civic)**](/Tarnholm/ris-wiki/wiki/buildings-justice_court) |
| Lycian belief +1 | [**Court of Law (Civic)**](/Tarnholm/ris-wiki/wiki/buildings-justice_court) |
| Macedonian belief +1 | [**Court of Law (Civic)**](/Tarnholm/ris-wiki/wiki/buildings-justice_court) |
| Mesopotamian belief +1 | [**Court of Law (Civic)**](/Tarnholm/ris-wiki/wiki/buildings-justice_court) |
| Assyrian belief +1 | [**Court of Law (Civic)**](/Tarnholm/ris-wiki/wiki/buildings-justice_court) |
| Northwest Greek belief +1 | [**Court of Law (Civic)**](/Tarnholm/ris-wiki/wiki/buildings-justice_court) |
| Paphlagonian belief +1 | [**Court of Law (Civic)**](/Tarnholm/ris-wiki/wiki/buildings-justice_court) |
| Phoenician belief +1 | [**Court of Law (Civic)**](/Tarnholm/ris-wiki/wiki/buildings-justice_court) |
| Pisidian belief +1 | [**Court of Law (Civic)**](/Tarnholm/ris-wiki/wiki/buildings-justice_court) |
| can recruit diplomat | [**Great Academy (Civic)**](/Tarnholm/ris-wiki/wiki/buildings-academic) |
| diplomat limit 2 to +5 | [**Great Academy (Civic)**](/Tarnholm/ris-wiki/wiki/buildings-academic) |
| Italic belief +3 | [**Great Academy (Civic)**](/Tarnholm/ris-wiki/wiki/buildings-academic) |
| Italic belief +4 | [**Great Bathhouse (Sanitation)**](/Tarnholm/ris-wiki/wiki/buildings-health) |
| public order (law) +1 to +2 | [**Great Mint (Civic)**](/Tarnholm/ris-wiki/wiki/buildings-centralized_mint) |
| taxable income +14 to +20 | [**Great Mint (Civic)**](/Tarnholm/ris-wiki/wiki/buildings-centralized_mint) |
| trade income +2 to +3 | [**Great Mint (Civic)**](/Tarnholm/ris-wiki/wiki/buildings-centralized_mint) |
| public order (happiness) +7 | [**Great Theatre (Leisure)**](/Tarnholm/ris-wiki/wiki/buildings-theatres) |
| Italic belief +9 | [**Great Theatre (Leisure)**](/Tarnholm/ris-wiki/wiki/buildings-theatres) |
| Italic belief +2 | [**Hippodrome (Leisure)**](/Tarnholm/ris-wiki/wiki/buildings-racing_stadium) |
| Italic belief +16 | [**Homeland**](/Tarnholm/ris-wiki/wiki/buildings-governmentd) |
| Italic belief +3 | [**Huge Hippodrome (Leisure)**](/Tarnholm/ris-wiki/wiki/buildings-racing_stadium) |
| trade income +1 | [**Hunting Grounds (Rural)**](/Tarnholm/ris-wiki/wiki/buildings-hunters) |
| Italic belief +4 to +16 | [**Large Colony**](/Tarnholm/ris-wiki/wiki/buildings-colony) |
| public order (happiness) +1 | [**Large Temple**](/Tarnholm/ris-wiki/wiki/buildings-temples_standard) |
| Italic belief +6 | [**Large Temple**](/Tarnholm/ris-wiki/wiki/buildings-temples_standard) |
| can recruit diplomat | [**Library of Pergamum**](/Tarnholm/ris-wiki/wiki/buildings-academic) |
| diplomat limit 1 to +4 | [**Library of Pergamum**](/Tarnholm/ris-wiki/wiki/buildings-academic) |
| public order (happiness) +4 | [**Local Mint (Civic)**](/Tarnholm/ris-wiki/wiki/buildings-autonomous_mint) |
| public order (law) -1 | [**Local Mint (Civic)**](/Tarnholm/ris-wiki/wiki/buildings-autonomous_mint) |
| taxable income +6 to +10 | [**Local Mint (Civic)**](/Tarnholm/ris-wiki/wiki/buildings-autonomous_mint) |
| trade income +2 to +3 | [**Local Mint (Civic)**](/Tarnholm/ris-wiki/wiki/buildings-autonomous_mint) |
| public order (happiness) +2 | [**Magnificent Court of Law (Civic)**](/Tarnholm/ris-wiki/wiki/buildings-justice_court) |
| public order (law) +3 to +7 | [**Magnificent Court of Law (Civic)**](/Tarnholm/ris-wiki/wiki/buildings-justice_court) |
| Aeolian belief +2 | [**Magnificent Court of Law (Civic)**](/Tarnholm/ris-wiki/wiki/buildings-justice_court) |
| Arcadian belief +2 | [**Magnificent Court of Law (Civic)**](/Tarnholm/ris-wiki/wiki/buildings-justice_court) |
| Armenian belief +2 | [**Magnificent Court of Law (Civic)**](/Tarnholm/ris-wiki/wiki/buildings-justice_court) |
| Bosporan belief +2 | [**Magnificent Court of Law (Civic)**](/Tarnholm/ris-wiki/wiki/buildings-justice_court) |
| Cappadocian belief +2 | [**Magnificent Court of Law (Civic)**](/Tarnholm/ris-wiki/wiki/buildings-justice_court) |
| Carian belief +2 | [**Magnificent Court of Law (Civic)**](/Tarnholm/ris-wiki/wiki/buildings-justice_court) |
| Cilician belief +2 | [**Magnificent Court of Law (Civic)**](/Tarnholm/ris-wiki/wiki/buildings-justice_court) |
| Dorian belief +2 | [**Magnificent Court of Law (Civic)**](/Tarnholm/ris-wiki/wiki/buildings-justice_court) |
| Epirote belief +2 | [**Magnificent Court of Law (Civic)**](/Tarnholm/ris-wiki/wiki/buildings-justice_court) |
| Greco-Bactrian belief +2 | [**Magnificent Court of Law (Civic)**](/Tarnholm/ris-wiki/wiki/buildings-justice_court) |
| Indian belief +2 | [**Magnificent Court of Law (Civic)**](/Tarnholm/ris-wiki/wiki/buildings-justice_court) |
| Ionian belief +2 | [**Magnificent Court of Law (Civic)**](/Tarnholm/ris-wiki/wiki/buildings-justice_court) |
| Iranian belief +2 | [**Magnificent Court of Law (Civic)**](/Tarnholm/ris-wiki/wiki/buildings-justice_court) |
| Italic belief +2 | [**Magnificent Court of Law (Civic)**](/Tarnholm/ris-wiki/wiki/buildings-justice_court) |
| Judaean belief +2 | [**Magnificent Court of Law (Civic)**](/Tarnholm/ris-wiki/wiki/buildings-justice_court) |
| Lycian belief +2 | [**Magnificent Court of Law (Civic)**](/Tarnholm/ris-wiki/wiki/buildings-justice_court) |
| Macedonian belief +2 | [**Magnificent Court of Law (Civic)**](/Tarnholm/ris-wiki/wiki/buildings-justice_court) |
| Mesopotamian belief +2 | [**Magnificent Court of Law (Civic)**](/Tarnholm/ris-wiki/wiki/buildings-justice_court) |
| Assyrian belief +2 | [**Magnificent Court of Law (Civic)**](/Tarnholm/ris-wiki/wiki/buildings-justice_court) |
| Northwest Greek belief +2 | [**Magnificent Court of Law (Civic)**](/Tarnholm/ris-wiki/wiki/buildings-justice_court) |
| Paphlagonian belief +2 | [**Magnificent Court of Law (Civic)**](/Tarnholm/ris-wiki/wiki/buildings-justice_court) |
| Phoenician belief +2 | [**Magnificent Court of Law (Civic)**](/Tarnholm/ris-wiki/wiki/buildings-justice_court) |
| Pisidian belief +2 | [**Magnificent Court of Law (Civic)**](/Tarnholm/ris-wiki/wiki/buildings-justice_court) |
| can recruit diplomat | [**Mouseion and the Great Library**](/Tarnholm/ris-wiki/wiki/buildings-academic) |
| diplomat limit 1 to +4 | [**Mouseion and the Great Library**](/Tarnholm/ris-wiki/wiki/buildings-academic) |
| Italic belief +5 | [**Odeon (Leisure)**](/Tarnholm/ris-wiki/wiki/buildings-theatres) |
| public order (happiness) +2 | [**Pantheion**](/Tarnholm/ris-wiki/wiki/buildings-temples_standard) |
| Italic belief +1 to +10 | [**Pantheion**](/Tarnholm/ris-wiki/wiki/buildings-temples_standard) |
| can recruit diplomat | [**Plato's Academy**](/Tarnholm/ris-wiki/wiki/buildings-academic) |
| diplomat limit 1 to +4 | [**Plato's Academy**](/Tarnholm/ris-wiki/wiki/buildings-academic) |
| Italic belief +2 | [**Public Baths (Sanitation)**](/Tarnholm/ris-wiki/wiki/buildings-health) |
| Italic belief +1 | [**Racing Course (Leisure)**](/Tarnholm/ris-wiki/wiki/buildings-racing_stadium) |
| Italic belief +16 | [**Region Information Scroll**](/Tarnholm/ris-wiki/wiki/buildings-hinterland_region) |
| public order (happiness) +1 | [**Shrine**](/Tarnholm/ris-wiki/wiki/buildings-temples_standard) |
| Italic belief +2 | [**Shrine**](/Tarnholm/ris-wiki/wiki/buildings-temples_standard) |
| Italic belief +2 to +8 | [**Small Colony**](/Tarnholm/ris-wiki/wiki/buildings-colony) |
| can recruit diplomat | [**Small School (Civic)**](/Tarnholm/ris-wiki/wiki/buildings-academic) |
| diplomat limit 1 to +4 | [**Small School (Civic)**](/Tarnholm/ris-wiki/wiki/buildings-academic) |
| Italic belief +1 | [**Small School (Civic)**](/Tarnholm/ris-wiki/wiki/buildings-academic) |
| Italic belief +2 | [**Stadion (Leisure)**](/Tarnholm/ris-wiki/wiki/buildings-racing_stadium) |
| public order (law) +1 | [**State Mint (Civic)**](/Tarnholm/ris-wiki/wiki/buildings-centralized_mint) |
| taxable income +10 to +14 | [**State Mint (Civic)**](/Tarnholm/ris-wiki/wiki/buildings-centralized_mint) |
| trade income +1 to +2 | [**State Mint (Civic)**](/Tarnholm/ris-wiki/wiki/buildings-centralized_mint) |
| public order (happiness) +1 | [**Temple**](/Tarnholm/ris-wiki/wiki/buildings-temples_standard) |
| Italic belief +4 | [**Temple**](/Tarnholm/ris-wiki/wiki/buildings-temples_standard) |
| public order (happiness) +6 | [**Theatre (Leisure)**](/Tarnholm/ris-wiki/wiki/buildings-theatres) |
| Italic belief +7 | [**Theatre (Leisure)**](/Tarnholm/ris-wiki/wiki/buildings-theatres) |
| Italic belief +2 | [**Town Theatre (Leisure)**](/Tarnholm/ris-wiki/wiki/buildings-theatres) |
| Italic belief +2 | [**Wooden Arena (Leisure)**](/Tarnholm/ris-wiki/wiki/buildings-amphitheatres) |

</details>

**13** further effects are granted only where the owner is *not* Roman.

<details>
<summary>The 13 effects it withholds</summary>

| Effect | Where |
|---|---|
| public order (happiness) +2 | [**Baking Guild (Urban)**](/Tarnholm/ris-wiki/wiki/buildings-grain_industry) |
| taxable income +10 | [**Baking Guild (Urban)**](/Tarnholm/ris-wiki/wiki/buildings-grain_industry) |
| trade income +1 | [**Baking Guild (Urban)**](/Tarnholm/ris-wiki/wiki/buildings-grain_industry) |
| public order (happiness) +2 | [**Brewing Quarter (Urban)**](/Tarnholm/ris-wiki/wiki/buildings-grain_industry) |
| population growth +1 | [**Brewing Quarter (Urban)**](/Tarnholm/ris-wiki/wiki/buildings-grain_industry) |
| taxable income +6 | [**Brewing Quarter (Urban)**](/Tarnholm/ris-wiki/wiki/buildings-grain_industry) |
| trade income +1 | [**Brewing Quarter (Urban)**](/Tarnholm/ris-wiki/wiki/buildings-grain_industry) |
| public order (happiness) +3 | [**Capitoline Temple of Jupiter Optimus Maximus**](/Tarnholm/ris-wiki/wiki/buildings-temples_unique) |
| public order (law) +2 to +3 | [**Court of Law (Civic)**](/Tarnholm/ris-wiki/wiki/buildings-justice_court) |
| public order (happiness) +4 | [**Great Theatre (Leisure)**](/Tarnholm/ris-wiki/wiki/buildings-theatres) |
| population growth +1 | [**Hunting Grounds (Rural)**](/Tarnholm/ris-wiki/wiki/buildings-hunters) |
| public order (law) +1 to +2 | [**Magnificent Court of Law (Civic)**](/Tarnholm/ris-wiki/wiki/buildings-justice_court) |
| public order (happiness) +4 | [**Theatre (Leisure)**](/Tarnholm/ris-wiki/wiki/buildings-theatres) |

</details>

## Its own character in the files

| | |
|---|---|
| Portrait set | `roman` |
| Counted as civilised | yes |
| AI assist threshold | 0.5 |
| Fort cost | 3,000 |
| Watchtower cost | 1,000 |
| Agents | spy 800, assassin 1,000, diplomat 750, merchant 750, admiral 200 |

16 of the 22 cultures share this `civilised` setting and 1 share this portrait set.

<!-- TEAM-NOTES -- everything below this line is kept when the wiki is re-imported -->
