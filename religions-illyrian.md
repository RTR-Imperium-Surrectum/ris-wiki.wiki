# <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/illyrian.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> Illyrian

[← all beliefs](/Tarnholm/ris-wiki/wiki/religions) · [all cultures](/Tarnholm/ris-wiki/wiki/cultures) · [all regions](/Tarnholm/ris-wiki/wiki/regions) · [wiki index](/Tarnholm/ris-wiki/wiki/README)

Internal token `illyrian`, in the Illyrian group. **21** of 1,311 regions · named as a people in **25** · **3** factions default to it

<details>
<summary>Where these answers come from</summary>

descr_beliefs.txt declares the belief, its pip and its localised name. **Where it is** is the `rel_<belief>_<tier>` tag on a region's tag line in descr_regions.txt — the trailing digit is a 1-4 strength tier and never a percentage. **Who the people are** is that same file's ancestry field, whose shares do sum to 100. **Who follows it** is stated twice, by descr_sm_factions.txt's `default religion` and by export_descr_buildings.txt's `faction_religion_<belief>` alias, and where the two disagree both are shown. **What the mod does with it** is read off export_descr_buildings.txt, with the clauses that GENERATE the belief kept apart from the clauses the belief GATES.

</details>

## Where it is on the map

**21** of the 1,311 regions carry a `rel_illyrian_…` tag — **1.6%** of the map. What matters is whether it is the **majority** belief in the settlement or a **minority** one. The file records a finer number behind that, and it is not a percentage — the one place it shows is how much `religious_belief` a building generates, which is the table further down.

| Strength | Regions | Share of its regions |
|---|---:|---:|
| Majority | 16 | 76% |
| Minority | 5 | 24% |

<details>
<summary>Majority — 16 regions</summary>

[Ardiaia](/Tarnholm/ris-wiki/wiki/regions-Ardiaia) · [Atintania](/Tarnholm/ris-wiki/wiki/regions-Atintania) · [Basilike Dassaretia](/Tarnholm/ris-wiki/wiki/regions-Basilike_Dassaretia) · [Boreia Labeataia](/Tarnholm/ris-wiki/wiki/regions-Boreios_Labeataia) · [Byllionia-Amantia](/Tarnholm/ris-wiki/wiki/regions-Byllionia-Amantia) · [Daorsia](/Tarnholm/ris-wiki/wiki/regions-Daorsia) · [Dassaretia](/Tarnholm/ris-wiki/wiki/regions-Dassaretia) · [Illyria](/Tarnholm/ris-wiki/wiki/regions-Illyria) · [Kaouia](/Tarnholm/ris-wiki/wiki/regions-Kaouia) · [Labeataia](/Tarnholm/ris-wiki/wiki/regions-Labeataia) · [Narensia](/Tarnholm/ris-wiki/wiki/regions-Narensia) · [Olkinia](/Tarnholm/ris-wiki/wiki/regions-Olkinia) · [Orestike Dassaretia](/Tarnholm/ris-wiki/wiki/regions-Orestike_Dassaretia) · [Parthinia](/Tarnholm/ris-wiki/wiki/regions-Parthinia) · [Penestia](/Tarnholm/ris-wiki/wiki/regions-Penestia) · [Taulantia](/Tarnholm/ris-wiki/wiki/regions-Taulantia)

</details>

<details>
<summary>Minority — 5 regions</summary>

[Akrokeraunia](/Tarnholm/ris-wiki/wiki/regions-Akrokeraunia) · [Calabria](/Tarnholm/ris-wiki/wiki/regions-Calabria) · [Daunia](/Tarnholm/ris-wiki/wiki/regions-Daunia) · [Epidamnia](/Tarnholm/ris-wiki/wiki/regions-Epidamnia) · [Peucetia](/Tarnholm/ris-wiki/wiki/regions-Peucetia)

</details>

## The people it belongs to

descr_regions.txt names **Illyrian** as a people living in **25** regions, 16 of them as the majority. Those shares come from the region's own ancestry field, which sums to 100 — they are a different measurement from the strength tier above and are not comparable with it.

<details>
<summary>Where its people live (25)</summary>

