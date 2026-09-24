# Healing

[← all buildings](/Tarnholm/ris-wiki/wiki/buildings) · [wiki index](/Tarnholm/ris-wiki/wiki/README)

3 levels, each replacing the one before it — you upgrade in place rather than building alongside.

**Local Healer (Healing) → Physician's Clinics (Healing) → Healing Sanctuary (Healing)**

Pictures are the game's own building art. Where a culture ships none of its own, the game falls back to another culture's, and that is what is shown here.


## Levels at a glance

| | Level | Cost | Build time | Minimum settlement | Upgrades to |
|:-:|---|---:|---:|---|---|
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/roman__hospital_1.png" alt="" width="56"> | Local Healer (Healing) | 2,000 | 2 | town | Physician's Clinics (Healing) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/roman__hospital_2.png" alt="" width="56"> | Physician's Clinics (Healing) | 4,000 | 4 | large town | Healing Sanctuary (Healing) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/roman__hospital_3.png" alt="" width="56"> | Healing Sanctuary (Healing) | 6,800 | 6 | city | — |

Costs in denarii, build time in turns.

## Local Healer (Healing)

![Local Healer (Healing)](https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/art/roman__hospital_1.png)

**A trained medicus provides basic care for the sick and wounded, improving public health.**

The Roman world is harsh, and even the strongest soldier or labourer may fall to injury or disease.

A local medicus is trained in simple remedies, setting broken bones, and stitching wounds. Though his knowledge is limited, his skills can mean the difference between life and death for the citizens of this settlement. The medicus is a man of practical skill, not lofty theory, he stitches wounds, sets bones, and, if all else fails, prescribes strong wine to dull the pain. His remedies may not rival those of Alexandria’s famed scholars, but in a world where even a minor cut can fester into something truly horrifying, his work is the difference between life and an early funeral. Rome does not waste good soldiers, nor useful citizens, so long as they can still stand and pay their taxes.

_Wording varies by culture: 6 versions of this description exist in the game files._

| | |
|---|---|
| Cost | 2,000 denarii |
| Build time | 2 turns |
| Minimum settlement | town |
| Upgrades to | Physician's Clinics (Healing) |

**Requirements** — all of these must hold before this level can be built.

- the region does not have the hidden resource `nobuild` (`nobuilding`)
- no building tagged `sanitation` is built or queued here (`no_other_sanitation`)
- Government Building
- the region does not have the hidden resource `nobuild` (`nobuilding`)
- no building tagged `sanitation` is built or queued here (`no_other_sanitation`)
- Government Building
- Local Market at Local Barter or above is built here — or — Any Shrine

<details>
<summary>Show the condition as the game files write it</summary>

- `nobuilding and no_other_sanitation and requires_gov and nobuilding and no_other_sanitation and requires_gov and building_present_min_level market trader or shrine`

</details>

**What it does**

- +1 population health
- taxable income -5 to -1, scaling with settlement size _(player only)_

<details>
<summary>Show 11 effects that apply only in the circumstances shown</summary>

- From tier 2 onwards this line will gain bonus health from medicinal herbs, fruits, honey, pitch, or sulphur — only when `perfumes_building_supply or hospital_secondary_resource`
- -1 taxable income — only when `size1 and building_present_min_level health sewers and not is_player`
- -1 taxable income — only when `size2 and building_present_min_level health sewers and not is_player`
- -2 taxable income — only when `size3 and building_present_min_level health sewers and not is_player`
- -2 taxable income — only when `size4 and building_present_min_level health sewers and not is_player`
- -3 taxable income — only when `size5 and building_present_min_level health sewers and not is_player`
- -3 taxable income — only when `size6 and building_present_min_level health sewers and not is_player`
- -4 taxable income — only when `size7 and building_present_min_level health sewers and not is_player`
- -4 taxable income — only when `size8 and building_present_min_level health sewers and not is_player`
- -5 taxable income — only when `size9 and building_present_min_level health sewers and not is_player`
- -5 taxable income — only when `size10 and building_present_min_level health sewers and not is_player`

</details>

## Physician's Clinics (Healing)

