# Huge city

[← settlement sizes](/Tarnholm/ris-wiki/wiki/sizes) · [all settlements](/Tarnholm/ris-wiki/wiki/settlements) · [wiki index](/Tarnholm/ris-wiki/wiki/README)

[Village](/Tarnholm/ris-wiki/wiki/sizes-village) < [Town](/Tarnholm/ris-wiki/wiki/sizes-town) < [Large town](/Tarnholm/ris-wiki/wiki/sizes-large_town) < [City](/Tarnholm/ris-wiki/wiki/sizes-city) < [Large city](/Tarnholm/ris-wiki/wiki/sizes-large_city) < **Huge city**

A settlement reaches this size at a population of **27,000**, and all 22 cultures that declare the figure declare the same one. It is rung **6** of 6, above Large city.

<details>
<summary>Where these answers come from</summary>

The **ladder** is read from descr_sm_settlements.txt and checked against descr_cultures.txt; both files declare it, per culture, and they agree. The **population figures** come from each culture's `settlement upgrade levels` block in descr_cultures.txt, which is the only place in the mod that puts a number on a settlement size — there is no `descr_settlement_mechanics.txt` in RIS. **What a size unlocks** is read off the `settlement_min` field every building level carries in export_descr_buildings.txt, and units are reached through the levels that can raise them. Where the files establish nothing, the section says so with the number of things that were examined, rather than being left silently empty.

</details>

## What it takes to reach it, and what holds it there

| | Population | What the mod file calls it |
|---|---:|---|
| Population needed to reach it | **27,000** | population needed to upgrade to this level |
| Floor | **400** | minimum population possible in this settlement |
| Overcrowding starts | **60,000** | maximum population before overcrowding |
| Squalour doubles | **40,000** | above this population, each extra pop counts double for squalour |
| Base population | **18,000** | the base population of this settlement before squalor kicks in |

Every one of the **22** cultures in descr_cultures.txt gives the same five numbers for every size, so these are the numbers for all of them.

**What makes a settlement fall out of this size is not determined.** descr_cultures.txt states
the population needed to reach a size and the floor below which a settlement's population cannot
go, and nothing in the mod files states a demotion rule. The upgrade threshold of the rung below
is the obvious candidate and it is not what the file says, so it is not published here.

## Which cultures can reach it

All **22** of the 22 cultures in descr_cultures.txt declare a `max settlement level` that reaches this size.

But descr_sm_settlements.txt, which is where a culture gets its strategy-map model and card for each size, declares no block at this size for **barbarian, scythian** — those cultures have a shorter ladder in that file. Which of the two the engine obeys is **not determined** from the mod files; both are stated here because they differ.

## What it unlocks

### Building levels first buildable here — 23

**23** levels declare `settlement_min huge_city`, so they are the buildings a settlement can first put up on reaching this size. Counting everything from the bottom of the ladder up to here, **273** of the 273 building levels in the mod are available at this size.

<details>
<summary>The 23 levels</summary>

