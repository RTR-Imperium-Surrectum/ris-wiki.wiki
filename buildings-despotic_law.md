# Execution Square

[← all buildings](/Tarnholm/ris-wiki/wiki/buildings) · [wiki index](/Tarnholm/ris-wiki/wiki/README)

3 levels, each replacing the one before it — you upgrade in place rather than building alongside.

**Execution Square → Secret Police HQ → Secret Police Network**

Pictures are the game's own building art. Where a culture ships none of its own, the game falls back to another culture's, and that is what is shown here.


## Levels at a glance

| | Level | Cost | Build time | Minimum settlement | Upgrades to |
|:-:|---|---:|---:|---|---|
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/eastern__execution_square.png" alt="" width="56"> | [Execution Square](#execution-square) | 4,000 | 4 | city | Secret Police HQ |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/eastern__secret_police_hq.png" alt="" width="56"> | [Secret Police HQ](#secret-police-hq) | 8,000 | 6 | large city | Secret Police Network |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/eastern__secret_police_network.png" alt="" width="56"> | [Secret Police Network](#secret-police-network) | 14,000 | 8 | huge city | — |

Costs in denarii, build time in turns.

## Execution Square

![Execution Square](https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/art/eastern__execution_square.png)

**An Execution Square does much to quell all rebellious spirits. Fear is a splendid way of ensuring public loyalty.**

removed

| | |
|---|---|
| Cost | 4,000 denarii |
| Build time | 4 turns |
| Minimum settlement | city |
| Upgrades to | Secret Police HQ |

**Requirements** — all of these must hold before this level can be built.

- your faction is one of `dummies`
- the region does not have the hidden resource `nobuild` (`nobuilding`)
- Government Building
- no building tagged `civic` is built or queued here (`no_other_civic`)

<details>
<summary>Show the condition as the game files write it</summary>

- `factions { dummies, } and nobuilding and requires_gov and no_other_civic`

</details>

**What it does**

<details>
<summary>Show 1 effect that apply only in the circumstances shown</summary>

- +2 public order (law) — only when `factions { eastern, iranian, carthaginian, egyptian, libyan, arab, ethiopian, indian, }`

</details>

## Secret Police HQ

![Secret Police HQ](https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/art/eastern__secret_police_hq.png)

**The Secret Police make sure that foolish and rebellious people simply disappear. Peace and tranquility are maintained.**

removed

| | |
|---|---|
| Cost | 8,000 denarii |
| Build time | 6 turns |
| Minimum settlement | large city |
| Upgrades to | Secret Police Network |

**Requirements** — all of these must hold before this level can be built.

- your faction is one of `dummies`
- the region does not have the hidden resource `nobuild` (`nobuilding`)
- Government Building
- no building tagged `civic` is built or queued here (`no_other_civic`)

<details>
<summary>Show the condition as the game files write it</summary>

- `factions { dummies, } and nobuilding and requires_gov and no_other_civic`

</details>

**What it does**

<details>
<summary>Show 1 effect that apply only in the circumstances shown</summary>

- +3 public order (law) — only when `factions { eastern, iranian, carthaginian, egyptian, libyan, arab, ethiopian, indian, }`

</details>

## Secret Police Network

![Secret Police Network](https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/art/eastern__secret_police_network.png)

**Better even than the Secret Police are a network of informers. When anyone may be listening, the disloyal and rebellious tongue remains still.**

removed

| | |
|---|---|
| Cost | 14,000 denarii |
| Build time | 8 turns |
| Minimum settlement | huge city |

**Requirements** — all of these must hold before this level can be built.

- your faction is one of `dummies`
- the region does not have the hidden resource `nobuild` (`nobuilding`)
- Government Building
- no building tagged `civic` is built or queued here (`no_other_civic`)

<details>
<summary>Show the condition as the game files write it</summary>

- `factions { dummies, } and nobuilding and requires_gov and no_other_civic`

</details>

**What it does**

<details>
<summary>Show 1 effect that apply only in the circumstances shown</summary>

- +4 public order (law) — only when `factions { eastern, iranian, carthaginian, egyptian, libyan, arab, ethiopian, indian, }`

</details>


<details>
<summary>What the shorthands in those conditions stand for (3)</summary>

These are the mod's own, quoted from the game files unchanged.

| Shorthand | Stands for |
|---|---|
| `no_other_civic` | `no_building_tagged civic queued` |
| `nobuilding` | `not hidden_resource nobuild` |
| `requires_gov` | `building_present governmentA or building_present governmentB or building_present governmentC or building_present governmentD or not is_player` |

</details>

<!-- TEAM-NOTES -- everything below this line is kept when the wiki is re-imported -->
