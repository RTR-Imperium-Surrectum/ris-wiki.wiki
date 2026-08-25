# Iranian

[← all cultures](/Tarnholm/ris-wiki/wiki/cultures) · [all factions](/Tarnholm/ris-wiki/wiki/factions) · [wiki index](/Tarnholm/ris-wiki/wiki/README)

Internal token `iranian`, localised from `IRANIAN`. **7** factions · **21** of 1,305 provinces at the campaign start · **47** building levels · **3** units

<details>
<summary>Where these answers come from</summary>

**Who is in a culture** is descr_sm_factions.txt, the only file that assigns one. **What a culture lets you build and raise** is read off export_descr_buildings.txt: the word `culture` appears in no `requires` expression in that file, but the engine's faction list takes a culture token as readily as a faction token, and the 22 culture tokens are exactly the tokens in those lists that are not factions and are not `all`. Negated clauses count — blocking something is an effect. **What its settlements look like** comes from descr_cultures.txt and descr_sm_settlements.txt, which disagree about how far up the ladder some cultures go; both are stated. Where nothing in the mod conditions on a culture, the section says so with the number of clauses that were examined.

</details>

## The factions in it

**7** of the 239 factions in descr_sm_factions.txt are Iranian. Between them they hold **21** of the 1,305 settlements the campaign file places — **1.6%** of the map at turn 0.

| Faction | Provinces at the start | Default belief |
|---|---:|---|
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/symbols/pontus.png" alt="" width="24" height="24" style="vertical-align:middle"> [Pontus](/Tarnholm/ris-wiki/wiki/factions-pontus) | 6 | <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/iranian.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [**Iranian**](/Tarnholm/ris-wiki/wiki/religions-iranian) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/symbols/cappadocia.png" alt="" width="24" height="24" style="vertical-align:middle"> [Cappadocia](/Tarnholm/ris-wiki/wiki/factions-cappadocia) | 5 | <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/iranian.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [**Iranian**](/Tarnholm/ris-wiki/wiki/religions-iranian) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/symbols/characene.png" alt="" width="24" height="24" style="vertical-align:middle"> [Characene](/Tarnholm/ris-wiki/wiki/factions-characene) | 4 | <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/mesopotamian.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [**Mesopotamian**](/Tarnholm/ris-wiki/wiki/religions-mesopotamian) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/symbols/atropatene.png" alt="" width="24" height="24" style="vertical-align:middle"> [Atropatene](/Tarnholm/ris-wiki/wiki/factions-atropatene) | 3 | <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/iranian.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [**Iranian**](/Tarnholm/ris-wiki/wiki/religions-iranian) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/symbols/persis.png" alt="" width="24" height="24" style="vertical-align:middle"> [Persis](/Tarnholm/ris-wiki/wiki/factions-persis) | 2 | <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/iranian.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [**Iranian**](/Tarnholm/ris-wiki/wiki/religions-iranian) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/symbols/parni.png" alt="" width="24" height="24" style="vertical-align:middle"> [Parni](/Tarnholm/ris-wiki/wiki/factions-parni) | 1 | <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/iranian.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [**Iranian**](/Tarnholm/ris-wiki/wiki/religions-iranian) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/symbols/osrhoene.png" alt="" width="24" height="24" style="vertical-align:middle"> [Osrhoene](/Tarnholm/ris-wiki/wiki/factions-osrhoene) | — | <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/assyrian.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [**Assyrian**](/Tarnholm/ris-wiki/wiki/religions-assyrian) |

## What its factions believe

descr_sm_factions.txt gives every faction a `default religion`. The 7 Iranian factions spread across **3** of them. Culture and belief are separate axes in RIS: a culture does not fix a belief.

| Belief | Factions | Who |
|---|---:|---|
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/iranian.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [**Iranian**](/Tarnholm/ris-wiki/wiki/religions-iranian) | 5 | Pontus, Cappadocia, Atropatene, Persis, Parni |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/assyrian.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [**Assyrian**](/Tarnholm/ris-wiki/wiki/religions-assyrian) | 1 | Osrhoene |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/mesopotamian.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [**Mesopotamian**](/Tarnholm/ris-wiki/wiki/religions-mesopotamian) | 1 | Characene |