| | Level | Chain |
|:-:|---|---|
|  | [**Colosseum (Leisure)**](/Tarnholm/ris-wiki/wiki/buildings-amphitheatres) | [amphitheatres](/Tarnholm/ris-wiki/wiki/buildings-amphitheatres) |
|  | [**Epic Stone Wall**](/Tarnholm/ris-wiki/wiki/buildings-defenses) | [defenses](/Tarnholm/ris-wiki/wiki/buildings-defenses) |
|  | [**Farms+4**](/Tarnholm/ris-wiki/wiki/buildings-farms) | [farms](/Tarnholm/ris-wiki/wiki/buildings-farms) |
|  | [**Fine Glassware Artisans (Urban)**](/Tarnholm/ris-wiki/wiki/buildings-glass_production) | [glass production](/Tarnholm/ris-wiki/wiki/buildings-glass_production) |
|  | [**Great Academy (Civic)**](/Tarnholm/ris-wiki/wiki/buildings-academic) | [academic](/Tarnholm/ris-wiki/wiki/buildings-academic) |
|  | [**Great Bathhouse (Sanitation)**](/Tarnholm/ris-wiki/wiki/buildings-health) | [health](/Tarnholm/ris-wiki/wiki/buildings-health) |
|  | [**Great Estates (Crops)**](/Tarnholm/ris-wiki/wiki/buildings-rainfed_farming) | [rainfed farming](/Tarnholm/ris-wiki/wiki/buildings-rainfed_farming) |
|  | [**Great Forum**](/Tarnholm/ris-wiki/wiki/buildings-market) | [market](/Tarnholm/ris-wiki/wiki/buildings-market) |
|  | [**Great Mint (Civic)**](/Tarnholm/ris-wiki/wiki/buildings-centralized_mint) | [centralized mint](/Tarnholm/ris-wiki/wiki/buildings-centralized_mint) |
|  | [**Great Theatre (Leisure)**](/Tarnholm/ris-wiki/wiki/buildings-theatres) | [theatres](/Tarnholm/ris-wiki/wiki/buildings-theatres) |
|  | [**Huge Hippodrome (Leisure)**](/Tarnholm/ris-wiki/wiki/buildings-racing_stadium) | [racing stadium](/Tarnholm/ris-wiki/wiki/buildings-racing_stadium) |
|  | [**Incense Exports (Urban)**](/Tarnholm/ris-wiki/wiki/buildings-incense_trader) | [incense trader](/Tarnholm/ris-wiki/wiki/buildings-incense_trader) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/roman__great_estates.png" alt="" width="32"> | [**Irrigated Great Estates (Crops)**](/Tarnholm/ris-wiki/wiki/buildings-irrigated_farming) | [irrigated farming](/Tarnholm/ris-wiki/wiki/buildings-irrigated_farming) |
|  | [**Jewellery Exports (Industry)**](/Tarnholm/ris-wiki/wiki/buildings-jewelry) | [jewelry](/Tarnholm/ris-wiki/wiki/buildings-jewelry) |
|  | [**Livestock Estates (Husbandry)**](/Tarnholm/ris-wiki/wiki/buildings-sedentary_animal_husbandry) | [sedentary animal husbandry](/Tarnholm/ris-wiki/wiki/buildings-sedentary_animal_husbandry) |
|  | [**Magnificent Court of Law (Civic)**](/Tarnholm/ris-wiki/wiki/buildings-justice_court) | [justice court](/Tarnholm/ris-wiki/wiki/buildings-justice_court) |
|  | [**Pantheion**](/Tarnholm/ris-wiki/wiki/buildings-temples_standard) | [temples standard](/Tarnholm/ris-wiki/wiki/buildings-temples_standard) |
|  | [**Parchment Exports (Urban)**](/Tarnholm/ris-wiki/wiki/buildings-hides_industry) | [hides industry](/Tarnholm/ris-wiki/wiki/buildings-hides_industry) |
|  | [**Purple Dye Exports (Industry)**](/Tarnholm/ris-wiki/wiki/buildings-purple_dye_production) | [purple dye production](/Tarnholm/ris-wiki/wiki/buildings-purple_dye_production) |
|  | [**Reclaimed land Estates (Crops)**](/Tarnholm/ris-wiki/wiki/buildings-marsh_reclamation) | [marsh reclamation](/Tarnholm/ris-wiki/wiki/buildings-marsh_reclamation) |
|  | [**Reclaimed Woodland Estates (Crops)**](/Tarnholm/ris-wiki/wiki/buildings-shifting_cultivation) | [shifting cultivation](/Tarnholm/ris-wiki/wiki/buildings-shifting_cultivation) |
|  | [**Secret Police Network**](/Tarnholm/ris-wiki/wiki/buildings-despotic_law) | [despotic law](/Tarnholm/ris-wiki/wiki/buildings-despotic_law) |
|  | [**Silk Trade Route (Urban)**](/Tarnholm/ris-wiki/wiki/buildings-silk_trader) | [silk trader](/Tarnholm/ris-wiki/wiki/buildings-silk_trader) |

</details>

### Units first raisable here — 0

_No unit first becomes raisable at this size. All 29,894 recruit lines in the mod were resolved to the 743 distinct units they name, and each unit's minimum size taken from the smallest level that can raise it. 743 of them are raisable at this size, every one of them from lower down the ladder._

### What it blocks — none

