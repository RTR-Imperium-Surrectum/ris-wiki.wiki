# <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/dardanian.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> Dardanian

[← all beliefs](/Tarnholm/ris-wiki/wiki/religions) · [all cultures](/Tarnholm/ris-wiki/wiki/cultures) · [all regions](/Tarnholm/ris-wiki/wiki/regions) · [wiki index](/Tarnholm/ris-wiki/wiki/README)

Internal token `dardanian`, in the Illyrian group. **5** of 1,312 regions · named as a people in **5** · **1** faction default to it


## Where it is on the map

**5** of the 1,312 regions carry a `rel_dardanian_…` tag — **0.4%** of the map. What matters is whether it is the **majority** belief in the settlement or a **minority** one. The file records a finer number behind that, and it is not a percentage — the one place it shows is how much `religious_belief` a building generates, which is the table further down.

| Strength | Regions | Share of its regions |
|---|---:|---:|
| Majority | 4 | 80% |
| Minority | 1 | 20% |

<details>
<summary>Majority — 4 regions</summary>

[Anatolike Dardania](/Tarnholm/ris-wiki/wiki/regions-Anatolike_Dardania) · [Dardania](/Tarnholm/ris-wiki/wiki/regions-Dardania) · [Galabria](/Tarnholm/ris-wiki/wiki/regions-Galabria) · [Naissitania](/Tarnholm/ris-wiki/wiki/regions-Naissitania)

</details>

<details>
<summary>Minority — 1 region</summary>

[Axios](/Tarnholm/ris-wiki/wiki/regions-Axios)

</details>

## The people it belongs to

**Dardanian** is named as a people living in **5** regions, 4 of them as the majority. Those shares sum to 100 and are a different measurement from the strength tier above; the two are not comparable.

| Region | Share |
|---|---:|
| [Anatolike Dardania](/Tarnholm/ris-wiki/wiki/regions-Anatolike_Dardania) | 100% |
| [Dardania](/Tarnholm/ris-wiki/wiki/regions-Dardania) | 100% |
| [Galabria](/Tarnholm/ris-wiki/wiki/regions-Galabria) | 100% |
| [Naissitania](/Tarnholm/ris-wiki/wiki/regions-Naissitania) | 70% |
| [Axios](/Tarnholm/ris-wiki/wiki/regions-Axios) | 30% |

Every region that names this people also carries its belief tag, and every region that carries the tag names the people.

## Who follows it

**1** of the 239 factions hold this as their state belief. Between them they hold **3** of the 1,306 settlements the campaign file places.

| Faction | Culture | Provinces |
|---|---|---:|
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/symbols/dardania.png" alt="" width="24" height="24" style="vertical-align:middle"> [Dardania](/Tarnholm/ris-wiki/wiki/factions-dardania) | [Illyrian](/Tarnholm/ris-wiki/wiki/cultures-illyrian) | 3 |

The temples and government levels test a separate list, `faction_religion_dardanian`. It names **1** entry.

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
| [**Large Colony**](/Tarnholm/ris-wiki/wiki/buildings-colony) | Dardanian belief +16 |
| [**Small Colony**](/Tarnholm/ris-wiki/wiki/buildings-colony) | Dardanian belief +8 |

### Spread by conversion — 30 lines

Beyond the tier table, **30** further `religious_belief dardanian` lines grant it on conditions that are not about the tier — who owns the settlement, what government it has, whether the belief is present at all. These are the conversion and temple rules.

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

_**Nothing.** No building level and no recruitment line in the mod is conditioned on a belief. A
belief is a number a settlement carries, not a key that opens anything._

## Unrest and identity

| | |
|---|---|
| Group | Illyrian (`illyrian`) — the buildings file tests this group directly, with `faction_religion_group_illyrian` |
| Character trait | `BeingDardanian` |
| Unrest against its own group | **0** |
| Unrest against other groups | **0** |
| Hidden at zero presence | yes |
| Unrest message | “Dardanian culture is causing unrest in this settlement” |

Every one of the 53 beliefs RIS declares sets both multipliers to **0**. No belief in this mod creates unrest against another, whether they share a group or not — the religious tension of the base game is switched off across the board, and what the belief system is used for instead is the numbers above.

## Its group

The **Illyrian** group (`illyrian`) holds **5** beliefs. The others are <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/delmato_pannonian.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [Delmato-Pannonian](/Tarnholm/ris-wiki/wiki/religions-delmato_pannonian), <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/illyrian.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [Illyrian](/Tarnholm/ris-wiki/wiki/religions-illyrian), <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/liburnian.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [Liburnian](/Tarnholm/ris-wiki/wiki/religions-liburnian), <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/venetic.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [Venetic](/Tarnholm/ris-wiki/wiki/religions-venetic).

A group has no name of its own in the mod — the token `illyrian` is all there is. The name above is the belief of that same token, which is the mod's own.

<!-- TEAM-NOTES -- everything below this line is kept when the wiki is re-imported -->
