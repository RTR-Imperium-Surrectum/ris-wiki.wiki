# Gallic

[← all cultures](/Tarnholm/ris-wiki/wiki/cultures) · [all factions](/Tarnholm/ris-wiki/wiki/factions) · [wiki index](/Tarnholm/ris-wiki/wiki/README)

Internal token `barbarian`, localised from `BARBARIAN`. **44** factions · **104** of 1,305 provinces at the campaign start · **21** building levels · **2** units

<details>
<summary>Where these answers come from</summary>

**Who is in a culture** is descr_sm_factions.txt, the only file that assigns one. **What a culture lets you build and raise** is read off export_descr_buildings.txt: the word `culture` appears in no `requires` expression in that file, but the engine's faction list takes a culture token as readily as a faction token, and the 22 culture tokens are exactly the tokens in those lists that are not factions and are not `all`. Negated clauses count — blocking something is an effect. **What its settlements look like** comes from descr_cultures.txt and descr_sm_settlements.txt, which disagree about how far up the ladder some cultures go; both are stated. Where nothing in the mod conditions on a culture, the section says so with the number of clauses that were examined.

</details>

## The factions in it

**44** of the 239 factions in descr_sm_factions.txt are Gallic. Between them they hold **104** of the 1,305 settlements the campaign file places — **8.0%** of the map at turn 0.

<details>
<summary>The 44 factions</summary>