_Nothing in the mod is withheld for a settlement being **this large or larger**. The size clause
in export_descr_buildings.txt is `settlement_min`, a field on a building level rather than a
condition, and it appears **273** times with **0** of them negated —
a field cannot be. There is no `settlement_max_level` in the file (**0** occurrences) and no
`settlement_min_level` either (**0**), and **0** `requires` expressions in the whole
file mention a settlement size at all._

## At the campaign start

**4** of the 1,305 settlements the campaign file places begin at this size — 0.3% of them. 3 of those are a faction's capital.

<details>
<summary>Who holds them (3 factions)</summary>

| Faction | Culture | Settlements |
|---|---|---:|
| [Seleucid Empire](/Tarnholm/ris-wiki/wiki/factions-seleucid) | e_hellenistic | 2 |
| [Carthage](/Tarnholm/ris-wiki/wiki/factions-carthage) | carthaginian | 1 |
| [Ptolemaic Empire](/Tarnholm/ris-wiki/wiki/factions-ptolemaic) | e_hellenistic | 1 |

</details>

<details>
<summary>Every settlement that begins at this size (4)</summary>

| Settlement | Held by | Population | Buildings |
|---|---|---:|---:|
| [Alexandria](/Tarnholm/ris-wiki/wiki/settlements-Alexandria) ★ | [Ptolemaic Empire](/Tarnholm/ris-wiki/wiki/factions-ptolemaic) | 12,000 | 15 |
| [Antioch](/Tarnholm/ris-wiki/wiki/settlements-Antioch) | [Seleucid Empire](/Tarnholm/ris-wiki/wiki/factions-seleucid) | 8,500 | 13 |
| [Carthage](/Tarnholm/ris-wiki/wiki/settlements-Carthage) ★ | [Carthage](/Tarnholm/ris-wiki/wiki/factions-carthage) | 12,000 | 15 |
| [Seleucia](/Tarnholm/ris-wiki/wiki/settlements-Seleucia) ★ | [Seleucid Empire](/Tarnholm/ris-wiki/wiki/factions-seleucid) | 11,000 | 15 |

</details>

## The mod's picture of it

<img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/settlement-cards/roman_huge_city.png" alt="Huge city" width="78" height="62">

Declared for **roman** in descr_cultures.txt, as `data/ui/roman/cities/roman_huge_city.tga`.

<img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/settlement-cards/barbarian_huge_city.png" alt="Huge city" width="78" height="62">

Declared for **barbarian, brittonic, celtiberian, dacian, germanic** in descr_cultures.txt, as `data/ui/barbarian/cities/barbarian_huge_city.tga`.

<img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/settlement-cards/greek_huge_city.png" alt="Huge city" width="78" height="62">

Declared for **anatolian, e_hellenistic, greek, illyrian, thracian, w_hellenistic** in descr_cultures.txt, as `data/ui/greek/cities/greek_huge_city.tga`.

<img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/settlement-cards/nomad_city.png" alt="Huge city" width="152" height="152">

Declared for **scythian** in descr_cultures.txt, as `data/ui/scythian/cities/nomad_city.tga`. The same file is the mod's picture for City and Large city as well, so it is not art of its own.

<img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/settlement-cards/carthaginian_huge_city.png" alt="Huge city" width="78" height="62">

Declared for **carthaginian, iberian, libyan** in descr_cultures.txt, as `data/ui/carthaginian/cities/carthaginian_huge_city.tga`.

<img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/settlement-cards/egyptian_huge_city.png" alt="Huge city" width="78" height="62">

Declared for **egyptian, ethiopian** in descr_cultures.txt, as `data/ui/egyptian/cities/egyptian_huge_city.tga`.

<img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/settlement-cards/eastern_huge_city.png" alt="Huge city" width="78" height="62">

Declared for **arab, eastern, indian, iranian** in descr_cultures.txt, as `data/ui/eastern/cities/eastern_huge_city.tga`.

The other **6** pictures declared for this size — 6 cultures — point at files the mod folder does not contain.

---

<!-- TEAM-NOTES -- everything below this line is kept when the wiki is re-imported -->

## Team notes

*Nothing yet. Click **Edit** above and write below the line -- it will survive the next import.*
