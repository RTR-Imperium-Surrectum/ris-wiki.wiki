# Retinue — E

[← all retinue](/Tarnholm/ris-wiki/wiki/ancillaries) · [all traits](/Tarnholm/ris-wiki/wiki/traits) · [wiki index](/Tarnholm/ris-wiki/wiki/README)

**42** retinue members whose name begins with **E**.
[A](/Tarnholm/ris-wiki/wiki/ancillaries-a) · [B](/Tarnholm/ris-wiki/wiki/ancillaries-b) · [C](/Tarnholm/ris-wiki/wiki/ancillaries-c) · [D](/Tarnholm/ris-wiki/wiki/ancillaries-d) · **E** · [F](/Tarnholm/ris-wiki/wiki/ancillaries-f) · [G](/Tarnholm/ris-wiki/wiki/ancillaries-g) · [H](/Tarnholm/ris-wiki/wiki/ancillaries-h) · [I](/Tarnholm/ris-wiki/wiki/ancillaries-i) · [J](/Tarnholm/ris-wiki/wiki/ancillaries-j) · [K](/Tarnholm/ris-wiki/wiki/ancillaries-k) · [L](/Tarnholm/ris-wiki/wiki/ancillaries-l) · [M](/Tarnholm/ris-wiki/wiki/ancillaries-m) · [N](/Tarnholm/ris-wiki/wiki/ancillaries-n) · [O](/Tarnholm/ris-wiki/wiki/ancillaries-o) · [P](/Tarnholm/ris-wiki/wiki/ancillaries-p) · [Q](/Tarnholm/ris-wiki/wiki/ancillaries-q) · [R](/Tarnholm/ris-wiki/wiki/ancillaries-r) · [S](/Tarnholm/ris-wiki/wiki/ancillaries-s) · [T](/Tarnholm/ris-wiki/wiki/ancillaries-t) · [U](/Tarnholm/ris-wiki/wiki/ancillaries-u) · [V](/Tarnholm/ris-wiki/wiki/ancillaries-v) · [W](/Tarnholm/ris-wiki/wiki/ancillaries-w) · [X](/Tarnholm/ris-wiki/wiki/ancillaries-x) · [Y](/Tarnholm/ris-wiki/wiki/ancillaries-y) · [Z](/Tarnholm/ris-wiki/wiki/ancillaries-z)

### Easterner Slave

<img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/ancillary-icons/slave_ancillary.png" alt="" width="44" style="float:right;margin:0 0 .3rem .6rem;border-radius:4px">never alongside [Easterner Turncoat](/Tarnholm/ris-wiki/wiki/ancillaries-e#easterner-turncoat) · never for 5 of the cultures.

**Effects:** +1 Combat vs Caucasian

> "Just a little something I brought back from the East after enslaving their cities".

<details>
<summary>Cultures that never receive it (5)</summary>

[Caucasian](/Tarnholm/ris-wiki/wiki/cultures-eastern) · [Anatolian](/Tarnholm/ris-wiki/wiki/cultures-anatolian) · [Iranian](/Tarnholm/ris-wiki/wiki/cultures-iranian) · [Arab](/Tarnholm/ris-wiki/wiki/cultures-arab) · [Indian](/Tarnholm/ris-wiki/wiki/cultures-indian)

</details>

<details>
<summary>How it is gained — 1 trigger, enslave population</summary>

| When | Chance | Conditions |
|---|---:|---|
| enslave population | 10% | `( TargetFactionCultureType eastern or TargetFactionCultureType anatolian or TargetFactionCultureType iranian ) and not IsFromFaction fgroup_eastern` |

</details>

---

### Easterner Turncoat

<img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/ancillary-icons/easterner_ancillary.png" alt="" width="44" style="float:right;margin:0 0 .3rem .6rem;border-radius:4px">never for 5 of the cultures.

**Effects:** +1 Combat vs Caucasian

> He once swore undying loyalty to the eastern kings, but now? A few gold coins and suddenly he’s forgotten all about those old agreements.

<details>
<summary>Cultures that never receive it (5)</summary>

[Caucasian](/Tarnholm/ris-wiki/wiki/cultures-eastern) · [Anatolian](/Tarnholm/ris-wiki/wiki/cultures-anatolian) · [Iranian](/Tarnholm/ris-wiki/wiki/cultures-iranian) · [Arab](/Tarnholm/ris-wiki/wiki/cultures-arab) · [Indian](/Tarnholm/ris-wiki/wiki/cultures-indian)

</details>

<details>
<summary>How it is gained — 1 trigger, after a battle</summary>

| When | Chance | Conditions |
|---|---:|---|
| after a battle | 2% | `WonBattle and PercentageEnemyKilled >= 60 and ( GeneralFoughtCulture eastern or GeneralFoughtCulture anatolian or GeneralFoughtCulture iranian ) and Attribute Influence >= 4 and IsGeneral` |

</details>

---

### Edeco

<img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/ancillary-icons/barbarian_beardy_ancillary.png" alt="" width="44" style="float:right;margin:0 0 .3rem .6rem;border-radius:4px">**unique** — one in the world at a time · never alongside [Roman Turncoat](/Tarnholm/ris-wiki/wiki/ancillaries-r#roman-turncoat), [Roman Slave](/Tarnholm/ris-wiki/wiki/ancillaries-r#roman-slave) · never for 12 of the cultures.

**Effects:** -1 Combat vs Roman, +1 Combat vs Phoenician, +2 Training Units

> An Iberian tribal leader, and an enemy of Carthage. He was a close ally of Rome.

<details>
<summary>Cultures that never receive it (12)</summary>

[Greek](/Tarnholm/ris-wiki/wiki/cultures-greek) · [Western Hellenistic](/Tarnholm/ris-wiki/wiki/cultures-w_hellenistic) · [Eastern Hellenistic](/Tarnholm/ris-wiki/wiki/cultures-e_hellenistic) · [Caucasian](/Tarnholm/ris-wiki/wiki/cultures-eastern) · [Anatolian](/Tarnholm/ris-wiki/wiki/cultures-anatolian) · [Iranian](/Tarnholm/ris-wiki/wiki/cultures-iranian) · [Arab](/Tarnholm/ris-wiki/wiki/cultures-arab) · [Indian](/Tarnholm/ris-wiki/wiki/cultures-indian) · [Phoenician](/Tarnholm/ris-wiki/wiki/cultures-carthaginian) · [Libyan](/Tarnholm/ris-wiki/wiki/cultures-libyan) · [Egyptian](/Tarnholm/ris-wiki/wiki/cultures-egyptian) · [Ethiopian](/Tarnholm/ris-wiki/wiki/cultures-ethiopian)

</details>

<details>
<summary>How it is gained — 2 triggers, when a unit is trained in the governed city</summary>

| When | Chance | Conditions |
|---|---:|---|
| when a unit is trained in the governed city | 20% | `FactionType arevaci and IsGeneral and I_TurnNumber >=  80 and I_TurnNumber <=  160 and Attribute Influence > 5` |
| when a unit is trained in the governed city | 20% | `CultureType roman and HasResource aor_iberian and IsGeneral and I_TurnNumber >=  80 and I_TurnNumber <=  160 and Attribute Influence > 5` |

</details>

---

### Editor

<img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/ancillary-icons/architect.png" alt="" width="44" style="float:right;margin:0 0 .3rem .6rem;border-radius:4px">never for 19 of the cultures.

**Effects:** +1 Influence

> The skilled individual who can oversee the distribution of bread and organise circuses is not one to be lightly cast aside.

