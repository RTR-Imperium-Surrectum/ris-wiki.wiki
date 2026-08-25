# Greek

[← all cultures](/Tarnholm/ris-wiki/wiki/cultures) · [all factions](/Tarnholm/ris-wiki/wiki/factions) · [wiki index](/Tarnholm/ris-wiki/wiki/README)

Internal token `greek`, localised from `GREEK`. **38** factions · **76** of 1,305 provinces at the campaign start · **51** building levels · **4** units

<details>
<summary>Where these answers come from</summary>

**Who is in a culture** is descr_sm_factions.txt, the only file that assigns one. **What a culture lets you build and raise** is read off export_descr_buildings.txt: the word `culture` appears in no `requires` expression in that file, but the engine's faction list takes a culture token as readily as a faction token, and the 22 culture tokens are exactly the tokens in those lists that are not factions and are not `all`. Negated clauses count — blocking something is an effect. **What its settlements look like** comes from descr_cultures.txt and descr_sm_settlements.txt, which disagree about how far up the ladder some cultures go; both are stated. Where nothing in the mod conditions on a culture, the section says so with the number of clauses that were examined.

</details>

## The factions in it

**38** of the 239 factions in descr_sm_factions.txt are Greek. Between them they hold **76** of the 1,305 settlements the campaign file places — **5.8%** of the map at turn 0. 1 of them cannot be played and are documented together on [factions you cannot play](/Tarnholm/ris-wiki/wiki/factions-non-playable).

<details>
<summary>The 38 factions</summary>

