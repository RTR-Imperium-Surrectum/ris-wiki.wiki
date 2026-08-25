# <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/bosporan.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> Bosporan

[← all beliefs](/Tarnholm/ris-wiki/wiki/religions) · [all cultures](/Tarnholm/ris-wiki/wiki/cultures) · [all regions](/Tarnholm/ris-wiki/wiki/regions) · [wiki index](/Tarnholm/ris-wiki/wiki/README)

Internal token `bosporan`, in the hellenic group. **8** of 1,311 regions · named as a people in **8** · **1** faction default to it

<details>
<summary>Where these answers come from</summary>

descr_beliefs.txt declares the belief, its pip and its localised name. **Where it is** is the `rel_<belief>_<tier>` tag on a region's tag line in descr_regions.txt — the trailing digit is a 1-4 strength tier and never a percentage. **Who the people are** is that same file's ancestry field, whose shares do sum to 100. **Who follows it** is stated twice, by descr_sm_factions.txt's `default religion` and by export_descr_buildings.txt's `faction_religion_<belief>` alias, and where the two disagree both are shown. **What the mod does with it** is read off export_descr_buildings.txt, with the clauses that GENERATE the belief kept apart from the clauses the belief GATES.

</details>

## Where it is on the map

**8** of the 1,311 regions carry a `rel_bosporan_…` tag — **0.6%** of the map. What matters is whether it is the **majority** belief in the settlement or a **minority** one. The file records a finer number behind that, and it is not a percentage — the one place it shows is how much `religious_belief` a building generates, which is the table further down.

| Strength | Regions | Share of its regions |
|---|---:|---:|
| Majority | 5 | 63% |
| Minority | 3 | 38% |

<details>
<summary>Majority — 5 regions</summary>

[Kimmerikos Bosporos](/Tarnholm/ris-wiki/wiki/regions-Kimmerikos_Bosporos) · [Korokondamitis](/Tarnholm/ris-wiki/wiki/regions-Korokondamitis) · [Phanagoreion](/Tarnholm/ris-wiki/wiki/regions-Phanagoreion) · [Sindike](/Tarnholm/ris-wiki/wiki/regions-Sindike) · [Stenopos](/Tarnholm/ris-wiki/wiki/regions-Stenopos)

</details>

<details>
<summary>Minority — 3 regions</summary>

[Maiotis](/Tarnholm/ris-wiki/wiki/regions-Maiotis) · [Tanaitis](/Tarnholm/ris-wiki/wiki/regions-Tanaitis) · [Taurike](/Tarnholm/ris-wiki/wiki/regions-Taurike)

</details>

## The people it belongs to

descr_regions.txt names **Bosporan** as a people living in **8** regions, 5 of them as the majority. Those shares come from the region's own ancestry field, which sums to 100 — they are a different measurement from the strength tier above and are not comparable with it.

| Region | Share |
|---|---:|
| [Kimmerikos Bosporos](/Tarnholm/ris-wiki/wiki/regions-Kimmerikos_Bosporos) | 80% |
| [Korokondamitis](/Tarnholm/ris-wiki/wiki/regions-Korokondamitis) | 80% |
| [Phanagoreion](/Tarnholm/ris-wiki/wiki/regions-Phanagoreion) | 80% |
| [Sindike](/Tarnholm/ris-wiki/wiki/regions-Sindike) | 80% |
| [Stenopos](/Tarnholm/ris-wiki/wiki/regions-Stenopos) | 80% |
| [Tanaitis](/Tarnholm/ris-wiki/wiki/regions-Tanaitis) | 40% |
| [Maiotis](/Tarnholm/ris-wiki/wiki/regions-Maiotis) | 20% |
| [Taurike](/Tarnholm/ris-wiki/wiki/regions-Taurike) | 20% |

Every region that names this people also carries its belief tag, and every region that carries the tag names the people.

## Who follows it

**1** of the 239 factions in descr_sm_factions.txt carry `"default religion": "bosporan"`. Between them they hold **8** of the 1,305 settlements the campaign file places.

| Faction | Culture | Provinces |
|---|---|---:|
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/symbols/bosporan.png" alt="" width="24" height="24" style="vertical-align:middle"> [Bosporans](/Tarnholm/ris-wiki/wiki/factions-bosporan) | [Western Hellenistic](/Tarnholm/ris-wiki/wiki/cultures-w_hellenistic) | 8 |

export_descr_buildings.txt answers the same question separately, with `alias faction_religion_bosporan`, and that alias is what the temples and government levels actually test. It names **1** entry.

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
| [**Large Colony**](/Tarnholm/ris-wiki/wiki/buildings-colony) | Bosporan belief +16 |
| [**Small Colony**](/Tarnholm/ris-wiki/wiki/buildings-colony) | Bosporan belief +8 |

### Spread by conversion — 33 lines

Beyond the tier table, **33** further `religious_belief bosporan` lines grant it on conditions that are not about the tier — who owns the settlement, what government it has, whether the belief is present at all. These are the conversion and temple rules.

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
| Character trait | `BeingBosporan` |
| Unrest against its own group | **0** |
| Unrest against other groups | **0** |
| Hidden at zero presence | yes |
| Unrest message | “Bosporan culture is causing unrest in this settlement” |

Every one of the 53 beliefs RIS declares sets both multipliers to **0**. No belief in this mod creates unrest against another, whether they share a group or not — the religious tension of the base game is switched off across the board, and what the belief system is used for instead is the numbers above.

## Its group

The **hellenic** group (`hellenic`) holds **13** beliefs. The others are <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/aeolian.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [Aeolian](/Tarnholm/ris-wiki/wiki/religions-aeolian), <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/arcadian.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [Arcadian](/Tarnholm/ris-wiki/wiki/religions-arcadian), <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/cypriot_greek.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [Cypriot Greek](/Tarnholm/ris-wiki/wiki/religions-cypriot_greek), <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/dorian.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [Dorian](/Tarnholm/ris-wiki/wiki/religions-dorian), <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/epirote.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [Epirote](/Tarnholm/ris-wiki/wiki/religions-epirote), <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/greco_bactrian.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [Greco-Bactrian](/Tarnholm/ris-wiki/wiki/religions-greco_bactrian), <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/greek.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [Greek](/Tarnholm/ris-wiki/wiki/religions-greek), <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/indo_greek.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [Indo-Greek](/Tarnholm/ris-wiki/wiki/religions-indo_greek), <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/ionian.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [Ionian](/Tarnholm/ris-wiki/wiki/religions-ionian), <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/macedonian.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [Macedonian](/Tarnholm/ris-wiki/wiki/religions-macedonian), <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/northwest_greek.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [Northwest Greek](/Tarnholm/ris-wiki/wiki/religions-northwest_greek), <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/pamphylian_greek.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [Pamphylian Greek](/Tarnholm/ris-wiki/wiki/religions-pamphylian_greek).

A group has no name of its own in the mod — descr_beliefs.txt declares the token `hellenic` and no text file localises it. No belief carries that token either, so the token is printed as it stands.

---

<!-- TEAM-NOTES -- everything below this line is kept when the wiki is re-imported -->

## Team notes

*Nothing yet. Click **Edit** above and write below the line -- it will survive the next import.*
