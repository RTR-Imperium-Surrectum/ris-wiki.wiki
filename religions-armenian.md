# <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/armenian.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> Armenian

[← all beliefs](/Tarnholm/ris-wiki/wiki/religions) · [all cultures](/Tarnholm/ris-wiki/wiki/cultures) · [all regions](/Tarnholm/ris-wiki/wiki/regions) · [wiki index](/Tarnholm/ris-wiki/wiki/README)

Internal token `armenian`, in the Armenian group. **19** of 1,311 regions · named as a people in **21** · **9** factions default to it

<details>
<summary>Where these answers come from</summary>

descr_beliefs.txt declares the belief, its pip and its localised name. **Where it is** is the `rel_<belief>_<tier>` tag on a region's tag line in descr_regions.txt — the trailing digit is a 1-4 strength tier and never a percentage. **Who the people are** is that same file's ancestry field, whose shares do sum to 100. **Who follows it** is stated twice, by descr_sm_factions.txt's `default religion` and by export_descr_buildings.txt's `faction_religion_<belief>` alias, and where the two disagree both are shown. **What the mod does with it** is read off export_descr_buildings.txt, with the clauses that GENERATE the belief kept apart from the clauses the belief GATES.

</details>

## Where it is on the map

**19** of the 1,311 regions carry a `rel_armenian_…` tag — **1.4%** of the map. What matters is whether it is the **majority** belief in the settlement or a **minority** one. The file records a finer number behind that, and it is not a percentage — the one place it shows is how much `religious_belief` a building generates, which is the table further down.

| Strength | Regions | Share of its regions |
|---|---:|---:|
| Majority | 11 | 58% |
| Minority | 8 | 42% |

<details>
<summary>Majority — 11 regions</summary>

[Akilisene](/Tarnholm/ris-wiki/wiki/regions-Akilisene) · [Ano Araxes](/Tarnholm/ris-wiki/wiki/regions-Ano_Araxes) · [Ano Euphrates](/Tarnholm/ris-wiki/wiki/regions-Ano_Euphrates) · [Basoropeda](/Tarnholm/ris-wiki/wiki/regions-Basoropeda) · [Boreia Lychnitis](/Tarnholm/ris-wiki/wiki/regions-Boreia_Lychnitis) · [Karanitis](/Tarnholm/ris-wiki/wiki/regions-Karanitis) · [Lychnitis](/Tarnholm/ris-wiki/wiki/regions-Lychnitis) · [Megale Armenia](/Tarnholm/ris-wiki/wiki/regions-Megale_Armenia) · [Mikra Armenia](/Tarnholm/ris-wiki/wiki/regions-Mikra_Armenia) · [Sakasene](/Tarnholm/ris-wiki/wiki/regions-Sakasene) · [Taronitis](/Tarnholm/ris-wiki/wiki/regions-Taronitis)

</details>

<details>
<summary>Minority — 8 regions</summary>

[Gordyene](/Tarnholm/ris-wiki/wiki/regions-Gordyene) · [Hesperos Sophene](/Tarnholm/ris-wiki/wiki/regions-Hesperos_Sophene) · [Kamisene](/Tarnholm/ris-wiki/wiki/regions-Kamisene) · [Kato Kommagene](/Tarnholm/ris-wiki/wiki/regions-Kato_Kommagene) · [Kommagene](/Tarnholm/ris-wiki/wiki/regions-Kommagene) · [Notia Gordyene](/Tarnholm/ris-wiki/wiki/regions-Notia_Gordyene) · [Sophene](/Tarnholm/ris-wiki/wiki/regions-Sophene) · [Syspiritis](/Tarnholm/ris-wiki/wiki/regions-Syspiritis)

</details>

## The people it belongs to

descr_regions.txt names **Armenian** as a people living in **21** regions, 12 of them as the majority. Those shares come from the region's own ancestry field, which sums to 100 — they are a different measurement from the strength tier above and are not comparable with it.

