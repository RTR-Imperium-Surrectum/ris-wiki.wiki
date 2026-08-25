# Village

[← settlement sizes](/Tarnholm/ris-wiki/wiki/sizes) · [all settlements](/Tarnholm/ris-wiki/wiki/settlements) · [wiki index](/Tarnholm/ris-wiki/wiki/README)

**Village** < [Town](/Tarnholm/ris-wiki/wiki/sizes-town) < [Large town](/Tarnholm/ris-wiki/wiki/sizes-large_town) < [City](/Tarnholm/ris-wiki/wiki/sizes-city) < [Large city](/Tarnholm/ris-wiki/wiki/sizes-large_city) < [Huge city](/Tarnholm/ris-wiki/wiki/sizes-huge_city)

Every settlement starts here: the mod asks for a population of **0** to be at this size, which is what makes it the bottom of the ladder. It is rung **1** of 6, below Town.

<details>
<summary>Where these answers come from</summary>

The **ladder** is read from descr_sm_settlements.txt and checked against descr_cultures.txt; both files declare it, per culture, and they agree. The **population figures** come from each culture's `settlement upgrade levels` block in descr_cultures.txt, which is the only place in the mod that puts a number on a settlement size — there is no `descr_settlement_mechanics.txt` in RIS. **What a size unlocks** is read off the `settlement_min` field every building level carries in export_descr_buildings.txt, and units are reached through the levels that can raise them. Where the files establish nothing, the section says so with the number of things that were examined, rather than being left silently empty.

</details>

## What it takes to reach it, and what holds it there

| | Population | What the mod file calls it |
|---|---:|---|
| Population needed to reach it | **0** | population needed to upgrade to this level |
| Floor | **400** | minimum population possible in this settlement |
| Overcrowding starts | **5,800** | maximum population before overcrowding |
| Squalour doubles | **1,800** | above this population, each extra pop counts double for squalour |
| Base population | **400** | the base population of this settlement before squalor kicks in |

Every one of the **22** cultures in descr_cultures.txt gives the same five numbers for every size, so these are the numbers for all of them.

**What makes a settlement fall out of this size is not determined.** descr_cultures.txt states
the population needed to reach a size and the floor below which a settlement's population cannot
go, and nothing in the mod files states a demotion rule. The upgrade threshold of the rung below
is the obvious candidate and it is not what the file says, so it is not published here.

## Which cultures can reach it

All **22** of the 22 cultures in descr_cultures.txt declare a `max settlement level` that reaches this size.

All 8 of the ladders in descr_sm_settlements.txt include it.

## What it unlocks

### Building levels first buildable here — 1

One level declares `settlement_min village`, so it is the building a settlement can first put up on reaching this size. Counting everything from the bottom of the ladder up to here, **1** of the 273 building levels in the mod is available at this size.

| | Level | Chain |
|:-:|---|---|
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/roman__governors_house.png" alt="" width="32"> | [**Governor's House**](/Tarnholm/ris-wiki/wiki/buildings-core_building) | [core building](/Tarnholm/ris-wiki/wiki/buildings-core_building) |

### Units first raisable here — 0

_No unit first becomes raisable at this size. All 29,894 recruit lines in the mod were resolved to the 743 distinct units they name, and each unit's minimum size taken from the smallest level that can raise it. None of them can be raised at this size at all._

### What it blocks — none

_Nothing in the mod is withheld for a settlement being **this large or larger**. The size clause
in export_descr_buildings.txt is `settlement_min`, a field on a building level rather than a
condition, and it appears **273** times with **0** of them negated —
a field cannot be. There is no `settlement_max_level` in the file (**0** occurrences) and no
`settlement_min_level` either (**0**), and **0** `requires` expressions in the whole
file mention a settlement size at all._

## At the campaign start

**No settlement on the map begins at this size.** The campaign file places 1,305 settlements and gives every one of them a size; none of them is this one.

## The mod's picture of it

<img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/settlement-cards/barbarian_village.png" alt="Village" width="78" height="62">

Declared for **barbarian, brittonic, celtiberian, dacian, germanic** in descr_cultures.txt and descr_sm_settlements.txt, as `data/ui/barbarian/cities/barbarian_village.tga`.

<img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/settlement-cards/nomad_village.png" alt="Village" width="152" height="152">

Declared for **scythian** in descr_cultures.txt and descr_sm_settlements.txt, as `data/ui/scythian/cities/nomad_village.tga`.

<img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/settlement-cards/roman_village.png" alt="Village" width="78" height="62">

Declared for **roman** in descr_cultures.txt, as `data/ui/roman/cities/roman_village.tga`.

<img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/settlement-cards/greek_village.png" alt="Village" width="78" height="62">

Declared for **anatolian, e_hellenistic, greek, illyrian, thracian, w_hellenistic** in descr_cultures.txt, as `data/ui/greek/cities/greek_village.tga`.

<img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/settlement-cards/carthaginian_village.png" alt="Village" width="78" height="62">

Declared for **carthaginian, iberian, libyan** in descr_cultures.txt, as `data/ui/carthaginian/cities/carthaginian_village.tga`.

<img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/settlement-cards/egyptian_village.png" alt="Village" width="78" height="62">

Declared for **egyptian, ethiopian** in descr_cultures.txt, as `data/ui/egyptian/cities/egyptian_village.tga`.

<img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/settlement-cards/eastern_village.png" alt="Village" width="78" height="62">

Declared for **arab, eastern, indian, iranian** in descr_cultures.txt, as `data/ui/eastern/cities/eastern_village.tga`.

The other **6** pictures declared for this size — 6 cultures — point at files the mod folder does not contain.

---

<!-- TEAM-NOTES -- everything below this line is kept when the wiki is re-imported -->

## Team notes

*Nothing yet. Click **Edit** above and write below the line -- it will survive the next import.*
