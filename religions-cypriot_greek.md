# <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/cypriot_greek.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> Cypriot Greek

[← all beliefs](/Tarnholm/ris-wiki/wiki/religions) · [all cultures](/Tarnholm/ris-wiki/wiki/cultures) · [all regions](/Tarnholm/ris-wiki/wiki/regions) · [wiki index](/Tarnholm/ris-wiki/wiki/README)

Internal token `cypriot_greek`, in the hellenic group. **5** of 1,311 regions · named as a people in **5** · **0** factions default to it

<details>
<summary>Where these answers come from</summary>

descr_beliefs.txt declares the belief, its pip and its localised name. **Where it is** is the `rel_<belief>_<tier>` tag on a region's tag line in descr_regions.txt — the trailing digit is a 1-4 strength tier and never a percentage. **Who the people are** is that same file's ancestry field, whose shares do sum to 100. **Who follows it** is stated twice, by descr_sm_factions.txt's `default religion` and by export_descr_buildings.txt's `faction_religion_<belief>` alias, and where the two disagree both are shown. **What the mod does with it** is read off export_descr_buildings.txt, with the clauses that GENERATE the belief kept apart from the clauses the belief GATES.

</details>

## Where it is on the map

**5** of the 1,311 regions carry a `rel_cypriot_greek_…` tag — **0.4%** of the map. What matters is whether it is the **majority** belief in the settlement or a **minority** one. The file records a finer number behind that, and it is not a percentage — the one place it shows is how much `religious_belief` a building generates, which is the table further down.

| Strength | Regions | Share of its regions |
|---|---:|---:|
| Majority | 4 | 80% |
| Minority | 1 | 20% |

<details>
<summary>Majority — 4 regions</summary>

[Aipeia](/Tarnholm/ris-wiki/wiki/regions-Aipeia) · [Amathousia](/Tarnholm/ris-wiki/wiki/regions-Amathousia) · [Paphia](/Tarnholm/ris-wiki/wiki/regions-Paphia) · [Salamina](/Tarnholm/ris-wiki/wiki/regions-Salamina)

</details>

<details>
<summary>Minority — 1 region</summary>

[Kitiy](/Tarnholm/ris-wiki/wiki/regions-Kitiy)

</details>

## The people it belongs to

descr_regions.txt names **Cypriot Greek** as a people living in **5** regions, 4 of them as the majority. Those shares come from the region's own ancestry field, which sums to 100 — they are a different measurement from the strength tier above and are not comparable with it.

| Region | Share |
|---|---:|
| [Aipeia](/Tarnholm/ris-wiki/wiki/regions-Aipeia) | 90% |
| [Paphia](/Tarnholm/ris-wiki/wiki/regions-Paphia) | 85% |
| [Salamina](/Tarnholm/ris-wiki/wiki/regions-Salamina) | 85% |
| [Amathousia](/Tarnholm/ris-wiki/wiki/regions-Amathousia) | 60% |
| [Kitiy](/Tarnholm/ris-wiki/wiki/regions-Kitiy) | 30% |

Every region that names this people also carries its belief tag, and every region that carries the tag names the people.

## Who follows it

_No faction states this as its default religion. All 239 faction blocks were read and 239 `default religion` lines found._

_export_descr_buildings.txt declares no `faction_religion_cypriot_greek` alias, so nothing in the buildings file can test for a faction being Cypriot Greek. 42 such aliases exist for the 53 beliefs._

## What builds it

These building levels generate the belief in a region that already carries its tag, and the amount is what the tier decides. This is what the 1-4 tier is *for*.

| Where | 1 | 2 | 3 | majority |
|---|---:|---:|---:|---:|
| [**Dependency**](/Tarnholm/ris-wiki/wiki/buildings-governmenta) | +4 | +8 | +12 | +16 |
| [**Direct Rule**](/Tarnholm/ris-wiki/wiki/buildings-governmentc) | +2 | +4 | +6 | +8 |
| [**Indirect Rule**](/Tarnholm/ris-wiki/wiki/buildings-governmentb) | +4 | +8 | +12 | +16 |
| [**Region Information Scroll**](/Tarnholm/ris-wiki/wiki/buildings-hinterland_region) | +2 | +4 | +6 | +8 |



### Spread by conversion — none

_Nothing outside the tier table grants this belief. All 4,459 conditional effect lines were checked for a `religious_belief cypriot_greek` grant._

## What it gates

_**Nothing.** No building level and no recruitment line in the mod is conditioned on a belief:
all 273 building level blocks and all 29,894 `recruit` lines were checked against every
`rel_<belief>_<tier>` token, and **0** levels and **0** recruit lines came back. A belief is a
number a settlement carries, not a key that opens anything._

## Unrest and identity

| | |
|---|---|
| Group | hellenic (`hellenic`) — the buildings file tests this group directly, with `faction_religion_group_hellenic` |
| Character trait | `BeingCypriotGreek` |
| Unrest against its own group | **0** |
| Unrest against other groups | **0** |
| Hidden at zero presence | yes |
| Unrest message | “Cypriot Greek culture is causing unrest in this settlement” |

Every one of the 53 beliefs RIS declares sets both multipliers to **0**. No belief in this mod creates unrest against another, whether they share a group or not — the religious tension of the base game is switched off across the board, and what the belief system is used for instead is the numbers above.

## Its group

The **hellenic** group (`hellenic`) holds **13** beliefs. The others are <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/aeolian.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [Aeolian](/Tarnholm/ris-wiki/wiki/religions-aeolian), <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/arcadian.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [Arcadian](/Tarnholm/ris-wiki/wiki/religions-arcadian), <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/bosporan.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [Bosporan](/Tarnholm/ris-wiki/wiki/religions-bosporan), <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/dorian.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [Dorian](/Tarnholm/ris-wiki/wiki/religions-dorian), <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/epirote.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [Epirote](/Tarnholm/ris-wiki/wiki/religions-epirote), <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/greco_bactrian.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [Greco-Bactrian](/Tarnholm/ris-wiki/wiki/religions-greco_bactrian), <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/greek.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [Greek](/Tarnholm/ris-wiki/wiki/religions-greek), <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/indo_greek.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [Indo-Greek](/Tarnholm/ris-wiki/wiki/religions-indo_greek), <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/ionian.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [Ionian](/Tarnholm/ris-wiki/wiki/religions-ionian), <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/macedonian.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [Macedonian](/Tarnholm/ris-wiki/wiki/religions-macedonian), <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/northwest_greek.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [Northwest Greek](/Tarnholm/ris-wiki/wiki/religions-northwest_greek), <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/pamphylian_greek.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [Pamphylian Greek](/Tarnholm/ris-wiki/wiki/religions-pamphylian_greek).

A group has no name of its own in the mod — descr_beliefs.txt declares the token `hellenic` and no text file localises it. No belief carries that token either, so the token is printed as it stands.

---

<!-- TEAM-NOTES -- everything below this line is kept when the wiki is re-imported -->

## Team notes

*Nothing yet. Click **Edit** above and write below the line -- it will survive the next import.*
