# Large city

[← settlement sizes](/Tarnholm/ris-wiki/wiki/sizes) · [all settlements](/Tarnholm/ris-wiki/wiki/settlements) · [wiki index](/Tarnholm/ris-wiki/wiki/README)

[Village](/Tarnholm/ris-wiki/wiki/sizes-village) < [Town](/Tarnholm/ris-wiki/wiki/sizes-town) < [Large town](/Tarnholm/ris-wiki/wiki/sizes-large_town) < [City](/Tarnholm/ris-wiki/wiki/sizes-city) < **Large city** < [Huge city](/Tarnholm/ris-wiki/wiki/sizes-huge_city)

A settlement reaches this size at a population of **17,000**, and all 22 cultures that declare the figure declare the same one. It is rung **5** of 6, above City and below Huge city.

<details>
<summary>Where these answers come from</summary>

The **ladder** is read from descr_sm_settlements.txt and checked against descr_cultures.txt; both files declare it, per culture, and they agree. The **population figures** come from each culture's `settlement upgrade levels` block in descr_cultures.txt, which is the only place in the mod that puts a number on a settlement size — there is no `descr_settlement_mechanics.txt` in RIS. **What a size unlocks** is read off the `settlement_min` field every building level carries in export_descr_buildings.txt, and units are reached through the levels that can raise them. Where the files establish nothing, the section says so with the number of things that were examined, rather than being left silently empty.

</details>

## What it takes to reach it, and what holds it there

| | Population | What the mod file calls it |
|---|---:|---|
| Population needed to reach it | **17,000** | population needed to upgrade to this level |
| Floor | **400** | minimum population possible in this settlement |
| Overcrowding starts | **30,000** | maximum population before overcrowding |
| Squalour doubles | **28,000** | above this population, each extra pop counts double for squalour |
| Base population | **14,000** | the base population of this settlement before squalor kicks in |

Every one of the **22** cultures in descr_cultures.txt gives the same five numbers for every size, so these are the numbers for all of them.

**What makes a settlement fall out of this size is not determined.** descr_cultures.txt states
the population needed to reach a size and the floor below which a settlement's population cannot
go, and nothing in the mod files states a demotion rule. The upgrade threshold of the rung below
is the obvious candidate and it is not what the file says, so it is not published here.

## Which cultures can reach it

All **22** of the 22 cultures in descr_cultures.txt declare a `max settlement level` that reaches this size.

But descr_sm_settlements.txt, which is where a culture gets its strategy-map model and card for each size, declares no block at this size for **barbarian, scythian** — those cultures have a shorter ladder in that file. Which of the two the engine obeys is **not determined** from the mod files; both are stated here because they differ.

## What it unlocks

### Building levels first buildable here — 46

**46** levels declare `settlement_min large_city`, so they are the buildings a settlement can first put up on reaching this size. Counting everything from the bottom of the ladder up to here, **250** of the 273 building levels in the mod are available at this size.

<details>
<summary>The 46 levels</summary>

