# Eastern Hellenistic

[← all cultures](/Tarnholm/ris-wiki/wiki/cultures) · [all factions](/Tarnholm/ris-wiki/wiki/factions) · [wiki index](/Tarnholm/ris-wiki/wiki/README)

Internal token `e_hellenistic`, localised from `E_HELLENISTIC`. **8** factions · **222** of 1,306 provinces at the campaign start · **51** building levels · **4** units

<details>
<summary>Where these answers come from</summary>

**Who is in a culture** is descr_sm_factions.txt, the only file that assigns one. **What a culture lets you build and raise** is read off export_descr_buildings.txt: the word `culture` appears in no `requires` expression in that file, but the engine's faction list takes a culture token as readily as a faction token, and the 22 culture tokens are exactly the tokens in those lists that are not factions and are not `all`. Negated clauses count — blocking something is an effect. **What its settlements look like** comes from descr_cultures.txt and descr_sm_settlements.txt, which disagree about how far up the ladder some cultures go; both are stated. Where nothing in the mod conditions on a culture, the section says so with the number of clauses that were examined.

</details>

## The factions in it

**8** of the 239 factions in descr_sm_factions.txt are Eastern Hellenistic. Between them they hold **222** of the 1,306 settlements the campaign file places — **17.0%** of the map at turn 0. 3 of them cannot be played and are documented together on [factions you cannot play](/Tarnholm/ris-wiki/wiki/factions-non-playable).

| Faction | Provinces at the start | Default belief |
|---|---:|---|
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/symbols/seleucid.png" alt="" width="24" height="24" style="vertical-align:middle"> [Seleucid Empire](/Tarnholm/ris-wiki/wiki/factions-seleucid) | 115 | <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/macedonian.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [**Macedonian**](/Tarnholm/ris-wiki/wiki/religions-macedonian) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/symbols/ptolemaic.png" alt="" width="24" height="24" style="vertical-align:middle"> [Ptolemaic Empire](/Tarnholm/ris-wiki/wiki/factions-ptolemaic) | 84 | <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/macedonian.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [**Macedonian**](/Tarnholm/ris-wiki/wiki/religions-macedonian) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/symbols/bactria.png" alt="" width="24" height="24" style="vertical-align:middle"> [Bactria](/Tarnholm/ris-wiki/wiki/factions-bactria) | 12 | <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/greco_bactrian.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [**Greco-Bactrian**](/Tarnholm/ris-wiki/wiki/religions-greco_bactrian) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/symbols/cyrene.png" alt="" width="24" height="24" style="vertical-align:middle"> [Cyrene](/Tarnholm/ris-wiki/wiki/factions-cyrene) | 7 | <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/macedonian.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [**Macedonian**](/Tarnholm/ris-wiki/wiki/religions-macedonian) |
| [Seleucid Dynasts](/Tarnholm/ris-wiki/wiki/factions-non-playable) | 4 | <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/macedonian.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [**Macedonian**](/Tarnholm/ris-wiki/wiki/religions-macedonian) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/symbols/hasmonean.png" alt="" width="24" height="24" style="vertical-align:middle"> [Hasmonean Kingdom](/Tarnholm/ris-wiki/wiki/factions-hasmonean) | — | <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/judaean.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [**Judaean**](/Tarnholm/ris-wiki/wiki/religions-judaean) |
| [Ptolemaic Dynasts](/Tarnholm/ris-wiki/wiki/factions-non-playable) | — | <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/macedonian.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [**Macedonian**](/Tarnholm/ris-wiki/wiki/religions-macedonian) |
| [Seleucid Satraps](/Tarnholm/ris-wiki/wiki/factions-non-playable) | — | <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/macedonian.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [**Macedonian**](/Tarnholm/ris-wiki/wiki/religions-macedonian) |

## What its factions believe

descr_sm_factions.txt gives every faction a `default religion`. The 8 Eastern Hellenistic factions spread across **3** of them. Culture and belief are separate axes in RIS: a culture does not fix a belief.

