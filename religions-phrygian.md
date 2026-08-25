# <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/phrygian.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> Phrygian

[← all beliefs](/Tarnholm/ris-wiki/wiki/religions) · [all cultures](/Tarnholm/ris-wiki/wiki/cultures) · [all regions](/Tarnholm/ris-wiki/wiki/regions) · [wiki index](/Tarnholm/ris-wiki/wiki/README)

Internal token `phrygian`, in the Anatolian group. **17** of 1,311 regions · named as a people in **20** · **0** factions default to it

<details>
<summary>Where these answers come from</summary>

descr_beliefs.txt declares the belief, its pip and its localised name. **Where it is** is the `rel_<belief>_<tier>` tag on a region's tag line in descr_regions.txt — the trailing digit is a 1-4 strength tier and never a percentage. **Who the people are** is that same file's ancestry field, whose shares do sum to 100. **Who follows it** is stated twice, by descr_sm_factions.txt's `default religion` and by export_descr_buildings.txt's `faction_religion_<belief>` alias, and where the two disagree both are shown. **What the mod does with it** is read off export_descr_buildings.txt, with the clauses that GENERATE the belief kept apart from the clauses the belief GATES.

</details>

## Where it is on the map

**17** of the 1,311 regions carry a `rel_phrygian_…` tag — **1.3%** of the map. What matters is whether it is the **majority** belief in the settlement or a **minority** one. The file records a finer number behind that, and it is not a percentage — the one place it shows is how much `religious_belief` a building generates, which is the table further down.

| Strength | Regions | Share of its regions |
|---|---:|---:|
| Majority | 12 | 71% |
| Minority | 5 | 29% |

<details>
<summary>Majority — 12 regions</summary>

[Aizanitis](/Tarnholm/ris-wiki/wiki/regions-Aizanitis) · [Anatolike Tolistobogia](/Tarnholm/ris-wiki/wiki/regions-Anatolike_Tolistobogia) · [Charonia](/Tarnholm/ris-wiki/wiki/regions-Charonia) · [Dorylaia](/Tarnholm/ris-wiki/wiki/regions-Dorylaia) · [Korbeous](/Tarnholm/ris-wiki/wiki/regions-Korbeous) · [Megale Phrygia](/Tarnholm/ris-wiki/wiki/regions-Megale_Phrygia) · [Paroreia Phrygia](/Tarnholm/ris-wiki/wiki/regions-Paroreia_Phrygia) · [Paroreia Pisidia](/Tarnholm/ris-wiki/wiki/regions-Paroreia_Pisidia) · [Pessinountis](/Tarnholm/ris-wiki/wiki/regions-Pessinountis) · [Synnadia](/Tarnholm/ris-wiki/wiki/regions-Synnadia) · [Tolistobogia](/Tarnholm/ris-wiki/wiki/regions-Tolistobogia) · [Trokmia](/Tarnholm/ris-wiki/wiki/regions-Trokmia)

</details>

<details>
<summary>Minority — 5 regions</summary>

[Mysia](/Tarnholm/ris-wiki/wiki/regions-Mysia) · [Nea Tektosagia](/Tarnholm/ris-wiki/wiki/regions-Nea_Tektosagia) · [Orgasia](/Tarnholm/ris-wiki/wiki/regions-Orgasia) · [Salone](/Tarnholm/ris-wiki/wiki/regions-Salone) · [Tektosagia](/Tarnholm/ris-wiki/wiki/regions-Tektosagia)

</details>

## The people it belongs to

descr_regions.txt names **Phrygian** as a people living in **20** regions, 13 of them as the majority. Those shares come from the region's own ancestry field, which sums to 100 — they are a different measurement from the strength tier above and are not comparable with it.

<details>
<summary>Where its people live (20)</summary>

| Region | Share |
|---|---:|
| [Charonia](/Tarnholm/ris-wiki/wiki/regions-Charonia) | 90% |
| [Korbeous](/Tarnholm/ris-wiki/wiki/regions-Korbeous) | 90% |
| [Nea Tektosagia](/Tarnholm/ris-wiki/wiki/regions-Nea_Tektosagia) | 90% |
| [Pessinountis](/Tarnholm/ris-wiki/wiki/regions-Pessinountis) | 90% |
| [Aizanitis](/Tarnholm/ris-wiki/wiki/regions-Aizanitis) | 80% |
| [Dorylaia](/Tarnholm/ris-wiki/wiki/regions-Dorylaia) | 80% |
| [Megale Phrygia](/Tarnholm/ris-wiki/wiki/regions-Megale_Phrygia) | 80% |
| [Paroreia Phrygia](/Tarnholm/ris-wiki/wiki/regions-Paroreia_Phrygia) | 70% |
| [Anatolike Tolistobogia](/Tarnholm/ris-wiki/wiki/regions-Anatolike_Tolistobogia) | 60% |
| [Paroreia Pisidia](/Tarnholm/ris-wiki/wiki/regions-Paroreia_Pisidia) | 60% |
| [Synnadia](/Tarnholm/ris-wiki/wiki/regions-Synnadia) | 60% |
| [Tolistobogia](/Tarnholm/ris-wiki/wiki/regions-Tolistobogia) | 60% |
| [Trokmia](/Tarnholm/ris-wiki/wiki/regions-Trokmia) | 60% |
| [Orgasia](/Tarnholm/ris-wiki/wiki/regions-Orgasia) | 30% |
| [Tektosagia](/Tarnholm/ris-wiki/wiki/regions-Tektosagia) | 30% |
| [Mysia](/Tarnholm/ris-wiki/wiki/regions-Mysia) | 20% |
| [Salone](/Tarnholm/ris-wiki/wiki/regions-Salone) | 10% |
| [Attike](/Tarnholm/ris-wiki/wiki/regions-Attike) | 5% |
| [Mlaundos](/Tarnholm/ris-wiki/wiki/regions-Mlaundos) | 5% |
| [Peiraieus](/Tarnholm/ris-wiki/wiki/regions-Peiraieus) | 5% |

