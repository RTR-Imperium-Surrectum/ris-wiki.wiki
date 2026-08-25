# <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/lycian.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> Lycian

[← all beliefs](/Tarnholm/ris-wiki/wiki/religions) · [all cultures](/Tarnholm/ris-wiki/wiki/cultures) · [all regions](/Tarnholm/ris-wiki/wiki/regions) · [wiki index](/Tarnholm/ris-wiki/wiki/README)

Internal token `lycian`, in the Anatolian group. **7** of 1,311 regions · named as a people in **7** · **1** faction default to it

<details>
<summary>Where these answers come from</summary>

descr_beliefs.txt declares the belief, its pip and its localised name. **Where it is** is the `rel_<belief>_<tier>` tag on a region's tag line in descr_regions.txt — the trailing digit is a 1-4 strength tier and never a percentage. **Who the people are** is that same file's ancestry field, whose shares do sum to 100. **Who follows it** is stated twice, by descr_sm_factions.txt's `default religion` and by export_descr_buildings.txt's `faction_religion_<belief>` alias, and where the two disagree both are shown. **What the mod does with it** is read off export_descr_buildings.txt, with the clauses that GENERATE the belief kept apart from the clauses the belief GATES.

</details>

## Where it is on the map

**7** of the 1,311 regions carry a `rel_lycian_…` tag — **0.5%** of the map. What matters is whether it is the **majority** belief in the settlement or a **minority** one. The file records a finer number behind that, and it is not a percentage — the one place it shows is how much `religious_belief` a building generates, which is the table further down.

| Strength | Regions | Share of its regions |
|---|---:|---:|
| Majority | 6 | 86% |
| Minority | 1 | 14% |

<details>
<summary>Majority — 6 regions</summary>

[Arinna](/Tarnholm/ris-wiki/wiki/regions-Arinna) · [Lykia](/Tarnholm/ris-wiki/wiki/regions-Lykia) · [Myros](/Tarnholm/ris-wiki/wiki/regions-Myros) · [Telmessis](/Tarnholm/ris-wiki/wiki/regions-Telmessis) · [Tlawa](/Tarnholm/ris-wiki/wiki/regions-Tlawa) · [Tsenmure](/Tarnholm/ris-wiki/wiki/regions-Tsenmure)

</details>

<details>
<summary>Minority — 1 region</summary>

[Phaselia](/Tarnholm/ris-wiki/wiki/regions-Phaselia)

</details>

## The people it belongs to

descr_regions.txt names **Lycian** as a people living in **7** regions, 6 of them as the majority. Those shares come from the region's own ancestry field, which sums to 100 — they are a different measurement from the strength tier above and are not comparable with it.

| Region | Share |
|---|---:|
| [Telmessis](/Tarnholm/ris-wiki/wiki/regions-Telmessis) | 70% |
| [Tlawa](/Tarnholm/ris-wiki/wiki/regions-Tlawa) | 70% |
| [Arinna](/Tarnholm/ris-wiki/wiki/regions-Arinna) | 60% |
| [Lykia](/Tarnholm/ris-wiki/wiki/regions-Lykia) | 60% |
| [Myros](/Tarnholm/ris-wiki/wiki/regions-Myros) | 60% |
| [Tsenmure](/Tarnholm/ris-wiki/wiki/regions-Tsenmure) | 60% |
| [Phaselia](/Tarnholm/ris-wiki/wiki/regions-Phaselia) | 20% |

Every region that names this people also carries its belief tag, and every region that carries the tag names the people.

## Who follows it

**1** of the 239 factions in descr_sm_factions.txt carry `"default religion": "lycian"`. Between them they hold **0** of the 1,305 settlements the campaign file places.

| Faction | Culture | Provinces |
|---|---|---:|
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/symbols/lycia.png" alt="" width="24" height="24" style="vertical-align:middle"> [Lycian League](/Tarnholm/ris-wiki/wiki/factions-lycia) | [Anatolian](/Tarnholm/ris-wiki/wiki/cultures-anatolian) | — |

export_descr_buildings.txt answers the same question separately, with `alias faction_religion_lycian`, and that alias is what the temples and government levels actually test. It names **1** entry.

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
| [**Large Colony**](/Tarnholm/ris-wiki/wiki/buildings-colony) | Lycian belief +16 |
| [**Small Colony**](/Tarnholm/ris-wiki/wiki/buildings-colony) | Lycian belief +8 |