| Faction | Provinces at the start | Default belief |
|---|---:|---|
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/symbols/galatians.png" alt="" width="24" height="24" style="vertical-align:middle"> [Galatians](/Tarnholm/ris-wiki/wiki/factions-galatians) | 6 | <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/celtic.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [**Celtic**](/Tarnholm/ris-wiki/wiki/religions-celtic) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/symbols/belgae.png" alt="" width="24" height="24" style="vertical-align:middle"> [Belgae](/Tarnholm/ris-wiki/wiki/factions-belgae) | 5 | <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/celtic.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [**Celtic**](/Tarnholm/ris-wiki/wiki/religions-celtic) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/symbols/taurisci.png" alt="" width="24" height="24" style="vertical-align:middle"> [Taurisci](/Tarnholm/ris-wiki/wiki/factions-taurisci) | 5 | <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/celtic.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [**Celtic**](/Tarnholm/ris-wiki/wiki/religions-celtic) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/symbols/boii.png" alt="" width="24" height="24" style="vertical-align:middle"> [Boii](/Tarnholm/ris-wiki/wiki/factions-boii) | 4 | <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/celtic.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [**Celtic**](/Tarnholm/ris-wiki/wiki/religions-celtic) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/symbols/eravisci.png" alt="" width="24" height="24" style="vertical-align:middle"> [Eravisci](/Tarnholm/ris-wiki/wiki/factions-eravisci) | 4 | <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/celtic.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [**Celtic**](/Tarnholm/ris-wiki/wiki/religions-celtic) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/symbols/scordisci.png" alt="" width="24" height="24" style="vertical-align:middle"> [Scordisci](/Tarnholm/ris-wiki/wiki/factions-scordisci) | 4 | <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/celtic.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [**Celtic**](/Tarnholm/ris-wiki/wiki/religions-celtic) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/symbols/vindelici.png" alt="" width="24" height="24" style="vertical-align:middle"> [Vindelici](/Tarnholm/ris-wiki/wiki/factions-vindelici) | 4 | <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/celtic.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [**Celtic**](/Tarnholm/ris-wiki/wiki/religions-celtic) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/symbols/volcae.png" alt="" width="24" height="24" style="vertical-align:middle"> [Volcae](/Tarnholm/ris-wiki/wiki/factions-volcae) | 4 | <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/celtic.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [**Celtic**](/Tarnholm/ris-wiki/wiki/religions-celtic) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/symbols/aedui.png" alt="" width="24" height="24" style="vertical-align:middle"> [Aedui](/Tarnholm/ris-wiki/wiki/factions-aedui) | 3 | <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/celtic.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [**Celtic**](/Tarnholm/ris-wiki/wiki/religions-celtic) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/symbols/allobroges.png" alt="" width="24" height="24" style="vertical-align:middle"> [Allobroges](/Tarnholm/ris-wiki/wiki/factions-allobroges) | 3 | <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/celtic.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [**Celtic**](/Tarnholm/ris-wiki/wiki/religions-celtic) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/symbols/anartes.png" alt="" width="24" height="24" style="vertical-align:middle"> [Anartes](/Tarnholm/ris-wiki/wiki/factions-anartes) | 3 | <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/celtic.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [**Celtic**](/Tarnholm/ris-wiki/wiki/religions-celtic) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/symbols/arverni.png" alt="" width="24" height="24" style="vertical-align:middle"> [Arverni](/Tarnholm/ris-wiki/wiki/factions-arverni) | 3 | <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/celtic.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [**Celtic**](/Tarnholm/ris-wiki/wiki/religions-celtic) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/symbols/aulerci.png" alt="" width="24" height="24" style="vertical-align:middle"> [Aulerci](/Tarnholm/ris-wiki/wiki/factions-aulerci) | 3 | <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/celtic.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [**Celtic**](/Tarnholm/ris-wiki/wiki/religions-celtic) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/symbols/bituriges.png" alt="" width="24" height="24" style="vertical-align:middle"> [Bituriges](/Tarnholm/ris-wiki/wiki/factions-bituriges) | 3 | <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/celtic.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [**Celtic**](/Tarnholm/ris-wiki/wiki/religions-celtic) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/symbols/cenomani.png" alt="" width="24" height="24" style="vertical-align:middle"> [Cenomani](/Tarnholm/ris-wiki/wiki/factions-cenomani) | 3 | <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/celtic.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [**Celtic**](/Tarnholm/ris-wiki/wiki/religions-celtic) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/symbols/helvetii.png" alt="" width="24" height="24" style="vertical-align:middle"> [Helvetii](/Tarnholm/ris-wiki/wiki/factions-helvetii) | 3 | <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/celtic.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [**Celtic**](/Tarnholm/ris-wiki/wiki/religions-celtic) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/symbols/norici.png" alt="" width="24" height="24" style="vertical-align:middle"> [Norici](/Tarnholm/ris-wiki/wiki/factions-norici) | 3 | <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/celtic.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [**Celtic**](/Tarnholm/ris-wiki/wiki/religions-celtic) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/symbols/senones.png" alt="" width="24" height="24" style="vertical-align:middle"> [Senones](/Tarnholm/ris-wiki/wiki/factions-senones) | 3 | <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/celtic.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [**Celtic**](/Tarnholm/ris-wiki/wiki/religions-celtic) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/symbols/sequani.png" alt="" width="24" height="24" style="vertical-align:middle"> [Sequani](/Tarnholm/ris-wiki/wiki/factions-sequani) | 3 | <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/celtic.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [**Celtic**](/Tarnholm/ris-wiki/wiki/religions-celtic) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/symbols/veneti.png" alt="" width="24" height="24" style="vertical-align:middle"> [Veneti](/Tarnholm/ris-wiki/wiki/factions-veneti) | 3 | <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/venetic.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [**Venetic**](/Tarnholm/ris-wiki/wiki/religions-venetic) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/symbols/cisalpine_boii.png" alt="" width="24" height="24" style="vertical-align:middle"> [Cisalpine Boii](/Tarnholm/ris-wiki/wiki/factions-cisalpine_boii) | 2 | <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/celtic.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [**Celtic**](/Tarnholm/ris-wiki/wiki/religions-celtic) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/symbols/eburones.png" alt="" width="24" height="24" style="vertical-align:middle"> [Eburones](/Tarnholm/ris-wiki/wiki/factions-eburones) | 2 | <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/celtic.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [**Celtic**](/Tarnholm/ris-wiki/wiki/religions-celtic) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/symbols/insubres.png" alt="" width="24" height="24" style="vertical-align:middle"> [Insubres](/Tarnholm/ris-wiki/wiki/factions-insubres) | 2 | <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/celtic.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [**Celtic**](/Tarnholm/ris-wiki/wiki/religions-celtic) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/symbols/salassi.png" alt="" width="24" height="24" style="vertical-align:middle"> [Salassi](/Tarnholm/ris-wiki/wiki/factions-salassi) | 2 | <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/celtic.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [**Celtic**](/Tarnholm/ris-wiki/wiki/religions-celtic) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/symbols/salluvii.png" alt="" width="24" height="24" style="vertical-align:middle"> [Salluvii](/Tarnholm/ris-wiki/wiki/factions-salluvii) | 2 | <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/celtic.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [**Celtic**](/Tarnholm/ris-wiki/wiki/religions-celtic) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/symbols/teurisci.png" alt="" width="24" height="24" style="vertical-align:middle"> [Teurisci](/Tarnholm/ris-wiki/wiki/factions-teurisci) | 2 | <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/celtic.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [**Celtic**](/Tarnholm/ris-wiki/wiki/religions-celtic) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/symbols/treveri.png" alt="" width="24" height="24" style="vertical-align:middle"> [Treveri](/Tarnholm/ris-wiki/wiki/factions-treveri) | 2 | <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/celtic.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [**Celtic**](/Tarnholm/ris-wiki/wiki/religions-celtic) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/symbols/tylis.png" alt="" width="24" height="24" style="vertical-align:middle"> [Tylis](/Tarnholm/ris-wiki/wiki/factions-tylis) | 2 | <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/celtic.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [**Celtic**](/Tarnholm/ris-wiki/wiki/religions-celtic) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/symbols/volcae_gallia.png" alt="" width="24" height="24" style="vertical-align:middle"> [Volcae (Gaul)](/Tarnholm/ris-wiki/wiki/factions-volcae_gallia) | 2 | <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/celtic.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [**Celtic**](/Tarnholm/ris-wiki/wiki/religions-celtic) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/symbols/ambrones.png" alt="" width="24" height="24" style="vertical-align:middle"> [Ambrones](/Tarnholm/ris-wiki/wiki/factions-ambrones) | 1 | <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/celtic.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [**Celtic**](/Tarnholm/ris-wiki/wiki/religions-celtic) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/symbols/apuani.png" alt="" width="24" height="24" style="vertical-align:middle"> [Apuani](/Tarnholm/ris-wiki/wiki/factions-apuani) | 1 | <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/celtic.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [**Celtic**](/Tarnholm/ris-wiki/wiki/religions-celtic) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/symbols/breuni.png" alt="" width="24" height="24" style="vertical-align:middle"> [Breuni](/Tarnholm/ris-wiki/wiki/factions-breuni) | 1 | <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/celtic.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [**Celtic**](/Tarnholm/ris-wiki/wiki/religions-celtic) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/symbols/cadurci.png" alt="" width="24" height="24" style="vertical-align:middle"> [Cadurci](/Tarnholm/ris-wiki/wiki/factions-cadurci) | 1 | <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/celtic.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [**Celtic**](/Tarnholm/ris-wiki/wiki/religions-celtic) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/symbols/corsi.png" alt="" width="24" height="24" style="vertical-align:middle"> [Corsi](/Tarnholm/ris-wiki/wiki/factions-corsi) | 1 | <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/celtic.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [**Celtic**](/Tarnholm/ris-wiki/wiki/religions-celtic) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/symbols/frisii.png" alt="" width="24" height="24" style="vertical-align:middle"> [Frisii](/Tarnholm/ris-wiki/wiki/factions-frisii) | 1 | <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/celtic.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [**Celtic**](/Tarnholm/ris-wiki/wiki/religions-celtic) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/symbols/ingauni.png" alt="" width="24" height="24" style="vertical-align:middle"> [Ingauni](/Tarnholm/ris-wiki/wiki/factions-ingauni) | 1 | <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/celtic.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [**Celtic**](/Tarnholm/ris-wiki/wiki/religions-celtic) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/symbols/nervii.png" alt="" width="24" height="24" style="vertical-align:middle"> [Nervii](/Tarnholm/ris-wiki/wiki/factions-nervii) | 1 | <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/celtic.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [**Celtic**](/Tarnholm/ris-wiki/wiki/religions-celtic) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/symbols/osismii.png" alt="" width="24" height="24" style="vertical-align:middle"> [Osismii](/Tarnholm/ris-wiki/wiki/factions-osismii) | 1 | <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/celtic.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [**Celtic**](/Tarnholm/ris-wiki/wiki/religions-celtic) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/symbols/sotiates.png" alt="" width="24" height="24" style="vertical-align:middle"> [Sotiates](/Tarnholm/ris-wiki/wiki/factions-sotiates) | 1 | <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/celtic.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [**Celtic**](/Tarnholm/ris-wiki/wiki/religions-celtic) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/symbols/tencteri.png" alt="" width="24" height="24" style="vertical-align:middle"> [Tencteri](/Tarnholm/ris-wiki/wiki/factions-tencteri) | 1 | <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/celtic.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [**Celtic**](/Tarnholm/ris-wiki/wiki/religions-celtic) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/symbols/ubii.png" alt="" width="24" height="24" style="vertical-align:middle"> [Ubii](/Tarnholm/ris-wiki/wiki/factions-ubii) | 1 | <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/celtic.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [**Celtic**](/Tarnholm/ris-wiki/wiki/religions-celtic) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/symbols/usipetes.png" alt="" width="24" height="24" style="vertical-align:middle"> [Usipetes](/Tarnholm/ris-wiki/wiki/factions-usipetes) | 1 | <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/celtic.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [**Celtic**](/Tarnholm/ris-wiki/wiki/religions-celtic) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/symbols/veneti_gallia.png" alt="" width="24" height="24" style="vertical-align:middle"> [Veneti (Gauls)](/Tarnholm/ris-wiki/wiki/factions-veneti_gallia) | 1 | <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/celtic.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [**Celtic**](/Tarnholm/ris-wiki/wiki/religions-celtic) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/symbols/gauls.png" alt="" width="24" height="24" style="vertical-align:middle"> [Gauls](/Tarnholm/ris-wiki/wiki/factions-gauls) | — | <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/celtic.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [**Celtic**](/Tarnholm/ris-wiki/wiki/religions-celtic) |