| Belief | Factions | Who |
|---|---:|---|
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/macedonian.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [**Macedonian**](/Tarnholm/ris-wiki/wiki/religions-macedonian) | 6 | Seleucid Empire, Ptolemaic Empire, Cyrene, Seleucid Rebels, Ptolemaic Rebels, Seleucid Rebels |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/greco_bactrian.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [**Greco-Bactrian**](/Tarnholm/ris-wiki/wiki/religions-greco_bactrian) | 1 | Bactria |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/judaean.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [**Judaean**](/Tarnholm/ris-wiki/wiki/religions-judaean) | 1 | Hasmonean Kingdom |

## What its settlements look like

**descr_sm_settlements.txt declares no block for this culture at all.** That file is where a culture gets its strategy-map buildings, its walls and its settlement card, and only **8** of the 22 cultures have one — `roman`, `barbarian`, `carthaginian`, `greek`, `egyptian`, `eastern`, `scythian`, `illyrian`. What this culture's settlements are drawn with instead is **not determined** from the mod files.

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
|  | [**Academy (Civic)**](/Tarnholm/ris-wiki/wiki/buildings-academic) | [Academies](/Tarnholm/ris-wiki/wiki/buildings-academic) |
|  | [**Acropolis of Athens**](/Tarnholm/ris-wiki/wiki/buildings-temples_unique) | [Unique Buildings](/Tarnholm/ris-wiki/wiki/buildings-temples_unique) |
|  | [**Capitoline Temple of Jupiter Optimus Maximus**](/Tarnholm/ris-wiki/wiki/buildings-temples_unique) | [Unique Buildings](/Tarnholm/ris-wiki/wiki/buildings-temples_unique) |
|  | [**Court of Law (Civic)**](/Tarnholm/ris-wiki/wiki/buildings-justice_court) | [Justice System](/Tarnholm/ris-wiki/wiki/buildings-justice_court) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/e_hellenistic__dockyard.png" alt="" width="32"> | [**Dockyard**](/Tarnholm/ris-wiki/wiki/buildings-port_buildings) | [Ports](/Tarnholm/ris-wiki/wiki/buildings-port_buildings) |
|  | [**Epic Stone Wall**](/Tarnholm/ris-wiki/wiki/buildings-defenses) | [Walls](/Tarnholm/ris-wiki/wiki/buildings-defenses) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/e_hellenistic__market.png" alt="" width="32"> | [**Extensive Sulphur Mine (Industry)**](/Tarnholm/ris-wiki/wiki/buildings-sulphur_industry) | [Sulphur Industry](/Tarnholm/ris-wiki/wiki/buildings-sulphur_industry) |
|  | [**Fine Glassware Artisans (Urban)**](/Tarnholm/ris-wiki/wiki/buildings-glass_production) | [Glass Industry](/Tarnholm/ris-wiki/wiki/buildings-glass_production) |
|  | [**Garum Factory (Urban)**](/Tarnholm/ris-wiki/wiki/buildings-salted_fish) | [Fish Salting Industry](/Tarnholm/ris-wiki/wiki/buildings-salted_fish) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/roman__glass_production_3.png" alt="" width="32"> | [**Glassware Workshop (Urban)**](/Tarnholm/ris-wiki/wiki/buildings-glass_production) | [Glass Industry](/Tarnholm/ris-wiki/wiki/buildings-glass_production) |
|  | [**Great Academy (Civic)**](/Tarnholm/ris-wiki/wiki/buildings-academic) | [Academies](/Tarnholm/ris-wiki/wiki/buildings-academic) |
|  | [**Great Forum**](/Tarnholm/ris-wiki/wiki/buildings-market) | [Traders](/Tarnholm/ris-wiki/wiki/buildings-market) |
|  | [**Great Mint (Civic)**](/Tarnholm/ris-wiki/wiki/buildings-centralized_mint) | [Centralized Mint](/Tarnholm/ris-wiki/wiki/buildings-centralized_mint) |
|  | [**Great Theatre (Leisure)**](/Tarnholm/ris-wiki/wiki/buildings-theatres) | [Theatre & Music](/Tarnholm/ris-wiki/wiki/buildings-theatres) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/greek__great_treasury.png" alt="" width="32"> | [**Great Treasury**](/Tarnholm/ris-wiki/wiki/buildings-capital_treasury) | [Capital Treasury](/Tarnholm/ris-wiki/wiki/buildings-capital_treasury) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/greek__highways.png" alt="" width="32"> | [**Highways**](/Tarnholm/ris-wiki/wiki/buildings-hinterland_roads) | [Roads](/Tarnholm/ris-wiki/wiki/buildings-hinterland_roads) |
|  | [**Hippodrome (Leisure)**](/Tarnholm/ris-wiki/wiki/buildings-racing_stadium) | [Racing & Athletics](/Tarnholm/ris-wiki/wiki/buildings-racing_stadium) |
|  | [**Huge Hippodrome (Leisure)**](/Tarnholm/ris-wiki/wiki/buildings-racing_stadium) | [Racing & Athletics](/Tarnholm/ris-wiki/wiki/buildings-racing_stadium) |
|  | [**Imperial Treasury**](/Tarnholm/ris-wiki/wiki/buildings-capital_treasury) | [Capital Treasury](/Tarnholm/ris-wiki/wiki/buildings-capital_treasury) |
|  | [**Karahunj**](/Tarnholm/ris-wiki/wiki/buildings-temples_unique) | [Unique Buildings](/Tarnholm/ris-wiki/wiki/buildings-temples_unique) |
|  | [**Kogaionon**](/Tarnholm/ris-wiki/wiki/buildings-temples_unique) | [Unique Buildings](/Tarnholm/ris-wiki/wiki/buildings-temples_unique) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/e_hellenistic__great_forum.png" alt="" width="32"> | [**Large Forum**](/Tarnholm/ris-wiki/wiki/buildings-market) | [Traders](/Tarnholm/ris-wiki/wiki/buildings-market) |
|  | [**Large Stone Wall**](/Tarnholm/ris-wiki/wiki/buildings-defenses) | [Walls](/Tarnholm/ris-wiki/wiki/buildings-defenses) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/e_hellenistic__academy.png" alt="" width="32"> | [**Local Mint (Civic)**](/Tarnholm/ris-wiki/wiki/buildings-autonomous_mint) | [Local Mint](/Tarnholm/ris-wiki/wiki/buildings-autonomous_mint) |
|  | [**Magnificent Court of Law (Civic)**](/Tarnholm/ris-wiki/wiki/buildings-justice_court) | [Justice System](/Tarnholm/ris-wiki/wiki/buildings-justice_court) |
|  | [**Marble Exports (Industry)**](/Tarnholm/ris-wiki/wiki/buildings-marble_production) | [Marble Extraction](/Tarnholm/ris-wiki/wiki/buildings-marble_production) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/roman__marble_2.png" alt="" width="32"> | [**Marble Quarry (Industry)**](/Tarnholm/ris-wiki/wiki/buildings-marble_production) | [Marble Extraction](/Tarnholm/ris-wiki/wiki/buildings-marble_production) |
|  | [**Murex Snail Collectors (Industry)**](/Tarnholm/ris-wiki/wiki/buildings-purple_dye_production) | [Purple Dye Industry](/Tarnholm/ris-wiki/wiki/buildings-purple_dye_production) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/roman__awesome_temple.png" alt="" width="32"> | [**Paradise of Daphne**](/Tarnholm/ris-wiki/wiki/buildings-temples_unique) | [Unique Buildings](/Tarnholm/ris-wiki/wiki/buildings-temples_unique) |
|  | [**Parchment Exports (Urban)**](/Tarnholm/ris-wiki/wiki/buildings-hides_industry) | [Hides Industry](/Tarnholm/ris-wiki/wiki/buildings-hides_industry) |
|  | [**Parchment Maker (Urban)**](/Tarnholm/ris-wiki/wiki/buildings-hides_industry) | [Hides Industry](/Tarnholm/ris-wiki/wiki/buildings-hides_industry) |
|  | [**Persepolis**](/Tarnholm/ris-wiki/wiki/buildings-temples_unique) | [Unique Buildings](/Tarnholm/ris-wiki/wiki/buildings-temples_unique) |
|  | [**Pillars of Herakles**](/Tarnholm/ris-wiki/wiki/buildings-temples_unique) | [Unique Buildings](/Tarnholm/ris-wiki/wiki/buildings-temples_unique) |
|  | [**Purple Dye Exports (Industry)**](/Tarnholm/ris-wiki/wiki/buildings-purple_dye_production) | [Purple Dye Industry](/Tarnholm/ris-wiki/wiki/buildings-purple_dye_production) |
|  | [**Purple Dye Factory (Industry)**](/Tarnholm/ris-wiki/wiki/buildings-purple_dye_production) | [Purple Dye Industry](/Tarnholm/ris-wiki/wiki/buildings-purple_dye_production) |
|  | [**Purple Dye Works (Industry)**](/Tarnholm/ris-wiki/wiki/buildings-purple_dye_production) | [Purple Dye Industry](/Tarnholm/ris-wiki/wiki/buildings-purple_dye_production) |
|  | [**Sanctuary of Asklepios**](/Tarnholm/ris-wiki/wiki/buildings-temples_unique) | [Unique Buildings](/Tarnholm/ris-wiki/wiki/buildings-temples_unique) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/e_hellenistic__academy.png" alt="" width="32"> | [**Small School (Civic)**](/Tarnholm/ris-wiki/wiki/buildings-academic) | [Academies](/Tarnholm/ris-wiki/wiki/buildings-academic) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/greek__treasury.png" alt="" width="32"> | [**Small Treasury**](/Tarnholm/ris-wiki/wiki/buildings-capital_treasury) | [Capital Treasury](/Tarnholm/ris-wiki/wiki/buildings-capital_treasury) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/roman__ludus_magnus.png" alt="" width="32"> | [**State Mint (Civic)**](/Tarnholm/ris-wiki/wiki/buildings-centralized_mint) | [Centralized Mint](/Tarnholm/ris-wiki/wiki/buildings-centralized_mint) |
|  | [**Stonehenge**](/Tarnholm/ris-wiki/wiki/buildings-temples_unique) | [Unique Buildings](/Tarnholm/ris-wiki/wiki/buildings-temples_unique) |
|  | [**Sulphur Fumigant Exports (Industry)**](/Tarnholm/ris-wiki/wiki/buildings-sulphur_industry) | [Sulphur Industry](/Tarnholm/ris-wiki/wiki/buildings-sulphur_industry) |
|  | [**The Carnac Stones**](/Tarnholm/ris-wiki/wiki/buildings-temples_unique) | [Unique Buildings](/Tarnholm/ris-wiki/wiki/buildings-temples_unique) |
|  | [**The Oracle of Amon at Siwa**](/Tarnholm/ris-wiki/wiki/buildings-temples_unique) | [Unique Buildings](/Tarnholm/ris-wiki/wiki/buildings-temples_unique) |
|  | [**The Oracle of Delphi**](/Tarnholm/ris-wiki/wiki/buildings-temples_unique) | [Unique Buildings](/Tarnholm/ris-wiki/wiki/buildings-temples_unique) |
|  | [**The Oracle of Dodona**](/Tarnholm/ris-wiki/wiki/buildings-temples_unique) | [Unique Buildings](/Tarnholm/ris-wiki/wiki/buildings-temples_unique) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/roman__awesome_temple.png" alt="" width="32"> | [**The Second Temple of Yahweh at Jerusalem**](/Tarnholm/ris-wiki/wiki/buildings-temples_unique) | [Unique Buildings](/Tarnholm/ris-wiki/wiki/buildings-temples_unique) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/roman__temple.png" alt="" width="32"> | [**The Temple of Anahita at Ecbatana**](/Tarnholm/ris-wiki/wiki/buildings-temples_unique) | [Unique Buildings](/Tarnholm/ris-wiki/wiki/buildings-temples_unique) |
|  | [**The Tophet of Carthage**](/Tarnholm/ris-wiki/wiki/buildings-temples_unique) | [Unique Buildings](/Tarnholm/ris-wiki/wiki/buildings-temples_unique) |
|  | [**Theatre (Leisure)**](/Tarnholm/ris-wiki/wiki/buildings-theatres) | [Theatre & Music](/Tarnholm/ris-wiki/wiki/buildings-theatres) |
|  | [**Treasury**](/Tarnholm/ris-wiki/wiki/buildings-capital_treasury) | [Capital Treasury](/Tarnholm/ris-wiki/wiki/buildings-capital_treasury) |

