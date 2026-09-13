# Character traits

[← wiki index](/Tarnholm/ris-wiki/wiki/README) · [all factions](/Tarnholm/ris-wiki/wiki/factions) · [all units](/Tarnholm/ris-wiki/wiki/units)

Characters in **RTR: Imperium Surrectum** are shaped by **3,869** visible traits — the virtues,
vices, offices, wounds, habits and reputations that appear on a general's, governor's or
agent's scroll. Behind them the file also declares **132** hidden bookkeeping traits the player
never sees; they are counted here and excluded everywhere else.

<details>
<summary>What counts as a trait a player sees — the tests that were measured</summary>

The file declares **4,001** traits. Four candidate tests for "the player sees this" were
measured rather than assumed:

| Candidate test | Traits it keeps |
|---|---:|
| has a display name in export_vnvs.txt | 4,001 |
| is not marked Hidden | 3,869 |
| has at least one Effect line | 2,892 |
| is reachable by a trigger | 3,380 |
| not Hidden AND reachable by a trigger | 3,259 |

Every level of every trait has a display name in the text files — the file is generated from
a spreadsheet, machinery included — so the name test selects nothing. Requiring an Effect
line drops real display-only traits (epithets, titles); requiring a trigger drops everything
granted by the campaign script or at birth. The `Hidden` flag is the mod's own marker for
what the player never sees, and it is the test these pages use: **3,869** visible, **132** hidden.

The 132 hidden traits, so the exclusion is inspectable: `Immortal`, `FasterCharacters`, `CeasesAttunedGovernor`, `ReverseCivilDisturbance`, `Was_Ambushed`, `Is_Stalled_By_Weather`, `Is_Misguided_Local_Guides`, `Is_Misled_Local_Guides`, `Was_Destroyed_Engines`, `NegateWounded`, `Epidemics`, `HasCholera`, `HasTyphus`, `HasSwampFever`, `HasDysentery`, `SenatorAges`, `Father`, `NaturalIntelligence`, `NaturalCharisma`, `NaturalEnergy`, `Selflessness`, `Temperament`, `Sane`, `WifeGaveBirth`, `No_Informer`, `LoyaltyStarter`, `CharmingWife`, `InteligentWife`, `IgnorantWife`, `UglyWife`, `Navy_Death`, `Player_Admiral`, `Divorced`, `RaidTerm`, `CarthDetermined`, `Pentarchies_Term`, `Pentarchies_Term_Reset`, `Punishment_Accepted`, `Punishment_Refused`, `Mourning_Script`, `Estate_Removal`, `Suffetes_Removal`, `Support_Removal`, `Club_Removal`, `Epidemics_Removal`, `Disease_Removal`, `Campaigning_General`, `Proscripted_Start`, `RemovePlebeianCareers`, `HouseCaesar`, `Plebeian_Military_Tree`, `Equestrian_Military_Tree`, `Equestrian_Procuratorship`, `Remove_Procurator`, `Patrician_Military_Tree`, `NotInMilitaryCareer`, `Civil_Career_Restriction`, `Tribune_Plebs_Term`, `Tribune_Plebs_Election`, `Quaestor_Term`, `Quaestor_Election`, `Aedile_Term`, `Aedile_Election`, `Praetor_Term`, `Praetor_Election`, `Consul_Term`, `Consul_Election`, `Consul_Prohibition`, `Consul_Prohibition_End`, `Censor_Term`, `Censor_Election`, `Princeps_Senatus_Term`, `Princeps_Senatus_Term_Reset`, `Marian_Reforms_Legatus_Trait`, `Marian_Reforms_Legatus_Trait2`, `Dona`, `Remove_Dona`, `Roman_Provincial_Governor`, `Remove_Roman_Provincial_Governor`, `Remove_Republican_Provincial_Governor`, `Remove_Imperial_Provincial_Governor_A`, `Remove_Imperial_Provincial_Governor_B`, `Restore_Tribunus`, `Restore_Quaestor`, `Restore_Former_Quaestor`, `Restore_Aedile`, `Restore_Curule_Aedile`, `Restore_Former_Aedile`, `Restore_Former_Curule_Aedile`, `Restore_Praetor`, `Restore_Propraetor`, `Restore_Consul`, `Restore_Proconsul`, `Restore_Censor`, `Restore_Former_Censor`, `Light_Fine`, `Heavy_Fine`, `Huge_Fine`, `Asina_Activation`, `GreekCityAssigned`, `gSpartan`, `TribalAssigned`, `Seleucid_Revolt`, `Not_Archon`, `EligibleForOlympics`, `NotEligibleForOlympics`, `Sacked_Temple`, `NotUniter`, `ReligionAssigned`, `BeingGreek`, `Fully_Integrated`, `Approval_Removal`, `Move_On`, `DefMove_On`, `Hostages_Situation`, `Manager_Given`, `Populist_Given`, `Scrooge_Given`, `Popular_Given`, `Patriot_Given`, `Champion_Given`, `Incompetent_Given`, `SpoilsRaided_Given`, `SpoilsCorrupt_Given`, `Incorruptible_Given`, `Andragoras_Rebellion`, `Anti_Followers`, `Stop_Migration`, `Starved_Troops`, `Massive_Starved`, `Already_Starved`, `Foraging_Reset`.