### Spread by conversion — 33 lines

Beyond the tier table, **33** further `religious_belief lycian` lines grant it on conditions that are not about the tier — who owns the settlement, what government it has, whether the belief is present at all. These are the conversion and temple rules.

| Where | Lines | Amounts |
|---|---:|---|
| [**Shrine**](/Tarnholm/ris-wiki/wiki/buildings-temples_standard), [**Temple**](/Tarnholm/ris-wiki/wiki/buildings-temples_standard), [**Large Temple**](/Tarnholm/ris-wiki/wiki/buildings-temples_standard), [**Awesome Temple**](/Tarnholm/ris-wiki/wiki/buildings-temples_standard), [**Pantheion**](/Tarnholm/ris-wiki/wiki/buildings-temples_standard) | 11 | +1, +2, +4, +6, +8, +10 |
| [**Small Colony**](/Tarnholm/ris-wiki/wiki/buildings-colony), [**Large Colony**](/Tarnholm/ris-wiki/wiki/buildings-colony) | 6 | +2, +4, +6, +8, +10, +16 |
| [**Racing Course (Leisure)**](/Tarnholm/ris-wiki/wiki/buildings-racing_stadium), [**Stadion (Leisure)**](/Tarnholm/ris-wiki/wiki/buildings-racing_stadium), [**Hippodrome (Leisure)**](/Tarnholm/ris-wiki/wiki/buildings-racing_stadium), [**Huge Hippodrome (Leisure)**](/Tarnholm/ris-wiki/wiki/buildings-racing_stadium) | 4 | +1, +2 |
| [**Town Theatre (Leisure)**](/Tarnholm/ris-wiki/wiki/buildings-theatres), [**Odeon (Leisure)**](/Tarnholm/ris-wiki/wiki/buildings-theatres), [**Theatre (Leisure)**](/Tarnholm/ris-wiki/wiki/buildings-theatres), [**Great Theatre (Leisure)**](/Tarnholm/ris-wiki/wiki/buildings-theatres) | 4 | +2, +5, +7 |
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
| Group | Anatolian (`anatolian`) — the buildings file tests this group directly, with `faction_religion_group_anatolian` |
| Character trait | `BeingLycian` |
| Unrest against its own group | **0** |
| Unrest against other groups | **0** |
| Hidden at zero presence | yes |
| Unrest message | “Lycian culture is causing unrest in this settlement” |

Every one of the 53 beliefs RIS declares sets both multipliers to **0**. No belief in this mod creates unrest against another, whether they share a group or not — the religious tension of the base game is switched off across the board, and what the belief system is used for instead is the numbers above.

## Its group

The **Anatolian** group (`anatolian`) holds **13** beliefs. The others are <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/anatolian.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [Anatolian](/Tarnholm/ris-wiki/wiki/religions-anatolian), <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/cappadocian.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [Cappadocian](/Tarnholm/ris-wiki/wiki/religions-cappadocian), <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/carian.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [Carian](/Tarnholm/ris-wiki/wiki/religions-carian), <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/cilician.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [Cilician](/Tarnholm/ris-wiki/wiki/religions-cilician), <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/isaurian.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [Isaurian](/Tarnholm/ris-wiki/wiki/religions-isaurian), <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/lycaonian.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [Lycaonian](/Tarnholm/ris-wiki/wiki/religions-lycaonian), <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/lydian.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [Lydian](/Tarnholm/ris-wiki/wiki/religions-lydian), <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/mysian.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [Mysian](/Tarnholm/ris-wiki/wiki/religions-mysian), <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/pamphylian.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [Pamphylian](/Tarnholm/ris-wiki/wiki/religions-pamphylian), <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/paphlagonian.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [Paphlagonian](/Tarnholm/ris-wiki/wiki/religions-paphlagonian), <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/phrygian.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [Phrygian](/Tarnholm/ris-wiki/wiki/religions-phrygian), <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/pisidian.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [Pisidian](/Tarnholm/ris-wiki/wiki/religions-pisidian).

A group has no name of its own in the mod — descr_beliefs.txt declares the token `anatolian` and no text file localises it. The name above is the belief of that same token, which is the mod's own.

---

<!-- TEAM-NOTES -- everything below this line is kept when the wiki is re-imported -->

## Team notes

*Nothing yet. Click **Edit** above and write below the line -- it will survive the next import.*
