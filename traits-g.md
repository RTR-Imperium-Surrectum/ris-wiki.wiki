# Traits — G

[← all traits](/Tarnholm/ris-wiki/wiki/traits) · [wiki index](/Tarnholm/ris-wiki/wiki/README)

**38** traits whose display name begins with **G**.
[A](/Tarnholm/ris-wiki/wiki/traits-a) · [B](/Tarnholm/ris-wiki/wiki/traits-b) · [C](/Tarnholm/ris-wiki/wiki/traits-c) · [D](/Tarnholm/ris-wiki/wiki/traits-d) · [E](/Tarnholm/ris-wiki/wiki/traits-e) · [F](/Tarnholm/ris-wiki/wiki/traits-f) · **G** · [H](/Tarnholm/ris-wiki/wiki/traits-h) · [I](/Tarnholm/ris-wiki/wiki/traits-i) · [J](/Tarnholm/ris-wiki/wiki/traits-j) · [K](/Tarnholm/ris-wiki/wiki/traits-k) · [L](/Tarnholm/ris-wiki/wiki/traits-l) · [M](/Tarnholm/ris-wiki/wiki/traits-m) · [N](/Tarnholm/ris-wiki/wiki/traits-n) · [O](/Tarnholm/ris-wiki/wiki/traits-o) · [P](/Tarnholm/ris-wiki/wiki/traits-p) · [Q](/Tarnholm/ris-wiki/wiki/traits-q) · [R](/Tarnholm/ris-wiki/wiki/traits-r) · [S](/Tarnholm/ris-wiki/wiki/traits-s) · [T](/Tarnholm/ris-wiki/wiki/traits-t) · [U](/Tarnholm/ris-wiki/wiki/traits-u) · [V](/Tarnholm/ris-wiki/wiki/traits-v) · [W](/Tarnholm/ris-wiki/wiki/traits-w) · [Y](/Tarnholm/ris-wiki/wiki/traits-y) · [Z](/Tarnholm/ris-wiki/wiki/traits-z)

### Galabrioi

Appears on every character, agents included · sons inherit it 1% of the time · never on 12 of the cultures.

**Effects:** no stat effects · grants the epithet _the Galabrian_

> This man hails from the Galabrioi, a Dardanian subtribe who live around an ancient polis.

<details>
<summary>Cultures that never receive it (12)</summary>

[Celtiberian](/Tarnholm/ris-wiki/wiki/cultures-celtiberian) · [Brittonic](/Tarnholm/ris-wiki/wiki/cultures-brittonic) · [Roman](/Tarnholm/ris-wiki/wiki/cultures-roman) · [Egyptian](/Tarnholm/ris-wiki/wiki/cultures-egyptian) · [Ethiopian](/Tarnholm/ris-wiki/wiki/cultures-ethiopian) · [Phoenician](/Tarnholm/ris-wiki/wiki/cultures-carthaginian) · [Libyan](/Tarnholm/ris-wiki/wiki/cultures-libyan) · [Caucasian](/Tarnholm/ris-wiki/wiki/cultures-eastern) · [Anatolian](/Tarnholm/ris-wiki/wiki/cultures-anatolian) · [Iranian](/Tarnholm/ris-wiki/wiki/cultures-iranian) · [Arab](/Tarnholm/ris-wiki/wiki/cultures-arab) · [Indian](/Tarnholm/ris-wiki/wiki/cultures-indian)

</details>

_No trigger in the file grants this trait. It comes from the campaign script, from birth, or from inheritance — the trait file itself does not say which._

---

### Galatian Chieftains Ransomed

Appears on family members — generals, governors, leaders.

**Effects:** no stat effects

> Following the fall of the Galatian settlement, high-born chieftains and wives of the Tectosages and Tolistobogii tribes were brought before our general in chains. Desperate to reclaim their war-leaders, the Galatian tribal council gathered a large amount of silver as a ransom price.

<details>
<summary>How it is gained — 2 triggers, enslave population, character selected (1 remove points)</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| enslave population | +1 | 15% | `TargetFactionType galatians and Trait Galatian_Hostages < 1` |
| character selected | loses1 | 100% | `Trait Galatian_Hostages = 1` |

</details>

---

### Gallaeci Chieftain