| Faction | Provinces at the start | Default belief |
|---|---:|---|
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/symbols/syracuse.png" alt="" width="24" height="24" style="vertical-align:middle"> [Syracuse](/Tarnholm/ris-wiki/wiki/factions-syracuse) | 6 | <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/dorian.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [**Dorian**](/Tarnholm/ris-wiki/wiki/religions-dorian) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/symbols/pentapolis.png" alt="" width="24" height="24" style="vertical-align:middle"> [Pontic Pentapolis](/Tarnholm/ris-wiki/wiki/factions-pentapolis) | 5 | <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/ionian.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [**Ionian**](/Tarnholm/ris-wiki/wiki/religions-ionian) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/symbols/aetolia.png" alt="" width="24" height="24" style="vertical-align:middle"> [Aetolian League](/Tarnholm/ris-wiki/wiki/factions-aetolia) | 4 | <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/northwest_greek.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [**Northwest Greek**](/Tarnholm/ris-wiki/wiki/religions-northwest_greek) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/symbols/issa.png" alt="" width="24" height="24" style="vertical-align:middle"> [Issa](/Tarnholm/ris-wiki/wiki/factions-issa) | 4 | <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/dorian.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [**Dorian**](/Tarnholm/ris-wiki/wiki/religions-dorian) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/symbols/acarnania.png" alt="" width="24" height="24" style="vertical-align:middle"> [Acarnanian League](/Tarnholm/ris-wiki/wiki/factions-acarnania) | 3 | <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/dorian.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [**Dorian**](/Tarnholm/ris-wiki/wiki/religions-dorian) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/symbols/achaea.png" alt="" width="24" height="24" style="vertical-align:middle"> [Achaean League](/Tarnholm/ris-wiki/wiki/factions-achaea) | 3 | <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/dorian.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [**Dorian**](/Tarnholm/ris-wiki/wiki/religions-dorian) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/symbols/athens.png" alt="" width="24" height="24" style="vertical-align:middle"> [Athens](/Tarnholm/ris-wiki/wiki/factions-athens) | 3 | <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/ionian.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [**Ionian**](/Tarnholm/ris-wiki/wiki/religions-ionian) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/symbols/boeotia.png" alt="" width="24" height="24" style="vertical-align:middle"> [Boeotians](/Tarnholm/ris-wiki/wiki/factions-boeotia) | 3 | <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/aeolian.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [**Aeolian**](/Tarnholm/ris-wiki/wiki/religions-aeolian) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/symbols/byzantium.png" alt="" width="24" height="24" style="vertical-align:middle"> [Byzantium](/Tarnholm/ris-wiki/wiki/factions-byzantium) | 3 | <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/dorian.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [**Dorian**](/Tarnholm/ris-wiki/wiki/religions-dorian) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/symbols/emporion.png" alt="" width="24" height="24" style="vertical-align:middle"> [Emporion](/Tarnholm/ris-wiki/wiki/factions-emporion) | 3 | <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/ionian.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [**Ionian**](/Tarnholm/ris-wiki/wiki/religions-ionian) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/symbols/heraclea_pontica.png" alt="" width="24" height="24" style="vertical-align:middle"> [Heraclea Pontica](/Tarnholm/ris-wiki/wiki/factions-heraclea_pontica) | 3 | <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/dorian.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [**Dorian**](/Tarnholm/ris-wiki/wiki/religions-dorian) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/symbols/massalia.png" alt="" width="24" height="24" style="vertical-align:middle"> [Massalia](/Tarnholm/ris-wiki/wiki/factions-massalia) | 3 | <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/ionian.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [**Ionian**](/Tarnholm/ris-wiki/wiki/religions-ionian) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/symbols/sparta.png" alt="" width="24" height="24" style="vertical-align:middle"> [Sparta](/Tarnholm/ris-wiki/wiki/factions-sparta) | 3 | <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/dorian.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [**Dorian**](/Tarnholm/ris-wiki/wiki/religions-dorian) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/symbols/argos.png" alt="" width="24" height="24" style="vertical-align:middle"> [Argos](/Tarnholm/ris-wiki/wiki/factions-argos) | 2 | <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/dorian.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [**Dorian**](/Tarnholm/ris-wiki/wiki/religions-dorian) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/symbols/chersonesus.png" alt="" width="24" height="24" style="vertical-align:middle"> [Chersonesus](/Tarnholm/ris-wiki/wiki/factions-chersonesus) | 2 | <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/dorian.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [**Dorian**](/Tarnholm/ris-wiki/wiki/religions-dorian) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/symbols/elis.png" alt="" width="24" height="24" style="vertical-align:middle"> [Elis](/Tarnholm/ris-wiki/wiki/factions-elis) | 2 | <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/northwest_greek.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [**Northwest Greek**](/Tarnholm/ris-wiki/wiki/religions-northwest_greek) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/symbols/gortyn.png" alt="" width="24" height="24" style="vertical-align:middle"> [Gortyn](/Tarnholm/ris-wiki/wiki/factions-gortyn) | 2 | <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/dorian.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [**Dorian**](/Tarnholm/ris-wiki/wiki/religions-dorian) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/symbols/knossos.png" alt="" width="24" height="24" style="vertical-align:middle"> [Knossos](/Tarnholm/ris-wiki/wiki/factions-knossos) | 2 | <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/dorian.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [**Dorian**](/Tarnholm/ris-wiki/wiki/religions-dorian) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/symbols/kydonia.png" alt="" width="24" height="24" style="vertical-align:middle"> [Kydonia](/Tarnholm/ris-wiki/wiki/factions-kydonia) | 2 | <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/dorian.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [**Dorian**](/Tarnholm/ris-wiki/wiki/religions-dorian) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/symbols/lyttos.png" alt="" width="24" height="24" style="vertical-align:middle"> [Lyttos](/Tarnholm/ris-wiki/wiki/factions-lyttos) | 2 | <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/dorian.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [**Dorian**](/Tarnholm/ris-wiki/wiki/religions-dorian) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/symbols/rhodes.png" alt="" width="24" height="24" style="vertical-align:middle"> [Rhodes](/Tarnholm/ris-wiki/wiki/factions-rhodes) | 2 | <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/dorian.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [**Dorian**](/Tarnholm/ris-wiki/wiki/religions-dorian) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/symbols/acragas.png" alt="" width="24" height="24" style="vertical-align:middle"> [Acragas](/Tarnholm/ris-wiki/wiki/factions-acragas) | 1 | <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/dorian.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [**Dorian**](/Tarnholm/ris-wiki/wiki/religions-dorian) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/symbols/chios.png" alt="" width="24" height="24" style="vertical-align:middle"> [Chios](/Tarnholm/ris-wiki/wiki/factions-chios) | 1 | <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/ionian.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [**Ionian**](/Tarnholm/ris-wiki/wiki/religions-ionian) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/symbols/cius.png" alt="" width="24" height="24" style="vertical-align:middle"> [Cius](/Tarnholm/ris-wiki/wiki/factions-cius) | 1 | <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/ionian.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [**Ionian**](/Tarnholm/ris-wiki/wiki/religions-ionian) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/symbols/cyzicus.png" alt="" width="24" height="24" style="vertical-align:middle"> [Cyzicus](/Tarnholm/ris-wiki/wiki/factions-cyzicus) | 1 | <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/ionian.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [**Ionian**](/Tarnholm/ris-wiki/wiki/religions-ionian) |
| [Dummies](/Tarnholm/ris-wiki/wiki/factions-non-playable) | 1 | <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/ionian.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [**Ionian**](/Tarnholm/ris-wiki/wiki/religions-ionian) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/symbols/histria.png" alt="" width="24" height="24" style="vertical-align:middle"> [Histria](/Tarnholm/ris-wiki/wiki/factions-histria) | 1 | <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/ionian.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [**Ionian**](/Tarnholm/ris-wiki/wiki/religions-ionian) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/symbols/lysiad.png" alt="" width="24" height="24" style="vertical-align:middle"> [Lysiad Kingdom](/Tarnholm/ris-wiki/wiki/factions-lysiad) | 1 | <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/macedonian.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [**Macedonian**](/Tarnholm/ris-wiki/wiki/religions-macedonian) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/symbols/megalopolis.png" alt="" width="24" height="24" style="vertical-align:middle"> [Megalopolis](/Tarnholm/ris-wiki/wiki/factions-megalopolis) | 1 | <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/arcadian.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [**Arcadian**](/Tarnholm/ris-wiki/wiki/religions-arcadian) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/symbols/messene.png" alt="" width="24" height="24" style="vertical-align:middle"> [Messene](/Tarnholm/ris-wiki/wiki/factions-messene) | 1 | <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/dorian.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [**Dorian**](/Tarnholm/ris-wiki/wiki/religions-dorian) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/symbols/olbia.png" alt="" width="24" height="24" style="vertical-align:middle"> [Olbia](/Tarnholm/ris-wiki/wiki/factions-olbia) | 1 | <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/ionian.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [**Ionian**](/Tarnholm/ris-wiki/wiki/religions-ionian) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/symbols/priene.png" alt="" width="24" height="24" style="vertical-align:middle"> [Priene](/Tarnholm/ris-wiki/wiki/factions-priene) | 1 | <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/ionian.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [**Ionian**](/Tarnholm/ris-wiki/wiki/religions-ionian) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/symbols/sinope.png" alt="" width="24" height="24" style="vertical-align:middle"> [Sinope](/Tarnholm/ris-wiki/wiki/factions-sinope) | 1 | <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/ionian.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [**Ionian**](/Tarnholm/ris-wiki/wiki/religions-ionian) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/symbols/taras.png" alt="" width="24" height="24" style="vertical-align:middle"> [Taras](/Tarnholm/ris-wiki/wiki/factions-taras) | 1 | <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/dorian.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [**Dorian**](/Tarnholm/ris-wiki/wiki/religions-dorian) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/symbols/trapezus.png" alt="" width="24" height="24" style="vertical-align:middle"> [Trapezus](/Tarnholm/ris-wiki/wiki/factions-trapezus) | 1 | <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/ionian.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [**Ionian**](/Tarnholm/ris-wiki/wiki/religions-ionian) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/symbols/greeks.png" alt="" width="24" height="24" style="vertical-align:middle"> [Greek City States](/Tarnholm/ris-wiki/wiki/factions-greeks) | — | <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/ionian.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [**Ionian**](/Tarnholm/ris-wiki/wiki/religions-ionian) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/symbols/miletus.png" alt="" width="24" height="24" style="vertical-align:middle"> [Miletus](/Tarnholm/ris-wiki/wiki/factions-miletus) | — | <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/ionian.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [**Ionian**](/Tarnholm/ris-wiki/wiki/religions-ionian) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/symbols/thessaly.png" alt="" width="24" height="24" style="vertical-align:middle"> [Thessalian League](/Tarnholm/ris-wiki/wiki/factions-thessaly) | — | <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/aeolian.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [**Aeolian**](/Tarnholm/ris-wiki/wiki/religions-aeolian) |