## What its settlements look like

**descr_sm_settlements.txt declares no block for this culture at all.** That file is where a culture gets its strategy-map buildings, its walls and its settlement card, and only **8** of the 22 cultures have one — `roman`, `barbarian`, `carthaginian`, `greek`, `egyptian`, `eastern`, `scythian`, `illyrian`. What this culture's settlements are drawn with instead is **not determined** from the mod files.

descr_cultures.txt declares a settlement card of its own for **6** sizes, from the `eastern` UI art family, and none of those files is in the mod folder — they resolve into the base game's packed data, which these pages do not read.

Its fort and watchtower are drawn from the same `eastern` art, with the `watchtower_eastern.CAS` watchtower model.

## How far its settlements can grow

descr_cultures.txt gives this culture the ladder [Village](/Tarnholm/ris-wiki/wiki/sizes-village) < [Town](/Tarnholm/ris-wiki/wiki/sizes-town) < [Large town](/Tarnholm/ris-wiki/wiki/sizes-large_town) < [City](/Tarnholm/ris-wiki/wiki/sizes-city) < [Large city](/Tarnholm/ris-wiki/wiki/sizes-large_city) < [Huge city](/Tarnholm/ris-wiki/wiki/sizes-huge_city), topping out at **Huge city**.
Every one of the 22 cultures declares the same six rungs with the same population figures, so this is not something that tells one culture from another. The numbers are on the [settlement size pages](/Tarnholm/ris-wiki/wiki/sizes).

Its unrest factors are squalor rate **2300**, overcrowding rate **500**, capital distance multiplier **0.2**, which is what all 22 cultures declare.

## What it lets you build

### Government levels — 0

_No government level names this culture. All 4 levels of the 4 government chains were checked._

### Other building levels — 47

<details>
<summary>The 47 levels</summary>