</details>

The two vocabularies do not line up exactly. **3** regions name this people but carry no belief tag for it — [Attike](/Tarnholm/ris-wiki/wiki/regions-Attike), [Peiraieus](/Tarnholm/ris-wiki/wiki/regions-Peiraieus), [Mlaundos](/Tarnholm/ris-wiki/wiki/regions-Mlaundos). **0** carry the tag without naming the people. Which of the two the mod means as authoritative is **not determined**; both are shown.

## Who follows it

_No faction states this as its default religion. All 239 faction blocks were read and 239 `default religion` lines found._

_export_descr_buildings.txt declares no `faction_religion_phrygian` alias, so nothing in the buildings file can test for a faction being Phrygian. 42 such aliases exist for the 53 beliefs._

## What builds it

These building levels generate the belief in a region that already carries its tag, and the amount is what the tier decides. This is what the 1-4 tier is *for*.

| Where | 1 | 2 | 3 | majority |
|---|---:|---:|---:|---:|
| [**Dependency**](/Tarnholm/ris-wiki/wiki/buildings-governmenta) | +4 | +8 | +12 | +16 |
| [**Direct Rule**](/Tarnholm/ris-wiki/wiki/buildings-governmentc) | +2 | +4 | +6 | +8 |
| [**Indirect Rule**](/Tarnholm/ris-wiki/wiki/buildings-governmentb) | +4 | +8 | +12 | +16 |
| [**Region Information Scroll**](/Tarnholm/ris-wiki/wiki/buildings-hinterland_region) | +2 | +4 | +6 | +8 |



### Spread by conversion — none

_Nothing outside the tier table grants this belief. All 4,459 conditional effect lines were checked for a `religious_belief phrygian` grant._

## What it gates

_**Nothing.** No building level and no recruitment line in the mod is conditioned on a belief:
all 273 building level blocks and all 29,894 `recruit` lines were checked against every
`rel_<belief>_<tier>` token, and **0** levels and **0** recruit lines came back. A belief is a
number a settlement carries, not a key that opens anything._

## Unrest and identity

| | |
|---|---|
| Group | Anatolian (`anatolian`) — the buildings file tests this group directly, with `faction_religion_group_anatolian` |
| Character trait | `BeingPhrygian` |
| Unrest against its own group | **0** |
| Unrest against other groups | **0** |
| Hidden at zero presence | yes |
| Unrest message | “Phrygian culture is causing unrest in this settlement” |

Every one of the 53 beliefs RIS declares sets both multipliers to **0**. No belief in this mod creates unrest against another, whether they share a group or not — the religious tension of the base game is switched off across the board, and what the belief system is used for instead is the numbers above.

## Its group

The **Anatolian** group (`anatolian`) holds **13** beliefs. The others are <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/anatolian.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [Anatolian](/Tarnholm/ris-wiki/wiki/religions-anatolian), <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/cappadocian.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [Cappadocian](/Tarnholm/ris-wiki/wiki/religions-cappadocian), <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/carian.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [Carian](/Tarnholm/ris-wiki/wiki/religions-carian), <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/cilician.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [Cilician](/Tarnholm/ris-wiki/wiki/religions-cilician), <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/isaurian.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [Isaurian](/Tarnholm/ris-wiki/wiki/religions-isaurian), <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/lycaonian.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [Lycaonian](/Tarnholm/ris-wiki/wiki/religions-lycaonian), <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/lycian.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [Lycian](/Tarnholm/ris-wiki/wiki/religions-lycian), <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/lydian.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [Lydian](/Tarnholm/ris-wiki/wiki/religions-lydian), <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/mysian.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [Mysian](/Tarnholm/ris-wiki/wiki/religions-mysian), <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/pamphylian.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [Pamphylian](/Tarnholm/ris-wiki/wiki/religions-pamphylian), <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/paphlagonian.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [Paphlagonian](/Tarnholm/ris-wiki/wiki/religions-paphlagonian), <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/pisidian.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [Pisidian](/Tarnholm/ris-wiki/wiki/religions-pisidian).

A group has no name of its own in the mod — descr_beliefs.txt declares the token `anatolian` and no text file localises it. The name above is the belief of that same token, which is the mod's own.

---

<!-- TEAM-NOTES -- everything below this line is kept when the wiki is re-imported -->

## Team notes

*Nothing yet. Click **Edit** above and write below the line -- it will survive the next import.*