</details>

## What its factions believe

descr_sm_factions.txt gives every faction a `default religion`. The 38 Greek factions spread across **6** of them. Culture and belief are separate axes in RIS: a culture does not fix a belief.

| Belief | Factions | Who |
|---|---:|---|
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/dorian.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [**Dorian**](/Tarnholm/ris-wiki/wiki/religions-dorian) | 17 | Syracuse, Issa, Acarnanian League, Achaean League, Byzantium, Heraclea Pontica, Sparta, Argos, Chersonesus, Gortyn, Knossos, Kydonia, Lyttos, Rhodes, Acragas, Messene, Taras |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/ionian.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [**Ionian**](/Tarnholm/ris-wiki/wiki/religions-ionian) | 15 | Pontic Pentapolis, Athens, Emporion, Massalia, Chios, Cius, Cyzicus, Dummies, Histria, Olbia, Priene, Sinope, Trapezus, Greek City States, Miletus |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/aeolian.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [**Aeolian**](/Tarnholm/ris-wiki/wiki/religions-aeolian) | 2 | Boeotians, Thessalian League |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/northwest_greek.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [**Northwest Greek**](/Tarnholm/ris-wiki/wiki/religions-northwest_greek) | 2 | Aetolian League, Elis |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/arcadian.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [**Arcadian**](/Tarnholm/ris-wiki/wiki/religions-arcadian) | 1 | Megalopolis |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/macedonian.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [**Macedonian**](/Tarnholm/ris-wiki/wiki/religions-macedonian) | 1 | Lysiad Kingdom |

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

