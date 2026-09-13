# Large town

[← settlement sizes](/Tarnholm/ris-wiki/wiki/sizes) · [all settlements](/Tarnholm/ris-wiki/wiki/settlements) · [wiki index](/Tarnholm/ris-wiki/wiki/README)

[Village](/Tarnholm/ris-wiki/wiki/sizes-village) < [Town](/Tarnholm/ris-wiki/wiki/sizes-town) < **Large town** < [City](/Tarnholm/ris-wiki/wiki/sizes-city) < [Large city](/Tarnholm/ris-wiki/wiki/sizes-large_city) < [Huge city](/Tarnholm/ris-wiki/wiki/sizes-huge_city)

A settlement reaches this size at a population of **4,000**, and all 22 cultures that declare the figure declare the same one. It is rung **3** of 6, above Town and below City.

<details>
<summary>Where these answers come from</summary>

The **ladder** is read from descr_sm_settlements.txt and checked against descr_cultures.txt; both files declare it, per culture, and they agree. The **population figures** come from each culture's `settlement upgrade levels` block in descr_cultures.txt, which is the only place in the mod that puts a number on a settlement size — there is no `descr_settlement_mechanics.txt` in RIS. **What a size unlocks** is read off the `settlement_min` field every building level carries in export_descr_buildings.txt, and units are reached through the levels that can raise them. Where the files establish nothing, the section says so with the number of things that were examined, rather than being left silently empty.

</details>

## What it takes to reach it, and what holds it there

| | Population | What the mod file calls it |
|---|---:|---|
| Population needed to reach it | **4,000** | population needed to upgrade to this level |
| Floor | **400** | minimum population possible in this settlement |
| Overcrowding starts | **16,000** | maximum population before overcrowding |
| Squalour doubles | **9,000** | above this population, each extra pop counts double for squalour |
| Base population | **4,000** | the base population of this settlement before squalor kicks in |

Every one of the **22** cultures in descr_cultures.txt gives the same five numbers for every size, so these are the numbers for all of them.

**What makes a settlement fall out of this size is not determined.** descr_cultures.txt states
the population needed to reach a size and the floor below which a settlement's population cannot
go, and nothing in the mod files states a demotion rule. The upgrade threshold of the rung below
is the obvious candidate and it is not what the file says, so it is not published here.

## Which cultures can reach it

All **22** of the 22 cultures in descr_cultures.txt declare a `max settlement level` that reaches this size.

All 8 of the ladders in descr_sm_settlements.txt include it.

## What it unlocks

### Building levels first buildable here — 80

**80** levels declare `settlement_min large_town`, so they are the buildings a settlement can first put up on reaching this size. Counting everything from the bottom of the ladder up to here, **128** of the 272 building levels in the mod are available at this size.

<details>
<summary>The 80 levels</summary>