</details>

## What its factions believe

descr_sm_factions.txt gives every faction a `default religion`. The 44 Gallic factions spread across **2** of them. Culture and belief are separate axes in RIS: a culture does not fix a belief.

| Belief | Factions | Who |
|---|---:|---|
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/celtic.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [**Celtic**](/Tarnholm/ris-wiki/wiki/religions-celtic) | 43 | Galatians, Belgae, Taurisci, Boii, Eravisci, Scordisci, Vindelici, Volcae, Aedui, Allobroges, Anartes, Arverni, Aulerci, Bituriges, Cenomani, Helvetii, Norici, Senones, Sequani, Cisalpine Boii, Eburones, Insubres, Salassi, Salluvii, Teurisci, Treveri, Tylis, Volcae (Gaul), Ambrones, Apuani, Breuni, Cadurci, Corsi, Frisii, Ingauni, Nervii, Osismii, Sotiates, Tencteri, Ubii, Usipetes, Veneti (Gauls), Gauls |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/venetic.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [**Venetic**](/Tarnholm/ris-wiki/wiki/religions-venetic) | 1 | Veneti |

## What its settlements look like

descr_sm_settlements.txt gives this culture its own strategy-map buildings: **4** of the 6 rungs have a block, with **6** wall models between them, drawn from the `barb` model set.