descr_cultures.txt declares a settlement card of its own for **6** sizes, from the `greek` UI art family, and none of those files is in the mod folder — they resolve into the base game's packed data, which these pages do not read.

Its fort and watchtower are drawn from the same `greek` art, with the `watchtower_roman.CAS` watchtower model.

## How far its settlements can grow

descr_cultures.txt gives this culture the ladder [Village](/Tarnholm/ris-wiki/wiki/sizes-village) < [Town](/Tarnholm/ris-wiki/wiki/sizes-town) < [Large town](/Tarnholm/ris-wiki/wiki/sizes-large_town) < [City](/Tarnholm/ris-wiki/wiki/sizes-city) < [Large city](/Tarnholm/ris-wiki/wiki/sizes-large_city) < [Huge city](/Tarnholm/ris-wiki/wiki/sizes-huge_city), topping out at **Huge city**.
Every one of the 22 cultures declares the same six rungs with the same population figures, so this is not something that tells one culture from another. The numbers are on the [settlement size pages](/Tarnholm/ris-wiki/wiki/sizes).

Its unrest factors are squalor rate **2300**, overcrowding rate **500**, capital distance multiplier **0.2**, which is what all 22 cultures declare.

## What it lets you build

### Government levels — 0

_No government level names this culture. All 4 levels of the 4 government chains were checked._

### Other building levels — 51

<details>
<summary>The 51 levels</summary>