<details>
<summary>Where its people live (21)</summary>

| Region | Share |
|---|---:|
| [Akilisene](/Tarnholm/ris-wiki/wiki/regions-Akilisene) | 100% |
| [Ano Araxes](/Tarnholm/ris-wiki/wiki/regions-Ano_Araxes) | 100% |
| [Ano Euphrates](/Tarnholm/ris-wiki/wiki/regions-Ano_Euphrates) | 100% |
| [Armenian Rebels Region](/Tarnholm/ris-wiki/wiki/regions-Armenian_Rebels_Region) | 100% |
| [Basoropeda](/Tarnholm/ris-wiki/wiki/regions-Basoropeda) | 100% |
| [Karanitis](/Tarnholm/ris-wiki/wiki/regions-Karanitis) | 100% |
| [Lychnitis](/Tarnholm/ris-wiki/wiki/regions-Lychnitis) | 100% |
| [Megale Armenia](/Tarnholm/ris-wiki/wiki/regions-Megale_Armenia) | 100% |
| [Mikra Armenia](/Tarnholm/ris-wiki/wiki/regions-Mikra_Armenia) | 100% |
| [Sakasene](/Tarnholm/ris-wiki/wiki/regions-Sakasene) | 100% |
| [Taronitis](/Tarnholm/ris-wiki/wiki/regions-Taronitis) | 100% |
| [Boreia Lychnitis](/Tarnholm/ris-wiki/wiki/regions-Boreia_Lychnitis) | 60% |
| [Hesperos Sophene](/Tarnholm/ris-wiki/wiki/regions-Hesperos_Sophene) | 30% |
| [Sophene](/Tarnholm/ris-wiki/wiki/regions-Sophene) | 30% |
| [Gordyene](/Tarnholm/ris-wiki/wiki/regions-Gordyene) | 20% |
| [Kato Kommagene](/Tarnholm/ris-wiki/wiki/regions-Kato_Kommagene) | 20% |
| [Kommagene](/Tarnholm/ris-wiki/wiki/regions-Kommagene) | 20% |
| [Notia Gordyene](/Tarnholm/ris-wiki/wiki/regions-Notia_Gordyene) | 20% |
| [Syspiritis](/Tarnholm/ris-wiki/wiki/regions-Syspiritis) | 20% |
| [Kamisene](/Tarnholm/ris-wiki/wiki/regions-Kamisene) | 10% |
| [Melitene](/Tarnholm/ris-wiki/wiki/regions-Melitene) | 5% |

</details>

The two vocabularies do not line up exactly. **2** regions name this people but carry no belief tag for it — [Melitene](/Tarnholm/ris-wiki/wiki/regions-Melitene), [Armenian Rebels Region](/Tarnholm/ris-wiki/wiki/regions-Armenian_Rebels_Region). **0** carry the tag without naming the people. Which of the two the mod means as authoritative is **not determined**; both are shown.

## Who follows it

**9** of the 239 factions in descr_sm_factions.txt carry `"default religion": "armenian"`. Between them they hold **20** of the 1,305 settlements the campaign file places.

