# <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/triballian.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> Triballian

[← all beliefs](/Tarnholm/ris-wiki/wiki/religions) · [all cultures](/Tarnholm/ris-wiki/wiki/cultures) · [all regions](/Tarnholm/ris-wiki/wiki/regions) · [wiki index](/Tarnholm/ris-wiki/wiki/README)

Internal token `triballian`, in the Thracian group. **4** of 1,311 regions · named as a people in **8** · **1** faction default to it

<details>
<summary>Where these answers come from</summary>

descr_beliefs.txt declares the belief, its pip and its localised name. **Where it is** is the `rel_<belief>_<tier>` tag on a region's tag line in descr_regions.txt — the trailing digit is a 1-4 strength tier and never a percentage. **Who the people are** is that same file's ancestry field, whose shares do sum to 100. **Who follows it** is stated twice, by descr_sm_factions.txt's `default religion` and by export_descr_buildings.txt's `faction_religion_<belief>` alias, and where the two disagree both are shown. **What the mod does with it** is read off export_descr_buildings.txt, with the clauses that GENERATE the belief kept apart from the clauses the belief GATES.

</details>

## Where it is on the map

**4** of the 1,311 regions carry a `rel_triballian_…` tag — **0.3%** of the map. What matters is whether it is the **majority** belief in the settlement or a **minority** one. The file records a finer number behind that, and it is not a percentage — the one place it shows is how much `religious_belief` a building generates, which is the table further down.

| Strength | Regions | Share of its regions |
|---|---:|---:|
| Majority | 2 | 50% |
| Minority | 2 | 50% |

<details>
<summary>Majority — 2 regions</summary>

[Hesperos Triballia](/Tarnholm/ris-wiki/wiki/regions-Hesperos_Triballia) · [Triballia](/Tarnholm/ris-wiki/wiki/regions-Triballia)

</details>

<details>
<summary>Minority — 2 regions</summary>

[Koilaletia](/Tarnholm/ris-wiki/wiki/regions-Koilaletia) · [Treria-Tilataia](/Tarnholm/ris-wiki/wiki/regions-Treria-Tilataia)

</details>

## The people it belongs to

descr_regions.txt names **Triballian** as a people living in **8** regions, 2 of them as the majority. Those shares come from the region's own ancestry field, which sums to 100 — they are a different measurement from the strength tier above and are not comparable with it.

| Region | Share |
|---|---:|
| [Hesperos Triballia](/Tarnholm/ris-wiki/wiki/regions-Hesperos_Triballia) | 85% |
| [Triballia](/Tarnholm/ris-wiki/wiki/regions-Triballia) | 75% |
| [Koilaletia](/Tarnholm/ris-wiki/wiki/regions-Koilaletia) | 20% |
| [Treria-Tilataia](/Tarnholm/ris-wiki/wiki/regions-Treria-Tilataia) | 15% |
| [Ratiariai](/Tarnholm/ris-wiki/wiki/regions-Ratiariai) | 10% |
| [Artakia](/Tarnholm/ris-wiki/wiki/regions-Artakia) | 5% |
| [Bessike](/Tarnholm/ris-wiki/wiki/regions-Bessike) | 5% |
| [Skaia](/Tarnholm/ris-wiki/wiki/regions-Skaia) | 5% |

The two vocabularies do not line up exactly. **4** regions name this people but carry no belief tag for it — [Ratiariai](/Tarnholm/ris-wiki/wiki/regions-Ratiariai), [Bessike](/Tarnholm/ris-wiki/wiki/regions-Bessike), [Skaia](/Tarnholm/ris-wiki/wiki/regions-Skaia), [Artakia](/Tarnholm/ris-wiki/wiki/regions-Artakia). **0** carry the tag without naming the people. Which of the two the mod means as authoritative is **not determined**; both are shown.

## Who follows it

**1** of the 239 factions in descr_sm_factions.txt carry `"default religion": "triballian"`. Between them they hold **2** of the 1,305 settlements the campaign file places.

| Faction | Culture | Provinces |
|---|---|---:|
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/symbols/triballi.png" alt="" width="24" height="24" style="vertical-align:middle"> [Triballi](/Tarnholm/ris-wiki/wiki/factions-triballi) | [Thracian](/Tarnholm/ris-wiki/wiki/cultures-thracian) | 2 |

export_descr_buildings.txt answers the same question separately, with `alias faction_religion_triballian`, and that alias is what the temples and government levels actually test. It names **1** entry.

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
| [**Large Colony**](/Tarnholm/ris-wiki/wiki/buildings-colony) | Triballian belief +16 |
| [**Small Colony**](/Tarnholm/ris-wiki/wiki/buildings-colony) | Triballian belief +8 |

### Spread by conversion — 30 lines

Beyond the tier table, **30** further `religious_belief triballian` lines grant it on conditions that are not about the tier — who owns the settlement, what government it has, whether the belief is present at all. These are the conversion and temple rules.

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
| Group | Thracian (`thracian`) — the buildings file tests this group directly, with `faction_religion_group_thracian` |
| Character trait | `BeingTriballian` |
| Unrest against its own group | **0** |
| Unrest against other groups | **0** |
| Hidden at zero presence | yes |
| Unrest message | “Triballian culture is causing unrest in this settlement” |

Every one of the 53 beliefs RIS declares sets both multipliers to **0**. No belief in this mod creates unrest against another, whether they share a group or not — the religious tension of the base game is switched off across the board, and what the belief system is used for instead is the numbers above.

## Its group

The **Thracian** group (`thracian`) holds **4** beliefs. The others are <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/bithynian.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [Bithynian](/Tarnholm/ris-wiki/wiki/religions-bithynian), <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/paeonian.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [Paeonian](/Tarnholm/ris-wiki/wiki/religions-paeonian), <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/thracian.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [Thracian](/Tarnholm/ris-wiki/wiki/religions-thracian).

A group has no name of its own in the mod — descr_beliefs.txt declares the token `thracian` and no text file localises it. The name above is the belief of that same token, which is the mod's own.

---

<!-- TEAM-NOTES -- everything below this line is kept when the wiki is re-imported -->

## Team notes

*Nothing yet. Click **Edit** above and write below the line -- it will survive the next import.*
