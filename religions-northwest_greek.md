# <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/northwest_greek.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> Northwest Greek

[← all beliefs](/Tarnholm/ris-wiki/wiki/religions) · [all cultures](/Tarnholm/ris-wiki/wiki/cultures) · [all regions](/Tarnholm/ris-wiki/wiki/regions) · [wiki index](/Tarnholm/ris-wiki/wiki/README)

Internal token `northwest_greek`, in the hellenic group. **10** of 1,311 regions · named as a people in **10** · **2** factions default to it

<details>
<summary>Where these answers come from</summary>

descr_beliefs.txt declares the belief, its pip and its localised name. **Where it is** is the `rel_<belief>_<tier>` tag on a region's tag line in descr_regions.txt — the trailing digit is a 1-4 strength tier and never a percentage. **Who the people are** is that same file's ancestry field, whose shares do sum to 100. **Who follows it** is stated twice, by descr_sm_factions.txt's `default religion` and by export_descr_buildings.txt's `faction_religion_<belief>` alias, and where the two disagree both are shown. **What the mod does with it** is read off export_descr_buildings.txt, with the clauses that GENERATE the belief kept apart from the clauses the belief GATES.

</details>

## Where it is on the map

**10** of the 1,311 regions carry a `rel_northwest_greek_…` tag — **0.8%** of the map. What matters is whether it is the **majority** belief in the settlement or a **minority** one. The file records a finer number behind that, and it is not a percentage — the one place it shows is how much `religious_belief` a building generates, which is the table further down.

| Strength | Regions | Share of its regions |
|---|---:|---:|
| Majority | 10 | 100% |
| Minority | — | 0% |

<details>
<summary>Majority — 10 regions</summary>

[Aitolia](/Tarnholm/ris-wiki/wiki/regions-Aitolia) · [Athamania](/Tarnholm/ris-wiki/wiki/regions-Athamania) · [Dolopia-Oitaia](/Tarnholm/ris-wiki/wiki/regions-Dolopia-Oitaia) · [Elis](/Tarnholm/ris-wiki/wiki/regions-Elis) · [Kephallenia](/Tarnholm/ris-wiki/wiki/regions-Kephallenia) · [Malis-Ainis](/Tarnholm/ris-wiki/wiki/regions-Malis-Ainis) · [Ozolia Lokris](/Tarnholm/ris-wiki/wiki/regions-Ozolia_Lokris) · [Phokis-Doris](/Tarnholm/ris-wiki/wiki/regions-Phokis-Doris) · [Pisatis](/Tarnholm/ris-wiki/wiki/regions-Pisatis) · [Pytho](/Tarnholm/ris-wiki/wiki/regions-Pytho)

</details>

## The people it belongs to

descr_regions.txt names **Northwest Greek** as a people living in **10** regions, 10 of them as the majority. Those shares come from the region's own ancestry field, which sums to 100 — they are a different measurement from the strength tier above and are not comparable with it.

| Region | Share |
|---|---:|
| [Aitolia](/Tarnholm/ris-wiki/wiki/regions-Aitolia) | 100% |
| [Athamania](/Tarnholm/ris-wiki/wiki/regions-Athamania) | 100% |
| [Dolopia-Oitaia](/Tarnholm/ris-wiki/wiki/regions-Dolopia-Oitaia) | 100% |
| [Elis](/Tarnholm/ris-wiki/wiki/regions-Elis) | 100% |
| [Kephallenia](/Tarnholm/ris-wiki/wiki/regions-Kephallenia) | 100% |
| [Malis-Ainis](/Tarnholm/ris-wiki/wiki/regions-Malis-Ainis) | 100% |
| [Ozolia Lokris](/Tarnholm/ris-wiki/wiki/regions-Ozolia_Lokris) | 100% |
| [Phokis-Doris](/Tarnholm/ris-wiki/wiki/regions-Phokis-Doris) | 100% |
| [Pisatis](/Tarnholm/ris-wiki/wiki/regions-Pisatis) | 100% |
| [Pytho](/Tarnholm/ris-wiki/wiki/regions-Pytho) | 100% |

Every region that names this people also carries its belief tag, and every region that carries the tag names the people.

## Who follows it

**2** of the 239 factions in descr_sm_factions.txt carry `"default religion": "northwest_greek"`. Between them they hold **6** of the 1,305 settlements the campaign file places.

| Faction | Culture | Provinces |
|---|---|---:|
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/symbols/aetolia.png" alt="" width="24" height="24" style="vertical-align:middle"> [Aetolian League](/Tarnholm/ris-wiki/wiki/factions-aetolia) | [Greek](/Tarnholm/ris-wiki/wiki/cultures-greek) | 4 |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/symbols/elis.png" alt="" width="24" height="24" style="vertical-align:middle"> [Elis](/Tarnholm/ris-wiki/wiki/factions-elis) | [Greek](/Tarnholm/ris-wiki/wiki/cultures-greek) | 2 |