</details>

### What it blocks — 0

_No building level in the mod excludes this culture. All 272 level blocks were checked, negated clauses included._

## What it lets you raise

**4** unit types name this culture in a recruitment gate, out of the 749 distinct units the mod's 29,797 `recruit` lines name. These are the ones open to a Eastern Hellenistic faction *because* it is Eastern Hellenistic — a faction's own roster and the regional units it can raise where it holds the right province are on its own page.

| | Unit | Raised at |
|:-:|---|---|
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/cards/psiloi.png" alt="" width="41" height="56"> | [**Akontistai**](/Tarnholm/ris-wiki/wiki/units-psiloi) | [**Region Information Scroll**](/Tarnholm/ris-wiki/wiki/buildings-hinterland_region) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/cards/naval_bireme.png" alt="" width="41" height="56"> | [**Biremes**](/Tarnholm/ris-wiki/wiki/units-naval_bireme) | [**Trade Port**](/Tarnholm/ris-wiki/wiki/buildings-port_buildings), [**Shipwright**](/Tarnholm/ris-wiki/wiki/buildings-port_buildings), [**Dockyard**](/Tarnholm/ris-wiki/wiki/buildings-port_buildings) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/cards/naval_quinquireme.png" alt="" width="41" height="56"> | [**Quinquiremes**](/Tarnholm/ris-wiki/wiki/units-naval_quinquireme) | [**Shipwright**](/Tarnholm/ris-wiki/wiki/buildings-port_buildings), [**Dockyard**](/Tarnholm/ris-wiki/wiki/buildings-port_buildings) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/cards/naval_trireme.png" alt="" width="41" height="56"> | [**Triremes**](/Tarnholm/ris-wiki/wiki/units-naval_trireme) | [**Trade Port**](/Tarnholm/ris-wiki/wiki/buildings-port_buildings), [**Shipwright**](/Tarnholm/ris-wiki/wiki/buildings-port_buildings), [**Dockyard**](/Tarnholm/ris-wiki/wiki/buildings-port_buildings) |

