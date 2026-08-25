# Cultures

[← all factions](/Tarnholm/ris-wiki/wiki/factions) · [all settlements](/Tarnholm/ris-wiki/wiki/settlements) · [beliefs](/Tarnholm/ris-wiki/wiki/religions) · [wiki index](/Tarnholm/ris-wiki/wiki/README)

Culture is the game's own grouping of its 239 factions, and it is not cosmetic. It settles what a
settlement is drawn with, how far the mod lets it grow, which government levels can be
installed there and a slice of what can be raised. **22** of them exist.

**5** of the 22 carry a name the token would not have produced — `barbarian` is **Gallic**, `carthaginian` is **Phoenician**, `eastern` is **Caucasian**, `w_hellenistic` is **Western Hellenistic**, `e_hellenistic` is **Eastern Hellenistic** — so the token is never printed as a name here. Every name on these pages is the mod's own, from its text files.

<details>
<summary>Where these answers come from</summary>

descr_cultures.txt declares the 22 cultures, descr_sm_factions.txt assigns one to each of the
239 factions, and export_descr_buildings.txt conditions on them — not with a `culture`
keyword, which appears in **0** `requires` expressions in the whole file, but through the
engine's faction list, which takes a culture token as readily as a faction token. Of the
256 distinct tokens inside those lists, 233 are factions, one is `all`, and the remaining
22 are exactly the culture tokens.

</details>

## The 22 cultures

**Provinces** is what the culture's factions hold at turn 0, out of the 1,305 settlements the
campaign file places. **Builds** and **units** are what the mod gates on being of this culture —
what only its factions may put up, and only its factions may raise. **Beliefs** is how many
different state beliefs its factions hold between them: a culture is not a religion here, and
this is the column that shows how far the two come apart.

| Culture | Factions | Provinces | Builds | Units | Beliefs |
|---|---:|---:|---:|---:|---:|
| [Gallic](/Tarnholm/ris-wiki/wiki/cultures-barbarian) | 44 | 104 | 21 | 2 | 2 |
| [Greek](/Tarnholm/ris-wiki/wiki/cultures-greek) | 38 | 76 | 51 | 4 | 6 |
| [Germanic](/Tarnholm/ris-wiki/wiki/cultures-germanic) | 15 | 22 | 18 | 6 | 1 |
| [Roman](/Tarnholm/ris-wiki/wiki/cultures-roman) | 14 | 39 | 69 | 3 | 1 |
| [Celtiberian](/Tarnholm/ris-wiki/wiki/cultures-celtiberian) | 11 | 23 | 21 | 2 | 1 |
| [Scythian](/Tarnholm/ris-wiki/wiki/cultures-scythian) | 11 | 20 | 18 | 2 | 1 |
| [Arab](/Tarnholm/ris-wiki/wiki/cultures-arab) | 10 | 31 | 42 | 3 | 1 |
| [Brittonic](/Tarnholm/ris-wiki/wiki/cultures-brittonic) | 10 | 24 | 18 | 2 | 1 |
| [Iberian](/Tarnholm/ris-wiki/wiki/cultures-iberian) | 10 | 13 | 44 | 2 | 1 |
| [Caucasian](/Tarnholm/ris-wiki/wiki/cultures-eastern) | 9 | 20 | 47 | 3 | 1 |
| [Illyrian](/Tarnholm/ris-wiki/wiki/cultures-illyrian) | 9 | 23 | 26 | 2 | 5 |
| [Thracian](/Tarnholm/ris-wiki/wiki/cultures-thracian) | 9 | 13 | 25 | 3 | 4 |
| [Eastern Hellenistic](/Tarnholm/ris-wiki/wiki/cultures-e_hellenistic) | 8 | 222 | 51 | 4 | 3 |
| [Libyan](/Tarnholm/ris-wiki/wiki/cultures-libyan) | 8 | 514 | 34 | 3 | 2 |
| [Iranian](/Tarnholm/ris-wiki/wiki/cultures-iranian) | 7 | 21 | 47 | 3 | 3 |
| [Anatolian](/Tarnholm/ris-wiki/wiki/cultures-anatolian) | 5 | 2 | 49 | 3 | 5 |
| [Dacian](/Tarnholm/ris-wiki/wiki/cultures-dacian) | 5 | 9 | 18 | 2 | 1 |
| [Phoenician](/Tarnholm/ris-wiki/wiki/cultures-carthaginian) | 5 | 45 | 49 | 3 | 1 |
| [Western Hellenistic](/Tarnholm/ris-wiki/wiki/cultures-w_hellenistic) | 5 | 53 | 51 | 4 | 3 |
| [Ethiopian](/Tarnholm/ris-wiki/wiki/cultures-ethiopian) | 3 | 10 | 35 | 3 | 1 |
| [Indian](/Tarnholm/ris-wiki/wiki/cultures-indian) | 2 | 21 | 47 | 3 | 1 |
| [Egyptian](/Tarnholm/ris-wiki/wiki/cultures-egyptian) | 1 | 0 | 25 | 2 | 1 |

Read the Provinces column with care: **Free Peoples** alone holds **502** settlements — 38% of the map — and descr_sm_factions.txt gives that faction the culture **Libyan**, so every one of them counts on that row. It is unclaimed ground, not a people.

## What the files agree and disagree on

- **All 22 declare the same six-rung ladder** with the same five population figures, and the
  same unrest factors and agent costs. Those are not what tells one culture from another; the
  numbers are on the [settlement size pages](/Tarnholm/ris-wiki/wiki/sizes).
- **8 of the 22 have a block in descr_sm_settlements.txt**, which is the file that gives a
  culture its strategy-map buildings and walls. The other 14 have none, and what their
  settlements are drawn with instead is **not determined** from the mod files.
- **2 of those 8 stop short of the top rung.** Gallic and Scythian declare nothing above City, while descr_cultures.txt gives all 22 cultures a `max settlement level` of Huge city. **The two files contradict each other and this wiki does not resolve it** — which one the engine obeys is not stated anywhere in the mod.
- **Culture does not fix belief.** 13 of the 22 cultures have all their factions on one belief; the rest spread across up to 6. The beliefs are on their [own pages](/Tarnholm/ris-wiki/wiki/religions).

## Sections on every culture page

Who is in it · what its factions believe · what its settlements look like · how far they can
grow · what it lets you build, including government · what it lets you raise · the numbers keyed
on it · its own character in the files.

---

<!-- TEAM-NOTES -- everything below this line is kept when the wiki is re-imported -->

## Team notes

*Nothing yet. Click **Edit** above and write below the line -- it will survive the next import.*
