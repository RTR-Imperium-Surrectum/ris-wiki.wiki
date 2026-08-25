# Thracian

[← all cultures](/Tarnholm/ris-wiki/wiki/cultures) · [all factions](/Tarnholm/ris-wiki/wiki/factions) · [wiki index](/Tarnholm/ris-wiki/wiki/README)

Internal token `thracian`, localised from `THRACIAN`. **9** factions · **13** of 1,305 provinces at the campaign start · **25** building levels · **3** units

<details>
<summary>Where these answers come from</summary>

**Who is in a culture** is descr_sm_factions.txt, the only file that assigns one. **What a culture lets you build and raise** is read off export_descr_buildings.txt: the word `culture` appears in no `requires` expression in that file, but the engine's faction list takes a culture token as readily as a faction token, and the 22 culture tokens are exactly the tokens in those lists that are not factions and are not `all`. Negated clauses count — blocking something is an effect. **What its settlements look like** comes from descr_cultures.txt and descr_sm_settlements.txt, which disagree about how far up the ladder some cultures go; both are stated. Where nothing in the mod conditions on a culture, the section says so with the number of clauses that were examined.

</details>

## The factions in it

**9** of the 239 factions in descr_sm_factions.txt are Thracian. Between them they hold **13** of the 1,305 settlements the campaign file places — **1.0%** of the map at turn 0.

| Faction | Provinces at the start | Default belief |
|---|---:|---|
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/symbols/bithynia.png" alt="" width="24" height="24" style="vertical-align:middle"> [Bithynia](/Tarnholm/ris-wiki/wiki/factions-bithynia) | 2 | <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/bithynian.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [**Bithynian**](/Tarnholm/ris-wiki/wiki/religions-bithynian) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/symbols/odrysians.png" alt="" width="24" height="24" style="vertical-align:middle"> [Odrysian Kingdom](/Tarnholm/ris-wiki/wiki/factions-odrysians) | 2 | <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/thracian.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [**Thracian**](/Tarnholm/ris-wiki/wiki/religions-thracian) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/symbols/paeonia.png" alt="" width="24" height="24" style="vertical-align:middle"> [Paeonia](/Tarnholm/ris-wiki/wiki/factions-paeonia) | 2 | <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/paeonian.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [**Paeonian**](/Tarnholm/ris-wiki/wiki/religions-paeonian) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/symbols/triballi.png" alt="" width="24" height="24" style="vertical-align:middle"> [Triballi](/Tarnholm/ris-wiki/wiki/factions-triballi) | 2 | <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/triballian.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [**Triballian**](/Tarnholm/ris-wiki/wiki/religions-triballian) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/symbols/asti.png" alt="" width="24" height="24" style="vertical-align:middle"> [Asti](/Tarnholm/ris-wiki/wiki/factions-asti) | 1 | <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/thracian.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [**Thracian**](/Tarnholm/ris-wiki/wiki/religions-thracian) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/symbols/bessi.png" alt="" width="24" height="24" style="vertical-align:middle"> [Bessi](/Tarnholm/ris-wiki/wiki/factions-bessi) | 1 | <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/thracian.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [**Thracian**](/Tarnholm/ris-wiki/wiki/religions-thracian) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/symbols/cabyle.png" alt="" width="24" height="24" style="vertical-align:middle"> [Cabyle](/Tarnholm/ris-wiki/wiki/factions-cabyle) | 1 | <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/thracian.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [**Thracian**](/Tarnholm/ris-wiki/wiki/religions-thracian) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/symbols/dentheletae.png" alt="" width="24" height="24" style="vertical-align:middle"> [Dentheletae](/Tarnholm/ris-wiki/wiki/factions-dentheletae) | 1 | <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/thracian.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [**Thracian**](/Tarnholm/ris-wiki/wiki/religions-thracian) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/symbols/maedi.png" alt="" width="24" height="24" style="vertical-align:middle"> [Maedi](/Tarnholm/ris-wiki/wiki/factions-maedi) | 1 | <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/thracian.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [**Thracian**](/Tarnholm/ris-wiki/wiki/religions-thracian) |

## What its factions believe

descr_sm_factions.txt gives every faction a `default religion`. The 9 Thracian factions spread across **4** of them. Culture and belief are separate axes in RIS: a culture does not fix a belief.

| Belief | Factions | Who |
|---|---:|---|
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/thracian.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [**Thracian**](/Tarnholm/ris-wiki/wiki/religions-thracian) | 6 | Odrysian Kingdom, Asti, Bessi, Cabyle, Dentheletae, Maedi |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/bithynian.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [**Bithynian**](/Tarnholm/ris-wiki/wiki/religions-bithynian) | 1 | Bithynia |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/paeonian.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [**Paeonian**](/Tarnholm/ris-wiki/wiki/religions-paeonian) | 1 | Paeonia |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/triballian.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [**Triballian**](/Tarnholm/ris-wiki/wiki/religions-triballian) | 1 | Triballi |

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