| Region | Share |
|---|---:|
| [Basilike Dassaretia](/Tarnholm/ris-wiki/wiki/regions-Basilike_Dassaretia) | 100% |
| [Boreia Labeataia](/Tarnholm/ris-wiki/wiki/regions-Boreios_Labeataia) | 100% |
| [Byllionia-Amantia](/Tarnholm/ris-wiki/wiki/regions-Byllionia-Amantia) | 100% |
| [Daorsia](/Tarnholm/ris-wiki/wiki/regions-Daorsia) | 100% |
| [Kaouia](/Tarnholm/ris-wiki/wiki/regions-Kaouia) | 100% |
| [Narensia](/Tarnholm/ris-wiki/wiki/regions-Narensia) | 100% |
| [Olkinia](/Tarnholm/ris-wiki/wiki/regions-Olkinia) | 100% |
| [Orestike Dassaretia](/Tarnholm/ris-wiki/wiki/regions-Orestike_Dassaretia) | 100% |
| [Parthinia](/Tarnholm/ris-wiki/wiki/regions-Parthinia) | 100% |
| [Penestia](/Tarnholm/ris-wiki/wiki/regions-Penestia) | 100% |
| [Taulantia](/Tarnholm/ris-wiki/wiki/regions-Taulantia) | 100% |
| [Dassaretia](/Tarnholm/ris-wiki/wiki/regions-Dassaretia) | 80% |
| [Illyria](/Tarnholm/ris-wiki/wiki/regions-Illyria) | 80% |
| [Ardiaia](/Tarnholm/ris-wiki/wiki/regions-Ardiaia) | 70% |
| [Labeataia](/Tarnholm/ris-wiki/wiki/regions-Labeataia) | 70% |
| [Atintania](/Tarnholm/ris-wiki/wiki/regions-Atintania) | 60% |
| [Akrokeraunia](/Tarnholm/ris-wiki/wiki/regions-Akrokeraunia) | 40% |
| [Peucetia](/Tarnholm/ris-wiki/wiki/regions-Peucetia) | 30% |
| [Calabria](/Tarnholm/ris-wiki/wiki/regions-Calabria) | 25% |
| [Daunia](/Tarnholm/ris-wiki/wiki/regions-Daunia) | 25% |
| [Epidamnia](/Tarnholm/ris-wiki/wiki/regions-Epidamnia) | 20% |
| [Gylakeia](/Tarnholm/ris-wiki/wiki/regions-Gylakeia) | 10% |
| [Attike](/Tarnholm/ris-wiki/wiki/regions-Attike) | 5% |
| [Korinthia](/Tarnholm/ris-wiki/wiki/regions-Korinthia) | 5% |
| [Peiraieus](/Tarnholm/ris-wiki/wiki/regions-Peiraieus) | 5% |

</details>

The two vocabularies do not line up exactly. **4** regions name this people but carry no belief tag for it — [Gylakeia](/Tarnholm/ris-wiki/wiki/regions-Gylakeia), [Attike](/Tarnholm/ris-wiki/wiki/regions-Attike), [Korinthia](/Tarnholm/ris-wiki/wiki/regions-Korinthia), [Peiraieus](/Tarnholm/ris-wiki/wiki/regions-Peiraieus). **0** carry the tag without naming the people. Which of the two the mod means as authoritative is **not determined**; both are shown.

## Who follows it

**3** of the 239 factions in descr_sm_factions.txt carry `"default religion": "illyrian"`. Between them they hold **9** of the 1,305 settlements the campaign file places.

| Faction | Culture | Provinces |
|---|---|---:|
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/symbols/illyrian_kingdom.png" alt="" width="24" height="24" style="vertical-align:middle"> [Illyrian Kingdom](/Tarnholm/ris-wiki/wiki/factions-illyrian_kingdom) | [Illyrian](/Tarnholm/ris-wiki/wiki/cultures-illyrian) | 5 |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/symbols/ardiaei.png" alt="" width="24" height="24" style="vertical-align:middle"> [Ardiaei](/Tarnholm/ris-wiki/wiki/factions-ardiaei) | [Illyrian](/Tarnholm/ris-wiki/wiki/cultures-illyrian) | 2 |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/symbols/labeatae.png" alt="" width="24" height="24" style="vertical-align:middle"> [Labeatae](/Tarnholm/ris-wiki/wiki/factions-labeatae) | [Illyrian](/Tarnholm/ris-wiki/wiki/cultures-illyrian) | 2 |

