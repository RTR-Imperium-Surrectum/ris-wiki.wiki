# Retinue

[← wiki index](/Tarnholm/ris-wiki/wiki/README) · [all traits](/Tarnholm/ris-wiki/wiki/traits) · [all factions](/Tarnholm/ris-wiki/wiki/factions)

A character in **RTR: Imperium Surrectum** gathers a retinue — **1,115** followers, keepsakes,
offices and animals that attach themselves to generals, governors and agents and travel
with them. Where a trait is who a character has become, retinue is who and what he keeps
around him, and members can be traded between characters who meet.

<details>
<summary>What counts as retinue a player sees — the tests that were measured</summary>

Unlike the trait file there is **no Hidden flag here** — the ancillary vocabulary has no
concealment marker at all. The candidate tests:

| Candidate test | Entries it keeps |
|---|---:|
| has a display name in export_ancillaries.txt | 1,115 |
| has at least one effect | 1,113 |
| is reachable by an AcquireAncillary trigger | 983 |
| carries a Hidden-style marker | 0 |

Every entry is localised, so the name test selects nothing; the trigger test would drop
**132** real, displayed followers the campaign script hands out (Hanno the Great among
them). So all **1,115** are published, and an entry no trigger grants says so on its page.

</details>

## How retinue works

- **A member arrives by trigger or by script.** 1,798 triggers with 1,800 grant rules bring
  983 of the 1,115; the other 132 come from the campaign script and events.
- **786** members' acquisition is conditioned on the character's traits — the drunkard
  attracts drinking companions, the scholar attracts philosophers. Those pages link both ways.
- **275** are unique: one in the world at a time.
- **844** exclude other members — rival followers who will not share a tent.

## Where to look

| Page | Entries | What is on it |
|---|---:|---|
| [**Priesthoods**](/Tarnholm/ris-wiki/wiki/ancillaries-priesthoods) | 285 | one priest or priestess per cult and city |

### The dictionary — every other member, by first letter

| | | | | |
|---|---|---|---|---|
| [**A**](/Tarnholm/ris-wiki/wiki/ancillaries-a) · 74 | [**B**](/Tarnholm/ris-wiki/wiki/ancillaries-b) · 29 | [**C**](/Tarnholm/ris-wiki/wiki/ancillaries-c) · 70 | [**D**](/Tarnholm/ris-wiki/wiki/ancillaries-d) · 33 | [**E**](/Tarnholm/ris-wiki/wiki/ancillaries-e) · 42 |
| [**F**](/Tarnholm/ris-wiki/wiki/ancillaries-f) · 21 | [**G**](/Tarnholm/ris-wiki/wiki/ancillaries-g) · 48 | [**H**](/Tarnholm/ris-wiki/wiki/ancillaries-h) · 59 | [**I**](/Tarnholm/ris-wiki/wiki/ancillaries-i) · 29 | [**J**](/Tarnholm/ris-wiki/wiki/ancillaries-j) · 3 |
| [**K**](/Tarnholm/ris-wiki/wiki/ancillaries-k) · 4 | [**L**](/Tarnholm/ris-wiki/wiki/ancillaries-l) · 36 | [**M**](/Tarnholm/ris-wiki/wiki/ancillaries-m) · 55 | [**N**](/Tarnholm/ris-wiki/wiki/ancillaries-n) · 18 | [**O**](/Tarnholm/ris-wiki/wiki/ancillaries-o) · 13 |
| [**P**](/Tarnholm/ris-wiki/wiki/ancillaries-p) · 79 | [**Q**](/Tarnholm/ris-wiki/wiki/ancillaries-q) · 8 | [**R**](/Tarnholm/ris-wiki/wiki/ancillaries-r) · 16 | [**S**](/Tarnholm/ris-wiki/wiki/ancillaries-s) · 88 | [**T**](/Tarnholm/ris-wiki/wiki/ancillaries-t) · 49 |
| [**U**](/Tarnholm/ris-wiki/wiki/ancillaries-u) · 1 | [**V**](/Tarnholm/ris-wiki/wiki/ancillaries-v) · 18 | [**W**](/Tarnholm/ris-wiki/wiki/ancillaries-w) · 22 | [**X**](/Tarnholm/ris-wiki/wiki/ancillaries-x) · 4 | [**Y**](/Tarnholm/ris-wiki/wiki/ancillaries-y) · 1 |
| [**Z**](/Tarnholm/ris-wiki/wiki/ancillaries-z) · 10 |

## What retinue touches

| Stat | Effect lines |
|---|---:|
| Influence | 387 |
| Management | 280 |
| Command | 178 |
| Law | 149 |
| Naval Command | 115 |
| Trading | 93 |
| Troop Morale | 92 |
| Unrest | 91 |
| Fertility | 68 |
| Personal Security | 59 |
| Training Units | 58 |
| Farming | 54 |

<details>
<summary>Where these answers come from</summary>

export_descr_ancillaries.txt declares every member, its effects and the triggers that grant
it; display names and descriptions are text/export_ancillaries.txt (UTF-16LE) — the
ancillaries' own text file, not export_vnvs.txt — keyed `{token}`, `{token_desc}`,
`{token_effects_desc}`. Portraits are the mod's ui/ancillaries art, converted as-is. Effect
attribute names are the engine's UI strings and exist in no mod text file, so they are
rendered from the token. Where a description has no text entry the page says **not
determined** rather than inventing one.

</details>

---

<!-- TEAM-NOTES -- everything below this line is kept when the wiki is re-imported -->

## Team notes

*Nothing yet. Click **Edit** above and write below the line -- it will survive the next import.*