### Other building levels — 25

<details>
<summary>The 25 levels</summary>

| | Level | Chain |
|:-:|---|---|
|  | [**Acropolis of Athens**](/Tarnholm/ris-wiki/wiki/buildings-temples_unique) | [temples unique](/Tarnholm/ris-wiki/wiki/buildings-temples_unique) |
|  | [**Capitoline Temple of Jupiter Optimus Maximus**](/Tarnholm/ris-wiki/wiki/buildings-temples_unique) | [temples unique](/Tarnholm/ris-wiki/wiki/buildings-temples_unique) |
|  | [**Feasting Hall (Leisure)**](/Tarnholm/ris-wiki/wiki/buildings-taverns) | [taverns](/Tarnholm/ris-wiki/wiki/buildings-taverns) |
|  | [**Great Mint (Civic)**](/Tarnholm/ris-wiki/wiki/buildings-centralized_mint) | [centralized mint](/Tarnholm/ris-wiki/wiki/buildings-centralized_mint) |
|  | [**Great Treasury**](/Tarnholm/ris-wiki/wiki/buildings-capital_treasury) | [capital treasury](/Tarnholm/ris-wiki/wiki/buildings-capital_treasury) |
|  | [**Imperial Treasury**](/Tarnholm/ris-wiki/wiki/buildings-capital_treasury) | [capital treasury](/Tarnholm/ris-wiki/wiki/buildings-capital_treasury) |
|  | [**Karahunj**](/Tarnholm/ris-wiki/wiki/buildings-temples_unique) | [temples unique](/Tarnholm/ris-wiki/wiki/buildings-temples_unique) |
|  | [**Kogaionon**](/Tarnholm/ris-wiki/wiki/buildings-temples_unique) | [temples unique](/Tarnholm/ris-wiki/wiki/buildings-temples_unique) |
|  | [**Local Mint (Civic)**](/Tarnholm/ris-wiki/wiki/buildings-autonomous_mint) | [autonomous mint](/Tarnholm/ris-wiki/wiki/buildings-autonomous_mint) |
|  | [**Paradise of Daphne**](/Tarnholm/ris-wiki/wiki/buildings-temples_unique) | [temples unique](/Tarnholm/ris-wiki/wiki/buildings-temples_unique) |
|  | [**Persepolis**](/Tarnholm/ris-wiki/wiki/buildings-temples_unique) | [temples unique](/Tarnholm/ris-wiki/wiki/buildings-temples_unique) |
|  | [**Pillars of Herakles**](/Tarnholm/ris-wiki/wiki/buildings-temples_unique) | [temples unique](/Tarnholm/ris-wiki/wiki/buildings-temples_unique) |
|  | [**Sanctuary of Asklepios**](/Tarnholm/ris-wiki/wiki/buildings-temples_unique) | [temples unique](/Tarnholm/ris-wiki/wiki/buildings-temples_unique) |
|  | [**Small Treasury**](/Tarnholm/ris-wiki/wiki/buildings-capital_treasury) | [capital treasury](/Tarnholm/ris-wiki/wiki/buildings-capital_treasury) |
|  | [**State Mint (Civic)**](/Tarnholm/ris-wiki/wiki/buildings-centralized_mint) | [centralized mint](/Tarnholm/ris-wiki/wiki/buildings-centralized_mint) |
|  | [**Stonehenge**](/Tarnholm/ris-wiki/wiki/buildings-temples_unique) | [temples unique](/Tarnholm/ris-wiki/wiki/buildings-temples_unique) |
|  | [**Tavern (Leisure)**](/Tarnholm/ris-wiki/wiki/buildings-taverns) | [taverns](/Tarnholm/ris-wiki/wiki/buildings-taverns) |
|  | [**The Carnac Stones**](/Tarnholm/ris-wiki/wiki/buildings-temples_unique) | [temples unique](/Tarnholm/ris-wiki/wiki/buildings-temples_unique) |
|  | [**The Oracle of Amon at Siwa**](/Tarnholm/ris-wiki/wiki/buildings-temples_unique) | [temples unique](/Tarnholm/ris-wiki/wiki/buildings-temples_unique) |
|  | [**The Oracle of Delphi**](/Tarnholm/ris-wiki/wiki/buildings-temples_unique) | [temples unique](/Tarnholm/ris-wiki/wiki/buildings-temples_unique) |
|  | [**The Oracle of Dodona**](/Tarnholm/ris-wiki/wiki/buildings-temples_unique) | [temples unique](/Tarnholm/ris-wiki/wiki/buildings-temples_unique) |
|  | [**The Second Temple of Yahweh at Jerusalem**](/Tarnholm/ris-wiki/wiki/buildings-temples_unique) | [temples unique](/Tarnholm/ris-wiki/wiki/buildings-temples_unique) |
|  | [**The Temple of Anahita at Ecbatana**](/Tarnholm/ris-wiki/wiki/buildings-temples_unique) | [temples unique](/Tarnholm/ris-wiki/wiki/buildings-temples_unique) |
|  | [**The Tophet of Carthage**](/Tarnholm/ris-wiki/wiki/buildings-temples_unique) | [temples unique](/Tarnholm/ris-wiki/wiki/buildings-temples_unique) |
|  | [**Treasury**](/Tarnholm/ris-wiki/wiki/buildings-capital_treasury) | [capital treasury](/Tarnholm/ris-wiki/wiki/buildings-capital_treasury) |

