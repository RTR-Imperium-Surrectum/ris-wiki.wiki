# <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/baltic.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> Baltic

[← all beliefs](/Tarnholm/ris-wiki/wiki/religions) · [all cultures](/Tarnholm/ris-wiki/wiki/cultures) · [all regions](/Tarnholm/ris-wiki/wiki/regions) · [wiki index](/Tarnholm/ris-wiki/wiki/README)

Internal token `baltic`, in the Baltic group. **14** of 1,311 regions · named as a people in **14** · **0** factions default to it

<details>
<summary>Where these answers come from</summary>

descr_beliefs.txt declares the belief, its pip and its localised name. **Where it is** is the `rel_<belief>_<tier>` tag on a region's tag line in descr_regions.txt — the trailing digit is a 1-4 strength tier and never a percentage. **Who the people are** is that same file's ancestry field, whose shares do sum to 100. **Who follows it** is stated twice, by descr_sm_factions.txt's `default religion` and by export_descr_buildings.txt's `faction_religion_<belief>` alias, and where the two disagree both are shown. **What the mod does with it** is read off export_descr_buildings.txt, with the clauses that GENERATE the belief kept apart from the clauses the belief GATES.

</details>

## Where it is on the map

**14** of the 1,311 regions carry a `rel_baltic_…` tag — **1.1%** of the map. What matters is whether it is the **majority** belief in the settlement or a **minority** one. The file records a finer number behind that, and it is not a percentage — the one place it shows is how much `religious_belief` a building generates, which is the table further down.

| Strength | Regions | Share of its regions |
|---|---:|---:|
| Majority | 12 | 86% |
| Minority | 2 | 14% |

<details>
<summary>Majority — 12 regions</summary>

[Aestia](/Tarnholm/ris-wiki/wiki/regions-Aestia) · [Borouskia-Pagyritaia](/Tarnholm/ris-wiki/wiki/regions-Borouskia-Pagyritaia) · [Carbonia-Salia](/Tarnholm/ris-wiki/wiki/regions-Carbonia-Salia) · [Careotaea-Stavania](/Tarnholm/ris-wiki/wiki/regions-Careotaea-Stavania) · [Finnia](/Tarnholm/ris-wiki/wiki/regions-Finnia) · [Galindia](/Tarnholm/ris-wiki/wiki/regions-Galindia) · [Igyllionia](/Tarnholm/ris-wiki/wiki/regions-Igyllionia) · [Insula Osiorum](/Tarnholm/ris-wiki/wiki/regions-Insula_Osiorum) · [Melanchlainia](/Tarnholm/ris-wiki/wiki/regions-Melanchlainia) · [Sudenia](/Tarnholm/ris-wiki/wiki/regions-Sudenia) · [Veltaea](/Tarnholm/ris-wiki/wiki/regions-Veltaea) · [Venedia](/Tarnholm/ris-wiki/wiki/regions-Venedia)

</details>

<details>
<summary>Minority — 2 regions</summary>

[Akibia-Sauaria](/Tarnholm/ris-wiki/wiki/regions-Akibia-Sauaria) · [Naskia](/Tarnholm/ris-wiki/wiki/regions-Naskia)

</details>

## The people it belongs to

descr_regions.txt names **Baltic** as a people living in **14** regions, 12 of them as the majority. Those shares come from the region's own ancestry field, which sums to 100 — they are a different measurement from the strength tier above and are not comparable with it.

<details>
<summary>Where its people live (14)</summary>

| Region | Share |
|---|---:|
| [Aestia](/Tarnholm/ris-wiki/wiki/regions-Aestia) | 100% |
| [Carbonia-Salia](/Tarnholm/ris-wiki/wiki/regions-Carbonia-Salia) | 100% |
| [Careotaea-Stavania](/Tarnholm/ris-wiki/wiki/regions-Careotaea-Stavania) | 100% |
| [Finnia](/Tarnholm/ris-wiki/wiki/regions-Finnia) | 100% |
| [Galindia](/Tarnholm/ris-wiki/wiki/regions-Galindia) | 100% |
| [Igyllionia](/Tarnholm/ris-wiki/wiki/regions-Igyllionia) | 100% |
| [Insula Osiorum](/Tarnholm/ris-wiki/wiki/regions-Insula_Osiorum) | 100% |
| [Sudenia](/Tarnholm/ris-wiki/wiki/regions-Sudenia) | 100% |
| [Veltaea](/Tarnholm/ris-wiki/wiki/regions-Veltaea) | 100% |
| [Venedia](/Tarnholm/ris-wiki/wiki/regions-Venedia) | 100% |
| [Borouskia-Pagyritaia](/Tarnholm/ris-wiki/wiki/regions-Borouskia-Pagyritaia) | 95% |
| [Melanchlainia](/Tarnholm/ris-wiki/wiki/regions-Melanchlainia) | 60% |
| [Naskia](/Tarnholm/ris-wiki/wiki/regions-Naskia) | 40% |
| [Akibia-Sauaria](/Tarnholm/ris-wiki/wiki/regions-Akibia-Sauaria) | 20% |

</details>

Every region that names this people also carries its belief tag, and every region that carries the tag names the people.

## Who follows it

_No faction states this as its default religion. All 239 faction blocks were read and 239 `default religion` lines found._

export_descr_buildings.txt answers the same question separately, with `alias faction_religion_baltic`, and that alias is what the temples and government levels actually test. It names **1** entry.

**The two files disagree, and this page does not resolve it.** The alias names [Venedae](/Tarnholm/ris-wiki/wiki/factions-venedae), whose faction block gives a different default religion.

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
| [**Large Colony**](/Tarnholm/ris-wiki/wiki/buildings-colony) | Baltic belief +16 |
| [**Small Colony**](/Tarnholm/ris-wiki/wiki/buildings-colony) | Baltic belief +8 |

### Spread by conversion — 30 lines

Beyond the tier table, **30** further `religious_belief baltic` lines grant it on conditions that are not about the tier — who owns the settlement, what government it has, whether the belief is present at all. These are the conversion and temple rules.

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
| Group | Baltic (`baltic`) |
| Character trait | `BeingBaltic` |
| Unrest against its own group | **0** |
| Unrest against other groups | **0** |
| Hidden at zero presence | yes |
| Unrest message | “Baltic culture is causing unrest in this settlement” |

Every one of the 53 beliefs RIS declares sets both multipliers to **0**. No belief in this mod creates unrest against another, whether they share a group or not — the religious tension of the base game is switched off across the board, and what the belief system is used for instead is the numbers above.

## Its group

The **Baltic** group (`baltic`) holds this belief alone — no other belief in descr_beliefs.txt names it.

---

<!-- TEAM-NOTES -- everything below this line is kept when the wiki is re-imported -->

## Team notes

*Nothing yet. Click **Edit** above and write below the line -- it will survive the next import.*