export_descr_buildings.txt answers the same question separately, with `alias faction_religion_northwest_greek`, and that alias is what the temples and government levels actually test. It names **2** entries.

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
| [**Large Colony**](/Tarnholm/ris-wiki/wiki/buildings-colony) | Northwest Greek belief +16 |
| [**Small Colony**](/Tarnholm/ris-wiki/wiki/buildings-colony) | Northwest Greek belief +8 |

### Spread by conversion — 33 lines

Beyond the tier table, **33** further `religious_belief northwest_greek` lines grant it on conditions that are not about the tier — who owns the settlement, what government it has, whether the belief is present at all. These are the conversion and temple rules.

| Where | Lines | Amounts |
|---|---:|---|
| [**Shrine**](/Tarnholm/ris-wiki/wiki/buildings-temples_standard), [**Temple**](/Tarnholm/ris-wiki/wiki/buildings-temples_standard), [**Large Temple**](/Tarnholm/ris-wiki/wiki/buildings-temples_standard), [**Awesome Temple**](/Tarnholm/ris-wiki/wiki/buildings-temples_standard), [**Pantheion**](/Tarnholm/ris-wiki/wiki/buildings-temples_standard) | 11 | +1, +2, +4, +6, +8, +10 |
| [**Small Colony**](/Tarnholm/ris-wiki/wiki/buildings-colony), [**Large Colony**](/Tarnholm/ris-wiki/wiki/buildings-colony) | 6 | +2, +4, +6, +8, +10, +16 |
| [**Racing Course (Leisure)**](/Tarnholm/ris-wiki/wiki/buildings-racing_stadium), [**Stadion (Leisure)**](/Tarnholm/ris-wiki/wiki/buildings-racing_stadium), [**Hippodrome (Leisure)**](/Tarnholm/ris-wiki/wiki/buildings-racing_stadium), [**Huge Hippodrome (Leisure)**](/Tarnholm/ris-wiki/wiki/buildings-racing_stadium) | 4 | +2, +3, +4 |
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
| Group | hellenic (`hellenic`) — the buildings file tests this group directly, with `faction_religion_group_hellenic` |
| Character trait | `BeingNorthwestGreek` |
| Unrest against its own group | **0** |
| Unrest against other groups | **0** |
| Hidden at zero presence | yes |
| Unrest message | “Northwest Greek culture is causing unrest in this settlement” |

Every one of the 53 beliefs RIS declares sets both multipliers to **0**. No belief in this mod creates unrest against another, whether they share a group or not — the religious tension of the base game is switched off across the board, and what the belief system is used for instead is the numbers above.

## Its group

The **hellenic** group (`hellenic`) holds **13** beliefs. The others are <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/aeolian.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [Aeolian](/Tarnholm/ris-wiki/wiki/religions-aeolian), <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/arcadian.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [Arcadian](/Tarnholm/ris-wiki/wiki/religions-arcadian), <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/bosporan.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [Bosporan](/Tarnholm/ris-wiki/wiki/religions-bosporan), <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/cypriot_greek.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [Cypriot Greek](/Tarnholm/ris-wiki/wiki/religions-cypriot_greek), <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/dorian.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [Dorian](/Tarnholm/ris-wiki/wiki/religions-dorian), <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/epirote.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [Epirote](/Tarnholm/ris-wiki/wiki/religions-epirote), <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/greco_bactrian.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [Greco-Bactrian](/Tarnholm/ris-wiki/wiki/religions-greco_bactrian), <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/greek.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [Greek](/Tarnholm/ris-wiki/wiki/religions-greek), <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/indo_greek.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [Indo-Greek](/Tarnholm/ris-wiki/wiki/religions-indo_greek), <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/ionian.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [Ionian](/Tarnholm/ris-wiki/wiki/religions-ionian), <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/macedonian.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [Macedonian](/Tarnholm/ris-wiki/wiki/religions-macedonian), <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/pamphylian_greek.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [Pamphylian Greek](/Tarnholm/ris-wiki/wiki/religions-pamphylian_greek).

A group has no name of its own in the mod — descr_beliefs.txt declares the token `hellenic` and no text file localises it. No belief carries that token either, so the token is printed as it stands.

---

<!-- TEAM-NOTES -- everything below this line is kept when the wiki is re-imported -->

## Team notes

*Nothing yet. Click **Edit** above and write below the line -- it will survive the next import.*
