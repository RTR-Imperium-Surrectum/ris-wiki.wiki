# City

[← settlement sizes](/Tarnholm/ris-wiki/wiki/sizes) · [all settlements](/Tarnholm/ris-wiki/wiki/settlements) · [wiki index](/Tarnholm/ris-wiki/wiki/README)

[Village](/Tarnholm/ris-wiki/wiki/sizes-village) < [Town](/Tarnholm/ris-wiki/wiki/sizes-town) < [Large town](/Tarnholm/ris-wiki/wiki/sizes-large_town) < **City** < [Large city](/Tarnholm/ris-wiki/wiki/sizes-large_city) < [Huge city](/Tarnholm/ris-wiki/wiki/sizes-huge_city)

A settlement reaches this size at a population of **9,000**, and all 22 cultures that declare the figure declare the same one. It is rung **4** of 6, above Large town and below Large city.

<details>
<summary>Where these answers come from</summary>

The **ladder** is read from descr_sm_settlements.txt and checked against descr_cultures.txt; both files declare it, per culture, and they agree. The **population figures** come from each culture's `settlement upgrade levels` block in descr_cultures.txt, which is the only place in the mod that puts a number on a settlement size — there is no `descr_settlement_mechanics.txt` in RIS. **What a size unlocks** is read off the `settlement_min` field every building level carries in export_descr_buildings.txt, and units are reached through the levels that can raise them. Where the files establish nothing, the section says so with the number of things that were examined, rather than being left silently empty.

</details>

## What it takes to reach it, and what holds it there

| | Population | What the mod file calls it |
|---|---:|---|
| Population needed to reach it | **9,000** | population needed to upgrade to this level |
| Floor | **400** | minimum population possible in this settlement |
| Overcrowding starts | **22,000** | maximum population before overcrowding |
| Squalour doubles | **17,000** | above this population, each extra pop counts double for squalour |
| Base population | **9,000** | the base population of this settlement before squalor kicks in |

Every one of the **22** cultures in descr_cultures.txt gives the same five numbers for every size, so these are the numbers for all of them.

**What makes a settlement fall out of this size is not determined.** descr_cultures.txt states
the population needed to reach a size and the floor below which a settlement's population cannot
go, and nothing in the mod files states a demotion rule. The upgrade threshold of the rung below
is the obvious candidate and it is not what the file says, so it is not published here.

## Which cultures can reach it

All **22** of the 22 cultures in descr_cultures.txt declare a `max settlement level` that reaches this size.

All 8 of the ladders in descr_sm_settlements.txt include it.

## What it unlocks

### Building levels first buildable here — 75

**75** levels declare `settlement_min city`, so they are the buildings a settlement can first put up on reaching this size. Counting everything from the bottom of the ladder up to here, **203** of the 272 building levels in the mod are available at this size.

<details>
<summary>The 75 levels</summary>