| | Level | Chain |
|:-:|---|---|
|  | [**Academy (Civic)**](/Tarnholm/ris-wiki/wiki/buildings-academic) | [academic](/Tarnholm/ris-wiki/wiki/buildings-academic) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/greek__temple_unique_sp1.png" alt="" width="32"> | [**Acropolis of Athens**](/Tarnholm/ris-wiki/wiki/buildings-temples_unique) | [temples unique](/Tarnholm/ris-wiki/wiki/buildings-temples_unique) |
|  | [**Capitoline Temple of Jupiter Optimus Maximus**](/Tarnholm/ris-wiki/wiki/buildings-temples_unique) | [temples unique](/Tarnholm/ris-wiki/wiki/buildings-temples_unique) |
|  | [**Court of Law (Civic)**](/Tarnholm/ris-wiki/wiki/buildings-justice_court) | [justice court](/Tarnholm/ris-wiki/wiki/buildings-justice_court) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/roman__dockyard.png" alt="" width="32"> | [**Dockyard**](/Tarnholm/ris-wiki/wiki/buildings-port_buildings) | [port buildings](/Tarnholm/ris-wiki/wiki/buildings-port_buildings) |
|  | [**Epic Stone Wall**](/Tarnholm/ris-wiki/wiki/buildings-defenses) | [defenses](/Tarnholm/ris-wiki/wiki/buildings-defenses) |
|  | [**Extensive Sulphur Mine (Industry)**](/Tarnholm/ris-wiki/wiki/buildings-sulphur_industry) | [sulphur industry](/Tarnholm/ris-wiki/wiki/buildings-sulphur_industry) |
|  | [**Fine Glassware Artisans (Urban)**](/Tarnholm/ris-wiki/wiki/buildings-glass_production) | [glass production](/Tarnholm/ris-wiki/wiki/buildings-glass_production) |
|  | [**Garum Factory (Urban)**](/Tarnholm/ris-wiki/wiki/buildings-salted_fish) | [salted fish](/Tarnholm/ris-wiki/wiki/buildings-salted_fish) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/roman__glass_production_3.png" alt="" width="32"> | [**Glassware Workshop (Urban)**](/Tarnholm/ris-wiki/wiki/buildings-glass_production) | [glass production](/Tarnholm/ris-wiki/wiki/buildings-glass_production) |
|  | [**Great Academy (Civic)**](/Tarnholm/ris-wiki/wiki/buildings-academic) | [academic](/Tarnholm/ris-wiki/wiki/buildings-academic) |
|  | [**Great Forum**](/Tarnholm/ris-wiki/wiki/buildings-market) | [market](/Tarnholm/ris-wiki/wiki/buildings-market) |
|  | [**Great Mint (Civic)**](/Tarnholm/ris-wiki/wiki/buildings-centralized_mint) | [centralized mint](/Tarnholm/ris-wiki/wiki/buildings-centralized_mint) |
|  | [**Great Theatre (Leisure)**](/Tarnholm/ris-wiki/wiki/buildings-theatres) | [theatres](/Tarnholm/ris-wiki/wiki/buildings-theatres) |
|  | [**Great Treasury**](/Tarnholm/ris-wiki/wiki/buildings-capital_treasury) | [capital treasury](/Tarnholm/ris-wiki/wiki/buildings-capital_treasury) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/greek__highways.png" alt="" width="32"> | [**Highways**](/Tarnholm/ris-wiki/wiki/buildings-hinterland_roads) | [hinterland roads](/Tarnholm/ris-wiki/wiki/buildings-hinterland_roads) |
|  | [**Hippodrome (Leisure)**](/Tarnholm/ris-wiki/wiki/buildings-racing_stadium) | [racing stadium](/Tarnholm/ris-wiki/wiki/buildings-racing_stadium) |
|  | [**Huge Hippodrome (Leisure)**](/Tarnholm/ris-wiki/wiki/buildings-racing_stadium) | [racing stadium](/Tarnholm/ris-wiki/wiki/buildings-racing_stadium) |
|  | [**Imperial Treasury**](/Tarnholm/ris-wiki/wiki/buildings-capital_treasury) | [capital treasury](/Tarnholm/ris-wiki/wiki/buildings-capital_treasury) |
|  | [**Karahunj**](/Tarnholm/ris-wiki/wiki/buildings-temples_unique) | [temples unique](/Tarnholm/ris-wiki/wiki/buildings-temples_unique) |
|  | [**Kogaionon**](/Tarnholm/ris-wiki/wiki/buildings-temples_unique) | [temples unique](/Tarnholm/ris-wiki/wiki/buildings-temples_unique) |
|  | [**Large Forum**](/Tarnholm/ris-wiki/wiki/buildings-market) | [market](/Tarnholm/ris-wiki/wiki/buildings-market) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/greek__large_stone_wall.png" alt="" width="32"> | [**Large Stone Wall**](/Tarnholm/ris-wiki/wiki/buildings-defenses) | [defenses](/Tarnholm/ris-wiki/wiki/buildings-defenses) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/greek__academy.png" alt="" width="32"> | [**Local Mint (Civic)**](/Tarnholm/ris-wiki/wiki/buildings-autonomous_mint) | [autonomous mint](/Tarnholm/ris-wiki/wiki/buildings-autonomous_mint) |
|  | [**Magnificent Court of Law (Civic)**](/Tarnholm/ris-wiki/wiki/buildings-justice_court) | [justice court](/Tarnholm/ris-wiki/wiki/buildings-justice_court) |
|  | [**Marble Exports (Industry)**](/Tarnholm/ris-wiki/wiki/buildings-marble_production) | [marble production](/Tarnholm/ris-wiki/wiki/buildings-marble_production) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/roman__marble_2.png" alt="" width="32"> | [**Marble Quarry (Industry)**](/Tarnholm/ris-wiki/wiki/buildings-marble_production) | [marble production](/Tarnholm/ris-wiki/wiki/buildings-marble_production) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/greek__trader.png" alt="" width="32"> | [**Murex Snail Collectors (Industry)**](/Tarnholm/ris-wiki/wiki/buildings-purple_dye_production) | [purple dye production](/Tarnholm/ris-wiki/wiki/buildings-purple_dye_production) |
|  | [**Paradise of Daphne**](/Tarnholm/ris-wiki/wiki/buildings-temples_unique) | [temples unique](/Tarnholm/ris-wiki/wiki/buildings-temples_unique) |
|  | [**Parchment Exports (Urban)**](/Tarnholm/ris-wiki/wiki/buildings-hides_industry) | [hides industry](/Tarnholm/ris-wiki/wiki/buildings-hides_industry) |
|  | [**Parchment Maker (Urban)**](/Tarnholm/ris-wiki/wiki/buildings-hides_industry) | [hides industry](/Tarnholm/ris-wiki/wiki/buildings-hides_industry) |
|  | [**Persepolis**](/Tarnholm/ris-wiki/wiki/buildings-temples_unique) | [temples unique](/Tarnholm/ris-wiki/wiki/buildings-temples_unique) |
|  | [**Pillars of Herakles**](/Tarnholm/ris-wiki/wiki/buildings-temples_unique) | [temples unique](/Tarnholm/ris-wiki/wiki/buildings-temples_unique) |
|  | [**Purple Dye Exports (Industry)**](/Tarnholm/ris-wiki/wiki/buildings-purple_dye_production) | [purple dye production](/Tarnholm/ris-wiki/wiki/buildings-purple_dye_production) |
|  | [**Purple Dye Factory (Industry)**](/Tarnholm/ris-wiki/wiki/buildings-purple_dye_production) | [purple dye production](/Tarnholm/ris-wiki/wiki/buildings-purple_dye_production) |
|  | [**Purple Dye Works (Industry)**](/Tarnholm/ris-wiki/wiki/buildings-purple_dye_production) | [purple dye production](/Tarnholm/ris-wiki/wiki/buildings-purple_dye_production) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/roman__temple.png" alt="" width="32"> | [**Sanctuary of Asklepios**](/Tarnholm/ris-wiki/wiki/buildings-temples_unique) | [temples unique](/Tarnholm/ris-wiki/wiki/buildings-temples_unique) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/greek__academy.png" alt="" width="32"> | [**Small School (Civic)**](/Tarnholm/ris-wiki/wiki/buildings-academic) | [academic](/Tarnholm/ris-wiki/wiki/buildings-academic) |
|  | [**Small Treasury**](/Tarnholm/ris-wiki/wiki/buildings-capital_treasury) | [capital treasury](/Tarnholm/ris-wiki/wiki/buildings-capital_treasury) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/roman__ludus_magnus.png" alt="" width="32"> | [**State Mint (Civic)**](/Tarnholm/ris-wiki/wiki/buildings-centralized_mint) | [centralized mint](/Tarnholm/ris-wiki/wiki/buildings-centralized_mint) |
|  | [**Stonehenge**](/Tarnholm/ris-wiki/wiki/buildings-temples_unique) | [temples unique](/Tarnholm/ris-wiki/wiki/buildings-temples_unique) |
|  | [**Sulphur Fumigant Exports (Industry)**](/Tarnholm/ris-wiki/wiki/buildings-sulphur_industry) | [sulphur industry](/Tarnholm/ris-wiki/wiki/buildings-sulphur_industry) |
|  | [**The Carnac Stones**](/Tarnholm/ris-wiki/wiki/buildings-temples_unique) | [temples unique](/Tarnholm/ris-wiki/wiki/buildings-temples_unique) |
|  | [**The Oracle of Amon at Siwa**](/Tarnholm/ris-wiki/wiki/buildings-temples_unique) | [temples unique](/Tarnholm/ris-wiki/wiki/buildings-temples_unique) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/roman__shrine.png" alt="" width="32"> | [**The Oracle of Delphi**](/Tarnholm/ris-wiki/wiki/buildings-temples_unique) | [temples unique](/Tarnholm/ris-wiki/wiki/buildings-temples_unique) |
|  | [**The Oracle of Dodona**](/Tarnholm/ris-wiki/wiki/buildings-temples_unique) | [temples unique](/Tarnholm/ris-wiki/wiki/buildings-temples_unique) |
|  | [**The Second Temple of Yahweh at Jerusalem**](/Tarnholm/ris-wiki/wiki/buildings-temples_unique) | [temples unique](/Tarnholm/ris-wiki/wiki/buildings-temples_unique) |
|  | [**The Temple of Anahita at Ecbatana**](/Tarnholm/ris-wiki/wiki/buildings-temples_unique) | [temples unique](/Tarnholm/ris-wiki/wiki/buildings-temples_unique) |
|  | [**The Tophet of Carthage**](/Tarnholm/ris-wiki/wiki/buildings-temples_unique) | [temples unique](/Tarnholm/ris-wiki/wiki/buildings-temples_unique) |
|  | [**Theatre (Leisure)**](/Tarnholm/ris-wiki/wiki/buildings-theatres) | [theatres](/Tarnholm/ris-wiki/wiki/buildings-theatres) |
|  | [**Treasury**](/Tarnholm/ris-wiki/wiki/buildings-capital_treasury) | [capital treasury](/Tarnholm/ris-wiki/wiki/buildings-capital_treasury) |