| | Level | Chain |
|:-:|---|---|
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/greek__temple_unique_sp1.png" alt="" width="32"> | [**Acropolis of Athens**](/Tarnholm/ris-wiki/wiki/buildings-temples_unique) | [Unique Buildings](/Tarnholm/ris-wiki/wiki/buildings-temples_unique) |
|  | [**Amber Collectors (Urban)**](/Tarnholm/ris-wiki/wiki/buildings-amber_trader) | [Amber Trader](/Tarnholm/ris-wiki/wiki/buildings-amber_trader) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/roman__slash_and_burn.png" alt="" width="32"> | [**Assart Clearings (Crops)**](/Tarnholm/ris-wiki/wiki/buildings-shifting_cultivation) | [Forest Clearance Farming (crops)](/Tarnholm/ris-wiki/wiki/buildings-shifting_cultivation) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/roman__mic_2.png" alt="" width="32"> | [**Basic Armoury**](/Tarnholm/ris-wiki/wiki/buildings-military_industrial_complex) | [Military Industrial Complex](/Tarnholm/ris-wiki/wiki/buildings-military_industrial_complex) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/roman__basin_irrigation.png" alt="" width="32"> | [**Basin Irrigation (Crops)**](/Tarnholm/ris-wiki/wiki/buildings-irrigated_farming) | [Irrigated Farming (crops)](/Tarnholm/ris-wiki/wiki/buildings-irrigated_farming) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/barbarian__blacksmith.png" alt="" width="32"> | [**Blacksmith (Industry)**](/Tarnholm/ris-wiki/wiki/buildings-smith) | [Weaponsmiths](/Tarnholm/ris-wiki/wiki/buildings-smith) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/roman__temple_unique_sp2.png" alt="" width="32"> | [**Capitoline Temple of Jupiter Optimus Maximus**](/Tarnholm/ris-wiki/wiki/buildings-temples_unique) | [Unique Buildings](/Tarnholm/ris-wiki/wiki/buildings-temples_unique) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/roman__contour_furrows.png" alt="" width="32"> | [**Contour Furrows (Crops)**](/Tarnholm/ris-wiki/wiki/buildings-rainfed_farming) | [Rainfed Farming (crops)](/Tarnholm/ris-wiki/wiki/buildings-rainfed_farming) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/roman__dyes_1.png" alt="" width="32"> | [**Dyes Collectors (Urban)**](/Tarnholm/ris-wiki/wiki/buildings-dyes_production) | [Dye Industry](/Tarnholm/ris-wiki/wiki/buildings-dyes_production) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/roman__enclosures.png" alt="" width="32"> | [**Enclosures (Husbandry)**](/Tarnholm/ris-wiki/wiki/buildings-sedentary_animal_husbandry) | [Open Field Pasturing (husbandry)](/Tarnholm/ris-wiki/wiki/buildings-sedentary_animal_husbandry) |
|  | [**Farms+1**](/Tarnholm/ris-wiki/wiki/buildings-farms) | [Farms](/Tarnholm/ris-wiki/wiki/buildings-farms) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/roman__salted_fish_1.png" alt="" width="32"> | [**Fish Salter (Urban)**](/Tarnholm/ris-wiki/wiki/buildings-salted_fish) | [Fish Salting Industry](/Tarnholm/ris-wiki/wiki/buildings-salted_fish) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/barbarian__farms_1.png" alt="" width="32"> | [**Forest Gardening (Adaptive husbandry)**](/Tarnholm/ris-wiki/wiki/buildings-forest_pastoralism) | [Forest Pastoralism (adaptive husbandry)](/Tarnholm/ris-wiki/wiki/buildings-forest_pastoralism) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/roman__agroforestry_2.png" alt="" width="32"> | [**Fruit Dryer (Rural)**](/Tarnholm/ris-wiki/wiki/buildings-agroforestry) | [Agroforestry](/Tarnholm/ris-wiki/wiki/buildings-agroforestry) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/roman__fur_market.png" alt="" width="32"> | [**Fur Market (Rural)**](/Tarnholm/ris-wiki/wiki/buildings-hunters) | [Hunters](/Tarnholm/ris-wiki/wiki/buildings-hunters) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/roman__governors_palace.png" alt="" width="32"> | [**Governor's Palace**](/Tarnholm/ris-wiki/wiki/buildings-core_building) | [Government (governor)](/Tarnholm/ris-wiki/wiki/buildings-core_building) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/roman__granary_1.png" alt="" width="32"> | [**Grain Silos (Food trade)**](/Tarnholm/ris-wiki/wiki/buildings-food_storage) | [Granary](/Tarnholm/ris-wiki/wiki/buildings-food_storage) |
|  | [**Harbour Improvement**](/Tarnholm/ris-wiki/wiki/buildings-harbour) | [Harbour Improvement](/Tarnholm/ris-wiki/wiki/buildings-harbour) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/roman__hemp_2.png" alt="" width="32"> | [**Hemp Plantation and Ropemaker (Rural)**](/Tarnholm/ris-wiki/wiki/buildings-hemp_cultivation) | [Hemp Production](/Tarnholm/ris-wiki/wiki/buildings-hemp_cultivation) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/roman__trader.png" alt="" width="32"> | [**Herb gatherer (Urban)**](/Tarnholm/ris-wiki/wiki/buildings-perfumes_industry) | [Medicinal Herbs & Perfumes](/Tarnholm/ris-wiki/wiki/buildings-perfumes_industry) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/roman__highland_pasturing.png" alt="" width="32"> | [**Highland Pasturing (Husbandry)**](/Tarnholm/ris-wiki/wiki/buildings-highland_pastoralism) | [Highland Pastoralism (husbandry)](/Tarnholm/ris-wiki/wiki/buildings-highland_pastoralism) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/roman__horse_2.png" alt="" width="32"> | [**Horse Breeder (Rural)**](/Tarnholm/ris-wiki/wiki/buildings-horse_trainer) | [Horse Trainer](/Tarnholm/ris-wiki/wiki/buildings-horse_trainer) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/roman__incense_1.png" alt="" width="32"> | [**Incense Resin Collectors (Urban)**](/Tarnholm/ris-wiki/wiki/buildings-incense_trader) | [Incense Trader](/Tarnholm/ris-wiki/wiki/buildings-incense_trader) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/roman__ivory_2.png" alt="" width="32"> | [**Ivory Workshop (Rural)**](/Tarnholm/ris-wiki/wiki/buildings-ivory_trade) | [Ivory Trade](/Tarnholm/ris-wiki/wiki/buildings-ivory_trade) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/greek__trader.png" alt="" width="32"> | [**Jewellery Crafter (Industry)**](/Tarnholm/ris-wiki/wiki/buildings-jewelry) | [Jeweller Industry](/Tarnholm/ris-wiki/wiki/buildings-jewelry) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/eastern__temple.png" alt="" width="32"> | [**Karahunj**](/Tarnholm/ris-wiki/wiki/buildings-temples_unique) | [Unique Buildings](/Tarnholm/ris-wiki/wiki/buildings-temples_unique) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/eastern__shrine.png" alt="" width="32"> | [**Kogaionon**](/Tarnholm/ris-wiki/wiki/buildings-temples_unique) | [Unique Buildings](/Tarnholm/ris-wiki/wiki/buildings-temples_unique) |
|  | [**Large Camel Herd (Rural)**](/Tarnholm/ris-wiki/wiki/buildings-camels_trade) | [Camel Herd](/Tarnholm/ris-wiki/wiki/buildings-camels_trade) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/roman__colony_2.png" alt="" width="32"> | [**Large Colony**](/Tarnholm/ris-wiki/wiki/buildings-colony) | [Colonies](/Tarnholm/ris-wiki/wiki/buildings-colony) |
|  | [**Large Grain Imports (Food trade)**](/Tarnholm/ris-wiki/wiki/buildings-grain_imports) | [Grain Imports](/Tarnholm/ris-wiki/wiki/buildings-grain_imports) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/roman__market.png" alt="" width="32"> | [**Local Market**](/Tarnholm/ris-wiki/wiki/buildings-market) | [Traders](/Tarnholm/ris-wiki/wiki/buildings-market) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/roman__marble_2.png" alt="" width="32"> | [**Marble Quarry (Industry)**](/Tarnholm/ris-wiki/wiki/buildings-marble_production) | [Marble Extraction](/Tarnholm/ris-wiki/wiki/buildings-marble_production) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/roman__honey_2.png" alt="" width="32"> | [**Mead Brewer (Rural)**](/Tarnholm/ris-wiki/wiki/buildings-honey_industry) | [Beekeepers](/Tarnholm/ris-wiki/wiki/buildings-honey_industry) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/roman__mill.png" alt="" width="32"> | [**Milling District (Urban)**](/Tarnholm/ris-wiki/wiki/buildings-grain_industry) | [Grain Industry](/Tarnholm/ris-wiki/wiki/buildings-grain_industry) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/barbarian__mines.png" alt="" width="32"> | [**Mines (Industry)**](/Tarnholm/ris-wiki/wiki/buildings-mines) | [Mines](/Tarnholm/ris-wiki/wiki/buildings-mines) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/greek__trader.png" alt="" width="32"> | [**Murex Snail Collectors (Industry)**](/Tarnholm/ris-wiki/wiki/buildings-purple_dye_production) | [Purple Dye Industry](/Tarnholm/ris-wiki/wiki/buildings-purple_dye_production) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/roman__olive_2.png" alt="" width="32"> | [**Olive Press (Rural)**](/Tarnholm/ris-wiki/wiki/buildings-olive_cultivation) | [Olive Oil Production](/Tarnholm/ris-wiki/wiki/buildings-olive_cultivation) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/e_hellenistic__farms_2.png" alt="" width="32"> | [**Palm Wine Maker (Rural)**](/Tarnholm/ris-wiki/wiki/buildings-dates_cultivation) | [Dates Cultivation](/Tarnholm/ris-wiki/wiki/buildings-dates_cultivation) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/roman__papyrus_2.png" alt="" width="32"> | [**Papyrus Maker (Rural)**](/Tarnholm/ris-wiki/wiki/buildings-papyrus_maker) | [Papyrus Exploitation](/Tarnholm/ris-wiki/wiki/buildings-papyrus_maker) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/roman__awesome_temple.png" alt="" width="32"> | [**Paradise of Daphne**](/Tarnholm/ris-wiki/wiki/buildings-temples_unique) | [Unique Buildings](/Tarnholm/ris-wiki/wiki/buildings-temples_unique) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/eastern__temple.png" alt="" width="32"> | [**Persepolis**](/Tarnholm/ris-wiki/wiki/buildings-temples_unique) | [Unique Buildings](/Tarnholm/ris-wiki/wiki/buildings-temples_unique) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/roman__hospital_2.png" alt="" width="32"> | [**Physician's Clinics (Healing)**](/Tarnholm/ris-wiki/wiki/buildings-hospitals) | [Healing](/Tarnholm/ris-wiki/wiki/buildings-hospitals) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/eastern__shrine.png" alt="" width="32"> | [**Pillars of Herakles**](/Tarnholm/ris-wiki/wiki/buildings-temples_unique) | [Unique Buildings](/Tarnholm/ris-wiki/wiki/buildings-temples_unique) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/e_hellenistic__market.png" alt="" width="32"> | [**Pitch Rendering Kilns (Industry)**](/Tarnholm/ris-wiki/wiki/buildings-pitch_gathering) | [Pitch Industry](/Tarnholm/ris-wiki/wiki/buildings-pitch_gathering) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/roman__amphora_maker.png" alt="" width="32"> | [**Pottery Kiln (Urban)**](/Tarnholm/ris-wiki/wiki/buildings-pottery_production) | [Pottery Production](/Tarnholm/ris-wiki/wiki/buildings-pottery_production) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/roman__qanat_network.png" alt="" width="32"> | [**Qanat Network (Crops)**](/Tarnholm/ris-wiki/wiki/buildings-qanat_farming) | [Qanat Irrigated Farming (crops)](/Tarnholm/ris-wiki/wiki/buildings-qanat_farming) |
|  | [**Racing Course (Leisure)**](/Tarnholm/ris-wiki/wiki/buildings-racing_stadium) | [Racing & Athletics](/Tarnholm/ris-wiki/wiki/buildings-racing_stadium) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/roman__reclamation_dike.png" alt="" width="32"> | [**Reclamation Embankments (Crops)**](/Tarnholm/ris-wiki/wiki/buildings-marsh_reclamation) | [Marshland Reclamation Farming (crops)](/Tarnholm/ris-wiki/wiki/buildings-marsh_reclamation) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/e_hellenistic__river_port1.png" alt="" width="32"> | [**River Ports**](/Tarnholm/ris-wiki/wiki/buildings-river_port) | [River Ports](/Tarnholm/ris-wiki/wiki/buildings-river_port) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/roman__salt_2.png" alt="" width="32"> | [**Salt Refiner (Industry)**](/Tarnholm/ris-wiki/wiki/buildings-salt_production) | [Salt Extraction](/Tarnholm/ris-wiki/wiki/buildings-salt_production) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/roman__temple.png" alt="" width="32"> | [**Sanctuary of Asklepios**](/Tarnholm/ris-wiki/wiki/buildings-temples_unique) | [Unique Buildings](/Tarnholm/ris-wiki/wiki/buildings-temples_unique) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/roman__lumber_camp.png" alt="" width="32"> | [**Sawmill (Rural)**](/Tarnholm/ris-wiki/wiki/buildings-timber_industry) | [Lumber Industry](/Tarnholm/ris-wiki/wiki/buildings-timber_industry) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/eastern__farms_1.png" alt="" width="32"> | [**Seasonal Pasture Rotation (Adaptive husbandry)**](/Tarnholm/ris-wiki/wiki/buildings-wetland_pastoralism) | [Wetland Pastoralism (adaptive husbandry)](/Tarnholm/ris-wiki/wiki/buildings-wetland_pastoralism) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/greek__sewers.png" alt="" width="32"> | [**Sewers (Sanitation)**](/Tarnholm/ris-wiki/wiki/buildings-health) | [Sanitation](/Tarnholm/ris-wiki/wiki/buildings-health) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/roman__silk_1.png" alt="" width="32"> | [**Silk Trader (Urban)**](/Tarnholm/ris-wiki/wiki/buildings-silk_trader) | [Silk Trade](/Tarnholm/ris-wiki/wiki/buildings-silk_trader) |
|  | [**Slave Trader (Urban)**](/Tarnholm/ris-wiki/wiki/buildings-slave_market) | [Slave Market](/Tarnholm/ris-wiki/wiki/buildings-slave_market) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/roman__glass_production_1.png" alt="" width="32"> | [**Small Glass Reworking Shop (Urban)**](/Tarnholm/ris-wiki/wiki/buildings-glass_production) | [Glass Industry](/Tarnholm/ris-wiki/wiki/buildings-glass_production) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/roman__wooden_wall.png" alt="" width="32"> | [**Small Stone Wall**](/Tarnholm/ris-wiki/wiki/buildings-defenses) | [Walls](/Tarnholm/ris-wiki/wiki/buildings-defenses) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/roman__spices_1.png" alt="" width="32"> | [**Spice Stall (Urban)**](/Tarnholm/ris-wiki/wiki/buildings-spices_trading) | [Spices Trader](/Tarnholm/ris-wiki/wiki/buildings-spices_trading) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/roman__stone_2.png" alt="" width="32"> | [**Stone Cutter (Industry)**](/Tarnholm/ris-wiki/wiki/buildings-stone_quarry) | [Stone Quarry](/Tarnholm/ris-wiki/wiki/buildings-stone_quarry) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/eastern__awesome_temple.png" alt="" width="32"> | [**Stonehenge**](/Tarnholm/ris-wiki/wiki/buildings-temples_unique) | [Unique Buildings](/Tarnholm/ris-wiki/wiki/buildings-temples_unique) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/roman__sulphur_1.png" alt="" width="32"> | [**Sulphur Mine (Industry)**](/Tarnholm/ris-wiki/wiki/buildings-sulphur_industry) | [Sulphur Industry](/Tarnholm/ris-wiki/wiki/buildings-sulphur_industry) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/roman__hides_1.png" alt="" width="32"> | [**Tannery (Urban)**](/Tarnholm/ris-wiki/wiki/buildings-hides_industry) | [Hides Industry](/Tarnholm/ris-wiki/wiki/buildings-hides_industry) |
|  | [**Tavern (Leisure)**](/Tarnholm/ris-wiki/wiki/buildings-taverns) | [Taverns](/Tarnholm/ris-wiki/wiki/buildings-taverns) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/roman__temple.png" alt="" width="32"> | [**Temple**](/Tarnholm/ris-wiki/wiki/buildings-temples_standard) | [Temples](/Tarnholm/ris-wiki/wiki/buildings-temples_standard) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/barbarian__temple.png" alt="" width="32"> | [**The Carnac Stones**](/Tarnholm/ris-wiki/wiki/buildings-temples_unique) | [Unique Buildings](/Tarnholm/ris-wiki/wiki/buildings-temples_unique) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/eastern__shrine.png" alt="" width="32"> | [**The Oracle of Amon at Siwa**](/Tarnholm/ris-wiki/wiki/buildings-temples_unique) | [Unique Buildings](/Tarnholm/ris-wiki/wiki/buildings-temples_unique) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/roman__shrine.png" alt="" width="32"> | [**The Oracle of Delphi**](/Tarnholm/ris-wiki/wiki/buildings-temples_unique) | [Unique Buildings](/Tarnholm/ris-wiki/wiki/buildings-temples_unique) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/roman__shrine.png" alt="" width="32"> | [**The Oracle of Dodona**](/Tarnholm/ris-wiki/wiki/buildings-temples_unique) | [Unique Buildings](/Tarnholm/ris-wiki/wiki/buildings-temples_unique) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/roman__awesome_temple.png" alt="" width="32"> | [**The Second Temple of Yahweh at Jerusalem**](/Tarnholm/ris-wiki/wiki/buildings-temples_unique) | [Unique Buildings](/Tarnholm/ris-wiki/wiki/buildings-temples_unique) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/roman__temple.png" alt="" width="32"> | [**The Temple of Anahita at Ecbatana**](/Tarnholm/ris-wiki/wiki/buildings-temples_unique) | [Unique Buildings](/Tarnholm/ris-wiki/wiki/buildings-temples_unique) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/carthaginian__temple_unique_sp15.png" alt="" width="32"> | [**The Tophet of Carthage**](/Tarnholm/ris-wiki/wiki/buildings-temples_unique) | [Unique Buildings](/Tarnholm/ris-wiki/wiki/buildings-temples_unique) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/e_hellenistic__trader.png" alt="" width="32"> | [**Toolmakers' Workshop (Industry)**](/Tarnholm/ris-wiki/wiki/buildings-artisans) | [Metalworkers](/Tarnholm/ris-wiki/wiki/buildings-artisans) |
|  | [**Town Theatre (Leisure)**](/Tarnholm/ris-wiki/wiki/buildings-theatres) | [Theatre & Music](/Tarnholm/ris-wiki/wiki/buildings-theatres) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/carthaginian__large_treasury.png" alt="" width="32"> | [**Treasury**](/Tarnholm/ris-wiki/wiki/buildings-capital_treasury) | [Capital Treasury](/Tarnholm/ris-wiki/wiki/buildings-capital_treasury) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/roman__wine_2.png" alt="" width="32"> | [**Vineyard (Rural)**](/Tarnholm/ris-wiki/wiki/buildings-wine_industry) | [Wine Production](/Tarnholm/ris-wiki/wiki/buildings-wine_industry) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/roman__collective_draw_rights.png" alt="" width="32"> | [**Water Covenants (Husbandry)**](/Tarnholm/ris-wiki/wiki/buildings-nomadic_pastoralism) | [Nomadic Pastoralism (husbandry)](/Tarnholm/ris-wiki/wiki/buildings-nomadic_pastoralism) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/carthaginian__garrison_1.png" alt="" width="32"> | [**Waystations and Garrisons**](/Tarnholm/ris-wiki/wiki/buildings-garrison) | [Garrison](/Tarnholm/ris-wiki/wiki/buildings-garrison) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/roman__textiles_1.png" alt="" width="32"> | [**Weavery (Urban)**](/Tarnholm/ris-wiki/wiki/buildings-textiles_production) | [Textile Production](/Tarnholm/ris-wiki/wiki/buildings-textiles_production) |
|  | [**Wooden Arena (Leisure)**](/Tarnholm/ris-wiki/wiki/buildings-amphitheatres) | [Arena's](/Tarnholm/ris-wiki/wiki/buildings-amphitheatres) |

</details>

### Units first raisable here — 0

_No unit first becomes raisable at this size. All 29,797 recruit lines in the mod were resolved to the 749 distinct units they name, and each unit's minimum size taken from the smallest level that can raise it. 745 of them are raisable at this size, every one of them from lower down the ladder._

### What it blocks — none

_Nothing in the mod is withheld for a settlement being **this large or larger**. The size clause
in export_descr_buildings.txt is `settlement_min`, a field on a building level rather than a
condition, and it appears **272** times with **0** of them negated —
a field cannot be. There is no `settlement_max_level` in the file (**0** occurrences) and no
`settlement_min_level` either (**0**), and **0** `requires` expressions in the whole
file mention a settlement size at all._

## At the campaign start

**481** of the 1,306 settlements the campaign file places begin at this size — 36.8% of them. 177 of those are a faction's capital.

<details>
<summary>Who holds them (195 factions)</summary>

| Faction | Culture | Settlements |
|---|---|---:|
| [Free Peoples](/Tarnholm/ris-wiki/wiki/factions-non-playable) | libyan | 93 |
| [Seleucid Empire](/Tarnholm/ris-wiki/wiki/factions-seleucid) | e_hellenistic | 49 |
| [Ptolemaic Empire](/Tarnholm/ris-wiki/wiki/factions-ptolemaic) | e_hellenistic | 41 |
| [Antigonid Kingdom](/Tarnholm/ris-wiki/wiki/factions-antigonid) | w_hellenistic | 16 |
| [Rome](/Tarnholm/ris-wiki/wiki/factions-romans_julii) | roman | 16 |
| [Carthage](/Tarnholm/ris-wiki/wiki/factions-carthage) | carthaginian | 14 |
| [Bactria](/Tarnholm/ris-wiki/wiki/factions-bactria) | e_hellenistic | 6 |
| [Syracuse](/Tarnholm/ris-wiki/wiki/factions-syracuse) | greek | 5 |
| [Characene](/Tarnholm/ris-wiki/wiki/factions-characene) | iranian | 4 |
| [Epirus](/Tarnholm/ris-wiki/wiki/factions-epirus) | w_hellenistic | 4 |
| [Kush](/Tarnholm/ris-wiki/wiki/factions-kush) | ethiopian | 4 |
| [Acarnanian League](/Tarnholm/ris-wiki/wiki/factions-acarnania) | greek | 3 |
| [Aetolian League](/Tarnholm/ris-wiki/wiki/factions-aetolia) | greek | 3 |
| [Boii](/Tarnholm/ris-wiki/wiki/factions-boii) | barbarian | 3 |
| [Bosporans](/Tarnholm/ris-wiki/wiki/factions-bosporan) | w_hellenistic | 3 |
| [Byzantium](/Tarnholm/ris-wiki/wiki/factions-byzantium) | greek | 3 |
| [Illyrian Kingdom](/Tarnholm/ris-wiki/wiki/factions-illyrian_kingdom) | illyrian | 3 |
| [Indians](/Tarnholm/ris-wiki/wiki/factions-indians) | indian | 3 |
| [Minaeans](/Tarnholm/ris-wiki/wiki/factions-minaeans) | arab | 3 |
| [Pontic Pentapolis](/Tarnholm/ris-wiki/wiki/factions-pentapolis) | greek | 3 |
| [Seleucid Dynasts](/Tarnholm/ris-wiki/wiki/factions-non-playable) | e_hellenistic | 3 |
| [Vindelici](/Tarnholm/ris-wiki/wiki/factions-vindelici) | barbarian | 3 |
| [Anartes](/Tarnholm/ris-wiki/wiki/factions-anartes) | barbarian | 2 |
| [Aorsi](/Tarnholm/ris-wiki/wiki/factions-aorsi) | scythian | 2 |
| [Armenia](/Tarnholm/ris-wiki/wiki/factions-armenia) | eastern | 2 |
| [Belli](/Tarnholm/ris-wiki/wiki/factions-belli) | celtiberian | 2 |
| [Boeotians](/Tarnholm/ris-wiki/wiki/factions-boeotia) | greek | 2 |
| [Bruttians](/Tarnholm/ris-wiki/wiki/factions-bruttians) | roman | 2 |
| [Cappadocia](/Tarnholm/ris-wiki/wiki/factions-cappadocia) | iranian | 2 |
| [Cenomani](/Tarnholm/ris-wiki/wiki/factions-cenomani) | barbarian | 2 |
| [Chorasmia](/Tarnholm/ris-wiki/wiki/factions-chorasmia) | scythian | 2 |
| [Dumnonii](/Tarnholm/ris-wiki/wiki/factions-dumnonii) | brittonic | 2 |
| [Galatians](/Tarnholm/ris-wiki/wiki/factions-galatians) | barbarian | 2 |
| [Getae](/Tarnholm/ris-wiki/wiki/factions-getae) | dacian | 2 |
| [Knossos](/Tarnholm/ris-wiki/wiki/factions-knossos) | greek | 2 |
| [Kydonia](/Tarnholm/ris-wiki/wiki/factions-kydonia) | greek | 2 |
| [Liburni](/Tarnholm/ris-wiki/wiki/factions-liburni) | illyrian | 2 |
| [Norici](/Tarnholm/ris-wiki/wiki/factions-norici) | barbarian | 2 |
| [Pontus](/Tarnholm/ris-wiki/wiki/factions-pontus) | iranian | 2 |
| [Royal Sarmatians](/Tarnholm/ris-wiki/wiki/factions-royal_sarmatians) | scythian | 2 |
| [Sequani](/Tarnholm/ris-wiki/wiki/factions-sequani) | barbarian | 2 |
| [Treveri](/Tarnholm/ris-wiki/wiki/factions-treveri) | barbarian | 2 |
| [Tylis](/Tarnholm/ris-wiki/wiki/factions-tylis) | barbarian | 2 |
| [Vaccaei](/Tarnholm/ris-wiki/wiki/factions-vaccaei) | celtiberian | 2 |
| [Volcae](/Tarnholm/ris-wiki/wiki/factions-volcae) | barbarian | 2 |
| [Achaean League](/Tarnholm/ris-wiki/wiki/factions-achaea) | greek | 1 |
| [Aedui](/Tarnholm/ris-wiki/wiki/factions-aedui) | barbarian | 1 |
| [Albanians](/Tarnholm/ris-wiki/wiki/factions-albanians) | eastern | 1 |
| [Allobroges](/Tarnholm/ris-wiki/wiki/factions-allobroges) | barbarian | 1 |
| [Ambrones](/Tarnholm/ris-wiki/wiki/factions-ambrones) | barbarian | 1 |
| [Apuani](/Tarnholm/ris-wiki/wiki/factions-apuani) | barbarian | 1 |
| [Ardiaei](/Tarnholm/ris-wiki/wiki/factions-ardiaei) | illyrian | 1 |
| [Arevaci](/Tarnholm/ris-wiki/wiki/factions-arevaci) | celtiberian | 1 |
| [Armenia Minor](/Tarnholm/ris-wiki/wiki/factions-armenia_minor) | eastern | 1 |
| [Arse](/Tarnholm/ris-wiki/wiki/factions-arse) | iberian | 1 |
| [Arshi](/Tarnholm/ris-wiki/wiki/factions-arshi) | scythian | 1 |
| [Asti](/Tarnholm/ris-wiki/wiki/factions-asti) | thracian | 1 |
| [Astures](/Tarnholm/ris-wiki/wiki/factions-astures) | celtiberian | 1 |
| [Athens](/Tarnholm/ris-wiki/wiki/factions-athens) | greek | 1 |
| [Atropatene](/Tarnholm/ris-wiki/wiki/factions-atropatene) | iranian | 1 |
| [Aulerci](/Tarnholm/ris-wiki/wiki/factions-aulerci) | barbarian | 1 |
| [Axum](/Tarnholm/ris-wiki/wiki/factions-axum) | ethiopian | 1 |
| [Bastarnae](/Tarnholm/ris-wiki/wiki/factions-bastarnae) | germanic | 1 |
| [Basti](/Tarnholm/ris-wiki/wiki/factions-basti) | iberian | 1 |
| [Belgae](/Tarnholm/ris-wiki/wiki/factions-belgae) | barbarian | 1 |
| [Bessi](/Tarnholm/ris-wiki/wiki/factions-bessi) | thracian | 1 |
| [Bithynia](/Tarnholm/ris-wiki/wiki/factions-bithynia) | thracian | 1 |
| [Bituriges](/Tarnholm/ris-wiki/wiki/factions-bituriges) | barbarian | 1 |
| [Breuni](/Tarnholm/ris-wiki/wiki/factions-breuni) | barbarian | 1 |
| [Brigantes](/Tarnholm/ris-wiki/wiki/factions-brigantes) | brittonic | 1 |
| [Cabyle](/Tarnholm/ris-wiki/wiki/factions-cabyle) | thracian | 1 |
| [Cadurci](/Tarnholm/ris-wiki/wiki/factions-cadurci) | barbarian | 1 |
| [Caledonii](/Tarnholm/ris-wiki/wiki/factions-caledonii) | brittonic | 1 |
| [Cantabri](/Tarnholm/ris-wiki/wiki/factions-cantabri) | celtiberian | 1 |
| [Cantiaci](/Tarnholm/ris-wiki/wiki/factions-cantiaci) | brittonic | 1 |
| [Carpetani](/Tarnholm/ris-wiki/wiki/factions-carpetani) | celtiberian | 1 |
| [Catuvellauni](/Tarnholm/ris-wiki/wiki/factions-catuvellauni) | brittonic | 1 |
| [Celtici](/Tarnholm/ris-wiki/wiki/factions-celtici) | celtiberian | 1 |
| [Chatti](/Tarnholm/ris-wiki/wiki/factions-chatti) | germanic | 1 |
| [Chauci](/Tarnholm/ris-wiki/wiki/factions-chauci) | germanic | 1 |
| [Chersonesus](/Tarnholm/ris-wiki/wiki/factions-chersonesus) | greek | 1 |
| [Cherusci](/Tarnholm/ris-wiki/wiki/factions-cherusci) | germanic | 1 |
| [Chios](/Tarnholm/ris-wiki/wiki/factions-chios) | greek | 1 |
| [Cimbri](/Tarnholm/ris-wiki/wiki/factions-cimbri) | germanic | 1 |
| [Cisalpine Boii](/Tarnholm/ris-wiki/wiki/factions-cisalpine_boii) | barbarian | 1 |
| [Cius](/Tarnholm/ris-wiki/wiki/factions-cius) | greek | 1 |
| [Colchians](/Tarnholm/ris-wiki/wiki/factions-colchians) | eastern | 1 |
| [Corsi](/Tarnholm/ris-wiki/wiki/factions-corsi) | barbarian | 1 |
| [Costoboci](/Tarnholm/ris-wiki/wiki/factions-costoboci) | dacian | 1 |
| [Crobyzi](/Tarnholm/ris-wiki/wiki/factions-crobyzi) | dacian | 1 |
| [Cyrene](/Tarnholm/ris-wiki/wiki/factions-cyrene) | e_hellenistic | 1 |
| [Daesitiates](/Tarnholm/ris-wiki/wiki/factions-daesitiates) | illyrian | 1 |
| [Dardania](/Tarnholm/ris-wiki/wiki/factions-dardania) | illyrian | 1 |
| [Delmatae](/Tarnholm/ris-wiki/wiki/factions-delmatae) | illyrian | 1 |
| [Dentheletae](/Tarnholm/ris-wiki/wiki/factions-dentheletae) | thracian | 1 |
| [Durotriges](/Tarnholm/ris-wiki/wiki/factions-durotriges) | brittonic | 1 |
| [Eburones](/Tarnholm/ris-wiki/wiki/factions-eburones) | barbarian | 1 |
| [Edeta](/Tarnholm/ris-wiki/wiki/factions-edeta) | iberian | 1 |
| [Elis](/Tarnholm/ris-wiki/wiki/factions-elis) | greek | 1 |
| [Emporion](/Tarnholm/ris-wiki/wiki/factions-emporion) | greek | 1 |
| [Eravisci](/Tarnholm/ris-wiki/wiki/factions-eravisci) | barbarian | 1 |
| [Frisii](/Tarnholm/ris-wiki/wiki/factions-frisii) | germanic | 1 |
| [Gallaeci](/Tarnholm/ris-wiki/wiki/factions-gallaeci) | celtiberian | 1 |
| [Garamantes](/Tarnholm/ris-wiki/wiki/factions-garamantes) | libyan | 1 |
| [Gauts](/Tarnholm/ris-wiki/wiki/factions-gauts) | germanic | 1 |
| [Gerrha](/Tarnholm/ris-wiki/wiki/factions-gerrha) | arab | 1 |
| [Gortyn](/Tarnholm/ris-wiki/wiki/factions-gortyn) | greek | 1 |
| [Hadhramaut](/Tarnholm/ris-wiki/wiki/factions-hadhramaut) | arab | 1 |
| [Helvetii](/Tarnholm/ris-wiki/wiki/factions-helvetii) | barbarian | 1 |
| [Heniochi](/Tarnholm/ris-wiki/wiki/factions-heniochi) | eastern | 1 |
| [Heraclea Pontica](/Tarnholm/ris-wiki/wiki/factions-heraclea_pontica) | greek | 1 |
| [Hermunduri](/Tarnholm/ris-wiki/wiki/factions-hermunduri) | germanic | 1 |
| [Himyar](/Tarnholm/ris-wiki/wiki/factions-himyar) | arab | 1 |
| [Histri](/Tarnholm/ris-wiki/wiki/factions-histri) | illyrian | 1 |
| [Histria](/Tarnholm/ris-wiki/wiki/factions-histria) | greek | 1 |
| [Iapodes](/Tarnholm/ris-wiki/wiki/factions-iapodes) | illyrian | 1 |
| [Iazyges](/Tarnholm/ris-wiki/wiki/factions-iazyges) | scythian | 1 |
| [Iberians](/Tarnholm/ris-wiki/wiki/factions-iberians) | eastern | 1 |
| [Ilergetes](/Tarnholm/ris-wiki/wiki/factions-ilergetes) | iberian | 1 |
| [Ilici](/Tarnholm/ris-wiki/wiki/factions-ilici) | iberian | 1 |
| [Ingauni](/Tarnholm/ris-wiki/wiki/factions-ingauni) | barbarian | 1 |
| [Insubres](/Tarnholm/ris-wiki/wiki/factions-insubres) | barbarian | 1 |
| [Issa](/Tarnholm/ris-wiki/wiki/factions-issa) | greek | 1 |
| [Iverni](/Tarnholm/ris-wiki/wiki/factions-iverni) | brittonic | 1 |
| [Kucha](/Tarnholm/ris-wiki/wiki/factions-kucha) | scythian | 1 |
| [Labeatae](/Tarnholm/ris-wiki/wiki/factions-labeatae) | illyrian | 1 |
| [Lacetani](/Tarnholm/ris-wiki/wiki/factions-lacetani) | iberian | 1 |
| [Langobardi](/Tarnholm/ris-wiki/wiki/factions-langobardi) | germanic | 1 |
| [Lihyan](/Tarnholm/ris-wiki/wiki/factions-lihyan) | arab | 1 |
| [Lucanians](/Tarnholm/ris-wiki/wiki/factions-lucanians) | roman | 1 |
| [Lugii](/Tarnholm/ris-wiki/wiki/factions-lugii) | germanic | 1 |
| [Lusitanians](/Tarnholm/ris-wiki/wiki/factions-lusitani) | celtiberian | 1 |
| [Lysiad Kingdom](/Tarnholm/ris-wiki/wiki/factions-lysiad) | greek | 1 |
| [Lyttos](/Tarnholm/ris-wiki/wiki/factions-lyttos) | greek | 1 |
| [Maedi](/Tarnholm/ris-wiki/wiki/factions-maedi) | thracian | 1 |
| [Mamertines](/Tarnholm/ris-wiki/wiki/factions-mamertines) | roman | 1 |
| [Marcomanni](/Tarnholm/ris-wiki/wiki/factions-marcomanni) | germanic | 1 |
| [Masaesyli](/Tarnholm/ris-wiki/wiki/factions-masaesyli) | libyan | 1 |
| [Massylii](/Tarnholm/ris-wiki/wiki/factions-massylii) | libyan | 1 |
| [Mauri](/Tarnholm/ris-wiki/wiki/factions-mauri) | libyan | 1 |
| [Messapians](/Tarnholm/ris-wiki/wiki/factions-messapians) | roman | 1 |
| [Messene](/Tarnholm/ris-wiki/wiki/factions-messene) | greek | 1 |
| [Mossynoeci](/Tarnholm/ris-wiki/wiki/factions-mossynoeci) | eastern | 1 |
| [Musulamii](/Tarnholm/ris-wiki/wiki/factions-musulamii) | libyan | 1 |
| [Nabataea](/Tarnholm/ris-wiki/wiki/factions-nabataea) | arab | 1 |
| [Nasamones](/Tarnholm/ris-wiki/wiki/factions-nasamones) | libyan | 1 |
| [Nervii](/Tarnholm/ris-wiki/wiki/factions-nervii) | barbarian | 1 |
| [Odrysian Kingdom](/Tarnholm/ris-wiki/wiki/factions-odrysians) | thracian | 1 |
| [Olbia](/Tarnholm/ris-wiki/wiki/factions-olbia) | greek | 1 |
| [Ordovices](/Tarnholm/ris-wiki/wiki/factions-ordovices) | brittonic | 1 |
| [Paeonia](/Tarnholm/ris-wiki/wiki/factions-paeonia) | thracian | 1 |
| [Palmyra](/Tarnholm/ris-wiki/wiki/factions-palmyra) | arab | 1 |
| [Paphlagonia](/Tarnholm/ris-wiki/wiki/factions-paphlagonia) | anatolian | 1 |
| [Parni](/Tarnholm/ris-wiki/wiki/factions-parni) | iranian | 1 |
| [Pergamon](/Tarnholm/ris-wiki/wiki/factions-pergamon) | w_hellenistic | 1 |
| [Persis](/Tarnholm/ris-wiki/wiki/factions-persis) | iranian | 1 |
| [Picentes](/Tarnholm/ris-wiki/wiki/factions-picentes) | roman | 1 |
| [Priene](/Tarnholm/ris-wiki/wiki/factions-priene) | greek | 1 |
| [Qataban](/Tarnholm/ris-wiki/wiki/factions-qataban) | arab | 1 |
| [Quadi](/Tarnholm/ris-wiki/wiki/factions-quadi) | germanic | 1 |
| [Rhoxolani](/Tarnholm/ris-wiki/wiki/factions-rhoxolani) | scythian | 1 |
| [Royal Scythians](/Tarnholm/ris-wiki/wiki/factions-royal_scythians) | scythian | 1 |
| [Saka](/Tarnholm/ris-wiki/wiki/factions-saka) | scythian | 1 |
| [Salassi](/Tarnholm/ris-wiki/wiki/factions-salassi) | barbarian | 1 |
| [Salluvii](/Tarnholm/ris-wiki/wiki/factions-salluvii) | barbarian | 1 |
| [Samnites](/Tarnholm/ris-wiki/wiki/factions-samnites) | roman | 1 |
| [Sardinians](/Tarnholm/ris-wiki/wiki/factions-sardinians) | iberian | 1 |
| [Sarsinates](/Tarnholm/ris-wiki/wiki/factions-sarsinates) | roman | 1 |
| [Scordisci](/Tarnholm/ris-wiki/wiki/factions-scordisci) | barbarian | 1 |
| [Selge](/Tarnholm/ris-wiki/wiki/factions-selge) | anatolian | 1 |
| [Semnones](/Tarnholm/ris-wiki/wiki/factions-suebi) | germanic | 1 |
| [Silures](/Tarnholm/ris-wiki/wiki/factions-silures) | brittonic | 1 |
| [Siraces](/Tarnholm/ris-wiki/wiki/factions-siraces) | scythian | 1 |
| [Sophene](/Tarnholm/ris-wiki/wiki/factions-sophene) | eastern | 1 |
| [Sotiates](/Tarnholm/ris-wiki/wiki/factions-sotiates) | barbarian | 1 |
| [Sparta](/Tarnholm/ris-wiki/wiki/factions-sparta) | greek | 1 |
| [Sugambri](/Tarnholm/ris-wiki/wiki/factions-sugambri) | germanic | 1 |
| [Taurisci](/Tarnholm/ris-wiki/wiki/factions-taurisci) | barbarian | 1 |
| [Tencteri](/Tarnholm/ris-wiki/wiki/factions-tencteri) | barbarian | 1 |
| [Teurisci](/Tarnholm/ris-wiki/wiki/factions-teurisci) | barbarian | 1 |
| [Thamud](/Tarnholm/ris-wiki/wiki/factions-thamud) | arab | 1 |
| [Timbuktu](/Tarnholm/ris-wiki/wiki/factions-timbuktu) | ethiopian | 1 |
| [Trapezus](/Tarnholm/ris-wiki/wiki/factions-trapezus) | greek | 1 |
| [Triballi](/Tarnholm/ris-wiki/wiki/factions-triballi) | thracian | 1 |
| [Trinovantes](/Tarnholm/ris-wiki/wiki/factions-trinovantes) | brittonic | 1 |
| [Tyragetae](/Tarnholm/ris-wiki/wiki/factions-tyragetae) | dacian | 1 |
| [Ubii](/Tarnholm/ris-wiki/wiki/factions-ubii) | barbarian | 1 |
| [Usipetes](/Tarnholm/ris-wiki/wiki/factions-usipetes) | barbarian | 1 |
| [Vascones](/Tarnholm/ris-wiki/wiki/factions-vascones) | celtiberian | 1 |
| [Venedae](/Tarnholm/ris-wiki/wiki/factions-venedae) | germanic | 1 |
| [Veneti](/Tarnholm/ris-wiki/wiki/factions-veneti) | barbarian | 1 |
| [Veneti (Gauls)](/Tarnholm/ris-wiki/wiki/factions-veneti_gallia) | barbarian | 1 |
| [Vettones](/Tarnholm/ris-wiki/wiki/factions-vettones) | celtiberian | 1 |
| [Volcae (Gaul)](/Tarnholm/ris-wiki/wiki/factions-volcae_gallia) | barbarian | 1 |
| [Volsinii](/Tarnholm/ris-wiki/wiki/factions-volsinii) | roman | 1 |

</details>

<details>
<summary>Every settlement that begins at this size (481)</summary>

| Settlement | Held by | Population | Buildings |
|---|---|---:|---:|
| [Abdera-Thraike](/Tarnholm/ris-wiki/wiki/settlements-Abdera-Thraike) | [Free Peoples](/Tarnholm/ris-wiki/wiki/factions-non-playable) | 2,800 | 7 |
| [Abydos](/Tarnholm/ris-wiki/wiki/settlements-Abydos) | [Seleucid Empire](/Tarnholm/ris-wiki/wiki/factions-seleucid) | 2,800 | 10 |
| [Acerrae](/Tarnholm/ris-wiki/wiki/settlements-Acerrae) | [Insubres](/Tarnholm/ris-wiki/wiki/factions-insubres) | 2,500 | 12 |
| [Adramyttion](/Tarnholm/ris-wiki/wiki/settlements-Adramyttion) | [Seleucid Empire](/Tarnholm/ris-wiki/wiki/factions-seleucid) | 3,400 | 12 |
| [Adrapana](/Tarnholm/ris-wiki/wiki/settlements-Adrapana) | [Seleucid Empire](/Tarnholm/ris-wiki/wiki/factions-seleucid) | 2,000 | 9 |
| [Aigion](/Tarnholm/ris-wiki/wiki/settlements-Aigion) ★ | [Achaean League](/Tarnholm/ris-wiki/wiki/factions-achaea) | 3,200 | 12 |
| [Aigyssos](/Tarnholm/ris-wiki/wiki/settlements-Aigyssos) | [Free Peoples](/Tarnholm/ris-wiki/wiki/factions-non-playable) | 1,900 | 8 |
| [Ainos](/Tarnholm/ris-wiki/wiki/settlements-Ainos) | [Free Peoples](/Tarnholm/ris-wiki/wiki/factions-non-playable) | 1,800 | 9 |
| [Alexandreia-Charax](/Tarnholm/ris-wiki/wiki/settlements-Alexandreia-Charax) ★ | [Characene](/Tarnholm/ris-wiki/wiki/factions-characene) | 3,100 | 11 |
| [Alexandreia-Drangiane](/Tarnholm/ris-wiki/wiki/settlements-Alexandreia-Drangiane) | [Seleucid Empire](/Tarnholm/ris-wiki/wiki/factions-seleucid) | 2,600 | 10 |
| [Alexandreia-Indos](/Tarnholm/ris-wiki/wiki/settlements-Alexandreia-Indos) | [Free Peoples](/Tarnholm/ris-wiki/wiki/factions-non-playable) | 3,200 | 9 |
| [Alexandreia-Karmania](/Tarnholm/ris-wiki/wiki/settlements-Alexandreia-Karmania) | [Seleucid Empire](/Tarnholm/ris-wiki/wiki/factions-seleucid) | 2,900 | 11 |
| [Amadoka](/Tarnholm/ris-wiki/wiki/settlements-Amadoka) | [Free Peoples](/Tarnholm/ris-wiki/wiki/factions-non-playable) | 2,900 | 8 |
| [Amaseia](/Tarnholm/ris-wiki/wiki/settlements-Amaseia) ★ | [Pontus](/Tarnholm/ris-wiki/wiki/factions-pontus) | 4,400 | 13 |
| [Amathous](/Tarnholm/ris-wiki/wiki/settlements-Amathous) | [Ptolemaic Empire](/Tarnholm/ris-wiki/wiki/factions-ptolemaic) | 2,600 | 13 |
| [Ambrakia](/Tarnholm/ris-wiki/wiki/settlements-Ambrakia) ★ | [Epirus](/Tarnholm/ris-wiki/wiki/factions-epirus) | 4,600 | 14 |
| [Amisos](/Tarnholm/ris-wiki/wiki/settlements-Amisos) | [Free Peoples](/Tarnholm/ris-wiki/wiki/factions-non-playable) | 4,100 | 10 |
| [Amphipolis-Chalybonitis](/Tarnholm/ris-wiki/wiki/settlements-Amphipolis-Chalybonitis) | [Seleucid Empire](/Tarnholm/ris-wiki/wiki/factions-seleucid) | 2,200 | 10 |
| [Anartium](/Tarnholm/ris-wiki/wiki/settlements-Anartium) | [Anartes](/Tarnholm/ris-wiki/wiki/factions-anartes) | 3,900 | 11 |
| [Anavum](/Tarnholm/ris-wiki/wiki/settlements-Anavum) | [Free Peoples](/Tarnholm/ris-wiki/wiki/factions-non-playable) | 5,100 | 7 |
| [Ankon](/Tarnholm/ris-wiki/wiki/settlements-Ankon) | [Free Peoples](/Tarnholm/ris-wiki/wiki/factions-non-playable) | 3,800 | 7 |
| [Ansamenium](/Tarnholm/ris-wiki/wiki/settlements-Ansamenium) | [Free Peoples](/Tarnholm/ris-wiki/wiki/factions-non-playable) | 2,300 | 7 |
| [Antiocheia-Skythia](/Tarnholm/ris-wiki/wiki/settlements-Antiocheia-Skythia) | [Bactria](/Tarnholm/ris-wiki/wiki/factions-bactria) | 2,800 | 13 |
| [Aornos-Baktria](/Tarnholm/ris-wiki/wiki/settlements-Aornos-Baktria) | [Bactria](/Tarnholm/ris-wiki/wiki/factions-bactria) | 1,600 | 10 |
| [Aorson Taphai](/Tarnholm/ris-wiki/wiki/settlements-Aorson_Taphai) | [Aorsi](/Tarnholm/ris-wiki/wiki/factions-aorsi) | 2,800 | 11 |
| [Apameia-Kelainai](/Tarnholm/ris-wiki/wiki/settlements-Apameia-Kelainai) | [Seleucid Empire](/Tarnholm/ris-wiki/wiki/factions-seleucid) | 5,000 | 12 |
| [Apameia-Rhagiane](/Tarnholm/ris-wiki/wiki/settlements-Apameia-Rhagiane) | [Seleucid Empire](/Tarnholm/ris-wiki/wiki/factions-seleucid) | 2,800 | 11 |
| [Apameia-Sittakene](/Tarnholm/ris-wiki/wiki/settlements-Apameia-Sittakene) | [Seleucid Empire](/Tarnholm/ris-wiki/wiki/factions-seleucid) | 3,500 | 12 |
| [Apameia-Zeugma](/Tarnholm/ris-wiki/wiki/settlements-Apameia-Zeugma) | [Seleucid Empire](/Tarnholm/ris-wiki/wiki/factions-seleucid) | 1,900 | 12 |
| [Apollonia-Pontos](/Tarnholm/ris-wiki/wiki/settlements-Apollonia-Pontos) | [Pontic Pentapolis](/Tarnholm/ris-wiki/wiki/factions-pentapolis) | 3,500 | 10 |
| [Aptera](/Tarnholm/ris-wiki/wiki/settlements-Aptera) | [Knossos](/Tarnholm/ris-wiki/wiki/factions-knossos) | 2,400 | 10 |
| [Apua](/Tarnholm/ris-wiki/wiki/settlements-Apua) ★ | [Apuani](/Tarnholm/ris-wiki/wiki/factions-apuani) | 2,800 | 10 |
| [Apulum](/Tarnholm/ris-wiki/wiki/settlements-Apulum) | [Free Peoples](/Tarnholm/ris-wiki/wiki/factions-non-playable) | 3,900 | 7 |
| [Aquincum](/Tarnholm/ris-wiki/wiki/settlements-Aquincum) ★ | [Eravisci](/Tarnholm/ris-wiki/wiki/factions-eravisci) | 2,400 | 12 |
| [Aracillum](/Tarnholm/ris-wiki/wiki/settlements-Aracillum) ★ | [Cantabri](/Tarnholm/ris-wiki/wiki/factions-cantabri) | 1,800 | 12 |
| [Arbela](/Tarnholm/ris-wiki/wiki/settlements-Arbela) | [Seleucid Empire](/Tarnholm/ris-wiki/wiki/factions-seleucid) | 3,000 | 13 |
| [Arbucala](/Tarnholm/ris-wiki/wiki/settlements-Arbucala) | [Free Peoples](/Tarnholm/ris-wiki/wiki/factions-non-playable) | 1,900 | 6 |
| [Arcidava](/Tarnholm/ris-wiki/wiki/settlements-Arcidava) | [Free Peoples](/Tarnholm/ris-wiki/wiki/factions-non-playable) | 2,700 | 7 |
| [Arctaunum](/Tarnholm/ris-wiki/wiki/settlements-Arctaunum) ★ | [Ubii](/Tarnholm/ris-wiki/wiki/factions-ubii) | 2,400 | 9 |
| [Arduba](/Tarnholm/ris-wiki/wiki/settlements-Arduba) ★ | [Daesitiates](/Tarnholm/ris-wiki/wiki/factions-daesitiates) | 2,900 | 11 |
| [Argedava](/Tarnholm/ris-wiki/wiki/settlements-Argedava) | [Free Peoples](/Tarnholm/ris-wiki/wiki/factions-non-playable) | 2,700 | 6 |
| [Argos Orestikon](/Tarnholm/ris-wiki/wiki/settlements-Argos_Orestikon) | [Antigonid Kingdom](/Tarnholm/ris-wiki/wiki/factions-antigonid) | 2,600 | 10 |
| [Arigaion](/Tarnholm/ris-wiki/wiki/settlements-Arigaion) | [Indians](/Tarnholm/ris-wiki/wiki/factions-indians) | 2,000 | 11 |
| [Armavir](/Tarnholm/ris-wiki/wiki/settlements-Armavir) ★ | [Armenia](/Tarnholm/ris-wiki/wiki/factions-armenia) | 4,500 | 13 |
| [Arpi](/Tarnholm/ris-wiki/wiki/settlements-Arpi) | [Rome](/Tarnholm/ris-wiki/wiki/factions-romans_julii) | 2,900 | 13 |
| [Arretium](/Tarnholm/ris-wiki/wiki/settlements-Arretium) | [Rome](/Tarnholm/ris-wiki/wiki/factions-romans_julii) | 5,100 | 13 |
| [Arrhapa](/Tarnholm/ris-wiki/wiki/settlements-Arrhapa) | [Seleucid Empire](/Tarnholm/ris-wiki/wiki/factions-seleucid) | 1,800 | 10 |
| [Arse](/Tarnholm/ris-wiki/wiki/settlements-Arse) ★ | [Arse](/Tarnholm/ris-wiki/wiki/factions-arse) | 6,200 | 12 |
| [Arshi](/Tarnholm/ris-wiki/wiki/settlements-Arshi) ★ | [Arshi](/Tarnholm/ris-wiki/wiki/factions-arshi) | 3,200 | 9 |
| [Arsinoe-Kyrenaike](/Tarnholm/ris-wiki/wiki/settlements-Arsinoe-Kyrenaike) | [Cyrene](/Tarnholm/ris-wiki/wiki/factions-cyrene) | 2,600 | 11 |
| [Artemita](/Tarnholm/ris-wiki/wiki/settlements-Artemita) | [Seleucid Empire](/Tarnholm/ris-wiki/wiki/factions-seleucid) | 2,300 | 12 |
| [Asachaiopolis](/Tarnholm/ris-wiki/wiki/settlements-Asachaiopolis) | [Free Peoples](/Tarnholm/ris-wiki/wiki/factions-non-playable) | 3,100 | 6 |
| [Ascalingium](/Tarnholm/ris-wiki/wiki/settlements-Ascalingium) ★ | [Cherusci](/Tarnholm/ris-wiki/wiki/factions-cherusci) | 2,900 | 9 |
| [Asculum](/Tarnholm/ris-wiki/wiki/settlements-Asculum) ★ | [Picentes](/Tarnholm/ris-wiki/wiki/factions-picentes) | 3,900 | 12 |
| [Askalon](/Tarnholm/ris-wiki/wiki/settlements-Askalon) | [Ptolemaic Empire](/Tarnholm/ris-wiki/wiki/factions-ptolemaic) | 3,400 | 11 |
| [Aspendos](/Tarnholm/ris-wiki/wiki/settlements-Aspendos) | [Ptolemaic Empire](/Tarnholm/ris-wiki/wiki/factions-ptolemaic) | 2,300 | 11 |
| [Assur](/Tarnholm/ris-wiki/wiki/settlements-Assur) | [Seleucid Empire](/Tarnholm/ris-wiki/wiki/factions-seleucid) | 2,900 | 12 |
| [Atanagrus](/Tarnholm/ris-wiki/wiki/settlements-Atanagrus) ★ | [Ilergetes](/Tarnholm/ris-wiki/wiki/factions-ilergetes) | 1,900 | 11 |
| [Atria](/Tarnholm/ris-wiki/wiki/settlements-Atria) | [Free Peoples](/Tarnholm/ris-wiki/wiki/factions-non-playable) | 2,100 | 7 |
| [Augila](/Tarnholm/ris-wiki/wiki/settlements-Augila) ★ | [Nasamones](/Tarnholm/ris-wiki/wiki/factions-nasamones) | 2,000 | 9 |
| [Autariaton Teichos](/Tarnholm/ris-wiki/wiki/settlements-Autariaton_Teichos) | [Free Peoples](/Tarnholm/ris-wiki/wiki/factions-non-playable) | 2,900 | 6 |
| [Auxoume](/Tarnholm/ris-wiki/wiki/settlements-Auxoume) ★ | [Axum](/Tarnholm/ris-wiki/wiki/factions-axum) | 3,000 | 10 |
| [Avaricum](/Tarnholm/ris-wiki/wiki/settlements-Avaricum) ★ | [Bituriges](/Tarnholm/ris-wiki/wiki/factions-bituriges) | 3,700 | 11 |
| [Azotos](/Tarnholm/ris-wiki/wiki/settlements-Azotos) | [Ptolemaic Empire](/Tarnholm/ris-wiki/wiki/factions-ptolemaic) | 2,200 | 10 |
| [Baklanaza](/Tarnholm/ris-wiki/wiki/settlements-Baklanaza) ★ | [Thamud](/Tarnholm/ris-wiki/wiki/factions-thamud) | 2,700 | 10 |
| [Basilikon Sauromaton Taphai](/Tarnholm/ris-wiki/wiki/settlements-Basilikon_Sauromaton_Taphai) ★ | [Royal Sarmatians](/Tarnholm/ris-wiki/wiki/factions-royal_sarmatians) | 2,700 | 10 |
| [Basti](/Tarnholm/ris-wiki/wiki/settlements-Basti) ★ | [Basti](/Tarnholm/ris-wiki/wiki/factions-basti) | 3,400 | 12 |
| [Bedacum](/Tarnholm/ris-wiki/wiki/settlements-Bedacum) | [Free Peoples](/Tarnholm/ris-wiki/wiki/factions-non-playable) | 2,700 | 8 |
| [Berenike-Trogodytike](/Tarnholm/ris-wiki/wiki/settlements-Berenike-Trogodytike) | [Ptolemaic Empire](/Tarnholm/ris-wiki/wiki/factions-ptolemaic) | 2,800 | 10 |
| [Beroia](/Tarnholm/ris-wiki/wiki/settlements-Beroia) | [Antigonid Kingdom](/Tarnholm/ris-wiki/wiki/factions-antigonid) | 4,000 | 13 |
| [Beroia-Syria](/Tarnholm/ris-wiki/wiki/settlements-Beroia-Syria) | [Seleucid Empire](/Tarnholm/ris-wiki/wiki/factions-seleucid) | 2,700 | 11 |
| [Binagara](/Tarnholm/ris-wiki/wiki/settlements-Binagara) | [Free Peoples](/Tarnholm/ris-wiki/wiki/factions-non-playable) | 3,600 | 8 |
| [Bizye](/Tarnholm/ris-wiki/wiki/settlements-Bizye) ★ | [Asti](/Tarnholm/ris-wiki/wiki/factions-asti) | 3,200 | 11 |
| [Bloukion](/Tarnholm/ris-wiki/wiki/settlements-Bloukion) | [Galatians](/Tarnholm/ris-wiki/wiki/factions-galatians) | 2,400 | 7 |
| [Bovianum](/Tarnholm/ris-wiki/wiki/settlements-Bovianum) ★ | [Samnites](/Tarnholm/ris-wiki/wiki/factions-samnites) | 2,300 | 9 |
| [Bracarium](/Tarnholm/ris-wiki/wiki/settlements-Bracarium) ★ | [Gallaeci](/Tarnholm/ris-wiki/wiki/factions-gallaeci) | 2,000 | 11 |
| [Brenodurum](/Tarnholm/ris-wiki/wiki/settlements-Brenodurum) | [Sequani](/Tarnholm/ris-wiki/wiki/factions-sequani) | 3,200 | 9 |
| [Brigantium](/Tarnholm/ris-wiki/wiki/settlements-Brigantium) ★ | [Brigantes](/Tarnholm/ris-wiki/wiki/factions-brigantes) | 2,300 | 12 |
| [Brixia](/Tarnholm/ris-wiki/wiki/settlements-Brixia) ★ | [Cenomani](/Tarnholm/ris-wiki/wiki/factions-cenomani) | 4,300 | 11 |
| [Brundisium](/Tarnholm/ris-wiki/wiki/settlements-Brundisium) ★ | [Messapians](/Tarnholm/ris-wiki/wiki/factions-messapians) | 3,200 | 12 |
| [Byblos](/Tarnholm/ris-wiki/wiki/settlements-Byblos) | [Seleucid Empire](/Tarnholm/ris-wiki/wiki/factions-seleucid) | 2,800 | 12 |
| [Bylazora](/Tarnholm/ris-wiki/wiki/settlements-Bylazora) ★ | [Paeonia](/Tarnholm/ris-wiki/wiki/factions-paeonia) | 3,000 | 11 |
| [Byllis-Amantia](/Tarnholm/ris-wiki/wiki/settlements-Byllis-Amantia) | [Free Peoples](/Tarnholm/ris-wiki/wiki/factions-non-playable) | 4,100 | 8 |
| [Byzantium](/Tarnholm/ris-wiki/wiki/settlements-Byzantium) ★ | [Byzantium](/Tarnholm/ris-wiki/wiki/factions-byzantium) | 4,600 | 14 |
| [Cabillonum](/Tarnholm/ris-wiki/wiki/settlements-Cabillonum) ★ | [Aedui](/Tarnholm/ris-wiki/wiki/factions-aedui) | 4,200 | 11 |
| [Cambodunum](/Tarnholm/ris-wiki/wiki/settlements-Cambodunum) | [Free Peoples](/Tarnholm/ris-wiki/wiki/factions-non-playable) | 2,300 | 7 |
| [Canduum](/Tarnholm/ris-wiki/wiki/settlements-Canduum) ★ | [Chatti](/Tarnholm/ris-wiki/wiki/factions-chatti) | 3,800 | 11 |
| [Canusium](/Tarnholm/ris-wiki/wiki/settlements-Canusium) | [Rome](/Tarnholm/ris-wiki/wiki/factions-romans_julii) | 2,400 | 11 |
| [Capsa](/Tarnholm/ris-wiki/wiki/settlements-Capsa) | [Free Peoples](/Tarnholm/ris-wiki/wiki/factions-non-playable) | 3,700 | 7 |
| [Caralis](/Tarnholm/ris-wiki/wiki/settlements-Caralis) | [Carthage](/Tarnholm/ris-wiki/wiki/factions-carthage) | 2,800 | 14 |
| [Carrodunum-Ambronia](/Tarnholm/ris-wiki/wiki/settlements-Carrodunum-Ambronia) ★ | [Ambrones](/Tarnholm/ris-wiki/wiki/factions-ambrones) | 2,100 | 9 |
| [Carteia](/Tarnholm/ris-wiki/wiki/settlements-Carteia) | [Carthage](/Tarnholm/ris-wiki/wiki/factions-carthage) | 3,200 | 14 |
| [Castrum Caledoniorum](/Tarnholm/ris-wiki/wiki/settlements-Castrum_Caledoniorum) ★ | [Caledonii](/Tarnholm/ris-wiki/wiki/factions-caledonii) | 2,200 | 11 |
| [Castrum Cantiacorum](/Tarnholm/ris-wiki/wiki/settlements-Castrum_Cantiacorum) ★ | [Cantiaci](/Tarnholm/ris-wiki/wiki/factions-cantiaci) | 2,250 | 11 |
| [Castrum Dumnoniorum](/Tarnholm/ris-wiki/wiki/settlements-Castrum_Dumnoniorum) ★ | [Dumnonii](/Tarnholm/ris-wiki/wiki/factions-dumnonii) | 1,800 | 11 |
| [Castrum Durotrigum](/Tarnholm/ris-wiki/wiki/settlements-Castrum_Durotrigum) ★ | [Durotriges](/Tarnholm/ris-wiki/wiki/factions-durotriges) | 1,900 | 13 |
| [Castrum Gaetulorum](/Tarnholm/ris-wiki/wiki/settlements-Castrum_Gaetulorum) ★ | [Musulamii](/Tarnholm/ris-wiki/wiki/factions-musulamii) | 2,000 | 9 |
| [Castrum Ordovicum](/Tarnholm/ris-wiki/wiki/settlements-Castrum_Ordovicum) ★ | [Ordovices](/Tarnholm/ris-wiki/wiki/factions-ordovices) | 1,700 | 10 |
| [Castrum Trinobantium](/Tarnholm/ris-wiki/wiki/settlements-Castrum_Trinobantium) ★ | [Trinovantes](/Tarnholm/ris-wiki/wiki/factions-trinovantes) | 2,400 | 12 |
| [Catuvellaunium](/Tarnholm/ris-wiki/wiki/settlements-Catuvellaunium) ★ | [Catuvellauni](/Tarnholm/ris-wiki/wiki/factions-catuvellauni) | 2,100 | 12 |
| [Cauca](/Tarnholm/ris-wiki/wiki/settlements-Cauca) | [Free Peoples](/Tarnholm/ris-wiki/wiki/factions-non-playable) | 3,300 | 6 |
| [Ceutronium](/Tarnholm/ris-wiki/wiki/settlements-Ceutronium) | [Free Peoples](/Tarnholm/ris-wiki/wiki/factions-non-playable) | 2,900 | 8 |
| [Chabala](/Tarnholm/ris-wiki/wiki/settlements-Chabala) ★ | [Albanians](/Tarnholm/ris-wiki/wiki/factions-albanians) | 2,300 | 11 |
| [Chalkedon](/Tarnholm/ris-wiki/wiki/settlements-Chalkedon) | [Byzantium](/Tarnholm/ris-wiki/wiki/factions-byzantium) | 2,800 | 11 |
| [Chalkis](/Tarnholm/ris-wiki/wiki/settlements-Chalkis) | [Antigonid Kingdom](/Tarnholm/ris-wiki/wiki/factions-antigonid) | 4,000 | 14 |
| [Chersonesos](/Tarnholm/ris-wiki/wiki/settlements-Chersonesos) ★ | [Chersonesus](/Tarnholm/ris-wiki/wiki/factions-chersonesus) | 3,200 | 13 |
| [Chios](/Tarnholm/ris-wiki/wiki/settlements-Chios) ★ | [Chios](/Tarnholm/ris-wiki/wiki/factions-chios) | 4,200 | 14 |
| [Chorasmia](/Tarnholm/ris-wiki/wiki/settlements-Chorasmia) ★ | [Chorasmia](/Tarnholm/ris-wiki/wiki/factions-chorasmia) | 3,300 | 12 |
| [Cimbrium](/Tarnholm/ris-wiki/wiki/settlements-Cimbrium) ★ | [Cimbri](/Tarnholm/ris-wiki/wiki/factions-cimbri) | 2,800 | 9 |
| [Cirta](/Tarnholm/ris-wiki/wiki/settlements-Cirta) | [Free Peoples](/Tarnholm/ris-wiki/wiki/factions-non-playable) | 5,100 | 8 |
| [Cissa](/Tarnholm/ris-wiki/wiki/settlements-Cissa) | [Free Peoples](/Tarnholm/ris-wiki/wiki/factions-non-playable) | 2,000 | 10 |
| [Clupea](/Tarnholm/ris-wiki/wiki/settlements-Clupea) | [Carthage](/Tarnholm/ris-wiki/wiki/factions-carthage) | 2,700 | 12 |
| [Comum](/Tarnholm/ris-wiki/wiki/settlements-Comum) | [Free Peoples](/Tarnholm/ris-wiki/wiki/factions-non-playable) | 2,300 | 8 |
| [Conistorgis](/Tarnholm/ris-wiki/wiki/settlements-Conistorgis) | [Free Peoples](/Tarnholm/ris-wiki/wiki/factions-non-playable) | 2,200 | 7 |
| [Consentia](/Tarnholm/ris-wiki/wiki/settlements-Consentia) ★ | [Bruttians](/Tarnholm/ris-wiki/wiki/factions-bruttians) | 3,100 | 13 |
| [Contrebia Belaisca](/Tarnholm/ris-wiki/wiki/settlements-Contrebia_Belaisca) | [Belli](/Tarnholm/ris-wiki/wiki/factions-belli) | 2,100 | 9 |
| [Corduba](/Tarnholm/ris-wiki/wiki/settlements-Corduba) | [Free Peoples](/Tarnholm/ris-wiki/wiki/factions-non-playable) | 5,900 | 9 |
| [Coridorgis](/Tarnholm/ris-wiki/wiki/settlements-Coridorgis) | [Volcae](/Tarnholm/ris-wiki/wiki/factions-volcae) | 2,800 | 9 |
| [Cornus](/Tarnholm/ris-wiki/wiki/settlements-Cornus) ★ | [Sardinians](/Tarnholm/ris-wiki/wiki/factions-sardinians) | 2,200 | 11 |
| [Cosa](/Tarnholm/ris-wiki/wiki/settlements-Cosa) | [Rome](/Tarnholm/ris-wiki/wiki/factions-romans_julii) | 3,000 | 14 |
| [Damasia](/Tarnholm/ris-wiki/wiki/settlements-Damasia) | [Vindelici](/Tarnholm/ris-wiki/wiki/factions-vindelici) | 3,800 | 9 |
| [Daorson](/Tarnholm/ris-wiki/wiki/settlements-Daorson) | [Free Peoples](/Tarnholm/ris-wiki/wiki/factions-non-playable) | 3,500 | 9 |
| [Dardanopolis](/Tarnholm/ris-wiki/wiki/settlements-Dardanopolis) ★ | [Dardania](/Tarnholm/ris-wiki/wiki/factions-dardania) | 3,000 | 9 |
| [Daskyleion](/Tarnholm/ris-wiki/wiki/settlements-Daskyleion) | [Seleucid Empire](/Tarnholm/ris-wiki/wiki/factions-seleucid) | 2,900 | 13 |
| [Debelton](/Tarnholm/ris-wiki/wiki/settlements-Debelton) | [Tylis](/Tarnholm/ris-wiki/wiki/factions-tylis) | 2,600 | 10 |
| [Deciatium](/Tarnholm/ris-wiki/wiki/settlements-Deciatium) | [Free Peoples](/Tarnholm/ris-wiki/wiki/factions-non-playable) | 2,100 | 6 |
| [Delmium](/Tarnholm/ris-wiki/wiki/settlements-Delmium) ★ | [Delmatae](/Tarnholm/ris-wiki/wiki/factions-delmatae) | 3,100 | 10 |
| [Demetrias](/Tarnholm/ris-wiki/wiki/settlements-Demetrias) | [Antigonid Kingdom](/Tarnholm/ris-wiki/wiki/factions-antigonid) | 3,500 | 12 |
| [Diablintium](/Tarnholm/ris-wiki/wiki/settlements-Diablintium) ★ | [Aulerci](/Tarnholm/ris-wiki/wiki/factions-aulerci) | 2,000 | 11 |
| [Dimale](/Tarnholm/ris-wiki/wiki/settlements-Dimale) | [Illyrian Kingdom](/Tarnholm/ris-wiki/wiki/factions-illyrian_kingdom) | 3,500 | 12 |
| [Dioskourias](/Tarnholm/ris-wiki/wiki/settlements-Dioskourias) | [Free Peoples](/Tarnholm/ris-wiki/wiki/factions-non-playable) | 2,900 | 10 |
| [Doura-Europos](/Tarnholm/ris-wiki/wiki/settlements-Doura-Europos) | [Seleucid Empire](/Tarnholm/ris-wiki/wiki/factions-seleucid) | 2,100 | 13 |
| [Dourostoron](/Tarnholm/ris-wiki/wiki/settlements-Dourostoron) ★ | [Getae](/Tarnholm/ris-wiki/wiki/factions-getae) | 3,000 | 9 |
| [Durotincum](/Tarnholm/ris-wiki/wiki/settlements-Durotincum) | [Free Peoples](/Tarnholm/ris-wiki/wiki/factions-non-playable) | 2,900 | 9 |
| [Ebora](/Tarnholm/ris-wiki/wiki/settlements-Ebora) ★ | [Celtici](/Tarnholm/ris-wiki/wiki/factions-celtici) | 2,600 | 12 |
| [Eburodunum-Boihaemum](/Tarnholm/ris-wiki/wiki/settlements-Eburodunum-Boihaemum) ★ | [Boii](/Tarnholm/ris-wiki/wiki/factions-boii) | 4,600 | 12 |
| [Eburonium](/Tarnholm/ris-wiki/wiki/settlements-Eburonium) ★ | [Eburones](/Tarnholm/ris-wiki/wiki/factions-eburones) | 2,000 | 10 |
| [Edessa](/Tarnholm/ris-wiki/wiki/settlements-Edessa) | [Seleucid Empire](/Tarnholm/ris-wiki/wiki/factions-seleucid) | 3,800 | 12 |
| [Edessa-Bottiaia](/Tarnholm/ris-wiki/wiki/settlements-Edessa-Bottiaia) | [Antigonid Kingdom](/Tarnholm/ris-wiki/wiki/factions-antigonid) | 2,300 | 10 |
| [Edeta](/Tarnholm/ris-wiki/wiki/settlements-Edeta) ★ | [Edeta](/Tarnholm/ris-wiki/wiki/factions-edeta) | 3,700 | 11 |
| [Egra](/Tarnholm/ris-wiki/wiki/settlements-Egra) ★ | [Lihyan](/Tarnholm/ris-wiki/wiki/factions-lihyan) | 2,200 | 9 |
| [Elaious](/Tarnholm/ris-wiki/wiki/settlements-Elaious) | [Seleucid Empire](/Tarnholm/ris-wiki/wiki/factions-seleucid) | 2,100 | 10 |
| [Elateia](/Tarnholm/ris-wiki/wiki/settlements-Elateia) | [Free Peoples](/Tarnholm/ris-wiki/wiki/factions-non-playable) | 2,600 | 7 |
| [Elis](/Tarnholm/ris-wiki/wiki/settlements-Elis) ★ | [Elis](/Tarnholm/ris-wiki/wiki/factions-elis) | 3,000 | 14 |
| [Elusatium](/Tarnholm/ris-wiki/wiki/settlements-Elusatium) | [Free Peoples](/Tarnholm/ris-wiki/wiki/factions-non-playable) | 2,900 | 8 |
| [Emporion](/Tarnholm/ris-wiki/wiki/settlements-Emporion) ★ | [Emporion](/Tarnholm/ris-wiki/wiki/factions-emporion) | 5,200 | 12 |
| [Enna](/Tarnholm/ris-wiki/wiki/settlements-Enna) | [Free Peoples](/Tarnholm/ris-wiki/wiki/factions-non-playable) | 2,500 | 7 |
| [Epidamnos](/Tarnholm/ris-wiki/wiki/settlements-Epidamnos) | [Illyrian Kingdom](/Tarnholm/ris-wiki/wiki/factions-illyrian_kingdom) | 4,600 | 11 |
| [Epizephyrian Locri](/Tarnholm/ris-wiki/wiki/settlements-Epizephyrian_Locri) | [Rome](/Tarnholm/ris-wiki/wiki/factions-romans_julii) | 3,100 | 9 |
| [Erakton](/Tarnholm/ris-wiki/wiki/settlements-Erakton) | [Free Peoples](/Tarnholm/ris-wiki/wiki/factions-non-playable) | 2,100 | 6 |
| [Eretria](/Tarnholm/ris-wiki/wiki/settlements-Eretria) | [Antigonid Kingdom](/Tarnholm/ris-wiki/wiki/factions-antigonid) | 3,300 | 10 |
| [Ergavica](/Tarnholm/ris-wiki/wiki/settlements-Ergavica) | [Free Peoples](/Tarnholm/ris-wiki/wiki/factions-non-playable) | 3,700 | 7 |
| [Erythrai](/Tarnholm/ris-wiki/wiki/settlements-Erythrai) | [Ptolemaic Empire](/Tarnholm/ris-wiki/wiki/factions-ptolemaic) | 2,800 | 11 |
| [Eryx](/Tarnholm/ris-wiki/wiki/settlements-Eryx) | [Carthage](/Tarnholm/ris-wiki/wiki/factions-carthage) | 3,500 | 12 |
| [Europos-Rhagai](/Tarnholm/ris-wiki/wiki/settlements-Europos-Rhagai) | [Seleucid Empire](/Tarnholm/ris-wiki/wiki/factions-seleucid) | 3,200 | 13 |
| [Fabiranum](/Tarnholm/ris-wiki/wiki/settlements-Fabiranum) ★ | [Chauci](/Tarnholm/ris-wiki/wiki/factions-chauci) | 2,900 | 10 |
| [Falerii](/Tarnholm/ris-wiki/wiki/settlements-Falerii) | [Rome](/Tarnholm/ris-wiki/wiki/factions-romans_julii) | 2,800 | 11 |
| [Frisium](/Tarnholm/ris-wiki/wiki/settlements-Frisium) ★ | [Frisii](/Tarnholm/ris-wiki/wiki/factions-frisii) | 2,400 | 10 |
| [Furgisatis](/Tarnholm/ris-wiki/wiki/settlements-Furgisatis) | [Boii](/Tarnholm/ris-wiki/wiki/factions-boii) | 2,700 | 11 |
| [Gadara](/Tarnholm/ris-wiki/wiki/settlements-Gadara) | [Ptolemaic Empire](/Tarnholm/ris-wiki/wiki/factions-ptolemaic) | 3,400 | 11 |
| [Galaegia](/Tarnholm/ris-wiki/wiki/settlements-Galaegia) ★ | [Marcomanni](/Tarnholm/ris-wiki/wiki/factions-marcomanni) | 2,400 | 11 |
| [Gangra](/Tarnholm/ris-wiki/wiki/settlements-Gangra) ★ | [Paphlagonia](/Tarnholm/ris-wiki/wiki/factions-paphlagonia) | 3,200 | 9 |
| [Garama](/Tarnholm/ris-wiki/wiki/settlements-Garama) ★ | [Garamantes](/Tarnholm/ris-wiki/wiki/factions-garamantes) | 3,300 | 9 |
| [Gazaka](/Tarnholm/ris-wiki/wiki/settlements-Gazaka) ★ | [Atropatene](/Tarnholm/ris-wiki/wiki/factions-atropatene) | 4,000 | 12 |
| [Geidumnium](/Tarnholm/ris-wiki/wiki/settlements-Geidumnium) | [Free Peoples](/Tarnholm/ris-wiki/wiki/factions-non-playable) | 2,700 | 7 |
| [Gerasa](/Tarnholm/ris-wiki/wiki/settlements-Gerasa) | [Ptolemaic Empire](/Tarnholm/ris-wiki/wiki/factions-ptolemaic) | 3,500 | 10 |
| [Gerrha](/Tarnholm/ris-wiki/wiki/settlements-Gerrha) ★ | [Gerrha](/Tarnholm/ris-wiki/wiki/factions-gerrha) | 2,500 | 12 |
| [Glanum](/Tarnholm/ris-wiki/wiki/settlements-Glanum) ★ | [Salluvii](/Tarnholm/ris-wiki/wiki/factions-salluvii) | 4,000 | 12 |
| [Glausaiopolis](/Tarnholm/ris-wiki/wiki/settlements-Glausaiopolis) | [Indians](/Tarnholm/ris-wiki/wiki/factions-indians) | 1,900 | 12 |
| [Gordion](/Tarnholm/ris-wiki/wiki/settlements-Gordion) | [Seleucid Empire](/Tarnholm/ris-wiki/wiki/factions-seleucid) | 2,600 | 10 |
| [Gorgippia](/Tarnholm/ris-wiki/wiki/settlements-Gorgippia) | [Bosporans](/Tarnholm/ris-wiki/wiki/factions-bosporan) | 3,000 | 13 |
| [Gortyna](/Tarnholm/ris-wiki/wiki/settlements-Gortyna) ★ | [Gortyn](/Tarnholm/ris-wiki/wiki/factions-gortyn) | 5,000 | 12 |
| [Grumentum](/Tarnholm/ris-wiki/wiki/settlements-Grumentum) ★ | [Lucanians](/Tarnholm/ris-wiki/wiki/factions-lucanians) | 2,500 | 10 |
| [Gutum](/Tarnholm/ris-wiki/wiki/settlements-Gutum) ★ | [Gauts](/Tarnholm/ris-wiki/wiki/factions-gauts) | 1,900 | 10 |
| [Gymnias](/Tarnholm/ris-wiki/wiki/settlements-Gymnias) | [Free Peoples](/Tarnholm/ris-wiki/wiki/factions-non-playable) | 2,600 | 7 |
| [Harmozike-Seusamora](/Tarnholm/ris-wiki/wiki/settlements-Harmozike-Seusamora) ★ | [Iberians](/Tarnholm/ris-wiki/wiki/factions-iberians) | 2,600 | 10 |
| [Hekatompylos-Numidia](/Tarnholm/ris-wiki/wiki/settlements-Hekatompylos-Numidia) | [Free Peoples](/Tarnholm/ris-wiki/wiki/factions-non-playable) | 2,600 | 7 |
| [Helis](/Tarnholm/ris-wiki/wiki/settlements-Helis) | [Getae](/Tarnholm/ris-wiki/wiki/factions-getae) | 3,400 | 11 |
| [Helvetium](/Tarnholm/ris-wiki/wiki/settlements-Helvetium) ★ | [Helvetii](/Tarnholm/ris-wiki/wiki/factions-helvetii) | 2,300 | 11 |
| [Heniochon Kome](/Tarnholm/ris-wiki/wiki/settlements-Heniochon_Kome) ★ | [Heniochi](/Tarnholm/ris-wiki/wiki/factions-heniochi) | 2,500 | 10 |
| [Herakleia Lynkestis](/Tarnholm/ris-wiki/wiki/settlements-Herakleia_Lynkestis) | [Antigonid Kingdom](/Tarnholm/ris-wiki/wiki/factions-antigonid) | 2,800 | 12 |
| [Herakleia-Sintike](/Tarnholm/ris-wiki/wiki/settlements-Herakleia-Sintike) | [Antigonid Kingdom](/Tarnholm/ris-wiki/wiki/factions-antigonid) | 2,600 | 11 |
| [Hermandica](/Tarnholm/ris-wiki/wiki/settlements-Hermandica) | [Free Peoples](/Tarnholm/ris-wiki/wiki/factions-non-playable) | 2,800 | 8 |
| [Heroon Polis](/Tarnholm/ris-wiki/wiki/settlements-Heroon_Polis) | [Ptolemaic Empire](/Tarnholm/ris-wiki/wiki/factions-ptolemaic) | 2,200 | 10 |
| [Hexapolis](/Tarnholm/ris-wiki/wiki/settlements-Hexapolis) ★ | [Aorsi](/Tarnholm/ris-wiki/wiki/factions-aorsi) | 3,800 | 10 |
| [Hibera](/Tarnholm/ris-wiki/wiki/settlements-Hibera) | [Free Peoples](/Tarnholm/ris-wiki/wiki/factions-non-playable) | 5,100 | 10 |
| [Hibis](/Tarnholm/ris-wiki/wiki/settlements-Hibis) | [Ptolemaic Empire](/Tarnholm/ris-wiki/wiki/factions-ptolemaic) | 1,500 | 10 |
| [Hierapytna](/Tarnholm/ris-wiki/wiki/settlements-Hierapytna) | [Free Peoples](/Tarnholm/ris-wiki/wiki/factions-non-playable) | 2,700 | 7 |
| [Hippo](/Tarnholm/ris-wiki/wiki/settlements-Hippo) | [Carthage](/Tarnholm/ris-wiki/wiki/factions-carthage) | 4,000 | 12 |
| [Hippo Diarrhytus](/Tarnholm/ris-wiki/wiki/settlements-Hippo_Diarrhytus) | [Carthage](/Tarnholm/ris-wiki/wiki/factions-carthage) | 2,200 | 11 |
| [Hygreis](/Tarnholm/ris-wiki/wiki/settlements-Hygreis) ★ | [Rhoxolani](/Tarnholm/ris-wiki/wiki/factions-rhoxolani) | 2,900 | 12 |
| [Iamphorynna](/Tarnholm/ris-wiki/wiki/settlements-Iamphorynna) ★ | [Maedi](/Tarnholm/ris-wiki/wiki/factions-maedi) | 2,700 | 11 |
| [Idassa](/Tarnholm/ris-wiki/wiki/settlements-Idassa) ★ | [Liburni](/Tarnholm/ris-wiki/wiki/factions-liburni) | 2,800 | 11 |
| [Iesso](/Tarnholm/ris-wiki/wiki/settlements-Iesso) ★ | [Lacetani](/Tarnholm/ris-wiki/wiki/factions-lacetani) | 2,400 | 11 |
| [Iguvium](/Tarnholm/ris-wiki/wiki/settlements-Iguvium) | [Rome](/Tarnholm/ris-wiki/wiki/factions-romans_julii) | 2,300 | 9 |
| [Ikaros](/Tarnholm/ris-wiki/wiki/settlements-Ikaros) | [Characene](/Tarnholm/ris-wiki/wiki/factions-characene) | 1,900 | 10 |
| [Ikonion](/Tarnholm/ris-wiki/wiki/settlements-Ikonion) | [Seleucid Empire](/Tarnholm/ris-wiki/wiki/factions-seleucid) | 2,800 | 12 |
| [Iliberri](/Tarnholm/ris-wiki/wiki/settlements-Iliberri) | [Free Peoples](/Tarnholm/ris-wiki/wiki/factions-non-playable) | 1,800 | 9 |
| [Ilici](/Tarnholm/ris-wiki/wiki/settlements-Ilici) ★ | [Ilici](/Tarnholm/ris-wiki/wiki/factions-ilici) | 3,000 | 12 |
| [Ilipa](/Tarnholm/ris-wiki/wiki/settlements-Ilipa) | [Free Peoples](/Tarnholm/ris-wiki/wiki/factions-non-playable) | 5,100 | 10 |
| [Iliturgi](/Tarnholm/ris-wiki/wiki/settlements-Iliturgi) | [Free Peoples](/Tarnholm/ris-wiki/wiki/factions-non-playable) | 2,400 | 8 |
| [Ingaunum](/Tarnholm/ris-wiki/wiki/settlements-Ingaunum) ★ | [Ingauni](/Tarnholm/ris-wiki/wiki/factions-ingauni) | 2,600 | 12 |
| [Intercatia](/Tarnholm/ris-wiki/wiki/settlements-Intercatia) | [Vaccaei](/Tarnholm/ris-wiki/wiki/factions-vaccaei) | 1,800 | 11 |
| [Iol](/Tarnholm/ris-wiki/wiki/settlements-Iol) | [Carthage](/Tarnholm/ris-wiki/wiki/factions-carthage) | 3,000 | 12 |
| [Ioppe](/Tarnholm/ris-wiki/wiki/settlements-Ioppe) | [Ptolemaic Empire](/Tarnholm/ris-wiki/wiki/factions-ptolemaic) | 3,200 | 12 |
| [Isarcium-Brixenetium](/Tarnholm/ris-wiki/wiki/settlements-Isarcium-Brixenetium) | [Free Peoples](/Tarnholm/ris-wiki/wiki/factions-non-playable) | 2,500 | 5 |
| [Issa](/Tarnholm/ris-wiki/wiki/settlements-Issa) ★ | [Issa](/Tarnholm/ris-wiki/wiki/factions-issa) | 3,100 | 11 |
| [Issedonon Taphai](/Tarnholm/ris-wiki/wiki/settlements-Issedonon_Taphai) | [Free Peoples](/Tarnholm/ris-wiki/wiki/factions-non-playable) | 3,000 | 8 |
| [Issos](/Tarnholm/ris-wiki/wiki/settlements-Issos) | [Seleucid Empire](/Tarnholm/ris-wiki/wiki/factions-seleucid) | 2,100 | 11 |
| [Istrie](/Tarnholm/ris-wiki/wiki/settlements-Istrie) ★ | [Histria](/Tarnholm/ris-wiki/wiki/factions-histria) | 3,900 | 11 |
| [Itanos](/Tarnholm/ris-wiki/wiki/settlements-Itanos) | [Ptolemaic Empire](/Tarnholm/ris-wiki/wiki/factions-ptolemaic) | 3,200 | 10 |
| [Ivernis](/Tarnholm/ris-wiki/wiki/settlements-Ivernis) ★ | [Iverni](/Tarnholm/ris-wiki/wiki/factions-iverni) | 1,900 | 9 |
| [Kabyle](/Tarnholm/ris-wiki/wiki/settlements-Kabyle) ★ | [Cabyle](/Tarnholm/ris-wiki/wiki/factions-cabyle) | 3,300 | 10 |
| [Kamakh](/Tarnholm/ris-wiki/wiki/settlements-Kamakh) ★ | [Armenia Minor](/Tarnholm/ris-wiki/wiki/factions-armenia_minor) | 2,600 | 9 |
| [Kamarina](/Tarnholm/ris-wiki/wiki/settlements-Kamarina) | [Syracuse](/Tarnholm/ris-wiki/wiki/factions-syracuse) | 3,600 | 14 |
| [Kanatha](/Tarnholm/ris-wiki/wiki/settlements-Kanatha) | [Free Peoples](/Tarnholm/ris-wiki/wiki/factions-non-playable) | 2,600 | 7 |
| [Kandragori](/Tarnholm/ris-wiki/wiki/settlements-Kandragori) | [Kush](/Tarnholm/ris-wiki/wiki/factions-kush) | 2,800 | 12 |
| [Kapidaua](/Tarnholm/ris-wiki/wiki/settlements-Kapidaua) ★ | [Crobyzi](/Tarnholm/ris-wiki/wiki/factions-crobyzi) | 2,700 | 10 |
| [Karkathiokerta](/Tarnholm/ris-wiki/wiki/settlements-Karkathiokerta) ★ | [Sophene](/Tarnholm/ris-wiki/wiki/factions-sophene) | 3,000 | 12 |
| [Karna](/Tarnholm/ris-wiki/wiki/settlements-Karna) ★ | [Minaeans](/Tarnholm/ris-wiki/wiki/factions-minaeans) | 3,000 | 10 |
| [Karrhai](/Tarnholm/ris-wiki/wiki/settlements-Karrhai) | [Seleucid Empire](/Tarnholm/ris-wiki/wiki/factions-seleucid) | 1,500 | 11 |
| [Karystos](/Tarnholm/ris-wiki/wiki/settlements-Karystos) | [Antigonid Kingdom](/Tarnholm/ris-wiki/wiki/factions-antigonid) | 1,800 | 10 |
| [Katane](/Tarnholm/ris-wiki/wiki/settlements-Katane) | [Syracuse](/Tarnholm/ris-wiki/wiki/factions-syracuse) | 2,800 | 12 |
| [Keirpara](/Tarnholm/ris-wiki/wiki/settlements-Keirpara) ★ | [Bessi](/Tarnholm/ris-wiki/wiki/factions-bessi) | 3,400 | 10 |
| [Kelin](/Tarnholm/ris-wiki/wiki/settlements-Kelin) | [Free Peoples](/Tarnholm/ris-wiki/wiki/factions-non-playable) | 2,000 | 7 |
| [Kibyra](/Tarnholm/ris-wiki/wiki/settlements-Kibyra) | [Free Peoples](/Tarnholm/ris-wiki/wiki/factions-non-playable) | 2,800 | 8 |
| [Kios](/Tarnholm/ris-wiki/wiki/settlements-Kios) ★ | [Cius](/Tarnholm/ris-wiki/wiki/factions-cius) | 3,600 | 11 |
| [Kition](/Tarnholm/ris-wiki/wiki/settlements-Kition) | [Ptolemaic Empire](/Tarnholm/ris-wiki/wiki/factions-ptolemaic) | 2,500 | 12 |
| [Klazomenai](/Tarnholm/ris-wiki/wiki/settlements-Klazomenai) | [Seleucid Empire](/Tarnholm/ris-wiki/wiki/factions-seleucid) | 3,500 | 10 |
| [Knidos](/Tarnholm/ris-wiki/wiki/settlements-Knidos) | [Ptolemaic Empire](/Tarnholm/ris-wiki/wiki/factions-ptolemaic) | 2,500 | 13 |
| [Knosos](/Tarnholm/ris-wiki/wiki/settlements-Knosos) ★ | [Knossos](/Tarnholm/ris-wiki/wiki/factions-knossos) | 4,700 | 12 |
| [Komana-Kappadokia](/Tarnholm/ris-wiki/wiki/settlements-Komana-Kappadokia) | [Seleucid Empire](/Tarnholm/ris-wiki/wiki/factions-seleucid) | 2,800 | 9 |
| [Komana-Pontos](/Tarnholm/ris-wiki/wiki/settlements-Komana-Pontos) | [Pontus](/Tarnholm/ris-wiki/wiki/factions-pontus) | 2,800 | 11 |
| [Korkyra](/Tarnholm/ris-wiki/wiki/settlements-Korkyra) | [Epirus](/Tarnholm/ris-wiki/wiki/factions-epirus) | 3,500 | 12 |
| [Kos](/Tarnholm/ris-wiki/wiki/settlements-Kos) | [Ptolemaic Empire](/Tarnholm/ris-wiki/wiki/factions-ptolemaic) | 2,500 | 13 |
| [Koutatision](/Tarnholm/ris-wiki/wiki/settlements-Koutatision) ★ | [Colchians](/Tarnholm/ris-wiki/wiki/factions-colchians) | 2,400 | 12 |
| [Kremnoi](/Tarnholm/ris-wiki/wiki/settlements-Kremnoi) ★ | [Iazyges](/Tarnholm/ris-wiki/wiki/factions-iazyges) | 2,900 | 9 |
| [Kushi](/Tarnholm/ris-wiki/wiki/settlements-Kushi) ★ | [Kucha](/Tarnholm/ris-wiki/wiki/factions-kucha) | 3,800 | 11 |
| [Kydonia](/Tarnholm/ris-wiki/wiki/settlements-Kydonia) ★ | [Kydonia](/Tarnholm/ris-wiki/wiki/factions-kydonia) | 3,900 | 11 |
| [Kyme](/Tarnholm/ris-wiki/wiki/settlements-Kyme) | [Pergamon](/Tarnholm/ris-wiki/wiki/factions-pergamon) | 2,700 | 11 |
| [Kypsela](/Tarnholm/ris-wiki/wiki/settlements-Kypsela) ★ | [Seleucid Dynasts](/Tarnholm/ris-wiki/wiki/factions-non-playable) | 2,200 | 11 |
| [Kyropolis](/Tarnholm/ris-wiki/wiki/settlements-Kyropolis) | [Bactria](/Tarnholm/ris-wiki/wiki/factions-bactria) | 2,000 | 8 |
| [Kyrrhos](/Tarnholm/ris-wiki/wiki/settlements-Kyrrhos) | [Seleucid Empire](/Tarnholm/ris-wiki/wiki/factions-seleucid) | 3,400 | 12 |
| [Lamia](/Tarnholm/ris-wiki/wiki/settlements-Lamia) | [Free Peoples](/Tarnholm/ris-wiki/wiki/factions-non-playable) | 3,100 | 8 |
| [Lancia](/Tarnholm/ris-wiki/wiki/settlements-Lancia) ★ | [Astures](/Tarnholm/ris-wiki/wiki/factions-astures) | 2,300 | 11 |
| [Leinon](/Tarnholm/ris-wiki/wiki/settlements-Leinon) | [Free Peoples](/Tarnholm/ris-wiki/wiki/factions-non-playable) | 2,400 | 8 |
| [Lentia](/Tarnholm/ris-wiki/wiki/settlements-Lentia) | [Norici](/Tarnholm/ris-wiki/wiki/factions-norici) | 2,800 | 9 |
| [Leontinoi](/Tarnholm/ris-wiki/wiki/settlements-Leontinoi) | [Syracuse](/Tarnholm/ris-wiki/wiki/factions-syracuse) | 3,200 | 15 |
| [Leptis](/Tarnholm/ris-wiki/wiki/settlements-Leptis) | [Carthage](/Tarnholm/ris-wiki/wiki/factions-carthage) | 4,800 | 14 |
| [Leucaristus](/Tarnholm/ris-wiki/wiki/settlements-Leucaristus) ★ | [Lugii](/Tarnholm/ris-wiki/wiki/factions-lugii) | 2,800 | 10 |
| [Leukas](/Tarnholm/ris-wiki/wiki/settlements-Leukas) | [Acarnanian League](/Tarnholm/ris-wiki/wiki/factions-acarnania) | 2,500 | 13 |
| [Lexovium](/Tarnholm/ris-wiki/wiki/settlements-Lexovium) | [Free Peoples](/Tarnholm/ris-wiki/wiki/factions-non-playable) | 2,500 | 9 |
| [Libisosa](/Tarnholm/ris-wiki/wiki/settlements-Libisosa) | [Free Peoples](/Tarnholm/ris-wiki/wiki/factions-non-playable) | 1,900 | 8 |
| [Limyra](/Tarnholm/ris-wiki/wiki/settlements-Limyra) | [Ptolemaic Empire](/Tarnholm/ris-wiki/wiki/factions-ptolemaic) | 2,500 | 13 |
| [Lissos](/Tarnholm/ris-wiki/wiki/settlements-Lissos) ★ | [Illyrian Kingdom](/Tarnholm/ris-wiki/wiki/factions-illyrian_kingdom) | 4,700 | 13 |
| [Lixus](/Tarnholm/ris-wiki/wiki/settlements-Lixus) | [Free Peoples](/Tarnholm/ris-wiki/wiki/factions-non-playable) | 2,700 | 9 |
| [Lugdunum-Menapia](/Tarnholm/ris-wiki/wiki/settlements-Lugdunum-Menapia) | [Free Peoples](/Tarnholm/ris-wiki/wiki/factions-non-playable) | 2,500 | 7 |
| [Lutetia](/Tarnholm/ris-wiki/wiki/settlements-Lutetia) | [Free Peoples](/Tarnholm/ris-wiki/wiki/factions-non-playable) | 2,800 | 9 |
| [Lychnidos](/Tarnholm/ris-wiki/wiki/settlements-Lychnidos) | [Antigonid Kingdom](/Tarnholm/ris-wiki/wiki/factions-antigonid) | 2,700 | 8 |
| [Lykon Polis](/Tarnholm/ris-wiki/wiki/settlements-Lykon_Polis) | [Ptolemaic Empire](/Tarnholm/ris-wiki/wiki/factions-ptolemaic) | 2,700 | 9 |
| [Lyktos](/Tarnholm/ris-wiki/wiki/settlements-Lyktos) ★ | [Lyttos](/Tarnholm/ris-wiki/wiki/factions-lyttos) | 3,600 | 11 |
| [Magnesia-Maiandros](/Tarnholm/ris-wiki/wiki/settlements-Magnesia-Maiandros) | [Seleucid Empire](/Tarnholm/ris-wiki/wiki/factions-seleucid) | 2,600 | 12 |
| [Magnesia-Sipylos](/Tarnholm/ris-wiki/wiki/settlements-Magnesia-Sipylos) | [Seleucid Empire](/Tarnholm/ris-wiki/wiki/factions-seleucid) | 1,700 | 11 |
| [Makoua](/Tarnholm/ris-wiki/wiki/settlements-Makoua) | [Kush](/Tarnholm/ris-wiki/wiki/factions-kush) | 2,000 | 9 |
| [Malaca](/Tarnholm/ris-wiki/wiki/settlements-Malaca) | [Carthage](/Tarnholm/ris-wiki/wiki/factions-carthage) | 4,700 | 12 |
| [Maleventum](/Tarnholm/ris-wiki/wiki/settlements-Maleventum) | [Rome](/Tarnholm/ris-wiki/wiki/factions-romans_julii) | 2,600 | 12 |
| [Mallos](/Tarnholm/ris-wiki/wiki/settlements-Mallos) | [Seleucid Empire](/Tarnholm/ris-wiki/wiki/factions-seleucid) | 3,300 | 11 |
| [Mantineia](/Tarnholm/ris-wiki/wiki/settlements-Mantineia) | [Free Peoples](/Tarnholm/ris-wiki/wiki/factions-non-playable) | 3,200 | 6 |
| [Marionis](/Tarnholm/ris-wiki/wiki/settlements-Marionis) ★ | [Langobardi](/Tarnholm/ris-wiki/wiki/factions-langobardi) | 2,300 | 11 |
| [Maroneia](/Tarnholm/ris-wiki/wiki/settlements-Maroneia) | [Seleucid Dynasts](/Tarnholm/ris-wiki/wiki/factions-non-playable) | 3,000 | 12 |
| [Marouka](/Tarnholm/ris-wiki/wiki/settlements-Marouka) | [Bactria](/Tarnholm/ris-wiki/wiki/factions-bactria) | 2,100 | 8 |
| [Massageton Taphai](/Tarnholm/ris-wiki/wiki/settlements-Massageton_Taphai) | [Free Peoples](/Tarnholm/ris-wiki/wiki/factions-non-playable) | 4,200 | 7 |
| [Mazaka](/Tarnholm/ris-wiki/wiki/settlements-Mazaka) ★ | [Cappadocia](/Tarnholm/ris-wiki/wiki/factions-cappadocia) | 4,200 | 12 |
| [Megara](/Tarnholm/ris-wiki/wiki/settlements-Megara) | [Antigonid Kingdom](/Tarnholm/ris-wiki/wiki/factions-antigonid) | 2,500 | 11 |
| [Melocabus](/Tarnholm/ris-wiki/wiki/settlements-Melocabus) ★ | [Usipetes](/Tarnholm/ris-wiki/wiki/factions-usipetes) | 3,000 | 11 |
| [Meninx](/Tarnholm/ris-wiki/wiki/settlements-Meninx) | [Carthage](/Tarnholm/ris-wiki/wiki/factions-carthage) | 1,900 | 10 |
| [Menosgada](/Tarnholm/ris-wiki/wiki/settlements-Menosgada) ★ | [Volcae](/Tarnholm/ris-wiki/wiki/factions-volcae) | 4,800 | 10 |
| [Meroe](/Tarnholm/ris-wiki/wiki/settlements-Meroe) ★ | [Kush](/Tarnholm/ris-wiki/wiki/factions-kush) | 6,000 | 13 |
| [Mersovium](/Tarnholm/ris-wiki/wiki/settlements-Mersovium) ★ | [Hermunduri](/Tarnholm/ris-wiki/wiki/factions-hermunduri) | 2,400 | 8 |
| [Mesembria](/Tarnholm/ris-wiki/wiki/settlements-Mesembria) | [Pontic Pentapolis](/Tarnholm/ris-wiki/wiki/factions-pentapolis) | 3,000 | 14 |
| [Messana](/Tarnholm/ris-wiki/wiki/settlements-Messana) ★ | [Mamertines](/Tarnholm/ris-wiki/wiki/factions-mamertines) | 3,100 | 11 |
| [Messene](/Tarnholm/ris-wiki/wiki/settlements-Messene) ★ | [Messene](/Tarnholm/ris-wiki/wiki/factions-messene) | 3,800 | 13 |
| [Metapontum](/Tarnholm/ris-wiki/wiki/settlements-Metapontum) | [Rome](/Tarnholm/ris-wiki/wiki/factions-romans_julii) | 2,700 | 13 |
| [Methymna](/Tarnholm/ris-wiki/wiki/settlements-Methymna) | [Ptolemaic Empire](/Tarnholm/ris-wiki/wiki/factions-ptolemaic) | 2,300 | 10 |
| [Metulum](/Tarnholm/ris-wiki/wiki/settlements-Metulum) ★ | [Iapodes](/Tarnholm/ris-wiki/wiki/factions-iapodes) | 3,300 | 9 |
| [Mikra Primis](/Tarnholm/ris-wiki/wiki/settlements-Mikra_Primis) | [Kush](/Tarnholm/ris-wiki/wiki/factions-kush) | 2,100 | 9 |
| [Miletos](/Tarnholm/ris-wiki/wiki/settlements-Miletos) | [Ptolemaic Empire](/Tarnholm/ris-wiki/wiki/factions-ptolemaic) | 8,500 | 15 |
| [Mossynoikon Metropolis](/Tarnholm/ris-wiki/wiki/settlements-Mossynoikon_Metropolis) ★ | [Mossynoeci](/Tarnholm/ris-wiki/wiki/factions-mossynoeci) | 2,400 | 9 |
| [Mutina](/Tarnholm/ris-wiki/wiki/settlements-Mutina) | [Cisalpine Boii](/Tarnholm/ris-wiki/wiki/factions-cisalpine_boii) | 5,000 | 12 |
| [Mylasa](/Tarnholm/ris-wiki/wiki/settlements-Mylasa) | [Ptolemaic Empire](/Tarnholm/ris-wiki/wiki/factions-ptolemaic) | 2,100 | 12 |
| [Myra](/Tarnholm/ris-wiki/wiki/settlements-Myra) | [Ptolemaic Empire](/Tarnholm/ris-wiki/wiki/factions-ptolemaic) | 3,000 | 10 |
| [Myrina](/Tarnholm/ris-wiki/wiki/settlements-Myrina) | [Athens](/Tarnholm/ris-wiki/wiki/factions-athens) | 2,300 | 12 |
| [Nagidos](/Tarnholm/ris-wiki/wiki/settlements-Nagidos) | [Ptolemaic Empire](/Tarnholm/ris-wiki/wiki/factions-ptolemaic) | 2,400 | 10 |
| [Napoca](/Tarnholm/ris-wiki/wiki/settlements-Napoca) | [Free Peoples](/Tarnholm/ris-wiki/wiki/factions-non-playable) | 3,000 | 7 |
| [Naskos](/Tarnholm/ris-wiki/wiki/settlements-Naskos) | [Minaeans](/Tarnholm/ris-wiki/wiki/factions-minaeans) | 2,300 | 9 |
| [Naukratis](/Tarnholm/ris-wiki/wiki/settlements-Naukratis) | [Ptolemaic Empire](/Tarnholm/ris-wiki/wiki/factions-ptolemaic) | 3,800 | 15 |
| [Naupaktos](/Tarnholm/ris-wiki/wiki/settlements-Naupaktos) | [Aetolian League](/Tarnholm/ris-wiki/wiki/factions-aetolia) | 3,700 | 11 |
| [Nautaka](/Tarnholm/ris-wiki/wiki/settlements-Nautaka) | [Bactria](/Tarnholm/ris-wiki/wiki/factions-bactria) | 1,600 | 9 |
| [Naxos](/Tarnholm/ris-wiki/wiki/settlements-Naxos) | [Ptolemaic Empire](/Tarnholm/ris-wiki/wiki/factions-ptolemaic) | 2,500 | 12 |
| [Neapolis](/Tarnholm/ris-wiki/wiki/settlements-Neapolis) | [Rome](/Tarnholm/ris-wiki/wiki/factions-romans_julii) | 4,000 | 13 |
| [Nervium](/Tarnholm/ris-wiki/wiki/settlements-Nervium) ★ | [Nervii](/Tarnholm/ris-wiki/wiki/factions-nervii) | 3,500 | 10 |
| [Nesactium](/Tarnholm/ris-wiki/wiki/settlements-Nesactium) ★ | [Histri](/Tarnholm/ris-wiki/wiki/factions-histri) | 2,600 | 11 |
| [Nigira Metropolis](/Tarnholm/ris-wiki/wiki/settlements-Nigira_Metropolis) ★ | [Timbuktu](/Tarnholm/ris-wiki/wiki/factions-timbuktu) | 4,300 | 9 |
| [Nikaia](/Tarnholm/ris-wiki/wiki/settlements-Nikaia) ★ | [Bithynia](/Tarnholm/ris-wiki/wiki/factions-bithynia) | 4,000 | 11 |
| [Ninos](/Tarnholm/ris-wiki/wiki/settlements-Ninos) | [Seleucid Empire](/Tarnholm/ris-wiki/wiki/factions-seleucid) | 1,600 | 11 |
| [Nippur](/Tarnholm/ris-wiki/wiki/settlements-Nippur) | [Seleucid Empire](/Tarnholm/ris-wiki/wiki/factions-seleucid) | 3,000 | 13 |
| [Noreia](/Tarnholm/ris-wiki/wiki/settlements-Noreia) ★ | [Norici](/Tarnholm/ris-wiki/wiki/factions-norici) | 3,400 | 12 |
| [Numantia](/Tarnholm/ris-wiki/wiki/settlements-Numantia) ★ | [Arevaci](/Tarnholm/ris-wiki/wiki/factions-arevaci) | 4,900 | 12 |
| [Odessos](/Tarnholm/ris-wiki/wiki/settlements-Odessos) | [Pontic Pentapolis](/Tarnholm/ris-wiki/wiki/factions-pentapolis) | 4,100 | 10 |
| [Oiniadai](/Tarnholm/ris-wiki/wiki/settlements-Oiniadai) | [Acarnanian League](/Tarnholm/ris-wiki/wiki/factions-acarnania) | 2,600 | 12 |
| [Oiskos](/Tarnholm/ris-wiki/wiki/settlements-Oiskos) ★ | [Triballi](/Tarnholm/ris-wiki/wiki/factions-triballi) | 3,000 | 11 |
| [Olbe](/Tarnholm/ris-wiki/wiki/settlements-Olbe) | [Free Peoples](/Tarnholm/ris-wiki/wiki/factions-non-playable) | 3,100 | 6 |
| [Olbia](/Tarnholm/ris-wiki/wiki/settlements-Olbia) ★ | [Olbia](/Tarnholm/ris-wiki/wiki/factions-olbia) | 4,400 | 13 |
| [Olisipo](/Tarnholm/ris-wiki/wiki/settlements-Olisipo) | [Free Peoples](/Tarnholm/ris-wiki/wiki/factions-non-playable) | 4,500 | 10 |
| [Olkinion](/Tarnholm/ris-wiki/wiki/settlements-Olkinion) | [Free Peoples](/Tarnholm/ris-wiki/wiki/factions-non-playable) | 1,900 | 7 |
| [Omana](/Tarnholm/ris-wiki/wiki/settlements-Omana) | [Free Peoples](/Tarnholm/ris-wiki/wiki/factions-non-playable) | 3,100 | 6 |
| [Onoba](/Tarnholm/ris-wiki/wiki/settlements-Onoba) | [Free Peoples](/Tarnholm/ris-wiki/wiki/factions-non-playable) | 2,000 | 9 |
| [Oppidum Anartorum](/Tarnholm/ris-wiki/wiki/settlements-Oppidum_Anartorum) ★ | [Anartes](/Tarnholm/ris-wiki/wiki/factions-anartes) | 3,000 | 9 |
| [Oppidum Dumnoniorum](/Tarnholm/ris-wiki/wiki/settlements-Oppidum_Dumnoniorum) | [Dumnonii](/Tarnholm/ris-wiki/wiki/factions-dumnonii) | 2,200 | 11 |
| [Oppidum Treverorum](/Tarnholm/ris-wiki/wiki/settlements-Oppidum_Treverorum) | [Treveri](/Tarnholm/ris-wiki/wiki/factions-treveri) | 3,200 | 10 |
| [Orchomenos](/Tarnholm/ris-wiki/wiki/settlements-Orchomenos) ★ | [Boeotians](/Tarnholm/ris-wiki/wiki/factions-boeotia) | 3,800 | 13 |
| [Oscela](/Tarnholm/ris-wiki/wiki/settlements-Oscela) | [Free Peoples](/Tarnholm/ris-wiki/wiki/factions-non-playable) | 3,100 | 6 |
| [Ouskoudama](/Tarnholm/ris-wiki/wiki/settlements-Ouskoudama) | [Seleucid Dynasts](/Tarnholm/ris-wiki/wiki/factions-non-playable) | 2,400 | 12 |
| [Oxeiana](/Tarnholm/ris-wiki/wiki/settlements-Oxeiana) | [Bactria](/Tarnholm/ris-wiki/wiki/factions-bactria) | 1,600 | 11 |
| [Oxthracae](/Tarnholm/ris-wiki/wiki/settlements-Oxthracae) ★ | [Lusitanians](/Tarnholm/ris-wiki/wiki/factions-lusitani) | 5,000 | 11 |
| [Paestum](/Tarnholm/ris-wiki/wiki/settlements-Paestum) | [Rome](/Tarnholm/ris-wiki/wiki/factions-romans_julii) | 3,400 | 14 |
| [Pallantia](/Tarnholm/ris-wiki/wiki/settlements-Pallantia) ★ | [Vaccaei](/Tarnholm/ris-wiki/wiki/factions-vaccaei) | 4,300 | 11 |
| [Palmyra](/Tarnholm/ris-wiki/wiki/settlements-Palmyra) ★ | [Palmyra](/Tarnholm/ris-wiki/wiki/factions-palmyra) | 3,200 | 12 |
| [Panormos](/Tarnholm/ris-wiki/wiki/settlements-Panormos) | [Carthage](/Tarnholm/ris-wiki/wiki/factions-carthage) | 5,100 | 12 |
| [Panos Polis](/Tarnholm/ris-wiki/wiki/settlements-Panos_Polis) | [Ptolemaic Empire](/Tarnholm/ris-wiki/wiki/factions-ptolemaic) | 2,500 | 12 |
| [Parnon Taphai](/Tarnholm/ris-wiki/wiki/settlements-Parnon_Taphai) ★ | [Parni](/Tarnholm/ris-wiki/wiki/factions-parni) | 4,400 | 9 |
| [Pasargadai](/Tarnholm/ris-wiki/wiki/settlements-Pasargadai) | [Persis](/Tarnholm/ris-wiki/wiki/factions-persis) | 3,000 | 11 |
| [Passaron](/Tarnholm/ris-wiki/wiki/settlements-Passaron) | [Epirus](/Tarnholm/ris-wiki/wiki/factions-epirus) | 2,900 | 10 |
| [Patara](/Tarnholm/ris-wiki/wiki/settlements-Patara) | [Ptolemaic Empire](/Tarnholm/ris-wiki/wiki/factions-ptolemaic) | 3,700 | 12 |
| [Patavium](/Tarnholm/ris-wiki/wiki/settlements-Patavium) ★ | [Veneti](/Tarnholm/ris-wiki/wiki/factions-veneti) | 5,000 | 15 |
| [Pautalia](/Tarnholm/ris-wiki/wiki/settlements-Pautalia) ★ | [Dentheletae](/Tarnholm/ris-wiki/wiki/factions-dentheletae) | 2,600 | 11 |
| [Pelousion](/Tarnholm/ris-wiki/wiki/settlements-Pelousion) | [Ptolemaic Empire](/Tarnholm/ris-wiki/wiki/factions-ptolemaic) | 3,600 | 12 |
| [Perge](/Tarnholm/ris-wiki/wiki/settlements-Perge) | [Free Peoples](/Tarnholm/ris-wiki/wiki/factions-non-playable) | 2,000 | 9 |
| [Perinthos](/Tarnholm/ris-wiki/wiki/settlements-Perinthos) | [Byzantium](/Tarnholm/ris-wiki/wiki/factions-byzantium) | 3,800 | 12 |
| [Petelia](/Tarnholm/ris-wiki/wiki/settlements-Petelia) | [Bruttians](/Tarnholm/ris-wiki/wiki/factions-bruttians) | 2,200 | 11 |
| [Petra](/Tarnholm/ris-wiki/wiki/settlements-Petra) ★ | [Nabataea](/Tarnholm/ris-wiki/wiki/factions-nabataea) | 3,800 | 10 |
| [Peukelaotis](/Tarnholm/ris-wiki/wiki/settlements-Peukelaotis) ★ | [Indians](/Tarnholm/ris-wiki/wiki/factions-indians) | 4,000 | 13 |
| [Phanagoreia](/Tarnholm/ris-wiki/wiki/settlements-Phanagoreia) | [Bosporans](/Tarnholm/ris-wiki/wiki/factions-bosporan) | 3,700 | 11 |
| [Pharos](/Tarnholm/ris-wiki/wiki/settlements-Pharos) | [Free Peoples](/Tarnholm/ris-wiki/wiki/factions-non-playable) | 2,200 | 8 |
| [Pharsalos](/Tarnholm/ris-wiki/wiki/settlements-Pharsalos) | [Antigonid Kingdom](/Tarnholm/ris-wiki/wiki/factions-antigonid) | 3,600 | 11 |
| [Phaselis](/Tarnholm/ris-wiki/wiki/settlements-Phaselis) | [Ptolemaic Empire](/Tarnholm/ris-wiki/wiki/factions-ptolemaic) | 2,500 | 10 |
| [Phasis](/Tarnholm/ris-wiki/wiki/settlements-Phasis) | [Free Peoples](/Tarnholm/ris-wiki/wiki/factions-non-playable) | 3,100 | 9 |
| [Pherai](/Tarnholm/ris-wiki/wiki/settlements-Pherai) | [Antigonid Kingdom](/Tarnholm/ris-wiki/wiki/factions-antigonid) | 4,800 | 10 |
| [Philadelpheia](/Tarnholm/ris-wiki/wiki/settlements-Philadelpheia) | [Ptolemaic Empire](/Tarnholm/ris-wiki/wiki/factions-ptolemaic) | 2,000 | 11 |
| [Philippoi](/Tarnholm/ris-wiki/wiki/settlements-Philippoi) | [Antigonid Kingdom](/Tarnholm/ris-wiki/wiki/factions-antigonid) | 2,500 | 12 |
| [Philippopolis](/Tarnholm/ris-wiki/wiki/settlements-Philippopolis) | [Free Peoples](/Tarnholm/ris-wiki/wiki/factions-non-playable) | 2,500 | 7 |
| [Phoinike](/Tarnholm/ris-wiki/wiki/settlements-Phoinike) | [Epirus](/Tarnholm/ris-wiki/wiki/factions-epirus) | 3,600 | 11 |
| [Pinaka](/Tarnholm/ris-wiki/wiki/settlements-Pinaka) | [Seleucid Empire](/Tarnholm/ris-wiki/wiki/factions-seleucid) | 2,000 | 11 |
| [Piraeus](/Tarnholm/ris-wiki/wiki/settlements-Piraeus) | [Antigonid Kingdom](/Tarnholm/ris-wiki/wiki/factions-antigonid) | 3,400 | 10 |
| [Pityous](/Tarnholm/ris-wiki/wiki/settlements-Pityous) | [Free Peoples](/Tarnholm/ris-wiki/wiki/factions-non-playable) | 2,300 | 7 |
| [Pleumoxium](/Tarnholm/ris-wiki/wiki/settlements-Pleumoxium) | [Free Peoples](/Tarnholm/ris-wiki/wiki/factions-non-playable) | 2,900 | 6 |
| [Poetovio](/Tarnholm/ris-wiki/wiki/settlements-Poetovio) ★ | [Taurisci](/Tarnholm/ris-wiki/wiki/factions-taurisci) | 3,600 | 12 |
| [Polyrrhenia](/Tarnholm/ris-wiki/wiki/settlements-Polyrrhenia) | [Kydonia](/Tarnholm/ris-wiki/wiki/factions-kydonia) | 2,400 | 11 |
| [Pompelo](/Tarnholm/ris-wiki/wiki/settlements-Pompelo) ★ | [Vascones](/Tarnholm/ris-wiki/wiki/factions-vascones) | 1,800 | 9 |
| [Poura](/Tarnholm/ris-wiki/wiki/settlements-Poura) | [Free Peoples](/Tarnholm/ris-wiki/wiki/factions-non-playable) | 1,100 | 6 |
| [Praeneste](/Tarnholm/ris-wiki/wiki/settlements-Praeneste) | [Rome](/Tarnholm/ris-wiki/wiki/factions-romans_julii) | 2,600 | 12 |
| [Premnis](/Tarnholm/ris-wiki/wiki/settlements-Premnis) | [Ptolemaic Empire](/Tarnholm/ris-wiki/wiki/factions-ptolemaic) | 2,500 | 10 |
| [Priene](/Tarnholm/ris-wiki/wiki/settlements-Priene) ★ | [Priene](/Tarnholm/ris-wiki/wiki/factions-priene) | 6,000 | 11 |
| [Ptolemais-Phoinike](/Tarnholm/ris-wiki/wiki/settlements-Ptolemais-Phoinike) | [Ptolemaic Empire](/Tarnholm/ris-wiki/wiki/factions-ptolemaic) | 3,500 | 13 |
| [Ratostabius](/Tarnholm/ris-wiki/wiki/settlements-Ratostabius) ★ | [Silures](/Tarnholm/ris-wiki/wiki/factions-silures) | 2,000 | 13 |
| [Redintuinum](/Tarnholm/ris-wiki/wiki/settlements-Redintuinum) ★ | [Quadi](/Tarnholm/ris-wiki/wiki/factions-quadi) | 2,500 | 9 |
| [Rhegium](/Tarnholm/ris-wiki/wiki/settlements-Rhegium) | [Free Peoples](/Tarnholm/ris-wiki/wiki/factions-non-playable) | 2,900 | 6 |
| [Rhizon](/Tarnholm/ris-wiki/wiki/settlements-Rhizon) ★ | [Ardiaei](/Tarnholm/ris-wiki/wiki/factions-ardiaei) | 3,300 | 12 |
| [Rucinatium](/Tarnholm/ris-wiki/wiki/settlements-Rucinatium) ★ | [Vindelici](/Tarnholm/ris-wiki/wiki/factions-vindelici) | 4,100 | 12 |
| [Sabbatha](/Tarnholm/ris-wiki/wiki/settlements-Sabbatha) ★ | [Hadhramaut](/Tarnholm/ris-wiki/wiki/factions-hadhramaut) | 3,100 | 11 |
| [Sagalassos](/Tarnholm/ris-wiki/wiki/settlements-Sagalassos) | [Seleucid Empire](/Tarnholm/ris-wiki/wiki/factions-seleucid) | 2,200 | 9 |
| [Sais](/Tarnholm/ris-wiki/wiki/settlements-Sais) | [Ptolemaic Empire](/Tarnholm/ris-wiki/wiki/factions-ptolemaic) | 3,300 | 14 |
| [Sakon Taphai](/Tarnholm/ris-wiki/wiki/settlements-Sakon_Taphai) ★ | [Saka](/Tarnholm/ris-wiki/wiki/factions-saka) | 3,100 | 10 |
| [Salacia](/Tarnholm/ris-wiki/wiki/settlements-Salacia) | [Free Peoples](/Tarnholm/ris-wiki/wiki/factions-non-playable) | 2,600 | 8 |
| [Salassium](/Tarnholm/ris-wiki/wiki/settlements-Salassium) ★ | [Salassi](/Tarnholm/ris-wiki/wiki/factions-salassi) | 2,000 | 9 |
| [Saldensium](/Tarnholm/ris-wiki/wiki/settlements-Saldensium) | [Free Peoples](/Tarnholm/ris-wiki/wiki/factions-non-playable) | 2,600 | 8 |
| [Salduie](/Tarnholm/ris-wiki/wiki/settlements-Salduie) | [Free Peoples](/Tarnholm/ris-wiki/wiki/factions-non-playable) | 3,400 | 9 |
| [Samareia](/Tarnholm/ris-wiki/wiki/settlements-Samareia) | [Ptolemaic Empire](/Tarnholm/ris-wiki/wiki/factions-ptolemaic) | 2,900 | 13 |
| [Samos](/Tarnholm/ris-wiki/wiki/settlements-Samos) | [Ptolemaic Empire](/Tarnholm/ris-wiki/wiki/factions-ptolemaic) | 2,800 | 11 |
| [Sapphar](/Tarnholm/ris-wiki/wiki/settlements-Sapphar) ★ | [Himyar](/Tarnholm/ris-wiki/wiki/factions-himyar) | 2,000 | 9 |
| [Sareisa-Satalka](/Tarnholm/ris-wiki/wiki/settlements-Sareisa-Satalka) | [Seleucid Empire](/Tarnholm/ris-wiki/wiki/factions-seleucid) | 1,700 | 10 |
| [Sarmizegetusa](/Tarnholm/ris-wiki/wiki/settlements-Sarmizegetusa) | [Free Peoples](/Tarnholm/ris-wiki/wiki/factions-non-playable) | 5,100 | 8 |
| [Sarsina](/Tarnholm/ris-wiki/wiki/settlements-Sarsina) ★ | [Sarsinates](/Tarnholm/ris-wiki/wiki/factions-sarsinates) | 3,200 | 12 |
| [Sauromaton Taphai](/Tarnholm/ris-wiki/wiki/settlements-Sauromaton_Taphai) | [Royal Sarmatians](/Tarnholm/ris-wiki/wiki/factions-royal_sarmatians) | 3,900 | 10 |
| [Scardona](/Tarnholm/ris-wiki/wiki/settlements-Scardona) | [Liburni](/Tarnholm/ris-wiki/wiki/factions-liburni) | 2,000 | 12 |
| [Scurgum](/Tarnholm/ris-wiki/wiki/settlements-Scurgum) ★ | [Bastarnae](/Tarnholm/ris-wiki/wiki/factions-bastarnae) | 2,600 | 11 |
| [Sebennytos-Bousiris](/Tarnholm/ris-wiki/wiki/settlements-Sebennytos-Bousiris) | [Ptolemaic Empire](/Tarnholm/ris-wiki/wiki/factions-ptolemaic) | 2,600 | 11 |
| [Segeda](/Tarnholm/ris-wiki/wiki/settlements-Segeda) ★ | [Belli](/Tarnholm/ris-wiki/wiki/factions-belli) | 5,000 | 11 |
| [Segesta](/Tarnholm/ris-wiki/wiki/settlements-Segesta) | [Carthage](/Tarnholm/ris-wiki/wiki/factions-carthage) | 1,900 | 13 |
| [Segestica](/Tarnholm/ris-wiki/wiki/settlements-Segestica) | [Free Peoples](/Tarnholm/ris-wiki/wiki/factions-non-playable) | 3,100 | 7 |
| [Segisamo](/Tarnholm/ris-wiki/wiki/settlements-Segisamo) | [Free Peoples](/Tarnholm/ris-wiki/wiki/factions-non-playable) | 2,000 | 6 |
| [Seleukeia-Erythtreia](/Tarnholm/ris-wiki/wiki/settlements-Seleukeia-Erythtreia) | [Seleucid Empire](/Tarnholm/ris-wiki/wiki/factions-seleucid) | 1,900 | 13 |
| [Seleukeia-Kalykadnos](/Tarnholm/ris-wiki/wiki/settlements-Seleukeia-Kalykadnos) | [Seleucid Empire](/Tarnholm/ris-wiki/wiki/factions-seleucid) | 2,800 | 13 |
| [Seleukeia-Soloke](/Tarnholm/ris-wiki/wiki/settlements-Seleukeia-Soloke) | [Seleucid Empire](/Tarnholm/ris-wiki/wiki/factions-seleucid) | 3,300 | 12 |
| [Seleukeia-Tralleis](/Tarnholm/ris-wiki/wiki/settlements-Seleukeia-Tralleis) | [Seleucid Empire](/Tarnholm/ris-wiki/wiki/factions-seleucid) | 3,800 | 14 |
| [Selge](/Tarnholm/ris-wiki/wiki/settlements-Selge) ★ | [Selge](/Tarnholm/ris-wiki/wiki/factions-selge) | 4,000 | 12 |
| [Seraka](/Tarnholm/ris-wiki/wiki/settlements-Seraka) ★ | [Siraces](/Tarnholm/ris-wiki/wiki/factions-siraces) | 3,600 | 10 |
| [Sesamos](/Tarnholm/ris-wiki/wiki/settlements-Sesamos) | [Free Peoples](/Tarnholm/ris-wiki/wiki/factions-non-playable) | 2,800 | 8 |
| [Seuthopolis](/Tarnholm/ris-wiki/wiki/settlements-Seuthopolis) ★ | [Odrysian Kingdom](/Tarnholm/ris-wiki/wiki/factions-odrysians) | 3,200 | 9 |
| [Side](/Tarnholm/ris-wiki/wiki/settlements-Side) | [Seleucid Empire](/Tarnholm/ris-wiki/wiki/factions-seleucid) | 4,000 | 13 |
| [Siga](/Tarnholm/ris-wiki/wiki/settlements-Siga) ★ | [Masaesyli](/Tarnholm/ris-wiki/wiki/factions-masaesyli) | 2,600 | 12 |
| [Sikyon](/Tarnholm/ris-wiki/wiki/settlements-Sikyon) | [Free Peoples](/Tarnholm/ris-wiki/wiki/factions-non-playable) | 3,700 | 10 |
| [Sindomana](/Tarnholm/ris-wiki/wiki/settlements-Sindomana) | [Free Peoples](/Tarnholm/ris-wiki/wiki/factions-non-playable) | 3,200 | 7 |
| [Singidounon](/Tarnholm/ris-wiki/wiki/settlements-Singidounon) ★ | [Scordisci](/Tarnholm/ris-wiki/wiki/factions-scordisci) | 2,500 | 12 |
| [Singone](/Tarnholm/ris-wiki/wiki/settlements-Singone) | [Boii](/Tarnholm/ris-wiki/wiki/factions-boii) | 2,500 | 9 |
| [Sisapo](/Tarnholm/ris-wiki/wiki/settlements-Sisapo) | [Free Peoples](/Tarnholm/ris-wiki/wiki/factions-non-playable) | 2,600 | 8 |
| [Skepsis](/Tarnholm/ris-wiki/wiki/settlements-Skepsis) | [Seleucid Empire](/Tarnholm/ris-wiki/wiki/factions-seleucid) | 2,000 | 9 |
| [Skodra](/Tarnholm/ris-wiki/wiki/settlements-Skodra) ★ | [Labeatae](/Tarnholm/ris-wiki/wiki/factions-labeatae) | 3,800 | 11 |
| [Skythopolis](/Tarnholm/ris-wiki/wiki/settlements-Skythopolis) ★ | [Royal Scythians](/Tarnholm/ris-wiki/wiki/factions-royal_scythians) | 3,900 | 11 |
| [Soloi-Kilikia](/Tarnholm/ris-wiki/wiki/settlements-Soloi-Kilikia) | [Seleucid Empire](/Tarnholm/ris-wiki/wiki/factions-seleucid) | 2,400 | 13 |
| [Sorviodurum](/Tarnholm/ris-wiki/wiki/settlements-Sorviodurum) | [Vindelici](/Tarnholm/ris-wiki/wiki/factions-vindelici) | 3,000 | 11 |
| [Sotium](/Tarnholm/ris-wiki/wiki/settlements-Sotium) ★ | [Sotiates](/Tarnholm/ris-wiki/wiki/factions-sotiates) | 2,500 | 9 |
| [Sparta](/Tarnholm/ris-wiki/wiki/settlements-Sparta) ★ | [Sparta](/Tarnholm/ris-wiki/wiki/factions-sparta) | 4,200 | 11 |
| [Stalia](/Tarnholm/ris-wiki/wiki/settlements-Stalia) | [Free Peoples](/Tarnholm/ris-wiki/wiki/factions-non-playable) | 3,100 | 10 |
| [Stratonikeia](/Tarnholm/ris-wiki/wiki/settlements-Stratonikeia) | [Seleucid Empire](/Tarnholm/ris-wiki/wiki/factions-seleucid) | 2,300 | 11 |
| [Stratos](/Tarnholm/ris-wiki/wiki/settlements-Stratos) ★ | [Acarnanian League](/Tarnholm/ris-wiki/wiki/factions-acarnania) | 3,600 | 11 |
| [Sugambrium](/Tarnholm/ris-wiki/wiki/settlements-Sugambrium) ★ | [Sugambri](/Tarnholm/ris-wiki/wiki/factions-sugambri) | 2,600 | 10 |
| [Sulci](/Tarnholm/ris-wiki/wiki/settlements-Sulci) | [Carthage](/Tarnholm/ris-wiki/wiki/factions-carthage) | 2,500 | 13 |
| [Susudata](/Tarnholm/ris-wiki/wiki/settlements-Susudata) ★ | [Semnones](/Tarnholm/ris-wiki/wiki/factions-suebi) | 4,600 | 11 |
| [Syene-Elephantine](/Tarnholm/ris-wiki/wiki/settlements-Syene-Elephantine) | [Ptolemaic Empire](/Tarnholm/ris-wiki/wiki/factions-ptolemaic) | 3,700 | 12 |
| [Synnada](/Tarnholm/ris-wiki/wiki/settlements-Synnada) ★ | [Lysiad Kingdom](/Tarnholm/ris-wiki/wiki/factions-lysiad) | 3,600 | 11 |
| [Tagai](/Tarnholm/ris-wiki/wiki/settlements-Tagai) | [Seleucid Empire](/Tarnholm/ris-wiki/wiki/factions-seleucid) | 1,800 | 9 |
| [Tamna](/Tarnholm/ris-wiki/wiki/settlements-Tamna) ★ | [Qataban](/Tarnholm/ris-wiki/wiki/factions-qataban) | 3,300 | 11 |
| [Tanagra](/Tarnholm/ris-wiki/wiki/settlements-Tanagra) | [Boeotians](/Tarnholm/ris-wiki/wiki/factions-boeotia) | 3,300 | 12 |
| [Tanis](/Tarnholm/ris-wiki/wiki/settlements-Tanis) | [Ptolemaic Empire](/Tarnholm/ris-wiki/wiki/factions-ptolemaic) | 3,500 | 12 |
| [Tauromenion](/Tarnholm/ris-wiki/wiki/settlements-Tauromenion) | [Syracuse](/Tarnholm/ris-wiki/wiki/factions-syracuse) | 2,600 | 12 |
| [Teate](/Tarnholm/ris-wiki/wiki/settlements-Teate) | [Rome](/Tarnholm/ris-wiki/wiki/factions-romans_julii) | 1,800 | 7 |
| [Tektosagikon Phrourion](/Tarnholm/ris-wiki/wiki/settlements-Tektosagikon_Phrourion) ★ | [Galatians](/Tarnholm/ris-wiki/wiki/factions-galatians) | 2,000 | 10 |
| [Telmessos](/Tarnholm/ris-wiki/wiki/settlements-Telmessos) | [Ptolemaic Empire](/Tarnholm/ris-wiki/wiki/factions-ptolemaic) | 2,800 | 10 |
| [Tencterium](/Tarnholm/ris-wiki/wiki/settlements-Tencterium) ★ | [Tencteri](/Tarnholm/ris-wiki/wiki/factions-tencteri) | 3,300 | 11 |
| [Teredon](/Tarnholm/ris-wiki/wiki/settlements-Teredon) | [Characene](/Tarnholm/ris-wiki/wiki/factions-characene) | 2,100 | 10 |
| [Termessos](/Tarnholm/ris-wiki/wiki/settlements-Termessos) | [Ptolemaic Empire](/Tarnholm/ris-wiki/wiki/factions-ptolemaic) | 2,300 | 8 |
| [Teuriscium](/Tarnholm/ris-wiki/wiki/settlements-Teuriscium) ★ | [Teurisci](/Tarnholm/ris-wiki/wiki/factions-teurisci) | 2,100 | 11 |
| [Teurnia](/Tarnholm/ris-wiki/wiki/settlements-Teurnia) | [Free Peoples](/Tarnholm/ris-wiki/wiki/factions-non-playable) | 3,100 | 7 |
| [Thasos](/Tarnholm/ris-wiki/wiki/settlements-Thasos) | [Free Peoples](/Tarnholm/ris-wiki/wiki/factions-non-playable) | 2,500 | 8 |
| [Thelme](/Tarnholm/ris-wiki/wiki/settlements-Thelme) | [Seleucid Empire](/Tarnholm/ris-wiki/wiki/factions-seleucid) | 1,900 | 10 |
| [Theodosia](/Tarnholm/ris-wiki/wiki/settlements-Theodosia) | [Bosporans](/Tarnholm/ris-wiki/wiki/factions-bosporan) | 3,300 | 13 |
| [Thera](/Tarnholm/ris-wiki/wiki/settlements-Thera) | [Ptolemaic Empire](/Tarnholm/ris-wiki/wiki/factions-ptolemaic) | 2,200 | 11 |
| [Thermon](/Tarnholm/ris-wiki/wiki/settlements-Thermon) ★ | [Aetolian League](/Tarnholm/ris-wiki/wiki/factions-aetolia) | 2,500 | 11 |
| [Thospia](/Tarnholm/ris-wiki/wiki/settlements-Thospia) | [Armenia](/Tarnholm/ris-wiki/wiki/factions-armenia) | 2,700 | 11 |
| [Thoumata](/Tarnholm/ris-wiki/wiki/settlements-Thoumata) | [Minaeans](/Tarnholm/ris-wiki/wiki/factions-minaeans) | 2,400 | 9 |
| [Thugga](/Tarnholm/ris-wiki/wiki/settlements-Thugga) ★ | [Massylii](/Tarnholm/ris-wiki/wiki/factions-massylii) | 3,000 | 11 |
| [Thurii](/Tarnholm/ris-wiki/wiki/settlements-Thurii) | [Rome](/Tarnholm/ris-wiki/wiki/factions-romans_julii) | 2,500 | 12 |
| [Thyateira](/Tarnholm/ris-wiki/wiki/settlements-Thyateira) | [Seleucid Empire](/Tarnholm/ris-wiki/wiki/factions-seleucid) | 2,800 | 11 |
| [Thyssageton Taphai](/Tarnholm/ris-wiki/wiki/settlements-Thyssageton_Taphai) | [Free Peoples](/Tarnholm/ris-wiki/wiki/factions-non-playable) | 1,800 | 8 |
| [Tieion](/Tarnholm/ris-wiki/wiki/settlements-Tieion) | [Heraclea Pontica](/Tarnholm/ris-wiki/wiki/factions-heraclea_pontica) | 2,500 | 10 |
| [Tingi](/Tarnholm/ris-wiki/wiki/settlements-Tingi) | [Carthage](/Tarnholm/ris-wiki/wiki/factions-carthage) | 3,100 | 12 |
| [Toletum](/Tarnholm/ris-wiki/wiki/settlements-Toletum) ★ | [Carpetani](/Tarnholm/ris-wiki/wiki/factions-carpetani) | 4,000 | 12 |
| [Tolosa](/Tarnholm/ris-wiki/wiki/settlements-Tolosa) | [Volcae (Gaul)](/Tarnholm/ris-wiki/wiki/factions-volcae_gallia) | 4,200 | 12 |
| [Trapezous](/Tarnholm/ris-wiki/wiki/settlements-Trapezous) ★ | [Trapezus](/Tarnholm/ris-wiki/wiki/factions-trapezus) | 3,800 | 11 |
| [Treverium](/Tarnholm/ris-wiki/wiki/settlements-Treverium) ★ | [Treveri](/Tarnholm/ris-wiki/wiki/factions-treveri) | 2,000 | 11 |
| [Trikka](/Tarnholm/ris-wiki/wiki/settlements-Trikka) | [Antigonid Kingdom](/Tarnholm/ris-wiki/wiki/factions-antigonid) | 2,000 | 8 |
| [Trogodyton Teichos](/Tarnholm/ris-wiki/wiki/settlements-Trogodyton_Teichos) | [Free Peoples](/Tarnholm/ris-wiki/wiki/factions-non-playable) | 2,200 | 5 |
| [Trybaktra](/Tarnholm/ris-wiki/wiki/settlements-Trybaktra) | [Chorasmia](/Tarnholm/ris-wiki/wiki/factions-chorasmia) | 2,600 | 12 |
| [Tyana](/Tarnholm/ris-wiki/wiki/settlements-Tyana) | [Cappadocia](/Tarnholm/ris-wiki/wiki/factions-cappadocia) | 3,200 | 11 |
| [Tylis](/Tarnholm/ris-wiki/wiki/settlements-Tylis) ★ | [Tylis](/Tarnholm/ris-wiki/wiki/factions-tylis) | 3,500 | 9 |
| [Tylos](/Tarnholm/ris-wiki/wiki/settlements-Tylos) | [Characene](/Tarnholm/ris-wiki/wiki/factions-characene) | 2,800 | 10 |
| [Tyndaris](/Tarnholm/ris-wiki/wiki/settlements-Tyndaris) | [Syracuse](/Tarnholm/ris-wiki/wiki/factions-syracuse) | 3,100 | 10 |
| [Tyragetaike Kome](/Tarnholm/ris-wiki/wiki/settlements-Tyragetaike_Kome) ★ | [Tyragetae](/Tarnholm/ris-wiki/wiki/factions-tyragetae) | 2,300 | 11 |
| [Tyras](/Tarnholm/ris-wiki/wiki/settlements-Tyras) | [Free Peoples](/Tarnholm/ris-wiki/wiki/factions-non-playable) | 3,100 | 9 |
| [Urso](/Tarnholm/ris-wiki/wiki/settlements-Urso) | [Free Peoples](/Tarnholm/ris-wiki/wiki/factions-non-playable) | 2,200 | 9 |
| [Uxellodunum](/Tarnholm/ris-wiki/wiki/settlements-Uxellodunum) ★ | [Cadurci](/Tarnholm/ris-wiki/wiki/factions-cadurci) | 2,800 | 10 |
| [Veldidena](/Tarnholm/ris-wiki/wiki/settlements-Veldidena) ★ | [Breuni](/Tarnholm/ris-wiki/wiki/factions-breuni) | 3,500 | 9 |
| [Venedium](/Tarnholm/ris-wiki/wiki/settlements-Venedium) ★ | [Venedae](/Tarnholm/ris-wiki/wiki/factions-venedae) | 2,300 | 11 |
| [Venetium](/Tarnholm/ris-wiki/wiki/settlements-Venetium) ★ | [Veneti (Gauls)](/Tarnholm/ris-wiki/wiki/factions-veneti_gallia) | 4,200 | 13 |
| [Venicum](/Tarnholm/ris-wiki/wiki/settlements-Venicum) ★ | [Corsi](/Tarnholm/ris-wiki/wiki/factions-corsi) | 2,300 | 11 |
| [Venusia](/Tarnholm/ris-wiki/wiki/settlements-Venusia) | [Rome](/Tarnholm/ris-wiki/wiki/factions-romans_julii) | 3,300 | 12 |
| [Verona](/Tarnholm/ris-wiki/wiki/settlements-Verona) | [Cenomani](/Tarnholm/ris-wiki/wiki/factions-cenomani) | 3,800 | 12 |
| [Vesontio](/Tarnholm/ris-wiki/wiki/settlements-Vesontio) ★ | [Sequani](/Tarnholm/ris-wiki/wiki/factions-sequani) | 3,000 | 12 |
| [Vettonium](/Tarnholm/ris-wiki/wiki/settlements-Vettonium) ★ | [Vettones](/Tarnholm/ris-wiki/wiki/factions-vettones) | 1,800 | 11 |
| [Vibantarium](/Tarnholm/ris-wiki/wiki/settlements-Vibantarium) ★ | [Costoboci](/Tarnholm/ris-wiki/wiki/factions-costoboci) | 2,000 | 9 |
| [Vienna](/Tarnholm/ris-wiki/wiki/settlements-Vienna) ★ | [Allobroges](/Tarnholm/ris-wiki/wiki/factions-allobroges) | 4,800 | 12 |
| [Viromanduium](/Tarnholm/ris-wiki/wiki/settlements-Viromanduium) ★ | [Belgae](/Tarnholm/ris-wiki/wiki/factions-belgae) | 2,900 | 11 |
| [Volaterrae](/Tarnholm/ris-wiki/wiki/settlements-Volaterrae) | [Rome](/Tarnholm/ris-wiki/wiki/factions-romans_julii) | 3,500 | 12 |
| [Volsinii](/Tarnholm/ris-wiki/wiki/settlements-Volsinii) ★ | [Volsinii](/Tarnholm/ris-wiki/wiki/factions-volsinii) | 5,200 | 10 |
| [Volubilis](/Tarnholm/ris-wiki/wiki/settlements-Volubilis) ★ | [Mauri](/Tarnholm/ris-wiki/wiki/factions-mauri) | 5,800 | 12 |
| [Xanthos](/Tarnholm/ris-wiki/wiki/settlements-Xanthos) | [Ptolemaic Empire](/Tarnholm/ris-wiki/wiki/factions-ptolemaic) | 4,300 | 11 |
| [Zadrakarta](/Tarnholm/ris-wiki/wiki/settlements-Zadrakarta) | [Seleucid Empire](/Tarnholm/ris-wiki/wiki/factions-seleucid) | 3,600 | 12 |
| [Zakynthos](/Tarnholm/ris-wiki/wiki/settlements-Zakynthos) | [Aetolian League](/Tarnholm/ris-wiki/wiki/factions-aetolia) | 1,800 | 11 |
| [Zargidava](/Tarnholm/ris-wiki/wiki/settlements-Zargidava) | [Free Peoples](/Tarnholm/ris-wiki/wiki/factions-non-playable) | 2,200 | 8 |
| [Zetis](/Tarnholm/ris-wiki/wiki/settlements-Zetis) | [Seleucid Empire](/Tarnholm/ris-wiki/wiki/factions-seleucid) | 1,400 | 14 |

</details>

## The mod's picture of it

<img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/settlement-cards/barbarian_large_town.png" alt="Large town" width="78" height="62">

Declared for **barbarian, brittonic, celtiberian, dacian, germanic** in descr_cultures.txt and descr_sm_settlements.txt, as `data/ui/barbarian/cities/barbarian_large_town.tga`.

<img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/settlement-cards/nomad_large_town.png" alt="Large town" width="152" height="152">

Declared for **scythian** in descr_cultures.txt and descr_sm_settlements.txt, as `data/ui/scythian/cities/nomad_large_town.tga`.

<img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/settlement-cards/roman_large_town.png" alt="Large town" width="78" height="62">

Declared for **roman** in descr_cultures.txt, as `data/ui/roman/cities/roman_large_town.tga`.

<img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/settlement-cards/greek_large_town.png" alt="Large town" width="78" height="62">

Declared for **anatolian, e_hellenistic, greek, illyrian, thracian, w_hellenistic** in descr_cultures.txt, as `data/ui/greek/cities/greek_large_town.tga`.

<img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/settlement-cards/carthaginian_large_town.png" alt="Large town" width="78" height="62">

Declared for **carthaginian, iberian, libyan** in descr_cultures.txt, as `data/ui/carthaginian/cities/carthaginian_large_town.tga`.

<img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/settlement-cards/egyptian_large_town.png" alt="Large town" width="78" height="62">

Declared for **egyptian, ethiopian** in descr_cultures.txt, as `data/ui/egyptian/cities/egyptian_large_town.tga`.

<img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/settlement-cards/eastern_large_town.png" alt="Large town" width="78" height="62">

Declared for **arab, eastern, indian, iranian** in descr_cultures.txt, as `data/ui/eastern/cities/eastern_large_town.tga`.

The other **6** pictures declared for this size — 6 cultures — point at files the mod folder does not contain.

<!-- TEAM-NOTES -- everything below this line is kept when the wiki is re-imported -->