</details>

### What it blocks — 3

**3** building levels are written so that being Thracian rules them out: [**Aqueduct (Sanitation)**](/Tarnholm/ris-wiki/wiki/buildings-health), [**Healing Sanctuary (Healing)**](/Tarnholm/ris-wiki/wiki/buildings-hospitals), [**Public Baths (Sanitation)**](/Tarnholm/ris-wiki/wiki/buildings-health).

## What it lets you raise

**3** unit types name this culture in a recruitment gate, out of the 743 distinct units the mod's 29,894 `recruit` lines name. These are the ones open to a Thracian faction *because* it is Thracian — a faction's own roster and the regional units it can raise where it holds the right province are on its own page.

| | Unit | Raised at |
|:-:|---|---|
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/cards/naval_bireme.png" alt="" width="41" height="56"> | [**Biremes**](/Tarnholm/ris-wiki/wiki/units-naval_bireme) | [**Trade Port**](/Tarnholm/ris-wiki/wiki/buildings-port_buildings), [**Shipwright**](/Tarnholm/ris-wiki/wiki/buildings-port_buildings), [**Dockyard**](/Tarnholm/ris-wiki/wiki/buildings-port_buildings) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/cards/naval_quinquireme.png" alt="" width="41" height="56"> | [**Quinquiremes**](/Tarnholm/ris-wiki/wiki/units-naval_quinquireme) | [**Shipwright**](/Tarnholm/ris-wiki/wiki/buildings-port_buildings), [**Dockyard**](/Tarnholm/ris-wiki/wiki/buildings-port_buildings) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/cards/naval_trireme.png" alt="" width="41" height="56"> | [**Triremes**](/Tarnholm/ris-wiki/wiki/units-naval_trireme) | [**Trade Port**](/Tarnholm/ris-wiki/wiki/buildings-port_buildings), [**Shipwright**](/Tarnholm/ris-wiki/wiki/buildings-port_buildings), [**Dockyard**](/Tarnholm/ris-wiki/wiki/buildings-port_buildings) |



## Numbers keyed on it

**13** numeric effects are granted specifically because a settlement's owner is Thracian.

<details>
<summary>The 13 effects</summary>

| Effect | Where |
|---|---|
| public order (law) +1 to +2 | [**Great Mint (Civic)**](/Tarnholm/ris-wiki/wiki/buildings-centralized_mint) |
| taxable income +14 to +20 | [**Great Mint (Civic)**](/Tarnholm/ris-wiki/wiki/buildings-centralized_mint) |
| trade income +2 to +3 | [**Great Mint (Civic)**](/Tarnholm/ris-wiki/wiki/buildings-centralized_mint) |
| public order (happiness) +4 | [**Local Mint (Civic)**](/Tarnholm/ris-wiki/wiki/buildings-autonomous_mint) |
| public order (law) -1 | [**Local Mint (Civic)**](/Tarnholm/ris-wiki/wiki/buildings-autonomous_mint) |
| taxable income +6 to +10 | [**Local Mint (Civic)**](/Tarnholm/ris-wiki/wiki/buildings-autonomous_mint) |
| trade income +2 to +3 | [**Local Mint (Civic)**](/Tarnholm/ris-wiki/wiki/buildings-autonomous_mint) |
| religious construction cost +5% | [**Lumber Camp (Rural)**](/Tarnholm/ris-wiki/wiki/buildings-timber_industry) |
| religious construction cost +10% | [**Sawmill (Rural)**](/Tarnholm/ris-wiki/wiki/buildings-timber_industry) |
| public order (law) +1 | [**State Mint (Civic)**](/Tarnholm/ris-wiki/wiki/buildings-centralized_mint) |
| taxable income +10 to +14 | [**State Mint (Civic)**](/Tarnholm/ris-wiki/wiki/buildings-centralized_mint) |
| trade income +1 to +2 | [**State Mint (Civic)**](/Tarnholm/ris-wiki/wiki/buildings-centralized_mint) |
| religious construction cost +10% | [**Timber Exports (Rural)**](/Tarnholm/ris-wiki/wiki/buildings-timber_industry) |

</details>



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