</details>

### What it blocks — 0

_No building level in the mod excludes this culture. All 273 level blocks were checked, negated clauses included._

## What it lets you raise

**4** unit types name this culture in a recruitment gate, out of the 743 distinct units the mod's 29,894 `recruit` lines name. These are the ones open to a Greek faction *because* it is Greek — a faction's own roster and the regional units it can raise where it holds the right province are on its own page.

| | Unit | Raised at |
|:-:|---|---|
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/cards/psiloi.png" alt="" width="41" height="56"> | [**Akontistai**](/Tarnholm/ris-wiki/wiki/units-psiloi) | [**Region Information Scroll**](/Tarnholm/ris-wiki/wiki/buildings-hinterland_region) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/cards/naval_bireme.png" alt="" width="41" height="56"> | [**Biremes**](/Tarnholm/ris-wiki/wiki/units-naval_bireme) | [**Trade Port**](/Tarnholm/ris-wiki/wiki/buildings-port_buildings), [**Shipwright**](/Tarnholm/ris-wiki/wiki/buildings-port_buildings), [**Dockyard**](/Tarnholm/ris-wiki/wiki/buildings-port_buildings) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/cards/naval_quinquireme.png" alt="" width="41" height="56"> | [**Quinquiremes**](/Tarnholm/ris-wiki/wiki/units-naval_quinquireme) | [**Shipwright**](/Tarnholm/ris-wiki/wiki/buildings-port_buildings), [**Dockyard**](/Tarnholm/ris-wiki/wiki/buildings-port_buildings) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/cards/naval_trireme.png" alt="" width="41" height="56"> | [**Triremes**](/Tarnholm/ris-wiki/wiki/units-naval_trireme) | [**Trade Port**](/Tarnholm/ris-wiki/wiki/buildings-port_buildings), [**Shipwright**](/Tarnholm/ris-wiki/wiki/buildings-port_buildings), [**Dockyard**](/Tarnholm/ris-wiki/wiki/buildings-port_buildings) |