| | Level | Chain |
|:-:|---|---|
|  | [**Amber Merchants' Exchange (Urban)**](/Tarnholm/ris-wiki/wiki/buildings-amber_trader) | [Amber Trader](/Tarnholm/ris-wiki/wiki/buildings-amber_trader) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/roman__pottery_factory.png" alt="" width="32"> | [**Amphora Maker (Urban)**](/Tarnholm/ris-wiki/wiki/buildings-pottery_production) | [Pottery Production](/Tarnholm/ris-wiki/wiki/buildings-pottery_production) |
|  | [**Arena (Leisure)**](/Tarnholm/ris-wiki/wiki/buildings-amphitheatres) | [Arena's](/Tarnholm/ris-wiki/wiki/buildings-amphitheatres) |
|  | [**Armourer (Industry)**](/Tarnholm/ris-wiki/wiki/buildings-smith) | [Weaponsmiths](/Tarnholm/ris-wiki/wiki/buildings-smith) |
|  | [**Aromas Market (Urban)**](/Tarnholm/ris-wiki/wiki/buildings-spices_trading) | [Spices Trader](/Tarnholm/ris-wiki/wiki/buildings-spices_trading) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/carthaginian__market.png" alt="" width="32"> | [**Artisan Jeweller (Industry)**](/Tarnholm/ris-wiki/wiki/buildings-jewelry) | [Jeweller Industry](/Tarnholm/ris-wiki/wiki/buildings-jewelry) |
|  | [**Barracks and Armoury**](/Tarnholm/ris-wiki/wiki/buildings-military_industrial_complex) | [Military Industrial Complex](/Tarnholm/ris-wiki/wiki/buildings-military_industrial_complex) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/roman__livestock_drive.png" alt="" width="32"> | [**Breeding Farms (Husbandry)**](/Tarnholm/ris-wiki/wiki/buildings-sedentary_animal_husbandry) | [Open Field Pasturing (husbandry)](/Tarnholm/ris-wiki/wiki/buildings-sedentary_animal_husbandry) |
|  | [**Breeding Stock Exchanges (Husbandry)**](/Tarnholm/ris-wiki/wiki/buildings-nomadic_pastoralism) | [Nomadic Pastoralism (husbandry)](/Tarnholm/ris-wiki/wiki/buildings-nomadic_pastoralism) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/roman__brewery.png" alt="" width="32"> | [**Brewing Quarter (Urban)**](/Tarnholm/ris-wiki/wiki/buildings-grain_industry) | [Grain Industry](/Tarnholm/ris-wiki/wiki/buildings-grain_industry) |
|  | [**Camels Supply (Rural)**](/Tarnholm/ris-wiki/wiki/buildings-camels_trade) | [Camel Herd](/Tarnholm/ris-wiki/wiki/buildings-camels_trade) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/roman__canal_network.png" alt="" width="32"> | [**Canal Network (Crops)**](/Tarnholm/ris-wiki/wiki/buildings-irrigated_farming) | [Irrigated Farming (crops)](/Tarnholm/ris-wiki/wiki/buildings-irrigated_farming) |
|  | [**Copper Exports (Special exports)**](/Tarnholm/ris-wiki/wiki/buildings-copper_industry) | [Copper Industry](/Tarnholm/ris-wiki/wiki/buildings-copper_industry) |
|  | [**Cordage Exports (Rural)**](/Tarnholm/ris-wiki/wiki/buildings-hemp_cultivation) | [Hemp Production](/Tarnholm/ris-wiki/wiki/buildings-hemp_cultivation) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/e_hellenistic__farms_3.png" alt="" width="32"> | [**Date & Palm Wine Market (Rural)**](/Tarnholm/ris-wiki/wiki/buildings-dates_cultivation) | [Dates Cultivation](/Tarnholm/ris-wiki/wiki/buildings-dates_cultivation) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/greek__mines_1.png" alt="" width="32"> | [**Deep Mining Complex (Industry)**](/Tarnholm/ris-wiki/wiki/buildings-mines) | [Mines](/Tarnholm/ris-wiki/wiki/buildings-mines) |
|  | [**Drainage Pumps (Crops)**](/Tarnholm/ris-wiki/wiki/buildings-marsh_reclamation) | [Marshland Reclamation Farming (crops)](/Tarnholm/ris-wiki/wiki/buildings-marsh_reclamation) |
|  | [**Dye Works (Urban)**](/Tarnholm/ris-wiki/wiki/buildings-dyes_production) | [Dye Industry](/Tarnholm/ris-wiki/wiki/buildings-dyes_production) |
|  | [**Execution Square**](/Tarnholm/ris-wiki/wiki/buildings-despotic_law) | [Execution Square](/Tarnholm/ris-wiki/wiki/buildings-despotic_law) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/e_hellenistic__market.png" alt="" width="32"> | [**Extensive Sulphur Mine (Industry)**](/Tarnholm/ris-wiki/wiki/buildings-sulphur_industry) | [Sulphur Industry](/Tarnholm/ris-wiki/wiki/buildings-sulphur_industry) |
|  | [**Farms+2**](/Tarnholm/ris-wiki/wiki/buildings-farms) | [Farms](/Tarnholm/ris-wiki/wiki/buildings-farms) |
|  | [**Feasting Hall (Leisure)**](/Tarnholm/ris-wiki/wiki/buildings-taverns) | [Taverns](/Tarnholm/ris-wiki/wiki/buildings-taverns) |
|  | [**Fine Horses Exports (Rural)**](/Tarnholm/ris-wiki/wiki/buildings-horse_trainer) | [Horse Trainer](/Tarnholm/ris-wiki/wiki/buildings-horse_trainer) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/roman__forum.png" alt="" width="32"> | [**Forum**](/Tarnholm/ris-wiki/wiki/buildings-market) | [Traders](/Tarnholm/ris-wiki/wiki/buildings-market) |
|  | [**Grain Import Network (Food trade)**](/Tarnholm/ris-wiki/wiki/buildings-grain_imports) | [Grain Imports](/Tarnholm/ris-wiki/wiki/buildings-grain_imports) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/greek__great_treasury.png" alt="" width="32"> | [**Great Treasury**](/Tarnholm/ris-wiki/wiki/buildings-capital_treasury) | [Capital Treasury](/Tarnholm/ris-wiki/wiki/buildings-capital_treasury) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/e_hellenistic__hospital_3.png" alt="" width="32"> | [**Healing Sanctuary (Healing)**](/Tarnholm/ris-wiki/wiki/buildings-hospitals) | [Healing](/Tarnholm/ris-wiki/wiki/buildings-hospitals) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/roman__granary_2.png" alt="" width="32"> | [**Huge Granary (Food trade)**](/Tarnholm/ris-wiki/wiki/buildings-food_storage) | [Granary](/Tarnholm/ris-wiki/wiki/buildings-food_storage) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/roman__incense_2.png" alt="" width="32"> | [**Incense Trader (Urban)**](/Tarnholm/ris-wiki/wiki/buildings-incense_trader) | [Incense Trader](/Tarnholm/ris-wiki/wiki/buildings-incense_trader) |
|  | [**Inland Trade centre**](/Tarnholm/ris-wiki/wiki/buildings-river_port) | [River Ports](/Tarnholm/ris-wiki/wiki/buildings-river_port) |
|  | [**Iron Exports (Special exports)**](/Tarnholm/ris-wiki/wiki/buildings-iron_industry) | [Iron Industry](/Tarnholm/ris-wiki/wiki/buildings-iron_industry) |
|  | [**Ivory Trader (Rural)**](/Tarnholm/ris-wiki/wiki/buildings-ivory_trade) | [Ivory Trade](/Tarnholm/ris-wiki/wiki/buildings-ivory_trade) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/roman__glass_production_2.png" alt="" width="32"> | [**Large Glass Reworking Shop (Urban)**](/Tarnholm/ris-wiki/wiki/buildings-glass_production) | [Glass Industry](/Tarnholm/ris-wiki/wiki/buildings-glass_production) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/roman__large_temple.png" alt="" width="32"> | [**Large Temple**](/Tarnholm/ris-wiki/wiki/buildings-temples_standard) | [Temples](/Tarnholm/ris-wiki/wiki/buildings-temples_standard) |
|  | [**Lead Exports (Special exports)**](/Tarnholm/ris-wiki/wiki/buildings-lead_industry) | [Lead Industry](/Tarnholm/ris-wiki/wiki/buildings-lead_industry) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/roman__hides_2.png" alt="" width="32"> | [**Leatherworker (Urban)**](/Tarnholm/ris-wiki/wiki/buildings-hides_industry) | [Hides Industry](/Tarnholm/ris-wiki/wiki/buildings-hides_industry) |
|  | [**Library of Pergamum**](/Tarnholm/ris-wiki/wiki/buildings-academic) | [Academies](/Tarnholm/ris-wiki/wiki/buildings-academic) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/greek__academy.png" alt="" width="32"> | [**Local Mint (Civic)**](/Tarnholm/ris-wiki/wiki/buildings-autonomous_mint) | [Local Mint](/Tarnholm/ris-wiki/wiki/buildings-autonomous_mint) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/roman__magistrate_court.png" alt="" width="32"> | [**Magistrates' Court (Civic)**](/Tarnholm/ris-wiki/wiki/buildings-justice_court) | [Justice System](/Tarnholm/ris-wiki/wiki/buildings-justice_court) |
|  | [**Managed Wetland Pastures (Adaptive husbandry)**](/Tarnholm/ris-wiki/wiki/buildings-wetland_pastoralism) | [Wetland Pastoralism (adaptive husbandry)](/Tarnholm/ris-wiki/wiki/buildings-wetland_pastoralism) |
|  | [**Managed Woodland Pastures (Adaptive husbandry)**](/Tarnholm/ris-wiki/wiki/buildings-forest_pastoralism) | [Forest Pastoralism (adaptive husbandry)](/Tarnholm/ris-wiki/wiki/buildings-forest_pastoralism) |
|  | [**Marble Exports (Industry)**](/Tarnholm/ris-wiki/wiki/buildings-marble_production) | [Marble Extraction](/Tarnholm/ris-wiki/wiki/buildings-marble_production) |
|  | [**Metalwork Artisans (Industry)**](/Tarnholm/ris-wiki/wiki/buildings-artisans) | [Metalworkers](/Tarnholm/ris-wiki/wiki/buildings-artisans) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/e_hellenistic__scriptorium_sp1.png" alt="" width="32"> | [**Mouseion and the Great Library**](/Tarnholm/ris-wiki/wiki/buildings-academic) | [Academies](/Tarnholm/ris-wiki/wiki/buildings-academic) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/greek__odeon.png" alt="" width="32"> | [**Odeon (Leisure)**](/Tarnholm/ris-wiki/wiki/buildings-theatres) | [Theatre & Music](/Tarnholm/ris-wiki/wiki/buildings-theatres) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/roman__olive_3.png" alt="" width="32"> | [**Olive Oil Mill (Rural)**](/Tarnholm/ris-wiki/wiki/buildings-olive_cultivation) | [Olive Oil Production](/Tarnholm/ris-wiki/wiki/buildings-olive_cultivation) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/roman__papyrus_3.png" alt="" width="32"> | [**Papyrus Press (Rural)**](/Tarnholm/ris-wiki/wiki/buildings-papyrus_maker) | [Papyrus Exploitation](/Tarnholm/ris-wiki/wiki/buildings-papyrus_maker) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/roman__paved_roads.png" alt="" width="32"> | [**Paved Roads**](/Tarnholm/ris-wiki/wiki/buildings-hinterland_roads) | [Roads](/Tarnholm/ris-wiki/wiki/buildings-hinterland_roads) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/e_hellenistic__market.png" alt="" width="32"> | [**Perfume Maker (Urban)**](/Tarnholm/ris-wiki/wiki/buildings-perfumes_industry) | [Medicinal Herbs & Perfumes](/Tarnholm/ris-wiki/wiki/buildings-perfumes_industry) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/roman__garrison_2.png" alt="" width="32"> | [**Permanent Military Garrisons**](/Tarnholm/ris-wiki/wiki/buildings-garrison) | [Garrison](/Tarnholm/ris-wiki/wiki/buildings-garrison) |
|  | [**Pitch Exports (Industry)**](/Tarnholm/ris-wiki/wiki/buildings-pitch_gathering) | [Pitch Industry](/Tarnholm/ris-wiki/wiki/buildings-pitch_gathering) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/greek__scriptorium_sp3.png" alt="" width="32"> | [**Plato's Academy**](/Tarnholm/ris-wiki/wiki/buildings-academic) | [Academies](/Tarnholm/ris-wiki/wiki/buildings-academic) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/roman__proconsuls_palace.png" alt="" width="32"> | [**Pro-Consul's Palace**](/Tarnholm/ris-wiki/wiki/buildings-core_building) | [Government (governor)](/Tarnholm/ris-wiki/wiki/buildings-core_building) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/roman__baths.png" alt="" width="32"> | [**Public Baths (Sanitation)**](/Tarnholm/ris-wiki/wiki/buildings-health) | [Sanitation](/Tarnholm/ris-wiki/wiki/buildings-health) |
|  | [**Purple Dye Works (Industry)**](/Tarnholm/ris-wiki/wiki/buildings-purple_dye_production) | [Purple Dye Industry](/Tarnholm/ris-wiki/wiki/buildings-purple_dye_production) |
|  | [**Rotational Grove Fields (Crops)**](/Tarnholm/ris-wiki/wiki/buildings-shifting_cultivation) | [Forest Clearance Farming (crops)](/Tarnholm/ris-wiki/wiki/buildings-shifting_cultivation) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/roman__terraces.png" alt="" width="32"> | [**Runoff Water Collection (Crops)**](/Tarnholm/ris-wiki/wiki/buildings-rainfed_farming) | [Rainfed Farming (crops)](/Tarnholm/ris-wiki/wiki/buildings-rainfed_farming) |
|  | [**Salt Exports (Industry)**](/Tarnholm/ris-wiki/wiki/buildings-salt_production) | [Salt Extraction](/Tarnholm/ris-wiki/wiki/buildings-salt_production) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/greek__salted_fish_2.png" alt="" width="32"> | [**Salted Fish Market (Urban)**](/Tarnholm/ris-wiki/wiki/buildings-salted_fish) | [Fish Salting Industry](/Tarnholm/ris-wiki/wiki/buildings-salted_fish) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/roman__shipwright.png" alt="" width="32"> | [**Shipwright**](/Tarnholm/ris-wiki/wiki/buildings-port_buildings) | [Ports](/Tarnholm/ris-wiki/wiki/buildings-port_buildings) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/roman__silk_2.png" alt="" width="32"> | [**Silk Caravan (Urban)**](/Tarnholm/ris-wiki/wiki/buildings-silk_trader) | [Silk Trade](/Tarnholm/ris-wiki/wiki/buildings-silk_trader) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/roman__slave_market.png" alt="" width="32"> | [**Slave Auction (Urban)**](/Tarnholm/ris-wiki/wiki/buildings-slave_market) | [Slave Market](/Tarnholm/ris-wiki/wiki/buildings-slave_market) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/greek__academy.png" alt="" width="32"> | [**Small School (Civic)**](/Tarnholm/ris-wiki/wiki/buildings-academic) | [Academies](/Tarnholm/ris-wiki/wiki/buildings-academic) |
|  | [**Stadion (Leisure)**](/Tarnholm/ris-wiki/wiki/buildings-racing_stadium) | [Racing & Athletics](/Tarnholm/ris-wiki/wiki/buildings-racing_stadium) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/roman__ludus_magnus.png" alt="" width="32"> | [**State Mint (Civic)**](/Tarnholm/ris-wiki/wiki/buildings-centralized_mint) | [Centralized Mint](/Tarnholm/ris-wiki/wiki/buildings-centralized_mint) |
|  | [**Stone Exports (Industry)**](/Tarnholm/ris-wiki/wiki/buildings-stone_quarry) | [Stone Quarry](/Tarnholm/ris-wiki/wiki/buildings-stone_quarry) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/roman__stone_wall.png" alt="" width="32"> | [**Stone Wall**](/Tarnholm/ris-wiki/wiki/buildings-defenses) | [Walls](/Tarnholm/ris-wiki/wiki/buildings-defenses) |
|  | [**Subterranean Aquaducts (Crops)**](/Tarnholm/ris-wiki/wiki/buildings-qanat_farming) | [Qanat Irrigated Farming (crops)](/Tarnholm/ris-wiki/wiki/buildings-qanat_farming) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/roman__textiles_2.png" alt="" width="32"> | [**Textile Factory (Urban)**](/Tarnholm/ris-wiki/wiki/buildings-textiles_production) | [Textile Production](/Tarnholm/ris-wiki/wiki/buildings-textiles_production) |
|  | [**Timber Exports (Rural)**](/Tarnholm/ris-wiki/wiki/buildings-timber_industry) | [Lumber Industry](/Tarnholm/ris-wiki/wiki/buildings-timber_industry) |
|  | [**Tin Exports (Special exports)**](/Tarnholm/ris-wiki/wiki/buildings-tin_industry) | [Tin Industry](/Tarnholm/ris-wiki/wiki/buildings-tin_industry) |
|  | [**Transhumance (Husbandry)**](/Tarnholm/ris-wiki/wiki/buildings-highland_pastoralism) | [Highland Pastoralism (husbandry)](/Tarnholm/ris-wiki/wiki/buildings-highland_pastoralism) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/roman__honey_3.png" alt="" width="32"> | [**Wax Workshop (Rural)**](/Tarnholm/ris-wiki/wiki/buildings-honey_industry) | [Beekeepers](/Tarnholm/ris-wiki/wiki/buildings-honey_industry) |
|  | [**Wild Animals Supply (Rural)**](/Tarnholm/ris-wiki/wiki/buildings-hunters) | [Hunters](/Tarnholm/ris-wiki/wiki/buildings-hunters) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/roman__wine_3.png" alt="" width="32"> | [**Winery (Rural)**](/Tarnholm/ris-wiki/wiki/buildings-wine_industry) | [Wine Production](/Tarnholm/ris-wiki/wiki/buildings-wine_industry) |

</details>

### Units first raisable here — 3

**3** units cannot be raised in a smaller settlement — the smallest building level that lists them needs this size. Cumulatively **743** of the 744 distinct units the recruitment file names are raisable at this size.

| | Unit | Raised at |
|:-:|---|---|
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/cards/ballistas.png" alt="" width="41" height="56"> | [**Ballistas**](/Tarnholm/ris-wiki/wiki/units-ballistas) | [**Armourer (Industry)**](/Tarnholm/ris-wiki/wiki/buildings-smith) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/cards/lithoboloi.png" alt="" width="41" height="56"> | [**Lithoboloi**](/Tarnholm/ris-wiki/wiki/units-lithoboloi) | [**Armourer (Industry)**](/Tarnholm/ris-wiki/wiki/buildings-smith) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/cards/naval_quinquireme.png" alt="" width="41" height="56"> | [**Quinquiremes**](/Tarnholm/ris-wiki/wiki/units-naval_quinquireme) | [**Shipwright**](/Tarnholm/ris-wiki/wiki/buildings-port_buildings) |

### What it blocks — none

_Nothing in the mod is withheld for a settlement being **this large or larger**. The size clause
in export_descr_buildings.txt is `settlement_min`, a field on a building level rather than a
condition, and it appears **272** times with **0** of them negated —
a field cannot be. There is no `settlement_max_level` in the file (**0** occurrences) and no
`settlement_min_level` either (**0**), and **0** `requires` expressions in the whole
file mention a settlement size at all._

## At the campaign start

**89** of the 1,306 settlements the campaign file places begin at this size — 6.8% of them. 31 of those are a faction's capital.

<details>
<summary>Who holds them (38 factions)</summary>

| Faction | Culture | Settlements |
|---|---|---:|
| [Ptolemaic Empire](/Tarnholm/ris-wiki/wiki/factions-ptolemaic) | e_hellenistic | 16 |
| [Seleucid Empire](/Tarnholm/ris-wiki/wiki/factions-seleucid) | e_hellenistic | 16 |
| [Free Peoples](/Tarnholm/ris-wiki/wiki/factions-non-playable) | libyan | 9 |
| [Antigonid Kingdom](/Tarnholm/ris-wiki/wiki/factions-antigonid) | w_hellenistic | 6 |
| [Carthage](/Tarnholm/ris-wiki/wiki/factions-carthage) | carthaginian | 4 |
| [Bactria](/Tarnholm/ris-wiki/wiki/factions-bactria) | e_hellenistic | 3 |
| [Maurya Empire](/Tarnholm/ris-wiki/wiki/factions-mauryan) | indian | 3 |
| [Indians](/Tarnholm/ris-wiki/wiki/factions-indians) | indian | 2 |
| [Acragas](/Tarnholm/ris-wiki/wiki/factions-acragas) | greek | 1 |
| [Arados](/Tarnholm/ris-wiki/wiki/factions-arados) | carthaginian | 1 |
| [Argos](/Tarnholm/ris-wiki/wiki/factions-argos) | greek | 1 |
| [Arverni](/Tarnholm/ris-wiki/wiki/factions-arverni) | barbarian | 1 |
| [Asta](/Tarnholm/ris-wiki/wiki/factions-asta) | iberian | 1 |
| [Bosporans](/Tarnholm/ris-wiki/wiki/factions-bosporan) | w_hellenistic | 1 |
| [Buri](/Tarnholm/ris-wiki/wiki/factions-buri) | dacian | 1 |
| [Capua](/Tarnholm/ris-wiki/wiki/factions-capua) | roman | 1 |
| [Carmo](/Tarnholm/ris-wiki/wiki/factions-carmo) | iberian | 1 |
| [Cisalpine Boii](/Tarnholm/ris-wiki/wiki/factions-cisalpine_boii) | barbarian | 1 |
| [Cyrene](/Tarnholm/ris-wiki/wiki/factions-cyrene) | e_hellenistic | 1 |
| [Cyzicus](/Tarnholm/ris-wiki/wiki/factions-cyzicus) | greek | 1 |
| [Gades](/Tarnholm/ris-wiki/wiki/factions-gades) | carthaginian | 1 |
| [Heraclea Pontica](/Tarnholm/ris-wiki/wiki/factions-heraclea_pontica) | greek | 1 |
| [Insubres](/Tarnholm/ris-wiki/wiki/factions-insubres) | barbarian | 1 |
| [Kush](/Tarnholm/ris-wiki/wiki/factions-kush) | ethiopian | 1 |
| [Massalia](/Tarnholm/ris-wiki/wiki/factions-massalia) | greek | 1 |
| [Megalopolis](/Tarnholm/ris-wiki/wiki/factions-megalopolis) | greek | 1 |
| [Oretani](/Tarnholm/ris-wiki/wiki/factions-oretani) | iberian | 1 |
| [Osismii](/Tarnholm/ris-wiki/wiki/factions-osismii) | barbarian | 1 |
| [Pergamon](/Tarnholm/ris-wiki/wiki/factions-pergamon) | w_hellenistic | 1 |
| [Persis](/Tarnholm/ris-wiki/wiki/factions-persis) | iranian | 1 |
| [Pontic Pentapolis](/Tarnholm/ris-wiki/wiki/factions-pentapolis) | greek | 1 |
| [Saba](/Tarnholm/ris-wiki/wiki/factions-saba) | arab | 1 |
| [Senones](/Tarnholm/ris-wiki/wiki/factions-senones) | barbarian | 1 |
| [Sidon](/Tarnholm/ris-wiki/wiki/factions-sidon) | carthaginian | 1 |
| [Sinope](/Tarnholm/ris-wiki/wiki/factions-sinope) | greek | 1 |
| [Taras](/Tarnholm/ris-wiki/wiki/factions-taras) | greek | 1 |
| [Tyre](/Tarnholm/ris-wiki/wiki/factions-tyre) | carthaginian | 1 |
| [Volcae (Gaul)](/Tarnholm/ris-wiki/wiki/factions-volcae_gallia) | barbarian | 1 |

</details>

<details>
<summary>Every settlement that begins at this size (89)</summary>

| Settlement | Held by | Population | Buildings |
|---|---|---:|---:|
| [Acragas](/Tarnholm/ris-wiki/wiki/settlements-Acragas) ★ | [Acragas](/Tarnholm/ris-wiki/wiki/factions-acragas) | 5,200 | 15 |
| [Agedincum](/Tarnholm/ris-wiki/wiki/settlements-Agedincum) ★ | [Senones](/Tarnholm/ris-wiki/wiki/factions-senones) | 5,100 | 12 |
| [Alexandreia-Arachosia](/Tarnholm/ris-wiki/wiki/settlements-Alexandreia-Arachosia) | [Free Peoples](/Tarnholm/ris-wiki/wiki/factions-non-playable) | 3,300 | 9 |
| [Alexandreia-Ariane](/Tarnholm/ris-wiki/wiki/settlements-Alexandreia-Ariane) | [Seleucid Empire](/Tarnholm/ris-wiki/wiki/factions-seleucid) | 4,800 | 12 |
| [Alexandreia-Kaukasia](/Tarnholm/ris-wiki/wiki/settlements-Alexandreia-Kaukasia) | [Indians](/Tarnholm/ris-wiki/wiki/factions-indians) | 3,200 | 12 |
| [Alexandreia-Troas](/Tarnholm/ris-wiki/wiki/settlements-Alexandreia-Troas) | [Seleucid Empire](/Tarnholm/ris-wiki/wiki/factions-seleucid) | 4,600 | 14 |
| [Amphipolis](/Tarnholm/ris-wiki/wiki/settlements-Amphipolis) | [Antigonid Kingdom](/Tarnholm/ris-wiki/wiki/factions-antigonid) | 6,000 | 14 |
| [Antiocheia-Mygdonia](/Tarnholm/ris-wiki/wiki/settlements-Antiocheia-Mygdonia) | [Seleucid Empire](/Tarnholm/ris-wiki/wiki/factions-seleucid) | 3,500 | 12 |
| [Antiocheia-Persis](/Tarnholm/ris-wiki/wiki/settlements-Antiocheia-Persis) | [Seleucid Empire](/Tarnholm/ris-wiki/wiki/factions-seleucid) | 2,600 | 14 |
| [Apollonia-Epeiros](/Tarnholm/ris-wiki/wiki/settlements-Apollonia-Epeiros) | [Free Peoples](/Tarnholm/ris-wiki/wiki/factions-non-playable) | 5,100 | 9 |
| [Arados-Marathos](/Tarnholm/ris-wiki/wiki/settlements-Arados-Marathos) ★ | [Arados](/Tarnholm/ris-wiki/wiki/factions-arados) | 3,600 | 12 |
| [Argos](/Tarnholm/ris-wiki/wiki/settlements-Argos) ★ | [Argos](/Tarnholm/ris-wiki/wiki/factions-argos) | 4,400 | 14 |
| [Aristobathra](/Tarnholm/ris-wiki/wiki/settlements-Aristobathra) | [Free Peoples](/Tarnholm/ris-wiki/wiki/factions-non-playable) | 4,900 | 9 |
| [Arsinoe-Krokodeilon Polis](/Tarnholm/ris-wiki/wiki/settlements-Arsinoe-Krokodeilon_Polis) | [Ptolemaic Empire](/Tarnholm/ris-wiki/wiki/factions-ptolemaic) | 8,000 | 12 |
| [Arvernium](/Tarnholm/ris-wiki/wiki/settlements-Arvernium) ★ | [Arverni](/Tarnholm/ris-wiki/wiki/factions-arverni) | 6,100 | 13 |
| [Asta](/Tarnholm/ris-wiki/wiki/settlements-Asta) ★ | [Asta](/Tarnholm/ris-wiki/wiki/factions-asta) | 6,000 | 15 |
| [Athribis](/Tarnholm/ris-wiki/wiki/settlements-Athribis) | [Ptolemaic Empire](/Tarnholm/ris-wiki/wiki/factions-ptolemaic) | 4,800 | 12 |
| [Baktra-Zariaspa](/Tarnholm/ris-wiki/wiki/settlements-Baktra-Zariaspa) ★ | [Bactria](/Tarnholm/ris-wiki/wiki/factions-bactria) | 4,400 | 15 |
| [Baktrias Basileion](/Tarnholm/ris-wiki/wiki/settlements-Baktrias_Basileion) | [Bactria](/Tarnholm/ris-wiki/wiki/factions-bactria) | 2,900 | 11 |
| [Bononia](/Tarnholm/ris-wiki/wiki/settlements-Bononia) ★ | [Cisalpine Boii](/Tarnholm/ris-wiki/wiki/factions-cisalpine_boii) | 6,800 | 13 |
| [Boubastis](/Tarnholm/ris-wiki/wiki/settlements-Boubastis) | [Ptolemaic Empire](/Tarnholm/ris-wiki/wiki/factions-ptolemaic) | 3,100 | 12 |
| [Buridava](/Tarnholm/ris-wiki/wiki/settlements-Buridava) ★ | [Buri](/Tarnholm/ris-wiki/wiki/factions-buri) | 5,600 | 12 |
| [Capua](/Tarnholm/ris-wiki/wiki/settlements-Capua) ★ | [Capua](/Tarnholm/ris-wiki/wiki/factions-capua) | 9,000 | 15 |
| [Carmo](/Tarnholm/ris-wiki/wiki/settlements-Carmo) ★ | [Carmo](/Tarnholm/ris-wiki/wiki/factions-carmo) | 6,400 | 13 |
| [Castulo](/Tarnholm/ris-wiki/wiki/settlements-Castulo) ★ | [Oretani](/Tarnholm/ris-wiki/wiki/factions-oretani) | 5,600 | 12 |
| [Corinth](/Tarnholm/ris-wiki/wiki/settlements-Corinth) | [Antigonid Kingdom](/Tarnholm/ris-wiki/wiki/factions-antigonid) | 7,500 | 15 |
| [Cuphe](/Tarnholm/ris-wiki/wiki/settlements-Cuphe) | [Free Peoples](/Tarnholm/ris-wiki/wiki/factions-non-playable) | 4,800 | 7 |
| [Damascus](/Tarnholm/ris-wiki/wiki/settlements-Damascus) | [Seleucid Empire](/Tarnholm/ris-wiki/wiki/factions-seleucid) | 4,400 | 12 |
| [Darapsa](/Tarnholm/ris-wiki/wiki/settlements-Darapsa) | [Bactria](/Tarnholm/ris-wiki/wiki/factions-bactria) | 2,400 | 13 |
| [Durocortorum](/Tarnholm/ris-wiki/wiki/settlements-Durocortorum) | [Free Peoples](/Tarnholm/ris-wiki/wiki/factions-non-playable) | 6,200 | 9 |
| [Ebusus](/Tarnholm/ris-wiki/wiki/settlements-Ebusus) | [Carthage](/Tarnholm/ris-wiki/wiki/factions-carthage) | 4,800 | 14 |
| [Ekbatana](/Tarnholm/ris-wiki/wiki/settlements-Ekbatana) | [Seleucid Empire](/Tarnholm/ris-wiki/wiki/factions-seleucid) | 5,500 | 15 |
| [Gades](/Tarnholm/ris-wiki/wiki/settlements-Gades) ★ | [Gades](/Tarnholm/ris-wiki/wiki/factions-gades) | 7,800 | 13 |
| [Gaza](/Tarnholm/ris-wiki/wiki/settlements-Gaza) | [Ptolemaic Empire](/Tarnholm/ris-wiki/wiki/factions-ptolemaic) | 2,600 | 11 |
| [Hadrumetum](/Tarnholm/ris-wiki/wiki/settlements-Hadrumetum) | [Carthage](/Tarnholm/ris-wiki/wiki/factions-carthage) | 6,400 | 15 |
| [Halikarnassos](/Tarnholm/ris-wiki/wiki/settlements-Halikarnassos) | [Ptolemaic Empire](/Tarnholm/ris-wiki/wiki/factions-ptolemaic) | 4,500 | 14 |
| [Hekatompylos](/Tarnholm/ris-wiki/wiki/settlements-Hekatompylos) | [Seleucid Empire](/Tarnholm/ris-wiki/wiki/factions-seleucid) | 3,800 | 12 |
| [Herakleia-Pontos](/Tarnholm/ris-wiki/wiki/settlements-Herakleia-Pontos) ★ | [Heraclea Pontica](/Tarnholm/ris-wiki/wiki/factions-heraclea_pontica) | 6,200 | 12 |
| [Hermou Polis](/Tarnholm/ris-wiki/wiki/settlements-Hermou_Polis) | [Ptolemaic Empire](/Tarnholm/ris-wiki/wiki/factions-ptolemaic) | 6,400 | 14 |
| [Jerusalem](/Tarnholm/ris-wiki/wiki/settlements-Jerusalem) | [Ptolemaic Empire](/Tarnholm/ris-wiki/wiki/factions-ptolemaic) | 7,000 | 12 |
| [Kallatis](/Tarnholm/ris-wiki/wiki/settlements-Kallatis) ★ | [Pontic Pentapolis](/Tarnholm/ris-wiki/wiki/factions-pentapolis) | 4,200 | 12 |
| [Kassandreia](/Tarnholm/ris-wiki/wiki/settlements-Kassandreia) | [Antigonid Kingdom](/Tarnholm/ris-wiki/wiki/factions-antigonid) | 4,200 | 14 |
| [Kaunos](/Tarnholm/ris-wiki/wiki/settlements-Kaunos) | [Ptolemaic Empire](/Tarnholm/ris-wiki/wiki/factions-ptolemaic) | 3,000 | 13 |
| [Kyzikos](/Tarnholm/ris-wiki/wiki/settlements-Kyzikos) ★ | [Cyzicus](/Tarnholm/ris-wiki/wiki/factions-cyzicus) | 4,500 | 14 |
| [Lampsakos](/Tarnholm/ris-wiki/wiki/settlements-Lampsakos) | [Seleucid Empire](/Tarnholm/ris-wiki/wiki/factions-seleucid) | 3,600 | 14 |
| [Laodikeia-Paralos](/Tarnholm/ris-wiki/wiki/settlements-Laodikeia-Paralos) | [Seleucid Empire](/Tarnholm/ris-wiki/wiki/factions-seleucid) | 6,000 | 13 |
| [Larissa](/Tarnholm/ris-wiki/wiki/settlements-Larissa) | [Antigonid Kingdom](/Tarnholm/ris-wiki/wiki/factions-antigonid) | 4,100 | 15 |
| [Lilybaion](/Tarnholm/ris-wiki/wiki/settlements-Lilybaion) | [Carthage](/Tarnholm/ris-wiki/wiki/factions-carthage) | 6,000 | 14 |
| [Lysimacheia](/Tarnholm/ris-wiki/wiki/settlements-Lysimacheia) | [Seleucid Empire](/Tarnholm/ris-wiki/wiki/factions-seleucid) | 4,300 | 15 |
| [Marib](/Tarnholm/ris-wiki/wiki/settlements-Marib) ★ | [Saba](/Tarnholm/ris-wiki/wiki/factions-saba) | 5,800 | 13 |
| [Massalia](/Tarnholm/ris-wiki/wiki/settlements-Massalia) ★ | [Massalia](/Tarnholm/ris-wiki/wiki/factions-massalia) | 6,200 | 13 |
| [Mediolanum](/Tarnholm/ris-wiki/wiki/settlements-Mediolanum) ★ | [Insubres](/Tarnholm/ris-wiki/wiki/factions-insubres) | 6,400 | 13 |
| [Megalopolis](/Tarnholm/ris-wiki/wiki/settlements-Megalopolis) ★ | [Megalopolis](/Tarnholm/ris-wiki/wiki/factions-megalopolis) | 4,400 | 13 |
| [Mendes-Thmouis](/Tarnholm/ris-wiki/wiki/settlements-Mendes-Thmouis) | [Ptolemaic Empire](/Tarnholm/ris-wiki/wiki/factions-ptolemaic) | 2,400 | 11 |
| [Mytilene](/Tarnholm/ris-wiki/wiki/settlements-Mytilene) | [Ptolemaic Empire](/Tarnholm/ris-wiki/wiki/factions-ptolemaic) | 3,000 | 13 |
| [Nagara-Nysa](/Tarnholm/ris-wiki/wiki/settlements-Nagara-Nysa) | [Indians](/Tarnholm/ris-wiki/wiki/factions-indians) | 2,100 | 13 |
| [Napata](/Tarnholm/ris-wiki/wiki/settlements-Napata) | [Kush](/Tarnholm/ris-wiki/wiki/factions-kush) | 3,000 | 12 |
| [Narbo](/Tarnholm/ris-wiki/wiki/settlements-Narbo) | [Free Peoples](/Tarnholm/ris-wiki/wiki/factions-non-playable) | 6,100 | 10 |
| [Nemausus](/Tarnholm/ris-wiki/wiki/settlements-Nemausus) ★ | [Volcae (Gaul)](/Tarnholm/ris-wiki/wiki/factions-volcae_gallia) | 6,000 | 13 |
| [Osismium](/Tarnholm/ris-wiki/wiki/settlements-Osismium) ★ | [Osismii](/Tarnholm/ris-wiki/wiki/factions-osismii) | 6,900 | 12 |
| [Oxyrhynchos](/Tarnholm/ris-wiki/wiki/settlements-Oxyrhynchos) | [Ptolemaic Empire](/Tarnholm/ris-wiki/wiki/factions-ptolemaic) | 4,600 | 15 |
| [Pantikapaion](/Tarnholm/ris-wiki/wiki/settlements-Pantikapaion) ★ | [Bosporans](/Tarnholm/ris-wiki/wiki/factions-bosporan) | 5,000 | 14 |
| [Paphos](/Tarnholm/ris-wiki/wiki/settlements-Paphos) | [Ptolemaic Empire](/Tarnholm/ris-wiki/wiki/factions-ptolemaic) | 3,900 | 13 |
| [Patala](/Tarnholm/ris-wiki/wiki/settlements-Patala) | [Free Peoples](/Tarnholm/ris-wiki/wiki/factions-non-playable) | 6,700 | 10 |
| [Pella](/Tarnholm/ris-wiki/wiki/settlements-Pella) ★ | [Antigonid Kingdom](/Tarnholm/ris-wiki/wiki/factions-antigonid) | 4,100 | 16 |
| [Pergamon](/Tarnholm/ris-wiki/wiki/settlements-Pergamon) ★ | [Pergamon](/Tarnholm/ris-wiki/wiki/factions-pergamon) | 4,800 | 15 |
| [Persepolis](/Tarnholm/ris-wiki/wiki/settlements-Persepolis) ★ | [Persis](/Tarnholm/ris-wiki/wiki/factions-persis) | 3,200 | 14 |
| [Pimprama](/Tarnholm/ris-wiki/wiki/settlements-Pimprama) | [Maurya Empire](/Tarnholm/ris-wiki/wiki/factions-mauryan) | 8,000 | 12 |
| [Prophthasia](/Tarnholm/ris-wiki/wiki/settlements-Prophthasia) | [Seleucid Empire](/Tarnholm/ris-wiki/wiki/factions-seleucid) | 2,600 | 11 |
| [Ptolemais-Hermeiou](/Tarnholm/ris-wiki/wiki/settlements-Ptolemais-Hermeiou) | [Ptolemaic Empire](/Tarnholm/ris-wiki/wiki/factions-ptolemaic) | 8,000 | 13 |
| [Ptolemais-Kyrenaike](/Tarnholm/ris-wiki/wiki/settlements-Ptolemais-Kyrenaike) | [Cyrene](/Tarnholm/ris-wiki/wiki/factions-cyrene) | 4,000 | 14 |
| [Salamis](/Tarnholm/ris-wiki/wiki/settlements-Salamis) | [Ptolemaic Empire](/Tarnholm/ris-wiki/wiki/factions-ptolemaic) | 3,600 | 16 |
| [Seleukeia-Pieria](/Tarnholm/ris-wiki/wiki/settlements-Seleukeia-Pieria) | [Seleucid Empire](/Tarnholm/ris-wiki/wiki/factions-seleucid) | 6,600 | 15 |
| [Sidon](/Tarnholm/ris-wiki/wiki/settlements-Sidon) ★ | [Sidon](/Tarnholm/ris-wiki/wiki/factions-sidon) | 6,400 | 12 |
| [Sinope](/Tarnholm/ris-wiki/wiki/settlements-Sinope) ★ | [Sinope](/Tarnholm/ris-wiki/wiki/factions-sinope) | 6,800 | 12 |
| [Sirynx-Tambrax](/Tarnholm/ris-wiki/wiki/settlements-Sirynx-Tambrax) | [Seleucid Empire](/Tarnholm/ris-wiki/wiki/factions-seleucid) | 4,100 | 14 |
| [Sittake](/Tarnholm/ris-wiki/wiki/settlements-Sittake) | [Seleucid Empire](/Tarnholm/ris-wiki/wiki/factions-seleucid) | 1,800 | 11 |
| [Smyrna](/Tarnholm/ris-wiki/wiki/settlements-Smyrna) | [Seleucid Empire](/Tarnholm/ris-wiki/wiki/factions-seleucid) | 3,600 | 13 |
| [Soloi](/Tarnholm/ris-wiki/wiki/settlements-Soloi) | [Ptolemaic Empire](/Tarnholm/ris-wiki/wiki/factions-ptolemaic) | 2,800 | 13 |
| [Tarentum](/Tarnholm/ris-wiki/wiki/settlements-Tarentum) ★ | [Taras](/Tarnholm/ris-wiki/wiki/factions-taras) | 6,400 | 15 |
| [Tarsos](/Tarnholm/ris-wiki/wiki/settlements-Tarsos) | [Seleucid Empire](/Tarnholm/ris-wiki/wiki/factions-seleucid) | 5,000 | 15 |
| [Tegea](/Tarnholm/ris-wiki/wiki/settlements-Tegea) | [Free Peoples](/Tarnholm/ris-wiki/wiki/factions-non-playable) | 2,800 | 6 |
| [The Road to Methora](/Tarnholm/ris-wiki/wiki/settlements-The_Road_to_Methora) | [Maurya Empire](/Tarnholm/ris-wiki/wiki/factions-mauryan) | 9,500 | 13 |
| [The Road to Palibothra](/Tarnholm/ris-wiki/wiki/settlements-The_Road_to_Palibothra) ★ | [Maurya Empire](/Tarnholm/ris-wiki/wiki/factions-mauryan) | 11,000 | 13 |
| [Thebes-Megale Diospolis](/Tarnholm/ris-wiki/wiki/settlements-Thebes-Megale_Diospolis) | [Ptolemaic Empire](/Tarnholm/ris-wiki/wiki/factions-ptolemaic) | 8,200 | 16 |
| [Thessalonike](/Tarnholm/ris-wiki/wiki/settlements-Thessalonike) | [Antigonid Kingdom](/Tarnholm/ris-wiki/wiki/factions-antigonid) | 4,400 | 15 |
| [Tyre](/Tarnholm/ris-wiki/wiki/settlements-Tyre) ★ | [Tyre](/Tarnholm/ris-wiki/wiki/factions-tyre) | 6,000 | 14 |
| [Utica](/Tarnholm/ris-wiki/wiki/settlements-Utica) | [Carthage](/Tarnholm/ris-wiki/wiki/factions-carthage) | 5,900 | 14 |
| [Venellium](/Tarnholm/ris-wiki/wiki/settlements-Venellium) | [Free Peoples](/Tarnholm/ris-wiki/wiki/factions-non-playable) | 6,100 | 7 |

</details>

## The mod's picture of it

<img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/settlement-cards/barbarian_city.png" alt="City" width="78" height="62">

Declared for **barbarian, brittonic, celtiberian, dacian, germanic** in descr_cultures.txt and descr_sm_settlements.txt, as `data/ui/barbarian/cities/barbarian_city.tga`.

<img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/settlement-cards/nomad_city.png" alt="City" width="152" height="152">

Declared for **scythian** in descr_cultures.txt and descr_sm_settlements.txt, as `data/ui/scythian/cities/nomad_city.tga`. The same file is the mod's picture for Large city and Huge city as well, so it is not art of its own.

<img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/settlement-cards/roman_city.png" alt="City" width="78" height="62">

Declared for **roman** in descr_cultures.txt, as `data/ui/roman/cities/roman_city.tga`.

<img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/settlement-cards/greek_city.png" alt="City" width="78" height="62">

Declared for **anatolian, e_hellenistic, greek, illyrian, thracian, w_hellenistic** in descr_cultures.txt, as `data/ui/greek/cities/greek_city.tga`.

<img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/settlement-cards/carthaginian_city.png" alt="City" width="78" height="62">

Declared for **carthaginian, iberian, libyan** in descr_cultures.txt, as `data/ui/carthaginian/cities/carthaginian_city.tga`.

<img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/settlement-cards/egyptian_city.png" alt="City" width="38" height="38">

Declared for **egyptian, ethiopian** in descr_cultures.txt, as `data/ui/egyptian/cities/egyptian_city.tga`.

<img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/settlement-cards/eastern_city.png" alt="City" width="38" height="38">

Declared for **arab, eastern, indian, iranian** in descr_cultures.txt, as `data/ui/eastern/cities/eastern_city.tga`.

The other **6** pictures declared for this size — 6 cultures — point at files the mod folder does not contain.

<!-- TEAM-NOTES -- everything below this line is kept when the wiki is re-imported -->