**The two files disagree about how far this culture's ladder goes, and this page does not pick one.** descr_cultures.txt gives it `max settlement level: huge_city`, which reaches Huge city. descr_sm_settlements.txt declares no block at Large city or Huge city — so there is no model and no card for those rungs. Which of the two the engine obeys is **not determined** from the mod files.

<details>
<summary>What is drawn at each size (4)</summary>

| Size | Buildings model | Wall models | UI card |
|---|---|---:|---|
| [Village](/Tarnholm/ris-wiki/wiki/sizes-village) | `barb_village.CAS` | — | `barbarian_village.tga` |
| [Town](/Tarnholm/ris-wiki/wiki/sizes-town) | `barb_town_buildings.CAS` | 2 | `barbarian_town.tga` |
| [Large town](/Tarnholm/ris-wiki/wiki/sizes-large_town) | `barb_large_town_buildings.CAS` | 2 | `barbarian_large_town.tga` |
| [City](/Tarnholm/ris-wiki/wiki/sizes-city) | `barb_city_buildings.CAS` | 2 | `barbarian_city.tga` |

</details>

descr_cultures.txt declares a settlement card of its own for **6** sizes, from the `barbarian` UI art family, and none of those files is in the mod folder — they resolve into the base game's packed data, which these pages do not read.

