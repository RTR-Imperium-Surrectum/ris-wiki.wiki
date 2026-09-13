# Traits — B

[← all traits](/Tarnholm/ris-wiki/wiki/traits) · [wiki index](/Tarnholm/ris-wiki/wiki/README)

**54** traits whose display name begins with **B**.
[A](/Tarnholm/ris-wiki/wiki/traits-a) · **B** · [C](/Tarnholm/ris-wiki/wiki/traits-c) · [D](/Tarnholm/ris-wiki/wiki/traits-d) · [E](/Tarnholm/ris-wiki/wiki/traits-e) · [F](/Tarnholm/ris-wiki/wiki/traits-f) · [G](/Tarnholm/ris-wiki/wiki/traits-g) · [H](/Tarnholm/ris-wiki/wiki/traits-h) · [I](/Tarnholm/ris-wiki/wiki/traits-i) · [J](/Tarnholm/ris-wiki/wiki/traits-j) · [K](/Tarnholm/ris-wiki/wiki/traits-k) · [L](/Tarnholm/ris-wiki/wiki/traits-l) · [M](/Tarnholm/ris-wiki/wiki/traits-m) · [N](/Tarnholm/ris-wiki/wiki/traits-n) · [O](/Tarnholm/ris-wiki/wiki/traits-o) · [P](/Tarnholm/ris-wiki/wiki/traits-p) · [Q](/Tarnholm/ris-wiki/wiki/traits-q) · [R](/Tarnholm/ris-wiki/wiki/traits-r) · [S](/Tarnholm/ris-wiki/wiki/traits-s) · [T](/Tarnholm/ris-wiki/wiki/traits-t) · [U](/Tarnholm/ris-wiki/wiki/traits-u) · [V](/Tarnholm/ris-wiki/wiki/traits-v) · [W](/Tarnholm/ris-wiki/wiki/traits-w) · [Y](/Tarnholm/ris-wiki/wiki/traits-y) · [Z](/Tarnholm/ris-wiki/wiki/traits-z)

### Babylonian Ties

Appears on family members — generals, governors, leaders.

**Effects:** -1 Unrest, +1 Influence

> Ruling the fertile lands of Babylonia, this man has built strong connections with the local Babylonian councils, which in turn makes them more supportive of him.

<details>
<summary>How it is gained — 1 trigger, ending a turn in a settlement</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| ending a turn in a settlement | +1 | 5% | `Trait Archon_Babylon = 1 and FactionType seleucid and SettlementName Babylon and Trait NaturalCharisma > 3 and Trait Selflessness > 3 and Trait BabylonianTies < 1` |

</details>

---

### Bad Administrator