Appears on family members — generals, governors, leaders · pulls against [Faction Heir](/Tarnholm/ris-wiki/wiki/traits-f#faction-heir), [Faction Leader](/Tarnholm/ris-wiki/wiki/traits-f#faction-leader).

**Effects:** +1 Influence, +1 Law, +1 Hit Points, +3 Personal Security, +2 Fertility, +4 Movement Points

> This warlike aristocrat is the military chief of the Gallaeci. Its people have entrusted to him with the mission of protecting the community. Thanks to his band of warriors, this man is able to fight against his neighbours in order to obtain cattle, the main source of wealth in this region.

<details>
<summary>How it is gained — 1 trigger, on becoming faction leader</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| on becoming faction leader | +2 | 100% | `FactionType gallaeci` |

</details>

---

### Gate Breaker

Appears on family members — generals, governors, leaders · **4** levels · pulls against [Dislikes Attacking Walls](/Tarnholm/ris-wiki/wiki/traits-d#dislikes-attacking-walls) · cannot fall back below level 5.

| Level | At points | Effects |
|---|---:|---|
| **Gate Breaker** | 6 | +1 Siege Attack, +10 Siege Engineering |
| **Wall Breaker** | 9 | +2 Siege Attack, +20 Siege Engineering |
| **Into The Breach!** | 12 | +3 Siege Attack, +30 Siege Engineering |
| **Legendary Siege Expert** · epithet _the Wallbreaker_ | 18 | +4 Siege Attack, +50 Siege Engineering |

<details>
<summary>What the game says at each level</summary>

**Gate Breaker** — This man has an eye for weakness when he looks at an enemy city wall, and a talent for exploiting it in ways that only a few can see.

**Wall Breaker** — His remarkable skills when judging how and where to assault a city, make this man an expert in siege warfare.

**Into The Breach!** — This man's skills in the art of siege warfare are exceptional, and inspire confidence in his troops.

**Legendary Siege Expert** — Never has a man been so excited by the sight of walls! He studies fortifications with such passion that his wife once caught him measuring the dimensions of their own house at midnight.


</details>

Retinue whose arrival is tied to this trait: [Epimachus of Athens](/Tarnholm/ris-wiki/wiki/ancillaries-e#epimachus-of-athens), [Marcus Vitruvius Pollio](/Tarnholm/ris-wiki/wiki/ancillaries-m#marcus-vitruvius-pollio), [Siege Engineer](/Tarnholm/ris-wiki/wiki/ancillaries-s#siege-engineer).

<details>
<summary>How it is gained — 98 triggers, at the end of the character's turn, when offered for adoption, on coming of age, on capturing a settlement</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| at the end of the character's turn | +1 | 3% | `not CharacterIsLocal and IsGeneral and InEnemyLands` |
| at the end of the character's turn | +1 | 2% | `not CharacterIsLocal and IsGeneral and InEnemyLands and Trait NaturalEnergy > 2 and Trait NaturalIntelligence > 2 and RandomPercent < 40` |
| at the end of the character's turn | +1 | 1% | `IsGeneral and CultureType roman and RandomPercent < 20 and not CharacterIsLocal` |
| when offered for adoption | +6 | 15% | always |
| on coming of age | +6 | 4% | always |
| at the end of the character's turn | +1 | 1% | `Trait StrategicSkill > 1 and Trait NaturalEnergy > 3 and Attribute Command > 3 and Trait GeneralExperience > 2 and Trait Interested_Military < 3` |
| on capturing a settlement | +1 | 30% | `IsGeneral and Trait NaturalIntelligence < 3` |
| on capturing a settlement | +1 | 80% | `IsGeneral and Trait NaturalIntelligence > 3` |
| on capturing a settlement | +1 | 80% | `not CultureType roman and not CultureType barbarian and not CultureType dacian and not CultureType brittonic and not CultureType germanic and not CultureType celtiberian` |
| on capturing a settlement | +1 | 60% | `CultureType roman` |
| on capturing a settlement | +1 | 80% | `IsGeneral and ( CultureType barbarian or CultureType dacian or CultureType brittonic or CultureType germanic or CultureType celtiberian )` |
| on capturing a settlement | +2 | 100% | `SettlementName Mastia and FactionType carthage and Trait MastiaConqueror < 1` |
| on capturing a settlement | +3 | 100% | `SettlementName Syracuse and FactionType carthage and Trait SyracuseConqueror < 1` |
| on capturing a settlement | +3 | 100% | `SettlementName Capua and FactionType carthage and Trait CapuaConqueror < 1` |
| on capturing a settlement | +3 | 100% | `SettlementName Capua and not FactionType carthage and Trait Capua_Taken < 1` |
| on capturing a settlement | +3 | 100% | `SettlementName Tarentum and FactionType carthage and Trait TarasConqueror < 1` |
| on capturing a settlement | +1 | 100% | `SettlementName Tarentum and not FactionType carthage and Trait TarasConqueror < 1` |
| on capturing a settlement | +3 | 100% | `SettlementName Massalia and FactionType carthage and Trait MassaliaConqueror < 1` |
| on capturing a settlement | +3 | 100% | `SettlementName Arse and FactionType carthage and Trait ArseConqueror < 1` |
| on capturing a settlement | +3 | 100% | `SettlementName Cirta and FactionType carthage and Trait CirtaConqueror < 1` |
| on capturing a settlement | +3 | 100% | `SettlementName Thugga and FactionType carthage and Trait ThuggaConqueror < 1` |
| on capturing a settlement | +3 | 100% | `SettlementName Rome and FactionType carthage and Trait CarthageCapturedRoma < 1` |
| on capturing a settlement | +3 | 100% | `SettlementName Athens and FactionType carthage and Trait CapturedAthenai < 1` |
| on capturing a settlement | +2 | 100% | `SettlementName Tyre and FactionType carthage and Trait CapturedPhoenicia < 1` |
| on capturing a settlement | +1 | 100% | `SettlementName Hermandica and FactionType carthage and Trait Captured_Hermandica < 1` |
| on capturing a settlement | +1 | 100% | `SettlementName Salacia and FactionType carthage and Trait Captured_Salacia < 1` |
| on capturing a settlement | +1 | 100% | `SettlementName Asta and FactionType carthage and Trait Captured_Asta < 1` |
| on capturing a settlement | +1 | 100% | `SettlementName Carmo and FactionType carthage and Trait Captured_Carmo < 1` |
| on capturing a settlement | +1 | 100% | `SettlementName Nertobriga_Celticorum and FactionType carthage and Trait Captured_Nertobriga < 1` |
| on capturing a settlement | +1 | 100% | `SettlementName Gades and FactionType carthage and Trait Captured_Gades < 1` |
| on capturing a settlement | +2 | 100% | `SettlementName Pella and Trait Makedonia_Captured < 1 and ( CultureType e_hellenistic or CultureType w_hellenistic or CultureType greek )` |
| on capturing a settlement | +3 | 100% | `SettlementName Rhodes and Trait Rhodes_Captured < 1 and ( CultureType e_hellenistic or CultureType w_hellenistic or CultureType greek )` |
| on capturing a settlement | +2 | 100% | `SettlementName Athens and Trait Athens_Captured_Romans < 1 and ( FactionType romans_julii or FactionType roman_rebels_1 or FactionType roman_rebels_2 )` |
| on capturing a settlement | +2 | 100% | `SettlementName Babylon and Trait Babylon_Captured < 1 and not FactionType antigonid` |
| on capturing a settlement | +2 | 100% | `SettlementName Babylon and Trait Babylon_Captured_A < 1 and FactionType antigonid` |
| on capturing a settlement | +2 | 100% | `SettlementName Olympia and Trait Olympia_Captured < 1` |
| on capturing a settlement | +2 | 100% | `SettlementName Delos and Trait Delos_Captured < 1` |
| on capturing a settlement | +2 | 100% | `SettlementName Kyrene and Trait Kyrene_Captured < 1` |
| on capturing a settlement | +2 | 100% | `SettlementName Sardis and Trait Sardis_Captured < 1` |
| on capturing a settlement | +2 | 100% | `SettlementName Byzantium and Trait Byzantium_Captured < 1` |
| on capturing a settlement | +2 | 100% | `SettlementName Demetrias and Trait Demetrias_Captured < 1` |
| on capturing a settlement | +1 | 100% | `SettlementName Chalkis and Trait Chalkis_Captured < 1` |
| on capturing a settlement | +2 | 100% | `SettlementName Herakleia-Pontos and Trait Herakleia_Pontos_Captured < 1` |
| on capturing a settlement | +2 | 100% | `SettlementName Sinope and Trait Sinope_Captured < 1` |
| on capturing a settlement | +2 | 100% | `SettlementName Amaseia and Trait Amaseia_Captured < 1` |
| on capturing a settlement | +1 | 100% | `SettlementName Kios and Trait Kios_Captured < 1` |
| on capturing a settlement | +1 | 100% | `SettlementName Tyre and Trait Tyre_Captured < 1 and not FactionType carthage` |
| on capturing a settlement | +1 | 100% | `SettlementName Sidon and Trait Sidon_Captured < 1` |
| on capturing a settlement | +1 | 100% | `SettlementName Apameia-Syria and Trait Apameia_Syria_Captured < 1` |
| on capturing a settlement | +1 | 100% | `SettlementName Gaza and Trait Gaza_Captured < 1` |
| on capturing a settlement | +1 | 100% | `SettlementName Ekbatana and Trait Ekbatana_Captured < 1` |
| on capturing a settlement | +1 | 100% | `SettlementName Samos and Trait Samos_Captured < 1` |
| on capturing a settlement | +2 | 100% | `SettlementName Dodona and Trait Dodona_Captured < 1` |
| on capturing a settlement | +2 | 100% | `SettlementName Miletos and Trait Miletos_Captured < 1` |
| on capturing a settlement | +2 | 100% | `SettlementName Messene and Trait Messene_Captured < 1` |
| on capturing a settlement | +2 | 100% | `SettlementName Lysimacheia and Trait Lysimacheia_Captured < 1` |
| on capturing a settlement | +2 | 100% | `SettlementName Seuthopolis and Trait Seuthopolis_Captured < 1` |
| on capturing a settlement | +2 | 100% | `SettlementName Ambrakia and Trait Ambrakia_Captured < 1` |
| on capturing a settlement | +2 | 100% | `SettlementName Gades and not FactionType carthage and Trait Gades_Captured < 1` |
| on capturing a settlement | +2 | 100% | `SettlementName Seleucia and Trait Seleucid_Captured_Ptolemaics < 1 and FactionType ptolemaic` |
| _…and 38 more_ | | | |

</details>

---

### Gate Keeper

Appears on family members — generals, governors, leaders · **4** levels · pulls against [Cowers Behind Walls](/Tarnholm/ris-wiki/wiki/traits-c#cowers-behind-walls) · cannot fall back below level 5.

| Level | At points | Effects |
|---|---:|---|
| **Gate Keeper** | 4 | +1 Siege Defence |
| **Strong As Stone** | 8 | +2 Siege Defence |
| **None Shall Pass!** | 12 | +3 Siege Defence |
| **Legendary City Defender** · epithet _the Unyielding_ | 16 | +4 Siege Defence |

<details>
<summary>What the game says at each level</summary>

**Gate Keeper** — This man has a basic understanding of how to hold a town against an enemy.

**Strong As Stone** — This man has a good understanding of how to defend a settlement.

**None Shall Pass!** — This man's defensive skills when commanding a garrison is worth an epic poem or two!

**Legendary City Defender** — This man is known throughout the world as a valiant and unsurpassed defensive genius. Give him a wall and he will hold it against the Gods!


</details>

<details>
<summary>How it is gained — 5 triggers, on coming of age, at the end of the character's turn</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| on coming of age | +1 | 2% | `Trait NaturalEnergy > 2` |
| on coming of age | +1 | 3% | `Trait NaturalIntelligence > 2` |
| at the end of the character's turn | +1 | 2% | `IsUnderSiege and Attribute Command > 2` |
| at the end of the character's turn | +1 | 3% | `IsUnderSiege and Trait NaturalIntelligence > 2 and Attribute Command > 2` |
| at the end of the character's turn | +1 | 2% | `IsUnderSiege and Trait GeneralExperience > 3 and Attribute Command > 2` |

</details>

---

### General of the Army

Appears on family members — generals, governors, leaders · pulls against [Disgraced](/Tarnholm/ris-wiki/wiki/traits-d#disgraced) · at most **3** characters may hold it · never on 17 of the cultures.

**Effects:** +1 Command, +2 Influence, +10 Bribe Resistance, +4 Personal Security, +5 Training Units

> This man has been elected as one of the main Generals of Carthage by the army and then confirmed by the Citizens' Assembly. He will serve as General until until he is dismissed due to peace or his own incompetence. While holding this office he has a lot of autonomy in his decisions allowing for swift and decisive action.

<details>
<summary>Cultures that never receive it (17)</summary>

[Gallic](/Tarnholm/ris-wiki/wiki/cultures-barbarian) · [Germanic](/Tarnholm/ris-wiki/wiki/cultures-germanic) · [Dacian](/Tarnholm/ris-wiki/wiki/cultures-dacian) · [Celtiberian](/Tarnholm/ris-wiki/wiki/cultures-celtiberian) · [Brittonic](/Tarnholm/ris-wiki/wiki/cultures-brittonic) · [Thracian](/Tarnholm/ris-wiki/wiki/cultures-thracian) · [Greek](/Tarnholm/ris-wiki/wiki/cultures-greek) · [Caucasian](/Tarnholm/ris-wiki/wiki/cultures-eastern) · [Anatolian](/Tarnholm/ris-wiki/wiki/cultures-anatolian) · [Iranian](/Tarnholm/ris-wiki/wiki/cultures-iranian) · [Arab](/Tarnholm/ris-wiki/wiki/cultures-arab) · [Indian](/Tarnholm/ris-wiki/wiki/cultures-indian) · [Egyptian](/Tarnholm/ris-wiki/wiki/cultures-egyptian) · [Ethiopian](/Tarnholm/ris-wiki/wiki/cultures-ethiopian) · [Roman](/Tarnholm/ris-wiki/wiki/cultures-roman) · [Libyan](/Tarnholm/ris-wiki/wiki/cultures-libyan) · [Scythian](/Tarnholm/ris-wiki/wiki/cultures-scythian)

</details>

<details>
<summary>How it is gained — 7 triggers, at the end of the character's turn</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| at the end of the character's turn | +1 | 2% | `Trait SCartWarLeader < 1 and Trait PoliticalSupport > 2 and Attribute Influence >= 4 and Trait EstatesC > 1 and Trait Carthage_Disgrace < 1 and Trait CarthWarLeader < 1 and Trait Carthaginian_Aristocrat > 0 and Attribute…` |
| at the end of the character's turn | +1 | 3% | `Trait SCartWarLeader < 1 and Trait PoliticalSupport > 2 and Attribute Influence >= 3 and Trait EstatesC > 1 and Trait Carthage_Disgrace < 1 and Trait CarthWarLeader < 1 and FactionLeaderTrait Giscon = 1 and Trait Giscon …` |
| at the end of the character's turn | +1 | 3% | `Trait SCartWarLeader < 1 and Trait PoliticalSupport > 2 and Attribute Influence >= 3 and Trait EstatesC > 1 and Trait Carthage_Disgrace < 1 and Trait CarthWarLeader < 1 and FactionLeaderTrait Neutral = 1 and Trait Neutra…` |
| at the end of the character's turn | +1 | 3% | `Trait SCartWarLeader < 1 and Trait PoliticalSupport > 2 and Attribute Influence >= 3 and Trait EstatesC > 1 and Trait Carthage_Disgrace < 1 and Trait CarthWarLeader < 1 and FactionLeaderTrait Barcid = 1 and Trait Barcid …` |
| at the end of the character's turn | +1 | 3% | `Trait SCartWarLeader < 1 and Trait PoliticalSupport > 2 and Attribute Influence >= 3 and Trait EstatesC > 1 and Trait Carthage_Disgrace < 1 and Trait CarthWarLeader < 1 and FactionLeaderTrait Hannonid = 1 and Trait Hanno…` |
| at the end of the character's turn | +1 | 3% | `Trait SCartWarLeader < 1 and Trait PoliticalSupport > 2 and Attribute Influence >= 3 and Trait EstatesC > 1 and Trait Carthage_Disgrace < 1 and Trait CarthWarLeader < 1 and FactionLeaderTrait Magonnid = 1 and Trait Magon…` |
| at the end of the character's turn | +1 | 3% | `Trait SCartWarLeader < 1 and Trait PoliticalSupport > 2 and Attribute Influence >= 3 and Trait EstatesC > 1 and Trait Carthage_Disgrace < 1 and Trait CarthWarLeader < 1 and Trait Duty > 0 and Attribute Command > 1` |

</details>

---

### Generous Despoiler

Appears on family members — generals, governors, leaders.

**Effects:** +4 Training Units, +1 Troop Morale, -30 Looting

> This man does not keep a single coin of plunder for himself. Every piece of gold, every herd of livestock, and every captive is divided equally among his men, down to the lowest soldier. His men would follow him into the very gates of the underworld.

<details>
<summary>How it is gained — 2 triggers, at the end of the character's turn, after a battle (1 remove points)</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| at the end of the character's turn | loses1 | 100% | `Trait SpoilsChampion > 0` |
| after a battle | +1 | 100% | `WonBattle and Trait SpoilsManager < 1 and Trait SpoilsScrooge < 1 and Trait SpoilsPopular < 1 and Trait SpoilsPopulist < 1 and Trait SpoilsChampion < 1 and Trait SpoilsPatriot < 1 and Trait SpoilsIncompetent < 1 and Trai…` |

</details>

---

### Germanic Culture

Appears on every character, agents included · **3** levels · pulls against [Italic Culture](/Tarnholm/ris-wiki/wiki/traits-i#italic-culture), Greek Culture, [Egyptian Culture](/Tarnholm/ris-wiki/wiki/traits-e#egyptian-culture), [Anatolian Culture](/Tarnholm/ris-wiki/wiki/traits-a#anatolian-culture), [Mesopotamian Culture](/Tarnholm/ris-wiki/wiki/traits-m#mesopotamian-culture), [Celtic Culture](/Tarnholm/ris-wiki/wiki/traits-c#celtic-culture), [Iberian Culture](/Tarnholm/ris-wiki/wiki/traits-i#iberian-culture), [Scythian Culture](/Tarnholm/ris-wiki/wiki/traits-s#scythian-culture), [Thracian Culture](/Tarnholm/ris-wiki/wiki/traits-t#thracian-culture), [Illyrian Culture](/Tarnholm/ris-wiki/wiki/traits-i#illyrian-culture), [Phoenician Culture](/Tarnholm/ris-wiki/wiki/traits-p#phoenician-culture), [Libyan Culture](/Tarnholm/ris-wiki/wiki/traits-l#libyan-culture), [Indian](/Tarnholm/ris-wiki/wiki/traits-i#indian), [Iranian Culture](/Tarnholm/ris-wiki/wiki/traits-i#iranian-culture), [Armenian Roots](/Tarnholm/ris-wiki/wiki/traits-a#armenian-roots), [Arab Roots](/Tarnholm/ris-wiki/wiki/traits-a#arab-roots), [Judaean Roots](/Tarnholm/ris-wiki/wiki/traits-j#judaean-roots), [Ethiopian Roots](/Tarnholm/ris-wiki/wiki/traits-e#ethiopian-roots), [Baltic Roots](/Tarnholm/ris-wiki/wiki/traits-b#baltic-roots), [Assyrian Roots](/Tarnholm/ris-wiki/wiki/traits-a#assyrian-roots), [Caucasian Roots](/Tarnholm/ris-wiki/wiki/traits-c#caucasian-roots), [Mysian Culture](/Tarnholm/ris-wiki/wiki/traits-m#mysian-culture), [Lydian Culture](/Tarnholm/ris-wiki/wiki/traits-l#lydian-culture), [Carian Culture](/Tarnholm/ris-wiki/wiki/traits-c#carian-culture), [Lycian Culture](/Tarnholm/ris-wiki/wiki/traits-l#lycian-culture), [Pamphylian Culture](/Tarnholm/ris-wiki/wiki/traits-p#pamphylian-culture), [Pisidian Culture](/Tarnholm/ris-wiki/wiki/traits-p#pisidian-culture), [Phrygian Culture](/Tarnholm/ris-wiki/wiki/traits-p#phrygian-culture), [Paphlagonian Culture](/Tarnholm/ris-wiki/wiki/traits-p#paphlagonian-culture), [Lycaonian Culture](/Tarnholm/ris-wiki/wiki/traits-l#lycaonian-culture), [Isaurian Culture](/Tarnholm/ris-wiki/wiki/traits-i#isaurian-culture), [Cilician](/Tarnholm/ris-wiki/wiki/traits-c#cilician), [Cappadocian Culture](/Tarnholm/ris-wiki/wiki/traits-c#cappadocian-culture), [Bithynian Culture](/Tarnholm/ris-wiki/wiki/traits-b#bithynian-culture), [Paeonian Culture](/Tarnholm/ris-wiki/wiki/traits-p#paeonian-culture), [Triballian Culture](/Tarnholm/ris-wiki/wiki/traits-t#triballian-culture), [Venetic Roots](/Tarnholm/ris-wiki/wiki/traits-v#venetic-roots), [Delmato-Pannonian Roots](/Tarnholm/ris-wiki/wiki/traits-d#delmato-pannonian-roots), [Dardanian Roots](/Tarnholm/ris-wiki/wiki/traits-d#dardanian-roots), [Liburnian Roots](/Tarnholm/ris-wiki/wiki/traits-l#liburnian-roots), [Epirote Culture](/Tarnholm/ris-wiki/wiki/traits-e#epirote-culture), [Makedonian Culture](/Tarnholm/ris-wiki/wiki/traits-m#makedonian-culture) · cannot fall back below level 2.

| Level | At points | Effects |
|---|---:|---|
| **Germanic Culture** | 1 | +1 [Germanic](/Tarnholm/ris-wiki/wiki/religions-germanic) belief |
| **True German** | 5 | +1 Law, +1 [Germanic](/Tarnholm/ris-wiki/wiki/religions-germanic) belief |
| **Respected German** | 12 | +1 Law, +2 Bodyguard Valour, +5 Bribe Resistance, +1 [Germanic](/Tarnholm/ris-wiki/wiki/religions-germanic) belief |

<details>
<summary>What the game says at each level</summary>

**Germanic Culture** — This man is Germanic, from the deep forests where the foreign invaders tread lightly. His people are as wild as the woods, and twice as hard to find in a fight.

**True German** — This man is a true Germanic, fierce and proud. Law is respected, but only when it’s enforced by the biggest axe.

**Respected German** — This man is a respected Germanic warrior, famed for his courage and ability to turn bribes into firewood. His bodyguards would follow him through the darkest woods, and they often do.


</details>

<details>
<summary>How it is gained — 27 triggers, agent created, on coming of age, when offered for adoption, lesser general offered for adoption</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| agent created | +1 | 100% | `AgentType = diplomat and Trait ReligionAssigned < 1 and CultureType germanic` |
| agent created | +1 | 100% | `AgentType = assassin and Trait ReligionAssigned < 1 and CultureType germanic` |
| agent created | +1 | 100% | `AgentType = spy and Trait ReligionAssigned < 1 and CultureType germanic` |
| on coming of age | +1 | 100% | `FatherTrait BeingGermanic > 0` |
| when offered for adoption | +1 | 100% | `CultureType germanic` |
| lesser general offered for adoption | +1 | 100% | `CultureType germanic` |
| when offered for marriage | +1 | 100% | `CultureType germanic` |
| accept bribe | +1 | 100% | `CultureType germanic and Trait ReligionAssigned < 1` |
| on coming of age | +1 | 100% | `FactionType suebi` |
| at the start of the character's turn | +1 | 100% | `FactionType suebi and Trait ReligionAssigned < 1` |
| refuse bribe | +3 | 30% | `Trait BeingGermanic > 0` |
| after a battle | +1 | 2% | `IsGeneral and WonBattle and Trait BeingGermanic > 0` |
| on capturing a settlement | +1 | 30% | `Trait BeingGermanic > 0` |
| leader destroyed faction | +2 | 100% | `Trait BeingGermanic > 0` |
| at the end of the character's turn | +1 | 3% | `Trait BeingGermanic > 0 and Trait GoodAttacker > 2` |
| at the end of the character's turn | +1 | 3% | `Trait BeingGermanic > 0 and Trait GoodAmbusher > 1` |
| at the end of the character's turn | +1 | 3% | `Trait BeingGermanic > 0 and Trait Brave > 2` |
| at the end of the character's turn | +1 | 3% | `Trait BeingGermanic > 0 and Trait Berserker > 1` |
| at the end of the character's turn | +1 | 3% | `Trait BeingGermanic > 0 and Trait Xenophobia > 1` |
| at the end of the character's turn | +1 | 5% | `Trait BeingGermanic > 0 and Trait Warlord > 2` |
| at the end of the character's turn | +1 | 3% | `Trait BeingGermanic > 0 and Trait VictorOthersVirtue > 1` |
| at the end of the character's turn | +1 | 3% | `Trait BeingGermanic > 0 and Trait Generous > 1` |
| at the end of the character's turn | +1 | 3% | `Trait BeingGermanic > 0 and Trait BattleScarred > 2` |
| at the end of the character's turn | +2 | 3% | `Trait BeingGermanic > 0 and Trait GoodRiskyAttacker > 1` |
| at the end of the character's turn | +1 | 4% | `Trait BeingGermanic > 0 and Trait Bloodthirsty > 0` |
| at the end of the character's turn | +1 | 3% | `Trait BeingGermanic > 0 and Trait Despoiler > 1` |
| at the end of the character's turn | +1 | 3% | `Trait BeingGermanic > 0 and Trait CapturedEagle > 1` |

</details>

---

### Gerontes

Appears on family members — generals, governors, leaders · at most **28** characters may hold it · never on 14 of the cultures.

**Effects:** +1 Influence

> This man has become one of the "Old Men": 28 Spartiates supposedly beyond the age for military service, plus the two kings (regardless of their age). The Gerontes were elected by the Assembly of Spartiates for life. In fact they controlled much of the public business and decided what the Assembly could discuss (the Probouleutic function). they could also veto actions taken by the Assembly.

<details>
<summary>Cultures that never receive it (14)</summary>

[Scythian](/Tarnholm/ris-wiki/wiki/cultures-scythian) · [Gallic](/Tarnholm/ris-wiki/wiki/cultures-barbarian) · [Germanic](/Tarnholm/ris-wiki/wiki/cultures-germanic) · [Dacian](/Tarnholm/ris-wiki/wiki/cultures-dacian) · [Celtiberian](/Tarnholm/ris-wiki/wiki/cultures-celtiberian) · [Brittonic](/Tarnholm/ris-wiki/wiki/cultures-brittonic) · [Thracian](/Tarnholm/ris-wiki/wiki/cultures-thracian) · [Roman](/Tarnholm/ris-wiki/wiki/cultures-roman) · [Caucasian](/Tarnholm/ris-wiki/wiki/cultures-eastern) · [Anatolian](/Tarnholm/ris-wiki/wiki/cultures-anatolian) · [Iranian](/Tarnholm/ris-wiki/wiki/cultures-iranian) · [Phoenician](/Tarnholm/ris-wiki/wiki/cultures-carthaginian) · [Libyan](/Tarnholm/ris-wiki/wiki/cultures-libyan) · [Egyptian](/Tarnholm/ris-wiki/wiki/cultures-egyptian)

</details>

<details>
<summary>How it is gained — 1 trigger, at the end of the character's turn</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| at the end of the character's turn | +1 | 4% | `IsGeneral and Trait Spartiates = 1 and Trait Krypteia = 1 and not Trait Ephors < 3` |

</details>

---

### Getting Senile

Appears on family members — generals, governors, leaders · **3** levels · at most **4** characters may hold it.

| Level | At points | Effects |
|---|---:|---|
| **Getting Senile** | 2 | -2 Command, -1 Management, -1 Influence |
| **Senile** | 3 | -4 Command, -2 Management, -2 Influence |
| **Completely Senile** | 4 | -6 Command, -3 Management, -3 Influence |

<details>
<summary>What the game says at each level</summary>

**Getting Senile** — This man’s mind, once sharp and quick, now resembles a dull blade, struggling to cut through even the simplest matters. Occasionally, he forgets why he walked into a room, but his battle strategies mostly remain intact... for now.

**Senile** — Age has taken its toll on this man’s mind. It is not what it once was. He struggles to focus, often mistaking soldiers for servants, and his orders are more confusing than the Sibylline prophecies. His advisers have learned to smile and nod, knowing full well that this man’s greatest battles are with his own memory.

**Completely Senile** — This man’s mind has completely slipped into the mists of time. His brief moments of clarity are celebrated like festivals, but they are few and far between. His mind now drifts through memories of long-gone battles, while his advisers manage affairs in silence, hoping no one notices that the man in charge is more interested in recounting stories of his youth than leading armies.


</details>

<details>
<summary>How it is gained — 2 triggers, at the end of the character's turn</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| at the end of the character's turn | +1 | 1% | `Trait TurnsAlive > 5 and Trait Senile < 3 and RandomPercent < 20` |
| at the end of the character's turn | +1 | 1% | `Trait TurnsAlive > 6 and Trait Senile < 3` |

</details>

---

### Giscon

Appears on every character, agents included · never on 17 of the cultures.

**Effects:** no stat effects

> Emerging after Giscon's rise to prominence during the First Punic War, the Giscon faction asserts its independence from the Barcids, challenging their dominance in the Carthaginian politics. Led by Hasdrubal following Giscon's demise, this faction aimed to break the Barcid stronghold in Ispanya to become the leading faction in Carthage.

<details>
<summary>Cultures that never receive it (17)</summary>

[Gallic](/Tarnholm/ris-wiki/wiki/cultures-barbarian) · [Germanic](/Tarnholm/ris-wiki/wiki/cultures-germanic) · [Dacian](/Tarnholm/ris-wiki/wiki/cultures-dacian) · [Celtiberian](/Tarnholm/ris-wiki/wiki/cultures-celtiberian) · [Brittonic](/Tarnholm/ris-wiki/wiki/cultures-brittonic) · [Thracian](/Tarnholm/ris-wiki/wiki/cultures-thracian) · [Greek](/Tarnholm/ris-wiki/wiki/cultures-greek) · [Caucasian](/Tarnholm/ris-wiki/wiki/cultures-eastern) · [Anatolian](/Tarnholm/ris-wiki/wiki/cultures-anatolian) · [Iranian](/Tarnholm/ris-wiki/wiki/cultures-iranian) · [Arab](/Tarnholm/ris-wiki/wiki/cultures-arab) · [Indian](/Tarnholm/ris-wiki/wiki/cultures-indian) · [Egyptian](/Tarnholm/ris-wiki/wiki/cultures-egyptian) · [Ethiopian](/Tarnholm/ris-wiki/wiki/cultures-ethiopian) · [Roman](/Tarnholm/ris-wiki/wiki/cultures-roman) · [Libyan](/Tarnholm/ris-wiki/wiki/cultures-libyan) · [Scythian](/Tarnholm/ris-wiki/wiki/cultures-scythian)

</details>

<details>
<summary>How it is gained — 5 triggers, on coming of age, at the end of the character's turn</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| on coming of age | +1 | 100% | `FactionType carthage and FatherTrait Giscon = 1 and Trait Giscon < 1 and Trait Neutral < 1 and Trait Barcid < 1 and Trait Hannonid < 1 and Trait Magonnid < 1` |
| at the end of the character's turn | +1 | 5% | `IsGeneral and FactionType carthage and FactionLeaderTrait Giscon = 1 and Trait Neutral < 1 and Trait Barcid < 1 and Trait Hannonid < 1 and Trait Magonnid < 1 and Trait Giscon < 1` |
| at the end of the character's turn | +1 | 5% | `AgentType = diplomat and FactionType carthage and FactionLeaderTrait Giscon = 1 and Trait Neutral < 1 and Trait Barcid < 1 and Trait Hannonid < 1 and Trait Magonnid < 1 and Trait Giscon < 1` |
| at the end of the character's turn | +1 | 5% | `AgentType = admiral and FactionType carthage and FactionLeaderTrait Giscon = 1 and Trait Neutral < 1 and Trait Barcid < 1 and Trait Hannonid < 1 and Trait Magonnid < 1 and Trait Giscon < 1` |
| on coming of age | +1 | 100% | `FactionType carthage and FatherTrait Giscon > 0` |

</details>

---

### Gisqo Descendant

Appears on family members — generals, governors, leaders · sons inherit it 1% of the time · never on 17 of the cultures.

**Effects:** +1 Influence, +1 Fertility · grants the epithet _of Gisqo_

> This man is identified a descendant of Gisqo, a famous Carthaginian general, who started an independent and strong political party that is now pursued by his heirs. He will do everything he can to honour and improve on what his ancestors did.

<details>
<summary>Cultures that never receive it (17)</summary>

[Gallic](/Tarnholm/ris-wiki/wiki/cultures-barbarian) · [Germanic](/Tarnholm/ris-wiki/wiki/cultures-germanic) · [Dacian](/Tarnholm/ris-wiki/wiki/cultures-dacian) · [Celtiberian](/Tarnholm/ris-wiki/wiki/cultures-celtiberian) · [Brittonic](/Tarnholm/ris-wiki/wiki/cultures-brittonic) · [Thracian](/Tarnholm/ris-wiki/wiki/cultures-thracian) · [Greek](/Tarnholm/ris-wiki/wiki/cultures-greek) · [Caucasian](/Tarnholm/ris-wiki/wiki/cultures-eastern) · [Anatolian](/Tarnholm/ris-wiki/wiki/cultures-anatolian) · [Iranian](/Tarnholm/ris-wiki/wiki/cultures-iranian) · [Arab](/Tarnholm/ris-wiki/wiki/cultures-arab) · [Indian](/Tarnholm/ris-wiki/wiki/cultures-indian) · [Egyptian](/Tarnholm/ris-wiki/wiki/cultures-egyptian) · [Ethiopian](/Tarnholm/ris-wiki/wiki/cultures-ethiopian) · [Roman](/Tarnholm/ris-wiki/wiki/cultures-roman) · [Libyan](/Tarnholm/ris-wiki/wiki/cultures-libyan) · [Scythian](/Tarnholm/ris-wiki/wiki/cultures-scythian)

</details>

_No trigger in the file grants this trait. It comes from the campaign script, from birth, or from inheritance — the trait file itself does not say which._

---

### Gisqo Favour

Appears on family members — generals, governors, leaders · pulls against [Leading Noble](/Tarnholm/ris-wiki/wiki/traits-l#leading-noble), [Aligned with Gisqo](/Tarnholm/ris-wiki/wiki/traits-a#aligned-with-gisqo), [Opposes Gisqon Rule](/Tarnholm/ris-wiki/wiki/traits-o#opposes-gisqon-rule), [Opposes Magonnid Rule](/Tarnholm/ris-wiki/wiki/traits-o#opposes-magonnid-rule), [Aligned with Magonnids](/Tarnholm/ris-wiki/wiki/traits-a#aligned-with-magonnids), [Magonnid Favour](/Tarnholm/ris-wiki/wiki/traits-m#magonnid-favour), [Opposes Faction in Power](/Tarnholm/ris-wiki/wiki/traits-o#opposes-faction-in-power), [Aligned with Neutral Faction](/Tarnholm/ris-wiki/wiki/traits-a#aligned-with-neutral-faction), [Favoured by the Faction in Power](/Tarnholm/ris-wiki/wiki/traits-f#favoured-by-the-faction-in-power), [Opposes Barcid Rule](/Tarnholm/ris-wiki/wiki/traits-o#opposes-barcid-rule), [Allied with the Barcids](/Tarnholm/ris-wiki/wiki/traits-a#allied-with-the-barcids), [Barcid Favour](/Tarnholm/ris-wiki/wiki/traits-b#barcid-favour), [Opposes Hannonid Rule](/Tarnholm/ris-wiki/wiki/traits-o#opposes-hannonid-rule), [Aligned with Hannonids](/Tarnholm/ris-wiki/wiki/traits-a#aligned-with-hannonids), [Hannonid Favour](/Tarnholm/ris-wiki/wiki/traits-h#hannonid-favour).

**Effects:** -1 Unrest, +1 Influence

> What could be defined as the underdog of the political power in Carthage, has managed to assert its power and influence among the Carthaginian senate and this man, as one of the key members of this political group, profits immensely from this reality, enjoying a great amount of stability and opportunities for his career development that his rivals will not have.

<details>
<summary>How it is gained — 1 trigger, at the end of the character's turn</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| at the end of the character's turn | +1 | 100% | `IsGeneral and FactionType carthage and not IsFactionLeader and FactionLeaderTrait Giscon = 1 and Trait Giscon = 1 and Trait Neutral < 1 and Trait Barcid < 1 and Trait Magonnid < 1 and Trait GiscoLeader < 1` |

</details>

---

### Gladiatorial Fan

Appears on family members — generals, governors, leaders · **3** levels · pulls against [No Taste for Blood](/Tarnholm/ris-wiki/wiki/traits-n#no-taste-for-blood) · cannot fall back below level 1 · never on 6 of the cultures.

| Level | At points | Effects |
|---|---:|---|
| **Gladiatorial Fan** | 2 | -1 Unrest, -10 Senate Standing, +10 Popular Standing |
| **Gladiator Obsessed** · epithet _the "Editor"_ | 5 | -2 Unrest, -20 Senate Standing, +20 Popular Standing |
| **Hero-Worships Gladiators** · epithet _the "Editor"_ | 9 | -3 Unrest, -30 Senate Standing, +30 Popular Standing |

<details>
<summary>What the game says at each level</summary>

**Gladiatorial Fan** — This man's fondness for the Games makes him a popular figure among the plebs.

**Gladiator Obsessed** — This man's love of the Games and Gladiators makes him a well-loved figure among the common folk.

**Hero-Worships Gladiators** — This man's excessive interest in gladiators and bloodsports is widely regarded as unhealthy, as is his habit of dressing as a gladiator.


</details>

<details>
<summary>Cultures that never receive it (6)</summary>

[Gallic](/Tarnholm/ris-wiki/wiki/cultures-barbarian) · [Greek](/Tarnholm/ris-wiki/wiki/cultures-greek) · [Caucasian](/Tarnholm/ris-wiki/wiki/cultures-eastern) · [Egyptian](/Tarnholm/ris-wiki/wiki/cultures-egyptian) · [Ethiopian](/Tarnholm/ris-wiki/wiki/cultures-ethiopian) · [Phoenician](/Tarnholm/ris-wiki/wiki/cultures-carthaginian)

</details>

Retinue whose arrival is tied to this trait: [Animal Trader](/Tarnholm/ris-wiki/wiki/ancillaries-a#animal-trader), [Editor](/Tarnholm/ris-wiki/wiki/ancillaries-e#editor), [Gladiator](/Tarnholm/ris-wiki/wiki/ancillaries-g#gladiator), [Lanista](/Tarnholm/ris-wiki/wiki/ancillaries-l#lanista).

<details>
<summary>How it is gained — 5 triggers, on coming of age, when a building completes in the governed city, on holding games</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| on coming of age | +1 | 25% | `FatherTrait GamesFanRomanVice >= 1` |
| on coming of age | +1 | 10% | `FatherTrait GamesHaterRomanVice >= 1` |
| on coming of age | +1 | 2% | `CultureType roman` |
| when a building completes in the governed city | +1 | 100% | `SettlementBuildingFinished >= wooden_amphitheatre` |
| on holding games | +1 | 5% | `Trait GamesFanRomanVice < 3 and ( FactionType romans_julii or FactionType roman_rebels_1 or FactionType roman_rebels_2 )` |

</details>

---

### Glintidiones

Appears on every character, agents included · sons inherit it 1% of the time · never on 12 of the cultures.

**Effects:** no stat effects · grants the epithet _the Glintidionian_

> This man hails from the Glintidiones, a tribe situated in the conflict zone between the Ardiaei and Autariatai. Their territory is defined by large valleys, suitable for livestock-raising.

<details>
<summary>Cultures that never receive it (12)</summary>

[Celtiberian](/Tarnholm/ris-wiki/wiki/cultures-celtiberian) · [Brittonic](/Tarnholm/ris-wiki/wiki/cultures-brittonic) · [Roman](/Tarnholm/ris-wiki/wiki/cultures-roman) · [Egyptian](/Tarnholm/ris-wiki/wiki/cultures-egyptian) · [Ethiopian](/Tarnholm/ris-wiki/wiki/cultures-ethiopian) · [Phoenician](/Tarnholm/ris-wiki/wiki/cultures-carthaginian) · [Libyan](/Tarnholm/ris-wiki/wiki/cultures-libyan) · [Caucasian](/Tarnholm/ris-wiki/wiki/cultures-eastern) · [Anatolian](/Tarnholm/ris-wiki/wiki/cultures-anatolian) · [Iranian](/Tarnholm/ris-wiki/wiki/cultures-iranian) · [Arab](/Tarnholm/ris-wiki/wiki/cultures-arab) · [Indian](/Tarnholm/ris-wiki/wiki/cultures-indian)

</details>

_No trigger in the file grants this trait. It comes from the campaign script, from birth, or from inheritance — the trait file itself does not say which._

---

### Gloomy

Appears on family members — generals, governors, leaders · **3** levels · pulls against [Cheerful](/Tarnholm/ris-wiki/wiki/traits-c#cheerful), [Calm](/Tarnholm/ris-wiki/wiki/traits-c#calm), [Testy](/Tarnholm/ris-wiki/wiki/traits-t#testy), [Determined](/Tarnholm/ris-wiki/wiki/traits-d#determined) · cannot fall back below level 2.

| Level | At points | Effects |
|---|---:|---|
| **Gloomy** | 1 | +1 Command, -1 Troop Morale, +1 Law |
| **Morose** | 3 | -2 Influence, -2 Troop Morale, -1 Command |
| **Melancholic** · epithet _the Morbid_ | 6 | -3 Influence, -4 Troop Morale, -2 Command |

<details>
<summary>What the game says at each level</summary>

**Gloomy** — This man has never had a joyous outburst in his life, he approaches each day with the certainty that disaster is just around the corner. A smile would hurt his face, but at least he's always prepared for the worst...

**Morose** — This man's main thought on waking each morning is: what is the point? Without motivation, everything else fails.

**Melancholic** — This man is given to fits of depression so deep and hopeless that he can barely concentrate on his duty.


</details>

Retinue whose arrival is tied to this trait: [Leech](/Tarnholm/ris-wiki/wiki/ancillaries-l#leech).

<details>
<summary>How it is gained — 7 triggers, on coming of age, ending a turn in a settlement, at the end of the character's turn</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| on coming of age | +1 | 10% | `FatherTrait Drink >= 3 and FatherTrait Drink <= 4` |
| on coming of age | +1 | 15% | `FatherTrait PhlegmHumour >= 1` |
| on coming of age | +1 | 5% | `FatherTrait BlackBileHumour >= 1` |
| ending a turn in a settlement | +1 | 1% | `Trait LoyaltyLevel < 6 and DistanceCapital > 160 and not IsFactionLeader and not IsFactionHeir and Trait Bored > 1 and CharacterIsLocal and Trait Humble < 1 and RandomPercent < 10` |
| ending a turn in a settlement | +1 | 1% | `Trait Nostalgic_Governor > 0 and Trait BlackBileHumour < 3 and CharacterIsLocal and RandomPercent < 10` |
| at the end of the character's turn | +1 | 1% | `Trait BlackBileHumour >= 1` |
| at the end of the character's turn | +1 | 1% | `Trait Paranoia >= 1` |

</details>

---

### Good Ambusher

Appears on family members — generals, governors, leaders · **3** levels · pulls against [Poor Ambusher](/Tarnholm/ris-wiki/wiki/traits-p#poor-ambusher) · cannot fall back below level 4.

| Level | At points | Effects |
|---|---:|---|
| **Good Ambusher** | 2 | +1 Ambush |
| **Sneaky Ambusher** | 5 | +2 Ambush |
| **Exceptional Ambusher** · epithet _the Ambusher_ | 8 | +3 Ambush |

<details>
<summary>What the game says at each level</summary>

**Good Ambusher** — This man has a natural gift for the surprise attack. His men strike hard and fast leaving few to tell of the defeat.

**Sneaky Ambusher** — This man is a cunning attacker. The first (and last) thing his enemies know of his plans is that they are dead!

**Exceptional Ambusher** — The noble art of the surprise attack is almost personified in this man. He is adept at striking when and where his enemy least expects.


</details>

Retinue whose arrival is tied to this trait: [Master Hunter](/Tarnholm/ris-wiki/wiki/ancillaries-m#master-hunter), [Priest of Anahita](/Tarnholm/ris-wiki/wiki/ancillaries-priesthoods#the-priesthoods), [Priest of Aram](/Tarnholm/ris-wiki/wiki/ancillaries-priesthoods#the-priesthoods), [Priestess of Artemis](/Tarnholm/ris-wiki/wiki/ancillaries-priesthoods#the-priesthoods), [Priestess of Bast](/Tarnholm/ris-wiki/wiki/ancillaries-priesthoods#the-priesthoods), [Priestess of Diana](/Tarnholm/ris-wiki/wiki/ancillaries-priesthoods#the-priesthoods), [Priestess of Neith](/Tarnholm/ris-wiki/wiki/ancillaries-priesthoods#the-priesthoods).

<details>
<summary>How it is gained — 16 triggers, at the end of the character's turn, after a battle, on coming of age, ending a turn in a settlement</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| at the end of the character's turn | +1 | 1% | `not CharacterIsLocal and IsGeneral and InEnemyLands` |
| at the end of the character's turn | +1 | 1% | `not CharacterIsLocal and IsGeneral and InEnemyLands and Trait NaturalEnergy > 2 and Trait NaturalIntelligence > 2 and RandomPercent < 40` |
| at the end of the character's turn | +1 | 1% | `IsGeneral and CultureType roman and RandomPercent < 20 and not CharacterIsLocal` |
| after a battle | +1 | 10% | `IsGeneral and WonBattle and BattleOdds >= 1.6 and BattleOdds < 2.4 and BattleSuccess >= clear and not Toggled gradual trait loss` |
| after a battle | +1 | 10% | `IsGeneral and WonBattle and BattleOdds >= 1.2 and BattleOdds < 2.4 and BattleSuccess >= clear and Toggled gradual trait loss and Trait BadCommander = 0` |
| after a battle | +1 | 100% | `WasAttacker and WonBattle and I_ConflictType SuccessfulAmbush` |
| on coming of age | +2 | 30% | `FatherTrait GoodAmbusher >= 1` |
| on coming of age | +3 | 5% | always |
| ending a turn in a settlement | +1 | 2% | `Trait NaturalEnergy > 3 and Trait Interested_Military > 0 and Trait Interested_Military < 3 and SettlementBuildingExists >= academy and Trait NaturalIntelligence > 2 and Trait TurnsAlive < 4` |
| ending a turn in a settlement | +1 | 1% | `Trait NaturalEnergy > 3 and Trait Interested_Geography > 1 and Trait Interested_Geography < 3 and SettlementBuildingExists >= academy and Trait NaturalIntelligence > 3 and Trait TurnsAlive < 5` |
| ending a turn in a settlement | +1 | 1% | `Trait NaturalEnergy > 3 and Trait Interested_Military > 0 and Trait Interested_Military < 3 and SettlementBuildingExists >= academy and Trait Duty > 0 and Trait TurnsAlive < 5` |
| ending a turn in a settlement | +1 | 1% | `Trait NaturalEnergy > 3 and Trait Interested_Geography > 1 and Trait Interested_Geography < 3 and SettlementBuildingExists >= academy and Trait NaturalIntelligence > 3 and Trait Duty > 0 and Trait TurnsAlive < 5` |
| ending a turn in a settlement | +1 | 1% | `Trait Interested_Military > 1 and Trait NaturalIntelligence > 3 and Trait Interested_Geography < 3 and RandomPercent < 10 and Trait Scholarly > 1` |
| ending a turn in a settlement | +1 | 1% | `Trait Interested_Geography > 1 and Attribute Command > 3 and Trait GeneralExperience > 3 and Trait Interested_Military < 3 and RandomPercent < 20` |
| at the end of the character's turn | +1 | 1% | `Trait Interested_Military > 1 and Trait NaturalEnergy > 3 and Attribute Command > 2 and Trait GeneralExperience > 2 and Trait Duty > 0` |
| at the end of the character's turn | +1 | 1% | `Trait GoodCommander > 1 and Trait NaturalEnergy > 3 and Attribute Command > 3 and Trait GeneralExperience > 2 and Trait Interested_Military < 3` |

</details>

---

### Good Looking

Appears on family members — generals, governors, leaders · **4** levels · pulls against [Plain](/Tarnholm/ris-wiki/wiki/traits-p#plain) · cannot fall back below level 1.

| Level | At points | Effects |
|---|---:|---|
| **Good Looking** | 1 | +1 Influence |
| **Handsome** | 2 | +2 Influence |
| **Noble Aspect** | 3 | +3 Influence |
| **Godlike Perfection** · epithet _the Fair_ | 4 | +4 Influence, -1 Unrest, +1 Foot In The Door, -1 Personal Security |

<details>
<summary>What the game says at each level</summary>

**Good Looking** — The gods must have had a bit of fun while shaping this one. Blessed with looks that could charm even an angry barbarian, this man turns heads wherever he goes. While his true abilities may vary, his striking looks win him favour everywhere he goes.

**Handsome** — He’s not just easy on the eyes, he knows it. Be it at court or in the marketplace, he’s quick to exploit the opportunities his handsome features provide. After all, when you’ve got a smile like his, who needs great plans?

**Noble Aspect** — With a profile that belongs on the side of a gold coin and a presence that could calm a riot, this man gathers admiration without even opening his mouth. While many envy him, most people simply adore him, and it’s hard to argue against someone with a face like that.

**Godlike Perfection** — Adonis himself would look upon this man with jealousy. His looks are so impressive that even enemies hesitate to damage his perfection in battle. However, beauty of such magnitude also brings attention from more dangerous admirers, as even envious blades may be drawn in the shadows.


</details>

<details>
<summary>How it is gained — 17 triggers, when offered for adoption, lesser general offered for adoption, on coming of age</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| when offered for adoption | +1 | 5% | `Trait Selflessness < 3 and Trait LoyaltyLevel < 5` |
| lesser general offered for adoption | +1 | 10% | `Trait Selflessness < 3 and Trait LoyaltyLevel < 5` |
| on coming of age | +1 | 50% | `FatherTrait Handsome >= 1` |
| on coming of age | +1 | 25% | `FatherTrait Handsome >= 1` |
| on coming of age | +1 | 100% | `FatherTrait Handsome >= 2` |
| on coming of age | +1 | 45% | `FatherTrait Handsome >= 2` |
| on coming of age | +1 | 45% | `FatherTrait Handsome >= 2` |
| on coming of age | +1 | 100% | `FatherTrait Handsome >= 3` |
| on coming of age | +1 | 45% | `FatherTrait Handsome >= 3` |
| on coming of age | +1 | 45% | `FatherTrait Handsome >= 3` |
| on coming of age | +1 | 45% | `FatherTrait Handsome >= 3` |
| on coming of age | +1 | 10% | `Trait NaturalEnergy > 2` |
| on coming of age | +2 | 5% | `Trait NaturalEnergy > 2` |
| on coming of age | +1 | 1% | `Trait NaturalEnergy < 3` |
| on coming of age | +1 | 60% | `Trait Handsome >= 1` |
| on coming of age | +1 | 60% | `Trait Handsome >= 2` |
| on coming of age | +1 | 60% | `Trait Handsome >= 3` |

</details>

---

### Good Patron

Appears on family members — generals, governors, leaders · **2** levels · at most **60** characters may hold it.

| Level | At points | Effects |
|---|---:|---|
| **Good Patron** | 1 | -1 Unrest |
| **Excellent Patron** | 2 | -2 Unrest |

<details>
<summary>What the game says at each level</summary>

**Good Patron** — This man showed great generosity in summoning and funding artisans to increase the prestige of his Polis: now the results of his expenses are admired and envied by whoever visits the sacred places of his city, and the inscriptions celebrate his name.

**Excellent Patron** — This man actively searched for the most talented artisans and poets of the Hellenistic world, and showed no restrain in spending as much money as needed for them to craft the best pieces of art of their time, being them statues and paintings on the Akropolis or theatrical pieces to celebrate the ancestors and present deeds of the Polis. Everyone is aware of the great contribution this man gave to the prestige of his Polis.


</details>

<details>
<summary>How it is gained — 1 trigger, at the end of the character's turn</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| at the end of the character's turn | +1 | 1% | `Trait GoodAdministrator > 1 and CultureType greek and Trait Selflessness > 4 and Trait Generous >= 2 and Trait Wealthy > 0 and Trait Patron < 2 and Trait AttunedGovernor > 0 and RandomPercent < 10` |

</details>

---

### Good Scout

Appears on family members — generals, governors, leaders · **3** levels · pulls against [Bad Scout](/Tarnholm/ris-wiki/wiki/traits-b#bad-scout) · cannot fall back below level 4.

| Level | At points | Effects |
|---|---:|---|
| **Good Scout** | 2 | +1 Line of Sight |
| **Expert Scout** | 4 | +2 Line of Sight |
| **Reconnaissance Specialist** | 6 | +4 Line of Sight, +1 Ambush, +1 Night Battle |

<details>
<summary>What the game says at each level</summary>

**Good Scout** — This man is adept at 'reading the ground' and finding the enemy.

**Expert Scout** — Few enemies can hide from the keen gaze and expertise of this man.

**Reconnaissance Specialist** — This man has a true talent for organising military scouts and finding the enemy.


</details>

Retinue whose arrival is tied to this trait: [Expert Scout](/Tarnholm/ris-wiki/wiki/ancillaries-e#expert-scout), [Isidore of Charax](/Tarnholm/ris-wiki/wiki/ancillaries-i#isidore-of-charax), [Pet Falcon](/Tarnholm/ris-wiki/wiki/ancillaries-p#pet-falcon).

<details>
<summary>How it is gained — 20 triggers, at the end of the character's turn, after a battle, pre battle withdrawal, on coming of age</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| at the end of the character's turn | +1 | 5% | `not CharacterIsLocal and IsGeneral and InEnemyLands and RandomPercent < 50` |
| after a battle | +1 | 10% | `not WasAttacker and IsGeneral and WonBattle and BattleSuccess = clear and I_ConflictType Normal and BattleOdds >= 0.5 and Toggled gradual trait loss` |
| after a battle | +1 | 5% | `not WasAttacker and IsGeneral and WonBattle and BattleSuccess = crushing and BattleOdds < 0.5 and BattleOdds > 0.16 and not Toggled gradual trait loss` |
| after a battle | +1 | 5% | `not WasAttacker and IsGeneral and WonBattle and BattleSuccess = crushing and BattleOdds < 0.5 and BattleOdds > 0.16 and Toggled gradual trait loss and Trait BadRiskyDefender = 0` |
| after a battle | +1 | 15% | `not WasAttacker and IsGeneral and WonBattle and BattleSuccess = crushing and BattleOdds < 0.5 and BattleOdds > 0.16 and Toggled gradual trait loss and Trait BadRiskyDefender > 0` |
| pre battle withdrawal | +1 | 2% | `IsGeneral and I_WithdrawsBeforeBattle and BattleOdds > 0.8 and BattleOdds < 3` |
| pre battle withdrawal | +1 | 3% | `IsGeneral and I_WithdrawsBeforeBattle and BattleOdds > 2` |
| at the end of the character's turn | +1 | 4% | `not EndedInSettlement and RemainingMPPercentage > 90 and Trait Prim < 1 and Trait GeneralExperience > 2 and RandomPercent < 10` |
| at the end of the character's turn | +1 | 1% | `not EndedInSettlement and RemainingMPPercentage < 50 and Trait Scout < 3 and Trait NaturalEnergy > 2 and RandomPercent < 10` |
| after a battle | +1 | 60% | `WasAttacker and WonBattle and I_ConflictType SuccessfulAmbush` |
| on coming of age | +2 | 10% | always |
| on coming of age | +2 | 4% | `CultureType barbarian` |
| on coming of age | +1 | 10% | `Trait NaturalMilitarySkill >= 1` |
| on coming of age | +1 | 10% | `Trait NaturalMilitarySkill >= 2` |
| on coming of age | +1 | 25% | `Trait NaturalMilitarySkill >= 3` |
| on coming of age | +2 | 8% | `CultureType scythian` |
| ending a turn in a settlement | +1 | 1% | `Trait NaturalEnergy > 3 and Trait Interested_Geography > 1 and Trait Interested_Geography < 3 and SettlementBuildingExists >= academy and Trait NaturalIntelligence > 3 and Trait TurnsAlive < 5` |
| ending a turn in a settlement | +1 | 1% | `Trait NaturalEnergy > 3 and Trait Interested_Geography > 1 and Trait Interested_Geography < 3 and SettlementBuildingExists >= academy and Trait NaturalIntelligence > 3 and Trait Duty > 0 and Trait TurnsAlive < 5` |
| ending a turn in a settlement | +1 | 2% | `Trait Interested_Military > 1 and Trait NaturalIntelligence > 3 and Trait Interested_Geography < 3 and RandomPercent < 10 and Trait Scholarly > 1` |
| ending a turn in a settlement | +1 | 1% | `Trait Interested_Geography > 1 and Attribute Command > 3 and Trait GeneralExperience > 3 and Trait Interested_Military < 3 and RandomPercent < 20` |

</details>

---

### Good When Outnumbered

Appears on family members — generals, governors, leaders · **3** levels · pulls against [Mediocre When Outnumbered](/Tarnholm/ris-wiki/wiki/traits-m#mediocre-when-outnumbered), [Indifferent Defender](/Tarnholm/ris-wiki/wiki/traits-i#indifferent-defender) · cannot fall back below level 4.

| Level | At points | Effects |
|---|---:|---|
| **Good When Outnumbered** | 2 | +1 Defence |
| **Great When Outnumbered** | 4 | +2 Defence |
| **Stonewall** · epithet _the Steadfast_ | 6 | +3 Defence |

<details>
<summary>What the game says at each level</summary>

**Good When Outnumbered** — Blessed with a good sense of the defensive possibilities of a position, this man can usually hold out against determined assaults.

**Great When Outnumbered** — Being outnumbered just increases the chances of fame for this man.

**Stonewall** — This man has an eye for a defensive position that almost guarantees him victory, no matter what the odds or the cost. He is so immovable that birds mistake him for part of the landscape and build nests in his helmet. They say he once held a pass for so long that moss grew on his shield.


</details>

<details>
<summary>How it is gained — 10 triggers, at the end of the character's turn, after a battle, on coming of age (2 remove points)</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| at the end of the character's turn | +1 | 3% | `not CharacterIsLocal and IsGeneral and InEnemyLands` |
| at the end of the character's turn | +1 | 2% | `not CharacterIsLocal and IsGeneral and InEnemyLands and Trait NaturalEnergy > 2 and Trait NaturalIntelligence > 2 and RandomPercent < 40` |
| after a battle | +1 | 100% | `not WasAttacker and IsGeneral and WonBattle and BattleSuccess = crushing and BattleOdds < 0.5 and BattleOdds > 0.16 and not Toggled gradual trait loss` |
| after a battle | +1 | 100% | `not WasAttacker and IsGeneral and WonBattle and BattleSuccess = crushing and BattleOdds < 0.5 and BattleOdds > 0.16 and Toggled gradual trait loss and Trait BadRiskyDefender = 0` |
| after a battle | +1 | 40% | `not WasAttacker and IsGeneral and WonBattle and BattleSuccess = crushing and BattleOdds < 0.5 and BattleOdds > 0.16 and Toggled gradual trait loss and Trait BadRiskyDefender = 0` |
| after a battle | loses1 | 50% | `not WasAttacker and IsGeneral and not WonBattle and BattleSuccess = crushing and BattleOdds < 0.5 and BattleOdds > 0.16 and Toggled gradual trait loss and Trait GoodRiskyDefender > 0` |
| after a battle | +2 | 100% | `not WasAttacker and IsGeneral and WonBattle and BattleSuccess = crushing and BattleOdds <= 0.16 and not Toggled gradual trait loss` |
| after a battle | +2 | 100% | `not WasAttacker and IsGeneral and WonBattle and BattleSuccess = crushing and BattleOdds <= 0.16 and Toggled gradual trait loss and Trait BadRiskyDefender = 0` |
| after a battle | loses1 | 50% | `not WasAttacker and IsGeneral and not WonBattle and BattleSuccess = crushing and BattleOdds <= 0.16 and Toggled gradual trait loss and Trait GoodRiskyDefender > 0` |
| on coming of age | +1 | 2% | always |

</details>

---

### Gorgippian

Appears on every character, agents included · sons inherit it 1% of the time · never on 17 of the cultures.

**Effects:** no stat effects · grants the epithet _of Gorgippia_

> This man is from Gorgippia, a colony of Miletos once called Sindike after the local people. In the time of Macedon's ascent, it was conquered by the Bosporan strongman Gorgippos, who renamed it after himself.

<details>
<summary>Cultures that never receive it (17)</summary>

[Gallic](/Tarnholm/ris-wiki/wiki/cultures-barbarian) · [Germanic](/Tarnholm/ris-wiki/wiki/cultures-germanic) · [Dacian](/Tarnholm/ris-wiki/wiki/cultures-dacian) · [Celtiberian](/Tarnholm/ris-wiki/wiki/cultures-celtiberian) · [Brittonic](/Tarnholm/ris-wiki/wiki/cultures-brittonic) · [Thracian](/Tarnholm/ris-wiki/wiki/cultures-thracian) · [Scythian](/Tarnholm/ris-wiki/wiki/cultures-scythian) · [Roman](/Tarnholm/ris-wiki/wiki/cultures-roman) · [Egyptian](/Tarnholm/ris-wiki/wiki/cultures-egyptian) · [Ethiopian](/Tarnholm/ris-wiki/wiki/cultures-ethiopian) · [Phoenician](/Tarnholm/ris-wiki/wiki/cultures-carthaginian) · [Libyan](/Tarnholm/ris-wiki/wiki/cultures-libyan) · [Caucasian](/Tarnholm/ris-wiki/wiki/cultures-eastern) · [Anatolian](/Tarnholm/ris-wiki/wiki/cultures-anatolian) · [Iranian](/Tarnholm/ris-wiki/wiki/cultures-iranian) · [Arab](/Tarnholm/ris-wiki/wiki/cultures-arab) · [Indian](/Tarnholm/ris-wiki/wiki/cultures-indian)

</details>

_No trigger in the file grants this trait. It comes from the campaign script, from birth, or from inheritance — the trait file itself does not say which._

---

### Gourmand

Appears on family members — generals, governors, leaders · **3** levels · cannot fall back below level 2 · never on 4 of the cultures.

| Level | At points | Effects |
|---|---:|---|
| **Gourmand** | 2 | -5 Trading |
| **Glutton** | 5 | -10 Trading |
| **Apician Glutton** · epithet _Corpulentus_ | 10 | -15 Trading |

<details>
<summary>What the game says at each level</summary>

**Gourmand** — When the question is asked, "Who ate all the pies?", this man has just enough decency left to look guilty.

**Glutton** — When the question is asked, "Who ordered the elephant pies?", this man has no decency and devours them all! The cost can be met from any convenient purse.

**Apician Glutton** — When asked, "Who ate all the lark's tongue pies?", this man merely digs deep into the state purse and orders some more! He eats like a king and spends like one too.


</details>

<details>
<summary>Cultures that never receive it (4)</summary>

[Gallic](/Tarnholm/ris-wiki/wiki/cultures-barbarian) · [Caucasian](/Tarnholm/ris-wiki/wiki/cultures-eastern) · [Egyptian](/Tarnholm/ris-wiki/wiki/cultures-egyptian) · [Ethiopian](/Tarnholm/ris-wiki/wiki/cultures-ethiopian)

</details>

Retinue whose arrival is tied to this trait: [Gourmand's Chef](/Tarnholm/ris-wiki/wiki/ancillaries-g#gourmand-s-chef).

<details>
<summary>How it is gained — 4 triggers, on coming of age, at the end of the character's turn, ending a turn in a settlement</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| on coming of age | +2 | 4% | always |
| on coming of age | +2 | 4% | `CultureType roman` |
| at the end of the character's turn | +1 | 1% | `Trait ApicianRomanVice >= 1` |
| ending a turn in a settlement | +1 | 2% | `Treasury > 90000 and Trait Selflessness < 5` |

</details>

---

### Gourmet of Life

Appears on family members — generals, governors, leaders · **3** levels · pulls against [Restrained](/Tarnholm/ris-wiki/wiki/traits-r#restrained) · cannot fall back below level 2 · never on 1 of the cultures.

| Level | At points | Effects |
|---|---:|---|
| **Gourmet of Life** | 1 | +5 Trading, -1 Bribe Resistance |
| **Refined Tastes** | 2 | +10 Trading, -2 Bribe Resistance |
| **Rarified Tastes** | 4 | +15 Trading, -3 Bribe Resistance |

<details>
<summary>What the game says at each level</summary>

**Gourmet of Life** — This man appreciates the better things in life, like wine, women, and a full treasury.

**Refined Tastes** — This man's tastes are honed to a fine pitch and often very expensive to satisfy.

**Rarified Tastes** — Good taste in all things has become an end in itself for this man.


</details>

<details>
<summary>Cultures that never receive it (1)</summary>

[Gallic](/Tarnholm/ris-wiki/wiki/cultures-barbarian)

</details>

Retinue whose arrival is tied to this trait: [Colotes of Lampsacus](/Tarnholm/ris-wiki/wiki/ancillaries-c#colotes-of-lampsacus), [Comedian](/Tarnholm/ris-wiki/wiki/ancillaries-c#comedian), [Hermarchus of Mytilene](/Tarnholm/ris-wiki/wiki/ancillaries-h#hermarchus-of-mytilene), [Lucretius Carus](/Tarnholm/ris-wiki/wiki/ancillaries-l#lucretius-carus), [Philodemus of Gadara](/Tarnholm/ris-wiki/wiki/ancillaries-p#philodemus-of-gadara), [Zeno of Sidon](/Tarnholm/ris-wiki/wiki/ancillaries-z#zeno-of-sidon).

<details>
<summary>How it is gained — 19 triggers, on coming of age, ending a turn in a settlement, at the end of the character's turn, on holding games</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| on coming of age | +1 | 25% | `FatherTrait Epicurean >= 1` |
| on coming of age | +1 | 2% | always |
| ending a turn in a settlement | +1 | 1% | `RemainingMPPercentage > 90 and SettlementBuildingExists >= awesome_temple and Trait Selflessness < 5 and Trait Humble < 1 and RandomPercent < 10` |
| ending a turn in a settlement | +1 | 3% | `RemainingMPPercentage > 90 and SettlementBuildingExists >= awesome_temple and Trait Selflessness < 5 and Trait Humble < 1 and RandomPercent < 10` |
| ending a turn in a settlement | +1 | 3% | `RemainingMPPercentage > 90 and SettlementBuildingExists >= city_plumbing and Trait Selflessness < 5 and Trait Humble < 1 and RandomPercent < 10` |
| ending a turn in a settlement | +1 | 3% | `RemainingMPPercentage > 90 and SettlementBuildingExists >= lyceum and Trait Selflessness < 5 and Trait Humble < 1 and RandomPercent < 10` |
| ending a turn in a settlement | +1 | 3% | `RemainingMPPercentage > 90 and SettlementBuildingExists >= silk_2 and Trait Selflessness < 5 and Trait Humble < 1 and RandomPercent < 10` |
| ending a turn in a settlement | +1 | 3% | `RemainingMPPercentage > 90 and SettlementBuildingExists >= silk_2 and Trait Selflessness < 5 and Trait Humble < 1 and RandomPercent < 10` |
| at the end of the character's turn | +1 | 1% | `Trait Epicurean >= 1` |
| ending a turn in a settlement | +1 | 1% | `Treasury > 105000 and Trait Austere < 1 and Trait Upright < 2 and Trait Just < 2 and Trait Selflessness < 5 and Attribute Management < 6 and RandomPercent < 10` |
| ending a turn in a settlement | +1 | 1% | `Treasury > 150000 and Trait Austere < 2 and Trait Upright < 2 and Trait Just < 2 and Trait Selflessness < 5 and Attribute Management < 6 and RandomPercent < 10` |
| ending a turn in a settlement | +1 | 1% | `Treasury > 200000 and Trait Austere < 3 and Trait Upright < 3 and Attribute Management < 8 and Trait Selflessness < 5 and RandomPercent < 10` |
| ending a turn in a settlement | +1 | 1% | `Treasury > 200000 and Trait Austere < 3 and Trait Upright < 3 and Attribute Management < 8 and Trait Selflessness < 5 and Trait Duty > 1 and RandomPercent < 5 and CharacterIsLocal` |
| on holding games | +1 | 1% | `not CultureType roman` |
| on holding games | +1 | 1% | `Trait GamesFanRomanVice < 3 and ( FactionType romans_julii or FactionType roman_rebels_1 or FactionType roman_rebels_2 )` |
| ending a turn in a settlement | +1 | 1% | `Trait Capuan_Luxury < 2 and Trait Disciplinarian < 2 and Trait Stoic < 1 and Trait Austere < 1 and not FactionType capua and SettlementName Capua` |
| ending a turn in a settlement | +1 | 2% | `Trait Wealthy > 2 and RandomPercent < 5` |
| ending a turn in a settlement | +1 | 2% | `Trait Wealthy_Barbarian > 2 and RandomPercent < 5` |
| at the end of the character's turn | +1 | 5% | `Trait SpoilsIncompetent > 0` |

</details>

---

### Governor-Hunter

Appears on family members — generals, governors, leaders · pulls against [Hobbled](/Tarnholm/ris-wiki/wiki/traits-h#hobbled), [Cultured](/Tarnholm/ris-wiki/wiki/traits-c#cultured), [Lover of Beauty](/Tarnholm/ris-wiki/wiki/traits-l#lover-of-beauty), [Restrained](/Tarnholm/ris-wiki/wiki/traits-r#restrained), [Philosophically Inclined](/Tarnholm/ris-wiki/wiki/traits-p#philosophically-inclined), [Taste for Government](/Tarnholm/ris-wiki/wiki/traits-t#taste-for-government), [Administrator](/Tarnholm/ris-wiki/wiki/traits-a#administrator), [Feeling Poorly](/Tarnholm/ris-wiki/wiki/traits-f#feeling-poorly), [Lily-Livered](/Tarnholm/ris-wiki/wiki/traits-l#lily-livered), [Firm Personal Morality](/Tarnholm/ris-wiki/wiki/traits-f#firm-personal-morality), [Calm](/Tarnholm/ris-wiki/wiki/traits-c#calm), [Gloomy](/Tarnholm/ris-wiki/wiki/traits-g#gloomy), [Doubtful Courage](/Tarnholm/ris-wiki/wiki/traits-d#doubtful-courage), [Rather Lazy](/Tarnholm/ris-wiki/wiki/traits-r#rather-lazy), [Determined](/Tarnholm/ris-wiki/wiki/traits-d#determined), [Socially Awkward](/Tarnholm/ris-wiki/wiki/traits-s#socially-awkward), [Resolute Governor](/Tarnholm/ris-wiki/wiki/traits-r#resolute-governor), [Focused](/Tarnholm/ris-wiki/wiki/traits-f#focused) · at most **10** characters may hold it.

**Effects:** +1 Line of Sight, -1 Management

> This man has taken up hunting as both a pastime and an excuse to avoid actual governance. When not issuing decrees, he's busy stalking deer, boar, and the occasional rabbit. Though his administrative skills may suffer while he's chasing game, his tales of the hunt have made him a local legend.

Retinue whose arrival is tied to this trait: [Hunting Dog](/Tarnholm/ris-wiki/wiki/ancillaries-h#hunting-dog).

<details>
<summary>How it is gained — 4 triggers, ending a turn in a settlement, at the end of the character's turn</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| ending a turn in a settlement | +1 | 1% | `Trait BlackBileHumour < 1 and Trait Hunter_Governor < 1 and Trait Tireless < 1 and Trait Duty < 1 and Trait Coward < 1 and Trait Slothful < 1 and Trait Unschooled > 0 and Trait NaturalEnergy > 2 and Trait Supervisor < 1` |
| ending a turn in a settlement | +1 | 1% | `Trait UnhappySupervisor > 0 and Trait Hunter_Governor < 1 and Trait Tireless < 1 and Trait Duty < 1 and Trait Coward < 1 and Trait Slothful < 1 and Trait Unschooled > 0 and Trait NaturalEnergy > 2 and Trait Supervisor < …` |
| ending a turn in a settlement | +1 | 1% | `Trait Epicurean > 1 and Trait Hunter_Governor < 1 and Trait Tireless < 1 and Trait Duty < 1 and Trait Coward < 1 and Trait Slothful < 1 and Trait Unschooled > 0 and Trait NaturalEnergy > 2 and Trait Supervisor < 1` |
| at the end of the character's turn | +1 | 1% | `Trait AttunedGovernor > 0 and Trait NaturalEnergy < 4 and RemainingMPPercentage > 75` |

</details>

---

### Governs for Himself

Appears on family members — generals, governors, leaders · at most **2** characters may hold it · never on 10 of the cultures.

**Effects:** -2 Law, -20 Tax Collection

> Far from the watchful eye of the capital and with no one to answer to but his own ego, this man begins to view himself as an independent governor, ruling with increasingly tyrannical authority, creating laws and collecting taxes as he pleases.

<details>
<summary>Cultures that never receive it (10)</summary>

[Gallic](/Tarnholm/ris-wiki/wiki/cultures-barbarian) · [Germanic](/Tarnholm/ris-wiki/wiki/cultures-germanic) · [Dacian](/Tarnholm/ris-wiki/wiki/cultures-dacian) · [Brittonic](/Tarnholm/ris-wiki/wiki/cultures-brittonic) · [Scythian](/Tarnholm/ris-wiki/wiki/cultures-scythian) · [Ethiopian](/Tarnholm/ris-wiki/wiki/cultures-ethiopian) · [Libyan](/Tarnholm/ris-wiki/wiki/cultures-libyan) · [Arab](/Tarnholm/ris-wiki/wiki/cultures-arab) · [Indian](/Tarnholm/ris-wiki/wiki/cultures-indian) · [Celtiberian](/Tarnholm/ris-wiki/wiki/cultures-celtiberian)

</details>

<details>
<summary>How it is gained — 4 triggers, ending a turn in a settlement, at the end of the character's turn (1 remove points)</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| ending a turn in a settlement | +1 | 1% | `Trait LoyaltyLevel < 6 and DistanceCapital > 160 and not IsFactionLeader and not IsFactionHeir and Trait Law_Unto_Himself < 1 and Trait Authoritarian > 1 and Trait Selflessness < 4 and RandomPercent < 10` |
| ending a turn in a settlement | +1 | 1% | `Trait LoyaltyLevel < 6 and DistanceCapital > 160 and not IsFactionLeader and not IsFactionHeir and Trait Law_Unto_Himself < 1 and Trait Unjust > 1 and Trait Selflessness < 4 and RandomPercent < 10` |
| ending a turn in a settlement | +1 | 1% | `Trait LoyaltyLevel < 6 and DistanceCapital > 160 and not IsFactionLeader and not IsFactionHeir and Trait Law_Unto_Himself < 1 and Trait HarshJustice > 0 and Trait Selflessness < 4 and RandomPercent < 10` |
| at the end of the character's turn | loses1 | 100% | `Trait Law_Unto_Himself > 0 and DistanceCapital < 150 and not IsFactionLeader and not IsFactionHeir` |

</details>

---

### Grain Patron

Appears on family members — generals, governors, leaders · never on 21 of the cultures.

**Effects:** +1 Local Popularity

> This man has taken a personal interest in the grain supply of the settlements under his care, ensuring that granaries are kept full and prices within reach of ordinary citizens. It is not a matter of policy for him so much as reputation, for the people remember who fed them, and who did not.

<details>
<summary>Cultures that never receive it (21)</summary>

[Gallic](/Tarnholm/ris-wiki/wiki/cultures-barbarian) · [Germanic](/Tarnholm/ris-wiki/wiki/cultures-germanic) · [Dacian](/Tarnholm/ris-wiki/wiki/cultures-dacian) · [Celtiberian](/Tarnholm/ris-wiki/wiki/cultures-celtiberian) · [Brittonic](/Tarnholm/ris-wiki/wiki/cultures-brittonic) · [Thracian](/Tarnholm/ris-wiki/wiki/cultures-thracian) · [Greek](/Tarnholm/ris-wiki/wiki/cultures-greek) · [Caucasian](/Tarnholm/ris-wiki/wiki/cultures-eastern) · [Anatolian](/Tarnholm/ris-wiki/wiki/cultures-anatolian) · [Iranian](/Tarnholm/ris-wiki/wiki/cultures-iranian) · [Arab](/Tarnholm/ris-wiki/wiki/cultures-arab) · [Indian](/Tarnholm/ris-wiki/wiki/cultures-indian) · [Egyptian](/Tarnholm/ris-wiki/wiki/cultures-egyptian) · [Ethiopian](/Tarnholm/ris-wiki/wiki/cultures-ethiopian) · [Phoenician](/Tarnholm/ris-wiki/wiki/cultures-carthaginian) · [Libyan](/Tarnholm/ris-wiki/wiki/cultures-libyan) · [Scythian](/Tarnholm/ris-wiki/wiki/cultures-scythian) · [Western Hellenistic](/Tarnholm/ris-wiki/wiki/cultures-w_hellenistic) · [Eastern Hellenistic](/Tarnholm/ris-wiki/wiki/cultures-e_hellenistic) · [Iberian](/Tarnholm/ris-wiki/wiki/cultures-iberian) · [Illyrian](/Tarnholm/ris-wiki/wiki/cultures-illyrian)

</details>

<details>
<summary>How it is gained — 1 trigger, when a building completes in the governed city</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| when a building completes in the governed city | +1 | 50% | `SettlementBuildingFinished = grain_supply and ( FactionType romans_julii or FactionType roman_rebels_1 or FactionType roman_rebels_2 )` |

</details>

---

### Grandfather Conquered Carthage

Appears on family members — generals, governors, leaders.

**Effects:** +1 Influence

> His grandfather conquered Carthage, a deed so great it's still remembered. The soldiers who fought in that battle are now old or dead. The people who cheered and saw the spoils obtained from it have been replaced by men who only heard of it as children. What remains is a name, still recognised, still capable of opening certain doors, but a fame that decreases with each generation.

<details>
<summary>How it is gained — 1 trigger, on coming of age</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| on coming of age | +1 | 100% | `FatherTrait Carthage_Conqueror_Son = 1 and Trait Carth_Conqueror_Grandchild < 1` |

</details>

---

### Grandfather Conquered Messana

Appears on family members — generals, governors, leaders.

**Effects:** +1 Influence · grants the epithet _Messalla_

> His grandfather conquered Messana and established the Roman armies out of Sicily for the first time in history, a deed so great it's still remembered today. The soldiers who fought in that battle are now old or dead. The people who cheered and saw the spoils obtained from it have been replaced by men who only heard of it as children. What remains is a name, still recognised, still capable of opening certain doors, but that fame decreases with each passing generation.

<details>
<summary>How it is gained — 1 trigger, on coming of age</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| on coming of age | +1 | 100% | `FatherTrait Messana_Conqueror_Son = 1 and Trait Messana_Conqueror_Grandchild < 1` |

</details>

---

### Grandfather Conquered Rome

Appears on family members — generals, governors, leaders.

**Effects:** +1 Influence

> His grandfather conquered Rome and liberated Italy, a deed so great it's still remembered. The soldiers who fought in that battle are now old or dead. The people who cheered and saw the spoils obtained from it have been replaced by men who only heard of it as children. What remains is a name, still recognised, still capable of opening certain doors, but a fame that decreases with each generation.

<details>
<summary>How it is gained — 1 trigger, on coming of age</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| on coming of age | +1 | 100% | `FatherTrait Rome_Conqueror_Son = 1 and Trait Rome_Conqueror_Grandchild < 1` |

</details>

---

### Grandfather Conquered Syrakousai

Appears on family members — generals, governors, leaders.

**Effects:** +1 Influence

> This man's grandfather conquered Syrakousai and secured all of Sicily, a deed so great it's still remembered today. The soldiers who fought in that battle are now old or dead. The people who cheered and saw the spoils obtained from it have been replaced by men who only heard of it as children. What remains is a name, still recognised, still capable of opening certain doors, but that fame decreases with each passing generation.

<details>
<summary>How it is gained — 1 trigger, on coming of age</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| on coming of age | +1 | 100% | `FatherTrait Syracuse_Conqueror_Son = 1 and Trait Syracuse_Conqueror_Grandchild < 1` |

</details>

---

### Granted Ovation

Appears on family members — generals, governors, leaders · never on 21 of the cultures.

**Effects:** no stat effects

> The Senate, in their wisdom, deemed this man victory worthy of honour, though not of the full triumph reserved for our greatest conquests. He has been granted an Ovation, a lesser triumph, usually for victory against inferior opponents such as slaves or rebels, but it can also be given to generals who are denied Triumph, and must now make his way to Rome.

<details>
<summary>Cultures that never receive it (21)</summary>

[Gallic](/Tarnholm/ris-wiki/wiki/cultures-barbarian) · [Germanic](/Tarnholm/ris-wiki/wiki/cultures-germanic) · [Dacian](/Tarnholm/ris-wiki/wiki/cultures-dacian) · [Celtiberian](/Tarnholm/ris-wiki/wiki/cultures-celtiberian) · [Brittonic](/Tarnholm/ris-wiki/wiki/cultures-brittonic) · [Thracian](/Tarnholm/ris-wiki/wiki/cultures-thracian) · [Scythian](/Tarnholm/ris-wiki/wiki/cultures-scythian) · [Greek](/Tarnholm/ris-wiki/wiki/cultures-greek) · [Egyptian](/Tarnholm/ris-wiki/wiki/cultures-egyptian) · [Ethiopian](/Tarnholm/ris-wiki/wiki/cultures-ethiopian) · [Phoenician](/Tarnholm/ris-wiki/wiki/cultures-carthaginian) · [Libyan](/Tarnholm/ris-wiki/wiki/cultures-libyan) · [Caucasian](/Tarnholm/ris-wiki/wiki/cultures-eastern) · [Anatolian](/Tarnholm/ris-wiki/wiki/cultures-anatolian) · [Iranian](/Tarnholm/ris-wiki/wiki/cultures-iranian) · [Arab](/Tarnholm/ris-wiki/wiki/cultures-arab) · [Indian](/Tarnholm/ris-wiki/wiki/cultures-indian) · [Western Hellenistic](/Tarnholm/ris-wiki/wiki/cultures-w_hellenistic) · [Eastern Hellenistic](/Tarnholm/ris-wiki/wiki/cultures-e_hellenistic) · [Iberian](/Tarnholm/ris-wiki/wiki/cultures-iberian) · [Illyrian](/Tarnholm/ris-wiki/wiki/cultures-illyrian)

</details>

<details>
<summary>How it is gained — 5 triggers, on capturing a settlement, at the end of the character's turn, ending a turn in a settlement, character selected (2 remove points)</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| on capturing a settlement | +1 | 25% | `Trait TurnsAlive > 2 and ( FactionType romans_julii or FactionType roman_rebels_1 or FactionType roman_rebels_2 ) and Trait Granted_Ovation < 1 and Trait Ovation < 3 and Trait Senatorial_Suspicion < 3 and TargetFactionTy…` |
| at the end of the character's turn | +2 | 15% | `Trait Imperator_Triumph = 1 and Attribute Influence < 5 and Trait Granted_Ovation < 1 and Trait Ovation < 3` |
| at the end of the character's turn | +1 | 100% | `Trait Imperator_Triumph = 1 and Trait VictorRomanVirtue > 1 and RandomPercent < 20` |
| ending a turn in a settlement | loses1 | 100% | `SettlementName Rome and Trait Granted_Ovation = 1 and Trait Ovation < 3` |
| character selected | loses1 | 100% | `Trait Granted_Ovation = 1 and DistanceCapital < 3 and Trait Ovation < 3` |

</details>

---

### Greco-Bactrian Culture

Appears on every character, agents included · pulls against [Dorian Culture](/Tarnholm/ris-wiki/wiki/traits-d#dorian-culture), [Ionian Culture](/Tarnholm/ris-wiki/wiki/traits-i#ionian-culture), [Arcadian Culture](/Tarnholm/ris-wiki/wiki/traits-a#arcadian-culture), [Aeolian Culture](/Tarnholm/ris-wiki/wiki/traits-a#aeolian-culture), [Northwest Greek Culture](/Tarnholm/ris-wiki/wiki/traits-n#northwest-greek-culture), [Epirote Culture](/Tarnholm/ris-wiki/wiki/traits-e#epirote-culture), [Indo-Greek Culture](/Tarnholm/ris-wiki/wiki/traits-i#indo-greek-culture), [Makedonian Culture](/Tarnholm/ris-wiki/wiki/traits-m#makedonian-culture), [Bosporan Culture](/Tarnholm/ris-wiki/wiki/traits-b#bosporan-culture), [Cypriot Greek Culture](/Tarnholm/ris-wiki/wiki/traits-c#cypriot-greek-culture), [Pamphylian Greek Culture](/Tarnholm/ris-wiki/wiki/traits-p#pamphylian-greek-culture), [Italic Culture](/Tarnholm/ris-wiki/wiki/traits-i#italic-culture), [Egyptian Culture](/Tarnholm/ris-wiki/wiki/traits-e#egyptian-culture), [Anatolian Culture](/Tarnholm/ris-wiki/wiki/traits-a#anatolian-culture), [Mesopotamian Culture](/Tarnholm/ris-wiki/wiki/traits-m#mesopotamian-culture), [Germanic Culture](/Tarnholm/ris-wiki/wiki/traits-g#germanic-culture), [Celtic Culture](/Tarnholm/ris-wiki/wiki/traits-c#celtic-culture), [Iberian Culture](/Tarnholm/ris-wiki/wiki/traits-i#iberian-culture), [Scythian Culture](/Tarnholm/ris-wiki/wiki/traits-s#scythian-culture), [Thracian Culture](/Tarnholm/ris-wiki/wiki/traits-t#thracian-culture), [Illyrian Culture](/Tarnholm/ris-wiki/wiki/traits-i#illyrian-culture), [Phoenician Culture](/Tarnholm/ris-wiki/wiki/traits-p#phoenician-culture), [Libyan Culture](/Tarnholm/ris-wiki/wiki/traits-l#libyan-culture), [Indian](/Tarnholm/ris-wiki/wiki/traits-i#indian), [Iranian Culture](/Tarnholm/ris-wiki/wiki/traits-i#iranian-culture), [Armenian Roots](/Tarnholm/ris-wiki/wiki/traits-a#armenian-roots), [Arab Roots](/Tarnholm/ris-wiki/wiki/traits-a#arab-roots), [Judaean Roots](/Tarnholm/ris-wiki/wiki/traits-j#judaean-roots), [Ethiopian Roots](/Tarnholm/ris-wiki/wiki/traits-e#ethiopian-roots), [Baltic Roots](/Tarnholm/ris-wiki/wiki/traits-b#baltic-roots), [Assyrian Roots](/Tarnholm/ris-wiki/wiki/traits-a#assyrian-roots), [Caucasian Roots](/Tarnholm/ris-wiki/wiki/traits-c#caucasian-roots), [Mysian Culture](/Tarnholm/ris-wiki/wiki/traits-m#mysian-culture), [Lydian Culture](/Tarnholm/ris-wiki/wiki/traits-l#lydian-culture), [Carian Culture](/Tarnholm/ris-wiki/wiki/traits-c#carian-culture), [Lycian Culture](/Tarnholm/ris-wiki/wiki/traits-l#lycian-culture), [Pamphylian Culture](/Tarnholm/ris-wiki/wiki/traits-p#pamphylian-culture), [Pisidian Culture](/Tarnholm/ris-wiki/wiki/traits-p#pisidian-culture), [Phrygian Culture](/Tarnholm/ris-wiki/wiki/traits-p#phrygian-culture), [Paphlagonian Culture](/Tarnholm/ris-wiki/wiki/traits-p#paphlagonian-culture), [Lycaonian Culture](/Tarnholm/ris-wiki/wiki/traits-l#lycaonian-culture), [Isaurian Culture](/Tarnholm/ris-wiki/wiki/traits-i#isaurian-culture), [Cilician](/Tarnholm/ris-wiki/wiki/traits-c#cilician), [Cappadocian Culture](/Tarnholm/ris-wiki/wiki/traits-c#cappadocian-culture), [Bithynian Culture](/Tarnholm/ris-wiki/wiki/traits-b#bithynian-culture), [Paeonian Culture](/Tarnholm/ris-wiki/wiki/traits-p#paeonian-culture), [Triballian Culture](/Tarnholm/ris-wiki/wiki/traits-t#triballian-culture), [Venetic Roots](/Tarnholm/ris-wiki/wiki/traits-v#venetic-roots), [Delmato-Pannonian Roots](/Tarnholm/ris-wiki/wiki/traits-d#delmato-pannonian-roots), [Dardanian Roots](/Tarnholm/ris-wiki/wiki/traits-d#dardanian-roots), [Liburnian Roots](/Tarnholm/ris-wiki/wiki/traits-l#liburnian-roots) · sons inherit it 1% of the time.

**Effects:** +1 [Greco-Bactrian](/Tarnholm/ris-wiki/wiki/religions-greco_bactrian) belief

> This man is Greco-Bactrian, from the farthest reaches of Greek culture, where they mix philosophy with the art of surviving in deserts. He can navigate the Silk Road with ease, though he’ll remind you of Alexander the Great at least twice before lunch.

<details>
<summary>How it is gained — 24 triggers, agent created, when offered for adoption, lesser general offered for adoption, when offered for marriage</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| agent created | +1 | 100% | `AgentType = diplomat and Trait ReligionAssigned < 1 and FactionType bactria` |
| agent created | +1 | 100% | `AgentType = assassin and Trait ReligionAssigned < 1 and FactionType bactria` |
| agent created | +1 | 100% | `AgentType = spy and Trait ReligionAssigned < 1 and FactionType bactria` |
| when offered for adoption | +1 | 90% | `FactionLeaderTrait BeingGrecoBactrian > 0 and FactionType bactria` |
| when offered for adoption | +1 | 25% | `FactionLeaderTrait BeingGrecoBactrian > 0 and FactionType bactria` |
| when offered for adoption | +1 | 15% | `FactionLeaderTrait BeingIndian > 0 and FactionType bactria` |
| when offered for adoption | +1 | 10% | `FactionLeaderTrait BeingIranian > 0 and FactionType bactria` |
| when offered for adoption | +1 | 5% | `FactionLeaderTrait BeingScythian > 0 and FactionType bactria` |
| when offered for adoption | +1 | 60% | `not FactionLeaderTrait BeingGrecoBactrian > 0 and not FactionLeaderTrait BeingIndian > 0 and not FactionLeaderTrait BeingIranian > 0 and not FactionLeaderTrait BeingScythian > 0 and FactionType bactria` |
| when offered for adoption | +1 | 100% | `FactionLeaderTrait BeingGrecoBactrian > 0 and Trait BeingGrecoBactrian < 1 and Trait BeingIndian < 1 and Trait BeingIranian < 1 and Trait BeingScythian < 1 and FactionType bactria` |
| lesser general offered for adoption | +1 | 40% | `FactionLeaderTrait BeingGrecoBactrian > 0 and FactionType bactria` |
| lesser general offered for adoption | +1 | 20% | `FactionLeaderTrait BeingIndian > 0 and FactionType bactria` |
| lesser general offered for adoption | +1 | 10% | `FactionLeaderTrait BeingIranian > 0 and FactionType bactria` |
| lesser general offered for adoption | +1 | 10% | `FactionLeaderTrait BeingScythian > 0 and FactionType bactria` |
| lesser general offered for adoption | +1 | 30% | `not FactionLeaderTrait BeingGrecoBactrian > 0 and not FactionLeaderTrait BeingIndian > 0 and not FactionLeaderTrait BeingIranian > 0 and not FactionLeaderTrait BeingScythian > 0 and FactionType bactria` |
| lesser general offered for adoption | +1 | 100% | `FactionLeaderTrait BeingGrecoBactrian > 0 and Trait BeingGrecoBactrian < 1 and Trait BeingIndian < 1 and Trait BeingIranian < 1 and Trait BeingScythian < 1 and FactionType bactria` |
| when offered for marriage | +1 | 50% | `FactionLeaderTrait BeingGrecoBactrian > 0 and FactionType bactria` |
| when offered for marriage | +1 | 10% | `FactionLeaderTrait BeingIndian > 0 and FactionType bactria` |
| when offered for marriage | +1 | 20% | `FactionLeaderTrait BeingIranian > 0 and FactionType bactria` |
| when offered for marriage | +1 | 10% | `FactionLeaderTrait BeingScythian > 0 and FactionType bactria` |
| when offered for marriage | +1 | 30% | `FactionType bactria and not FactionLeaderTrait BeingGrecoBactrian > 0 and not FactionLeaderTrait BeingIndian > 0 and not FactionLeaderTrait BeingIranian > 0 and not FactionLeaderTrait BeingScythian > 0` |
| when offered for marriage | +1 | 100% | `FactionType bactria and FactionLeaderTrait BeingGrecoBactrian > 0 and Trait BeingGrecoBactrian < 1 and Trait BeingIndian < 1 and Trait BeingIranian < 1 and Trait BeingScythian < 1` |
| on coming of age | +1 | 100% | `FactionType bactria and Trait BeingIranian < 1` |
| at the start of the character's turn | +1 | 100% | `FactionType bactria and Trait ReligionAssigned < 1` |

</details>

---

### Green

Appears on family members — generals, governors, leaders · **6** levels · cannot fall back below level 6.

| Level | At points | Effects |
|---|---:|---|
| **Green** | 1 | -1 Troop Morale, -2 Line of Sight |
| **Blooded** | 2 | -1 Line of Sight |
| **Hardened** | 3 | +1 Bodyguard Valour |
| **Veteran** | 15 | +2 Bodyguard Valour, +1 Movement Points, +2 Battle Surgery |
| **Old Veteran** | 30 | +1 Command, +3 Bodyguard Valour, +2 Movement Points, +4 Battle Surgery |
| **Seen The Elephant** | 50 | +2 Command, +1 Influence, +4 Bodyguard Valour, +3 Movement Points, +6 Battle Surgery |

<details>
<summary>What the game says at each level</summary>

**Green** — This commander is as green as a spring leaf, having never led an army into battle. He approaches the battlefield with the kind of nervous excitement one feels before jumping into a cold river, hoping for the best, but secretly fearing it might be his undoing.

**Blooded** — This General has commanded an army for the first time, leading the troops in battle or in raiding enemy territory, thus having his first taste of command and is now familiar with giving orders, but is still lacking the experience to lead his troops with confidence.

**Hardened** — Having commanded in several battles, this man is well-accustomed to war and has gained enough knowledge to understand the nature of war. He has seen the dead left in the battlefield and heard the wounded speak of the fearful tale of sacrifice.

**Veteran** — Having led his men through more battles than he can count, this general has seen it all. He knows the price of victories and the cries of the dying no longer haunt him; they’re just another sound on the battlefield. His soldiers follow him without question, confident that if anyone can lead them to victory, it’s their commander.

**Old Veteran** — This General life experience is so strongly connected to the conduct of war in general that nothing else seems fit for him. For war is a violent teacher and he is a devoted student. \nWith over thirty battles behind him, his men trust him completely, after all, if he hasn’t gotten them killed by now, he’s probably doing something right.

**Seen The Elephant** — This man has been fighting his whole life. Having commanded in so many battles, he already lost the count of how many. He has seen it all, marched in arid landscapes, rough river crossings, experienced boredom in camp, fatigue, privations, sickness, and the fury of military combat. \nWith over fifty battles behind him, he knows that war is only sweet to those who haven't experienced it and only the dead see the end of it.


</details>

Retinue whose arrival is tied to this trait: [Celtiberian Horse](/Tarnholm/ris-wiki/wiki/ancillaries-c#celtiberian-horse), [Former Makedonian Soldier](/Tarnholm/ris-wiki/wiki/ancillaries-f#former-makedonian-soldier), [Horse Breeder](/Tarnholm/ris-wiki/wiki/ancillaries-h#horse-breeder), [Hypaspist](/Tarnholm/ris-wiki/wiki/ancillaries-h#hypaspist), [Hypaspist](/Tarnholm/ris-wiki/wiki/ancillaries-h#hypaspist-hypaspist2), [Master of Arms](/Tarnholm/ris-wiki/wiki/ancillaries-m#master-of-arms), [Old Battle Companion](/Tarnholm/ris-wiki/wiki/ancillaries-o#old-battle-companion), [Sacred Band Captain](/Tarnholm/ris-wiki/wiki/ancillaries-s#sacred-band-captain), [Styrax Javelin Maker](/Tarnholm/ris-wiki/wiki/ancillaries-s#styrax-javelin-maker), [Veteran Centurion](/Tarnholm/ris-wiki/wiki/ancillaries-v#veteran-centurion), [Veteran Legionary](/Tarnholm/ris-wiki/wiki/ancillaries-v#veteran-legionary), [Veteran of the Phalanx](/Tarnholm/ris-wiki/wiki/ancillaries-v#veteran-of-the-phalanx), and 2 more.

<details>
<summary>How it is gained — 17 triggers, character selected, at the end of the character's turn, when offered for adoption, when offered for marriage</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| character selected | +1 | 100% | `Trait GeneralExperience < 1 and IsGeneral` |
| at the end of the character's turn | +1 | 30% | `not CharacterIsLocal and IsGeneral and InEnemyLands and RandomPercent < 50` |
| when offered for adoption | +1 | 100% | always |
| when offered for adoption | +1 | 25% | always |
| when offered for adoption | +2 | 20% | always |
| when offered for adoption | +4 | 5% | always |
| when offered for adoption | +4 | 5% | always |
| when offered for marriage | +1 | 100% | always |
| when offered for marriage | +2 | 25% | always |
| when offered for marriage | +3 | 15% | always |
| when offered for marriage | +5 | 5% | always |
| after a battle | +1 | 100% | `IsGeneral and Trait GeneralExperience < 6` |
| at the end of the character's turn | +1 | 100% | `IsGeneral and Trait GeneralExperience < 1` |
| general devastates tile | +1 | 100% | `IsGeneral and Trait GeneralExperience < 2` |
| on coming of age | +1 | 100% | always |
| when offered for adoption | +1 | 100% | always |
| lesser general offered for adoption | +2 | 100% | always |

</details>

---

### Grower

Appears on family members — generals, governors, leaders · **3** levels · pulls against [Bad Farmer](/Tarnholm/ris-wiki/wiki/traits-b#bad-farmer) · cannot fall back below level 3.

| Level | At points | Effects |
|---|---:|---|
| **Grower** | 1 | +1 Farming |
| **Good Farmer** | 4 | +2 Farming |
| **Agriculturalist** | 8 | +3 Farming, -1 Influence |

<details>
<summary>What the game says at each level</summary>

**Grower** — This man has a fondness for the simple life of a gentleman farmer, and some good understanding of what to plant as well as when to harvest it.

**Good Farmer** — This man takes an active interest in farming and rural matters. He has a good understanding of what he needs to do when it comes to growing, harvesting, and selling his crop as well as producing feed for his livestock.

**Agriculturalist** — This man spends many hours happily engaged in matters to do with farming, even at cost to his other duties like politics.


</details>

Retinue whose arrival is tied to this trait: [Agricultural Expert](/Tarnholm/ris-wiki/wiki/ancillaries-a#agricultural-expert), [Agriculture Treatise](/Tarnholm/ris-wiki/wiki/ancillaries-a#agriculture-treatise), [Cassius Dionysius of Utica](/Tarnholm/ris-wiki/wiki/ancillaries-c#cassius-dionysius-of-utica), [Diophanes of Nicaea](/Tarnholm/ris-wiki/wiki/ancillaries-d#diophanes-of-nicaea), [Mago, The Father of Agriculture](/Tarnholm/ris-wiki/wiki/ancillaries-m#mago-the-father-of-agriculture), [Mago's Agricultural Treatise](/Tarnholm/ris-wiki/wiki/ancillaries-m#mago-s-agricultural-treatise), [Olive Grower](/Tarnholm/ris-wiki/wiki/ancillaries-o#olive-grower), [Priest of Ameretat](/Tarnholm/ris-wiki/wiki/ancillaries-priesthoods#the-priesthoods), [Priest of Ara Geghetsik](/Tarnholm/ris-wiki/wiki/ancillaries-priesthoods#the-priesthoods), [Priest of Argimpasa](/Tarnholm/ris-wiki/wiki/ancillaries-priesthoods#the-priesthoods), [Priest of Cybele](/Tarnholm/ris-wiki/wiki/ancillaries-priesthoods#the-priesthoods), [Priest of Rosmerta](/Tarnholm/ris-wiki/wiki/ancillaries-priesthoods#the-priesthoods), and 7 more.

<details>
<summary>How it is gained — 21 triggers, on coming of age, when offered for marriage, when offered for adoption, lesser general offered for adoption</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| on coming of age | +1 | 4% | `Trait NaturalIntelligence > 2 and Trait NaturalCharisma > 2 and Trait NaturalEnergy > 2` |
| when offered for marriage | +1 | 3% | `Trait NaturalIntelligence > 2 and Trait NaturalCharisma < 3 and Trait NaturalEnergy > 2` |
| when offered for marriage | +1 | 3% | `Trait NaturalIntelligence > 2 and Trait NaturalCharisma > 2 and Trait NaturalEnergy < 3` |
| when offered for marriage | +1 | 3% | `Trait NaturalIntelligence > 2 and Trait NaturalCharisma > 2 and Trait NaturalEnergy > 2` |
| when offered for adoption | +1 | 8% | `Trait NaturalIntelligence < 3 and Trait NaturalCharisma > 2 and Trait NaturalEnergy > 2` |
| when offered for adoption | +1 | 3% | `Trait NaturalIntelligence > 2 and Trait NaturalCharisma < 3 and Trait NaturalEnergy > 2` |
| when offered for adoption | +1 | 3% | `Trait NaturalIntelligence > 2 and Trait NaturalCharisma > 2 and Trait NaturalEnergy < 3` |
| when offered for adoption | +1 | 5% | `Trait NaturalIntelligence > 2 and Trait NaturalCharisma > 2 and Trait NaturalEnergy > 2` |
| lesser general offered for adoption | +2 | 5% | `Trait NaturalIntelligence < 3 and Trait NaturalCharisma > 2 and Trait NaturalEnergy > 2` |
| lesser general offered for adoption | +1 | 6% | `Trait NaturalIntelligence > 2 and Trait NaturalCharisma < 3 and Trait NaturalEnergy > 2` |
| lesser general offered for adoption | +1 | 3% | `Trait NaturalIntelligence > 2 and Trait NaturalCharisma > 2 and Trait NaturalEnergy > 2` |
| ending a turn in a settlement | +1 | 3% | `RemainingMPPercentage > 90 and SettlementBuildingExists >= sulphur_2` |
| on coming of age | +1 | 6% | always |
| ending a turn in a settlement | +1 | 1% | `Trait NaturalIntelligence > 2 and Trait NaturalEnergy > 2 and HasResource grain and Trait GoodFarmer < 3` |
| when a building completes in the governed city | +1 | 100% | `SettlementBuildingFinished >= irrigation_ditches and Trait GoodFarmer < 3` |
| when a building completes in the governed city | +1 | 100% | `SettlementBuildingFinished >= slash_and_burn and Trait GoodFarmer < 3` |
| when a building completes in the governed city | +1 | 100% | `SettlementBuildingFinished >= drainage_canals and Trait GoodFarmer < 3` |
| when a building completes in the governed city | +1 | 100% | `SettlementBuildingFinished >= land_clearance and Trait GoodFarmer < 3` |
| when a building completes in the governed city | +1 | 50% | `SettlementBuildingFinished >= olive_1` |
| when a building completes in the governed city | +1 | 50% | `SettlementBuildingFinished >= dates_1` |
| ending a turn in a settlement | +1 | 1% | `Trait BeingPhoenician > 0 and Trait GoodFarmer > 0 and Trait Carthaginian_Citizens > 0 and Trait NaturalIntelligence > 3` |

</details>

---

### Guardian of Taras

Appears on family members — generals, governors, leaders.

**Effects:** +1 Command

> The banners of Epirus now proudly fly over the city of Taras. The Basileus has not come as a conqueror, but as a liberator, a shield to the Hellenes of Magna Graecia against the Romans. His presence brings stability, order, and hope to its people. With the city secure, he is hailed as a guardian of Hellenic civilization in a land threatened by barbarians. Some hope he remains only as a guardian and not as a Tyrant…

<details>
<summary>How it is gained — 2 triggers, at the start of the character's turn, on becoming faction leader</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| at the start of the character's turn | +2 | 100% | `FactionType epirus and Trait Taras_Protector < 1 and IsFactionLeader and I_SettlementOwner Tarentum = epirus` |
| on becoming faction leader | +1 | 100% | `FactionType epirus and Trait Taras_Protector < 1 and I_SettlementOwner Tarentum = epirus` |

</details>

---

### Gyenian

Appears on every character, agents included · sons inherit it 1% of the time · never on 17 of the cultures.

**Effects:** no stat effects · grants the epithet _of Gyenos_

> This man is from Gyenos, an obscure town on the east coast of the Pontos Euxeinos, the "friendly Sea".

<details>
<summary>Cultures that never receive it (17)</summary>

[Gallic](/Tarnholm/ris-wiki/wiki/cultures-barbarian) · [Germanic](/Tarnholm/ris-wiki/wiki/cultures-germanic) · [Dacian](/Tarnholm/ris-wiki/wiki/cultures-dacian) · [Celtiberian](/Tarnholm/ris-wiki/wiki/cultures-celtiberian) · [Brittonic](/Tarnholm/ris-wiki/wiki/cultures-brittonic) · [Thracian](/Tarnholm/ris-wiki/wiki/cultures-thracian) · [Scythian](/Tarnholm/ris-wiki/wiki/cultures-scythian) · [Roman](/Tarnholm/ris-wiki/wiki/cultures-roman) · [Egyptian](/Tarnholm/ris-wiki/wiki/cultures-egyptian) · [Ethiopian](/Tarnholm/ris-wiki/wiki/cultures-ethiopian) · [Phoenician](/Tarnholm/ris-wiki/wiki/cultures-carthaginian) · [Libyan](/Tarnholm/ris-wiki/wiki/cultures-libyan) · [Caucasian](/Tarnholm/ris-wiki/wiki/cultures-eastern) · [Anatolian](/Tarnholm/ris-wiki/wiki/cultures-anatolian) · [Iranian](/Tarnholm/ris-wiki/wiki/cultures-iranian) · [Arab](/Tarnholm/ris-wiki/wiki/cultures-arab) · [Indian](/Tarnholm/ris-wiki/wiki/cultures-indian)

</details>

<details>
<summary>How it is gained — 12 triggers, when offered for marriage, when offered for adoption, lesser general offered for adoption</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| when offered for marriage | +1 | 100% | `FactionType athens and Trait GreekCityAssigned < 1 and I_SettlementOwner Selymbria = athens and RandomPercent < 3` |
| when offered for adoption | +1 | 100% | `FactionType athens and Trait GreekCityAssigned < 1 and I_SettlementOwner Selymbria = athens and RandomPercent < 3` |
| lesser general offered for adoption | +1 | 100% | `FactionType athens and Trait GreekCityAssigned < 1 and I_SettlementOwner Selymbria = athens and RandomPercent < 3` |
| when offered for marriage | +1 | 100% | `FactionType seleucid and Trait GreekCityAssigned < 1 and I_SettlementOwner Phasis = seleucid and RandomPercent < 3` |
| when offered for adoption | +1 | 100% | `FactionType seleucid and Trait GreekCityAssigned < 1 and I_SettlementOwner Phasis = seleucid and RandomPercent < 3` |
| lesser general offered for adoption | +1 | 100% | `FactionType seleucid and Trait GreekCityAssigned < 1 and I_SettlementOwner Phasis = seleucid and RandomPercent < 3` |
| when offered for marriage | +1 | 100% | `FactionType ptolemaic and Trait GreekCityAssigned < 1 and I_SettlementOwner Phasis = ptolemaic and RandomPercent < 3` |
| when offered for adoption | +1 | 100% | `FactionType ptolemaic and Trait GreekCityAssigned < 1 and I_SettlementOwner Phasis = ptolemaic and RandomPercent < 3` |
| lesser general offered for adoption | +1 | 100% | `FactionType ptolemaic and Trait GreekCityAssigned < 1 and I_SettlementOwner Phasis = ptolemaic and RandomPercent < 3` |
| when offered for marriage | +1 | 100% | `FactionType antigonid and Trait GreekCityAssigned < 1 and I_SettlementOwner Phasis = antigonid and RandomPercent < 3` |
| when offered for adoption | +1 | 100% | `FactionType antigonid and Trait GreekCityAssigned < 1 and I_SettlementOwner Phasis = antigonid and RandomPercent < 3` |
| lesser general offered for adoption | +1 | 100% | `FactionType antigonid and Trait GreekCityAssigned < 1 and I_SettlementOwner Phasis = antigonid and RandomPercent < 3` |

</details>

---

### Gymnasiarches

Appears on family members — generals, governors, leaders · at most **40** characters may hold it · never on 16 of the cultures.

**Effects:** -1 Unrest

> Leader of Gymnasium: Honorary position involved with organizing and running the city’s gymnasia and palestrai. It keeps its citizens in fit shape, in times of peace, but it interferes with military training in times of war. Hence why Pyrrhos’ once given command of Taras and its army, shut down the City’s Gymnasia and Palestrai. It has been suggested, however, that this had more to do with keeping people out of crowded places, where conspiracies could form, rather than any actual interference from the Gymansia and Palestrai.\nThis man also has a "Veteran trainer" who is responsible for "Pezon taksies" (training infantry in marching) and for "Eutaksian" (proper battle arrangement of infantry men while excercising battle drills with mock weapons and their "thureoi" shields).

<details>
<summary>Cultures that never receive it (16)</summary>

[Gallic](/Tarnholm/ris-wiki/wiki/cultures-barbarian) · [Germanic](/Tarnholm/ris-wiki/wiki/cultures-germanic) · [Dacian](/Tarnholm/ris-wiki/wiki/cultures-dacian) · [Celtiberian](/Tarnholm/ris-wiki/wiki/cultures-celtiberian) · [Brittonic](/Tarnholm/ris-wiki/wiki/cultures-brittonic) · [Thracian](/Tarnholm/ris-wiki/wiki/cultures-thracian) · [Scythian](/Tarnholm/ris-wiki/wiki/cultures-scythian) · [Roman](/Tarnholm/ris-wiki/wiki/cultures-roman) · [Egyptian](/Tarnholm/ris-wiki/wiki/cultures-egyptian) · [Ethiopian](/Tarnholm/ris-wiki/wiki/cultures-ethiopian) · [Libyan](/Tarnholm/ris-wiki/wiki/cultures-libyan) · [Caucasian](/Tarnholm/ris-wiki/wiki/cultures-eastern) · [Anatolian](/Tarnholm/ris-wiki/wiki/cultures-anatolian) · [Iranian](/Tarnholm/ris-wiki/wiki/cultures-iranian) · [Arab](/Tarnholm/ris-wiki/wiki/cultures-arab) · [Indian](/Tarnholm/ris-wiki/wiki/cultures-indian)

</details>

<details>
<summary>How it is gained — 1 trigger, ending a turn in a settlement</summary>

| When | Points | Chance | Conditions |
|---|---|---:|---|
| ending a turn in a settlement | +1 | 2% | `Attribute Management >= 3 and Trait Gymnasiarches = 0 and SettlementBuildingExists = academy and SettlementBuildingExists = stone_amphitheatre and Trait NaturalEnergy > 3` |

</details>

<!-- TEAM-NOTES -- everything below this line is kept when the wiki is re-imported -->