Acquisition is tied to the trait: [Gladiatorial Fan](/Tarnholm/ris-wiki/wiki/traits-g#gladiatorial-fan).

<details>
<summary>Cultures that never receive it (19)</summary>

[Gallic](/Tarnholm/ris-wiki/wiki/cultures-barbarian) · [Germanic](/Tarnholm/ris-wiki/wiki/cultures-germanic) · [Dacian](/Tarnholm/ris-wiki/wiki/cultures-dacian) · [Celtiberian](/Tarnholm/ris-wiki/wiki/cultures-celtiberian) · [Brittonic](/Tarnholm/ris-wiki/wiki/cultures-brittonic) · [Thracian](/Tarnholm/ris-wiki/wiki/cultures-thracian) · [Phoenician](/Tarnholm/ris-wiki/wiki/cultures-carthaginian) · [Libyan](/Tarnholm/ris-wiki/wiki/cultures-libyan) · [Caucasian](/Tarnholm/ris-wiki/wiki/cultures-eastern) · [Anatolian](/Tarnholm/ris-wiki/wiki/cultures-anatolian) · [Iranian](/Tarnholm/ris-wiki/wiki/cultures-iranian) · [Arab](/Tarnholm/ris-wiki/wiki/cultures-arab) · [Indian](/Tarnholm/ris-wiki/wiki/cultures-indian) · [Egyptian](/Tarnholm/ris-wiki/wiki/cultures-egyptian) · [Ethiopian](/Tarnholm/ris-wiki/wiki/cultures-ethiopian) · [Greek](/Tarnholm/ris-wiki/wiki/cultures-greek) · [Western Hellenistic](/Tarnholm/ris-wiki/wiki/cultures-w_hellenistic) · [Eastern Hellenistic](/Tarnholm/ris-wiki/wiki/cultures-e_hellenistic) · [Illyrian](/Tarnholm/ris-wiki/wiki/cultures-illyrian)

</details>

<details>
<summary>How it is gained — 1 trigger, on holding games</summary>

| When | Chance | Conditions |
|---|---:|---|
| on holding games | 1% | `EndedInSettlement and SettlementBuildingExists >= stone_amphitheatre and Trait GamesFanRomanVice >= 1` |

</details>

---

### Educated Slave

<img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/ancillary-icons/slave_ancillary.png" alt="" width="44" style="float:right;margin:0 0 .3rem .6rem;border-radius:4px">never alongside [Talented Slave](/Tarnholm/ris-wiki/wiki/ancillaries-t#talented-slave), [Debt Slave](/Tarnholm/ris-wiki/wiki/ancillaries-d#debt-slave) · never for 9 of the cultures.

**Effects:** +1 Management

> Since a freeman tutor's fee for children is very high, it is reasonable to enslave some educated slave to teach your child at home.

Acquisition is tied to the trait: [Ignorant](/Tarnholm/ris-wiki/wiki/traits-i#ignorant).

<details>
<summary>Cultures that never receive it (9)</summary>

[Gallic](/Tarnholm/ris-wiki/wiki/cultures-barbarian) · [Germanic](/Tarnholm/ris-wiki/wiki/cultures-germanic) · [Dacian](/Tarnholm/ris-wiki/wiki/cultures-dacian) · [Celtiberian](/Tarnholm/ris-wiki/wiki/cultures-celtiberian) · [Brittonic](/Tarnholm/ris-wiki/wiki/cultures-brittonic) · [Thracian](/Tarnholm/ris-wiki/wiki/cultures-thracian) · [Greek](/Tarnholm/ris-wiki/wiki/cultures-greek) · [Western Hellenistic](/Tarnholm/ris-wiki/wiki/cultures-w_hellenistic) · [Eastern Hellenistic](/Tarnholm/ris-wiki/wiki/cultures-e_hellenistic)

</details>

<details>
<summary>How it is gained — 1 trigger, enslave population</summary>

| When | Chance | Conditions |
|---|---:|---|
| enslave population | 2% | `SettlementBuildingExists >= academy and not Trait Ignorance >= 1` |

</details>

---

### Egyptian Slave

<img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/ancillary-icons/egyptian_ancillary.png" alt="" width="44" style="float:right;margin:0 0 .3rem .6rem;border-radius:4px">never alongside [Egyptian Turncoat](/Tarnholm/ris-wiki/wiki/ancillaries-e#egyptian-turncoat) · never for 1 of the cultures.

**Effects:** +1 Combat vs Egyptian, -1 Combat vs Free Peoples

> "Just a little something I brought back from Egypt after enslaving their cities".

Acquisition is tied to the trait: [Pillager](/Tarnholm/ris-wiki/wiki/traits-p#pillager).

<details>
<summary>Cultures that never receive it (1)</summary>

[Egyptian](/Tarnholm/ris-wiki/wiki/cultures-egyptian)

</details>

<details>
<summary>How it is gained — 1 trigger, enslave population</summary>

| When | Chance | Conditions |
|---|---:|---|
| enslave population | 5% | `TargetFactionCultureType egyptian and not CultureType egyptian and Trait Despoiler >= 1` |

</details>

---

### Egyptian Turncoat

<img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/ancillary-icons/egyptian_turncoat.png" alt="" width="44" style="float:right;margin:0 0 .3rem .6rem;border-radius:4px">never for 1 of the cultures.

**Effects:** +1 Combat vs Egyptian

> Once, this man stood before the pyramids and called the Nile his own. Now, for reasons we shan’t discuss (likely gold-related), he’s decided to make his fortune on the other side.

<details>
<summary>Cultures that never receive it (1)</summary>

[Egyptian](/Tarnholm/ris-wiki/wiki/cultures-egyptian)

</details>

<details>
<summary>How it is gained — 1 trigger, after a battle</summary>

| When | Chance | Conditions |
|---|---:|---|
| after a battle | 5% | `WonBattle and PercentageEnemyKilled >= 60 and GeneralFoughtFaction egypt and Attribute Influence >= 4 and IsGeneral` |

</details>

---

### Elder Senator

<img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/ancillary-icons/roman_official_ancillary.png" alt="" width="44" style="float:right;margin:0 0 .3rem .6rem;border-radius:4px">never alongside [Honest Man](/Tarnholm/ris-wiki/wiki/ancillaries-h#honest-man), [Wise Mentor](/Tarnholm/ris-wiki/wiki/ancillaries-w#wise-mentor) · never for 20 of the cultures.

**Effects:** +1 Influence, +1 Management

> The Senate may have no power, but Senators can be useful tools for the powerful.

Acquisition is tied to the trait: [Disgraced Family](/Tarnholm/ris-wiki/wiki/traits-d#disgraced-family).

<details>
<summary>Cultures that never receive it (20)</summary>

[Gallic](/Tarnholm/ris-wiki/wiki/cultures-barbarian) · [Germanic](/Tarnholm/ris-wiki/wiki/cultures-germanic) · [Dacian](/Tarnholm/ris-wiki/wiki/cultures-dacian) · [Celtiberian](/Tarnholm/ris-wiki/wiki/cultures-celtiberian) · [Brittonic](/Tarnholm/ris-wiki/wiki/cultures-brittonic) · [Thracian](/Tarnholm/ris-wiki/wiki/cultures-thracian) · [Scythian](/Tarnholm/ris-wiki/wiki/cultures-scythian) · [Phoenician](/Tarnholm/ris-wiki/wiki/cultures-carthaginian) · [Libyan](/Tarnholm/ris-wiki/wiki/cultures-libyan) · [Caucasian](/Tarnholm/ris-wiki/wiki/cultures-eastern) · [Anatolian](/Tarnholm/ris-wiki/wiki/cultures-anatolian) · [Iranian](/Tarnholm/ris-wiki/wiki/cultures-iranian) · [Arab](/Tarnholm/ris-wiki/wiki/cultures-arab) · [Indian](/Tarnholm/ris-wiki/wiki/cultures-indian) · [Egyptian](/Tarnholm/ris-wiki/wiki/cultures-egyptian) · [Ethiopian](/Tarnholm/ris-wiki/wiki/cultures-ethiopian) · [Greek](/Tarnholm/ris-wiki/wiki/cultures-greek) · [Western Hellenistic](/Tarnholm/ris-wiki/wiki/cultures-w_hellenistic) · [Eastern Hellenistic](/Tarnholm/ris-wiki/wiki/cultures-e_hellenistic) · [Illyrian](/Tarnholm/ris-wiki/wiki/cultures-illyrian)

</details>

<details>
<summary>How it is gained — 2 triggers, ending a turn in a settlement</summary>

| When | Chance | Conditions |
|---|---:|---|
| ending a turn in a settlement | 4% | `IsFactionLeader and SettlementBuildingExists >= curia and RemainingMPPercentage = 100 and Attribute Influence >= 4` |
| ending a turn in a settlement | 1% | `Trait WifeFamilyWealth >= 5 and RemainingMPPercentage = 100 and SettlementBuildingExists >= awesome_temple and ( FactionType romans_julii or FactionType roman_rebels_1 or FactionType roman_rebels_2 )` |

</details>

---

### Elderly Spinster "Aunt"

<img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/ancillary-icons/older_woman_ancillary.png" alt="" width="44" style="float:right;margin:0 0 .3rem .6rem;border-radius:4px">never alongside [Terrible Poet](/Tarnholm/ris-wiki/wiki/ancillaries-t#terrible-poet).

**Effects:** -1 Influence, +1 Management

> "Now, dear, I am sure your mother wouldn't like that…" She might not be related by blood, but she’s certainly related by nagging. Every general’s nightmare: an ‘aunt’ who knows exactly how you should be living your life, whether you ask her or not.

<details>
<summary>How it is gained — 1 trigger, ending a turn in a settlement</summary>

| When | Chance | Conditions |
|---|---:|---|
| ending a turn in a settlement | 1% | `IsFactionHeir and RemainingMPPercentage = 100 and SettlementBuildingExists > proconsuls_palace` |

</details>

---

### Elephant Trainer

<img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/ancillary-icons/garrison.png" alt="" width="44" style="float:right;margin:0 0 .3rem .6rem;border-radius:4px">

**Effects:** +1 Troop Morale

> As the “handler” of the army’s prized elephants, this man presence brings great joy to the soldiers, who appreciate having such powerful trained beasts with them.

Acquisition is tied to the trait: [Elephant Enthusiast](/Tarnholm/ris-wiki/wiki/traits-e#elephant-enthusiast).

<details>
<summary>How it is gained — 1 trigger, ending a turn in a settlement</summary>

| When | Chance | Conditions |
|---|---:|---|
| ending a turn in a settlement | 1% | `FactionType carthage and HasResource elephants and Trait Elephant_Fan >= 1` |

</details>

---

### Enslaved Noble

<img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/ancillary-icons/grizzled_veteran_ancillary.png" alt="" width="44" style="float:right;margin:0 0 .3rem .6rem;border-radius:4px">never alongside [Grudge Holding Slave](/Tarnholm/ris-wiki/wiki/ancillaries-g#grudge-holding-slave), [Sex Slave](/Tarnholm/ris-wiki/wiki/ancillaries-s#sex-slave), [Obligation Slave](/Tarnholm/ris-wiki/wiki/ancillaries-o#obligation-slave) · never for 7 of the cultures.

**Effects:** +1 Command, +1 Influence, -3 Personal Security, -3 Public Security

> This man was once a high ranking noble from an enemy country, but he lost the battle and was enslaved by you. This glorified action could bring your downfall later on.

Acquisition is tied to traits: [Insensitive Ruler](/Tarnholm/ris-wiki/wiki/traits-i#insensitive-ruler), Selflessness.

<details>
<summary>Cultures that never receive it (7)</summary>

[Egyptian](/Tarnholm/ris-wiki/wiki/cultures-egyptian) · [Ethiopian](/Tarnholm/ris-wiki/wiki/cultures-ethiopian) · [Greek](/Tarnholm/ris-wiki/wiki/cultures-greek) · [Western Hellenistic](/Tarnholm/ris-wiki/wiki/cultures-w_hellenistic) · [Eastern Hellenistic](/Tarnholm/ris-wiki/wiki/cultures-e_hellenistic) · [Roman](/Tarnholm/ris-wiki/wiki/cultures-roman) · [Phoenician](/Tarnholm/ris-wiki/wiki/cultures-carthaginian)

</details>

<details>
<summary>How it is gained — 2 triggers, after a battle</summary>

| When | Chance | Conditions |
|---|---:|---|
| after a battle | 1% | `WonBattle and PercentageEnemyKilled >= 80 and not GeneralFoughtFaction slave and Trait HarshRuler >= 1` |
| after a battle | 5% | `WonBattle and PercentageEnemyKilled >= 80 and not GeneralFoughtFaction slave and Trait Selflessness < 3` |

</details>

---

### Epi ton epekeina tou Taurou pragmaton

<img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/ancillary-icons/office_ancillary.png" alt="" width="44" style="float:right;margin:0 0 .3rem .6rem;border-radius:4px">never for 17 of the cultures.

**Effects:** +1 Law, +2 Influence, +2 Trading

> This man has been appointed as the viceroy, or the chief official in charge over all things across (from the Seleucid viewpoint) the Taurus mountains.\nUsually this title is given to the satrap of Lydia, governing from Sardis, the main Seleucid city in Asia Minor. In absence of the king, this governor holds power and authority over all matters on this side of the Taurus mountains, making independent decisions concerning his subjects, in accordance to the dynastic policies. This inevitably leads to rebellions, as the holder of this office is usually a member of the dynasty in a position of great power.

Acquisition is tied to traits: [Archon of Sardis](/Tarnholm/ris-wiki/wiki/traits-governorships#the-traits), [Seleucid](/Tarnholm/ris-wiki/wiki/traits-s#seleucid).

<details>
<summary>Cultures that never receive it (17)</summary>

[Gallic](/Tarnholm/ris-wiki/wiki/cultures-barbarian) · [Germanic](/Tarnholm/ris-wiki/wiki/cultures-germanic) · [Dacian](/Tarnholm/ris-wiki/wiki/cultures-dacian) · [Celtiberian](/Tarnholm/ris-wiki/wiki/cultures-celtiberian) · [Brittonic](/Tarnholm/ris-wiki/wiki/cultures-brittonic) · [Thracian](/Tarnholm/ris-wiki/wiki/cultures-thracian) · [Scythian](/Tarnholm/ris-wiki/wiki/cultures-scythian) · [Caucasian](/Tarnholm/ris-wiki/wiki/cultures-eastern) · [Anatolian](/Tarnholm/ris-wiki/wiki/cultures-anatolian) · [Iranian](/Tarnholm/ris-wiki/wiki/cultures-iranian) · [Arab](/Tarnholm/ris-wiki/wiki/cultures-arab) · [Indian](/Tarnholm/ris-wiki/wiki/cultures-indian) · [Egyptian](/Tarnholm/ris-wiki/wiki/cultures-egyptian) · [Ethiopian](/Tarnholm/ris-wiki/wiki/cultures-ethiopian) · [Phoenician](/Tarnholm/ris-wiki/wiki/cultures-carthaginian) · [Libyan](/Tarnholm/ris-wiki/wiki/cultures-libyan) · [Roman](/Tarnholm/ris-wiki/wiki/cultures-roman)

</details>

<details>
<summary>How it is gained — 1 trigger, ending a turn in a settlement</summary>

| When | Chance | Conditions |
|---|---:|---|
| ending a turn in a settlement | 100% | `IsGeneral and not IsFactionLeader and not IsFactionHeir and FactionType seleucid and Trait Archon_Sardis = 1 and Trait Seleucid > 0 and SettlementName Sardis and I_SettlementOwner Apameia-Kelainai = seleucid and I_Settle…` |

</details>

---

### Epic Composer

<img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/ancillary-icons/older_man_ancillary.png" alt="" width="44" style="float:right;margin:0 0 .3rem .6rem;border-radius:4px">never alongside [Biographer](/Tarnholm/ris-wiki/wiki/ancillaries-b#biographer), [Historian](/Tarnholm/ris-wiki/wiki/ancillaries-h#historian), [Librarian](/Tarnholm/ris-wiki/wiki/ancillaries-l#librarian) · never for 4 of the cultures.

**Effects:** +1 Influence

> This composer promises to immortalize your deeds in song and story, but he’s known to embellish a bit too much. Expect a defeat to be turned into a great battle, and that time you fell off your horse? He’ll turn it into a heroic jump onto an enemy chariot.

Acquisition is tied to traits: [Self Publicist](/Tarnholm/ris-wiki/wiki/traits-s#self-publicist), [War Chief](/Tarnholm/ris-wiki/wiki/traits-w#war-chief).

<details>
<summary>Cultures that never receive it (4)</summary>

[Phoenician](/Tarnholm/ris-wiki/wiki/cultures-carthaginian) · [Libyan](/Tarnholm/ris-wiki/wiki/cultures-libyan) · [Egyptian](/Tarnholm/ris-wiki/wiki/cultures-egyptian) · [Ethiopian](/Tarnholm/ris-wiki/wiki/cultures-ethiopian)

</details>

<details>
<summary>How it is gained — 3 triggers, ending a turn in a settlement</summary>

| When | Chance | Conditions |
|---|---:|---|
| ending a turn in a settlement | 1% | `RemainingMPPercentage = 100 and SettlementBuildingExists >= awesome_temple and Trait IanR >= 1 and FactionType trinovantes and IsGeneral` |
| ending a turn in a settlement | 1% | `RemainingMPPercentage = 100 and SettlementBuildingExists = ludus_magnus and Trait IanR >= 1 and IsGeneral` |
| ending a turn in a settlement | 2% | `RemainingMPPercentage = 100 and SettlementBuildingExists = bardic_circle and Trait Warlord >= 4` |

</details>

---

### Epicydes

<img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/ancillary-icons/greek.png" alt="" width="44" style="float:right;margin:0 0 .3rem .6rem;border-radius:4px">**unique** — one in the world at a time · never alongside [Hippocrates](/Tarnholm/ris-wiki/wiki/ancillaries-h#hippocrates).

**Effects:** +1 Command

> Native of Carthage and Carthaginian on the mother's side, his grandfather was a refugee from Syracuse. Together with his older brother Hippocrates, he served under Hannibal and was sent to Syracuse during the Second Punic War to stir up a rebellion against Rome, something that he succeeded.

<details>
<summary>How it is gained — 2 triggers, ending a turn in a settlement</summary>

| When | Chance | Conditions |
|---|---:|---|
| ending a turn in a settlement | 1% | `FactionType carthage and SettlementName Carthage and Attribute Influence > 4 and I_TurnNumber > 180 and I_TurnNumber < 320` |
| ending a turn in a settlement | 1% | `FactionType carthage and SettlementName Syracuse and Attribute Influence > 4 and I_TurnNumber > 180 and I_TurnNumber < 320` |

</details>

---

### Epigonus of Pergamum

<img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/ancillary-icons/sophist.png" alt="" width="44" style="float:right;margin:0 0 .3rem .6rem;border-radius:4px">**unique** — one in the world at a time · never alongside [Artist](/Tarnholm/ris-wiki/wiki/ancillaries-a#artist), [Sculptor](/Tarnholm/ris-wiki/wiki/ancillaries-s#sculptor) · never for 6 of the cultures.

**Effects:** +1 Combat vs Gallic, +1 Influence, +10 Construction

> The chief among the court sculptors of Pergamum and part of influential Pergamene school. His most famous work is the “Dying Gaul” which give all the impression about what barbarians of north look like.

Acquisition is tied to traits: [Renowned](/Tarnholm/ris-wiki/wiki/traits-r#renowned), [Vanquisher](/Tarnholm/ris-wiki/wiki/traits-v#vanquisher).

<details>
<summary>Cultures that never receive it (6)</summary>

[Gallic](/Tarnholm/ris-wiki/wiki/cultures-barbarian) · [Germanic](/Tarnholm/ris-wiki/wiki/cultures-germanic) · [Dacian](/Tarnholm/ris-wiki/wiki/cultures-dacian) · [Celtiberian](/Tarnholm/ris-wiki/wiki/cultures-celtiberian) · [Brittonic](/Tarnholm/ris-wiki/wiki/cultures-brittonic) · [Thracian](/Tarnholm/ris-wiki/wiki/cultures-thracian)

</details>

<details>
<summary>How it is gained — 2 triggers, at the end of the character's turn</summary>

| When | Chance | Conditions |
|---|---:|---|
| at the end of the character's turn | 40% | `EndedInSettlement and RemainingMPPercentage = 100 and SettlementBuildingExists >= imperial_palace and IsGeneral and I_TurnNumber >=  60 and I_TurnNumber <=  160 and Trait VictorRomanVirtue > 1` |
| at the end of the character's turn | 40% | `EndedInSettlement and RemainingMPPercentage = 100 and SettlementBuildingExists >= imperial_palace and IsGeneral and I_TurnNumber >=  60 and I_TurnNumber <=  160 and Trait VictorOthersVirtue > 1` |

</details>

---

### Epimachus of Athens

<img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/ancillary-icons/intrepid_explorer.png" alt="" width="44" style="float:right;margin:0 0 .3rem .6rem;border-radius:4px">**unique** — one in the world at a time · never alongside [Architect](/Tarnholm/ris-wiki/wiki/ancillaries-a#architect), [Siege Engineer](/Tarnholm/ris-wiki/wiki/ancillaries-s#siege-engineer).

**Effects:** +2 Siege Attack, +50 Siege Engineering

> A renowned Athenian engineer and architect who is known to have constructed the Helepolis, a huge siege machine first conceptualised by Demetrius I of Macedon and built to be employed in the unsuccessful siege of Rhodes.

Acquisition is tied to the trait: [Gate Breaker](/Tarnholm/ris-wiki/wiki/traits-g#gate-breaker).

<details>
<summary>How it is gained — 1 trigger, at the end of the character's turn</summary>

| When | Chance | Conditions |
|---|---:|---|
| at the end of the character's turn | 40% | `EndedInSettlement and RemainingMPPercentage = 100 and SettlementBuildingExists >= academy and not CultureType barbarian and not CultureType celtiberian and not CultureType brittonic and not CultureType germanic and not C…` |

</details>

---

### Epistates

<img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/ancillary-icons/sophist.png" alt="" width="44" style="float:right;margin:0 0 .3rem .6rem;border-radius:4px">never alongside [Epistates](/Tarnholm/ris-wiki/wiki/ancillaries-e#epistates-epistates2), [Epistates](/Tarnholm/ris-wiki/wiki/ancillaries-e#epistates-epistates3), [Epistates](/Tarnholm/ris-wiki/wiki/ancillaries-e#epistates-epistates4) · never for 14 of the cultures.

**Effects:** +1 Law, +1 Management

> Epistates is a chief magistrate who is chosen among the civic elite to govern a city for the king, but answerable to the civic community in the Greek polis.

Acquisition is tied to the trait: [Rebellious](/Tarnholm/ris-wiki/wiki/traits-r#rebellious).

<details>
<summary>Cultures that never receive it (14)</summary>

[Gallic](/Tarnholm/ris-wiki/wiki/cultures-barbarian) · [Germanic](/Tarnholm/ris-wiki/wiki/cultures-germanic) · [Dacian](/Tarnholm/ris-wiki/wiki/cultures-dacian) · [Celtiberian](/Tarnholm/ris-wiki/wiki/cultures-celtiberian) · [Brittonic](/Tarnholm/ris-wiki/wiki/cultures-brittonic) · [Thracian](/Tarnholm/ris-wiki/wiki/cultures-thracian) · [Phoenician](/Tarnholm/ris-wiki/wiki/cultures-carthaginian) · [Libyan](/Tarnholm/ris-wiki/wiki/cultures-libyan) · [Caucasian](/Tarnholm/ris-wiki/wiki/cultures-eastern) · [Anatolian](/Tarnholm/ris-wiki/wiki/cultures-anatolian) · [Iranian](/Tarnholm/ris-wiki/wiki/cultures-iranian) · [Arab](/Tarnholm/ris-wiki/wiki/cultures-arab) · [Indian](/Tarnholm/ris-wiki/wiki/cultures-indian) · [Roman](/Tarnholm/ris-wiki/wiki/cultures-roman)

</details>

<details>
<summary>How it is gained — 3 triggers, at the end of the character's turn</summary>

| When | Chance | Conditions |
|---|---:|---|
| at the end of the character's turn | 10% | `FactionType antigonid and IsGeneral and not IsFactionHeir and not IsFactionLeader and Attribute Command > 3 and I_NumberOfSettlements antigonid > 10 and not FactionwideAncillaryExists Epistates1 and Trait LoyaltyLevel >=…` |
| at the end of the character's turn | 10% | `FactionType seleucid and IsGeneral and not IsFactionHeir and not IsFactionLeader and Attribute Command > 3 and I_NumberOfSettlements seleucid > 10 and not FactionwideAncillaryExists Epistates1 and Trait LoyaltyLevel >= 6` |
| at the end of the character's turn | 40% | `FactionType ptolemaic and IsGeneral and not IsFactionHeir and not IsFactionLeader and Attribute Command > 3 and I_NumberOfSettlements ptolemaic > 10 and not FactionwideAncillaryExists Epistates1 and Trait LoyaltyLevel >=…` |

</details>

---

### Epistates (Epistates2)

<img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/ancillary-icons/worker.png" alt="" width="44" style="float:right;margin:0 0 .3rem .6rem;border-radius:4px">never alongside [Epistates](/Tarnholm/ris-wiki/wiki/ancillaries-e#epistates), [Epistates](/Tarnholm/ris-wiki/wiki/ancillaries-e#epistates-epistates3), [Epistates](/Tarnholm/ris-wiki/wiki/ancillaries-e#epistates-epistates4) · never for 14 of the cultures.

**Effects:** +1 Law, +1 Management

> Epistates is a chief magistrate who is chosen among the civic elite to govern a city for the king, but answerable to the civic community in the Greek polis.

Acquisition is tied to the trait: [Rebellious](/Tarnholm/ris-wiki/wiki/traits-r#rebellious).

<details>
<summary>Cultures that never receive it (14)</summary>

[Gallic](/Tarnholm/ris-wiki/wiki/cultures-barbarian) · [Germanic](/Tarnholm/ris-wiki/wiki/cultures-germanic) · [Dacian](/Tarnholm/ris-wiki/wiki/cultures-dacian) · [Celtiberian](/Tarnholm/ris-wiki/wiki/cultures-celtiberian) · [Brittonic](/Tarnholm/ris-wiki/wiki/cultures-brittonic) · [Thracian](/Tarnholm/ris-wiki/wiki/cultures-thracian) · [Phoenician](/Tarnholm/ris-wiki/wiki/cultures-carthaginian) · [Libyan](/Tarnholm/ris-wiki/wiki/cultures-libyan) · [Caucasian](/Tarnholm/ris-wiki/wiki/cultures-eastern) · [Anatolian](/Tarnholm/ris-wiki/wiki/cultures-anatolian) · [Iranian](/Tarnholm/ris-wiki/wiki/cultures-iranian) · [Arab](/Tarnholm/ris-wiki/wiki/cultures-arab) · [Indian](/Tarnholm/ris-wiki/wiki/cultures-indian) · [Roman](/Tarnholm/ris-wiki/wiki/cultures-roman)

</details>

<details>
<summary>How it is gained — 3 triggers, at the end of the character's turn</summary>

| When | Chance | Conditions |
|---|---:|---|
| at the end of the character's turn | 10% | `FactionType antigonid and IsGeneral and not IsFactionHeir and not IsFactionLeader and Attribute Command > 3 and I_NumberOfSettlements antigonid > 25 and not FactionwideAncillaryExists Epistates2 and Trait LoyaltyLevel >=…` |
| at the end of the character's turn | 10% | `FactionType seleucid and IsGeneral and not IsFactionHeir and not IsFactionLeader and Attribute Command > 3 and I_NumberOfSettlements seleucid > 25 and not FactionwideAncillaryExists Epistates2 and Trait LoyaltyLevel >= 6` |
| at the end of the character's turn | 10% | `FactionType ptolemaic and IsGeneral and not IsFactionHeir and not IsFactionLeader and Attribute Command > 3 and I_NumberOfSettlements ptolemaic > 25 and not FactionwideAncillaryExists Epistates2 and Trait LoyaltyLevel >=…` |

</details>

---

### Epistates (Epistates3)

<img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/ancillary-icons/doctor.png" alt="" width="44" style="float:right;margin:0 0 .3rem .6rem;border-radius:4px">never alongside [Epistates](/Tarnholm/ris-wiki/wiki/ancillaries-e#epistates-epistates2), [Epistates](/Tarnholm/ris-wiki/wiki/ancillaries-e#epistates), [Epistates](/Tarnholm/ris-wiki/wiki/ancillaries-e#epistates-epistates4) · never for 14 of the cultures.

**Effects:** +1 Law, +1 Management

> Epistates is a chief magistrate who is chosen among the civic elite to govern a city for the king, but answerable to the civic community in the Greek polis.

Acquisition is tied to the trait: [Rebellious](/Tarnholm/ris-wiki/wiki/traits-r#rebellious).

<details>
<summary>Cultures that never receive it (14)</summary>

[Gallic](/Tarnholm/ris-wiki/wiki/cultures-barbarian) · [Germanic](/Tarnholm/ris-wiki/wiki/cultures-germanic) · [Dacian](/Tarnholm/ris-wiki/wiki/cultures-dacian) · [Celtiberian](/Tarnholm/ris-wiki/wiki/cultures-celtiberian) · [Brittonic](/Tarnholm/ris-wiki/wiki/cultures-brittonic) · [Thracian](/Tarnholm/ris-wiki/wiki/cultures-thracian) · [Phoenician](/Tarnholm/ris-wiki/wiki/cultures-carthaginian) · [Libyan](/Tarnholm/ris-wiki/wiki/cultures-libyan) · [Caucasian](/Tarnholm/ris-wiki/wiki/cultures-eastern) · [Anatolian](/Tarnholm/ris-wiki/wiki/cultures-anatolian) · [Iranian](/Tarnholm/ris-wiki/wiki/cultures-iranian) · [Arab](/Tarnholm/ris-wiki/wiki/cultures-arab) · [Indian](/Tarnholm/ris-wiki/wiki/cultures-indian) · [Roman](/Tarnholm/ris-wiki/wiki/cultures-roman)

</details>

<details>
<summary>How it is gained — 3 triggers, at the end of the character's turn</summary>

| When | Chance | Conditions |
|---|---:|---|
| at the end of the character's turn | 10% | `FactionType antigonid and IsGeneral and not IsFactionHeir and not IsFactionLeader and Attribute Command > 3 and I_NumberOfSettlements antigonid > 40 and not FactionwideAncillaryExists Epistates3 and Trait LoyaltyLevel >=…` |
| at the end of the character's turn | 10% | `FactionType seleucid and IsGeneral and not IsFactionHeir and not IsFactionLeader and Attribute Command > 3 and I_NumberOfSettlements seleucid > 40 and not FactionwideAncillaryExists Epistates3 and Trait LoyaltyLevel >= 6` |
| at the end of the character's turn | 10% | `FactionType ptolemaic and IsGeneral and not IsFactionHeir and not IsFactionLeader and Attribute Command > 3 and I_NumberOfSettlements ptolemaic > 40 and not FactionwideAncillaryExists Epistates3 and Trait LoyaltyLevel >=…` |

</details>

---

### Epistates (Epistates4)

<img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/ancillary-icons/doctor_old.png" alt="" width="44" style="float:right;margin:0 0 .3rem .6rem;border-radius:4px">never alongside [Epistates](/Tarnholm/ris-wiki/wiki/ancillaries-e#epistates-epistates2), [Epistates](/Tarnholm/ris-wiki/wiki/ancillaries-e#epistates-epistates3), [Epistates](/Tarnholm/ris-wiki/wiki/ancillaries-e#epistates) · never for 14 of the cultures.

**Effects:** +1 Law, +1 Management

> Epistates is a chief magistrate who is chosen among the civic elite to govern a city for the king, but answerable to the civic community in the Greek polis.

Acquisition is tied to the trait: [Rebellious](/Tarnholm/ris-wiki/wiki/traits-r#rebellious).

<details>
<summary>Cultures that never receive it (14)</summary>

[Gallic](/Tarnholm/ris-wiki/wiki/cultures-barbarian) · [Germanic](/Tarnholm/ris-wiki/wiki/cultures-germanic) · [Dacian](/Tarnholm/ris-wiki/wiki/cultures-dacian) · [Celtiberian](/Tarnholm/ris-wiki/wiki/cultures-celtiberian) · [Brittonic](/Tarnholm/ris-wiki/wiki/cultures-brittonic) · [Thracian](/Tarnholm/ris-wiki/wiki/cultures-thracian) · [Phoenician](/Tarnholm/ris-wiki/wiki/cultures-carthaginian) · [Libyan](/Tarnholm/ris-wiki/wiki/cultures-libyan) · [Caucasian](/Tarnholm/ris-wiki/wiki/cultures-eastern) · [Anatolian](/Tarnholm/ris-wiki/wiki/cultures-anatolian) · [Iranian](/Tarnholm/ris-wiki/wiki/cultures-iranian) · [Arab](/Tarnholm/ris-wiki/wiki/cultures-arab) · [Indian](/Tarnholm/ris-wiki/wiki/cultures-indian) · [Roman](/Tarnholm/ris-wiki/wiki/cultures-roman)

</details>

<details>
<summary>How it is gained — 3 triggers, at the end of the character's turn</summary>

| When | Chance | Conditions |
|---|---:|---|
| at the end of the character's turn | 10% | `FactionType antigonid and IsGeneral and not IsFactionHeir and not IsFactionLeader and Attribute Command > 3 and I_NumberOfSettlements antigonid > 55 and not FactionwideAncillaryExists Epistates4 and Trait LoyaltyLevel >=…` |
| at the end of the character's turn | 10% | `FactionType seleucid and IsGeneral and not IsFactionHeir and not IsFactionLeader and Attribute Command > 3 and I_NumberOfSettlements seleucid > 55 and not FactionwideAncillaryExists Epistates4 and Trait LoyaltyLevel >= 6` |
| at the end of the character's turn | 10% | `FactionType ptolemaic and IsGeneral and not IsFactionHeir and not IsFactionLeader and Attribute Command > 3 and I_NumberOfSettlements ptolemaic > 55 and not FactionwideAncillaryExists Epistates4 and Trait LoyaltyLevel >=…` |

</details>

---

### Equestrian

<img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/ancillary-icons/equestrian.png" alt="" width="44" style="float:right;margin:0 0 .3rem .6rem;border-radius:4px">never for 20 of the cultures.

**Effects:** +10 Trading, -1 Bribe Resistance

> Political connections to the powerful and wealthy are always useful. As a member of the esteemed Equestrian Order, this man seeks to advance wherever opportunities present themselves.

Acquisition is tied to the trait: [Wealthy](/Tarnholm/ris-wiki/wiki/traits-w#wealthy).

<details>
<summary>Cultures that never receive it (20)</summary>

[Gallic](/Tarnholm/ris-wiki/wiki/cultures-barbarian) · [Germanic](/Tarnholm/ris-wiki/wiki/cultures-germanic) · [Dacian](/Tarnholm/ris-wiki/wiki/cultures-dacian) · [Celtiberian](/Tarnholm/ris-wiki/wiki/cultures-celtiberian) · [Brittonic](/Tarnholm/ris-wiki/wiki/cultures-brittonic) · [Thracian](/Tarnholm/ris-wiki/wiki/cultures-thracian) · [Scythian](/Tarnholm/ris-wiki/wiki/cultures-scythian) · [Phoenician](/Tarnholm/ris-wiki/wiki/cultures-carthaginian) · [Libyan](/Tarnholm/ris-wiki/wiki/cultures-libyan) · [Caucasian](/Tarnholm/ris-wiki/wiki/cultures-eastern) · [Anatolian](/Tarnholm/ris-wiki/wiki/cultures-anatolian) · [Iranian](/Tarnholm/ris-wiki/wiki/cultures-iranian) · [Arab](/Tarnholm/ris-wiki/wiki/cultures-arab) · [Indian](/Tarnholm/ris-wiki/wiki/cultures-indian) · [Egyptian](/Tarnholm/ris-wiki/wiki/cultures-egyptian) · [Ethiopian](/Tarnholm/ris-wiki/wiki/cultures-ethiopian) · [Greek](/Tarnholm/ris-wiki/wiki/cultures-greek) · [Western Hellenistic](/Tarnholm/ris-wiki/wiki/cultures-w_hellenistic) · [Eastern Hellenistic](/Tarnholm/ris-wiki/wiki/cultures-e_hellenistic) · [Illyrian](/Tarnholm/ris-wiki/wiki/cultures-illyrian)

</details>

<details>
<summary>How it is gained — 2 triggers, ending a turn in a settlement</summary>

| When | Chance | Conditions |
|---|---:|---|
| ending a turn in a settlement | 2% | `IsFactionLeader and RemainingMPPercentage > 50 and SettlementBuildingExists >= baths and SettlementBuildingExists >= governors_palace and IsGeneral and ( FactionType romans_julii or FactionType roman_rebels_1 or FactionT…` |
| ending a turn in a settlement | 2% | `Trait Wealthy >= 2 and RemainingMPPercentage = 100 and SettlementBuildingExists >= forum and SettlementBuildingExists >= sewers and RandomPercent < 10 and ( FactionType romans_julii or FactionType roman_rebels_1 or Facti…` |

</details>

---

### Eqvvs Pvblicvs

<img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/ancillary-icons/horse_ancillary.png" alt="" width="44" style="float:right;margin:0 0 .3rem .6rem;border-radius:4px">never alongside [Senatorial Horse](/Tarnholm/ris-wiki/wiki/ancillaries-s#senatorial-horse), [Noble Steed](/Tarnholm/ris-wiki/wiki/ancillaries-n#noble-steed) · never for 19 of the cultures.

**Effects:** +1 Influence

> A public horse which belongs to the State, that is to the SPQR. During the times of the Kings of Rome, the practice of donating a fine horse to the citizen cavalry had begun and continued throughout the Republic. Many senators continued to be granted Public Horses after the splitting off of the Equites. To own a Public Horse was a sign of great importance, and to have one slain under you in battle even more so. Families would boast of how many Public Horses their ancestors had lost in battle.

Acquisition is tied to the trait: [Wealthy](/Tarnholm/ris-wiki/wiki/traits-w#wealthy).

<details>
<summary>Cultures that never receive it (19)</summary>

[Gallic](/Tarnholm/ris-wiki/wiki/cultures-barbarian) · [Germanic](/Tarnholm/ris-wiki/wiki/cultures-germanic) · [Dacian](/Tarnholm/ris-wiki/wiki/cultures-dacian) · [Celtiberian](/Tarnholm/ris-wiki/wiki/cultures-celtiberian) · [Brittonic](/Tarnholm/ris-wiki/wiki/cultures-brittonic) · [Thracian](/Tarnholm/ris-wiki/wiki/cultures-thracian) · [Phoenician](/Tarnholm/ris-wiki/wiki/cultures-carthaginian) · [Libyan](/Tarnholm/ris-wiki/wiki/cultures-libyan) · [Caucasian](/Tarnholm/ris-wiki/wiki/cultures-eastern) · [Anatolian](/Tarnholm/ris-wiki/wiki/cultures-anatolian) · [Iranian](/Tarnholm/ris-wiki/wiki/cultures-iranian) · [Arab](/Tarnholm/ris-wiki/wiki/cultures-arab) · [Indian](/Tarnholm/ris-wiki/wiki/cultures-indian) · [Egyptian](/Tarnholm/ris-wiki/wiki/cultures-egyptian) · [Ethiopian](/Tarnholm/ris-wiki/wiki/cultures-ethiopian) · [Greek](/Tarnholm/ris-wiki/wiki/cultures-greek) · [Western Hellenistic](/Tarnholm/ris-wiki/wiki/cultures-w_hellenistic) · [Eastern Hellenistic](/Tarnholm/ris-wiki/wiki/cultures-e_hellenistic) · [Illyrian](/Tarnholm/ris-wiki/wiki/cultures-illyrian)

</details>

<details>
<summary>How it is gained — 2 triggers, ending a turn in a settlement</summary>

| When | Chance | Conditions |
|---|---:|---|
| ending a turn in a settlement | 1% | `Trait Wealthy >= 1 and RemainingMPPercentage = 100 and Attribute Influence >= 5 and ( FactionType romans_julii or FactionType roman_rebels_1 or FactionType roman_rebels_2 )` |
| ending a turn in a settlement | 1% | `Trait Wealthy >= 1 and RemainingMPPercentage = 100 and Attribute Influence >= 5 and ( FactionType romans_julii or FactionType roman_rebels_1 or FactionType roman_rebels_2 )` |

</details>

---

### Erasistratus

<img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/ancillary-icons/older_man_ancillary.png" alt="" width="44" style="float:right;margin:0 0 .3rem .6rem;border-radius:4px">**unique** — one in the world at a time · never for 6 of the cultures.

**Effects:** -1 Troop Morale, +1 Health, +20 Battle Surgery

> Greek anatomist and physician.\nKnown for his studies of the circulatory and nervous systems. Make sure he has a steady supply of condemned men to practice on.

Acquisition is tied to the trait: [Punisher Judge](/Tarnholm/ris-wiki/wiki/traits-p#punisher-judge).

<details>
<summary>Cultures that never receive it (6)</summary>

[Gallic](/Tarnholm/ris-wiki/wiki/cultures-barbarian) · [Germanic](/Tarnholm/ris-wiki/wiki/cultures-germanic) · [Dacian](/Tarnholm/ris-wiki/wiki/cultures-dacian) · [Celtiberian](/Tarnholm/ris-wiki/wiki/cultures-celtiberian) · [Brittonic](/Tarnholm/ris-wiki/wiki/cultures-brittonic) · [Thracian](/Tarnholm/ris-wiki/wiki/cultures-thracian)

</details>

<details>
<summary>How it is gained — 2 triggers, ending a turn in a settlement, at the end of the character's turn</summary>

| When | Chance | Conditions |
|---|---:|---|
| ending a turn in a settlement | 80% | `IsGeneral and RemainingMPPercentage = 100 and SettlementBuildingExists >= academy and I_TurnNumber >=  68 and I_TurnNumber <=  180` |
| at the end of the character's turn | 20% | `EndedInSettlement and RemainingMPPercentage = 100 and SettlementBuildingExists >= academy and not CultureType barbarian and not CultureType celtiberian and not CultureType brittonic and not CultureType germanic and not C…` |

</details>

---

### Eratosthenes

<img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/ancillary-icons/older_man_ancillary.png" alt="" width="44" style="float:right;margin:0 0 .3rem .6rem;border-radius:4px">**unique** — one in the world at a time · never for 6 of the cultures.

**Effects:** +1 Command, +1 Management

> Gifted Philosopher and Polymath. A man with broad knowledge that can be applied to many subjects.

Acquisition is tied to the trait: [Philosophically Inclined](/Tarnholm/ris-wiki/wiki/traits-p#philosophically-inclined).

<details>
<summary>Cultures that never receive it (6)</summary>

[Gallic](/Tarnholm/ris-wiki/wiki/cultures-barbarian) · [Germanic](/Tarnholm/ris-wiki/wiki/cultures-germanic) · [Dacian](/Tarnholm/ris-wiki/wiki/cultures-dacian) · [Celtiberian](/Tarnholm/ris-wiki/wiki/cultures-celtiberian) · [Brittonic](/Tarnholm/ris-wiki/wiki/cultures-brittonic) · [Thracian](/Tarnholm/ris-wiki/wiki/cultures-thracian)

</details>

<details>
<summary>How it is gained — 2 triggers, ending a turn in a settlement, at the end of the character's turn</summary>

| When | Chance | Conditions |
|---|---:|---|
| ending a turn in a settlement | 80% | `IsGeneral and RemainingMPPercentage = 100 and SettlementBuildingExists >= scriptorium and I_TurnNumber >=  28 and I_TurnNumber <=  152` |
| at the end of the character's turn | 20% | `EndedInSettlement and RemainingMPPercentage = 100 and SettlementBuildingExists >= scriptorium and not CultureType barbarian and not CultureType celtiberian and not CultureType brittonic and not CultureType germanic and n…` |

</details>

---

### Estate Manager

<img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/ancillary-icons/estateowner.png" alt="" width="44" style="float:right;margin:0 0 .3rem .6rem;border-radius:4px">

**Effects:** +1 Management

> This man owns a large number of olive fields and other estates in Libya, which are worked by hundreds of slaves and paid workers. To ensure that they are well managed on his absence, he ensures that a man of his trust takes care of it, leaving him free to pursue his political and military ambitions.

Acquisition is tied to the trait: [Medium Estate](/Tarnholm/ris-wiki/wiki/traits-m#medium-estate).

<details>
<summary>How it is gained — 1 trigger, ending a turn in a settlement</summary>

| When | Chance | Conditions |
|---|---:|---|
| ending a turn in a settlement | 1% | `FactionType carthage and ( HasResource rel_phoenician_1 or HasResource rel_phoenician_2 or HasResource rel_phoenician_3 or HasResource rel_phoenician_4 ) and Attribute Influence > 2 and Trait EstatesC >= 2 and RandomPerc…` |

</details>

---

### Etruscan Chief Priest

<img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/ancillary-icons/hooded_figure_ancillary.png" alt="" width="44" style="float:right;margin:0 0 .3rem .6rem;border-radius:4px">**unique** — one in the world at a time · never alongside [Etruscan Chief Priest](/Tarnholm/ris-wiki/wiki/ancillaries-e#etruscan-chief-priest-etruscan-chief-priest2), [Etruscan Chief Priest](/Tarnholm/ris-wiki/wiki/ancillaries-e#etruscan-chief-priest-etruscan-chief-priest3) · never for 14 of the cultures.

**Effects:** +1 Troop Morale

> This man possesses a deep understanding of the "Etusca Disciplina", the sacred books of prophecies and rituals communicating with the gods, with knowledge about reading entrails and watching birds, divination though thunder, lightning and prodigies.

Acquisition is tied to the trait: [Reverent](/Tarnholm/ris-wiki/wiki/traits-r#reverent).

<details>
<summary>Cultures that never receive it (14)</summary>

[Gallic](/Tarnholm/ris-wiki/wiki/cultures-barbarian) · [Germanic](/Tarnholm/ris-wiki/wiki/cultures-germanic) · [Dacian](/Tarnholm/ris-wiki/wiki/cultures-dacian) · [Celtiberian](/Tarnholm/ris-wiki/wiki/cultures-celtiberian) · [Brittonic](/Tarnholm/ris-wiki/wiki/cultures-brittonic) · [Thracian](/Tarnholm/ris-wiki/wiki/cultures-thracian) · [Scythian](/Tarnholm/ris-wiki/wiki/cultures-scythian) · [Caucasian](/Tarnholm/ris-wiki/wiki/cultures-eastern) · [Anatolian](/Tarnholm/ris-wiki/wiki/cultures-anatolian) · [Iranian](/Tarnholm/ris-wiki/wiki/cultures-iranian) · [Arab](/Tarnholm/ris-wiki/wiki/cultures-arab) · [Indian](/Tarnholm/ris-wiki/wiki/cultures-indian) · [Egyptian](/Tarnholm/ris-wiki/wiki/cultures-egyptian) · [Ethiopian](/Tarnholm/ris-wiki/wiki/cultures-ethiopian)

</details>

<details>
<summary>How it is gained — 2 triggers, ending a turn in a settlement, at the end of the character's turn</summary>

| When | Chance | Conditions |
|---|---:|---|
| ending a turn in a settlement | 2% | `Trait Pious >= 2 and FactionType volsinii` |
| at the end of the character's turn | 2% | `EndedInEnemyZOC and Trait Pious >= 1 and FactionType volsinii` |

</details>

---

### Etruscan Chief Priest (etruscan chief priest2)

<img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/ancillary-icons/hooded_figure_ancillary.png" alt="" width="44" style="float:right;margin:0 0 .3rem .6rem;border-radius:4px">**unique** — one in the world at a time · never alongside [Etruscan Chief Priest](/Tarnholm/ris-wiki/wiki/ancillaries-e#etruscan-chief-priest), [Etruscan Chief Priest](/Tarnholm/ris-wiki/wiki/ancillaries-e#etruscan-chief-priest-etruscan-chief-priest3) · never for 14 of the cultures.

**Effects:** +1 Troop Morale

> This man possesses a deep understanding of the "Etusca Disciplina", the sacred books of prophecies and rituals communicating with the gods, with knowledge about reading entrails and watching birds, divination though thunder, lightning and prodigies.

Acquisition is tied to the trait: [Reverent](/Tarnholm/ris-wiki/wiki/traits-r#reverent).

<details>
<summary>Cultures that never receive it (14)</summary>

[Gallic](/Tarnholm/ris-wiki/wiki/cultures-barbarian) · [Germanic](/Tarnholm/ris-wiki/wiki/cultures-germanic) · [Dacian](/Tarnholm/ris-wiki/wiki/cultures-dacian) · [Celtiberian](/Tarnholm/ris-wiki/wiki/cultures-celtiberian) · [Brittonic](/Tarnholm/ris-wiki/wiki/cultures-brittonic) · [Thracian](/Tarnholm/ris-wiki/wiki/cultures-thracian) · [Scythian](/Tarnholm/ris-wiki/wiki/cultures-scythian) · [Caucasian](/Tarnholm/ris-wiki/wiki/cultures-eastern) · [Anatolian](/Tarnholm/ris-wiki/wiki/cultures-anatolian) · [Iranian](/Tarnholm/ris-wiki/wiki/cultures-iranian) · [Arab](/Tarnholm/ris-wiki/wiki/cultures-arab) · [Indian](/Tarnholm/ris-wiki/wiki/cultures-indian) · [Egyptian](/Tarnholm/ris-wiki/wiki/cultures-egyptian) · [Ethiopian](/Tarnholm/ris-wiki/wiki/cultures-ethiopian)

</details>

<details>
<summary>How it is gained — 2 triggers, ending a turn in a settlement, at the end of the character's turn</summary>

| When | Chance | Conditions |
|---|---:|---|
| ending a turn in a settlement | 2% | `Trait Pious >= 1 and FactionType volsinii` |
| at the end of the character's turn | 1% | `EndedInEnemyZOC and Trait Pious >= 1 and FactionType volsinii` |

</details>

---

### Etruscan Chief Priest (etruscan chief priest3)

<img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/ancillary-icons/hooded_figure_ancillary.png" alt="" width="44" style="float:right;margin:0 0 .3rem .6rem;border-radius:4px">**unique** — one in the world at a time · never alongside [Etruscan Chief Priest](/Tarnholm/ris-wiki/wiki/ancillaries-e#etruscan-chief-priest), [Etruscan Chief Priest](/Tarnholm/ris-wiki/wiki/ancillaries-e#etruscan-chief-priest-etruscan-chief-priest2) · never for 14 of the cultures.

**Effects:** +1 Troop Morale

> This man possesses a deep understanding of the "Etusca Disciplina", the sacred books of prophecies and rituals communicating with the gods, with knowledge about reading entrails and watching birds, divination though thunder, lightning and prodigies.

Acquisition is tied to the trait: [Reverent](/Tarnholm/ris-wiki/wiki/traits-r#reverent).

<details>
<summary>Cultures that never receive it (14)</summary>

[Gallic](/Tarnholm/ris-wiki/wiki/cultures-barbarian) · [Germanic](/Tarnholm/ris-wiki/wiki/cultures-germanic) · [Dacian](/Tarnholm/ris-wiki/wiki/cultures-dacian) · [Celtiberian](/Tarnholm/ris-wiki/wiki/cultures-celtiberian) · [Brittonic](/Tarnholm/ris-wiki/wiki/cultures-brittonic) · [Thracian](/Tarnholm/ris-wiki/wiki/cultures-thracian) · [Scythian](/Tarnholm/ris-wiki/wiki/cultures-scythian) · [Caucasian](/Tarnholm/ris-wiki/wiki/cultures-eastern) · [Anatolian](/Tarnholm/ris-wiki/wiki/cultures-anatolian) · [Iranian](/Tarnholm/ris-wiki/wiki/cultures-iranian) · [Arab](/Tarnholm/ris-wiki/wiki/cultures-arab) · [Indian](/Tarnholm/ris-wiki/wiki/cultures-indian) · [Egyptian](/Tarnholm/ris-wiki/wiki/cultures-egyptian) · [Ethiopian](/Tarnholm/ris-wiki/wiki/cultures-ethiopian)

</details>

<details>
<summary>How it is gained — 2 triggers, ending a turn in a settlement, at the end of the character's turn</summary>

| When | Chance | Conditions |
|---|---:|---|
| ending a turn in a settlement | 1% | `Trait Pious >= 1 and FactionType volsinii` |
| at the end of the character's turn | 1% | `EndedInEnemyZOC and Trait Pious >= 1 and FactionType volsinii` |

</details>

---

### Etruscan Painter

<img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/ancillary-icons/artist.png" alt="" width="44" style="float:right;margin:0 0 .3rem .6rem;border-radius:4px">

**Effects:** +1 Influence, -1 Unrest

> This man decorates tomb walls with scenes of banqueting, dancing, and games. As tomb painting spreads throughout Italy, his techniques remain distinctly Etruscan, with a focus on the continuity between this world and the next.

Acquisition is tied to traits: [Reverent](/Tarnholm/ris-wiki/wiki/traits-r#reverent), [Wealthy](/Tarnholm/ris-wiki/wiki/traits-w#wealthy).

<details>
<summary>How it is gained — 4 triggers, ending a turn in a settlement</summary>

| When | Chance | Conditions |
|---|---:|---|
| ending a turn in a settlement | 1% | `Trait Pious >= 1 and HasResource n_italy and RandomPercent < 40` |
| ending a turn in a settlement | 1% | `Trait Pious >= 1 and HasResource c_italy and RandomPercent < 40` |
| ending a turn in a settlement | 1% | `Trait Wealthy >= 1 and HasResource n_italy and RandomPercent < 40` |
| ending a turn in a settlement | 1% | `Trait Wealthy >= 1 and HasResource c_italy and RandomPercent < 40` |

</details>

---

### Etruscan Sculptor

<img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/ancillary-icons/explorer.png" alt="" width="44" style="float:right;margin:0 0 .3rem .6rem;border-radius:4px">

**Effects:** +1 Influence

> From this man work, comes the greatest pieces of art! Chimaeras with eyes that seem to follow you, warriors frozen mid-charge, and gods whose bronze faces shift expression with the changing light.

Acquisition is tied to traits: [Reverent](/Tarnholm/ris-wiki/wiki/traits-r#reverent), [Wealthy](/Tarnholm/ris-wiki/wiki/traits-w#wealthy).

<details>
<summary>How it is gained — 4 triggers, ending a turn in a settlement</summary>

| When | Chance | Conditions |
|---|---:|---|
| ending a turn in a settlement | 1% | `Trait Pious >= 1 and HasResource n_italy and RandomPercent < 40` |
| ending a turn in a settlement | 1% | `Trait Pious >= 1 and HasResource c_italy and RandomPercent < 40` |
| ending a turn in a settlement | 1% | `Trait Wealthy >= 1 and HasResource n_italy and RandomPercent < 40` |
| ending a turn in a settlement | 1% | `Trait Wealthy >= 1 and HasResource c_italy and RandomPercent < 40` |

</details>

---

### Etruscan Tomb Builder

<img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/ancillary-icons/architect.png" alt="" width="44" style="float:right;margin:0 0 .3rem .6rem;border-radius:4px">

**Effects:** +1 Influence

> Either carving elaborate stone sarcophagi in the quarries near Tarquinia or shaping terracotta urns in Clusian workshops, this man is the right person for the job.

Acquisition is tied to traits: [Reverent](/Tarnholm/ris-wiki/wiki/traits-r#reverent), [Wealthy](/Tarnholm/ris-wiki/wiki/traits-w#wealthy).

<details>
<summary>How it is gained — 4 triggers, ending a turn in a settlement</summary>

| When | Chance | Conditions |
|---|---:|---|
| ending a turn in a settlement | 1% | `Trait Pious >= 1 and HasResource n_italy and RandomPercent < 40` |
| ending a turn in a settlement | 1% | `Trait Pious >= 1 and HasResource c_italy and RandomPercent < 40` |
| ending a turn in a settlement | 1% | `Trait Wealthy >= 1 and HasResource n_italy and RandomPercent < 40` |
| ending a turn in a settlement | 1% | `Trait Wealthy >= 1 and HasResource c_italy and RandomPercent < 40` |

</details>

---

### Euclid

<img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/ancillary-icons/intrepid_explorer.png" alt="" width="44" style="float:right;margin:0 0 .3rem .6rem;border-radius:4px">**unique** — one in the world at a time · never alongside [Geometer](/Tarnholm/ris-wiki/wiki/ancillaries-g#geometer), [Mathematician](/Tarnholm/ris-wiki/wiki/ancillaries-m#mathematician).

**Effects:** +1 Management, +10 Construction, +1 Naval Command

> A Greek mathematician and is often referred to as the Father of Geometry. His work Elements is one of the most successful textbooks in the history of mathematics. In it, the principles of what is now called Euclidean geometry were deduced from a small set of axioms. Euclid also wrote works on perspective, conic sections, spherical geometry, number theory, and rigor.

<details>
<summary>How it is gained — 1 trigger, at the end of the character's turn</summary>

| When | Chance | Conditions |
|---|---:|---|
| at the end of the character's turn | 40% | `EndedInSettlement and RemainingMPPercentage = 100 and SettlementBuildingExists >= ludus_magnus and not CultureType barbarian and not CultureType celtiberian and not CultureType brittonic and not CultureType germanic and …` |

</details>

---

### Eudoxus of Cyzicus

<img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/ancillary-icons/grizzled_veteran_greek.png" alt="" width="44" style="float:right;margin:0 0 .3rem .6rem;border-radius:4px">**unique** — one in the world at a time · never for 16 of the cultures.

**Effects:** +4 Line of Sight, +10 Movement Points

> A Greek navigator who explored the Arabian Sea for the Hellenistic Ptolemaic dynasty in Egypt. He made two voyages from Egypt to India and returned with a cargo of aromatics and precious stones. He was first greek who used monsoon winds to sail in Arabian Sea and pioneer direct commercial links with India.

<details>
<summary>Cultures that never receive it (16)</summary>

[Roman](/Tarnholm/ris-wiki/wiki/cultures-roman) · [Caucasian](/Tarnholm/ris-wiki/wiki/cultures-eastern) · [Anatolian](/Tarnholm/ris-wiki/wiki/cultures-anatolian) · [Iranian](/Tarnholm/ris-wiki/wiki/cultures-iranian) · [Arab](/Tarnholm/ris-wiki/wiki/cultures-arab) · [Indian](/Tarnholm/ris-wiki/wiki/cultures-indian) · [Phoenician](/Tarnholm/ris-wiki/wiki/cultures-carthaginian) · [Libyan](/Tarnholm/ris-wiki/wiki/cultures-libyan) · [Gallic](/Tarnholm/ris-wiki/wiki/cultures-barbarian) · [Germanic](/Tarnholm/ris-wiki/wiki/cultures-germanic) · [Dacian](/Tarnholm/ris-wiki/wiki/cultures-dacian) · [Celtiberian](/Tarnholm/ris-wiki/wiki/cultures-celtiberian) · [Brittonic](/Tarnholm/ris-wiki/wiki/cultures-brittonic) · [Thracian](/Tarnholm/ris-wiki/wiki/cultures-thracian) · [Egyptian](/Tarnholm/ris-wiki/wiki/cultures-egyptian) · [Ethiopian](/Tarnholm/ris-wiki/wiki/cultures-ethiopian)

</details>

<details>
<summary>How it is gained — 1 trigger, new admiral created</summary>

| When | Chance | Conditions |
|---|---:|---|
| new admiral created | 40% | `SettlementBuildingExists >= dockyard and FactionType ptolemaic and I_TurnNumber >=  260 and I_TurnNumber <=  360` |

</details>

---

### Euphorion of Chalcis

<img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/ancillary-icons/doctor.png" alt="" width="44" style="float:right;margin:0 0 .3rem .6rem;border-radius:4px">**unique** — one in the world at a time · never alongside [Librarian](/Tarnholm/ris-wiki/wiki/ancillaries-l#librarian), [Poet](/Tarnholm/ris-wiki/wiki/ancillaries-p#poet) · never for 16 of the cultures.

**Effects:** +1 Troop Morale, +1 Influence, -1 Unrest

> An eminent grammarian and poet, he became the librarian of Seleucid king. Euphorion wrote numerous works, both in poetry and prose, relating chiefly to mythological history.

Acquisition is tied to the trait: [Devout](/Tarnholm/ris-wiki/wiki/traits-d#devout).

<details>
<summary>Cultures that never receive it (16)</summary>

[Roman](/Tarnholm/ris-wiki/wiki/cultures-roman) · [Caucasian](/Tarnholm/ris-wiki/wiki/cultures-eastern) · [Anatolian](/Tarnholm/ris-wiki/wiki/cultures-anatolian) · [Iranian](/Tarnholm/ris-wiki/wiki/cultures-iranian) · [Arab](/Tarnholm/ris-wiki/wiki/cultures-arab) · [Indian](/Tarnholm/ris-wiki/wiki/cultures-indian) · [Phoenician](/Tarnholm/ris-wiki/wiki/cultures-carthaginian) · [Libyan](/Tarnholm/ris-wiki/wiki/cultures-libyan) · [Gallic](/Tarnholm/ris-wiki/wiki/cultures-barbarian) · [Germanic](/Tarnholm/ris-wiki/wiki/cultures-germanic) · [Dacian](/Tarnholm/ris-wiki/wiki/cultures-dacian) · [Celtiberian](/Tarnholm/ris-wiki/wiki/cultures-celtiberian) · [Brittonic](/Tarnholm/ris-wiki/wiki/cultures-brittonic) · [Thracian](/Tarnholm/ris-wiki/wiki/cultures-thracian) · [Egyptian](/Tarnholm/ris-wiki/wiki/cultures-egyptian) · [Ethiopian](/Tarnholm/ris-wiki/wiki/cultures-ethiopian)

</details>

<details>
<summary>How it is gained — 1 trigger, at the end of the character's turn</summary>

| When | Chance | Conditions |
|---|---:|---|
| at the end of the character's turn | 40% | `FactionType seleucid and IsFactionLeader and I_TurnNumber >=  50 and I_TurnNumber <=  140 and Trait PublicFaith >= 1` |

</details>

---

### Euripides - Tragedies

<img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/ancillary-icons/scroll.png" alt="" width="44" style="float:right;margin:0 0 .3rem .6rem;border-radius:4px">

**Effects:** +1 Influence

> Euripides was one of the three great tragedians of classical Athens, the other two being Aeschylus and Sophocles. Some ancient scholars attributed ninety-five plays to him but according to the Suda it was ninety-two at most. Of these, eighteen or nineteen have survived complete. He was also unique among the writers of ancient Athens for the sympathy he demonstrated towards all victims of society, including women.[5][9] His conservative male audiences were frequently shocked by the 'heresies' he put into the mouths of characters, such as these words of his heroine Medea.

Acquisition is tied to traits: [Curious about Humanities](/Tarnholm/ris-wiki/wiki/traits-c#curious-about-humanities), [Cultured](/Tarnholm/ris-wiki/wiki/traits-c#cultured).

<details>
<summary>How it is gained — 1 trigger, ending a turn in a settlement</summary>

| When | Chance | Conditions |
|---|---:|---|
| ending a turn in a settlement | 1% | `Trait Interested_Humanities > 1 and RemainingMPPercentage = 100 and Trait Scholarly >= 2 and SettlementBuildingExists >= academy and not FactionwideAncillaryExists Tragedies` |

</details>

---

### Evil Mother-in-Law

<img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/ancillary-icons/older_woman_ancillary.png" alt="" width="44" style="float:right;margin:0 0 .3rem .6rem;border-radius:4px">never alongside [Over-Protective Nanny](/Tarnholm/ris-wiki/wiki/ancillaries-o#over-protective-nanny), [Elderly Spinster "Aunt"](/Tarnholm/ris-wiki/wiki/ancillaries-e#elderly-spinster-aunt), [Overbearing Mother](/Tarnholm/ris-wiki/wiki/ancillaries-o#overbearing-mother).

**Effects:** -1 Influence, -1 Troop Morale

> "And look at the state of you! A disgrace, that's what you are! To think that my daughter ever took up with the likes…"

Acquisition is tied to traits: [Social Drinker](/Tarnholm/ris-wiki/wiki/traits-s#social-drinker), [Likes a Flutter](/Tarnholm/ris-wiki/wiki/traits-l#likes-a-flutter), [Casual Adulterer](/Tarnholm/ris-wiki/wiki/traits-c#casual-adulterer).

<details>
<summary>How it is gained — 1 trigger, on marriage</summary>

| When | Chance | Conditions |
|---|---:|---|
| on marriage | 20% | `Trait Girls >= 1 and Trait Gambling >= 1 and Trait Drink >= 1 and Attribute Command <= 5` |

</details>

---

### Ex Auxillia Commander

<img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/ancillary-icons/veteran_officer.png" alt="" width="44" style="float:right;margin:0 0 .3rem .6rem;border-radius:4px">never alongside [Veteran Centurion](/Tarnholm/ris-wiki/wiki/ancillaries-v#veteran-centurion), [Veteran Warrior](/Tarnholm/ris-wiki/wiki/ancillaries-v#veteran-warrior), [Veteran Officer](/Tarnholm/ris-wiki/wiki/ancillaries-v#veteran-officer) · never for 13 of the cultures.

**Effects:** +1 Command, +1 Combat vs Roman, +1 Influence

> After many years in the service of a Roman Auxillia corp, this man went back home with experience, wealth, prestige and knowledge about Roman tactics, Roman discipline, and, yes!, the Romans' weaknesses.

Acquisition is tied to the trait: [War Chief](/Tarnholm/ris-wiki/wiki/traits-w#war-chief).

<details>
<summary>Cultures that never receive it (13)</summary>

[Egyptian](/Tarnholm/ris-wiki/wiki/cultures-egyptian) · [Ethiopian](/Tarnholm/ris-wiki/wiki/cultures-ethiopian) · [Phoenician](/Tarnholm/ris-wiki/wiki/cultures-carthaginian) · [Libyan](/Tarnholm/ris-wiki/wiki/cultures-libyan) · [Caucasian](/Tarnholm/ris-wiki/wiki/cultures-eastern) · [Anatolian](/Tarnholm/ris-wiki/wiki/cultures-anatolian) · [Iranian](/Tarnholm/ris-wiki/wiki/cultures-iranian) · [Arab](/Tarnholm/ris-wiki/wiki/cultures-arab) · [Indian](/Tarnholm/ris-wiki/wiki/cultures-indian) · [Greek](/Tarnholm/ris-wiki/wiki/cultures-greek) · [Western Hellenistic](/Tarnholm/ris-wiki/wiki/cultures-w_hellenistic) · [Eastern Hellenistic](/Tarnholm/ris-wiki/wiki/cultures-e_hellenistic) · [Roman](/Tarnholm/ris-wiki/wiki/cultures-roman)

</details>

<details>
<summary>How it is gained — 2 triggers, ending a turn in a settlement</summary>

| When | Chance | Conditions |
|---|---:|---|
| ending a turn in a settlement | 3% | `IsGeneral and WorldwideAncillaryExists Marian_Legion_Instructor and SettlementBuildingExists >= proconsuls_palace and Trait Warlord >= 2 and FactionType suebi` |
| ending a turn in a settlement | 3% | `IsGeneral and WorldwideAncillaryExists marius and SettlementBuildingExists >= proconsuls_palace and Trait Warlord >= 2 and FactionType suebi` |

</details>

---

### Ex-Rebel Captain

<img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/ancillary-icons/grizzled_veteran_ancillary.png" alt="" width="44" style="float:right;margin:0 0 .3rem .6rem;border-radius:4px">never alongside [Famous Charioteer](/Tarnholm/ris-wiki/wiki/ancillaries-f#famous-charioteer), [Gladiator](/Tarnholm/ris-wiki/wiki/ancillaries-g#gladiator), [Lanista](/Tarnholm/ris-wiki/wiki/ancillaries-l#lanista) · never for 3 of the cultures.

**Effects:** +1 Command, -1 Personal Security, -1 Combat vs Free Peoples

> He was once the captain of some brigands that you defeated. He so impressed you with his skill, that you pardoned him in exchange his services. Although he now pledges his loyalty to you, are you sure that he can be trusted?

Acquisition is tied to the trait: [No Enemies](/Tarnholm/ris-wiki/wiki/traits-n#no-enemies).

<details>
<summary>Cultures that never receive it (3)</summary>

[Egyptian](/Tarnholm/ris-wiki/wiki/cultures-egyptian) · [Ethiopian](/Tarnholm/ris-wiki/wiki/cultures-ethiopian) · [Roman](/Tarnholm/ris-wiki/wiki/cultures-roman)

</details>

<details>
<summary>How it is gained — 2 triggers, after a battle</summary>

| When | Chance | Conditions |
|---|---:|---|
| after a battle | 2% | `WonBattle and PercentageOfArmyKilled >= 50 and GeneralFoughtFaction slave and not CultureType greek and not CultureType e_hellenistic and not CultureType w_hellenistic and Trait Trusting >= 1 and IsGeneral` |
| after a battle | 2% | `WonBattle and PercentageOfArmyKilled >= 50 and GeneralFoughtFaction slave and FactionType trinovantes and IsGeneral` |

</details>

---

### Exiled Syracusan

<img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/ancillary-icons/greek.png" alt="" width="44" style="float:right;margin:0 0 .3rem .6rem;border-radius:4px">**unique** — one in the world at a time.

**Effects:** +1 Combat vs Greek

> This man was exiled from Syracuse and found refuge in Carthage. Serving the African metropolis as a guest of honor, he has been integrated in the Punic society and now uses the influence he holds over his former city to promote policies of friendship and alliance between Carthage and the main Greek city-states from Sicily.

<details>
<summary>How it is gained — 1 trigger, ending a turn in a settlement</summary>

| When | Chance | Conditions |
|---|---:|---|
| ending a turn in a settlement | 1% | `FactionType carthage and SettlementName Carthage and Attribute Influence > 4 and RandomPercent < 5 and IsGeneral` |

</details>

---

### Exotic Pet

<img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/ancillary-icons/horse_ancillary.png" alt="" width="44" style="float:right;margin:0 0 .3rem .6rem;border-radius:4px">never alongside [Pet Elephant](/Tarnholm/ris-wiki/wiki/ancillaries-p#pet-elephant), [Pet Falcon](/Tarnholm/ris-wiki/wiki/ancillaries-p#pet-falcon), [Pet Persian Cat](/Tarnholm/ris-wiki/wiki/ancillaries-p#pet-persian-cat) · never for 6 of the cultures.

**Effects:** +1 Influence

> "That beast is something I got from a trip deep into Africa. Beware when you get near, as it isn't tamed." A creature from the farthest reaches of Africa, it’s as mysterious as it is dangerous. Just don’t let it bite the ambassador.

Acquisition is tied to the trait: [Self Publicist](/Tarnholm/ris-wiki/wiki/traits-s#self-publicist).

<details>
<summary>Cultures that never receive it (6)</summary>

[Gallic](/Tarnholm/ris-wiki/wiki/cultures-barbarian) · [Germanic](/Tarnholm/ris-wiki/wiki/cultures-germanic) · [Dacian](/Tarnholm/ris-wiki/wiki/cultures-dacian) · [Celtiberian](/Tarnholm/ris-wiki/wiki/cultures-celtiberian) · [Brittonic](/Tarnholm/ris-wiki/wiki/cultures-brittonic) · [Thracian](/Tarnholm/ris-wiki/wiki/cultures-thracian)

</details>

<details>
<summary>How it is gained — 1 trigger, ending a turn in a settlement</summary>

| When | Chance | Conditions |
|---|---:|---|
| ending a turn in a settlement | 2% | `Trait IanR >= 2 and RemainingMPPercentage = 100 and SettlementBuildingExists >= curia` |

</details>

---

### Exotic Slave

<img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/ancillary-icons/young_woman_ancillary.png" alt="" width="44" style="float:right;margin:0 0 .3rem .6rem;border-radius:4px">

**Effects:** -1 Unrest

> Slaves don't have to be useful. Sometimes their mere presence is enough to elevate one’s status

Acquisition is tied to traits: [Casual Adulterer](/Tarnholm/ris-wiki/wiki/traits-c#casual-adulterer), Sane, [Welcoming To Foreigners](/Tarnholm/ris-wiki/wiki/traits-w#welcoming-to-foreigners).

<details>
<summary>How it is gained — 3 triggers, enslave population</summary>

| When | Chance | Conditions |
|---|---:|---|
| enslave population | 2% | `Trait Sane = 0` |
| enslave population | 4% | `Trait Girls > 1` |
| enslave population | 2% | `Trait Xenophilia > 1` |

</details>

---

### Expert Scout

<img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/ancillary-icons/scout.png" alt="" width="44" style="float:right;margin:0 0 .3rem .6rem;border-radius:4px">never alongside [Scout](/Tarnholm/ris-wiki/wiki/ancillaries-s#scout).

**Effects:** +2 Ambush, +2 Line of Sight

> Reading any ground for signs of the enemy is an art learned only by experience. With him at your side, no enemy can hide, and no desert too vast to cross.

Acquisition is tied to the trait: [Good Scout](/Tarnholm/ris-wiki/wiki/traits-g#good-scout).

<details>
<summary>How it is gained — 1 trigger, when a unit is trained in the governed city</summary>

| When | Chance | Conditions |
|---|---:|---|
| when a unit is trained in the governed city | 3% | `TrainedUnitCategory cavalry and Trait Scout >= 1` |

</details>

---

<!-- TEAM-NOTES -- everything below this line is kept when the wiki is re-imported -->

## Team notes

*Nothing yet. Click **Edit** above and write below the line -- it will survive the next import.*