export_descr_buildings.txt answers the same question separately, with `alias faction_religion_illyrian`, and that alias is what the temples and government levels actually test. It names **3** entries.

The two agree exactly on who follows this belief.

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
| [**Large Colony**](/Tarnholm/ris-wiki/wiki/buildings-colony) | Illyrian belief +16 |
| [**Small Colony**](/Tarnholm/ris-wiki/wiki/buildings-colony) | Illyrian belief +8 |

### Spread by conversion — 30 lines

Beyond the tier table, **30** further `religious_belief illyrian` lines grant it on conditions that are not about the tier — who owns the settlement, what government it has, whether the belief is present at all. These are the conversion and temple rules.

| Where | Lines | Amounts |
|---|---:|---|
| [**Shrine**](/Tarnholm/ris-wiki/wiki/buildings-temples_standard), [**Temple**](/Tarnholm/ris-wiki/wiki/buildings-temples_standard), [**Large Temple**](/Tarnholm/ris-wiki/wiki/buildings-temples_standard), [**Awesome Temple**](/Tarnholm/ris-wiki/wiki/buildings-temples_standard), [**Pantheion**](/Tarnholm/ris-wiki/wiki/buildings-temples_standard) | 11 | +1, +2, +4, +6, +8, +10 |
| [**Small Colony**](/Tarnholm/ris-wiki/wiki/buildings-colony), [**Large Colony**](/Tarnholm/ris-wiki/wiki/buildings-colony) | 6 | +2, +4, +6, +8, +10, +16 |
| [**Racing Course (Leisure)**](/Tarnholm/ris-wiki/wiki/buildings-racing_stadium), [**Stadion (Leisure)**](/Tarnholm/ris-wiki/wiki/buildings-racing_stadium), [**Hippodrome (Leisure)**](/Tarnholm/ris-wiki/wiki/buildings-racing_stadium), [**Huge Hippodrome (Leisure)**](/Tarnholm/ris-wiki/wiki/buildings-racing_stadium) | 4 | +1, +2 |
| [**Town Theatre (Leisure)**](/Tarnholm/ris-wiki/wiki/buildings-theatres), [**Odeon (Leisure)**](/Tarnholm/ris-wiki/wiki/buildings-theatres), [**Theatre (Leisure)**](/Tarnholm/ris-wiki/wiki/buildings-theatres), [**Great Theatre (Leisure)**](/Tarnholm/ris-wiki/wiki/buildings-theatres) | 4 | +2, +5 |
| [**Tavern (Leisure)**](/Tarnholm/ris-wiki/wiki/buildings-taverns), [**Feasting Hall (Leisure)**](/Tarnholm/ris-wiki/wiki/buildings-taverns) | 2 | +1, +2 |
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
| Group | Illyrian (`illyrian`) — the buildings file tests this group directly, with `faction_religion_group_illyrian` |
| Character trait | `BeingIllyrian` |
| Unrest against its own group | **0** |
| Unrest against other groups | **0** |
| Hidden at zero presence | yes |
| Unrest message | “Illyrian culture is causing unrest in this settlement” |

Every one of the 53 beliefs RIS declares sets both multipliers to **0**. No belief in this mod creates unrest against another, whether they share a group or not — the religious tension of the base game is switched off across the board, and what the belief system is used for instead is the numbers above.

## Its group

The **Illyrian** group (`illyrian`) holds **5** beliefs. The others are <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/dardanian.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [Dardanian](/Tarnholm/ris-wiki/wiki/religions-dardanian), <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/delmato_pannonian.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [Delmato-Pannonian](/Tarnholm/ris-wiki/wiki/religions-delmato_pannonian), <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/liburnian.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [Liburnian](/Tarnholm/ris-wiki/wiki/religions-liburnian), <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/venetic.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [Venetic](/Tarnholm/ris-wiki/wiki/religions-venetic).

A group has no name of its own in the mod — descr_beliefs.txt declares the token `illyrian` and no text file localises it. The name above is the belief of that same token, which is the mod's own.

---

<!-- TEAM-NOTES -- everything below this line is kept when the wiki is re-imported -->

## Team notes

*Nothing yet. Click **Edit** above and write below the line -- it will survive the next import.*