</details>

## How traits work

- **A trait is a ladder of levels.** Points accumulate through triggers — battles fought,
  turns idle, buildings raised — and each level shows once its points reach that level's
  threshold. The 3,869 visible traits carry 5,424 levels between them, fed by 14,378 triggers and
  25,742 award rules.
- **Traits pull against each other.** 2,342 of the visible traits name anti-traits: points in
  one drain the other, so a character drifts toward drink or sobriety, courage or cowardice,
  never both.
- **872** traits can pass from father to son at birth.
- **1,068** trait levels grant an epithet — the "the Great" and "the Mad" a name carries.
- Some traits are one-way: past a `NoGoingBackLevel`, the ladder no longer goes down.

## Where to look

| Page | Traits | What is on it |
|---|---:|---|
| [**City governorships**](/Tarnholm/ris-wiki/wiki/traits-governorships) | 1,419 | one web of mutually exclusive city titles |
| [**Fears and hatreds**](/Tarnholm/ris-wiki/wiki/traits-fears-and-hatreds) | 259 | the ethnic module: hatred sharpens, fear blunts |
| [**Origins and hometowns**](/Tarnholm/ris-wiki/wiki/traits-origins) | 578 | birthplace stamps for characters and agents |
| [**Agent traits**](/Tarnholm/ris-wiki/wiki/traits-agents) | 63 | diplomats, spies and assassins only |
| [**Admiral traits**](/Tarnholm/ris-wiki/wiki/traits-admirals) | 55 | admirals only — experience, supplies, pay |

### The dictionary — every other trait, by first letter

| | | | | |
|---|---|---|---|---|
| [**A**](/Tarnholm/ris-wiki/wiki/traits-a) · 128 | [**B**](/Tarnholm/ris-wiki/wiki/traits-b) · 54 | [**C**](/Tarnholm/ris-wiki/wiki/traits-c) · 164 | [**D**](/Tarnholm/ris-wiki/wiki/traits-d) · 67 | [**E**](/Tarnholm/ris-wiki/wiki/traits-e) · 87 |
| [**F**](/Tarnholm/ris-wiki/wiki/traits-f) · 75 | [**G**](/Tarnholm/ris-wiki/wiki/traits-g) · 38 | [**H**](/Tarnholm/ris-wiki/wiki/traits-h) · 58 | [**I**](/Tarnholm/ris-wiki/wiki/traits-i) · 53 | [**J**](/Tarnholm/ris-wiki/wiki/traits-j) · 5 |
| [**K**](/Tarnholm/ris-wiki/wiki/traits-k) · 47 | [**L**](/Tarnholm/ris-wiki/wiki/traits-l) · 83 | [**M**](/Tarnholm/ris-wiki/wiki/traits-m) · 65 | [**N**](/Tarnholm/ris-wiki/wiki/traits-n) · 46 | [**O**](/Tarnholm/ris-wiki/wiki/traits-o) · 42 |
| [**P**](/Tarnholm/ris-wiki/wiki/traits-p) · 180 | [**Q**](/Tarnholm/ris-wiki/wiki/traits-q) · 1 | [**R**](/Tarnholm/ris-wiki/wiki/traits-r) · 43 | [**S**](/Tarnholm/ris-wiki/wiki/traits-s) · 106 | [**T**](/Tarnholm/ris-wiki/wiki/traits-t) · 78 |
| [**U**](/Tarnholm/ris-wiki/wiki/traits-u) · 27 | [**V**](/Tarnholm/ris-wiki/wiki/traits-v) · 26 | [**W**](/Tarnholm/ris-wiki/wiki/traits-w) · 20 | [**Y**](/Tarnholm/ris-wiki/wiki/traits-y) · 1 | [**Z**](/Tarnholm/ris-wiki/wiki/traits-z) · 1 |

## What traits touch

The twelve stats trait effects reach most often, across the 3,869 visible traits:

| Stat | Effect lines |
|---|---:|
| Management | 1,617 |
| Influence | 1,020 |
| Troop Morale | 390 |
| Command | 323 |
| Law | 235 |
| Unrest | 194 |
| Movement Points | 182 |
| Personal Security | 180 |
| Line of Sight | 156 |
| Bribe Resistance | 134 |
| Trading | 116 |
| Tax Collection | 91 |

Who the traits appear on: **2,839** on family members — generals, governors, leaders · **912** on every character, agents included · **55** on diplomats · **55** on admirals · **4** on spies · **4** on assassins.

<details>
<summary>Where these answers come from</summary>

export_descr_character_traits.txt declares every trait, level, effect and trigger; display
names and descriptions are text/export_vnvs.txt (UTF-16LE), keyed by level name. Effect
attribute names (Command, Troop Morale, …) are the engine's own UI strings and exist in no
mod text file, so they are rendered from the token. Values are printed exactly as the file
gives them — movement points as points, never converted to percentages. Where a description
has no text entry the page says **not determined** rather than inventing one.

</details>

<!-- TEAM-NOTES -- everything below this line is kept when the wiki is re-imported -->