| | Level | Chain |
|:-:|---|---|
|  | [**Academy (Civic)**](/Tarnholm/ris-wiki/wiki/buildings-academic) | [academic](/Tarnholm/ris-wiki/wiki/buildings-academic) |
|  | [**Acropolis of Athens**](/Tarnholm/ris-wiki/wiki/buildings-temples_unique) | [temples unique](/Tarnholm/ris-wiki/wiki/buildings-temples_unique) |
|  | [**Capitoline Temple of Jupiter Optimus Maximus**](/Tarnholm/ris-wiki/wiki/buildings-temples_unique) | [temples unique](/Tarnholm/ris-wiki/wiki/buildings-temples_unique) |
|  | [**Court of Law (Civic)**](/Tarnholm/ris-wiki/wiki/buildings-justice_court) | [justice court](/Tarnholm/ris-wiki/wiki/buildings-justice_court) |
|  | [**Dockyard**](/Tarnholm/ris-wiki/wiki/buildings-port_buildings) | [port buildings](/Tarnholm/ris-wiki/wiki/buildings-port_buildings) |
|  | [**Epic Stone Wall**](/Tarnholm/ris-wiki/wiki/buildings-defenses) | [defenses](/Tarnholm/ris-wiki/wiki/buildings-defenses) |
|  | [**Extensive Sulphur Mine (Industry)**](/Tarnholm/ris-wiki/wiki/buildings-sulphur_industry) | [sulphur industry](/Tarnholm/ris-wiki/wiki/buildings-sulphur_industry) |
|  | [**Fine Glassware Artisans (Urban)**](/Tarnholm/ris-wiki/wiki/buildings-glass_production) | [glass production](/Tarnholm/ris-wiki/wiki/buildings-glass_production) |
|  | [**Glassware Workshop (Urban)**](/Tarnholm/ris-wiki/wiki/buildings-glass_production) | [glass production](/Tarnholm/ris-wiki/wiki/buildings-glass_production) |
|  | [**Great Academy (Civic)**](/Tarnholm/ris-wiki/wiki/buildings-academic) | [academic](/Tarnholm/ris-wiki/wiki/buildings-academic) |
|  | [**Great Forum**](/Tarnholm/ris-wiki/wiki/buildings-market) | [market](/Tarnholm/ris-wiki/wiki/buildings-market) |
|  | [**Great Mint (Civic)**](/Tarnholm/ris-wiki/wiki/buildings-centralized_mint) | [centralized mint](/Tarnholm/ris-wiki/wiki/buildings-centralized_mint) |
|  | [**Great Treasury**](/Tarnholm/ris-wiki/wiki/buildings-capital_treasury) | [capital treasury](/Tarnholm/ris-wiki/wiki/buildings-capital_treasury) |
|  | [**Highways**](/Tarnholm/ris-wiki/wiki/buildings-hinterland_roads) | [hinterland roads](/Tarnholm/ris-wiki/wiki/buildings-hinterland_roads) |
|  | [**Imperial Treasury**](/Tarnholm/ris-wiki/wiki/buildings-capital_treasury) | [capital treasury](/Tarnholm/ris-wiki/wiki/buildings-capital_treasury) |
|  | [**Karahunj**](/Tarnholm/ris-wiki/wiki/buildings-temples_unique) | [temples unique](/Tarnholm/ris-wiki/wiki/buildings-temples_unique) |
|  | [**Kogaionon**](/Tarnholm/ris-wiki/wiki/buildings-temples_unique) | [temples unique](/Tarnholm/ris-wiki/wiki/buildings-temples_unique) |
|  | [**Large Forum**](/Tarnholm/ris-wiki/wiki/buildings-market) | [market](/Tarnholm/ris-wiki/wiki/buildings-market) |
|  | [**Large Stone Wall**](/Tarnholm/ris-wiki/wiki/buildings-defenses) | [defenses](/Tarnholm/ris-wiki/wiki/buildings-defenses) |
|  | [**Local Mint (Civic)**](/Tarnholm/ris-wiki/wiki/buildings-autonomous_mint) | [autonomous mint](/Tarnholm/ris-wiki/wiki/buildings-autonomous_mint) |
|  | [**Magnificent Court of Law (Civic)**](/Tarnholm/ris-wiki/wiki/buildings-justice_court) | [justice court](/Tarnholm/ris-wiki/wiki/buildings-justice_court) |
|  | [**Marble Exports (Industry)**](/Tarnholm/ris-wiki/wiki/buildings-marble_production) | [marble production](/Tarnholm/ris-wiki/wiki/buildings-marble_production) |
|  | [**Marble Quarry (Industry)**](/Tarnholm/ris-wiki/wiki/buildings-marble_production) | [marble production](/Tarnholm/ris-wiki/wiki/buildings-marble_production) |
|  | [**Murex Snail Collectors (Industry)**](/Tarnholm/ris-wiki/wiki/buildings-purple_dye_production) | [purple dye production](/Tarnholm/ris-wiki/wiki/buildings-purple_dye_production) |
|  | [**Paradise of Daphne**](/Tarnholm/ris-wiki/wiki/buildings-temples_unique) | [temples unique](/Tarnholm/ris-wiki/wiki/buildings-temples_unique) |
|  | [**Parchment Exports (Urban)**](/Tarnholm/ris-wiki/wiki/buildings-hides_industry) | [hides industry](/Tarnholm/ris-wiki/wiki/buildings-hides_industry) |
|  | [**Parchment Maker (Urban)**](/Tarnholm/ris-wiki/wiki/buildings-hides_industry) | [hides industry](/Tarnholm/ris-wiki/wiki/buildings-hides_industry) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/eastern__temple.png" alt="" width="32"> | [**Persepolis**](/Tarnholm/ris-wiki/wiki/buildings-temples_unique) | [temples unique](/Tarnholm/ris-wiki/wiki/buildings-temples_unique) |
|  | [**Pillars of Herakles**](/Tarnholm/ris-wiki/wiki/buildings-temples_unique) | [temples unique](/Tarnholm/ris-wiki/wiki/buildings-temples_unique) |
|  | [**Purple Dye Exports (Industry)**](/Tarnholm/ris-wiki/wiki/buildings-purple_dye_production) | [purple dye production](/Tarnholm/ris-wiki/wiki/buildings-purple_dye_production) |
|  | [**Purple Dye Factory (Industry)**](/Tarnholm/ris-wiki/wiki/buildings-purple_dye_production) | [purple dye production](/Tarnholm/ris-wiki/wiki/buildings-purple_dye_production) |
|  | [**Purple Dye Works (Industry)**](/Tarnholm/ris-wiki/wiki/buildings-purple_dye_production) | [purple dye production](/Tarnholm/ris-wiki/wiki/buildings-purple_dye_production) |
|  | [**Sanctuary of Asklepios**](/Tarnholm/ris-wiki/wiki/buildings-temples_unique) | [temples unique](/Tarnholm/ris-wiki/wiki/buildings-temples_unique) |
|  | [**Small School (Civic)**](/Tarnholm/ris-wiki/wiki/buildings-academic) | [academic](/Tarnholm/ris-wiki/wiki/buildings-academic) |
|  | [**Small Treasury**](/Tarnholm/ris-wiki/wiki/buildings-capital_treasury) | [capital treasury](/Tarnholm/ris-wiki/wiki/buildings-capital_treasury) |
|  | [**State Mint (Civic)**](/Tarnholm/ris-wiki/wiki/buildings-centralized_mint) | [centralized mint](/Tarnholm/ris-wiki/wiki/buildings-centralized_mint) |
|  | [**Stonehenge**](/Tarnholm/ris-wiki/wiki/buildings-temples_unique) | [temples unique](/Tarnholm/ris-wiki/wiki/buildings-temples_unique) |
|  | [**Sulphur Fumigant Exports (Industry)**](/Tarnholm/ris-wiki/wiki/buildings-sulphur_industry) | [sulphur industry](/Tarnholm/ris-wiki/wiki/buildings-sulphur_industry) |
|  | [**The Carnac Stones**](/Tarnholm/ris-wiki/wiki/buildings-temples_unique) | [temples unique](/Tarnholm/ris-wiki/wiki/buildings-temples_unique) |
|  | [**The Oracle of Amon at Siwa**](/Tarnholm/ris-wiki/wiki/buildings-temples_unique) | [temples unique](/Tarnholm/ris-wiki/wiki/buildings-temples_unique) |
|  | [**The Oracle of Delphi**](/Tarnholm/ris-wiki/wiki/buildings-temples_unique) | [temples unique](/Tarnholm/ris-wiki/wiki/buildings-temples_unique) |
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