Its fort and watchtower are drawn from the same `barbarian` art, with the `watchtower_barb.CAS` watchtower model.

## How far its settlements can grow

descr_cultures.txt gives this culture the ladder [Village](/Tarnholm/ris-wiki/wiki/sizes-village) < [Town](/Tarnholm/ris-wiki/wiki/sizes-town) < [Large town](/Tarnholm/ris-wiki/wiki/sizes-large_town) < [City](/Tarnholm/ris-wiki/wiki/sizes-city) < [Large city](/Tarnholm/ris-wiki/wiki/sizes-large_city) < [Huge city](/Tarnholm/ris-wiki/wiki/sizes-huge_city), topping out at **Huge city**.
Every one of the 22 cultures declares the same six rungs with the same population figures, so this is not something that tells one culture from another. The numbers are on the [settlement size pages](/Tarnholm/ris-wiki/wiki/sizes).

Its unrest factors are squalor rate **2300**, overcrowding rate **500**, capital distance multiplier **0.2**, which is what all 22 cultures declare.

## What it lets you build

### Government levels — 0

_No government level names this culture. All 4 levels of the 4 government chains were checked._

### Other building levels — 21

<details>
<summary>The 21 levels</summary>

| | Level | Chain |
|:-:|---|---|
|  | [**Acropolis of Athens**](/Tarnholm/ris-wiki/wiki/buildings-temples_unique) | [temples unique](/Tarnholm/ris-wiki/wiki/buildings-temples_unique) |
|  | [**Capitoline Temple of Jupiter Optimus Maximus**](/Tarnholm/ris-wiki/wiki/buildings-temples_unique) | [temples unique](/Tarnholm/ris-wiki/wiki/buildings-temples_unique) |
|  | [**Feasting Hall (Leisure)**](/Tarnholm/ris-wiki/wiki/buildings-taverns) | [taverns](/Tarnholm/ris-wiki/wiki/buildings-taverns) |
|  | [**Great Mint (Civic)**](/Tarnholm/ris-wiki/wiki/buildings-centralized_mint) | [centralized mint](/Tarnholm/ris-wiki/wiki/buildings-centralized_mint) |
|  | [**Karahunj**](/Tarnholm/ris-wiki/wiki/buildings-temples_unique) | [temples unique](/Tarnholm/ris-wiki/wiki/buildings-temples_unique) |
|  | [**Kogaionon**](/Tarnholm/ris-wiki/wiki/buildings-temples_unique) | [temples unique](/Tarnholm/ris-wiki/wiki/buildings-temples_unique) |
|  | [**Local Mint (Civic)**](/Tarnholm/ris-wiki/wiki/buildings-autonomous_mint) | [autonomous mint](/Tarnholm/ris-wiki/wiki/buildings-autonomous_mint) |
|  | [**Paradise of Daphne**](/Tarnholm/ris-wiki/wiki/buildings-temples_unique) | [temples unique](/Tarnholm/ris-wiki/wiki/buildings-temples_unique) |
|  | [**Persepolis**](/Tarnholm/ris-wiki/wiki/buildings-temples_unique) | [temples unique](/Tarnholm/ris-wiki/wiki/buildings-temples_unique) |
|  | [**Pillars of Herakles**](/Tarnholm/ris-wiki/wiki/buildings-temples_unique) | [temples unique](/Tarnholm/ris-wiki/wiki/buildings-temples_unique) |
|  | [**Sanctuary of Asklepios**](/Tarnholm/ris-wiki/wiki/buildings-temples_unique) | [temples unique](/Tarnholm/ris-wiki/wiki/buildings-temples_unique) |
|  | [**State Mint (Civic)**](/Tarnholm/ris-wiki/wiki/buildings-centralized_mint) | [centralized mint](/Tarnholm/ris-wiki/wiki/buildings-centralized_mint) |
|  | [**Stonehenge**](/Tarnholm/ris-wiki/wiki/buildings-temples_unique) | [temples unique](/Tarnholm/ris-wiki/wiki/buildings-temples_unique) |
|  | [**Tavern (Leisure)**](/Tarnholm/ris-wiki/wiki/buildings-taverns) | [taverns](/Tarnholm/ris-wiki/wiki/buildings-taverns) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/barbarian__temple.png" alt="" width="32"> | [**The Carnac Stones**](/Tarnholm/ris-wiki/wiki/buildings-temples_unique) | [temples unique](/Tarnholm/ris-wiki/wiki/buildings-temples_unique) |
|  | [**The Oracle of Amon at Siwa**](/Tarnholm/ris-wiki/wiki/buildings-temples_unique) | [temples unique](/Tarnholm/ris-wiki/wiki/buildings-temples_unique) |
|  | [**The Oracle of Delphi**](/Tarnholm/ris-wiki/wiki/buildings-temples_unique) | [temples unique](/Tarnholm/ris-wiki/wiki/buildings-temples_unique) |
|  | [**The Oracle of Dodona**](/Tarnholm/ris-wiki/wiki/buildings-temples_unique) | [temples unique](/Tarnholm/ris-wiki/wiki/buildings-temples_unique) |
|  | [**The Second Temple of Yahweh at Jerusalem**](/Tarnholm/ris-wiki/wiki/buildings-temples_unique) | [temples unique](/Tarnholm/ris-wiki/wiki/buildings-temples_unique) |
|  | [**The Temple of Anahita at Ecbatana**](/Tarnholm/ris-wiki/wiki/buildings-temples_unique) | [temples unique](/Tarnholm/ris-wiki/wiki/buildings-temples_unique) |
|  | [**The Tophet of Carthage**](/Tarnholm/ris-wiki/wiki/buildings-temples_unique) | [temples unique](/Tarnholm/ris-wiki/wiki/buildings-temples_unique) |