| Faction | Culture | Provinces |
|---|---|---:|
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/symbols/armenia.png" alt="" width="24" height="24" style="vertical-align:middle"> [Armenia](/Tarnholm/ris-wiki/wiki/factions-armenia) | [Caucasian](/Tarnholm/ris-wiki/wiki/cultures-eastern) | 5 |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/symbols/sophene.png" alt="" width="24" height="24" style="vertical-align:middle"> [Sophene](/Tarnholm/ris-wiki/wiki/factions-sophene) | [Caucasian](/Tarnholm/ris-wiki/wiki/cultures-eastern) | 4 |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/symbols/armenia_minor.png" alt="" width="24" height="24" style="vertical-align:middle"> [Armenia Minor](/Tarnholm/ris-wiki/wiki/factions-armenia_minor) | [Caucasian](/Tarnholm/ris-wiki/wiki/cultures-eastern) | 3 |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/symbols/albanians.png" alt="" width="24" height="24" style="vertical-align:middle"> [Albanians](/Tarnholm/ris-wiki/wiki/factions-albanians) | [Caucasian](/Tarnholm/ris-wiki/wiki/cultures-eastern) | 2 |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/symbols/colchians.png" alt="" width="24" height="24" style="vertical-align:middle"> [Colchians](/Tarnholm/ris-wiki/wiki/factions-colchians) | [Caucasian](/Tarnholm/ris-wiki/wiki/cultures-eastern) | 2 |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/symbols/iberians.png" alt="" width="24" height="24" style="vertical-align:middle"> [Iberians](/Tarnholm/ris-wiki/wiki/factions-iberians) | [Caucasian](/Tarnholm/ris-wiki/wiki/cultures-eastern) | 2 |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/symbols/heniochi.png" alt="" width="24" height="24" style="vertical-align:middle"> [Heniochi](/Tarnholm/ris-wiki/wiki/factions-heniochi) | [Caucasian](/Tarnholm/ris-wiki/wiki/cultures-eastern) | 1 |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/symbols/mossynoeci.png" alt="" width="24" height="24" style="vertical-align:middle"> [Mossynoeci](/Tarnholm/ris-wiki/wiki/factions-mossynoeci) | [Caucasian](/Tarnholm/ris-wiki/wiki/cultures-eastern) | 1 |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/symbols/commagene.png" alt="" width="24" height="24" style="vertical-align:middle"> [Commagene](/Tarnholm/ris-wiki/wiki/factions-commagene) | [Caucasian](/Tarnholm/ris-wiki/wiki/cultures-eastern) | — |

export_descr_buildings.txt answers the same question separately, with `alias faction_religion_armenian`, and that alias is what the temples and government levels actually test. It names **7** entries.

**The two files disagree, and this page does not resolve it.** [Heniochi](/Tarnholm/ris-wiki/wiki/factions-heniochi), [Mossynoeci](/Tarnholm/ris-wiki/wiki/factions-mossynoeci) declare this as their default religion but are not in the alias, so the buildings file will not treat them as Armenian.

## What builds it

These building levels generate the belief in a region that already carries its tag, and the amount is what the tier decides. This is what the 1-4 tier is *for*.

| Where | 1 | 2 | 3 | majority |
|---|---:|---:|---:|---:|
| [**Dependency**](/Tarnholm/ris-wiki/wiki/buildings-governmenta) | +4 | +8 | +12 | +16 |
| [**Direct Rule**](/Tarnholm/ris-wiki/wiki/buildings-governmentc) | +2 | +4 | +6 | +8 |
| [**Indirect Rule**](/Tarnholm/ris-wiki/wiki/buildings-governmentb) | +4 | +8 | +12 | +16 |
| [**Large Colony**](/Tarnholm/ris-wiki/wiki/buildings-colony) | +10 | +10 | +10 | +10 |
| [**Region Information Scroll**](/Tarnholm/ris-wiki/wiki/buildings-hinterland_region) | +2 | +4 | +6 | +8 |
| [**Small Colony**](/Tarnholm/ris-wiki/wiki/buildings-colony) | +6 | +6 | +6 | +6 |


2 further grants are made only where the belief is **not** already present — that is the conversion path, and it stops once the belief is there.

| Where | What |
|---|---|
| [**Large Colony**](/Tarnholm/ris-wiki/wiki/buildings-colony) | Armenian belief +16 |
| [**Small Colony**](/Tarnholm/ris-wiki/wiki/buildings-colony) | Armenian belief +8 |

### Spread by conversion — 33 lines

Beyond the tier table, **33** further `religious_belief armenian` lines grant it on conditions that are not about the tier — who owns the settlement, what government it has, whether the belief is present at all. These are the conversion and temple rules.

