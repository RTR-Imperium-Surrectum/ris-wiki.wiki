# <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/mesopotamian.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> Mesopotamian

[← all beliefs](/Tarnholm/ris-wiki/wiki/religions) · [all cultures](/Tarnholm/ris-wiki/wiki/cultures) · [all regions](/Tarnholm/ris-wiki/wiki/regions) · [wiki index](/Tarnholm/ris-wiki/wiki/README)

Internal token `mesopotamian`, in the Mesopotamian group. **17** of 1,311 regions · named as a people in **18** · **1** faction default to it

<details>
<summary>Where these answers come from</summary>

descr_beliefs.txt declares the belief, its pip and its localised name. **Where it is** is the `rel_<belief>_<tier>` tag on a region's tag line in descr_regions.txt — the trailing digit is a 1-4 strength tier and never a percentage. **Who the people are** is that same file's ancestry field, whose shares do sum to 100. **Who follows it** is stated twice, by descr_sm_factions.txt's `default religion` and by export_descr_buildings.txt's `faction_religion_<belief>` alias, and where the two disagree both are shown. **What the mod does with it** is read off export_descr_buildings.txt, with the clauses that GENERATE the belief kept apart from the clauses the belief GATES.

</details>

## Where it is on the map

**17** of the 1,311 regions carry a `rel_mesopotamian_…` tag — **1.3%** of the map. What matters is whether it is the **majority** belief in the settlement or a **minority** one. The file records a finer number behind that, and it is not a percentage — the one place it shows is how much `religious_belief` a building generates, which is the table further down.

| Strength | Regions | Share of its regions |
|---|---:|---:|
| Majority | 12 | 71% |
| Minority | 5 | 29% |

<details>
<summary>Majority — 12 regions</summary>

[Ankobaritis](/Tarnholm/ris-wiki/wiki/regions-Ankobaritis) · [Apolloniatis-Mesopotamia](/Tarnholm/ris-wiki/wiki/regions-Apolloniatis-Mesopotamia) · [Babylonia](/Tarnholm/ris-wiki/wiki/regions-Babylonia) · [Boreia Sittakene](/Tarnholm/ris-wiki/wiki/regions-Boreia_Sittakene) · [Dytike Apolloniatis](/Tarnholm/ris-wiki/wiki/regions-Dytike_Apolloniatis) · [Elymais](/Tarnholm/ris-wiki/wiki/regions-Elymais) · [Mesopotamia](/Tarnholm/ris-wiki/wiki/regions-Mesopotamia) · [Nippour](/Tarnholm/ris-wiki/wiki/regions-Nippour) · [Notia Charakene](/Tarnholm/ris-wiki/wiki/regions-Notia_Charakene) · [Orchoe](/Tarnholm/ris-wiki/wiki/regions-Orchoe) · [Sittakene](/Tarnholm/ris-wiki/wiki/regions-Sittakene) · [Sousiane](/Tarnholm/ris-wiki/wiki/regions-Sousiane)

</details>

<details>
<summary>Minority — 5 regions</summary>

[Ano Persia](/Tarnholm/ris-wiki/wiki/regions-Ano_Persia) · [Charakene](/Tarnholm/ris-wiki/wiki/regions-Charakene) · [Kauchabenia](/Tarnholm/ris-wiki/wiki/regions-Kauchabenia) · [Ninawa](/Tarnholm/ris-wiki/wiki/regions-Ninawa) · [Paralia Chaldaia](/Tarnholm/ris-wiki/wiki/regions-Paralia_Chaldaia)

</details>

## The people it belongs to

descr_regions.txt names **Mesopotamian** as a people living in **18** regions, 11 of them as the majority. Those shares come from the region's own ancestry field, which sums to 100 — they are a different measurement from the strength tier above and are not comparable with it.

<details>
<summary>Where its people live (18)</summary>

| Region | Share |
|---|---:|
| [Babylonia](/Tarnholm/ris-wiki/wiki/regions-Babylonia) | 100% |
| [Dytike Apolloniatis](/Tarnholm/ris-wiki/wiki/regions-Dytike_Apolloniatis) | 100% |
| [Boreia Sittakene](/Tarnholm/ris-wiki/wiki/regions-Boreia_Sittakene) | 90% |
| [Orchoe](/Tarnholm/ris-wiki/wiki/regions-Orchoe) | 85% |
| [Ankobaritis](/Tarnholm/ris-wiki/wiki/regions-Ankobaritis) | 80% |
| [Sousiane](/Tarnholm/ris-wiki/wiki/regions-Sousiane) | 80% |
| [Mesopotamia](/Tarnholm/ris-wiki/wiki/regions-Mesopotamia) | 75% |
| [Nippour](/Tarnholm/ris-wiki/wiki/regions-Nippour) | 70% |
| [Notia Charakene](/Tarnholm/ris-wiki/wiki/regions-Notia_Charakene) | 60% |
| [Elymais](/Tarnholm/ris-wiki/wiki/regions-Elymais) | 50% |
| [Sittakene](/Tarnholm/ris-wiki/wiki/regions-Sittakene) | 50% |
| [Ninawa](/Tarnholm/ris-wiki/wiki/regions-Ninawa) | 40% |
| [Apolloniatis-Mesopotamia](/Tarnholm/ris-wiki/wiki/regions-Apolloniatis-Mesopotamia) | 35% |
| [Charakene](/Tarnholm/ris-wiki/wiki/regions-Charakene) | 35% |
| [Paralia Chaldaia](/Tarnholm/ris-wiki/wiki/regions-Paralia_Chaldaia) | 30% |
| [Kauchabenia](/Tarnholm/ris-wiki/wiki/regions-Kauchabenia) | 20% |
| [Ano Persia](/Tarnholm/ris-wiki/wiki/regions-Ano_Persia) | 10% |
| [Chaldaia](/Tarnholm/ris-wiki/wiki/regions-Chaldaia) | 10% |