Carrying this culture also **withholds 1** unit type a broader gate would otherwise give: [**Akontistai**](/Tarnholm/ris-wiki/wiki/units-psiloi).

## Numbers keyed on it

**75** numeric effects are granted specifically because a settlement's owner is Eastern Hellenistic.

<details>
<summary>The 75 effects</summary>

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
| public order (happiness) +4 | [**Paradise of Daphne**](/Tarnholm/ris-wiki/wiki/buildings-temples_unique) |
| can recruit diplomat | [**Plato's Academy**](/Tarnholm/ris-wiki/wiki/buildings-academic) |
| diplomat limit 1 to +4 | [**Plato's Academy**](/Tarnholm/ris-wiki/wiki/buildings-academic) |
| can recruit diplomat | [**Small School (Civic)**](/Tarnholm/ris-wiki/wiki/buildings-academic) |
| diplomat limit 1 to +4 | [**Small School (Civic)**](/Tarnholm/ris-wiki/wiki/buildings-academic) |
| public order (law) +1 | [**State Mint (Civic)**](/Tarnholm/ris-wiki/wiki/buildings-centralized_mint) |
| taxable income +10 to +14 | [**State Mint (Civic)**](/Tarnholm/ris-wiki/wiki/buildings-centralized_mint) |
| trade income +1 to +2 | [**State Mint (Civic)**](/Tarnholm/ris-wiki/wiki/buildings-centralized_mint) |
| public order (happiness) +6 | [**Theatre (Leisure)**](/Tarnholm/ris-wiki/wiki/buildings-theatres) |

</details>

**5** further effects are granted only where the owner is *not* Eastern Hellenistic.

| Effect | Where |
|---|---|
| public order (law) +2 to +3 | [**Court of Law (Civic)**](/Tarnholm/ris-wiki/wiki/buildings-justice_court) |
| public order (happiness) +4 | [**Great Theatre (Leisure)**](/Tarnholm/ris-wiki/wiki/buildings-theatres) |
| public order (law) +1 to +2 | [**Magnificent Court of Law (Civic)**](/Tarnholm/ris-wiki/wiki/buildings-justice_court) |
| public order (happiness) +2 | [**Paradise of Daphne**](/Tarnholm/ris-wiki/wiki/buildings-temples_unique) |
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

<!-- TEAM-NOTES -- everything below this line is kept when the wiki is re-imported -->
