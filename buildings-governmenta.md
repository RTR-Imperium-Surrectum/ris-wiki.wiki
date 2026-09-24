# Government (dependency)

[← all buildings](/Tarnholm/ris-wiki/wiki/buildings) · [wiki index](/Tarnholm/ris-wiki/wiki/README)

A single-level building: there is nothing to upgrade it into.

Pictures are the game's own building art. Where a culture ships none of its own, the game falls back to another culture's, and that is what is shown here.

## Dependency

![Dependency](https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/art/roman__gov1.png)

**Dependent polity or integrated ally**

These lucky people are allies and friends of the Roman people. The title of Amicus is given to any allied state, but to be Socius et Amicus is to be bound with Rome in a treaty of mutual assistance. If they are in need Rome shall answer and if Rome calls upon them they shall support us to the best of their ability. Beyond that they manage their own affairs and maintain their own institutions and traditions. Many of the Socii are completely exempted from tribute, while others may have some additional obligations to Rome.

Full AOR recruiting: See Region Information Building for more details. No Factional recruitment. It increases the spread of the local cultures present within the region.

_Wording varies by culture: 3 versions of this description exist in the game files._

| | |
|---|---|
| Cost | 500 denarii |
| Build time | 1 turn |
| Minimum settlement | town |

**Requirements** — all of these must hold before this level can be built.

- any faction
- the settlement is yours
- Building this item requires the destruction of an existing government building
- the region does not have the hidden resource `nobuild` (`nobuilding`)
- the region does not have the hidden resource `capital` (`not_capital`)
- Not Homeland region

<details>
<summary>Show the condition as the game files write it</summary>

- `factions { all, } and is_player and no_other_government and nobuilding and not_capital and not_homeland`

</details>

**What it does**

- -50 taxable income
- -5 trade income
- +1 public order (law)
- +2 public order (happiness)

**Religious belief** — spreads 51 beliefs, by how much depending on what the region already believes.

<details>
<summary>Show the 51 beliefs</summary>

- Aeolian +4 to +16
- Arab +4 to +16
- Arcadian +4 to +16
- Armenian +4 to +16
- Assyrian +4 to +16
- Baltic +4 to +16
- Bithynian +4 to +16
- Bosporan +4 to +16
- Cappadocian +4 to +16
- Carian +4 to +16
- Caucasian +4 to +16
- Celtic +4 to +16
- Cilician +4 to +16
- Cypriot Greek +4 to +16
- Dardanian +4 to +16
- delmato_pannonian (no name in the text files) +4 to +16
- Dorian +4 to +16
- Egyptian +4 to +16
- Epirote +4 to +16
- Ethiopian +4 to +16
- Germanic +4 to +16
- Greco-Bactrian +4 to +16
- Iberian +4 to +16
- Illyrian +4 to +16
- Indian +4 to +16
- Indo-Greek +4 to +16
- Ionian +4 to +16
- Iranian +4 to +16
- Isaurian +4 to +16
- Italic +4 to +16
- Judaean +4 to +16
- Liburnian +4 to +16
- Libyan +4 to +16
- Lycaonian +4 to +16
- Lycian +4 to +16
- Lydian +4 to +16
- Macedonian +4 to +16
- Mesopotamian +4 to +16
- Mysian +4 to +16
- Northwest Greek +4 to +16
- Paeonian +4 to +16
- Pamphylian +4 to +16
- Pamphylian Greek +4 to +16
- Paphlagonian +4 to +16
- Phoenician +4 to +16
- Phrygian +4 to +16
- Pisidian +4 to +16
- Scythian +4 to +16
- Thracian +4 to +16
- Triballian +4 to +16
- Venetic +4 to +16

</details>

> **Excludes:** building this rules out Homeland at Homeland or above. Choose deliberately — this is not reversible by demolition in every case.


<details>
<summary>What the shorthands in those conditions stand for (5)</summary>

These are the mod's own, quoted from the game files unchanged.

| Shorthand | Stands for |
|---|---|
| `homeland` | any one of 221 alternatives — too long to quote here |
| `no_other_government` | `no_building_tagged government queued` |
| `nobuilding` | `not hidden_resource nobuild` |
| `not_capital` | `not hidden_resource capital` |
| `not_homeland` | `not homeland and not building_present_min_level governmentD gov4` |

</details>

<!-- TEAM-NOTES -- everything below this line is kept when the wiki is re-imported -->