| | Level | Chain |
|:-:|---|---|
|  | [**Academy (Civic)**](/Tarnholm/ris-wiki/wiki/buildings-academic) | [academic](/Tarnholm/ris-wiki/wiki/buildings-academic) |
|  | [**Amber Exports (Urban)**](/Tarnholm/ris-wiki/wiki/buildings-amber_trader) | [amber trader](/Tarnholm/ris-wiki/wiki/buildings-amber_trader) |
|  | [**Amphitheatre (Leisure)**](/Tarnholm/ris-wiki/wiki/buildings-amphitheatres) | [amphitheatres](/Tarnholm/ris-wiki/wiki/buildings-amphitheatres) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/carthaginian__aqueduct.png" alt="" width="32"> | [**Aqueduct (Sanitation)**](/Tarnholm/ris-wiki/wiki/buildings-health) | [health](/Tarnholm/ris-wiki/wiki/buildings-health) |
|  | [**Awesome Temple**](/Tarnholm/ris-wiki/wiki/buildings-temples_standard) | [temples standard](/Tarnholm/ris-wiki/wiki/buildings-temples_standard) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/roman__bakery.png" alt="" width="32"> | [**Baking Guild (Urban)**](/Tarnholm/ris-wiki/wiki/buildings-grain_industry) | [grain industry](/Tarnholm/ris-wiki/wiki/buildings-grain_industry) |
|  | [**Barracks and Foundry Complex**](/Tarnholm/ris-wiki/wiki/buildings-military_industrial_complex) | [military industrial complex](/Tarnholm/ris-wiki/wiki/buildings-military_industrial_complex) |
|  | [**Court of Law (Civic)**](/Tarnholm/ris-wiki/wiki/buildings-justice_court) | [justice court](/Tarnholm/ris-wiki/wiki/buildings-justice_court) |
|  | [**Crop Rotation (Crops)**](/Tarnholm/ris-wiki/wiki/buildings-rainfed_farming) | [rainfed farming](/Tarnholm/ris-wiki/wiki/buildings-rainfed_farming) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/roman__dockyard.png" alt="" width="32"> | [**Dockyard**](/Tarnholm/ris-wiki/wiki/buildings-port_buildings) | [port buildings](/Tarnholm/ris-wiki/wiki/buildings-port_buildings) |
|  | [**Dye Exports (Urban)**](/Tarnholm/ris-wiki/wiki/buildings-dyes_production) | [dyes production](/Tarnholm/ris-wiki/wiki/buildings-dyes_production) |
|  | [**Farms+3**](/Tarnholm/ris-wiki/wiki/buildings-farms) | [farms](/Tarnholm/ris-wiki/wiki/buildings-farms) |
|  | [**Fine Pottery Factory (Urban)**](/Tarnholm/ris-wiki/wiki/buildings-pottery_production) | [pottery production](/Tarnholm/ris-wiki/wiki/buildings-pottery_production) |
|  | [**Foundry (Industry)**](/Tarnholm/ris-wiki/wiki/buildings-smith) | [smith](/Tarnholm/ris-wiki/wiki/buildings-smith) |
|  | [**Garum Factory (Urban)**](/Tarnholm/ris-wiki/wiki/buildings-salted_fish) | [salted fish](/Tarnholm/ris-wiki/wiki/buildings-salted_fish) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/roman__glass_production_3.png" alt="" width="32"> | [**Glassware Workshop (Urban)**](/Tarnholm/ris-wiki/wiki/buildings-glass_production) | [glass production](/Tarnholm/ris-wiki/wiki/buildings-glass_production) |
|  | [**Grain Export Port (Food trade)**](/Tarnholm/ris-wiki/wiki/buildings-food_storage) | [food storage](/Tarnholm/ris-wiki/wiki/buildings-food_storage) |
|  | [**Great Droveways (Husbandry)**](/Tarnholm/ris-wiki/wiki/buildings-sedentary_animal_husbandry) | [sedentary animal husbandry](/Tarnholm/ris-wiki/wiki/buildings-sedentary_animal_husbandry) |
|  | [**Great Transhumance Roads (Husbandry)**](/Tarnholm/ris-wiki/wiki/buildings-highland_pastoralism) | [highland pastoralism](/Tarnholm/ris-wiki/wiki/buildings-highland_pastoralism) |
|  | [**Hippodrome (Leisure)**](/Tarnholm/ris-wiki/wiki/buildings-racing_stadium) | [racing stadium](/Tarnholm/ris-wiki/wiki/buildings-racing_stadium) |
|  | [**Honey and Wax Exports (Rural)**](/Tarnholm/ris-wiki/wiki/buildings-honey_industry) | [honey industry](/Tarnholm/ris-wiki/wiki/buildings-honey_industry) |
|  | [**Huge Grain Import Network (Food trade)**](/Tarnholm/ris-wiki/wiki/buildings-grain_imports) | [grain imports](/Tarnholm/ris-wiki/wiki/buildings-grain_imports) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/eastern__imperial_palace.png" alt="" width="32"> | [**Imperial Palace**](/Tarnholm/ris-wiki/wiki/buildings-core_building) | [core building](/Tarnholm/ris-wiki/wiki/buildings-core_building) |
|  | [**Imperial Treasury**](/Tarnholm/ris-wiki/wiki/buildings-capital_treasury) | [capital treasury](/Tarnholm/ris-wiki/wiki/buildings-capital_treasury) |
|  | [**Incense Caravan (Urban)**](/Tarnholm/ris-wiki/wiki/buildings-incense_trader) | [incense trader](/Tarnholm/ris-wiki/wiki/buildings-incense_trader) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/roman__irrigation_aquaducts.png" alt="" width="32"> | [**Irrigation Aqueducts (Crops)**](/Tarnholm/ris-wiki/wiki/buildings-irrigated_farming) | [irrigated farming](/Tarnholm/ris-wiki/wiki/buildings-irrigated_farming) |
|  | [**Jewellers Quarter (Industry)**](/Tarnholm/ris-wiki/wiki/buildings-jewelry) | [jewelry](/Tarnholm/ris-wiki/wiki/buildings-jewelry) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/eastern__great_forum.png" alt="" width="32"> | [**Large Forum**](/Tarnholm/ris-wiki/wiki/buildings-market) | [market](/Tarnholm/ris-wiki/wiki/buildings-market) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/greek__large_stone_wall.png" alt="" width="32"> | [**Large Stone Wall**](/Tarnholm/ris-wiki/wiki/buildings-defenses) | [defenses](/Tarnholm/ris-wiki/wiki/buildings-defenses) |
|  | [**Lowland Deforestation (Crops)**](/Tarnholm/ris-wiki/wiki/buildings-shifting_cultivation) | [shifting cultivation](/Tarnholm/ris-wiki/wiki/buildings-shifting_cultivation) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/greek__forum.png" alt="" width="32"> | [**Luxury Clothiers Quarter(Urban)**](/Tarnholm/ris-wiki/wiki/buildings-textiles_production) | [textiles production](/Tarnholm/ris-wiki/wiki/buildings-textiles_production) |
|  | [**Medicine and Perfume Export (Urban)**](/Tarnholm/ris-wiki/wiki/buildings-perfumes_industry) | [perfumes industry](/Tarnholm/ris-wiki/wiki/buildings-perfumes_industry) |
|  | [**Metalworking District (Industry)**](/Tarnholm/ris-wiki/wiki/buildings-artisans) | [artisans](/Tarnholm/ris-wiki/wiki/buildings-artisans) |
|  | [**Olive Oil Exports (Rural)**](/Tarnholm/ris-wiki/wiki/buildings-olive_cultivation) | [olive cultivation](/Tarnholm/ris-wiki/wiki/buildings-olive_cultivation) |
|  | [**Papyrus Supply (Rural)**](/Tarnholm/ris-wiki/wiki/buildings-papyrus_maker) | [papyrus maker](/Tarnholm/ris-wiki/wiki/buildings-papyrus_maker) |
|  | [**Parchment Maker (Urban)**](/Tarnholm/ris-wiki/wiki/buildings-hides_industry) | [hides industry](/Tarnholm/ris-wiki/wiki/buildings-hides_industry) |
|  | [**Purple Dye Factory (Industry)**](/Tarnholm/ris-wiki/wiki/buildings-purple_dye_production) | [purple dye production](/Tarnholm/ris-wiki/wiki/buildings-purple_dye_production) |
|  | [**River Diversion Dyke (Crops)**](/Tarnholm/ris-wiki/wiki/buildings-marsh_reclamation) | [marsh reclamation](/Tarnholm/ris-wiki/wiki/buildings-marsh_reclamation) |
|  | [**Secret Police HQ**](/Tarnholm/ris-wiki/wiki/buildings-despotic_law) | [despotic law](/Tarnholm/ris-wiki/wiki/buildings-despotic_law) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/roman__silk_3.png" alt="" width="32"> | [**Silk Market (Urban)**](/Tarnholm/ris-wiki/wiki/buildings-silk_trader) | [silk trader](/Tarnholm/ris-wiki/wiki/buildings-silk_trader) |
|  | [**Slave Trading Hub (Urban)**](/Tarnholm/ris-wiki/wiki/buildings-slave_market) | [slave market](/Tarnholm/ris-wiki/wiki/buildings-slave_market) |
|  | [**Spices Exports (Urban)**](/Tarnholm/ris-wiki/wiki/buildings-spices_trading) | [spices trading](/Tarnholm/ris-wiki/wiki/buildings-spices_trading) |
|  | [**Sulphur Fumigant Exports (Industry)**](/Tarnholm/ris-wiki/wiki/buildings-sulphur_industry) | [sulphur industry](/Tarnholm/ris-wiki/wiki/buildings-sulphur_industry) |
|  | [**Theatre (Leisure)**](/Tarnholm/ris-wiki/wiki/buildings-theatres) | [theatres](/Tarnholm/ris-wiki/wiki/buildings-theatres) |
|  | [**Warlord's Reserve Herd (Husbandry)**](/Tarnholm/ris-wiki/wiki/buildings-nomadic_pastoralism) | [nomadic pastoralism](/Tarnholm/ris-wiki/wiki/buildings-nomadic_pastoralism) |
|  | [**Wine Exports (Rural)**](/Tarnholm/ris-wiki/wiki/buildings-wine_industry) | [wine industry](/Tarnholm/ris-wiki/wiki/buildings-wine_industry) |

</details>

### Units first raisable here — 1

**1** unit cannot be raised in a smaller settlement — the smallest building level that lists it needs this size. Cumulatively **743** of the 743 distinct units the recruitment file names are raisable at this size.

| | Unit | Raised at |
|:-:|---|---|
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/cards/large_lithoboloi.png" alt="" width="41" height="56"> | [**Large Lithoboloi**](/Tarnholm/ris-wiki/wiki/units-large_lithoboloi) | [**Foundry (Industry)**](/Tarnholm/ris-wiki/wiki/buildings-smith) |

### What it blocks — none

_Nothing in the mod is withheld for a settlement being **this large or larger**. The size clause
in export_descr_buildings.txt is `settlement_min`, a field on a building level rather than a
condition, and it appears **273** times with **0** of them negated —
a field cannot be. There is no `settlement_max_level` in the file (**0** occurrences) and no
`settlement_min_level` either (**0**), and **0** `requires` expressions in the whole
file mention a settlement size at all._

## At the campaign start

**15** of the 1,305 settlements the campaign file places begin at this size — 1.1% of them. 5 of those are a faction's capital.

<details>
<summary>Who holds them (9 factions)</summary>

| Faction | Culture | Settlements |
|---|---|---:|
| [Seleucid Empire](/Tarnholm/ris-wiki/wiki/factions-seleucid) | e_hellenistic | 7 |
| [Athens](/Tarnholm/ris-wiki/wiki/factions-athens) | greek | 1 |
| [Bactria](/Tarnholm/ris-wiki/wiki/factions-bactria) | e_hellenistic | 1 |
| [Cyrene](/Tarnholm/ris-wiki/wiki/factions-cyrene) | e_hellenistic | 1 |
| [Free Peoples](/Tarnholm/ris-wiki/wiki/factions-non-playable) | libyan | 1 |
| [Ptolemaic Empire](/Tarnholm/ris-wiki/wiki/factions-ptolemaic) | e_hellenistic | 1 |
| [Rhodes](/Tarnholm/ris-wiki/wiki/factions-rhodes) | greek | 1 |
| [Rome](/Tarnholm/ris-wiki/wiki/factions-romans_julii) | roman | 1 |
| [Syracuse](/Tarnholm/ris-wiki/wiki/factions-syracuse) | greek | 1 |

</details>

<details>
<summary>Every settlement that begins at this size (15)</summary>

| Settlement | Held by | Population | Buildings |
|---|---|---:|---:|
| [Antiocheia-Margiane](/Tarnholm/ris-wiki/wiki/settlements-Antiocheia-Margiane) | [Seleucid Empire](/Tarnholm/ris-wiki/wiki/factions-seleucid) | 2,250 | 14 |
| [Apameia-Syria](/Tarnholm/ris-wiki/wiki/settlements-Apameia-Syria) | [Seleucid Empire](/Tarnholm/ris-wiki/wiki/factions-seleucid) | 3,500 | 13 |
| [Athens](/Tarnholm/ris-wiki/wiki/settlements-Athens) ★ | [Athens](/Tarnholm/ris-wiki/wiki/factions-athens) | 9,000 | 16 |
| [Babylon](/Tarnholm/ris-wiki/wiki/settlements-Babylon) | [Seleucid Empire](/Tarnholm/ris-wiki/wiki/factions-seleucid) | 4,000 | 15 |
| [Ephesos](/Tarnholm/ris-wiki/wiki/settlements-Ephesos) | [Seleucid Empire](/Tarnholm/ris-wiki/wiki/factions-seleucid) | 5,200 | 16 |
| [Kyrene](/Tarnholm/ris-wiki/wiki/settlements-Kyrene) ★ | [Cyrene](/Tarnholm/ris-wiki/wiki/factions-cyrene) | 6,200 | 15 |
| [Marakanda](/Tarnholm/ris-wiki/wiki/settlements-Marakanda) | [Bactria](/Tarnholm/ris-wiki/wiki/factions-bactria) | 3,000 | 15 |
| [Memphis](/Tarnholm/ris-wiki/wiki/settlements-Memphis) | [Ptolemaic Empire](/Tarnholm/ris-wiki/wiki/factions-ptolemaic) | 5,500 | 15 |
| [Rhodes](/Tarnholm/ris-wiki/wiki/settlements-Rhodes) ★ | [Rhodes](/Tarnholm/ris-wiki/wiki/factions-rhodes) | 6,000 | 13 |
| [Rome](/Tarnholm/ris-wiki/wiki/settlements-Rome) ★ | [Rome](/Tarnholm/ris-wiki/wiki/factions-romans_julii) | 9,000 | 15 |
| [Sardis](/Tarnholm/ris-wiki/wiki/settlements-Sardis) | [Seleucid Empire](/Tarnholm/ris-wiki/wiki/factions-seleucid) | 5,500 | 13 |
| [Susa](/Tarnholm/ris-wiki/wiki/settlements-Susa) | [Seleucid Empire](/Tarnholm/ris-wiki/wiki/factions-seleucid) | 7,500 | 16 |
| [Syracuse](/Tarnholm/ris-wiki/wiki/settlements-Syracuse) ★ | [Syracuse](/Tarnholm/ris-wiki/wiki/factions-syracuse) | 7,000 | 17 |
| [Taxila](/Tarnholm/ris-wiki/wiki/settlements-Taxila) | [Free Peoples](/Tarnholm/ris-wiki/wiki/factions-non-playable) | 7,000 | 12 |
| [Uruk](/Tarnholm/ris-wiki/wiki/settlements-Uruk) | [Seleucid Empire](/Tarnholm/ris-wiki/wiki/factions-seleucid) | 4,750 | 14 |

</details>

## The mod's picture of it

<img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/settlement-cards/roman_large_city.png" alt="Large city" width="78" height="62">

Declared for **roman** in descr_cultures.txt, as `data/ui/roman/cities/roman_large_city.tga`.

<img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/settlement-cards/barbarian_large_city.png" alt="Large city" width="78" height="62">

Declared for **barbarian, brittonic, celtiberian, dacian, germanic** in descr_cultures.txt, as `data/ui/barbarian/cities/barbarian_large_city.tga`.

<img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/settlement-cards/greek_large_city.png" alt="Large city" width="78" height="62">

Declared for **anatolian, e_hellenistic, greek, illyrian, thracian, w_hellenistic** in descr_cultures.txt, as `data/ui/greek/cities/greek_large_city.tga`.

<img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/settlement-cards/nomad_city.png" alt="Large city" width="152" height="152">

Declared for **scythian** in descr_cultures.txt, as `data/ui/scythian/cities/nomad_city.tga`. The same file is the mod's picture for City and Huge city as well, so it is not art of its own.

<img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/settlement-cards/carthaginian_large_city.png" alt="Large city" width="78" height="62">

Declared for **carthaginian, iberian, libyan** in descr_cultures.txt, as `data/ui/carthaginian/cities/carthaginian_large_city.tga`.

<img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/settlement-cards/egyptian_large_city.png" alt="Large city" width="78" height="62">

Declared for **egyptian, ethiopian** in descr_cultures.txt, as `data/ui/egyptian/cities/egyptian_large_city.tga`.

<img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/settlement-cards/eastern_large_city.png" alt="Large city" width="78" height="62">

Declared for **arab, eastern, indian, iranian** in descr_cultures.txt, as `data/ui/eastern/cities/eastern_large_city.tga`.

The other **6** pictures declared for this size — 6 cultures — point at files the mod folder does not contain.

---

<!-- TEAM-NOTES -- everything below this line is kept when the wiki is re-imported -->

## Team notes

*Nothing yet. Click **Edit** above and write below the line -- it will survive the next import.*