</details>

### What it blocks — 3

**3** building levels are written so that being Gallic rules them out: [**Aqueduct (Sanitation)**](/Tarnholm/ris-wiki/wiki/buildings-health), [**Healing Sanctuary (Healing)**](/Tarnholm/ris-wiki/wiki/buildings-hospitals), [**Public Baths (Sanitation)**](/Tarnholm/ris-wiki/wiki/buildings-health).

## What it lets you raise

**2** unit types name this culture in a recruitment gate, out of the 743 distinct units the mod's 29,894 `recruit` lines name. These are the ones open to a Gallic faction *because* it is Gallic — a faction's own roster and the regional units it can raise where it holds the right province are on its own page.

| | Unit | Raised at |
|:-:|---|---|
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/cards/naval_boats.png" alt="" width="41" height="56"> | [**Boats**](/Tarnholm/ris-wiki/wiki/units-naval_boats) | [**Trade Port**](/Tarnholm/ris-wiki/wiki/buildings-port_buildings), [**Shipwright**](/Tarnholm/ris-wiki/wiki/buildings-port_buildings), [**Dockyard**](/Tarnholm/ris-wiki/wiki/buildings-port_buildings) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/cards/naval_large_boats.png" alt="" width="41" height="56"> | [**Large Boats**](/Tarnholm/ris-wiki/wiki/units-naval_large_boats) | [**Trade Port**](/Tarnholm/ris-wiki/wiki/buildings-port_buildings), [**Shipwright**](/Tarnholm/ris-wiki/wiki/buildings-port_buildings), [**Dockyard**](/Tarnholm/ris-wiki/wiki/buildings-port_buildings) |



