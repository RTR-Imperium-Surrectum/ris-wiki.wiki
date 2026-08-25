# <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/delmato_pannonian.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> Delmato-Pannonian

[← all beliefs](/Tarnholm/ris-wiki/wiki/religions) · [all cultures](/Tarnholm/ris-wiki/wiki/cultures) · [all regions](/Tarnholm/ris-wiki/wiki/regions) · [wiki index](/Tarnholm/ris-wiki/wiki/README)

Internal token `delmato_pannonian`, in the Illyrian group. **18** of 1,311 regions · named as a people in **18** · **3** factions default to it

<details>
<summary>Where these answers come from</summary>

descr_beliefs.txt declares the belief, its pip and its localised name. **Where it is** is the `rel_<belief>_<tier>` tag on a region's tag line in descr_regions.txt — the trailing digit is a 1-4 strength tier and never a percentage. **Who the people are** is that same file's ancestry field, whose shares do sum to 100. **Who follows it** is stated twice, by descr_sm_factions.txt's `default religion` and by export_descr_buildings.txt's `faction_religion_<belief>` alias, and where the two disagree both are shown. **What the mod does with it** is read off export_descr_buildings.txt, with the clauses that GENERATE the belief kept apart from the clauses the belief GATES.

</details>

## Where it is on the map

**18** of the 1,311 regions carry a `rel_delmato_pannonian_…` tag — **1.4%** of the map. What matters is whether it is the **majority** belief in the settlement or a **minority** one. The file records a finer number behind that, and it is not a percentage — the one place it shows is how much `religious_belief` a building generates, which is the table further down.

| Strength | Regions | Share of its regions |
|---|---:|---:|
| Majority | 11 | 61% |
| Minority | 7 | 39% |

<details>
<summary>Majority — 11 regions</summary>

[Amantinia](/Tarnholm/ris-wiki/wiki/regions-Amantinia) · [Andizetia-Azalia](/Tarnholm/ris-wiki/wiki/regions-Andizetia-Azalia) · [Autariataia](/Tarnholm/ris-wiki/wiki/regions-Autariataia) · [Breucia](/Tarnholm/ris-wiki/wiki/regions-Breucia) · [Daesitiatia](/Tarnholm/ris-wiki/wiki/regions-Daesitiatia) · [Delmatia](/Tarnholm/ris-wiki/wiki/regions-Delmatia) · [Ditionia](/Tarnholm/ris-wiki/wiki/regions-Ditionia) · [Hesperos Skordiskia](/Tarnholm/ris-wiki/wiki/regions-Hesperos_Skordiskia) · [Iapodia](/Tarnholm/ris-wiki/wiki/regions-Iapodia) · [Maezaeia](/Tarnholm/ris-wiki/wiki/regions-Maezaeia) · [Savia](/Tarnholm/ris-wiki/wiki/regions-Savia)

</details>

<details>
<summary>Minority — 7 regions</summary>

[Epetia-Salonitis](/Tarnholm/ris-wiki/wiki/regions-Epetia-Salonitis) · [Issa](/Tarnholm/ris-wiki/wiki/regions-Issa) · [Liburnonesoi](/Tarnholm/ris-wiki/wiki/regions-Liburnonesoi) · [Mania](/Tarnholm/ris-wiki/wiki/regions-Mania) · [Melaina Korkyra](/Tarnholm/ris-wiki/wiki/regions-Melaina_Korkyra) · [Skordiskia](/Tarnholm/ris-wiki/wiki/regions-Skordiskia) · [Tauriscia](/Tarnholm/ris-wiki/wiki/regions-Tauriscia)

</details>

## The people it belongs to

descr_regions.txt names **Delmato-Pannonian** as a people living in **18** regions, 11 of them as the majority. Those shares come from the region's own ancestry field, which sums to 100 — they are a different measurement from the strength tier above and are not comparable with it.

<details>
<summary>Where its people live (18)</summary>

