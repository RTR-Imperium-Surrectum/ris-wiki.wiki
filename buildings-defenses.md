# Walls

[← all buildings](/Tarnholm/ris-wiki/wiki/buildings) · [wiki index](/Tarnholm/ris-wiki/wiki/README)

5 levels, each replacing the one before it — you upgrade in place rather than building alongside.

**Wooden Palisade → Small Stone Wall → Stone Wall → Large Stone Wall → Epic Stone Wall**

Pictures are the game's own building art. Where a culture ships none of its own, the game falls back to another culture's, and that is what is shown here.


## Levels at a glance

| | Level | Cost | Build time | Minimum settlement | Upgrades to |
|:-:|---|---:|---:|---|---|
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/roman__wooden_pallisade.png" alt="" width="56"> | [Wooden Palisade](#wooden-palisade) | 1,800 | 4 | town | Small Stone Wall |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/roman__wooden_wall.png" alt="" width="56"> | [Small Stone Wall](#small-stone-wall) | 3,000 | 6 | large town | Stone Wall |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/roman__stone_wall.png" alt="" width="56"> | [Stone Wall](#stone-wall) | 8,000 | 8 | city | Large Stone Wall |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/roman__large_stone_wall.png" alt="" width="56"> | [Large Stone Wall](#large-stone-wall) | 12,000 | 10 | large city | Epic Stone Wall |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/roman__epic_stone_wall.png" alt="" width="56"> | [Epic Stone Wall](#epic-stone-wall) | 18,000 | 12 | huge city | — |

Costs in denarii, build time in turns.

## Wooden Palisade

![Wooden Palisade](https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/art/roman__wooden_pallisade.png)

A wall of logs around a settlement gives a comforting sense of security, but it cannot delay attackers for very long. It's enough to keep livestock from straying at night. That said a palisade like this is cheap and easy to erect even for an unskilled work force. It will help make a settlement feel like a homely place where people live, work and prosper.

_Wording varies by culture: 4 versions of this description exist in the game files._

| | |
|---|---|
| Cost | 1,800 denarii |
| Build time | 4 turns |
| Minimum settlement | town |
| Upgrades to | Small Stone Wall |

**Requirements** — all of these must hold before this level can be built.

- any faction
- the region does not have the hidden resource `nobuild` (`nobuilding`)
- Government Building

<details>
<summary>Show the condition as the game files write it</summary>

- `factions { all, } and nobuilding and requires_gov`

</details>

**What it does**

- walls at level 0
- towers at level 1
- -3 taxable income _(player only)_

<details>
<summary>Show 1 effect that apply only in the circumstances shown</summary>

- -3 taxable income — only when `building_present_min_level defenses wooden_pallisade and not is_player`

</details>

## Small Stone Wall

![Small Stone Wall](https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/art/roman__wooden_wall.png)

**A rough wooden wall is a better defence than a crude palisade, but it is not likely to present much of a problem to attackers.**

Relatively easy to construct with a skilled workforce, this minor stone wall offers a modest but reliable protection, combining mortared stonework with timber reinforcements. While not as imposing as true stone fortifications, these defenses will slow down all but the most determined attackers. Raiders and opportunistic forces will find them a serious obstacle, but a well-equipped army with siege equipment will, however, break the wall down sooner rather than later.

These walls represent a settlement's growing prosperity, a step beyond simple wooden barriers toward proper fortifications. The stonework, though basic, keeps locals and their livestock safe at night and gives a sense of permanence to a town. Improving the walls also adds grain stores to extend the time a settlement can resist a siege.

_Wording varies by culture: 4 versions of this description exist in the game files._

| | |
|---|---|
| Cost | 3,000 denarii |
| Build time | 6 turns |
| Minimum settlement | large town |
| Upgrades to | Stone Wall |

**Requirements** — all of these must hold before this level can be built.

- any faction
- the region does not have the hidden resource `nobuild` (`nobuilding`)
- Government Building

<details>
<summary>Show the condition as the game files write it</summary>

- `factions { all, } and nobuilding and requires_gov`

</details>

**What it does**

- walls at level 1
- gate strength 1
- towers at level 1
- -6 taxable income _(player only)_

<details>
<summary>Show 2 effects that apply only in the circumstances shown</summary>

- +1 public order (law) — only when `is_toggled "settlement condition"`
- -6 taxable income — only when `building_present_min_level defenses wooden_wall and not is_player`

</details>

## Stone Wall

![Stone Wall](https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/art/roman__stone_wall.png)

**Stone walls are fairly substantial and give a degree of security to a town, but truly determined attackers will be able to breach them.**

Stone walls are fairly substantial but truly determined attackers will be able to breach them. With towers and gatehouses, these are formidable defences but not completely impregnable.

The need for security - and Roman pride - will mean that stone walls are desirable. These are defences that can protect the local people and offer protection to rural folk who flee from raiders. Improving the walls also adds grain stores to extend the time a settlement can resist a siege.

_Wording varies by culture: 5 versions of this description exist in the game files._

| | |
|---|---|
| Cost | 8,000 denarii |
| Build time | 8 turns |
| Minimum settlement | city |
| Upgrades to | Large Stone Wall |

**Requirements** — all of these must hold before this level can be built.

- any faction
- the region does not have the hidden resource `nobuild` (`nobuilding`)
- Government Building

<details>
<summary>Show the condition as the game files write it</summary>

- `factions { all, } and nobuilding and requires_gov`

</details>

**What it does**

- walls at level 2
- towers at level 1
- gate defences 1
- gate strength 1
- -9 taxable income _(player only)_

<details>
<summary>Show 2 effects that apply only in the circumstances shown</summary>

- +1 public order (law) — only when `is_toggled "settlement condition"`
- -9 taxable income — only when `building_present_min_level defenses stone_wall and not is_player`

</details>

## Large Stone Wall

![Large Stone Wall](https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/art/roman__large_stone_wall.png)

**Large walls are substantial, and even organised enemies will have a hard time scaling them or breaking into the city.**

Large stone walls are substantial with strong towers and gatehouses. Even organised enemies will have a hard time scaling them or breaking into the city and will need time and specialised siege equipment to succeed.

Improving the walls also adds grain stores to extend the time a settlement can resist a siege. The wall is, however, expensive and time consuming to construct. Usually only prestigious or rich towns are worth protecting, they are monuments to the governors who build them!

| | |
|---|---|
| Cost | 12,000 denarii |
| Build time | 10 turns |
| Minimum settlement | large city |
| Upgrades to | Epic Stone Wall |

**Requirements** — all of these must hold before this level can be built.

- your faction is one of 15 factions, listed in the condition below
- the region does not have the hidden resource `nobuild` (`nobuilding`)
- Government Building

<details>
<summary>Show the condition as the game files write it</summary>

- `factions { carthaginian, iberian, libyan, eastern, anatolian, iranian, arab, ethiopian, indian, parni, egyptian, greek, w_hellenistic, e_hellenistic, roman, } and nobuilding and requires_gov`

</details>

**What it does**

- walls at level 3
- towers at level 1
- gate defences 2
- gate strength 2
- -13 taxable income _(player only)_

<details>
<summary>Show 2 effects that apply only in the circumstances shown</summary>

- +2 public order (law) — only when `is_toggled "settlement condition"`
- -13 taxable income — only when `building_present_min_level defenses large_stone_wall and not is_player`

</details>

## Epic Stone Wall

![Epic Stone Wall](https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/art/roman__epic_stone_wall.png)

**These awesome walls will present all attackers with an apparently impregnable barrier when assaulting a protected city.**

These awesome walls are an extremely strong array of towers, gatehouses and battlements. They are difficult to breach - almost impossible without the right equipment - and a severe stumbling block to the plans of any conqueror. Raiding armies will sometimes turn back rather than futilely waste their time in front of such defences!

Improving the walls also adds grain stores to extend the time a settlement can resist a siege. Construction of these walls is slow and immensely expensive, making them unlikely to be used except to protect capitals and cities of enormous wealth and importance.

| | |
|---|---|
| Cost | 18,000 denarii |
| Build time | 12 turns |
| Minimum settlement | huge city |

**Requirements** — all of these must hold before this level can be built.

- your faction is one of 15 factions, listed in the condition below
- the region does not have the hidden resource `nobuild` (`nobuilding`)
- Government Building

<details>
<summary>Show the condition as the game files write it</summary>

- `factions { carthaginian, iberian, libyan, eastern, anatolian, iranian, arab, ethiopian, indian, parni, egyptian, greek, w_hellenistic, e_hellenistic, roman, } and nobuilding and requires_gov`

</details>

**What it does**

- walls at level 4
- towers at level 2
- gate defences 2
- gate strength 2
- -18 taxable income _(player only)_

<details>
<summary>Show 2 effects that apply only in the circumstances shown</summary>

- +2 public order (law) — only when `is_toggled "settlement condition"`
- -18 taxable income — only when `building_present_min_level defenses epic_stone_wall and not is_player`

</details>


<details>
<summary>What the shorthands in those conditions stand for (2)</summary>

These are the mod's own, quoted from the game files unchanged.

| Shorthand | Stands for |
|---|---|
| `nobuilding` | `not hidden_resource nobuild` |
| `requires_gov` | `building_present governmentA or building_present governmentB or building_present governmentC or building_present governmentD or not is_player` |

</details>

<!-- TEAM-NOTES -- everything below this line is kept when the wiki is re-imported -->