Appears on family members — generals, governors, leaders · **4** levels · pulls against [Administrator](/Tarnholm/ris-wiki/wiki/traits-a#administrator) · cannot fall back below level 5 · never on 1 of the cultures.

| Level | At points | Effects |
|---|---:|---|
| **Bad Administrator** | 2 | -1 Management |
| **Inflexible Administrator** | 6 | -2 Management |
| **Administratively Inept** | 8 | -3 Management, -1 Law |
| **Stunningly Incompetent** | 12 | -4 Management, -1 Law, -1 Influence, +1 Squalor |

<details>
<summary>What the game says at each level</summary>

**Bad Administrator** — This man’s approach to governance leaves much to be desired. Administrative tasks just seem to elude his mind.

**Inflexible Administrator** — This man is a perfectionist for rules, no matter how outdated they may be. He prefers a rigid adherence to protocol over common sense.

**Administratively Inept** — This man lacks skill in every possible area of government. His lack of talent doesn't trouble him in the slightest, even though others find it frustrating.

**Stunningly Incompetent** — This man's assistants don't even pretend to involve him in administrative work anymore. His inability to grasp simple ideas is an embarrassment.


</details>

<details>
<summary>Cultures that never receive it (1)</summary>

[Gallic](/Tarnholm/ris-wiki/wiki/cultures-barbarian)

</details>

<details>
<summary>How it is gained — 21 triggers, on coming of age, ending a turn in a settlement, at the end of the character's turn, when the governed city rebels</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| on coming of age | +1 | 5% | `Trait Selflessness < 2` |
| on coming of age | +1 | 3% | `Trait Selflessness < 4` |
| on coming of age | +1 | 5% | `Trait NaturalIntelligence < 4` |
| ending a turn in a settlement | +1 | 2% | `IsGeneral and ( Trait Uninterested_Languages < 2 or Trait Uninterested_Humanities < 2 or Trait Uninterested_Sciences < 2 or Trait Uninterested_Military < 2 ) and Trait Scholarly < 1 and RandomPercent < 10 and Trait Natur…` |
| at the end of the character's turn | +1 | 2% | `IsGeneral and ( Trait Uninterested_Languages < 2 or Trait Uninterested_Humanities < 2 or Trait Uninterested_Sciences < 2 or Trait Uninterested_Military < 2 ) and Trait Ignorance > 0 and RandomPercent < 10 and Trait Natur…` |
| when the governed city rebels | +1 | 5% | `not CultureType roman` |
| when the governed city riots | +1 | 10% | `GovernorTaxLevel > tax_low` |
| when the governed city rebels | +1 | 25% | `GovernorTaxLevel > tax_low` |
| ending a turn in a settlement | +1 | 1% | `CharacterIsLocal and SettlementOrderLevel law <= 4 and RandomPercent < 11` |
| ending a turn in a settlement | +1 | 1% | `Treasury > 200000 and Trait Austere < 3 and Trait Upright < 3 and Attribute Management < 8 and Trait Selflessness < 5 and RandomPercent < 10` |
| ending a turn in a settlement | +1 | 1% | `Treasury > 200000 and Trait Austere < 3 and Trait Upright < 3 and Attribute Management < 8 and Trait Selflessness < 5 and Trait Duty > 1 and RandomPercent < 5 and CharacterIsLocal` |
| ending a turn in a settlement | +1 | 1% | `Treasury > 100000 and GovernorTaxLevel > tax_high and RandomPercent < 5 and CharacterIsLocal` |
| ending a turn in a settlement | +1 | 1% | `Trait Favoritism > 0 and RandomPercent < 5 and Trait Duty < 1 and CharacterIsLocal` |
| ending a turn in a settlement | +1 | 1% | `Trait Cronyism > 0 and RandomPercent < 5 and CharacterIsLocal` |
| ending a turn in a settlement | +1 | 1% | `Trait Nepotism > 0 and RandomPercent < 5 and CharacterIsLocal` |
| ending a turn in a settlement | +1 | 2% | `RemainingMPPercentage > 85 and Trait Austere < 1 and Trait NaturalIntelligence < 4 and Trait Wealthy > 0 and Trait BadAdministrator > 0 and not CultureType germanic and not CultureType celtiberian and not CultureType bar…` |
| ending a turn in a settlement | +1 | 2% | `RemainingMPPercentage > 85 and Trait Austere < 1 and Trait NaturalIntelligence < 4 and Trait Indebted_Barbarian < 4 and Trait BadAdministrator > 0 and ( CultureType barbarian or CultureType dacian or CultureType brittoni…` |
| at the end of the character's turn | +1 | 10% | `Trait SpoilsRaided > 0` |
| ending a turn in a settlement | +1 | 4% | `RemainingMPPercentage > 75 and Trait Supervisor > 0 and Trait UnhappySupervisor < 1 and SettlementOrderLevel law <= 4` |
| ending a turn in a settlement | +1 | 1% | `IsGeneral and Trait AttunedGovernor > 0 and Trait Selflessness < 4 and Trait Corrupt > 1 and Trait Greed > 1 and Trait Corruption_Affair < 1 and CharacterIsLocal` |
| ending a turn in a settlement | +1 | 5% | `Trait AttunedGovernor > 0 and GovernorTaxLevel >= tax_high and Trait Corruption_Affair > 0 and Trait CivilDisturbance < 1 and SettlementOrderLevel law <= 3 and RandomPercent < 11 and CharacterIsLocal` |

</details>

---

### Bad Army Connections

Appears on family members — generals, governors, leaders · **3** levels · pulls against [Army Connections](/Tarnholm/ris-wiki/wiki/traits-a#army-connections), [Measures by Merit](/Tarnholm/ris-wiki/wiki/traits-m#measures-by-merit) · cannot fall back below level 4 · never on 4 of the cultures.

| Level | At points | Effects |
|---|---:|---|
| **Bad Army Connections** | 2 | -2 Training Units, -1 Public Security, -1 Personal Security, -1 Line of Sight |
| **Suspicious To Soldiers** | 4 | -4 Training Units, -2 Public Security, -1 Troop Morale, -2 Personal Security, -2 Line of Sight |
| **Despised by the Army** | 8 | -6 Training Units, -3 Public Security, -2 Troop Morale, -3 Personal Security, -1 Command, -3 Line of Sight |

<details>
<summary>What the game says at each level</summary>

**Bad Army Connections** — Whether it’s his rude attitude, bad luck, or just a face only a mother could love, this man has difficulty recruiting soldiers to his cause.

**Suspicious To Soldiers** — This bad man's reputation makes it extremely difficult for him to find men willing to join him.

**Despised by the Army** — Pressing men into service against their will, and stationing guards behind them to make sure they don't rout, does not endear this man to soldiers.


</details>

<details>
<summary>Cultures that never receive it (4)</summary>

[Gallic](/Tarnholm/ris-wiki/wiki/cultures-barbarian) · [Dacian](/Tarnholm/ris-wiki/wiki/cultures-dacian) · [Egyptian](/Tarnholm/ris-wiki/wiki/cultures-egyptian) · [Germanic](/Tarnholm/ris-wiki/wiki/cultures-germanic)

</details>

<details>
<summary>How it is gained — 28 triggers, at the end of the character's turn, after a battle, when the governed city rebels, when the governed city riots</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| at the end of the character's turn | +1 | 10% | `Trait SpoilsScrooge > 0` |
| at the end of the character's turn | +1 | 5% | `Trait SpoilsPopulist > 0` |
| at the end of the character's turn | +1 | 5% | `Trait SpoilsPatriot > 0` |
| at the end of the character's turn | +1 | 15% | `Trait SpoilsIncompetent > 0` |
| at the end of the character's turn | +1 | 10% | `Trait SpoilsRaided > 0` |
| at the end of the character's turn | +1 | 10% | `Trait SpoilsCorrupt > 0` |
| after a battle | +1 | 10% | `WonBattle and Trait SpoilsManager < 1 and Trait SpoilsScrooge < 1 and Trait SpoilsPopular < 1 and Trait SpoilsPopulist < 1 and Trait SpoilsChampion < 1 and Trait SpoilsPatriot < 1 and Trait SpoilsIncompetent < 1 and Trai…` |
| after a battle | +1 | 10% | `WonBattle and Trait SpoilsManager < 1 and Trait SpoilsScrooge < 1 and Trait SpoilsPopular < 1 and Trait SpoilsPopulist < 1 and Trait SpoilsChampion < 1 and Trait SpoilsPatriot < 1 and Trait SpoilsIncompetent < 1 and Trai…` |
| after a battle | +1 | 5% | `WonBattle and Trait SpoilsManager < 1 and Trait SpoilsScrooge < 1 and Trait SpoilsPopular < 1 and Trait SpoilsPopulist < 1 and Trait SpoilsChampion < 1 and Trait SpoilsPatriot < 1 and Trait SpoilsIncompetent < 1 and Trai…` |
| after a battle | +1 | 10% | `WonBattle and Trait SpoilsManager < 1 and Trait SpoilsScrooge < 1 and Trait SpoilsPopular < 1 and Trait SpoilsPopulist < 1 and Trait SpoilsChampion < 1 and Trait SpoilsPatriot < 1 and Trait SpoilsIncompetent < 1 and Trai…` |
| when the governed city rebels | +1 | 5% | `IsGeneral and Trait VictorOthersVirtue < 4 and Trait NaturalCharisma < 4` |
| when the governed city riots | +1 | 1% | `IsGeneral and Trait VictorOthersVirtue < 4 and Trait NaturalCharisma < 4` |
| at the end of the character's turn | +1 | 2% | `Trait Unjust > 1 and Trait VictorOthersVirtue < 4` |
| at the end of the character's turn | +1 | 1% | `Trait HarshRuler > 1` |
| after a battle | +1 | 15% | `WasAttacker and IsGeneral and not WonBattle and Trait VictorOthersVirtue < 5 and CharacterIsLocal` |
| at the end of the character's turn | +1 | 10% | `Trait SpoilsScrooge > 0` |
| at the end of the character's turn | +1 | 1% | `IsGeneral and Trait Temperament < 3 and RandomPercent < 10 and Attribute Command < 4` |
| at the end of the character's turn | +1 | 1% | `Trait Disciplinarian > 2 and Trait BadGeneral < 3 and RandomPercent < 10` |
| at the end of the character's turn | +1 | 1% | `Trait Reclusive > 1 and Trait BadGeneral < 3` |
| at the end of the character's turn | +1 | 1% | `Trait Favoritism > 0 and Trait BadGeneral < 3` |
| at the end of the character's turn | +1 | 1% | `Trait Cronyism > 0 and Trait BadGeneral < 3` |
| at the end of the character's turn | +1 | 1% | `Trait Nepotism > 0 and Trait BadGeneral < 3` |
| at the end of the character's turn | +1 | 1% | `Trait Disciplinarian > 3 and Trait BadGeneral < 3` |
| at the end of the character's turn | +1 | 10% | `Trait UnpaidArmy > 0 and Treasury > 600` |
| after a battle | +1 | 15% | `Trait Over_Confidence > 0 and not WonBattle and CharacterIsLocal` |
| at the end of the character's turn | +1 | 3% | `Trait Supplies = 2 and Trait Desertion < 1 and Trait VictorOthersVirtue < 3 and Trait NaturalCharisma < 4 and CharacterIsLocal` |
| at the end of the character's turn | +1 | 3% | `Trait Supplies = 1 and Trait Desertion < 1 and Trait NaturalCharisma < 5 and Trait VictorOthersVirtue < 4 and CharacterIsLocal` |
| at the end of the character's turn | +1 | 1% | `Trait Thirsty = 2 and Trait Desertion < 1 and Trait NaturalCharisma < 5 and Trait VictorOthersVirtue < 4 and CharacterIsLocal` |

</details>

---

### Bad Farmer

Appears on family members — generals, governors, leaders · **3** levels · pulls against [Grower](/Tarnholm/ris-wiki/wiki/traits-g#grower) · cannot fall back below level 3.

| Level | At points | Effects |
|---|---:|---|
| **Bad Farmer** | 1 | -1 Farming |
| **Terrible Farmer** | 4 | -2 Farming |
| **Loathes Farmers** | 8 | -3 Farming |

<details>
<summary>What the game says at each level</summary>

**Bad Farmer** — The countryside and farming have no appeal for this man.

**Terrible Farmer** — To this man farming and the countryside are not important. It all smells rather horrid, after all!

**Loathes Farmers** — As far as this man is concerned, farmers are no better than the pigs and goats they tend, and need be given no consideration.


</details>

<details>
<summary>How it is gained — 12 triggers, on coming of age, when offered for marriage, when offered for adoption, lesser general offered for adoption</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| on coming of age | +1 | 5% | `Trait NaturalIntelligence > 2 and Trait NaturalCharisma < 3 and Trait NaturalEnergy < 3` |
| on coming of age | +1 | 15% | `Trait NaturalIntelligence > 2 and Trait NaturalCharisma > 2 and Trait NaturalEnergy < 3` |
| when offered for marriage | +1 | 8% | `Trait NaturalIntelligence > 2 and Trait NaturalCharisma < 3 and Trait NaturalEnergy < 3` |
| when offered for marriage | +1 | 10% | `Trait NaturalIntelligence > 2 and Trait NaturalCharisma > 2 and Trait NaturalEnergy < 3` |
| when offered for adoption | +1 | 4% | `Trait NaturalIntelligence > 2 and Trait NaturalCharisma < 3 and Trait NaturalEnergy < 3` |
| when offered for adoption | +1 | 10% | `Trait NaturalIntelligence > 2 and Trait NaturalCharisma > 2 and Trait NaturalEnergy < 3` |
| lesser general offered for adoption | +1 | 15% | `Trait NaturalIntelligence > 2 and Trait NaturalCharisma < 3 and Trait NaturalEnergy < 3` |
| lesser general offered for adoption | +1 | 8% | `Trait NaturalIntelligence > 2 and Trait NaturalCharisma > 2 and Trait NaturalEnergy < 3` |
| on coming of age | +1 | 2% | `Trait NaturalIntelligence < 4` |
| on coming of age | +1 | 2% | `Trait NaturalEnergy < 3` |
| on coming of age | +1 | 2% | always |
| at the end of the character's turn | +1 | 1% | `Trait BeingPhoenician > 0 and Trait Carthaginian_Aristocrat > 0 and Trait NaturalIntelligence < 3 and not EndedInSettlement` |

</details>

---

### Bad Omen

Appears on family members — generals, governors, leaders · pulls against [Effect Removed](/Tarnholm/ris-wiki/wiki/traits-e#effect-removed), [Fake Omens](/Tarnholm/ris-wiki/wiki/traits-f#fake-omens), [Unfavorable Omen](/Tarnholm/ris-wiki/wiki/traits-u#unfavorable-omen) · at most **2** characters may hold it.

**Effects:** -2 Troop Morale

> This General and his army have interpreted a recent incident as a bad omen and are afraid that such a strange event might inevitably lead them to disaster.

<details>
<summary>How it is gained — 3 triggers, at the end of the character's turn</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| at the end of the character's turn | +1 | 2% | `Trait PublicFaith > 0 and Trait PublicAtheism < 2 and Trait Sacrilegious < 2 and Trait Bad_Omens < 1 and Trait Desertion < 1 and Trait Weatherbound < 1 and not EndedInSettlement and CharacterIsLocal` |
| at the end of the character's turn | +1 | 1% | `EndedInEnemyZOC and Trait Pious > 1 and Trait Bad_Omens < 1 and CharacterIsLocal` |
| at the end of the character's turn | +1 | 1% | `EndedInEnemyZOC and Trait ReligiousMania > 0 and Trait Bad_Omens < 1 and CharacterIsLocal` |

</details>

---

### Bad Scout

Appears on family members — generals, governors, leaders · **3** levels · pulls against [Good Scout](/Tarnholm/ris-wiki/wiki/traits-g#good-scout), [Hierax](/Tarnholm/ris-wiki/wiki/traits-h#hierax) · cannot fall back below level 4.

| Level | At points | Effects |
|---|---:|---|
| **Bad Scout** | 2 | -1 Line of Sight |
| **Terrible Scout** | 4 | -2 Line of Sight, -1 Ambush |
| **Hopeless Scout** | 6 | -3 Line of Sight, -2 Ambush, -1 Night Battle |

<details>
<summary>What the game says at each level</summary>

**Bad Scout** — This man believes that if he marches long enough, the terrain will eventually reveal itself, usually after an ambush. His scouting methods leave much to be desired.

**Terrible Scout** — This man’s understanding of maps is as bad as his sense of direction. Even the enemy won’t know where he’ll turn up, because neither does he.

**Hopeless Scout** — This man talent for leading the way straight into enemy ambushes has earned him the mockery of his enemies and the exasperation of his officers.


</details>

<details>
<summary>How it is gained — 26 triggers, after a battle, pre battle withdrawal, at the end of the character's turn, on coming of age</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| after a battle | +1 | 5% | `not WasAttacker and IsGeneral and not WonBattle and BattleSuccess = crushing and I_ConflictType Normal and BattleOdds >= 0.5 and Toggled gradual trait loss and Trait BadDefender < 3` |
| after a battle | +1 | 10% | `not WasAttacker and IsGeneral and not WonBattle and BattleSuccess = clear and I_ConflictType Normal and BattleOdds >= 0.5 and not Toggled gradual trait loss and CharacterIsLocal` |
| after a battle | +1 | 10% | `not WasAttacker and IsGeneral and not WonBattle and BattleSuccess = clear and I_ConflictType Normal and BattleOdds >= 0.5 and Toggled gradual trait loss and Trait GoodDefender = 0 and CharacterIsLocal` |
| after a battle | +1 | 10% | `not WasAttacker and IsGeneral and not WonBattle and BattleSuccess = clear and I_ConflictType Normal and BattleOdds >= 0.5 and Toggled gradual trait loss and Trait GoodDefender > 0` |
| after a battle | +1 | 10% | `IsGeneral and not WonBattle and BattleOdds > 1.5 and not Toggled gradual trait loss and PercentageOfArmyKilled > 15` |
| after a battle | +1 | 10% | `IsGeneral and not WonBattle and BattleOdds > 1.5 and Toggled gradual trait loss and Trait GoodCommander = 0 and PercentageOfArmyKilled > 15` |
| after a battle | +1 | 10% | `IsGeneral and not WonBattle and BattleOdds > 1.5 and Toggled gradual trait loss and Trait GoodCommander > 0 and CharacterIsLocal` |
| after a battle | +1 | 5% | `WasAttacker and IsGeneral and not WonBattle and BattleSuccess = crushing and BattleOdds < 0.5 and BattleOdds > 0.16 and not Toggled gradual trait loss` |
| after a battle | +1 | 5% | `WasAttacker and IsGeneral and not WonBattle and BattleSuccess = crushing and BattleOdds < 0.5 and BattleOdds > 0.16 and Toggled gradual trait loss and Trait GoodRiskyAttacker = 0` |
| after a battle | +1 | 20% | `not WasAttacker and IsGeneral and not WonBattle and BattleSuccess = crushing and BattleOdds < 0.5 and BattleOdds > 0.16 and not Toggled gradual trait loss` |
| after a battle | +1 | 20% | `not WasAttacker and IsGeneral and not WonBattle and BattleSuccess = crushing and BattleOdds < 0.5 and BattleOdds > 0.16 and Toggled gradual trait loss and Trait GoodRiskyDefender = 0` |
| after a battle | +1 | 10% | `not WasAttacker and IsGeneral and not WonBattle and BattleSuccess = crushing and BattleOdds < 0.5 and BattleOdds > 0.16 and Toggled gradual trait loss and Trait GoodRiskyDefender > 0` |
| after a battle | +1 | 15% | `WasAttacker and IsGeneral and not WonBattle and BattleSuccess = crushing and BattleOdds <= 0.16 and not Toggled gradual trait loss` |
| after a battle | +1 | 15% | `WasAttacker and IsGeneral and not WonBattle and BattleSuccess = crushing and BattleOdds <= 0.16 and Toggled gradual trait loss and Trait GoodRiskyAttacker = 0` |
| pre battle withdrawal | +1 | 1% | `IsGeneral and I_WithdrawsBeforeBattle and BattleOdds > 2` |
| at the end of the character's turn | +1 | 1% | `not EndedInSettlement and RemainingMPPercentage > 90 and Trait Prim < 1 and Trait GeneralExperience > 2 and RandomPercent < 10` |
| at the end of the character's turn | +1 | 1% | `not EndedInSettlement and RemainingMPPercentage > 90 and Trait Bad_Scout < 3 and Trait NaturalEnergy < 4 and RandomPercent < 10` |
| after a battle | +1 | 100% | `not WasAttacker and not WonBattle and I_ConflictType SuccessfulAmbush` |
| after a battle | +1 | 50% | `WasAttacker and I_ConflictType FailedAmbush` |
| on coming of age | +2 | 8% | always |
| on coming of age | +3 | 15% | `CultureType roman` |
| ending a turn in a settlement | +1 | 2% | `IsGeneral and Trait Uninterested_Military = 1 and RandomPercent < 10` |
| ending a turn in a settlement | +1 | 2% | `Trait Uninterested_Geography = 1 and RandomPercent < 10` |
| ending a turn in a settlement | +1 | 1% | `Trait Interested_Sciences > 1 and Attribute Command < 3 and Trait NaturalMilitarySkill < 1 and Trait GeneralExperience < 4 and Trait Scholarly > 1 and RandomPercent < 10` |
| at the end of the character's turn | +1 | 2% | `Trait Uninterested_Military > 1 and Attribute Command < 5` |
| at the end of the character's turn | +1 | 10% | `Trait Ambushed_Foraging > 0` |

</details>

---

### Baltic Roots

Appears on every character, agents included · **3** levels · pulls against [Roman Culture](/Tarnholm/ris-wiki/wiki/traits-r#roman-culture), Greek Culture, [Egyptian Culture](/Tarnholm/ris-wiki/wiki/traits-e#egyptian-culture), [Anatolian Culture](/Tarnholm/ris-wiki/wiki/traits-a#anatolian-culture), [Mesopotamian Culture](/Tarnholm/ris-wiki/wiki/traits-m#mesopotamian-culture), [Germanic Culture](/Tarnholm/ris-wiki/wiki/traits-g#germanic-culture), [Celtic Culture](/Tarnholm/ris-wiki/wiki/traits-c#celtic-culture), [Iberian Culture](/Tarnholm/ris-wiki/wiki/traits-i#iberian-culture), [Scythian Culture](/Tarnholm/ris-wiki/wiki/traits-s#scythian-culture), [Thracian Culture](/Tarnholm/ris-wiki/wiki/traits-t#thracian-culture), [Illyrian Culture](/Tarnholm/ris-wiki/wiki/traits-i#illyrian-culture), [Phoenician Culture](/Tarnholm/ris-wiki/wiki/traits-p#phoenician-culture), [Libyan Culture](/Tarnholm/ris-wiki/wiki/traits-l#libyan-culture), [Indian](/Tarnholm/ris-wiki/wiki/traits-i#indian), [Iranian Culture](/Tarnholm/ris-wiki/wiki/traits-i#iranian-culture), [Armenian Roots](/Tarnholm/ris-wiki/wiki/traits-a#armenian-roots), [Arab Roots](/Tarnholm/ris-wiki/wiki/traits-a#arab-roots), [Judaean Roots](/Tarnholm/ris-wiki/wiki/traits-j#judaean-roots), [Ethiopian Roots](/Tarnholm/ris-wiki/wiki/traits-e#ethiopian-roots), [Assyrian Roots](/Tarnholm/ris-wiki/wiki/traits-a#assyrian-roots), [Caucasian Roots](/Tarnholm/ris-wiki/wiki/traits-c#caucasian-roots), [Mysian Culture](/Tarnholm/ris-wiki/wiki/traits-m#mysian-culture), [Lydian Culture](/Tarnholm/ris-wiki/wiki/traits-l#lydian-culture), [Carian Culture](/Tarnholm/ris-wiki/wiki/traits-c#carian-culture), [Lycian Culture](/Tarnholm/ris-wiki/wiki/traits-l#lycian-culture), [Pamphylian Culture](/Tarnholm/ris-wiki/wiki/traits-p#pamphylian-culture), [Pisidian Culture](/Tarnholm/ris-wiki/wiki/traits-p#pisidian-culture), [Phrygian Culture](/Tarnholm/ris-wiki/wiki/traits-p#phrygian-culture), [Paphlagonian Culture](/Tarnholm/ris-wiki/wiki/traits-p#paphlagonian-culture), [Lycaonian Culture](/Tarnholm/ris-wiki/wiki/traits-l#lycaonian-culture), [Isaurian Culture](/Tarnholm/ris-wiki/wiki/traits-i#isaurian-culture), [Cilician](/Tarnholm/ris-wiki/wiki/traits-c#cilician), [Cappadocian Culture](/Tarnholm/ris-wiki/wiki/traits-c#cappadocian-culture), [Bithynian Culture](/Tarnholm/ris-wiki/wiki/traits-b#bithynian-culture), [Paeonian Culture](/Tarnholm/ris-wiki/wiki/traits-p#paeonian-culture), [Triballian Culture](/Tarnholm/ris-wiki/wiki/traits-t#triballian-culture), [Venetic Roots](/Tarnholm/ris-wiki/wiki/traits-v#venetic-roots), [Delmato-Pannonian Roots](/Tarnholm/ris-wiki/wiki/traits-d#delmato-pannonian-roots), [Dardanian Roots](/Tarnholm/ris-wiki/wiki/traits-d#dardanian-roots), [Liburnian Roots](/Tarnholm/ris-wiki/wiki/traits-l#liburnian-roots), [Cypriot Greek Culture](/Tarnholm/ris-wiki/wiki/traits-c#cypriot-greek-culture), [Makedonian Culture](/Tarnholm/ris-wiki/wiki/traits-m#makedonian-culture) · cannot fall back below level 2.

| Level | At points | Effects |
|---|---:|---|
| **Baltic Roots** | 1 | +1 [Baltic](/Tarnholm/ris-wiki/wiki/religions-baltic) belief |
| **True Baltic** | 5 | +1 Ambush, +1 Farming, +1 [Baltic](/Tarnholm/ris-wiki/wiki/religions-baltic) belief |
| **Respected Baltic** | 12 | +1 Ambush, +2 Farming, -1 Unrest, +2 Bribe Resistance, +1 [Baltic](/Tarnholm/ris-wiki/wiki/religions-baltic) belief |

<details>
<summary>What the game says at each level</summary>

**Baltic Roots** — This man is Baltic by birth. A man of the misty woods, he can navigate a forest at midnight with nothing but a twig and sheer determination.

**True Baltic** — This man is a true Baltic. He's one with the trees, the farms, and the occasional ambush that comes out of nowhere.

**Respected Baltic** — This man is Baltic to his core, respected among his people. He's so in tune with the forest that elks bring him trade reports, and enemies don’t know what hit them.


</details>

_No trigger in the file grants this trait. It comes from the campaign script, from birth, or from inheritance — the trait file itself does not say which._

---

### Barca

Appears on every character, agents included · sons inherit it 1% of the time · never on 17 of the cultures.

**Effects:** +1 Influence, +2 Fertility · grants the epithet _Barca_

> This man descends from the lineage of Hamilcar Barca, the popular aristocrat and founder of the Barcid faction. After fighting in Sicily against the Romans and defeating the rebel Libyans in Africa, that man’s genius was turned against Ispanya. Now, with pride, this man can claim to be the successor of great men, possessed of an unconquerable fury, builders of New Carthage, touched by Melqart.

<details>
<summary>Cultures that never receive it (17)</summary>

[Gallic](/Tarnholm/ris-wiki/wiki/cultures-barbarian) · [Germanic](/Tarnholm/ris-wiki/wiki/cultures-germanic) · [Dacian](/Tarnholm/ris-wiki/wiki/cultures-dacian) · [Celtiberian](/Tarnholm/ris-wiki/wiki/cultures-celtiberian) · [Brittonic](/Tarnholm/ris-wiki/wiki/cultures-brittonic) · [Thracian](/Tarnholm/ris-wiki/wiki/cultures-thracian) · [Greek](/Tarnholm/ris-wiki/wiki/cultures-greek) · [Caucasian](/Tarnholm/ris-wiki/wiki/cultures-eastern) · [Anatolian](/Tarnholm/ris-wiki/wiki/cultures-anatolian) · [Iranian](/Tarnholm/ris-wiki/wiki/cultures-iranian) · [Arab](/Tarnholm/ris-wiki/wiki/cultures-arab) · [Indian](/Tarnholm/ris-wiki/wiki/cultures-indian) · [Egyptian](/Tarnholm/ris-wiki/wiki/cultures-egyptian) · [Ethiopian](/Tarnholm/ris-wiki/wiki/cultures-ethiopian) · [Roman](/Tarnholm/ris-wiki/wiki/cultures-roman) · [Libyan](/Tarnholm/ris-wiki/wiki/cultures-libyan) · [Scythian](/Tarnholm/ris-wiki/wiki/cultures-scythian)

</details>

<details>
<summary>How it is gained — 2 triggers, on coming of age</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| on coming of age | +1 | 100% | `FactionType carthage and FatherTrait Barca = 1` |
| on coming of age | +1 | 100% | `FactionType carthage and FatherTrait HamilcarBarcaBiography = 1` |

</details>

---

### Barcid

Appears on every character, agents included · never on 17 of the cultures.

**Effects:** +1 Training Units

> Carthaginian history is marked by struggles between those who desire subjugation of Africa and its fertile land, versus those who desire expansion across the Mediterranean. Those who favour war and northern expansion are named after the original proponent of these tactics, Hamilqart Barca. Those who oppose him, and therefore desire peace in the north, are the anti-Barcine party. The landed aristocrats tend to side with the Hannonids, preferring to concentrate on their African holdings. However, Barcine populists tend to favour more democratic measures to weaken the power of the aristocracy.

<details>
<summary>Cultures that never receive it (17)</summary>

[Gallic](/Tarnholm/ris-wiki/wiki/cultures-barbarian) · [Germanic](/Tarnholm/ris-wiki/wiki/cultures-germanic) · [Dacian](/Tarnholm/ris-wiki/wiki/cultures-dacian) · [Celtiberian](/Tarnholm/ris-wiki/wiki/cultures-celtiberian) · [Brittonic](/Tarnholm/ris-wiki/wiki/cultures-brittonic) · [Thracian](/Tarnholm/ris-wiki/wiki/cultures-thracian) · [Greek](/Tarnholm/ris-wiki/wiki/cultures-greek) · [Caucasian](/Tarnholm/ris-wiki/wiki/cultures-eastern) · [Anatolian](/Tarnholm/ris-wiki/wiki/cultures-anatolian) · [Iranian](/Tarnholm/ris-wiki/wiki/cultures-iranian) · [Arab](/Tarnholm/ris-wiki/wiki/cultures-arab) · [Indian](/Tarnholm/ris-wiki/wiki/cultures-indian) · [Egyptian](/Tarnholm/ris-wiki/wiki/cultures-egyptian) · [Ethiopian](/Tarnholm/ris-wiki/wiki/cultures-ethiopian) · [Roman](/Tarnholm/ris-wiki/wiki/cultures-roman) · [Libyan](/Tarnholm/ris-wiki/wiki/cultures-libyan) · [Scythian](/Tarnholm/ris-wiki/wiki/cultures-scythian)

</details>

<details>
<summary>How it is gained — 5 triggers, at the end of the character's turn, on coming of age</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| at the end of the character's turn | +1 | 100% | `FactionType carthage and Trait Barca = 1` |
| at the end of the character's turn | +1 | 100% | `IsGeneral and FactionType carthage and Trait Neutral < 1 and Trait Barcid < 1 and Trait Hannonid < 1 and Trait Magonnid < 1 and Trait Giscon < 1` |
| at the end of the character's turn | +1 | 100% | `AgentType = diplomat and FactionType carthage and Trait Neutral < 1 and Trait Barcid < 1 and Trait Hannonid < 1 and Trait Magonnid < 1 and Trait Giscon < 1` |
| at the end of the character's turn | +1 | 100% | `AgentType = admiral and FactionType carthage and Trait Neutral < 1 and Trait Barcid < 1 and Trait Hannonid < 1 and Trait Magonnid < 1 and Trait Giscon < 1` |
| on coming of age | +1 | 100% | `FactionType carthage and FatherTrait Barcid > 0` |

</details>

---

### Barcid Favour

Appears on family members — generals, governors, leaders · pulls against [Leading Noble](/Tarnholm/ris-wiki/wiki/traits-l#leading-noble), [Aligned with Gisqo](/Tarnholm/ris-wiki/wiki/traits-a#aligned-with-gisqo), [Gisqo Favour](/Tarnholm/ris-wiki/wiki/traits-g#gisqo-favour), [Opposes Magonnid Rule](/Tarnholm/ris-wiki/wiki/traits-o#opposes-magonnid-rule), [Aligned with Magonnids](/Tarnholm/ris-wiki/wiki/traits-a#aligned-with-magonnids), [Magonnid Favour](/Tarnholm/ris-wiki/wiki/traits-m#magonnid-favour), [Opposes Faction in Power](/Tarnholm/ris-wiki/wiki/traits-o#opposes-faction-in-power), [Aligned with Neutral Faction](/Tarnholm/ris-wiki/wiki/traits-a#aligned-with-neutral-faction), [Favoured by the Faction in Power](/Tarnholm/ris-wiki/wiki/traits-f#favoured-by-the-faction-in-power), [Opposes Barcid Rule](/Tarnholm/ris-wiki/wiki/traits-o#opposes-barcid-rule), [Allied with the Barcids](/Tarnholm/ris-wiki/wiki/traits-a#allied-with-the-barcids), [Opposes Gisqon Rule](/Tarnholm/ris-wiki/wiki/traits-o#opposes-gisqon-rule), [Opposes Hannonid Rule](/Tarnholm/ris-wiki/wiki/traits-o#opposes-hannonid-rule), [Aligned with Hannonids](/Tarnholm/ris-wiki/wiki/traits-a#aligned-with-hannonids), [Hannonid Favour](/Tarnholm/ris-wiki/wiki/traits-h#hannonid-favour).

**Effects:** +3 Tax Collection, +2 Training Units, +1 Influence

> The Barcid faction dominates the politics at the Carthaginian senate and as one of the members of this political group, this man career profits greatly from that reality, enjoying a good amount of stability and opportunities for his career development that his rivals won't certainly have.

<details>
<summary>How it is gained — 1 trigger, at the end of the character's turn</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| at the end of the character's turn | +1 | 100% | `IsGeneral and FactionType carthage and not IsFactionLeader and FactionLeaderTrait Barcid = 1 and Trait Hannonid < 1 and Trait Barcid = 1 and Trait BarcidLeader < 1` |

</details>

---

### Baryphron

Appears on family members — generals, governors, leaders · at most **3** characters may hold it · never on 17 of the cultures.

**Effects:** +2 Unrest · grants the epithet _Baryphron_

> This man has built a fearsome reputation for his ruthless ways, earning him the nickname 'the Cruel'. Prisoners, dissenters, and unlucky peasants know better than to cross him, as his cruel punishments have become famous. His brutality ensures obedience, but at the cost of constant unrest and occasional revolts from those who hate him more than they fear him.

<details>
<summary>Cultures that never receive it (17)</summary>

[Gallic](/Tarnholm/ris-wiki/wiki/cultures-barbarian) · [Germanic](/Tarnholm/ris-wiki/wiki/cultures-germanic) · [Dacian](/Tarnholm/ris-wiki/wiki/cultures-dacian) · [Celtiberian](/Tarnholm/ris-wiki/wiki/cultures-celtiberian) · [Brittonic](/Tarnholm/ris-wiki/wiki/cultures-brittonic) · [Thracian](/Tarnholm/ris-wiki/wiki/cultures-thracian) · [Scythian](/Tarnholm/ris-wiki/wiki/cultures-scythian) · [Roman](/Tarnholm/ris-wiki/wiki/cultures-roman) · [Egyptian](/Tarnholm/ris-wiki/wiki/cultures-egyptian) · [Ethiopian](/Tarnholm/ris-wiki/wiki/cultures-ethiopian) · [Phoenician](/Tarnholm/ris-wiki/wiki/cultures-carthaginian) · [Libyan](/Tarnholm/ris-wiki/wiki/cultures-libyan) · [Caucasian](/Tarnholm/ris-wiki/wiki/cultures-eastern) · [Anatolian](/Tarnholm/ris-wiki/wiki/cultures-anatolian) · [Iranian](/Tarnholm/ris-wiki/wiki/cultures-iranian) · [Arab](/Tarnholm/ris-wiki/wiki/cultures-arab) · [Indian](/Tarnholm/ris-wiki/wiki/cultures-indian)

</details>

<details>
<summary>How it is gained — 4 triggers, at the end of the character's turn, exterminate population</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| at the end of the character's turn | +1 | 1% | `Trait HarshRuler > 1 and CultureType greek and IsFactionLeader and Trait Selflessness < 3 and Trait Doson < 1 and Trait Baryphron < 1 and Trait Eusebes < 1 and Trait Epiphanes < 1 and Trait Kallinikos < 1 and Trait Megas…` |
| exterminate population | +1 | 2% | `TargetFactionCultureType greek and Trait ExterminatedAllies < 1 and CultureType greek` |
| exterminate population | +1 | 2% | `TargetFactionCultureType w_hellenistic and Trait ExterminatedAllies < 1 and CultureType w_hellenistic` |
| exterminate population | +1 | 2% | `TargetFactionCultureType e_hellenistic and Trait ExterminatedAllies < 1 and CultureType e_hellenistic` |

</details>

---

### Basileus

Appears on family members — generals, governors, leaders · pulls against [Diadokhos](/Tarnholm/ris-wiki/wiki/traits-d#diadokhos).

**Effects:** +1 Influence, +1 Law, +1 Hit Points, +3 Personal Security, +2 Fertility, +4 Movement Points

> All eyes, both at court and in foreign halls, are on this man, and with good reason. He is the one, true king and with the favour of Tyche, godness of fortune and destiny, he will see his realm grow and prosper!

<details>
<summary>How it is gained — 3 triggers, on becoming faction leader</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| on becoming faction leader | +2 | 100% | `FactionType antigonid` |
| on becoming faction leader | +2 | 100% | `FactionType ptolemaic` |
| on becoming faction leader | +2 | 100% | `FactionType seleucid` |

</details>

---

### Basileus struggling for Legitimacy

Appears on family members — generals, governors, leaders · never on 17 of the cultures.

**Effects:** +2 Unrest

> The previous Basileus is dead, and the new ruler is struggling to impose his legitimacy across the kingdom. Unrest emerges in the provinces, and rebellion is always one whisper away. Will he secure the throne or find it taken from under him?

<details>
<summary>Cultures that never receive it (17)</summary>

[Gallic](/Tarnholm/ris-wiki/wiki/cultures-barbarian) · [Germanic](/Tarnholm/ris-wiki/wiki/cultures-germanic) · [Dacian](/Tarnholm/ris-wiki/wiki/cultures-dacian) · [Celtiberian](/Tarnholm/ris-wiki/wiki/cultures-celtiberian) · [Brittonic](/Tarnholm/ris-wiki/wiki/cultures-brittonic) · [Thracian](/Tarnholm/ris-wiki/wiki/cultures-thracian) · [Scythian](/Tarnholm/ris-wiki/wiki/cultures-scythian) · [Roman](/Tarnholm/ris-wiki/wiki/cultures-roman) · [Egyptian](/Tarnholm/ris-wiki/wiki/cultures-egyptian) · [Ethiopian](/Tarnholm/ris-wiki/wiki/cultures-ethiopian) · [Phoenician](/Tarnholm/ris-wiki/wiki/cultures-carthaginian) · [Libyan](/Tarnholm/ris-wiki/wiki/cultures-libyan) · [Caucasian](/Tarnholm/ris-wiki/wiki/cultures-eastern) · [Anatolian](/Tarnholm/ris-wiki/wiki/cultures-anatolian) · [Iranian](/Tarnholm/ris-wiki/wiki/cultures-iranian) · [Arab](/Tarnholm/ris-wiki/wiki/cultures-arab) · [Indian](/Tarnholm/ris-wiki/wiki/cultures-indian)

</details>

<details>
<summary>How it is gained — 5 triggers, at the start of the character's turn, at the end of the character's turn (2 remove points)</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| at the start of the character's turn | loses1 | 30% | `IsGeneral and Trait Accepting_King > 0 and Trait LoyaltyLevel > 2` |
| at the start of the character's turn | loses1 | 10% | `IsGeneral and Trait Accepting_King > 0 and Trait LoyaltyLevel < 3` |
| at the end of the character's turn | +1 | 60% | `IsGeneral and FactionLeaderTrait New_Macedonian_King > 0 and Trait LoyaltyLevel < 6 and Trait Accepting_King < 1` |
| at the end of the character's turn | +1 | 60% | `IsGeneral and FactionLeaderTrait New_Ptolemaic_King > 0 and Trait LoyaltyLevel < 6 and Trait Accepting_King < 1` |
| at the end of the character's turn | +1 | 60% | `IsGeneral and FactionLeaderTrait New_Seleucid_King > 0 and Trait LoyaltyLevel < 6 and Trait Accepting_King < 1` |

</details>

---

### Benefactor

Appears on every character, agents included · **3** levels · at most **50** characters may hold it · cannot fall back below level 1 · never on 11 of the cultures.

| Level | At points | Effects |
|---|---:|---|
| **Benefactor** | 2 | -1 Unrest |
| **Generous Benefactor** | 4 | -2 Unrest, -2 Squalor, +3 Construction |
| **Great Benefactor** | 8 | -3 Unrest, -2 Squalor, +5 Construction |

<details>
<summary>What the game says at each level</summary>

**Benefactor** — Euergetism, the noble tradition of bestowing gifts upon the public, has become this man favourite tool of governance. By investing in public works and religious festivals, he’s keeping the masses happy and his name on their lips. After all, what's a few coins when it buys eternal praise?

**Generous Benefactor** — Having embraced the ancient practice of euergetism on a large scale, this man spares no expense in constructing monumental buildings, sponsoring festivals, and distributing public money, making the people cheer and forget their worries. His name is now engraved into every new building and statue, ensuring his legacy as a benefactor of his people.

**Great Benefactor** — This man’s fortune may rival the gods, but his true legacy lies in how he uses it. Using his immense wealth to help the people, he has transformed the city into a rich centre of trade and culture. The people now thrive under his rule, and his name is spoken with reverence across the land for his countless acts of generosity.


</details>

<details>
<summary>Cultures that never receive it (11)</summary>

[Gallic](/Tarnholm/ris-wiki/wiki/cultures-barbarian) · [Germanic](/Tarnholm/ris-wiki/wiki/cultures-germanic) · [Dacian](/Tarnholm/ris-wiki/wiki/cultures-dacian) · [Celtiberian](/Tarnholm/ris-wiki/wiki/cultures-celtiberian) · [Brittonic](/Tarnholm/ris-wiki/wiki/cultures-brittonic) · [Thracian](/Tarnholm/ris-wiki/wiki/cultures-thracian) · [Scythian](/Tarnholm/ris-wiki/wiki/cultures-scythian) · [Egyptian](/Tarnholm/ris-wiki/wiki/cultures-egyptian) · [Ethiopian](/Tarnholm/ris-wiki/wiki/cultures-ethiopian) · [Arab](/Tarnholm/ris-wiki/wiki/cultures-arab) · [Indian](/Tarnholm/ris-wiki/wiki/cultures-indian)

</details>

<details>
<summary>How it is gained — 6 triggers, on holding games, ending a turn in a settlement</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| on holding games | +1 | 2% | `not CultureType roman` |
| ending a turn in a settlement | +1 | 1% | `IsGeneral and ( CultureType carthaginian or CultureType greek or CultureType w_hellenistic or CultureType e_hellenistic or CultureType roman ) and Trait NonAuthoritarian > 1 and Trait Wealthy > 1 and Trait Corrupt < 1 an…` |
| ending a turn in a settlement | +1 | 1% | `IsGeneral and ( CultureType carthaginian or CultureType greek or CultureType w_hellenistic or CultureType e_hellenistic or CultureType roman ) and Trait Generous > 1 and Trait Wealthy > 1 and Trait Corrupt < 1 and Trait …` |
| ending a turn in a settlement | +1 | 1% | `IsGeneral and ( CultureType carthaginian or CultureType greek or CultureType w_hellenistic or CultureType e_hellenistic or CultureType roman ) and Trait GoodAdministrator > 1 and Trait Wealthy > 1 and Trait Corrupt < 1 a…` |
| ending a turn in a settlement | +1 | 1% | `IsGeneral and ( CultureType carthaginian or CultureType greek or CultureType w_hellenistic or CultureType e_hellenistic or CultureType roman ) and Trait Selflessness > 3 and Trait Wealthy > 1 and Trait Corrupt < 1 and Tr…` |
| ending a turn in a settlement | +1 | 1% | `IsGeneral and ( CultureType carthaginian or CultureType greek or CultureType w_hellenistic or CultureType e_hellenistic or CultureType roman ) and Trait Selflessness > 3 and Trait Wealthy > 1 and Trait Corrupt < 1 and Tr…` |

</details>

---

### Benevolent Ruler

Appears on family members — generals, governors, leaders · **4** levels · pulls against [Insensitive Ruler](/Tarnholm/ris-wiki/wiki/traits-i#insensitive-ruler), [Strict](/Tarnholm/ris-wiki/wiki/traits-s#strict), [Strict Governor](/Tarnholm/ris-wiki/wiki/traits-s#strict-governor) · cannot fall back below level 3.

| Level | At points | Effects |
|---|---:|---|
| **Benevolent Ruler** | 1 | -1 Unrest |
| **Merciful Ruler** | 3 | -2 Unrest |
| **Humane Ruler** | 7 | -2 Unrest, -1 Squalor |
| **Compassionate Ruler** · epithet _the Kind_ | 10 | -3 Unrest, -2 Squalor |

<details>
<summary>What the game says at each level</summary>

**Benevolent Ruler** — This man likes to see himself as being well-meaning and considerate of his social inferiors.

**Merciful Ruler** — This man has a reputation as a kind and reasonable leader and governor. He extends the olive branch of mercy to the vanquished, so much so that besieged cities have started asking for him before surrendering.

**Humane Ruler** — This man sees power as a means of improving the lot of others, almost regardless of the final consequences.

**Compassionate Ruler** — This man treats his subjects with the care and consideration typically reserved for a close friend or family. His extraordinary kindness inspires fierce loyalty among his subjects.


</details>

Retinue whose arrival is tied to this trait: [Demetrius of Pharos](/Tarnholm/ris-wiki/wiki/ancillaries-d#demetrius-of-pharos), [Obligation Slave](/Tarnholm/ris-wiki/wiki/ancillaries-o#obligation-slave), [Priest of Api](/Tarnholm/ris-wiki/wiki/ancillaries-priesthoods#the-priesthoods), [Priest of Astarte](/Tarnholm/ris-wiki/wiki/ancillaries-priesthoods#the-priesthoods), [Priest of Aveta](/Tarnholm/ris-wiki/wiki/ancillaries-priesthoods#the-priesthoods), [Priest of Mah](/Tarnholm/ris-wiki/wiki/ancillaries-priesthoods#the-priesthoods), [Priest of Opheus](/Tarnholm/ris-wiki/wiki/ancillaries-priesthoods#the-priesthoods), [Priestess of Aphrodite](/Tarnholm/ris-wiki/wiki/ancillaries-priesthoods#the-priesthoods), [Priestess of Astghik](/Tarnholm/ris-wiki/wiki/ancillaries-priesthoods#the-priesthoods), [Priestess of Duillae](/Tarnholm/ris-wiki/wiki/ancillaries-priesthoods#the-priesthoods), [Priestess of Hathor](/Tarnholm/ris-wiki/wiki/ancillaries-priesthoods#the-priesthoods), [Priestess of Ma](/Tarnholm/ris-wiki/wiki/ancillaries-priesthoods#the-priesthoods), and 6 more.

<details>
<summary>How it is gained — 15 triggers, on coming of age, when offered for marriage, when offered for adoption, lesser general offered for adoption</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| on coming of age | +1 | 25% | `Trait STRating < 1 and Trait Selflessness = 5 and Trait Temperament = 5` |
| when offered for marriage | +1 | 30% | `Trait STRating < 1 and Trait Selflessness = 5 and Trait Temperament = 5` |
| when offered for adoption | +1 | 25% | `Trait STRating < 1 and Trait Selflessness = 5 and Trait Temperament = 5` |
| lesser general offered for adoption | +1 | 20% | `Trait STRating < 1 and Trait Selflessness = 5 and Trait Temperament = 5` |
| at the start of the character's turn | +1 | 30% | `Trait STRating < 1 and Trait Selflessness = 5 and Trait Temperament = 5 and AgentType = family` |
| on coming of age | +1 | 20% | `FatherTrait Authoritarian >= 1` |
| on coming of age | +1 | 20% | `FatherTrait AuthoritarianRomanVirtue >= 1` |
| on coming of age | +1 | 80% | `FatherTrait KindRuler >= 1` |
| ending a turn in a settlement | +1 | 1% | `CharacterIsLocal and SettlementOrderLevel law >= 10 and RandomPercent < 11` |
| at the end of the character's turn | +1 | 2% | `Trait Trusting >= 1` |
| at the end of the character's turn | +1 | 1% | `Trait NonAuthoritarian >= 1` |
| at the end of the character's turn | +1 | 1% | `Trait Prim >= 1` |
| on holding games | +1 | 1% | `not CultureType roman` |
| on holding games | +1 | 1% | `Trait GamesFanRomanVice < 3 and ( FactionType romans_julii or FactionType roman_rebels_1 or FactionType roman_rebels_2 )` |
| at the end of the character's turn | +1 | 1% | `Trait Selflessness > 2 and Trait Gambling < 1 and RandomPercent < 5` |

</details>

---

### Bessoi

Appears on every character, agents included · sons inherit it 1% of the time · never on 12 of the cultures.

**Effects:** no stat effects · grants the epithet _the Bessian_

> This man hails from the Bessoi, a powerful tribe in the western Rhodope mountains. The cold, unforgiving weather produces excellent warriors, ruthless and deadly with both javelins and swords.

<details>
<summary>Cultures that never receive it (12)</summary>

[Celtiberian](/Tarnholm/ris-wiki/wiki/cultures-celtiberian) · [Brittonic](/Tarnholm/ris-wiki/wiki/cultures-brittonic) · [Roman](/Tarnholm/ris-wiki/wiki/cultures-roman) · [Egyptian](/Tarnholm/ris-wiki/wiki/cultures-egyptian) · [Ethiopian](/Tarnholm/ris-wiki/wiki/cultures-ethiopian) · [Phoenician](/Tarnholm/ris-wiki/wiki/cultures-carthaginian) · [Libyan](/Tarnholm/ris-wiki/wiki/cultures-libyan) · [Caucasian](/Tarnholm/ris-wiki/wiki/cultures-eastern) · [Anatolian](/Tarnholm/ris-wiki/wiki/cultures-anatolian) · [Iranian](/Tarnholm/ris-wiki/wiki/cultures-iranian) · [Arab](/Tarnholm/ris-wiki/wiki/cultures-arab) · [Indian](/Tarnholm/ris-wiki/wiki/cultures-indian)

</details>

_No trigger in the file grants this trait. It comes from the campaign script, from birth, or from inheritance — the trait file itself does not say which._

---

### Betrayal Attempt

Appears on family members — generals, governors, leaders · pulls against [Effect Removed](/Tarnholm/ris-wiki/wiki/traits-e#effect-removed) · at most **1** character may hold it.

**Effects:** -1 Troop Morale

> After foiling a plot by some of his officers to hand over the city to the enemy, this general is now on high alert. The conspirators were all executed, but to ensure that no one else gets the same idea, the general handed out large rewards to his officers.

<details>
<summary>How it is gained — 3 triggers, at the start of the character's turn</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| at the start of the character's turn | +1 | 1% | `Trait Betrayal_Attempt = 0 and Trait GoodSiegeDefender = 0 and Trait Disciplinarian < 3 and Trait NaturalCharisma < 5 and IsUnderSiege and RandomPercent < 10 and CharacterIsLocal` |
| at the start of the character's turn | +1 | 1% | `Trait Betrayal_Attempt = 0 and Trait BadCommander > 0 and Trait Disciplinarian < 3 and IsUnderSiege and CharacterIsLocal` |
| at the start of the character's turn | +1 | 3% | `Trait Betrayal_Attempt = 0 and Trait BadGeneral > 0 and IsUnderSiege and CharacterIsLocal` |

</details>

---

### Betrayed by Guides

Appears on family members — generals, governors, leaders · pulls against [Misguided by Local Guides](/Tarnholm/ris-wiki/wiki/traits-m#misguided-by-local-guides) · at most **1** character may hold it · never on 4 of the cultures.

**Effects:** -100 Movement Points, -1 Line of Sight

> In the dense, unfamiliar forests of these lands, the general entrusted local guides to lead his forces through hidden paths. However, the guides' knowledge proved unreliable, or perhaps intentionally misleading, and hours later, surrounded by nothing but trees and eerie silence, the soldiers realized they were lost and the guides were gone.

<details>
<summary>Cultures that never receive it (4)</summary>

[Gallic](/Tarnholm/ris-wiki/wiki/cultures-barbarian) · [Dacian](/Tarnholm/ris-wiki/wiki/cultures-dacian) · [Brittonic](/Tarnholm/ris-wiki/wiki/cultures-brittonic) · [Germanic](/Tarnholm/ris-wiki/wiki/cultures-germanic)

</details>

<details>
<summary>How it is gained — 6 triggers, at the end of the character's turn (1 remove points)</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| at the end of the character's turn | loses1 | 100% | `Trait Misled_Local_Guides > 0` |
| at the end of the character's turn | +1 | 100% | `Trait Bad_Scout > 0 and Trait Misguided_Local_Guides < 1 and Trait Misled_Local_Guides < 1 and Trait Stalled_By_Weather < 1 and RandomPercent < 3 and RemainingMPPercentage < 80 and Trait Interested_Geography < 2 and not …` |
| at the end of the character's turn | +1 | 100% | `Trait Uninterested_Geography > 0 and Trait Misled_Local_Guides < 1 and Trait Misled_Local_Guides < 1 and InBarbarianLands and Trait Stalled_By_Weather < 1 and Trait Interested_Geography < 2 and RandomPercent < 3 and Rema…` |
| at the end of the character's turn | +1 | 100% | `Trait Trusting > 0 and Trait Misguided_Local_Guides < 1 and Trait Misled_Local_Guides < 1 and Trait GeneralExperience < 4 and Trait Interested_Geography < 2 and RemainingMPPercentage < 80 and InBarbarianLands and RandomP…` |
| at the end of the character's turn | +1 | 100% | `Trait Hasty_Commander > 1 and Trait Misguided_Local_Guides < 1 and Trait Misled_Local_Guides < 1 and InBarbarianLands and Trait GeneralExperience < 4 and RemainingMPPercentage < 80 and RandomPercent < 3 and Trait Interes…` |
| at the end of the character's turn | +1 | 100% | `Trait NaturalIntelligence < 3 and Trait Misguided_Local_Guides < 1 and Trait Misled_Local_Guides < 1 and Trait GeneralExperience < 4 and RandomPercent < 3 and not IsBesieging and Trait Interested_Geography < 2 and InEnem…` |

</details>

---

### Bigamous

Appears on family members — generals, governors, leaders · pulls against [Trigamous](/Tarnholm/ris-wiki/wiki/traits-t#trigamous) · at most **90** characters may hold it · never on 15 of the cultures.

**Effects:** +1 Fertility

> This man now has two wives at the same time and seems to enjoy both of their company. While others wonder how he manages to keep the peace, he shrugs it off, claiming it’s all about balance, charm, and not forgetting their birthday.

<details>
<summary>Cultures that never receive it (15)</summary>

[Gallic](/Tarnholm/ris-wiki/wiki/cultures-barbarian) · [Germanic](/Tarnholm/ris-wiki/wiki/cultures-germanic) · [Celtiberian](/Tarnholm/ris-wiki/wiki/cultures-celtiberian) · [Brittonic](/Tarnholm/ris-wiki/wiki/cultures-brittonic) · [Scythian](/Tarnholm/ris-wiki/wiki/cultures-scythian) · [Roman](/Tarnholm/ris-wiki/wiki/cultures-roman) · [Egyptian](/Tarnholm/ris-wiki/wiki/cultures-egyptian) · [Ethiopian](/Tarnholm/ris-wiki/wiki/cultures-ethiopian) · [Libyan](/Tarnholm/ris-wiki/wiki/cultures-libyan) · [Caucasian](/Tarnholm/ris-wiki/wiki/cultures-eastern) · [Anatolian](/Tarnholm/ris-wiki/wiki/cultures-anatolian) · [Iranian](/Tarnholm/ris-wiki/wiki/cultures-iranian) · [Arab](/Tarnholm/ris-wiki/wiki/cultures-arab) · [Indian](/Tarnholm/ris-wiki/wiki/cultures-indian) · [Phoenician](/Tarnholm/ris-wiki/wiki/cultures-carthaginian)

</details>

<details>
<summary>How it is gained — 4 triggers, on marriage, lesser general offered for adoption, when offered for marriage, when offered for adoption</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| on marriage | +1 | 35% | `Trait NaturalEnergy > 2 and CultureType thracian and Trait Thracian_Bigamous < 1` |
| lesser general offered for adoption | +1 | 35% | `Trait NaturalEnergy > 2 and CultureType thracian and Trait Thracian_Bigamous < 1` |
| when offered for marriage | +1 | 35% | `Trait NaturalEnergy > 2 and CultureType thracian and Trait Thracian_Bigamous < 1` |
| when offered for adoption | +1 | 35% | `Trait NaturalEnergy > 2 and CultureType thracian and Trait Thracian_Bigamous < 1` |

</details>

---

### Biography

Appears on family members — generals, governors, leaders.

**Effects:** +1 Influence

> Andragoras was an Iranian satrap of the Seleucid provinces of Parthia and Hyrcania under the Seleucid rulers Antiochos I Soter and Antiochos II Theos. He later revolted against his overlords, ruling independently from 245 BC till his death following an invasion of his territories by the Parni.

_No trigger in the file grants this trait. It comes from the campaign script, from birth, or from inheritance — the trait file itself does not say which._

---

### Biography (GisgoBiography)

Appears on family members — generals, governors, leaders.

**Effects:** no stat effects

> Gisqo makes his appearance in history as being under siege by Romans at Agrigentum in 261 BC. The siege lasted for months, after which it fell to Rome.

_No trigger in the file grants this trait. It comes from the campaign script, from birth, or from inheritance — the trait file itself does not say which._

---

### Biography (Gonatas)

Appears on family members — generals, governors, leaders.

**Effects:** +1 Law · grants the epithet _II Gonatas_

> Antigonos II Gonatas (c.320 – 239 BC) was a Makedonian ruler who solidified the position of the Antigonid dynasty in Makedonia after a long period defined by anarchy and chaos and acquired fame for his victory over the Gauls who had invaded the Balkans.

_No trigger in the file grants this trait. It comes from the campaign script, from birth, or from inheritance — the trait file itself does not say which._

---

### Biography (HamilcarBarcaBiography)

Appears on family members — generals, governors, leaders.

**Effects:** no stat effects

> Barca means "lightning". At first, it was a nickname, but later referred to the Barcid faction of Carthaginian politics, the more democratic elements supported by the populace.

_No trigger in the file grants this trait. It comes from the campaign script, from birth, or from inheritance — the trait file itself does not say which._

---

### Biography (HannoBiography)

Appears on family members — generals, governors, leaders.

**Effects:** no stat effects

> Hanno II the "Great" was a wealthy and powerful Carthaginian aristocrat, based on the land he owned in Africa and the Iberian Peninsula

_No trigger in the file grants this trait. It comes from the campaign script, from birth, or from inheritance — the trait file itself does not say which._

---

### Bisaltai

Appears on every character, agents included · sons inherit it 1% of the time · never on 12 of the cultures.

**Effects:** no stat effects · grants the epithet _the Bisaltian_

> This man hails from the Bisaltai, a tribe of warriors residing near the lower Strymon river between Amphipolis and Heraklea Sintika. Though they have been ruled by the Macedonians for a long time, they are still relied upon for troops and supplies from their fertile river valleys.

<details>
<summary>Cultures that never receive it (12)</summary>

[Celtiberian](/Tarnholm/ris-wiki/wiki/cultures-celtiberian) · [Brittonic](/Tarnholm/ris-wiki/wiki/cultures-brittonic) · [Roman](/Tarnholm/ris-wiki/wiki/cultures-roman) · [Egyptian](/Tarnholm/ris-wiki/wiki/cultures-egyptian) · [Ethiopian](/Tarnholm/ris-wiki/wiki/cultures-ethiopian) · [Phoenician](/Tarnholm/ris-wiki/wiki/cultures-carthaginian) · [Libyan](/Tarnholm/ris-wiki/wiki/cultures-libyan) · [Caucasian](/Tarnholm/ris-wiki/wiki/cultures-eastern) · [Anatolian](/Tarnholm/ris-wiki/wiki/cultures-anatolian) · [Iranian](/Tarnholm/ris-wiki/wiki/cultures-iranian) · [Arab](/Tarnholm/ris-wiki/wiki/cultures-arab) · [Indian](/Tarnholm/ris-wiki/wiki/cultures-indian)

</details>

_No trigger in the file grants this trait. It comes from the campaign script, from birth, or from inheritance — the trait file itself does not say which._

---

### Bisanthian

Appears on every character, agents included · sons inherit it 1% of the time · never on 17 of the cultures.

**Effects:** no stat effects · grants the epithet _of Bisanthe_

> This man is from Bisanthe on the Propontis.

<details>
<summary>Cultures that never receive it (17)</summary>

[Gallic](/Tarnholm/ris-wiki/wiki/cultures-barbarian) · [Germanic](/Tarnholm/ris-wiki/wiki/cultures-germanic) · [Dacian](/Tarnholm/ris-wiki/wiki/cultures-dacian) · [Celtiberian](/Tarnholm/ris-wiki/wiki/cultures-celtiberian) · [Brittonic](/Tarnholm/ris-wiki/wiki/cultures-brittonic) · [Thracian](/Tarnholm/ris-wiki/wiki/cultures-thracian) · [Scythian](/Tarnholm/ris-wiki/wiki/cultures-scythian) · [Roman](/Tarnholm/ris-wiki/wiki/cultures-roman) · [Egyptian](/Tarnholm/ris-wiki/wiki/cultures-egyptian) · [Ethiopian](/Tarnholm/ris-wiki/wiki/cultures-ethiopian) · [Phoenician](/Tarnholm/ris-wiki/wiki/cultures-carthaginian) · [Libyan](/Tarnholm/ris-wiki/wiki/cultures-libyan) · [Caucasian](/Tarnholm/ris-wiki/wiki/cultures-eastern) · [Anatolian](/Tarnholm/ris-wiki/wiki/cultures-anatolian) · [Iranian](/Tarnholm/ris-wiki/wiki/cultures-iranian) · [Arab](/Tarnholm/ris-wiki/wiki/cultures-arab) · [Indian](/Tarnholm/ris-wiki/wiki/cultures-indian)

</details>

<details>
<summary>How it is gained — 12 triggers, when offered for marriage, when offered for adoption, lesser general offered for adoption</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| when offered for marriage | +1 | 100% | `FactionType athens and Trait GreekCityAssigned < 1 and I_SettlementOwner Philippoi = athens and RandomPercent < 3` |
| when offered for adoption | +1 | 100% | `FactionType athens and Trait GreekCityAssigned < 1 and I_SettlementOwner Philippoi = athens and RandomPercent < 3` |
| lesser general offered for adoption | +1 | 100% | `FactionType athens and Trait GreekCityAssigned < 1 and I_SettlementOwner Philippoi = athens and RandomPercent < 3` |
| when offered for marriage | +1 | 100% | `FactionType seleucid and Trait GreekCityAssigned < 1 and I_SettlementOwner Philippoi = seleucid and RandomPercent < 3` |
| when offered for adoption | +1 | 100% | `FactionType seleucid and Trait GreekCityAssigned < 1 and I_SettlementOwner Philippoi = seleucid and RandomPercent < 3` |
| lesser general offered for adoption | +1 | 100% | `FactionType seleucid and Trait GreekCityAssigned < 1 and I_SettlementOwner Philippoi = seleucid and RandomPercent < 3` |
| when offered for marriage | +1 | 100% | `FactionType ptolemaic and Trait GreekCityAssigned < 1 and I_SettlementOwner Philippoi = ptolemaic and RandomPercent < 3` |
| when offered for adoption | +1 | 100% | `FactionType ptolemaic and Trait GreekCityAssigned < 1 and I_SettlementOwner Philippoi = ptolemaic and RandomPercent < 3` |
| lesser general offered for adoption | +1 | 100% | `FactionType ptolemaic and Trait GreekCityAssigned < 1 and I_SettlementOwner Philippoi = ptolemaic and RandomPercent < 3` |
| when offered for marriage | +1 | 100% | `FactionType antigonid and Trait GreekCityAssigned < 1 and I_SettlementOwner Philippoi = antigonid and RandomPercent < 3` |
| when offered for adoption | +1 | 100% | `FactionType antigonid and Trait GreekCityAssigned < 1 and I_SettlementOwner Philippoi = antigonid and RandomPercent < 3` |
| lesser general offered for adoption | +1 | 100% | `FactionType antigonid and Trait GreekCityAssigned < 1 and I_SettlementOwner Philippoi = antigonid and RandomPercent < 3` |

</details>

---

### Bistones

Appears on every character, agents included · sons inherit it 1% of the time · never on 12 of the cultures.

**Effects:** no stat effects · grants the epithet _the Bistonian_

> This man hail from the Bistones, a Thracian tribe living around the eponymous lake. In the past, they may have been neighbours of the Kikonians, and Sapaians.

<details>
<summary>Cultures that never receive it (12)</summary>

[Celtiberian](/Tarnholm/ris-wiki/wiki/cultures-celtiberian) · [Brittonic](/Tarnholm/ris-wiki/wiki/cultures-brittonic) · [Roman](/Tarnholm/ris-wiki/wiki/cultures-roman) · [Egyptian](/Tarnholm/ris-wiki/wiki/cultures-egyptian) · [Ethiopian](/Tarnholm/ris-wiki/wiki/cultures-ethiopian) · [Phoenician](/Tarnholm/ris-wiki/wiki/cultures-carthaginian) · [Libyan](/Tarnholm/ris-wiki/wiki/cultures-libyan) · [Caucasian](/Tarnholm/ris-wiki/wiki/cultures-eastern) · [Anatolian](/Tarnholm/ris-wiki/wiki/cultures-anatolian) · [Iranian](/Tarnholm/ris-wiki/wiki/cultures-iranian) · [Arab](/Tarnholm/ris-wiki/wiki/cultures-arab) · [Indian](/Tarnholm/ris-wiki/wiki/cultures-indian)

</details>

_No trigger in the file grants this trait. It comes from the campaign script, from birth, or from inheritance — the trait file itself does not say which._

---

### Bithynian Culture

Appears on every character, agents included · pulls against [Roman Culture](/Tarnholm/ris-wiki/wiki/traits-r#roman-culture), Greek Culture, [Egyptian Culture](/Tarnholm/ris-wiki/wiki/traits-e#egyptian-culture), [Anatolian Culture](/Tarnholm/ris-wiki/wiki/traits-a#anatolian-culture), [Mesopotamian Culture](/Tarnholm/ris-wiki/wiki/traits-m#mesopotamian-culture), [Germanic Culture](/Tarnholm/ris-wiki/wiki/traits-g#germanic-culture), [Celtic Culture](/Tarnholm/ris-wiki/wiki/traits-c#celtic-culture), [Iberian Culture](/Tarnholm/ris-wiki/wiki/traits-i#iberian-culture), [Scythian Culture](/Tarnholm/ris-wiki/wiki/traits-s#scythian-culture), [Illyrian Culture](/Tarnholm/ris-wiki/wiki/traits-i#illyrian-culture), [Phoenician Culture](/Tarnholm/ris-wiki/wiki/traits-p#phoenician-culture), [Libyan Culture](/Tarnholm/ris-wiki/wiki/traits-l#libyan-culture), [Indian](/Tarnholm/ris-wiki/wiki/traits-i#indian), [Iranian Culture](/Tarnholm/ris-wiki/wiki/traits-i#iranian-culture), [Armenian Roots](/Tarnholm/ris-wiki/wiki/traits-a#armenian-roots), [Arab Roots](/Tarnholm/ris-wiki/wiki/traits-a#arab-roots), [Judaean Roots](/Tarnholm/ris-wiki/wiki/traits-j#judaean-roots), [Ethiopian Roots](/Tarnholm/ris-wiki/wiki/traits-e#ethiopian-roots), [Baltic Roots](/Tarnholm/ris-wiki/wiki/traits-b#baltic-roots), [Assyrian Roots](/Tarnholm/ris-wiki/wiki/traits-a#assyrian-roots), [Caucasian Roots](/Tarnholm/ris-wiki/wiki/traits-c#caucasian-roots), [Mysian Culture](/Tarnholm/ris-wiki/wiki/traits-m#mysian-culture), [Lydian Culture](/Tarnholm/ris-wiki/wiki/traits-l#lydian-culture), [Carian Culture](/Tarnholm/ris-wiki/wiki/traits-c#carian-culture), [Lycian Culture](/Tarnholm/ris-wiki/wiki/traits-l#lycian-culture), [Pamphylian Culture](/Tarnholm/ris-wiki/wiki/traits-p#pamphylian-culture), [Pisidian Culture](/Tarnholm/ris-wiki/wiki/traits-p#pisidian-culture), [Phrygian Culture](/Tarnholm/ris-wiki/wiki/traits-p#phrygian-culture), [Paphlagonian Culture](/Tarnholm/ris-wiki/wiki/traits-p#paphlagonian-culture), [Lycaonian Culture](/Tarnholm/ris-wiki/wiki/traits-l#lycaonian-culture), [Isaurian Culture](/Tarnholm/ris-wiki/wiki/traits-i#isaurian-culture), [Cilician](/Tarnholm/ris-wiki/wiki/traits-c#cilician), [Cappadocian Culture](/Tarnholm/ris-wiki/wiki/traits-c#cappadocian-culture), [Paeonian Culture](/Tarnholm/ris-wiki/wiki/traits-p#paeonian-culture), [Triballian Culture](/Tarnholm/ris-wiki/wiki/traits-t#triballian-culture), [Venetic Roots](/Tarnholm/ris-wiki/wiki/traits-v#venetic-roots), [Delmato-Pannonian Roots](/Tarnholm/ris-wiki/wiki/traits-d#delmato-pannonian-roots), [Dardanian Roots](/Tarnholm/ris-wiki/wiki/traits-d#dardanian-roots), [Liburnian Roots](/Tarnholm/ris-wiki/wiki/traits-l#liburnian-roots), [Cypriot Greek Culture](/Tarnholm/ris-wiki/wiki/traits-c#cypriot-greek-culture), [Epirote Culture](/Tarnholm/ris-wiki/wiki/traits-e#epirote-culture), [Makedonian Culture](/Tarnholm/ris-wiki/wiki/traits-m#makedonian-culture) · sons inherit it 1% of the time.

**Effects:** +1 [Bithynian](/Tarnholm/ris-wiki/wiki/religions-bithynian) belief

> This man is Bithynian. He has a special fondness for mountains and goats.

<details>
<summary>How it is gained — 21 triggers, when offered for adoption, lesser general offered for adoption, when offered for marriage, at the start of the character's turn</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| when offered for adoption | +1 | 10% | `FactionType getae and FactionLeaderTrait BeingThracian > 0` |
| lesser general offered for adoption | +1 | 10% | `FactionType getae and FactionLeaderTrait BeingThracian > 0` |
| when offered for marriage | +1 | 10% | `FactionType getae and FactionLeaderTrait BeingThracian > 0` |
| when offered for adoption | +1 | 10% | `FactionType getae and FactionLeaderTrait BeingScythian > 0` |
| lesser general offered for adoption | +1 | 10% | `FactionType getae and FactionLeaderTrait BeingScythian > 0` |
| when offered for marriage | +1 | 10% | `FactionType getae and FactionLeaderTrait BeingScythian > 0` |
| when offered for adoption | +1 | 10% | `FactionType getae and FactionLeaderTrait BeingThracian < 1 and FactionLeaderTrait BeingScythian < 1` |
| lesser general offered for adoption | +1 | 10% | `FactionType getae and FactionLeaderTrait BeingThracian < 1 and FactionLeaderTrait BeingScythian < 1` |
| when offered for marriage | +1 | 10% | `FactionType getae and FactionLeaderTrait BeingThracian < 1 and FactionLeaderTrait BeingScythian < 1` |
| at the start of the character's turn | +1 | 15% | `FactionType getae and Trait BeingThracian < 1 and Trait BeingScythian < 1 and Trait BeingBithynian < 1 and Trait BeingPaeonian < 1 and Trait BeingTriballian < 1` |
| agent created | +1 | 100% | `AgentType = diplomat and Trait ReligionAssigned < 1 and FactionType bithynia` |
| agent created | +1 | 100% | `AgentType = assassin and Trait ReligionAssigned < 1 and FactionType bithynia` |
| agent created | +1 | 100% | `AgentType = spy and Trait ReligionAssigned < 1 and FactionType bithynia` |
| on coming of age | +1 | 100% | `FactionType bithynia` |
| when offered for adoption | +1 | 100% | `FactionType bithynia` |
| lesser general offered for adoption | +1 | 100% | `FactionType bithynia` |
| when offered for marriage | +1 | 100% | `FactionType bithynia` |
| at the start of the character's turn | +1 | 100% | `FactionType bithynia and Trait BeingBithynian < 1` |
| when offered for adoption | +1 | 5% | `FactionType pontus and Trait BeingBithynian < 1 and Trait ReligionAssigned < 1` |
| lesser general offered for adoption | +1 | 5% | `FactionType pontus and Trait BeingBithynian < 1 and Trait ReligionAssigned < 1` |
| when offered for marriage | +1 | 5% | `FactionType pontus and Trait BeingBithynian < 1 and Trait ReligionAssigned < 1` |

</details>

---

### Bithynoi

Appears on every character, agents included · sons inherit it 1% of the time · never on 17 of the cultures.

**Effects:** no stat effects · grants the epithet _the Bithynian_

> This man hails from the Bithynoi, a tribe that created a powerful kingdom between the Bosporos and the lower Sangarios. Since their unification under Doidalsos, the founder of the Bithynian dystasty, they successfully defended their territory against the Persians, the satraps of Alexander and his successors. It was only against Nikomedes I and his Galatian mercenaries that the Bityhnians finally had to cede territory and halt their expansion. Nonetheless, the Bithynians are feared for their ability in combat among all the various peoples of Asia Minor.

<details>
<summary>Cultures that never receive it (17)</summary>

[Gallic](/Tarnholm/ris-wiki/wiki/cultures-barbarian) · [Germanic](/Tarnholm/ris-wiki/wiki/cultures-germanic) · [Dacian](/Tarnholm/ris-wiki/wiki/cultures-dacian) · [Celtiberian](/Tarnholm/ris-wiki/wiki/cultures-celtiberian) · [Brittonic](/Tarnholm/ris-wiki/wiki/cultures-brittonic) · [Thracian](/Tarnholm/ris-wiki/wiki/cultures-thracian) · [Scythian](/Tarnholm/ris-wiki/wiki/cultures-scythian) · [Roman](/Tarnholm/ris-wiki/wiki/cultures-roman) · [Egyptian](/Tarnholm/ris-wiki/wiki/cultures-egyptian) · [Ethiopian](/Tarnholm/ris-wiki/wiki/cultures-ethiopian) · [Phoenician](/Tarnholm/ris-wiki/wiki/cultures-carthaginian) · [Libyan](/Tarnholm/ris-wiki/wiki/cultures-libyan) · [Caucasian](/Tarnholm/ris-wiki/wiki/cultures-eastern) · [Anatolian](/Tarnholm/ris-wiki/wiki/cultures-anatolian) · [Iranian](/Tarnholm/ris-wiki/wiki/cultures-iranian) · [Arab](/Tarnholm/ris-wiki/wiki/cultures-arab) · [Indian](/Tarnholm/ris-wiki/wiki/cultures-indian)

</details>

_No trigger in the file grants this trait. It comes from the campaign script, from birth, or from inheritance — the trait file itself does not say which._

---

### Blessed

Appears on family members — generals, governors, leaders · at most **1** character may hold it.

**Effects:** +1 Influence · grants the epithet _the Blessed_

> This man seems to have been blessed by the gods, who showered him with an abundance of luck and charisma. His good looks, health, and talent for winning friends everywhere he goes make him the envy of many.

<details>
<summary>How it is gained — 1 trigger, at the end of the character's turn</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| at the end of the character's turn | +1 | 1% | `Trait TheScholar < 1 and Trait TheSick < 1 and Trait TheWise < 1 and Trait Insane <= 1 and Trait Energetic > 1 and Trait TheUnlucky < 1 and Trait HerculesDescendant < 1 and Trait NaturalCharisma > 4` |

</details>

---

### Blessed by Melqart

Appears on every character, agents included.

**Effects:** +1 Influence

> Having spent time among the citizens of Gades, this general has partaken in their sacred hospitality. He has poured libations at the Great Sanctuary, joined in communal feasting, and solemnized the pacts with dog sacrifices into the deep ritual pits.

<details>
<summary>How it is gained — 1 trigger, ending a turn in a settlement</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| ending a turn in a settlement | +1 | 100% | `FactionType carthage and SettlementName Gades and Trait Gades_Journey > 0` |

</details>

---

### Blessed by the Oracle

Appears on family members — generals, governors, leaders · at most **1** character may hold it.

**Effects:** +1 Influence

> During his visit to Delphi, this man seems to have charmed Apollo, either through flattering words or impressive sacrifices. Now, with the god’s favour, he walks a little taller, and people flock to his side.

<details>
<summary>How it is gained — 1 trigger, ending a turn in a settlement</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| ending a turn in a settlement | +1 | 1% | `Trait AttunedGovernor > 0 and SettlementName Delphoi and Trait Selflessness > 3 and Trait Temperament > 3 and Trait Oracle_Blessed < 1 and Attribute Management > 4 and RandomPercent < 10` |

</details>

---

### Blessing of Melqart

Appears on every character, agents included · at most **3** characters may hold it.

**Effects:** no stat effects

> This man seeks to journey to the ancient city of Gades to visit the famed Temple of Melqart. Like the ambitious generals before him, he seeks divine legitimacy, the favour of the great protector of Tyre, and the goodwill of Gades' ruling oligarchy.

<details>
<summary>How it is gained — 2 triggers, ending a turn in a settlement</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| ending a turn in a settlement | +1 | 100% | `FactionType carthage and SettlementName Gades and Trait Gades_Journey > 0` |
| ending a turn in a settlement | +1 | 2% | `FactionType carthage and not SettlementName Gades and Trait Pious > 1 and Trait Gades_Rites < 1 and Trait Tyre_Journey < 1 and Trait Gades_Journey < 1 and I_SettlementOwner Gades = carthage` |

</details>

---

### Blood Debt to Rome

Appears on family members — generals, governors, leaders · pulls against [A Bit Too Close to Rome](/Tarnholm/ris-wiki/wiki/traits-fears-and-hatreds#the-traits) · never on 1 of the cultures.

**Effects:** +1 Combat vs Rome, +1 Combat vs Roman Rebels, +1 Combat vs Roman Rebels

> By being defeated in battle, this general was publicly humiliated by the Roman arrogance, his honour stained before his men and the gods. He has sworn that Roman blood will wash away this shame, saying: "I swear this insult will be answered. Every Roman mother will weep for what I shall do to her sons".

<details>
<summary>Cultures that never receive it (1)</summary>

[Roman](/Tarnholm/ris-wiki/wiki/cultures-roman)

</details>

<details>
<summary>How it is gained — 3 triggers, after a battle</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| after a battle | +1 | 30% | `IsGeneral and not WonBattle and I_ConflictType Normal and BattleOdds >= 0.5 and BattleOdds < 1.5 and Trait HatesRoman > 0 and GeneralFoughtFaction romans_julii` |
| after a battle | +1 | 30% | `IsGeneral and not WonBattle and I_ConflictType Normal and BattleOdds >= 0.5 and BattleOdds < 1.5 and Trait HatesRoman > 0 and GeneralFoughtFaction roman_rebels_1` |
| after a battle | +1 | 30% | `IsGeneral and not WonBattle and I_ConflictType Normal and BattleOdds >= 0.5 and BattleOdds < 1.5 and Trait HatesRoman > 0 and GeneralFoughtFaction roman_rebels_2` |

</details>

---

### Bloody

Appears on family members — generals, governors, leaders · **3** levels · pulls against [Lily-Livered](/Tarnholm/ris-wiki/wiki/traits-l#lily-livered), [No Taste for Blood](/Tarnholm/ris-wiki/wiki/traits-n#no-taste-for-blood) · cannot fall back below level 2.

| Level | At points | Effects |
|---|---:|---|
| **Bloody** | 1 | +1 Troop Morale |
| **Sanguinary** | 3 | -1 Troop Morale, -1 Influence |
| **Bloodthirsty** | 5 | -1 Command, -3 Troop Morale, -2 Influence |

<details>
<summary>What the game says at each level</summary>

**Bloody** — This man enjoys the sight of blood, particularly that of his enemies.

**Sanguinary** — This man's obvious relish for bloodshed is beginning to worry his associates and underlings.

**Bloodthirsty** — This man has an open delight in bloodshed for its own sake. Some find this unbecoming and disturbing.


</details>

Retinue whose arrival is tied to this trait: [Heads Collection](/Tarnholm/ris-wiki/wiki/ancillaries-h#heads-collection), [Priest of Cariocecus](/Tarnholm/ris-wiki/wiki/ancillaries-priesthoods#the-priesthoods), [Priest of Donar](/Tarnholm/ris-wiki/wiki/ancillaries-priesthoods#the-priesthoods), [Priest of Fravashi](/Tarnholm/ris-wiki/wiki/ancillaries-priesthoods#the-priesthoods), [Priest of Hayk](/Tarnholm/ris-wiki/wiki/ancillaries-priesthoods#the-priesthoods), [Priest of Herakles](/Tarnholm/ris-wiki/wiki/ancillaries-priesthoods#the-priesthoods), [Priest of Mars](/Tarnholm/ris-wiki/wiki/ancillaries-priesthoods#the-priesthoods), [Priest of Resheph](/Tarnholm/ris-wiki/wiki/ancillaries-priesthoods#the-priesthoods), [Priest of Scythes](/Tarnholm/ris-wiki/wiki/ancillaries-priesthoods#the-priesthoods), [Priest of Set](/Tarnholm/ris-wiki/wiki/ancillaries-priesthoods#the-priesthoods), [Priest of Taranis](/Tarnholm/ris-wiki/wiki/ancillaries-priesthoods#the-priesthoods), [Priest of Zibelthiurdos](/Tarnholm/ris-wiki/wiki/ancillaries-priesthoods#the-priesthoods).

<details>
<summary>How it is gained — 20 triggers, when offered for marriage, when offered for adoption, lesser general offered for adoption, on coming of age</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| when offered for marriage | +1 | 5% | `Trait NaturalIntelligence < 3 and Trait NaturalCharisma < 3 and Trait NaturalEnergy > 2` |
| when offered for marriage | +1 | 5% | `Trait NaturalIntelligence < 3 and Trait NaturalCharisma > 2 and Trait NaturalEnergy < 3` |
| when offered for marriage | +1 | 5% | `Trait NaturalIntelligence < 3 and Trait NaturalCharisma > 2 and Trait NaturalEnergy > 2` |
| when offered for marriage | +1 | 5% | `Trait NaturalIntelligence > 2 and Trait NaturalCharisma < 3 and Trait NaturalEnergy > 2` |
| when offered for marriage | +1 | 5% | `Trait NaturalIntelligence > 2 and Trait NaturalCharisma > 2 and Trait NaturalEnergy < 3` |
| when offered for adoption | +1 | 5% | `Trait NaturalIntelligence < 3 and Trait NaturalCharisma > 2 and Trait NaturalEnergy > 2` |
| when offered for adoption | +1 | 5% | `Trait NaturalIntelligence > 2 and Trait NaturalCharisma < 3 and Trait NaturalEnergy < 3` |
| when offered for adoption | +1 | 10% | `Trait NaturalIntelligence > 2 and Trait NaturalCharisma < 3 and Trait NaturalEnergy > 2` |
| when offered for adoption | +1 | 5% | `Trait NaturalIntelligence > 2 and Trait NaturalCharisma > 2 and Trait NaturalEnergy < 3` |
| lesser general offered for adoption | +1 | 5% | `Trait NaturalIntelligence < 3 and Trait NaturalCharisma > 2 and Trait NaturalEnergy < 3` |
| lesser general offered for adoption | +1 | 10% | `Trait NaturalIntelligence < 3 and Trait NaturalCharisma > 2 and Trait NaturalEnergy > 2` |
| lesser general offered for adoption | +1 | 5% | `Trait NaturalIntelligence > 2 and Trait NaturalCharisma < 3 and Trait NaturalEnergy > 2` |
| on coming of age | +1 | 20% | `FatherTrait Haemophobic >= 1` |
| on coming of age | +1 | 8% | always |
| after a battle | +1 | 15% | `GeneralNumKillsInBattle > 8` |
| exterminate population | +1 | 20% | always |
| lesser general offered for adoption | +1 | 10% | always |
| when offered for adoption | +1 | 5% | `CultureType roman and not FactionType slave` |
| lesser general offered for adoption | +1 | 5% | `CultureType roman and not FactionType slave` |
| when offered for marriage | +1 | 5% | `CultureType roman and not FactionType slave` |

</details>

---

### Blurred Vision

Appears on family members — generals, governors, leaders · **3** levels · at most **10** characters may hold it.

| Level | At points | Effects |
|---|---:|---|
| **Blurred Vision** | 4 | -1 Line of Sight |
| **Partially Blind** | 8 | -2 Line of Sight, -2 Movement Points |
| **Blind** · epithet _the Blind_ | 12 | -2 Line of Sight, -3 Movement Points, -1 Influence |

<details>
<summary>What the game says at each level</summary>

**Blurred Vision** — It seems that the passing of the years has clouded this man's vision. He has begun to squint as if the world has suddenly become foggy...

**Partially Blind** — This man can no longer clearly distinguish between men and gods. He sees outlines where there used to be shapes, and confuses shadows with enemy warriors...

**Blind** — They say that blind people, like the bard Homer, have the gift of seeing beyond mundane things, yet this man can barely make out what is in front of him. He frequently stumbles over furniture and confuses family members with strangers.


</details>

<details>
<summary>How it is gained — 1 trigger, at the end of the character's turn</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| at the end of the character's turn | +1 | 1% | `Trait TurnsAlive > 3 and Trait TheBlessed < 1 and Trait TheUnlucky < 1 and Trait HaleAndHearty < 1 and Trait TheSick < 1 and Trait Blindness < 3 and Trait Deafness < 1` |

</details>

---

### Boii Nobles Liberated

Appears on family members — generals, governors, leaders.

**Effects:** no stat effects

> After conquering the last Boii settlement in Cisalpine Gaul, several war-chiefs and elders of the Boii tribe were captured and taken in our camp. Determined to rescue their leaders, the Boian council collected gold, silver and vast herds of livestock as a ransom payment.

<details>
<summary>How it is gained — 2 triggers, enslave population, character selected (1 remove points)</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| enslave population | +1 | 15% | `TargetFactionType cisalpine_boii and Trait Boii_Hostages < 1` |
| character selected | loses1 | 100% | `Trait Boii_Hostages = 1` |

</details>

---

### Boiorix

Appears on family members — generals, governors, leaders · pulls against [Orbios](/Tarnholm/ris-wiki/wiki/traits-o#orbios).

**Effects:** +1 Influence, +1 Law, +1 Hit Points, +3 Personal Security, +2 Fertility, +4 Movement Points

> "King of the Boii"--Whither the Boii warriors march, where the rule of law is recognized, there shall be found the mark of this man. The Boii nation bends the knee before its great leader; long may he live!

<details>
<summary>How it is gained — 1 trigger, on becoming faction leader</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| on becoming faction leader | +2 | 100% | `FactionType boii` |

</details>

---

### Boiotian

Appears on family members — generals, governors, leaders · sons inherit it 1% of the time · never on 17 of the cultures.

**Effects:** +1 Farming, -1 Management · grants the epithet _of Boiotia_

> This man hails from Boiotia, the home of the poet Pindar and the great Epaminondas, a land of epic heroes and legendary battles. It is known for its deep lakes and its bronze clad Hoplites and is organised as an ancient league of cities.

<details>
<summary>Cultures that never receive it (17)</summary>

[Gallic](/Tarnholm/ris-wiki/wiki/cultures-barbarian) · [Germanic](/Tarnholm/ris-wiki/wiki/cultures-germanic) · [Dacian](/Tarnholm/ris-wiki/wiki/cultures-dacian) · [Celtiberian](/Tarnholm/ris-wiki/wiki/cultures-celtiberian) · [Brittonic](/Tarnholm/ris-wiki/wiki/cultures-brittonic) · [Thracian](/Tarnholm/ris-wiki/wiki/cultures-thracian) · [Scythian](/Tarnholm/ris-wiki/wiki/cultures-scythian) · [Roman](/Tarnholm/ris-wiki/wiki/cultures-roman) · [Egyptian](/Tarnholm/ris-wiki/wiki/cultures-egyptian) · [Ethiopian](/Tarnholm/ris-wiki/wiki/cultures-ethiopian) · [Phoenician](/Tarnholm/ris-wiki/wiki/cultures-carthaginian) · [Libyan](/Tarnholm/ris-wiki/wiki/cultures-libyan) · [Caucasian](/Tarnholm/ris-wiki/wiki/cultures-eastern) · [Anatolian](/Tarnholm/ris-wiki/wiki/cultures-anatolian) · [Iranian](/Tarnholm/ris-wiki/wiki/cultures-iranian) · [Arab](/Tarnholm/ris-wiki/wiki/cultures-arab) · [Indian](/Tarnholm/ris-wiki/wiki/cultures-indian)

</details>

_No trigger in the file grants this trait. It comes from the campaign script, from birth, or from inheritance — the trait file itself does not say which._

---

### Bored by Dramas

Appears on family members — generals, governors, leaders · **3** levels · pulls against [Huge Drama Fan](/Tarnholm/ris-wiki/wiki/traits-h#huge-drama-fan) · cannot fall back below level 1 · never on 16 of the cultures.

| Level | At points | Effects |
|---|---:|---|
| **Bored by Dramas** | 1 | +1 Unrest |
| **Sleeps while Watching Dramas** | 3 | +2 Unrest |
| **Works during Drama Contests** | 6 | +1 Management, +3 Unrest |

<details>
<summary>What the game says at each level</summary>

**Bored by Dramas** — This man has made no secret of the fact that he finds dramas nothing but boring. He frequently spends his time at the theater plotting how to escape without anyone noticing.

**Sleeps while Watching Dramas** — "...ZZZ" This man's boredom with dramas is beyond concealment.

**Works during Drama Contests** — Once he has given a speech in the opening ceremony of drama contests, he goes back to work without delay. This has made the crowd speak about him pretty badly.


</details>

<details>
<summary>Cultures that never receive it (16)</summary>

[Gallic](/Tarnholm/ris-wiki/wiki/cultures-barbarian) · [Germanic](/Tarnholm/ris-wiki/wiki/cultures-germanic) · [Dacian](/Tarnholm/ris-wiki/wiki/cultures-dacian) · [Celtiberian](/Tarnholm/ris-wiki/wiki/cultures-celtiberian) · [Brittonic](/Tarnholm/ris-wiki/wiki/cultures-brittonic) · [Thracian](/Tarnholm/ris-wiki/wiki/cultures-thracian) · [Scythian](/Tarnholm/ris-wiki/wiki/cultures-scythian) · [Roman](/Tarnholm/ris-wiki/wiki/cultures-roman) · [Egyptian](/Tarnholm/ris-wiki/wiki/cultures-egyptian) · [Ethiopian](/Tarnholm/ris-wiki/wiki/cultures-ethiopian) · [Libyan](/Tarnholm/ris-wiki/wiki/cultures-libyan) · [Caucasian](/Tarnholm/ris-wiki/wiki/cultures-eastern) · [Anatolian](/Tarnholm/ris-wiki/wiki/cultures-anatolian) · [Iranian](/Tarnholm/ris-wiki/wiki/cultures-iranian) · [Arab](/Tarnholm/ris-wiki/wiki/cultures-arab) · [Indian](/Tarnholm/ris-wiki/wiki/cultures-indian)

</details>

<details>
<summary>How it is gained — 5 triggers, ending a turn in a settlement, on coming of age</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| ending a turn in a settlement | +1 | 1% | `RemainingMPPercentage > 90 and Trait DramasHaterGreekVice < 3 and Trait NaturalEnergy > 3 and SettlementBuildingExists >= odeon and ( CultureType greek or CultureType w_hellenistic or CultureType e_hellenistic )` |
| on coming of age | +1 | 20% | `FatherTrait DramasFanGreekVice >= 1` |
| on coming of age | +2 | 4% | `CultureType greek` |
| on coming of age | +1 | 4% | `CultureType greek` |
| ending a turn in a settlement | +1 | 1% | `Trait DramasHaterGreekVice >= 1 and RandomPercent < 10` |

</details>

---

### Bored by Races

Appears on family members — generals, governors, leaders · **3** levels · pulls against [Race Goer](/Tarnholm/ris-wiki/wiki/traits-r#race-goer) · cannot fall back below level 1 · never on 6 of the cultures.

| Level | At points | Effects |
|---|---:|---|
| **Bored by Races** | 1 | +1 Unrest, -15 Popular Standing |
| **Reads During Races** | 2 | +2 Unrest, -30 Popular Standing |
| **Works During Races** | 4 | +1 Management, +3 Unrest, -45 Popular Standing |

<details>
<summary>What the game says at each level</summary>

**Bored by Races** — This man has made no secret of the fact that he finds chariot racing a crashing bore.

**Reads During Races** — This man's boredom with the spectacle of chariot racing can no longer be concealed.

**Works During Races** — This man's contempt for the sport of chariot racing is such that he answers letters instead of watching. This has earned him the disfavour of the crowd.


</details>

<details>
<summary>Cultures that never receive it (6)</summary>

[Gallic](/Tarnholm/ris-wiki/wiki/cultures-barbarian) · [Greek](/Tarnholm/ris-wiki/wiki/cultures-greek) · [Caucasian](/Tarnholm/ris-wiki/wiki/cultures-eastern) · [Egyptian](/Tarnholm/ris-wiki/wiki/cultures-egyptian) · [Ethiopian](/Tarnholm/ris-wiki/wiki/cultures-ethiopian) · [Phoenician](/Tarnholm/ris-wiki/wiki/cultures-carthaginian)

</details>

Retinue whose arrival is tied to this trait: [Lucius Cornelius Alexander Polyhistor](/Tarnholm/ris-wiki/wiki/ancillaries-l#lucius-cornelius-alexander-polyhistor).

<details>
<summary>How it is gained — 5 triggers, ending a turn in a settlement, on coming of age, at the end of the character's turn</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| ending a turn in a settlement | +1 | 1% | `RemainingMPPercentage > 90 and Trait RacesHaterRomanVice < 3 and Trait NaturalEnergy < 4 and Trait Reclusive > 1 and CultureType roman and SettlementBuildingExists >= small_stadium` |
| ending a turn in a settlement | +1 | 1% | `RemainingMPPercentage > 90 and Trait RacesHaterRomanVice < 3 and Trait NaturalEnergy < 4 and Trait Scholarly > 2 and CultureType roman and SettlementBuildingExists >= small_stadium` |
| on coming of age | +1 | 25% | `FatherTrait RacesFanRomanVice >= 1` |
| on coming of age | +1 | 4% | `CultureType roman` |
| at the end of the character's turn | +1 | 1% | `Trait RacesHaterRomanVice >= 1` |

</details>

---

### Bosporan

Appears on family members — generals, governors, leaders · sons inherit it 1% of the time · never on 17 of the cultures.

**Effects:** no stat effects · grants the epithet _the Bosporan_

> This man is Bosporan.

<details>
<summary>Cultures that never receive it (17)</summary>

[Gallic](/Tarnholm/ris-wiki/wiki/cultures-barbarian) · [Germanic](/Tarnholm/ris-wiki/wiki/cultures-germanic) · [Dacian](/Tarnholm/ris-wiki/wiki/cultures-dacian) · [Celtiberian](/Tarnholm/ris-wiki/wiki/cultures-celtiberian) · [Brittonic](/Tarnholm/ris-wiki/wiki/cultures-brittonic) · [Thracian](/Tarnholm/ris-wiki/wiki/cultures-thracian) · [Scythian](/Tarnholm/ris-wiki/wiki/cultures-scythian) · [Roman](/Tarnholm/ris-wiki/wiki/cultures-roman) · [Egyptian](/Tarnholm/ris-wiki/wiki/cultures-egyptian) · [Ethiopian](/Tarnholm/ris-wiki/wiki/cultures-ethiopian) · [Phoenician](/Tarnholm/ris-wiki/wiki/cultures-carthaginian) · [Libyan](/Tarnholm/ris-wiki/wiki/cultures-libyan) · [Caucasian](/Tarnholm/ris-wiki/wiki/cultures-eastern) · [Anatolian](/Tarnholm/ris-wiki/wiki/cultures-anatolian) · [Iranian](/Tarnholm/ris-wiki/wiki/cultures-iranian) · [Arab](/Tarnholm/ris-wiki/wiki/cultures-arab) · [Indian](/Tarnholm/ris-wiki/wiki/cultures-indian)

</details>

_No trigger in the file grants this trait. It comes from the campaign script, from birth, or from inheritance — the trait file itself does not say which._

---

### Bosporan Culture

Appears on every character, agents included · pulls against [Dorian Culture](/Tarnholm/ris-wiki/wiki/traits-d#dorian-culture), [Ionian Culture](/Tarnholm/ris-wiki/wiki/traits-i#ionian-culture), [Arcadian Culture](/Tarnholm/ris-wiki/wiki/traits-a#arcadian-culture), [Aeolian Culture](/Tarnholm/ris-wiki/wiki/traits-a#aeolian-culture), [Northwest Greek Culture](/Tarnholm/ris-wiki/wiki/traits-n#northwest-greek-culture), [Epirote Culture](/Tarnholm/ris-wiki/wiki/traits-e#epirote-culture), [Greco-Bactrian Culture](/Tarnholm/ris-wiki/wiki/traits-g#greco-bactrian-culture), [Indo-Greek Culture](/Tarnholm/ris-wiki/wiki/traits-i#indo-greek-culture), [Makedonian Culture](/Tarnholm/ris-wiki/wiki/traits-m#makedonian-culture), [Cypriot Greek Culture](/Tarnholm/ris-wiki/wiki/traits-c#cypriot-greek-culture), [Pamphylian Greek Culture](/Tarnholm/ris-wiki/wiki/traits-p#pamphylian-greek-culture), [Roman Culture](/Tarnholm/ris-wiki/wiki/traits-r#roman-culture), [Egyptian Culture](/Tarnholm/ris-wiki/wiki/traits-e#egyptian-culture), [Anatolian Culture](/Tarnholm/ris-wiki/wiki/traits-a#anatolian-culture), [Mesopotamian Culture](/Tarnholm/ris-wiki/wiki/traits-m#mesopotamian-culture), [Germanic Culture](/Tarnholm/ris-wiki/wiki/traits-g#germanic-culture), [Celtic Culture](/Tarnholm/ris-wiki/wiki/traits-c#celtic-culture), [Iberian Culture](/Tarnholm/ris-wiki/wiki/traits-i#iberian-culture), [Scythian Culture](/Tarnholm/ris-wiki/wiki/traits-s#scythian-culture), [Thracian Culture](/Tarnholm/ris-wiki/wiki/traits-t#thracian-culture), [Illyrian Culture](/Tarnholm/ris-wiki/wiki/traits-i#illyrian-culture), [Phoenician Culture](/Tarnholm/ris-wiki/wiki/traits-p#phoenician-culture), [Libyan Culture](/Tarnholm/ris-wiki/wiki/traits-l#libyan-culture), [Indian](/Tarnholm/ris-wiki/wiki/traits-i#indian), [Iranian Culture](/Tarnholm/ris-wiki/wiki/traits-i#iranian-culture), [Armenian Roots](/Tarnholm/ris-wiki/wiki/traits-a#armenian-roots), [Arab Roots](/Tarnholm/ris-wiki/wiki/traits-a#arab-roots), [Judaean Roots](/Tarnholm/ris-wiki/wiki/traits-j#judaean-roots), [Ethiopian Roots](/Tarnholm/ris-wiki/wiki/traits-e#ethiopian-roots), [Baltic Roots](/Tarnholm/ris-wiki/wiki/traits-b#baltic-roots), [Assyrian Roots](/Tarnholm/ris-wiki/wiki/traits-a#assyrian-roots), [Caucasian Roots](/Tarnholm/ris-wiki/wiki/traits-c#caucasian-roots), [Mysian Culture](/Tarnholm/ris-wiki/wiki/traits-m#mysian-culture), [Lydian Culture](/Tarnholm/ris-wiki/wiki/traits-l#lydian-culture), [Carian Culture](/Tarnholm/ris-wiki/wiki/traits-c#carian-culture), [Lycian Culture](/Tarnholm/ris-wiki/wiki/traits-l#lycian-culture), [Pamphylian Culture](/Tarnholm/ris-wiki/wiki/traits-p#pamphylian-culture), [Pisidian Culture](/Tarnholm/ris-wiki/wiki/traits-p#pisidian-culture), [Phrygian Culture](/Tarnholm/ris-wiki/wiki/traits-p#phrygian-culture), [Paphlagonian Culture](/Tarnholm/ris-wiki/wiki/traits-p#paphlagonian-culture), [Lycaonian Culture](/Tarnholm/ris-wiki/wiki/traits-l#lycaonian-culture), [Isaurian Culture](/Tarnholm/ris-wiki/wiki/traits-i#isaurian-culture), [Cilician](/Tarnholm/ris-wiki/wiki/traits-c#cilician), [Cappadocian Culture](/Tarnholm/ris-wiki/wiki/traits-c#cappadocian-culture), [Bithynian Culture](/Tarnholm/ris-wiki/wiki/traits-b#bithynian-culture), [Paeonian Culture](/Tarnholm/ris-wiki/wiki/traits-p#paeonian-culture), [Triballian Culture](/Tarnholm/ris-wiki/wiki/traits-t#triballian-culture), [Venetic Roots](/Tarnholm/ris-wiki/wiki/traits-v#venetic-roots), [Delmato-Pannonian Roots](/Tarnholm/ris-wiki/wiki/traits-d#delmato-pannonian-roots), [Dardanian Roots](/Tarnholm/ris-wiki/wiki/traits-d#dardanian-roots), [Liburnian Roots](/Tarnholm/ris-wiki/wiki/traits-l#liburnian-roots) · sons inherit it 1% of the time.

**Effects:** +1 [Bosporan](/Tarnholm/ris-wiki/wiki/religions-bosporan) belief

> This man is Bosporan. He has mastered the art of blending Greek flair with a touch of the steppe, where sandals meet the saddle.

<details>
<summary>How it is gained — 7 triggers, on coming of age, agent created, when offered for adoption, lesser general offered for adoption</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| on coming of age | +1 | 100% | `FatherTrait BeingBosporan > 0 and Trait ReligionAssigned < 1 and Trait BeingBosporan < 1 and FactionType bosporan` |
| agent created | +1 | 100% | `AgentType = diplomat and Trait ReligionAssigned < 1 and FactionType bosporan` |
| agent created | +1 | 100% | `AgentType = assassin and Trait ReligionAssigned < 1 and FactionType bosporan` |
| agent created | +1 | 100% | `AgentType = spy and Trait ReligionAssigned < 1 and FactionType bosporan` |
| when offered for adoption | +1 | 100% | `CultureType greek and Trait ReligionAssigned < 1 and Trait BeingBosporan < 1 and FactionType bosporan` |
| lesser general offered for adoption | +1 | 100% | `CultureType greek and Trait ReligionAssigned < 1 and Trait BeingBosporan < 1 and FactionType bosporan` |
| when offered for marriage | +1 | 100% | `IsFromFaction fgroup_greek and Trait ReligionAssigned < 1 and Trait BeingBosporan < 1 and FactionType bosporan` |

</details>

---

### Bottiaians

Appears on every character, agents included · sons inherit it 1% of the time · never on 12 of the cultures.

**Effects:** no stat effects · grants the epithet _the Bottiaian_

> This man is a member of the Bottiaians Tribe

<details>
<summary>Cultures that never receive it (12)</summary>

[Celtiberian](/Tarnholm/ris-wiki/wiki/cultures-celtiberian) · [Brittonic](/Tarnholm/ris-wiki/wiki/cultures-brittonic) · [Roman](/Tarnholm/ris-wiki/wiki/cultures-roman) · [Egyptian](/Tarnholm/ris-wiki/wiki/cultures-egyptian) · [Ethiopian](/Tarnholm/ris-wiki/wiki/cultures-ethiopian) · [Phoenician](/Tarnholm/ris-wiki/wiki/cultures-carthaginian) · [Libyan](/Tarnholm/ris-wiki/wiki/cultures-libyan) · [Caucasian](/Tarnholm/ris-wiki/wiki/cultures-eastern) · [Anatolian](/Tarnholm/ris-wiki/wiki/cultures-anatolian) · [Iranian](/Tarnholm/ris-wiki/wiki/cultures-iranian) · [Arab](/Tarnholm/ris-wiki/wiki/cultures-arab) · [Indian](/Tarnholm/ris-wiki/wiki/cultures-indian)

</details>

_No trigger in the file grants this trait. It comes from the campaign script, from birth, or from inheritance — the trait file itself does not say which._

---

### Boule

Appears on family members — generals, governors, leaders · never on 17 of the cultures.

**Effects:** +1 Influence, +1 Law

> This man is a member of the Boule. In cities of ancient Greece, the boule was a council of citizens (called  bouleutai) appointed to run daily affairs of the city. Originally a council of nobles advising a king, boulai evolved according to the constitution of the city; in oligarchies boule positions might be hereditary, while in democracies members were typically chosen by lot, and served for one year. Little is known about the workings of many boulai, except in the case of Athens, for which extensive material has survived. The boule was considered the cornerstone of the democratic constitution, providing a locus for day to day activities and holding together the many disparate administrative functions of the government, which consisted of literally 1000's of offices.

<details>
<summary>Cultures that never receive it (17)</summary>

[Gallic](/Tarnholm/ris-wiki/wiki/cultures-barbarian) · [Germanic](/Tarnholm/ris-wiki/wiki/cultures-germanic) · [Dacian](/Tarnholm/ris-wiki/wiki/cultures-dacian) · [Celtiberian](/Tarnholm/ris-wiki/wiki/cultures-celtiberian) · [Brittonic](/Tarnholm/ris-wiki/wiki/cultures-brittonic) · [Thracian](/Tarnholm/ris-wiki/wiki/cultures-thracian) · [Scythian](/Tarnholm/ris-wiki/wiki/cultures-scythian) · [Roman](/Tarnholm/ris-wiki/wiki/cultures-roman) · [Egyptian](/Tarnholm/ris-wiki/wiki/cultures-egyptian) · [Ethiopian](/Tarnholm/ris-wiki/wiki/cultures-ethiopian) · [Libyan](/Tarnholm/ris-wiki/wiki/cultures-libyan) · [Caucasian](/Tarnholm/ris-wiki/wiki/cultures-eastern) · [Anatolian](/Tarnholm/ris-wiki/wiki/cultures-anatolian) · [Iranian](/Tarnholm/ris-wiki/wiki/cultures-iranian) · [Arab](/Tarnholm/ris-wiki/wiki/cultures-arab) · [Indian](/Tarnholm/ris-wiki/wiki/cultures-indian) · [Phoenician](/Tarnholm/ris-wiki/wiki/cultures-carthaginian)

</details>

_No trigger in the file grants this trait. It comes from the campaign script, from birth, or from inheritance — the trait file itself does not say which._

---

### Brave upon facing Earthquakes

Appears on family members — generals, governors, leaders · at most **6** characters may hold it · never on 15 of the cultures.

**Effects:** +1 Influence

> This man hails from Mysia and hails from or has lived in the city of Philadelphia, which is regularly subject to earthquakes, and so are some of the nearby towns. Despite that, these Mysians do not budge, the cracks in the walls and the terrifying noise of Gaia cannot drive them out of their home city and the land they love.

<details>
<summary>Cultures that never receive it (15)</summary>

[Gallic](/Tarnholm/ris-wiki/wiki/cultures-barbarian) · [Germanic](/Tarnholm/ris-wiki/wiki/cultures-germanic) · [Dacian](/Tarnholm/ris-wiki/wiki/cultures-dacian) · [Celtiberian](/Tarnholm/ris-wiki/wiki/cultures-celtiberian) · [Brittonic](/Tarnholm/ris-wiki/wiki/cultures-brittonic) · [Thracian](/Tarnholm/ris-wiki/wiki/cultures-thracian) · [Scythian](/Tarnholm/ris-wiki/wiki/cultures-scythian) · [Roman](/Tarnholm/ris-wiki/wiki/cultures-roman) · [Egyptian](/Tarnholm/ris-wiki/wiki/cultures-egyptian) · [Ethiopian](/Tarnholm/ris-wiki/wiki/cultures-ethiopian) · [Libyan](/Tarnholm/ris-wiki/wiki/cultures-libyan) · [Caucasian](/Tarnholm/ris-wiki/wiki/cultures-eastern) · [Arab](/Tarnholm/ris-wiki/wiki/cultures-arab) · [Indian](/Tarnholm/ris-wiki/wiki/cultures-indian) · [Phoenician](/Tarnholm/ris-wiki/wiki/cultures-carthaginian)

</details>

<details>
<summary>How it is gained — 1 trigger, ending a turn in a settlement</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| ending a turn in a settlement | +1 | 5% | `IsGeneral and Trait Brave > 2 and Trait BeingMysian > 0 and HasResource asia_minor and Trait Earthquakes_Challenger = 0` |

</details>

---

### Breuci

Appears on every character, agents included · sons inherit it 1% of the time · never on 12 of the cultures.

**Effects:** no stat effects · grants the epithet _the Breucian_

> This man hails from the Breuci, a Pannonian tribe, settled along the lower reaches of the Save. Their belligerent population is difficult to subdue and makes for great warriors.

<details>
<summary>Cultures that never receive it (12)</summary>

[Celtiberian](/Tarnholm/ris-wiki/wiki/cultures-celtiberian) · [Brittonic](/Tarnholm/ris-wiki/wiki/cultures-brittonic) · [Roman](/Tarnholm/ris-wiki/wiki/cultures-roman) · [Egyptian](/Tarnholm/ris-wiki/wiki/cultures-egyptian) · [Ethiopian](/Tarnholm/ris-wiki/wiki/cultures-ethiopian) · [Phoenician](/Tarnholm/ris-wiki/wiki/cultures-carthaginian) · [Libyan](/Tarnholm/ris-wiki/wiki/cultures-libyan) · [Caucasian](/Tarnholm/ris-wiki/wiki/cultures-eastern) · [Anatolian](/Tarnholm/ris-wiki/wiki/cultures-anatolian) · [Iranian](/Tarnholm/ris-wiki/wiki/cultures-iranian) · [Arab](/Tarnholm/ris-wiki/wiki/cultures-arab) · [Indian](/Tarnholm/ris-wiki/wiki/cultures-indian)

</details>

_No trigger in the file grants this trait. It comes from the campaign script, from birth, or from inheritance — the trait file itself does not say which._

---

### Briantai

Appears on every character, agents included · sons inherit it 1% of the time · never on 12 of the cultures.

**Effects:** no stat effects · grants the epithet _the Briantian_

> This man hails from the Briantai, an obscure Thracian tribe, living on the coast of the Northern Aegaean Sea.

<details>
<summary>Cultures that never receive it (12)</summary>

[Celtiberian](/Tarnholm/ris-wiki/wiki/cultures-celtiberian) · [Brittonic](/Tarnholm/ris-wiki/wiki/cultures-brittonic) · [Roman](/Tarnholm/ris-wiki/wiki/cultures-roman) · [Egyptian](/Tarnholm/ris-wiki/wiki/cultures-egyptian) · [Ethiopian](/Tarnholm/ris-wiki/wiki/cultures-ethiopian) · [Phoenician](/Tarnholm/ris-wiki/wiki/cultures-carthaginian) · [Libyan](/Tarnholm/ris-wiki/wiki/cultures-libyan) · [Caucasian](/Tarnholm/ris-wiki/wiki/cultures-eastern) · [Anatolian](/Tarnholm/ris-wiki/wiki/cultures-anatolian) · [Iranian](/Tarnholm/ris-wiki/wiki/cultures-iranian) · [Arab](/Tarnholm/ris-wiki/wiki/cultures-arab) · [Indian](/Tarnholm/ris-wiki/wiki/cultures-indian)

</details>

_No trigger in the file grants this trait. It comes from the campaign script, from birth, or from inheritance — the trait file itself does not say which._

---

### Broke

Appears on family members — generals, governors, leaders · **4** levels · pulls against [Wealthy Chieftain](/Tarnholm/ris-wiki/wiki/traits-w#wealthy-chieftain) · cannot fall back below level 5 · never on 16 of the cultures.

| Level | At points | Effects |
|---|---:|---|
| **Broke** | 3 | -1 Influence |
| **Burdened by Debt** | 6 | -2 Influence, -5 Personal Security, -1 Management |
| **Strangled by Debts** | 12 | -3 Bribe Resistance, -3 Influence, -10 Personal Security, -2 Management |
| **Ruined Leader** | 20 | -4 Bribe Resistance, -4 Influence, -15 Personal Security, -3 Management |

<details>
<summary>What the game says at each level</summary>

**Broke** — Stripped of his fortune, this man’s household is now a shadow of its former glory. Once a leader of men, he now begs for leftovers at his own table. His warriors question whether a man who can't keep his own purse full can keep their trust. Wealth, after all, is the measure of a leader's strength, and without it, even the finest leader fails.

**Burdened by Debt** — Things have gone from bad to worse for this chieftain, and now, he finds himself deep in debt. Traders, fellow chieftains, and even the gods themselves seem to be demanding repayment. The few warriors still loyal to him grow uneasy, while his creditors wait like wolves, ready to pounce. Every meal he eats, every sword he wields, is borrowed.

**Strangled by Debts** — Now drowning in debts, this chieftain is viewed more as a joke than a leader. His creditors whisper behind his back, sharpening their blades, ready to collect in blood what’s owed. His once-loyal warriors are easily bought by his rivals, and he no longer has the strength to buy their loyalty back. If he doesn't turn his fortunes soon, he may lose more than just his title.

**Ruined Leader** — Once a respected chieftain, now reduced to ruin, this man has lost everything, and he's now a leader in name only. His creditors circle like vultures, waiting for the right moment to strike, and his warriors have scattered like leaves in the wind. With no wealth, no power, and no hope, the only question left is how long before his ruin becomes his death.


</details>

<details>
<summary>Cultures that never receive it (16)</summary>

[Phoenician](/Tarnholm/ris-wiki/wiki/cultures-carthaginian) · [Scythian](/Tarnholm/ris-wiki/wiki/cultures-scythian) · [Roman](/Tarnholm/ris-wiki/wiki/cultures-roman) · [Egyptian](/Tarnholm/ris-wiki/wiki/cultures-egyptian) · [Ethiopian](/Tarnholm/ris-wiki/wiki/cultures-ethiopian) · [Libyan](/Tarnholm/ris-wiki/wiki/cultures-libyan) · [Caucasian](/Tarnholm/ris-wiki/wiki/cultures-eastern) · [Anatolian](/Tarnholm/ris-wiki/wiki/cultures-anatolian) · [Iranian](/Tarnholm/ris-wiki/wiki/cultures-iranian) · [Arab](/Tarnholm/ris-wiki/wiki/cultures-arab) · [Indian](/Tarnholm/ris-wiki/wiki/cultures-indian) · [Greek](/Tarnholm/ris-wiki/wiki/cultures-greek) · [Western Hellenistic](/Tarnholm/ris-wiki/wiki/cultures-w_hellenistic) · [Eastern Hellenistic](/Tarnholm/ris-wiki/wiki/cultures-e_hellenistic) · [Iberian](/Tarnholm/ris-wiki/wiki/cultures-iberian) · [Thracian](/Tarnholm/ris-wiki/wiki/cultures-thracian)

</details>

<details>
<summary>How it is gained — 11 triggers, at the end of the character's turn, ending a turn in a settlement</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| at the end of the character's turn | +1 | 1% | `Trait Generous >= 1 and ( CultureType barbarian or CultureType dacian or CultureType brittonic or CultureType germanic or CultureType celtiberian ) and RandomPercent < 40` |
| at the end of the character's turn | +1 | 1% | `Trait Indebted_Barbarian < 4 and Trait Generous > 1 and Trait Selflessness > 3 and CultureType barbarian and RandomPercent < 5` |
| at the end of the character's turn | +1 | 1% | `Trait Indebted_Barbarian < 4 and Trait Generous > 1 and Trait Selflessness > 3 and CultureType dacian and RandomPercent < 5` |
| at the end of the character's turn | +1 | 1% | `Trait Indebted_Barbarian < 4 and Trait Generous > 1 and Trait Selflessness > 3 and CultureType brittonic and RandomPercent < 5` |
| at the end of the character's turn | +1 | 1% | `Trait Indebted_Barbarian < 4 and Trait Generous > 1 and Trait Selflessness > 3 and CultureType germanic and RandomPercent < 5` |
| at the end of the character's turn | +1 | 1% | `Trait Indebted_Barbarian < 4 and Trait Generous > 1 and Trait Selflessness > 3 and CultureType celtiberian and RandomPercent < 5` |
| ending a turn in a settlement | +1 | 5% | `RemainingMPPercentage > 85 and Trait Austere < 1 and Trait NaturalIntelligence < 5 and Trait Stoic < 1 and Trait Wealthy_Barbarian > 0 and Trait Drink > 1` |
| ending a turn in a settlement | +1 | 5% | `RemainingMPPercentage > 85 and Trait Austere < 1 and Trait NaturalIntelligence < 5 and Trait Stoic < 1 and Trait Indebted_Barbarian < 4 and Trait Gambling > 0 and ( CultureType barbarian or CultureType dacian or CultureT…` |
| ending a turn in a settlement | +1 | 5% | `RemainingMPPercentage > 85 and Trait Austere < 1 and Trait NaturalIntelligence < 4 and Trait Indebted_Barbarian < 4 and Trait BadAdministrator > 0 and ( CultureType barbarian or CultureType dacian or CultureType brittoni…` |
| at the end of the character's turn | +1 | 1% | `Trait BadAdministrator > 0 and RandomPercent < 10 and Trait NaturalIntelligence < 3 and Trait Indebted_Barbarian < 4 and ( CultureType barbarian or CultureType dacian or CultureType brittonic or CultureType germanic or C…` |
| at the end of the character's turn | +1 | 2% | `Trait TurnsAlive > 4 and Trait Indebted_Barbarian < 4 and Trait Insane > 1 and ( CultureType barbarian or CultureType dacian or CultureType brittonic or CultureType germanic or CultureType celtiberian )` |

</details>

---

### Brutal Commander

Appears on family members — generals, governors, leaders · pulls against [Understands Tactics](/Tarnholm/ris-wiki/wiki/traits-u#understands-tactics), [Understanding of Strategy](/Tarnholm/ris-wiki/wiki/traits-u#understanding-of-strategy), [Confident in Defence](/Tarnholm/ris-wiki/wiki/traits-c#confident-in-defence), [Good When Outnumbered](/Tarnholm/ris-wiki/wiki/traits-g#good-when-outnumbered), [Doubtful Courage](/Tarnholm/ris-wiki/wiki/traits-d#doubtful-courage) · at most **3** characters may hold it.

**Effects:** +1 Command, +1 Siege Attack, -1 Defence, -3 Battle Surgery, -1 Troop Morale

> This man doesn’t care how many die, as long as it ends with his enemies getting crushed.

<details>
<summary>How it is gained — 7 triggers, at the end of the character's turn</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| at the end of the character's turn | +1 | 1% | `Trait GeneralExperience > 1 and Trait BadCommander > 0 and Trait Brutal_Commander < 1 and Trait GoodDefender < 1 and Trait GoodRiskyDefender < 1 and Trait Coward < 1 and Trait TacticalSkill < 1 and Trait StrategicSkill <…` |
| at the end of the character's turn | +1 | 1% | `Trait GeneralExperience > 1 and Trait BadTactician > 1 and Trait Brutal_Commander < 1 and Trait GoodDefender < 1 and Trait GoodRiskyDefender < 1 and Trait Coward < 1 and Trait TacticalSkill < 1 and Trait StrategicSkill <…` |
| at the end of the character's turn | +1 | 1% | `Trait GeneralExperience > 1 and Trait BadStrategist > 1 and Trait Brutal_Commander < 1 and Trait GoodDefender < 1 and Trait GoodRiskyDefender < 1 and Trait Coward < 1 and Trait TacticalSkill < 1 and Trait StrategicSkill …` |
| at the end of the character's turn | +1 | 1% | `Trait GeneralExperience > 1 and Trait GloriousFool > 1 and Trait Brutal_Commander < 1 and Trait GoodDefender < 1 and Trait GoodRiskyDefender < 1 and Trait Coward < 1 and Trait TacticalSkill < 1 and Trait StrategicSkill <…` |
| at the end of the character's turn | +1 | 1% | `Trait GeneralExperience > 1 and Trait Bloodthirsty > 1 and Trait Brutal_Commander < 1 and Trait GoodDefender < 1 and Trait GoodRiskyDefender < 1 and Trait Coward < 1 and Trait TacticalSkill < 1 and Trait StrategicSkill <…` |
| at the end of the character's turn | +1 | 1% | `Trait GeneralExperience > 1 and Trait Hasty_Commander > 3 and Trait Brutal_Commander < 1 and Trait GoodDefender < 1 and Trait GoodRiskyDefender < 1 and Trait Coward < 1 and Trait TacticalSkill < 1 and Trait StrategicSkil…` |
| at the end of the character's turn | +1 | 1% | `Trait GeneralExperience > 1 and Trait Disciplinarian > 3 and Trait Brutal_Commander < 1 and Trait GoodDefender < 1 and Trait GoodRiskyDefender < 1 and Trait Coward < 1 and Trait TacticalSkill < 1 and Trait StrategicSkill…` |

</details>

---

### Burdened with Debt

Appears on family members — generals, governors, leaders · **4** levels · pulls against [Wealthy](/Tarnholm/ris-wiki/wiki/traits-w#wealthy) · cannot fall back below level 5 · never on 6 of the cultures.

| Level | At points | Effects |
|---|---:|---|
| **Burdened with Debt** | 3 | -1 Influence |
| **Drowning in Debt** | 6 | -2 Influence, -5 Personal Security, -1 Management |
| **On the Brink of Bankruptcy** | 12 | -3 Bribe Resistance, -3 Influence, -10 Personal Security, -2 Management |
| **Bankrupted** | 20 | -4 Bribe Resistance, -4 Influence, -15 Personal Security, -3 Management |

<details>
<summary>What the game says at each level</summary>

**Burdened with Debt** — This man has spent more drachmas than he ever had, leaving his purse emptier than a beggar’s bowl. Whenever he tries to buy something, merchants eye at him suspiciously, only relaxing when they see the actual coins.

**Drowning in Debt** — This man has stretched his finances so thin, they’ve snapped! Instead of tightening his belt, he decided to keep living the high life on borrowed drachmas. Now, the moneylenders are circling like vultures, and he’s hoping they don’t decide to collect in blood instead of coin.

**On the Brink of Bankruptcy** — Through a series of questionable decisions and an unfortunate streak of bad luck, this man’s finances are in ruins. He’s so deep in debt that his creditors are starting to consider whether it’s easier to get their money back or just dispose of him altogether. If he doesn’t pay up soon, he might end up paying with his life.

**Bankrupted** — This man loved the good life a little too much. His constant feasting, gambling, and unnecessary spending have left him in serious debt. His creditors are always close, but not as close as his next bad decision.


</details>

<details>
<summary>Cultures that never receive it (6)</summary>

[Gallic](/Tarnholm/ris-wiki/wiki/cultures-barbarian) · [Germanic](/Tarnholm/ris-wiki/wiki/cultures-germanic) · [Dacian](/Tarnholm/ris-wiki/wiki/cultures-dacian) · [Brittonic](/Tarnholm/ris-wiki/wiki/cultures-brittonic) · [Illyrian](/Tarnholm/ris-wiki/wiki/cultures-illyrian) · [Celtiberian](/Tarnholm/ris-wiki/wiki/cultures-celtiberian)

</details>

<details>
<summary>How it is gained — 39 triggers, on coming of age, ending a turn in a settlement, at the end of the character's turn, on holding games</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| on coming of age | +1 | 5% | `FatherTrait Aesthetic >= 1` |
| on coming of age | +3 | 2% | `FatherTrait Generous >= 1` |
| ending a turn in a settlement | +1 | 1% | `IsGeneral and Trait ExpensiveTastes > 1 and Trait Marble_Lover < 1 and Attribute Management > 2 and HasResource marble` |
| ending a turn in a settlement | +1 | 1% | `Trait Aesthetic > 1 and Trait Marble_Lover < 1 and Attribute Management > 2 and HasResource marble` |
| ending a turn in a settlement | +1 | 1% | `Trait Marble_Lover > 0 and Trait Indebted < 4 and RandomPercent < 20` |
| at the end of the character's turn | +1 | 2% | `Trait ExpensiveTastes >= 1 and Trait ExpensiveTastes < 3` |
| at the end of the character's turn | +1 | 1% | `Trait Generous >= 1 and not CultureType barbarian and not CultureType dacian and not CultureType brittonic and not CultureType germanic and not CultureType celtiberian and RandomPercent < 40` |
| on holding games | +1 | 1% | `not CultureType roman` |
| ending a turn in a settlement | +5 | 100% | `Trait Senatorial_Suspicion = 3 and SettlementBuildingExists >= magistrate_court and RandomPercent < 10` |
| ending a turn in a settlement | +10 | 100% | `Trait Senatorial_Suspicion = 3 and SettlementBuildingExists >= magistrate_court and RandomPercent < 10 and Trait NaturalCharisma < 5` |
| ending a turn in a settlement | +15 | 100% | `Trait Senatorial_Suspicion = 3 and SettlementBuildingExists >= magistrate_court and RandomPercent < 40 and Trait NaturalCharisma < 5 and ( Trait Corrupt > 0 or Trait Embezzler > 0 or Trait Political_Enemies > 2 )` |
| ending a turn in a settlement | +5 | 100% | `Trait Senatorial_Suspicion = 3 and SettlementBuildingExists >= magistrate_court and RandomPercent < 10 and Trait NaturalCharisma < 5` |
| ending a turn in a settlement | +5 | 100% | `Trait Senatorial_Suspicion = 3 and SettlementBuildingExists >= magistrate_court and RandomPercent < 10 and Trait Wealthy > 1 and Trait Corrupt > 0` |
| ending a turn in a settlement | +5 | 100% | `Trait Senatorial_Suspicion = 3 and SettlementBuildingExists >= magistrate_court and RandomPercent < 5 and Trait Wealthy > 1 and Trait NaturalIntelligence > 3` |
| ending a turn in a settlement | +1 | 1% | `IsGeneral and Trait Euergetism > 0 and Trait Wealthy > 0` |
| at the end of the character's turn | +1 | 1% | `IsGeneral and Trait Eurgetes > 0 and Trait Wealthy > 0` |
| at the end of the character's turn | +1 | 1% | `Trait Indebted < 4 and Trait Generous > 1 and Trait Selflessness > 3 and not CultureType barbarian and not CultureType dacian and not CultureType brittonic and not CultureType germanic and not CultureType celtiberian and…` |
| ending a turn in a settlement | +1 | 1% | `Trait Wealthy > 2 and RandomPercent < 5` |
| ending a turn in a settlement | +1 | 1% | `Trait Wealthy_Barbarian > 2 and RandomPercent < 5` |
| ending a turn in a settlement | +1 | 5% | `RemainingMPPercentage > 85 and Trait Austere < 1 and Trait NaturalIntelligence < 5 and Trait Stoic < 1 and Trait Wealthy > 0 and Trait Drink > 1` |
| ending a turn in a settlement | +1 | 5% | `RemainingMPPercentage > 85 and Trait Austere < 1 and Trait NaturalIntelligence < 5 and Trait Stoic < 1 and Trait Indebted < 4 and Trait Gambling > 0 and not CultureType germanic and not CultureType celtiberian and not Cu…` |
| ending a turn in a settlement | +1 | 5% | `RemainingMPPercentage > 85 and Trait Austere < 1 and Trait NaturalIntelligence < 4 and Trait Wealthy > 0 and Trait BadAdministrator > 0 and not CultureType germanic and not CultureType celtiberian and not CultureType bar…` |
| ending a turn in a settlement | +1 | 3% | `RemainingMPPercentage > 85 and Trait Austere < 1 and Trait NaturalIntelligence < 4 and Trait Wealthy > 0 and Trait BadTaxman > 0 and not CultureType germanic and not CultureType celtiberian and not CultureType barbarian` |
| at the end of the character's turn | +1 | 1% | `Trait BadAdministrator > 0 and RandomPercent < 10 and Trait NaturalIntelligence < 3 and Trait Indebted < 4 and not CultureType dacian and not CultureType barbarian and not CultureType germanic and not CultureType celtibe…` |
| at the end of the character's turn | +2 | 100% | `Trait CaughtCheating = 1 and Trait Winter_Campaigning > 0 and Trait Indebted < 3` |
| at the end of the character's turn | +2 | 75% | `Trait CaughtCheating = 1 and Trait Winter_Campaigning > 0 and Trait Indebted < 3` |
| at the end of the character's turn | +2 | 50% | `Trait CaughtCheating = 1 and Trait Winter_Campaigning > 0 and Trait Indebted < 3` |
| at the end of the character's turn | +2 | 25% | `Trait CaughtCheating = 1 and Trait Winter_Campaigning > 0 and Trait Indebted < 3` |
| at the end of the character's turn | +1 | 10% | `Trait SpoilsChampion > 0` |
| at the end of the character's turn | +1 | 5% | `Trait SpoilsIncompetent > 0` |
| at the end of the character's turn | +1 | 10% | `Trait SpoilsRaided > 0` |
| hire mercenaries | +1 | 20% | `Trait Mercenary_Connections > 1 and Trait Recruiting_Officer < 1 and not CultureType barbarian and not CultureType dacian and not CultureType brittonic and not CultureType germanic and not CultureType celtiberian and Tra…` |
| ending a turn in a settlement | +1 | 1% | `Trait Mercenary_Connections > 2 and Trait Indebted < 4 and not CultureType barbarian and not CultureType dacian and not CultureType brittonic and not CultureType germanic and not CultureType celtiberian and RandomPercent…` |
| ending a turn in a settlement | +5 | 100% | `FactionType carthage and Trait SavedAllies < 1 and Trait Paid_Fee < 1 and Trait Let_Go < 1 and Trait Carthage_Disgrace < 1 and Trait Carthage_Council = 1 and SettlementName Carthage` |
| ending a turn in a settlement | +4 | 20% | `FactionType carthage and Trait SavedAllies < 1 and Trait Paid_Fee < 1 and Trait Let_Go < 1 and Trait Carthage_Disgrace < 1 and Trait Carthage_Council = 1 and SettlementName Carthage` |
| ending a turn in a settlement | +3 | 25% | `FactionType carthage and Trait SavedAllies < 1 and Trait Paid_Fee < 1 and Trait Let_Go < 1 and Trait Carthage_Disgrace < 1 and Trait Carthage_Council = 1 and SettlementName Carthage` |
| ending a turn in a settlement | +3 | 15% | `FactionType carthage and Trait SavedAllies < 1 and Trait Paid_Fee < 1 and Trait Let_Go < 1 and Trait Carthage_Disgrace < 1 and Trait Carthage_Council = 1 and SettlementName Carthage` |
| at the end of the character's turn | +1 | 2% | `Trait TurnsAlive > 5 and Trait Wealthy > 0 and Trait Selflessness > 2 and RandomPercent < 10` |
| at the end of the character's turn | +1 | 2% | `Trait TurnsAlive > 4 and Trait Indebted < 4 and Trait Insane > 1 and RandomPercent < 10 and not CultureType barbarian and not CultureType dacian and not CultureType brittonic and not CultureType germanic and not CultureT…` |

</details>

---

### Butcher

Appears on family members — generals, governors, leaders · **3** levels.

| Level | At points | Effects |
|---|---:|---|
| **Butcher** | 2 | +10 Looting |
| **Destroyer** | 5 | +20 Looting, -1 Influence |
| **Omen of Death** · epithet _the Butcher_ | 8 | +30 Looting, -2 Influence, +1 Law |

<details>
<summary>What the game says at each level</summary>

**Butcher** — The massacre is a effective and necessary tool of war, one that this man uses with particular skill, dispatching his enemies and leaving a trail of devastation that few can rival.

**Destroyer** — While many may hesitate at the idea of total annihilation, this man approaches it with a concerning sense of purpose. To him, the destruction of entire populations is a skill to be perfected, even if it costs him the respect of his peers.

**Omen of Death** — This man has perfected the technique of extermination, using it with ruthless efficiency. Entire populations vanish in his path, their lands left desolate and empty. Yet, such extreme methods do not go unnoticed among his peers, who have learned to fear him as well.


</details>

<details>
<summary>How it is gained — 1 trigger, exterminate population</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| exterminate population | +1 | 100% | always |

</details>

---

### Bylliones

Appears on every character, agents included · sons inherit it 1% of the time · never on 12 of the cultures.

**Effects:** no stat effects · grants the epithet _the Byllionian_

> This man hails from the Bylliones, one of the most hellenised Illyrian peoples. Their governmental institutions were modelled on those of their neighbour Epeiros, whose tribes are similarly organised in koina, and they even mint their own coins. Their territory is composed of a network of fortifications to protect them from the neighbouring Apollonians and Atintanians.

<details>
<summary>Cultures that never receive it (12)</summary>

[Celtiberian](/Tarnholm/ris-wiki/wiki/cultures-celtiberian) · [Brittonic](/Tarnholm/ris-wiki/wiki/cultures-brittonic) · [Roman](/Tarnholm/ris-wiki/wiki/cultures-roman) · [Egyptian](/Tarnholm/ris-wiki/wiki/cultures-egyptian) · [Ethiopian](/Tarnholm/ris-wiki/wiki/cultures-ethiopian) · [Phoenician](/Tarnholm/ris-wiki/wiki/cultures-carthaginian) · [Libyan](/Tarnholm/ris-wiki/wiki/cultures-libyan) · [Caucasian](/Tarnholm/ris-wiki/wiki/cultures-eastern) · [Anatolian](/Tarnholm/ris-wiki/wiki/cultures-anatolian) · [Iranian](/Tarnholm/ris-wiki/wiki/cultures-iranian) · [Arab](/Tarnholm/ris-wiki/wiki/cultures-arab) · [Indian](/Tarnholm/ris-wiki/wiki/cultures-indian)

</details>

_No trigger in the file grants this trait. It comes from the campaign script, from birth, or from inheritance — the trait file itself does not say which._

---

### Byzantine

Appears on family members — generals, governors, leaders · sons inherit it 1% of the time · never on 17 of the cultures.

**Effects:** +5 Trading · grants the epithet _of Byzantium_

> This man is a citizen of Byzantium. This city was founded at a strategic location between the Mediterranean and Black Sea, allowing to control trade naval commerce between the two seas, as well as between Europe and Asia in general. It's no surprise that this city will one day contend with Rome itself!

<details>
<summary>Cultures that never receive it (17)</summary>

[Gallic](/Tarnholm/ris-wiki/wiki/cultures-barbarian) · [Germanic](/Tarnholm/ris-wiki/wiki/cultures-germanic) · [Dacian](/Tarnholm/ris-wiki/wiki/cultures-dacian) · [Celtiberian](/Tarnholm/ris-wiki/wiki/cultures-celtiberian) · [Brittonic](/Tarnholm/ris-wiki/wiki/cultures-brittonic) · [Thracian](/Tarnholm/ris-wiki/wiki/cultures-thracian) · [Scythian](/Tarnholm/ris-wiki/wiki/cultures-scythian) · [Roman](/Tarnholm/ris-wiki/wiki/cultures-roman) · [Egyptian](/Tarnholm/ris-wiki/wiki/cultures-egyptian) · [Ethiopian](/Tarnholm/ris-wiki/wiki/cultures-ethiopian) · [Phoenician](/Tarnholm/ris-wiki/wiki/cultures-carthaginian) · [Libyan](/Tarnholm/ris-wiki/wiki/cultures-libyan) · [Caucasian](/Tarnholm/ris-wiki/wiki/cultures-eastern) · [Anatolian](/Tarnholm/ris-wiki/wiki/cultures-anatolian) · [Iranian](/Tarnholm/ris-wiki/wiki/cultures-iranian) · [Arab](/Tarnholm/ris-wiki/wiki/cultures-arab) · [Indian](/Tarnholm/ris-wiki/wiki/cultures-indian)

</details>

_No trigger in the file grants this trait. It comes from the campaign script, from birth, or from inheritance — the trait file itself does not say which._

<!-- TEAM-NOTES -- everything below this line is kept when the wiki is re-imported -->