</details>

The two vocabularies do not line up exactly. **1** region names this people but carries no belief tag for it — [Chaldaia](/Tarnholm/ris-wiki/wiki/regions-Chaldaia). **0** carry the tag without naming the people. Which of the two the mod means as authoritative is **not determined**; both are shown.

## Who follows it

**1** of the 239 factions in descr_sm_factions.txt carry `"default religion": "mesopotamian"`. Between them they hold **4** of the 1,305 settlements the campaign file places.

| Faction | Culture | Provinces |
|---|---|---:|
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/symbols/characene.png" alt="" width="24" height="24" style="vertical-align:middle"> [Characene](/Tarnholm/ris-wiki/wiki/factions-characene) | [Iranian](/Tarnholm/ris-wiki/wiki/cultures-iranian) | 4 |

export_descr_buildings.txt answers the same question separately, with `alias faction_religion_mesopotamian`, and that alias is what the temples and government levels actually test. It names **1** entry.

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
| [**Large Colony**](/Tarnholm/ris-wiki/wiki/buildings-colony) | Mesopotamian belief +16 |
| [**Small Colony**](/Tarnholm/ris-wiki/wiki/buildings-colony) | Mesopotamian belief +8 |

### Spread by conversion — 32 lines

Beyond the tier table, **32** further `religious_belief mesopotamian` lines grant it on conditions that are not about the tier — who owns the settlement, what government it has, whether the belief is present at all. These are the conversion and temple rules.

| Where | Lines | Amounts |
|---|---:|---|
| [**Shrine**](/Tarnholm/ris-wiki/wiki/buildings-temples_standard), [**Temple**](/Tarnholm/ris-wiki/wiki/buildings-temples_standard), [**Large Temple**](/Tarnholm/ris-wiki/wiki/buildings-temples_standard), [**Awesome Temple**](/Tarnholm/ris-wiki/wiki/buildings-temples_standard), [**Pantheion**](/Tarnholm/ris-wiki/wiki/buildings-temples_standard) | 11 | +1, +2, +4, +6, +8, +10 |
| [**Small Colony**](/Tarnholm/ris-wiki/wiki/buildings-colony), [**Large Colony**](/Tarnholm/ris-wiki/wiki/buildings-colony) | 6 | +2, +6, +8, +10, +16 |
| [**Racing Course (Leisure)**](/Tarnholm/ris-wiki/wiki/buildings-racing_stadium), [**Stadion (Leisure)**](/Tarnholm/ris-wiki/wiki/buildings-racing_stadium), [**Hippodrome (Leisure)**](/Tarnholm/ris-wiki/wiki/buildings-racing_stadium), [**Huge Hippodrome (Leisure)**](/Tarnholm/ris-wiki/wiki/buildings-racing_stadium) | 4 | +1, +2 |
| [**Town Theatre (Leisure)**](/Tarnholm/ris-wiki/wiki/buildings-theatres), [**Odeon (Leisure)**](/Tarnholm/ris-wiki/wiki/buildings-theatres), [**Theatre (Leisure)**](/Tarnholm/ris-wiki/wiki/buildings-theatres), [**Great Theatre (Leisure)**](/Tarnholm/ris-wiki/wiki/buildings-theatres) | 4 | +2, +5, +7 |
| [**Small School (Civic)**](/Tarnholm/ris-wiki/wiki/buildings-academic), [**Academy (Civic)**](/Tarnholm/ris-wiki/wiki/buildings-academic), [**Great Academy (Civic)**](/Tarnholm/ris-wiki/wiki/buildings-academic) | 3 | +1, +2, +3 |
| [**Court of Law (Civic)**](/Tarnholm/ris-wiki/wiki/buildings-justice_court), [**Magnificent Court of Law (Civic)**](/Tarnholm/ris-wiki/wiki/buildings-justice_court) | 2 | +1, +2 |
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
| Group | Mesopotamian (`mesopotamian`) |
| Character trait | `BeingMesopotamian` |
| Unrest against its own group | **0** |
| Unrest against other groups | **0** |
| Hidden at zero presence | yes |
| Unrest message | “Mesopotamian culture is causing unrest in this settlement” |

Every one of the 53 beliefs RIS declares sets both multipliers to **0**. No belief in this mod creates unrest against another, whether they share a group or not — the religious tension of the base game is switched off across the board, and what the belief system is used for instead is the numbers above.

## Its group

The **Mesopotamian** group (`mesopotamian`) holds this belief alone — no other belief in descr_beliefs.txt names it.

---

<!-- TEAM-NOTES -- everything below this line is kept when the wiki is re-imported -->

## Team notes

*Nothing yet. Click **Edit** above and write below the line -- it will survive the next import.*