Carrying this culture also **withholds 1** unit type a broader gate would otherwise give: [**Akontistai**](/Tarnholm/ris-wiki/wiki/units-psiloi).

## Numbers keyed on it

**77** numeric effects are granted specifically because a settlement's owner is Greek.

<details>
<summary>The 77 effects</summary>

| Effect | Where |
|---|---|
| can recruit diplomat | [**Academy (Civic)**](/Tarnholm/ris-wiki/wiki/buildings-academic) |
| diplomat limit 1 to +4 | [**Academy (Civic)**](/Tarnholm/ris-wiki/wiki/buildings-academic) |
| taxable income +10 to +15 | [**Baking Guild (Urban)**](/Tarnholm/ris-wiki/wiki/buildings-grain_industry) |
| population growth +2 | [**Brewing Quarter (Urban)**](/Tarnholm/ris-wiki/wiki/buildings-grain_industry) |
| taxable income +6 to +10 | [**Brewing Quarter (Urban)**](/Tarnholm/ris-wiki/wiki/buildings-grain_industry) |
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
| public order (law) +1 to +2 | [**Great Mint (Civic)**](/Tarnholm/ris-wiki/wiki/buildings-centralized_mint) |
| taxable income +14 to +20 | [**Great Mint (Civic)**](/Tarnholm/ris-wiki/wiki/buildings-centralized_mint) |
| trade income +2 to +3 | [**Great Mint (Civic)**](/Tarnholm/ris-wiki/wiki/buildings-centralized_mint) |
| public order (happiness) +7 | [**Great Theatre (Leisure)**](/Tarnholm/ris-wiki/wiki/buildings-theatres) |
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
| can recruit diplomat | [**Plato's Academy**](/Tarnholm/ris-wiki/wiki/buildings-academic) |
| diplomat limit 1 to +4 | [**Plato's Academy**](/Tarnholm/ris-wiki/wiki/buildings-academic) |
| can recruit diplomat | [**Small School (Civic)**](/Tarnholm/ris-wiki/wiki/buildings-academic) |
| diplomat limit 1 to +4 | [**Small School (Civic)**](/Tarnholm/ris-wiki/wiki/buildings-academic) |
| public order (law) +1 | [**State Mint (Civic)**](/Tarnholm/ris-wiki/wiki/buildings-centralized_mint) |
| taxable income +10 to +14 | [**State Mint (Civic)**](/Tarnholm/ris-wiki/wiki/buildings-centralized_mint) |
| trade income +1 to +2 | [**State Mint (Civic)**](/Tarnholm/ris-wiki/wiki/buildings-centralized_mint) |
| public order (happiness) +6 | [**Theatre (Leisure)**](/Tarnholm/ris-wiki/wiki/buildings-theatres) |

</details>

**11** further effects are granted only where the owner is *not* Greek.

| Effect | Where |
|---|---|
| public order (happiness) +2 | [**Baking Guild (Urban)**](/Tarnholm/ris-wiki/wiki/buildings-grain_industry) |
| taxable income +10 | [**Baking Guild (Urban)**](/Tarnholm/ris-wiki/wiki/buildings-grain_industry) |
| trade income +1 | [**Baking Guild (Urban)**](/Tarnholm/ris-wiki/wiki/buildings-grain_industry) |
| public order (happiness) +2 | [**Brewing Quarter (Urban)**](/Tarnholm/ris-wiki/wiki/buildings-grain_industry) |
| population growth +1 | [**Brewing Quarter (Urban)**](/Tarnholm/ris-wiki/wiki/buildings-grain_industry) |
| taxable income +6 | [**Brewing Quarter (Urban)**](/Tarnholm/ris-wiki/wiki/buildings-grain_industry) |
| trade income +1 | [**Brewing Quarter (Urban)**](/Tarnholm/ris-wiki/wiki/buildings-grain_industry) |
| public order (law) +2 to +3 | [**Court of Law (Civic)**](/Tarnholm/ris-wiki/wiki/buildings-justice_court) |
| public order (happiness) +4 | [**Great Theatre (Leisure)**](/Tarnholm/ris-wiki/wiki/buildings-theatres) |
| public order (law) +1 to +2 | [**Magnificent Court of Law (Civic)**](/Tarnholm/ris-wiki/wiki/buildings-justice_court) |
| public order (happiness) +4 | [**Theatre (Leisure)**](/Tarnholm/ris-wiki/wiki/buildings-theatres) |

## Its own character in the files

| | |
|---|---|
| Portrait set | `greek` |
| Counted as civilised | yes |
| AI assist threshold | 0 |
| Fort cost | 3,000 |
| Watchtower cost | 1,000 |
| Agents | spy 800, assassin 1,000, diplomat 750, merchant 750, admiral 200 |

16 of the 22 cultures share this `civilised` setting and 6 share this portrait set.

---

<!-- TEAM-NOTES -- everything below this line is kept when the wiki is re-imported -->

## Team notes

*Nothing yet. Click **Edit** above and write below the line -- it will survive the next import.*