![Physician's Clinics (Healing)](https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/art/roman__hospital_2.png)

**A valetudinarium offers improved medical care, aiding both soldiers and civilians.**

Rome’s legions may be unstoppable, but even the finest soldier is still made of flesh and blood, both of which are prone to being spilled.

So, as Rome’s armies march ever onward, its need for organized medical care grows. In the Valetudinarium, the wounded are tended by skilled medici, using bandages, splints, and herbal salves. Here, medici practice their trade, using vinegar to cleanse wounds, splints to mend broken limbs, and strong wine to silence complaints. Though primarily built for soldiers, even civilians may benefit from the expertise of these physicians, and while not all patients emerge unscathed, or at all, it is still an improvement over letting the gods decide their fate.

_Wording varies by culture: 6 versions of this description exist in the game files._

| | |
|---|---|
| Cost | 4,000 denarii |
| Build time | 4 turns |
| Minimum settlement | large town |
| Upgrades to | Healing Sanctuary (Healing) |

**Requirements** — all of these must hold before this level can be built.

- your faction is not one of `brittonic, germanic, libyan, scythian, arab, parni` (`tier2_healer_factions`)
- the region does not have the hidden resource `nobuild` (`nobuilding`)
- Government Building
- Local Market at Local Market or above is built here — or — Any Temple

<details>
<summary>Show the condition as the game files write it</summary>

- `tier2_healer_factions and nobuilding and requires_gov and building_present_min_level market market or temple`

</details>

**What it does**

- taxable income -5 to -1, scaling with settlement size _(player only)_

<details>
<summary>Show 13 effects that apply only in the circumstances shown</summary>

- +2 population health — only when `not perfumes_building_supply and not hospital_secondary_resource`
- +3 population health — only when `perfumes_building_supply or hospital_secondary_resource`
- Additional +1 health (0.5 growth & 5 public order) from medicinal herbs or local fruits, honey, pitch, or sulphur — only when `perfumes_building_supply or hospital_secondary_resource`
- -1 taxable income — only when `size1 and building_present_min_level health sewers and not is_player`
- -1 taxable income — only when `size2 and building_present_min_level health sewers and not is_player`
- -2 taxable income — only when `size3 and building_present_min_level health sewers and not is_player`
- -2 taxable income — only when `size4 and building_present_min_level health sewers and not is_player`
- -3 taxable income — only when `size5 and building_present_min_level health sewers and not is_player`
- -3 taxable income — only when `size6 and building_present_min_level health sewers and not is_player`
- -4 taxable income — only when `size7 and building_present_min_level health sewers and not is_player`
- -4 taxable income — only when `size8 and building_present_min_level health sewers and not is_player`
- -5 taxable income — only when `size9 and building_present_min_level health sewers and not is_player`
- -5 taxable income — only when `size10 and building_present_min_level health sewers and not is_player`

</details>

## Healing Sanctuary (Healing)

![Healing Sanctuary (Healing)](https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/art/roman__hospital_3.png)

**A Sanctuary that ensures the health of Rome’s soldiers and citizens.**

In this sanctuary, an esteemed association of skilled physicians trains the next generation of medici in the art of surgery, herbal remedies, and the ever-reliable practice of bleeding a man just enough to (hopefully) not kill him. Within its halls, wounds are stitched, fevers are studied, and sanitation systems are devised to keep the filth of the city at bay. While still limited by the stubborn insistence that bad air causes most ailments, these doctors can perform surprisingly effective surgeries, cauterize wounds with ruthless efficiency, and even recognize patterns of disease, sometimes before half the city has perished from them. With each patient treated, Rome’s mastery over life and death grows ever greater, ensuring that more men may return to the ranks and fewer to the underworld.

Historically, the establishment of the Asclepieion at Rome was also triggered by an onset of plague (293 BC), although the cult of Asclepius/Aesculapius had previously begun spreading into the Italian peninsula during the 5th c. BC. In the face of rising illness in the city, a delegation was dispatched to bring a serpent from Epidaurus – which, upon its arrival at Rome, legend holds, slithered off the ship and swam onto the small island in the midst of the Tiber river. There, the Romans founded an Asclepieion safely removed from the crowded city. Later, the island’s Travertine seawalls were configured to resemble the bow and stern of a Roman ship – a tribute to the original vessel that had arrived from Epidaurus. Today, the water-worn traces of a relief carved on the island’s downstream “bow” still depict Aesculapius’ snake-entwined staff.

_Wording varies by culture: 5 versions of this description exist in the game files._

| | |
|---|---|
| Cost | 6,800 denarii |
| Build time | 6 turns |
| Minimum settlement | city |

**Requirements** — all of these must hold before this level can be built.

- your faction is not one of `brittonic, germanic, libyan, scythian, arab, parni, barbarian, iberian, thracian, dacian, illyrian` (`tier3_healer_factions`)
- Local Market at Local Market or above is built here
- the region does not have the hidden resource `nobuild` (`nobuilding`)
- Government Building
- Any Large Temple

<details>
<summary>Show the condition as the game files write it</summary>

- `tier3_healer_factions and building_present_min_level market market and nobuilding and requires_gov and large_temple`

</details>

**What it does**

- taxable income -6 to -2, scaling with settlement size _(player only)_

<details>
<summary>Show 17 effects that apply only in the circumstances shown</summary>

- +3 population health — only when `not perfumes_building_supply and not hospital_secondary_resource`
- +4 population health — only when `perfumes_building_supply and not hospital_secondary_resource`
- +4 population health — only when `not perfumes_building_supply and hospital_secondary_resource`
- +5 population health — only when `perfumes_building_supply and hospital_secondary_resource`
- Additional +1 health (0.5 growth & 5 public order) from medicinal herbs or local fruits, honey, pitch, or sulphur — only when `perfumes_building_supply and not hospital_secondary_resource`
- Additional +1 health (0.5 growth & 5 public order) from medicinal herbs or local fruits, honey, pitch, or sulphur — only when `not perfumes_building_supply and hospital_secondary_resource`
- Additional +2 health (1 growth & 10 public order) from medicinal herbs and a secondary local resource, fruits, honey, pitch, or sulphur — only when `perfumes_building_supply and hospital_secondary_resource`
- -2 taxable income — only when `size1 and building_present_min_level health sewers and not is_player`
- -2 taxable income — only when `size2 and building_present_min_level health sewers and not is_player`
- -3 taxable income — only when `size3 and building_present_min_level health sewers and not is_player`
- -3 taxable income — only when `size4 and building_present_min_level health sewers and not is_player`
- -4 taxable income — only when `size5 and building_present_min_level health sewers and not is_player`
- -4 taxable income — only when `size6 and building_present_min_level health sewers and not is_player`
- -5 taxable income — only when `size7 and building_present_min_level health sewers and not is_player`
- -5 taxable income — only when `size8 and building_present_min_level health sewers and not is_player`
- -6 taxable income — only when `size9 and building_present_min_level health sewers and not is_player`
- -6 taxable income — only when `size10 and building_present_min_level health sewers and not is_player`

</details>


<details>
<summary>What the shorthands in those conditions stand for (20)</summary>

These are the mod's own, quoted from the game files unchanged.

| Shorthand | Stands for |
|---|---|
| `hospital_secondary_resource` | `resource fruits or resource honey or resource pitch or resource sulphur` |
| `large_temple` | `building_present_min_level temples_standard large_temple` |
| `no_other_sanitation` | `no_building_tagged sanitation queued` |
| `nobuilding` | `not hidden_resource nobuild` |
| `perfumes_building_supply` | `resource perfumes or hidden_resource perfumes_supply_built factionwide` |
| `requires_gov` | `building_present governmentA or building_present governmentB or building_present governmentC or building_present governmentD or not is_player` |
| `shrine` | `building_present_min_level temples_standard shrine` |
| `size1` | `major_event "empire_size1"` |
| `size10` | `major_event "empire_size10"` |
| `size2` | `major_event "empire_size2"` |
| `size3` | `major_event "empire_size3"` |
| `size4` | `major_event "empire_size4"` |
| `size5` | `major_event "empire_size5"` |
| `size6` | `major_event "empire_size6"` |
| `size7` | `major_event "empire_size7"` |
| `size8` | `major_event "empire_size8"` |
| `size9` | `major_event "empire_size9"` |
| `temple` | `building_present_min_level temples_standard temple` |
| `tier2_healer_factions` | `not factions { brittonic, germanic, libyan, scythian, arab, parni, }` |
| `tier3_healer_factions` | `not factions { brittonic, germanic, libyan, scythian, arab, parni, barbarian, iberian, thracian, dacian, illyrian, }` |

</details>

<!-- TEAM-NOTES -- everything below this line is kept when the wiki is re-imported -->