| Where | Lines | Amounts |
|---|---:|---|
| [**Shrine**](/Tarnholm/ris-wiki/wiki/buildings-temples_standard), [**Temple**](/Tarnholm/ris-wiki/wiki/buildings-temples_standard), [**Large Temple**](/Tarnholm/ris-wiki/wiki/buildings-temples_standard), [**Awesome Temple**](/Tarnholm/ris-wiki/wiki/buildings-temples_standard), [**Pantheion**](/Tarnholm/ris-wiki/wiki/buildings-temples_standard) | 11 | +1, +2, +4, +6, +8, +10 |
| [**Small Colony**](/Tarnholm/ris-wiki/wiki/buildings-colony), [**Large Colony**](/Tarnholm/ris-wiki/wiki/buildings-colony) | 6 | +2, +4, +6, +8, +10, +16 |
| [**Racing Course (Leisure)**](/Tarnholm/ris-wiki/wiki/buildings-racing_stadium), [**Stadion (Leisure)**](/Tarnholm/ris-wiki/wiki/buildings-racing_stadium), [**Hippodrome (Leisure)**](/Tarnholm/ris-wiki/wiki/buildings-racing_stadium), [**Huge Hippodrome (Leisure)**](/Tarnholm/ris-wiki/wiki/buildings-racing_stadium) | 4 | +1, +2 |
| [**Town Theatre (Leisure)**](/Tarnholm/ris-wiki/wiki/buildings-theatres), [**Odeon (Leisure)**](/Tarnholm/ris-wiki/wiki/buildings-theatres), [**Theatre (Leisure)**](/Tarnholm/ris-wiki/wiki/buildings-theatres), [**Great Theatre (Leisure)**](/Tarnholm/ris-wiki/wiki/buildings-theatres) | 4 | +2, +5, +7, +9 |
| [**Small School (Civic)**](/Tarnholm/ris-wiki/wiki/buildings-academic), [**Academy (Civic)**](/Tarnholm/ris-wiki/wiki/buildings-academic), [**Great Academy (Civic)**](/Tarnholm/ris-wiki/wiki/buildings-academic) | 3 | +1, +2, +3 |
| [**Court of Law (Civic)**](/Tarnholm/ris-wiki/wiki/buildings-justice_court), [**Magnificent Court of Law (Civic)**](/Tarnholm/ris-wiki/wiki/buildings-justice_court) | 2 | +1, +2 |
| [**Amber Exports (Urban)**](/Tarnholm/ris-wiki/wiki/buildings-amber_trader) | 1 | +2 |
| [**Homeland**](/Tarnholm/ris-wiki/wiki/buildings-governmentd) | 1 | +16 |
| [**Region Information Scroll**](/Tarnholm/ris-wiki/wiki/buildings-hinterland_region) | 1 | +16 |

## What it gates

_**Nothing.** No building level and no recruitment line in the mod is conditioned on a belief:
all 273 building level blocks and all 29,894 `recruit` lines were checked against every
`rel_<belief>_<tier>` token, and **0** levels and **0** recruit lines came back. A belief is a
number a settlement carries, not a key that opens anything._

## Unrest and identity

| | |
|---|---|
| Group | Armenian (`armenian`) |
| Character trait | `BeingArmenian` |
| Unrest against its own group | **0** |
| Unrest against other groups | **0** |
| Hidden at zero presence | yes |
| Unrest message | “Armenian culture is causing unrest in this settlement” |

Every one of the 53 beliefs RIS declares sets both multipliers to **0**. No belief in this mod creates unrest against another, whether they share a group or not — the religious tension of the base game is switched off across the board, and what the belief system is used for instead is the numbers above.

## Its group

The **Armenian** group (`armenian`) holds this belief alone — no other belief in descr_beliefs.txt names it.

---

<!-- TEAM-NOTES -- everything below this line is kept when the wiki is re-imported -->

## Team notes

*Nothing yet. Click **Edit** above and write below the line -- it will survive the next import.*