| Region | Share |
|---|---:|
| [Autariataia](/Tarnholm/ris-wiki/wiki/regions-Autariataia) | 100% |
| [Daesitiatia](/Tarnholm/ris-wiki/wiki/regions-Daesitiatia) | 100% |
| [Delmatia](/Tarnholm/ris-wiki/wiki/regions-Delmatia) | 100% |
| [Ditionia](/Tarnholm/ris-wiki/wiki/regions-Ditionia) | 100% |
| [Maezaeia](/Tarnholm/ris-wiki/wiki/regions-Maezaeia) | 80% |
| [Savia](/Tarnholm/ris-wiki/wiki/regions-Savia) | 80% |
| [Amantinia](/Tarnholm/ris-wiki/wiki/regions-Amantinia) | 60% |
| [Andizetia-Azalia](/Tarnholm/ris-wiki/wiki/regions-Andizetia-Azalia) | 60% |
| [Breucia](/Tarnholm/ris-wiki/wiki/regions-Breucia) | 60% |
| [Hesperos Skordiskia](/Tarnholm/ris-wiki/wiki/regions-Hesperos_Skordiskia) | 60% |
| [Iapodia](/Tarnholm/ris-wiki/wiki/regions-Iapodia) | 60% |
| [Issa](/Tarnholm/ris-wiki/wiki/regions-Issa) | 40% |
| [Liburnonesoi](/Tarnholm/ris-wiki/wiki/regions-Liburnonesoi) | 40% |
| [Mania](/Tarnholm/ris-wiki/wiki/regions-Mania) | 40% |
| [Melaina Korkyra](/Tarnholm/ris-wiki/wiki/regions-Melaina_Korkyra) | 40% |
| [Skordiskia](/Tarnholm/ris-wiki/wiki/regions-Skordiskia) | 40% |
| [Tauriscia](/Tarnholm/ris-wiki/wiki/regions-Tauriscia) | 30% |
| [Epetia-Salonitis](/Tarnholm/ris-wiki/wiki/regions-Epetia-Salonitis) | 20% |

</details>

Every region that names this people also carries its belief tag, and every region that carries the tag names the people.

## Who follows it

**3** of the 239 factions in descr_sm_factions.txt carry `"default religion": "delmato_pannonian"`. Between them they hold **5** of the 1,305 settlements the campaign file places.

| Faction | Culture | Provinces |
|---|---|---:|
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/symbols/delmatae.png" alt="" width="24" height="24" style="vertical-align:middle"> [Delmatae](/Tarnholm/ris-wiki/wiki/factions-delmatae) | [Illyrian](/Tarnholm/ris-wiki/wiki/cultures-illyrian) | 2 |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/symbols/iapodes.png" alt="" width="24" height="24" style="vertical-align:middle"> [Iapodes](/Tarnholm/ris-wiki/wiki/factions-iapodes) | [Illyrian](/Tarnholm/ris-wiki/wiki/cultures-illyrian) | 2 |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/symbols/daesitiates.png" alt="" width="24" height="24" style="vertical-align:middle"> [Daesitiates](/Tarnholm/ris-wiki/wiki/factions-daesitiates) | [Illyrian](/Tarnholm/ris-wiki/wiki/cultures-illyrian) | 1 |

export_descr_buildings.txt answers the same question separately, with `alias faction_religion_delmato_pannonian`, and that alias is what the temples and government levels actually test. It names **3** entries.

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
| [**Large Colony**](/Tarnholm/ris-wiki/wiki/buildings-colony) | Delmato-Pannonian belief +16 |
| [**Small Colony**](/Tarnholm/ris-wiki/wiki/buildings-colony) | Delmato-Pannonian belief +8 |

### Spread by conversion — 30 lines

Beyond the tier table, **30** further `religious_belief delmato_pannonian` lines grant it on conditions that are not about the tier — who owns the settlement, what government it has, whether the belief is present at all. These are the conversion and temple rules.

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
| Character trait | `BeingDelmato_Pannonian` |
| Unrest against its own group | **0** |
| Unrest against other groups | **0** |
| Hidden at zero presence | yes |
| Unrest message | “Delmato-Pannonian culture is causing unrest in this settlement” |

Every one of the 53 beliefs RIS declares sets both multipliers to **0**. No belief in this mod creates unrest against another, whether they share a group or not — the religious tension of the base game is switched off across the board, and what the belief system is used for instead is the numbers above.

## Its group

The **Illyrian** group (`illyrian`) holds **5** beliefs. The others are <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/dardanian.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [Dardanian](/Tarnholm/ris-wiki/wiki/religions-dardanian), <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/illyrian.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [Illyrian](/Tarnholm/ris-wiki/wiki/religions-illyrian), <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/liburnian.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [Liburnian](/Tarnholm/ris-wiki/wiki/religions-liburnian), <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/venetic.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [Venetic](/Tarnholm/ris-wiki/wiki/religions-venetic).

A group has no name of its own in the mod — descr_beliefs.txt declares the token `illyrian` and no text file localises it. The name above is the belief of that same token, which is the mod's own.

---

<!-- TEAM-NOTES -- everything below this line is kept when the wiki is re-imported -->

## Team notes

*Nothing yet. Click **Edit** above and write below the line -- it will survive the next import.*