## Numbers keyed on it

**18** numeric effects are granted specifically because a settlement's owner is Gallic.

<details>
<summary>The 18 effects</summary>

| Effect | Where |
|---|---|
| Celtic belief +8 | [**Awesome Temple**](/Tarnholm/ris-wiki/wiki/buildings-temples_standard) |
| public order (law) +1 to +2 | [**Great Mint (Civic)**](/Tarnholm/ris-wiki/wiki/buildings-centralized_mint) |
| taxable income +14 to +20 | [**Great Mint (Civic)**](/Tarnholm/ris-wiki/wiki/buildings-centralized_mint) |
| trade income +2 to +3 | [**Great Mint (Civic)**](/Tarnholm/ris-wiki/wiki/buildings-centralized_mint) |
| Celtic belief +6 | [**Large Temple**](/Tarnholm/ris-wiki/wiki/buildings-temples_standard) |
| public order (happiness) +4 | [**Local Mint (Civic)**](/Tarnholm/ris-wiki/wiki/buildings-autonomous_mint) |
| public order (law) -1 | [**Local Mint (Civic)**](/Tarnholm/ris-wiki/wiki/buildings-autonomous_mint) |
| taxable income +6 to +10 | [**Local Mint (Civic)**](/Tarnholm/ris-wiki/wiki/buildings-autonomous_mint) |
| trade income +2 to +3 | [**Local Mint (Civic)**](/Tarnholm/ris-wiki/wiki/buildings-autonomous_mint) |
| religious construction cost +5% | [**Lumber Camp (Rural)**](/Tarnholm/ris-wiki/wiki/buildings-timber_industry) |
| Celtic belief +10 | [**Pantheion**](/Tarnholm/ris-wiki/wiki/buildings-temples_standard) |
| religious construction cost +10% | [**Sawmill (Rural)**](/Tarnholm/ris-wiki/wiki/buildings-timber_industry) |
| Celtic belief +2 | [**Shrine**](/Tarnholm/ris-wiki/wiki/buildings-temples_standard) |
| public order (law) +1 | [**State Mint (Civic)**](/Tarnholm/ris-wiki/wiki/buildings-centralized_mint) |
| taxable income +10 to +14 | [**State Mint (Civic)**](/Tarnholm/ris-wiki/wiki/buildings-centralized_mint) |
| trade income +1 to +2 | [**State Mint (Civic)**](/Tarnholm/ris-wiki/wiki/buildings-centralized_mint) |
| Celtic belief +4 | [**Temple**](/Tarnholm/ris-wiki/wiki/buildings-temples_standard) |
| religious construction cost +10% | [**Timber Exports (Rural)**](/Tarnholm/ris-wiki/wiki/buildings-timber_industry) |

</details>



## Its own character in the files

| | |
|---|---|
| Portrait set | `barbarian` |
| Counted as civilised | **no** — the engine's `InBarbarianLands` and `InUncivilisedLands` script tests are true in its lands, and its soldiers jump less when charging (descr_cultures.txt's own comment) |
| AI assist threshold | 0 |
| Fort cost | 3,000 |
| Watchtower cost | 1,000 |
| Agents | spy 800, assassin 1,000, diplomat 750, merchant 750, admiral 200 |

6 of the 22 cultures share this `civilised` setting and 6 share this portrait set.

---

<!-- TEAM-NOTES -- everything below this line is kept when the wiki is re-imported -->

## Team notes

*Nothing yet. Click **Edit** above and write below the line -- it will survive the next import.*