**3** unit types name this culture in a recruitment gate, out of the 743 distinct units the mod's 29,894 `recruit` lines name. These are the ones open to a Iranian faction *because* it is Iranian — a faction's own roster and the regional units it can raise where it holds the right province are on its own page.

| | Unit | Raised at |
|:-:|---|---|
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/cards/naval_bireme.png" alt="" width="41" height="56"> | [**Biremes**](/Tarnholm/ris-wiki/wiki/units-naval_bireme) | [**Trade Port**](/Tarnholm/ris-wiki/wiki/buildings-port_buildings), [**Shipwright**](/Tarnholm/ris-wiki/wiki/buildings-port_buildings), [**Dockyard**](/Tarnholm/ris-wiki/wiki/buildings-port_buildings) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/cards/naval_quinquireme.png" alt="" width="41" height="56"> | [**Quinquiremes**](/Tarnholm/ris-wiki/wiki/units-naval_quinquireme) | [**Shipwright**](/Tarnholm/ris-wiki/wiki/buildings-port_buildings), [**Dockyard**](/Tarnholm/ris-wiki/wiki/buildings-port_buildings) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/cards/naval_trireme.png" alt="" width="41" height="56"> | [**Triremes**](/Tarnholm/ris-wiki/wiki/units-naval_trireme) | [**Trade Port**](/Tarnholm/ris-wiki/wiki/buildings-port_buildings), [**Shipwright**](/Tarnholm/ris-wiki/wiki/buildings-port_buildings), [**Dockyard**](/Tarnholm/ris-wiki/wiki/buildings-port_buildings) |



## Numbers keyed on it

**76** numeric effects are granted specifically because a settlement's owner is Iranian.

<details>
<summary>The 76 effects</summary>

| Effect | Where |
|---|---|
| can recruit diplomat | [**Academy (Civic)**](/Tarnholm/ris-wiki/wiki/buildings-academic) |
| diplomat limit 1 to +4 | [**Academy (Civic)**](/Tarnholm/ris-wiki/wiki/buildings-academic) |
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
| public order (law) +2 | [**Execution Square**](/Tarnholm/ris-wiki/wiki/buildings-despotic_law) |
| can recruit diplomat | [**Great Academy (Civic)**](/Tarnholm/ris-wiki/wiki/buildings-academic) |
| diplomat limit 2 to +5 | [**Great Academy (Civic)**](/Tarnholm/ris-wiki/wiki/buildings-academic) |
| public order (law) +1 to +2 | [**Great Mint (Civic)**](/Tarnholm/ris-wiki/wiki/buildings-centralized_mint) |
| taxable income +14 to +20 | [**Great Mint (Civic)**](/Tarnholm/ris-wiki/wiki/buildings-centralized_mint) |
| trade income +2 to +3 | [**Great Mint (Civic)**](/Tarnholm/ris-wiki/wiki/buildings-centralized_mint) |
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
| races +1 | [**Racing Course (Leisure)**](/Tarnholm/ris-wiki/wiki/buildings-racing_stadium) |
| public order (law) +3 | [**Secret Police HQ**](/Tarnholm/ris-wiki/wiki/buildings-despotic_law) |
| public order (law) +4 | [**Secret Police Network**](/Tarnholm/ris-wiki/wiki/buildings-despotic_law) |
| can recruit diplomat | [**Small School (Civic)**](/Tarnholm/ris-wiki/wiki/buildings-academic) |
| diplomat limit 1 to +4 | [**Small School (Civic)**](/Tarnholm/ris-wiki/wiki/buildings-academic) |
| public order (law) +1 | [**State Mint (Civic)**](/Tarnholm/ris-wiki/wiki/buildings-centralized_mint) |
| taxable income +10 to +14 | [**State Mint (Civic)**](/Tarnholm/ris-wiki/wiki/buildings-centralized_mint) |
| trade income +1 to +2 | [**State Mint (Civic)**](/Tarnholm/ris-wiki/wiki/buildings-centralized_mint) |

</details>

**2** further effects are granted only where the owner is *not* Iranian.

| Effect | Where |
|---|---|
| public order (law) +2 to +3 | [**Court of Law (Civic)**](/Tarnholm/ris-wiki/wiki/buildings-justice_court) |
| public order (law) +1 to +2 | [**Magnificent Court of Law (Civic)**](/Tarnholm/ris-wiki/wiki/buildings-justice_court) |

## Its own character in the files

| | |
|---|---|
| Portrait set | `eastern` |
| Counted as civilised | yes |
| AI assist threshold | 0 |
| Fort cost | 3,000 |
| Watchtower cost | 1,000 |
| Agents | spy 800, assassin 1,000, diplomat 750, merchant 750, admiral 200 |

16 of the 22 cultures share this `civilised` setting and 7 share this portrait set.

---

<!-- TEAM-NOTES -- everything below this line is kept when the wiki is re-imported -->

## Team notes

*Nothing yet. Click **Edit** above and write below the line -- it will survive the next import.*
