# Retinue — D

[← all retinue](/Tarnholm/ris-wiki/wiki/ancillaries) · [all traits](/Tarnholm/ris-wiki/wiki/traits) · [wiki index](/Tarnholm/ris-wiki/wiki/README)

**33** retinue members whose name begins with **D**.
[A](/Tarnholm/ris-wiki/wiki/ancillaries-a) · [B](/Tarnholm/ris-wiki/wiki/ancillaries-b) · [C](/Tarnholm/ris-wiki/wiki/ancillaries-c) · **D** · [E](/Tarnholm/ris-wiki/wiki/ancillaries-e) · [F](/Tarnholm/ris-wiki/wiki/ancillaries-f) · [G](/Tarnholm/ris-wiki/wiki/ancillaries-g) · [H](/Tarnholm/ris-wiki/wiki/ancillaries-h) · [I](/Tarnholm/ris-wiki/wiki/ancillaries-i) · [J](/Tarnholm/ris-wiki/wiki/ancillaries-j) · [K](/Tarnholm/ris-wiki/wiki/ancillaries-k) · [L](/Tarnholm/ris-wiki/wiki/ancillaries-l) · [M](/Tarnholm/ris-wiki/wiki/ancillaries-m) · [N](/Tarnholm/ris-wiki/wiki/ancillaries-n) · [O](/Tarnholm/ris-wiki/wiki/ancillaries-o) · [P](/Tarnholm/ris-wiki/wiki/ancillaries-p) · [Q](/Tarnholm/ris-wiki/wiki/ancillaries-q) · [R](/Tarnholm/ris-wiki/wiki/ancillaries-r) · [S](/Tarnholm/ris-wiki/wiki/ancillaries-s) · [T](/Tarnholm/ris-wiki/wiki/ancillaries-t) · [U](/Tarnholm/ris-wiki/wiki/ancillaries-u) · [V](/Tarnholm/ris-wiki/wiki/ancillaries-v) · [W](/Tarnholm/ris-wiki/wiki/ancillaries-w) · [X](/Tarnholm/ris-wiki/wiki/ancillaries-x) · [Y](/Tarnholm/ris-wiki/wiki/ancillaries-y) · [Z](/Tarnholm/ris-wiki/wiki/ancillaries-z)

### Dacian Warlord

<img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/ancillary-icons/sword_ancillary.png" alt="" width="44" style="float:right;margin:0 0 .3rem .6rem;border-radius:4px">never for 14 of the cultures.

**Effects:** +1 Command, +1 Troop Morale, +1 Infantry Command

> This man is seen as a mighty war leader by his people.

<details>
<summary>Cultures that never receive it (14)</summary>

[Scythian](/Tarnholm/ris-wiki/wiki/cultures-scythian) · [Phoenician](/Tarnholm/ris-wiki/wiki/cultures-carthaginian) · [Libyan](/Tarnholm/ris-wiki/wiki/cultures-libyan) · [Caucasian](/Tarnholm/ris-wiki/wiki/cultures-eastern) · [Anatolian](/Tarnholm/ris-wiki/wiki/cultures-anatolian) · [Iranian](/Tarnholm/ris-wiki/wiki/cultures-iranian) · [Arab](/Tarnholm/ris-wiki/wiki/cultures-arab) · [Indian](/Tarnholm/ris-wiki/wiki/cultures-indian) · [Roman](/Tarnholm/ris-wiki/wiki/cultures-roman) · [Greek](/Tarnholm/ris-wiki/wiki/cultures-greek) · [Western Hellenistic](/Tarnholm/ris-wiki/wiki/cultures-w_hellenistic) · [Eastern Hellenistic](/Tarnholm/ris-wiki/wiki/cultures-e_hellenistic) · [Egyptian](/Tarnholm/ris-wiki/wiki/cultures-egyptian) · [Ethiopian](/Tarnholm/ris-wiki/wiki/cultures-ethiopian)

</details>

<details>
<summary>How it is gained — 1 trigger, after a battle</summary>

| When | Chance | Conditions |
|---|---:|---|
| after a battle | 100% | `IsGeneral and WonBattle and BattleSuccess >= clear and I_ConflictType Normal and BattleOdds < 1.5 and PercentageEnemyKilled >= 45 and not IsFactionLeader and not IsFactionHeir and FactionType getae and not FactionwideAnc…` |

</details>

---

### Damophon

<img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/ancillary-icons/sophist.png" alt="" width="44" style="float:right;margin:0 0 .3rem .6rem;border-radius:4px">**unique** — one in the world at a time · never alongside [Sculptor](/Tarnholm/ris-wiki/wiki/ancillaries-s#sculptor), [Specialized Artisan](/Tarnholm/ris-wiki/wiki/ancillaries-s#specialized-artisan).

**Effects:** +1 Influence, +5 Construction

> An ancient Greek sculptor from Messene, who executed many statues for the people of Messene, Megalopolis, Aegium and other cities of Peloponnesus. His statues were acroliths. Damophon also restored Phidias' statue of the Greek god Zeus, which had been damaged in an earthquake.

Acquisition is tied to the trait: [Lover of Beauty](/Tarnholm/ris-wiki/wiki/traits-l#lover-of-beauty).

<details>
<summary>How it is gained — 1 trigger, when a building completes in the governed city</summary>

| When | Chance | Conditions |
|---|---:|---|
| when a building completes in the governed city | 40% | `not CultureType barbarian and not CultureType celtiberian and not CultureType brittonic and not CultureType germanic and not CultureType dacian and not CultureType thracian and not CultureType scythian and IsGeneral and …` |

</details>

---

### Dancer

<img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/ancillary-icons/young_woman_ancillary.png" alt="" width="44" style="float:right;margin:0 0 .3rem .6rem;border-radius:4px">never alongside [Dancer](/Tarnholm/ris-wiki/wiki/ancillaries-d#dancer-dancer2).

**Effects:** +2 Subterfuge

> A true professional who knows how to keep even the most battle-hardened generals entertained… or distracted.

<details>
<summary>How it is gained — 1 trigger, ending a turn in a settlement</summary>

| When | Chance | Conditions |
|---|---:|---|
| ending a turn in a settlement | 4% | `SettlementBuildingExists >= brewery and RemainingMPPercentage = 100 and not IsGeneral and not AgentType = family and not AgentType = diplomat and not AgentType = admiral and not AgentType = merchant` |

</details>

---

### Dancer (dancer2)

<img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/ancillary-icons/young_woman_ancillary.png" alt="" width="44" style="float:right;margin:0 0 .3rem .6rem;border-radius:4px">never alongside [Dancer](/Tarnholm/ris-wiki/wiki/ancillaries-d#dancer).

**Effects:** +2 Subterfuge

> With her by his side, any man can forget the horrors of war. Some say she dances like the Muses themselves, others… well, they’re too busy watching to comment.

<details>
<summary>How it is gained — 1 trigger, ending a turn in a settlement</summary>

| When | Chance | Conditions |
|---|---:|---|
| ending a turn in a settlement | 3% | `SettlementBuildingExists = bardic_circle and RemainingMPPercentage = 100 and not IsGeneral and not AgentType = family and not AgentType = diplomat and not AgentType = admiral and not AgentType = merchant` |

</details>

---

### Debt Slave

<img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/ancillary-icons/slave_ancillary.png" alt="" width="44" style="float:right;margin:0 0 .3rem .6rem;border-radius:4px">never alongside [Educated Slave](/Tarnholm/ris-wiki/wiki/ancillaries-e#educated-slave), [Talented Slave](/Tarnholm/ris-wiki/wiki/ancillaries-t#talented-slave) · never for 6 of the cultures.

**Effects:** +1 Influence, +1 Trading

> Some people become slaves due to their debt, but being merely a slave cannot pay off their debt though, they still have to pay it off with their labour.

Acquisition is tied to traits: [Lenient Judge](/Tarnholm/ris-wiki/wiki/traits-l#lenient-judge), [Wealthy](/Tarnholm/ris-wiki/wiki/traits-w#wealthy).

<details>
<summary>Cultures that never receive it (6)</summary>

[Gallic](/Tarnholm/ris-wiki/wiki/cultures-barbarian) · [Germanic](/Tarnholm/ris-wiki/wiki/cultures-germanic) · [Dacian](/Tarnholm/ris-wiki/wiki/cultures-dacian) · [Celtiberian](/Tarnholm/ris-wiki/wiki/cultures-celtiberian) · [Brittonic](/Tarnholm/ris-wiki/wiki/cultures-brittonic) · [Thracian](/Tarnholm/ris-wiki/wiki/cultures-thracian)

</details>

<details>
<summary>How it is gained — 3 triggers, ending a turn in a settlement</summary>

| When | Chance | Conditions |
|---|---:|---|
| ending a turn in a settlement | 2% | `Trait LenientJustice >= 1 and RemainingMPPercentage = 100 and SettlementBuildingExists >= forum and SettlementBuildingExists >= city_plumbing` |
| ending a turn in a settlement | 2% | `Trait LenientJustice >= 1 and RemainingMPPercentage = 100 and SettlementBuildingExists >= forum and SettlementBuildingExists >= silk_2` |
| ending a turn in a settlement | 2% | `Trait Wealthy >= 1 and RemainingMPPercentage = 100 and SettlementBuildingExists > forum` |

</details>

---

### Deceneus

<img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/ancillary-icons/mystic_ancillary.png" alt="" width="44" style="float:right;margin:0 0 .3rem .6rem;border-radius:4px">**unique** — one in the world at a time · never alongside [Priest of Zalmoxis](/Tarnholm/ris-wiki/wiki/ancillaries-priesthoods#the-priesthoods), [Wise Man](/Tarnholm/ris-wiki/wiki/ancillaries-w#wise-man) · never for 13 of the cultures.

**Effects:** +1 Management, +1 Influence, +2 Training Units, +4 Mining, -1 Squalor

> The greatest priest of Zalmoxis and adviser of Burebista(70 BC - 44 BC), who held "almost royal powers" and taught the Dacians the belagines laws, ethics and sciences, including physics and astronomy, philosophy, given as the lawgiver of the Goths.

Acquisition is tied to the trait: [War Chief](/Tarnholm/ris-wiki/wiki/traits-w#war-chief).

<details>
<summary>Cultures that never receive it (13)</summary>

[Greek](/Tarnholm/ris-wiki/wiki/cultures-greek) · [Western Hellenistic](/Tarnholm/ris-wiki/wiki/cultures-w_hellenistic) · [Eastern Hellenistic](/Tarnholm/ris-wiki/wiki/cultures-e_hellenistic) · [Caucasian](/Tarnholm/ris-wiki/wiki/cultures-eastern) · [Anatolian](/Tarnholm/ris-wiki/wiki/cultures-anatolian) · [Iranian](/Tarnholm/ris-wiki/wiki/cultures-iranian) · [Arab](/Tarnholm/ris-wiki/wiki/cultures-arab) · [Indian](/Tarnholm/ris-wiki/wiki/cultures-indian) · [Phoenician](/Tarnholm/ris-wiki/wiki/cultures-carthaginian) · [Libyan](/Tarnholm/ris-wiki/wiki/cultures-libyan) · [Egyptian](/Tarnholm/ris-wiki/wiki/cultures-egyptian) · [Ethiopian](/Tarnholm/ris-wiki/wiki/cultures-ethiopian) · [Roman](/Tarnholm/ris-wiki/wiki/cultures-roman)

</details>

<details>
<summary>How it is gained — 1 trigger, ending a turn in a settlement</summary>

| When | Chance | Conditions |
|---|---:|---|
| ending a turn in a settlement | 40% | `IsGeneral and RemainingMPPercentage = 100 and CultureType dacian and I_TurnNumber >=  380 and I_TurnNumber <=  472 and Trait Warlord >= 3` |

</details>

---

### Decimus Silanus

<img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/ancillary-icons/scribe_ancillary.png" alt="" width="44" style="float:right;margin:0 0 .3rem .6rem;border-radius:4px">**unique** — one in the world at a time · never alongside [Berber Turncoat](/Tarnholm/ris-wiki/wiki/ancillaries-b#berber-turncoat), [Librarian](/Tarnholm/ris-wiki/wiki/ancillaries-l#librarian) · never for 18 of the cultures.

**Effects:** +1 Combat vs Phoenician, +1 Farming

> An Roman from a noble family and was an expert in Punic language and literature. He compiled many punic literature include Mago’s treatise on agriculture…known what enemy think is the first step to known their weakness.

Acquisition is tied to the trait: [Despises Carthaginians](/Tarnholm/ris-wiki/wiki/traits-fears-and-hatreds#the-traits).

<details>
<summary>Cultures that never receive it (18)</summary>

[Greek](/Tarnholm/ris-wiki/wiki/cultures-greek) · [Western Hellenistic](/Tarnholm/ris-wiki/wiki/cultures-w_hellenistic) · [Eastern Hellenistic](/Tarnholm/ris-wiki/wiki/cultures-e_hellenistic) · [Caucasian](/Tarnholm/ris-wiki/wiki/cultures-eastern) · [Anatolian](/Tarnholm/ris-wiki/wiki/cultures-anatolian) · [Iranian](/Tarnholm/ris-wiki/wiki/cultures-iranian) · [Arab](/Tarnholm/ris-wiki/wiki/cultures-arab) · [Indian](/Tarnholm/ris-wiki/wiki/cultures-indian) · [Phoenician](/Tarnholm/ris-wiki/wiki/cultures-carthaginian) · [Libyan](/Tarnholm/ris-wiki/wiki/cultures-libyan) · [Gallic](/Tarnholm/ris-wiki/wiki/cultures-barbarian) · [Germanic](/Tarnholm/ris-wiki/wiki/cultures-germanic) · [Dacian](/Tarnholm/ris-wiki/wiki/cultures-dacian) · [Celtiberian](/Tarnholm/ris-wiki/wiki/cultures-celtiberian) · [Brittonic](/Tarnholm/ris-wiki/wiki/cultures-brittonic) · [Thracian](/Tarnholm/ris-wiki/wiki/cultures-thracian) · [Egyptian](/Tarnholm/ris-wiki/wiki/cultures-egyptian) · [Ethiopian](/Tarnholm/ris-wiki/wiki/cultures-ethiopian)

</details>

<details>
<summary>How it is gained — 1 trigger, at the end of the character's turn</summary>

| When | Chance | Conditions |
|---|---:|---|
| at the end of the character's turn | 40% | `EndedInSettlement and RemainingMPPercentage = 100 and SettlementBuildingExists >= scriptorium and IsGeneral and I_TurnNumber >=  200 and I_TurnNumber <=  300 and not Trait HatesCarthaginian >= 1` |

</details>

---

### Decorated Hero

<img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/ancillary-icons/italic_soldier_ancillary.png" alt="" width="44" style="float:right;margin:0 0 .3rem .6rem;border-radius:4px">never alongside [Famous Warrior](/Tarnholm/ris-wiki/wiki/ancillaries-f#famous-warrior) · never for 8 of the cultures.

**Effects:** +3 Training Units, +1 Influence

> His deeds on the battlefield are legendary. Your own? Well, with him standing beside you, they don’t really need to be. Let his glory be your shield!

Acquisition is tied to the trait: [Scandalous Favoritism](/Tarnholm/ris-wiki/wiki/traits-s#scandalous-favoritism).

<details>
<summary>Cultures that never receive it (8)</summary>

[Gallic](/Tarnholm/ris-wiki/wiki/cultures-barbarian) · [Germanic](/Tarnholm/ris-wiki/wiki/cultures-germanic) · [Dacian](/Tarnholm/ris-wiki/wiki/cultures-dacian) · [Celtiberian](/Tarnholm/ris-wiki/wiki/cultures-celtiberian) · [Brittonic](/Tarnholm/ris-wiki/wiki/cultures-brittonic) · [Thracian](/Tarnholm/ris-wiki/wiki/cultures-thracian) · [Scythian](/Tarnholm/ris-wiki/wiki/cultures-scythian) · [Illyrian](/Tarnholm/ris-wiki/wiki/cultures-illyrian)

</details>

<details>
<summary>How it is gained — 2 triggers, after a battle</summary>

| When | Chance | Conditions |
|---|---:|---|
| after a battle | 5% | `WonBattle and PercentageOfArmyKilled > 30 and PercentageEnemyKilled > 35 and IsGeneral` |
| after a battle | 5% | `WonBattle and PercentageOfArmyKilled > 30 and PercentageEnemyKilled > 35 and Trait Favoritism >= 1` |

</details>

---

### Deimachus

<img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/ancillary-icons/sophist_old.png" alt="" width="44" style="float:right;margin:0 0 .3rem .6rem;border-radius:4px">**unique** — one in the world at a time · never alongside [Negotiator](/Tarnholm/ris-wiki/wiki/ancillaries-n#negotiator), [Senior Envoy](/Tarnholm/ris-wiki/wiki/ancillaries-s#senior-envoy) · never for 16 of the cultures.

**Effects:** +1 Combat vs Caucasian, +1 Influence

> A Greek of the Seleucid Empire. He became an ambassador to the court of Bindusara "Amitragata", son of Chandragupta Maurya, in Pataliputra in India. So if you want to known about India, then ask him.

Acquisition is tied to the trait: [Fluent Speaker](/Tarnholm/ris-wiki/wiki/traits-f#fluent-speaker).

<details>
<summary>Cultures that never receive it (16)</summary>

[Roman](/Tarnholm/ris-wiki/wiki/cultures-roman) · [Caucasian](/Tarnholm/ris-wiki/wiki/cultures-eastern) · [Anatolian](/Tarnholm/ris-wiki/wiki/cultures-anatolian) · [Iranian](/Tarnholm/ris-wiki/wiki/cultures-iranian) · [Arab](/Tarnholm/ris-wiki/wiki/cultures-arab) · [Indian](/Tarnholm/ris-wiki/wiki/cultures-indian) · [Phoenician](/Tarnholm/ris-wiki/wiki/cultures-carthaginian) · [Libyan](/Tarnholm/ris-wiki/wiki/cultures-libyan) · [Gallic](/Tarnholm/ris-wiki/wiki/cultures-barbarian) · [Germanic](/Tarnholm/ris-wiki/wiki/cultures-germanic) · [Dacian](/Tarnholm/ris-wiki/wiki/cultures-dacian) · [Celtiberian](/Tarnholm/ris-wiki/wiki/cultures-celtiberian) · [Brittonic](/Tarnholm/ris-wiki/wiki/cultures-brittonic) · [Thracian](/Tarnholm/ris-wiki/wiki/cultures-thracian) · [Egyptian](/Tarnholm/ris-wiki/wiki/cultures-egyptian) · [Ethiopian](/Tarnholm/ris-wiki/wiki/cultures-ethiopian)

</details>

<details>
<summary>How it is gained — 1 trigger, at the end of the character's turn</summary>

| When | Chance | Conditions |
|---|---:|---|
| at the end of the character's turn | 40% | `EndedInSettlement and RemainingMPPercentage = 100 and SettlementBuildingExists >= proconsuls_palace and FactionType seleucid and IsGeneral and I_TurnNumber >=  1 and I_TurnNumber <=  30 and Trait RhetoricSkill >= 1 and A…` |

</details>

---

### Demetrius of Pharos

<img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/ancillary-icons/grizzled_veteran_greek.png" alt="" width="44" style="float:right;margin:0 0 .3rem .6rem;border-radius:4px">**unique** — one in the world at a time · never alongside [Powerful Adviser](/Tarnholm/ris-wiki/wiki/ancillaries-p#powerful-adviser), [Merchant](/Tarnholm/ris-wiki/wiki/ancillaries-m#merchant) · never for 16 of the cultures.

**Effects:** +10 Looting, -20 Trading, +20 Tax Collection, +2 Unrest, -2 Law

> A Greek governor, and pirate from Illyria and later became a trusted councilor at the court of Macedonia. His influence for king drive him to tyrannical behaviour.

Acquisition is tied to the trait: [Benevolent Ruler](/Tarnholm/ris-wiki/wiki/traits-b#benevolent-ruler).

<details>
<summary>Cultures that never receive it (16)</summary>

[Roman](/Tarnholm/ris-wiki/wiki/cultures-roman) · [Caucasian](/Tarnholm/ris-wiki/wiki/cultures-eastern) · [Anatolian](/Tarnholm/ris-wiki/wiki/cultures-anatolian) · [Iranian](/Tarnholm/ris-wiki/wiki/cultures-iranian) · [Arab](/Tarnholm/ris-wiki/wiki/cultures-arab) · [Indian](/Tarnholm/ris-wiki/wiki/cultures-indian) · [Phoenician](/Tarnholm/ris-wiki/wiki/cultures-carthaginian) · [Libyan](/Tarnholm/ris-wiki/wiki/cultures-libyan) · [Gallic](/Tarnholm/ris-wiki/wiki/cultures-barbarian) · [Germanic](/Tarnholm/ris-wiki/wiki/cultures-germanic) · [Dacian](/Tarnholm/ris-wiki/wiki/cultures-dacian) · [Celtiberian](/Tarnholm/ris-wiki/wiki/cultures-celtiberian) · [Brittonic](/Tarnholm/ris-wiki/wiki/cultures-brittonic) · [Thracian](/Tarnholm/ris-wiki/wiki/cultures-thracian) · [Egyptian](/Tarnholm/ris-wiki/wiki/cultures-egyptian) · [Ethiopian](/Tarnholm/ris-wiki/wiki/cultures-ethiopian)

</details>

<details>
<summary>How it is gained — 1 trigger, at the end of the character's turn</summary>

| When | Chance | Conditions |
|---|---:|---|
| at the end of the character's turn | 40% | `FactionType antigonid and IsFactionLeader and Trait KindRuler < 1 and I_TurnNumber >=  62 and I_TurnNumber <=  132` |

</details>

---

### Demosthene - Discourses of Aristophanes

<img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/ancillary-icons/scroll.png" alt="" width="44" style="float:right;margin:0 0 .3rem .6rem;border-radius:4px">

**Effects:** +1 Influence

> Demosthenes was a prominent Greek statesman and orator of ancient Athens. His orations constitute a significant expression of contemporary Athenian intellectual prowess and provide an insight into the politics and culture of ancient Greece during the 4th century BC.

Acquisition is tied to traits: [Curious about Humanities](/Tarnholm/ris-wiki/wiki/traits-c#curious-about-humanities), [Cultured](/Tarnholm/ris-wiki/wiki/traits-c#cultured).

<details>
<summary>How it is gained — 1 trigger, ending a turn in a settlement</summary>

| When | Chance | Conditions |
|---|---:|---|
| ending a turn in a settlement | 1% | `Trait Interested_Humanities > 1 and RemainingMPPercentage = 100 and Trait Scholarly >= 2 and SettlementBuildingExists >= academy and not FactionwideAncillaryExists Discourses` |

</details>

---

### Dihqan

<img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/ancillary-icons/grizzled_veteran_ancillary.png" alt="" width="44" style="float:right;margin:0 0 .3rem .6rem;border-radius:4px">never alongside [Azat](/Tarnholm/ris-wiki/wiki/ancillaries-a#azat), [Pahlavan](/Tarnholm/ris-wiki/wiki/ancillaries-p#pahlavan), [Pahlavan Master](/Tarnholm/ris-wiki/wiki/ancillaries-p#pahlavan-master) · never for 14 of the cultures.

**Effects:** +1 Farming, +1 Bodyguard Valour

> This minor noble takes care of his village in peace time, and joins the army as a knight during war.

<details>
<summary>Cultures that never receive it (14)</summary>

[Gallic](/Tarnholm/ris-wiki/wiki/cultures-barbarian) · [Germanic](/Tarnholm/ris-wiki/wiki/cultures-germanic) · [Dacian](/Tarnholm/ris-wiki/wiki/cultures-dacian) · [Celtiberian](/Tarnholm/ris-wiki/wiki/cultures-celtiberian) · [Brittonic](/Tarnholm/ris-wiki/wiki/cultures-brittonic) · [Thracian](/Tarnholm/ris-wiki/wiki/cultures-thracian) · [Phoenician](/Tarnholm/ris-wiki/wiki/cultures-carthaginian) · [Libyan](/Tarnholm/ris-wiki/wiki/cultures-libyan) · [Egyptian](/Tarnholm/ris-wiki/wiki/cultures-egyptian) · [Ethiopian](/Tarnholm/ris-wiki/wiki/cultures-ethiopian) · [Roman](/Tarnholm/ris-wiki/wiki/cultures-roman) · [Greek](/Tarnholm/ris-wiki/wiki/cultures-greek) · [Western Hellenistic](/Tarnholm/ris-wiki/wiki/cultures-w_hellenistic) · [Eastern Hellenistic](/Tarnholm/ris-wiki/wiki/cultures-e_hellenistic)

</details>

_No trigger in the file grants this — it comes from the campaign script or an event, and is listed here because the game still shows it when it arrives._

---

### Diodorus Siculus

<img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/ancillary-icons/mercenary_spartiate.png" alt="" width="44" style="float:right;margin:0 0 .3rem .6rem;border-radius:4px">**unique** — one in the world at a time · never alongside [Historian](/Tarnholm/ris-wiki/wiki/ancillaries-h#historian), [Librarian](/Tarnholm/ris-wiki/wiki/ancillaries-l#librarian).

**Effects:** +1 Command, +1 Management

> A Greek historian who wrote a universal history that was called Bibliotheca historica "Historical Library", consisted of forty books. It contain tales from the mythic age of both Hellenic and non Hellenic peoples, describe the history and culture of Ancient Egypt, of Mesopotamia, India, Scythia, and Arabia, North Africa, Greece, and Europe, and event from Trojan war to the lated Roman Republic era.

<details>
<summary>How it is gained — 1 trigger, ending a turn in a settlement</summary>

| When | Chance | Conditions |
|---|---:|---|
| ending a turn in a settlement | 40% | `IsGeneral and RemainingMPPercentage = 100 and SettlementBuildingExists >= ludus_magnus and not CultureType barbarian and not CultureType celtiberian and not CultureType brittonic and not CultureType germanic and not Cult…` |

</details>

---

### Diogenes of Babylon

<img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/ancillary-icons/philosopher2.png" alt="" width="44" style="float:right;margin:0 0 .3rem .6rem;border-radius:4px">**unique** — one in the world at a time · never alongside [Philosopher](/Tarnholm/ris-wiki/wiki/ancillaries-p#philosopher), [Dubious Judge](/Tarnholm/ris-wiki/wiki/ancillaries-d#dubious-judge).

**Effects:** +1 Management, +5 Bribe Resistance

> A Stoic philosopher and the head of the Stoic school in Athens, he was one of three philosophers sent to Rome in 155 BC. Among his pupils were Panaetius and Antipater of Tarsus who succeeded him as scholarch. Cicero calls Diogenes "a great and important Stoic."

Acquisition is tied to the trait: [Restrained](/Tarnholm/ris-wiki/wiki/traits-r#restrained).

<details>
<summary>How it is gained — 2 triggers, at the end of the character's turn</summary>

| When | Chance | Conditions |
|---|---:|---|
| at the end of the character's turn | 40% | `EndedInSettlement and RemainingMPPercentage = 100 and SettlementBuildingExists >= academy and not CultureType barbarian and not CultureType celtiberian and not CultureType brittonic and not CultureType germanic and not C…` |
| at the end of the character's turn | 40% | `EndedInSettlement and RemainingMPPercentage = 100 and SettlementBuildingExists >= academy and not CultureType barbarian and not CultureType celtiberian and not CultureType brittonic and not CultureType germanic and not C…` |

</details>

---

### Diogenes' Pot

<img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/ancillary-icons/diogenes_jar.png" alt="" width="44" style="float:right;margin:0 0 .3rem .6rem;border-radius:4px">**unique** — one in the world at a time · never alongside [Philosopher](/Tarnholm/ris-wiki/wiki/ancillaries-p#philosopher).

**Effects:** -1 Unrest

> This large pot was found abandoned in the streets of a Corinthian suburb, inhabited by stray dogs. All that remains inside is a dirty, smelly blanket. Yet, it is believed to be the very jar used by Diogenes of Sinope! Despite its mangy exterior, it somehow entices... Oh to lounge in the sun without a care in the world. Even the mightiest of kings think of it sometimes...

<details>
<summary>How it is gained — 1 trigger, at the end of the character's turn</summary>

| When | Chance | Conditions |
|---|---:|---|
| at the end of the character's turn | 2% | `EndedInSettlement and RemainingMPPercentage = 100 and SettlementBuildingExists >= academy and ( CultureType greek or CultureType w_hellenistic or CultureType e_hellenistic ) and IsGeneral and I_TurnNumber >=  1 and I_Tur…` |

</details>

---

### Dioiketes

<img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/ancillary-icons/doctor_old.png" alt="" width="44" style="float:right;margin:0 0 .3rem .6rem;border-radius:4px">never alongside [Oikonomos](/Tarnholm/ris-wiki/wiki/ancillaries-o#oikonomos), [Bibliophylax](/Tarnholm/ris-wiki/wiki/ancillaries-b#bibliophylax), [Chaldean](/Tarnholm/ris-wiki/wiki/ancillaries-c#chaldean) · never for 17 of the cultures.

**Effects:** +1 Management, +1 Influence, +2 Loyalty

> A dioiketes is the head of the government in Alexandria under the king of Ptolemaic Egypt. Infinite sheets and rolls of petitions and questions were delivered everyday to the office of the dioiketes. And everyday, infinite sheets and rolls of instructions and answers were sent out.

Acquisition is tied to the trait: [Rebellious](/Tarnholm/ris-wiki/wiki/traits-r#rebellious).

<details>
<summary>Cultures that never receive it (17)</summary>

[Gallic](/Tarnholm/ris-wiki/wiki/cultures-barbarian) · [Germanic](/Tarnholm/ris-wiki/wiki/cultures-germanic) · [Dacian](/Tarnholm/ris-wiki/wiki/cultures-dacian) · [Celtiberian](/Tarnholm/ris-wiki/wiki/cultures-celtiberian) · [Brittonic](/Tarnholm/ris-wiki/wiki/cultures-brittonic) · [Thracian](/Tarnholm/ris-wiki/wiki/cultures-thracian) · [Phoenician](/Tarnholm/ris-wiki/wiki/cultures-carthaginian) · [Libyan](/Tarnholm/ris-wiki/wiki/cultures-libyan) · [Caucasian](/Tarnholm/ris-wiki/wiki/cultures-eastern) · [Anatolian](/Tarnholm/ris-wiki/wiki/cultures-anatolian) · [Iranian](/Tarnholm/ris-wiki/wiki/cultures-iranian) · [Arab](/Tarnholm/ris-wiki/wiki/cultures-arab) · [Indian](/Tarnholm/ris-wiki/wiki/cultures-indian) · [Roman](/Tarnholm/ris-wiki/wiki/cultures-roman) · [Greek](/Tarnholm/ris-wiki/wiki/cultures-greek) · [Western Hellenistic](/Tarnholm/ris-wiki/wiki/cultures-w_hellenistic) · [Eastern Hellenistic](/Tarnholm/ris-wiki/wiki/cultures-e_hellenistic)

</details>

<details>
<summary>How it is gained — 1 trigger, at the end of the character's turn</summary>

| When | Chance | Conditions |
|---|---:|---|
| at the end of the character's turn | 10% | `FactionType ptolemaic and IsGeneral and not IsFactionHeir and not IsFactionLeader and Attribute Influence > 5 and Attribute Management > 3 and I_NumberOfSettlements ptolemaic > 30 and I_SettlementOwner Alexandria = ptole…` |

</details>

---

### Dionysius of Cyrene

<img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/ancillary-icons/philosopher2.png" alt="" width="44" style="float:right;margin:0 0 .3rem .6rem;border-radius:4px">**unique** — one in the world at a time · never alongside [Philosopher](/Tarnholm/ris-wiki/wiki/ancillaries-p#philosopher), [Mathematician](/Tarnholm/ris-wiki/wiki/ancillaries-m#mathematician).

**Effects:** +1 Law, +10 Trading

> A Stoic philosopher and mathematician. He was a pupil of Diogenes of Babylon and Antipater of Tarsus. He was famed as a mathematician, and he is probably the Dionysius whose arguments are attacked by Philodemus in his book On Signs, where Dionysius is reported as arguing that the Sun must be very large because it reappears slowly from behind an obstruction.

Acquisition is tied to the trait: [Restrained](/Tarnholm/ris-wiki/wiki/traits-r#restrained).

<details>
<summary>How it is gained — 2 triggers, at the end of the character's turn</summary>

| When | Chance | Conditions |
|---|---:|---|
| at the end of the character's turn | 40% | `EndedInSettlement and RemainingMPPercentage = 100 and SettlementBuildingExists >= academy and not CultureType barbarian and not CultureType celtiberian and not CultureType brittonic and not CultureType germanic and not C…` |
| at the end of the character's turn | 40% | `EndedInSettlement and RemainingMPPercentage = 100 and SettlementBuildingExists >= academy and not CultureType barbarian and not CultureType celtiberian and not CultureType brittonic and not CultureType germanic and not C…` |

</details>

---

### Dionysius Thrax

<img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/ancillary-icons/intrepid_explorer.png" alt="" width="44" style="float:right;margin:0 0 .3rem .6rem;border-radius:4px">**unique** — one in the world at a time · never alongside [Wise Mentor](/Tarnholm/ris-wiki/wiki/ancillaries-w#wise-mentor), [Tutor](/Tarnholm/ris-wiki/wiki/ancillaries-t#tutor).

**Effects:** +1 Influence, +1 Law

> A Hellenistic era Greek grammarian, he wrote the first extant grammar of Greek, "Art of Grammar". It concerns itself primarily with a morphological description of Greek, lacking any treatment of syntax.

Acquisition is tied to the trait: [Fluent Speaker](/Tarnholm/ris-wiki/wiki/traits-f#fluent-speaker).

<details>
<summary>How it is gained — 2 triggers, at the end of the character's turn</summary>

| When | Chance | Conditions |
|---|---:|---|
| at the end of the character's turn | 40% | `EndedInSettlement and RemainingMPPercentage = 100 and SettlementBuildingExists >= scriptorium and not CultureType barbarian and not CultureType celtiberian and not CultureType brittonic and not CultureType germanic and n…` |
| at the end of the character's turn | 40% | `EndedInSettlement and RemainingMPPercentage = 100 and SettlementBuildingExists >= scriptorium and not CultureType barbarian and not CultureType celtiberian and not CultureType brittonic and not CultureType germanic and n…` |

</details>

---

### Diophanes of Nicaea

<img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/ancillary-icons/intrepid_explorer.png" alt="" width="44" style="float:right;margin:0 0 .3rem .6rem;border-radius:4px">**unique** — one in the world at a time · never alongside [Agriculturalist](/Tarnholm/ris-wiki/wiki/ancillaries-a#agriculturalist), [Ptolemaic Farming Advisor](/Tarnholm/ris-wiki/wiki/ancillaries-p#ptolemaic-farming-advisor).

**Effects:** +1 Farming

> An Greek agricultural writer. Diophanes abridged into six books the very lengthy farming manual. Both works were entitled Georgika "Agriculture".

Acquisition is tied to the trait: [Grower](/Tarnholm/ris-wiki/wiki/traits-g#grower).

<details>
<summary>How it is gained — 1 trigger, at the end of the character's turn</summary>

| When | Chance | Conditions |
|---|---:|---|
| at the end of the character's turn | 40% | `EndedInSettlement and RemainingMPPercentage = 100 and SettlementBuildingExists >= academy and not CultureType barbarian and not CultureType celtiberian and not CultureType brittonic and not CultureType germanic and not C…` |

</details>

---

### Discourses by Isocrates

<img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/ancillary-icons/scroll.png" alt="" width="44" style="float:right;margin:0 0 .3rem .6rem;border-radius:4px">never alongside [Aristotle - Organon](/Tarnholm/ris-wiki/wiki/ancillaries-a#aristotle-organon), [Aristotle - Nicomachic](/Tarnholm/ris-wiki/wiki/ancillaries-a#aristotle-nicomachic).

**Effects:** +1 Influence, +1 Management

> Isocrates, an ancient Greek rhetorician, was one of the ten Attic orators. Among the most influential Greek rhetoricians of his time, Isocrates made many contributions to rhetoric and education through his teaching and written works. Unlike most rhetoric schools of the time, which were taught by itinerant sophists, Isocrates defined himself with his treatise Against the Sophists. This polemic was written to explain and advertise the reasoning and educational principles behind his newly-opened school. He promoted his broad-based education by speaking against two types of teachers: the Eristics, who disputed about theoretical and ethical matters, and the Sophists, who taught political debate techniques.

Acquisition is tied to the trait: [Curious about Humanities](/Tarnholm/ris-wiki/wiki/traits-c#curious-about-humanities).

<details>
<summary>How it is gained — 1 trigger, ending a turn in a settlement</summary>

| When | Chance | Conditions |
|---|---:|---|
| ending a turn in a settlement | 1% | `Trait Interested_Humanities > 0 and RemainingMPPercentage = 100 and SettlementBuildingExists >= academy and not FactionwideAncillaryExists Isocrates and IsGeneral` |

</details>

---

### Discreet Herbalist

<img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/ancillary-icons/hooded_figure_ancillary.png" alt="" width="44" style="float:right;margin:0 0 .3rem .6rem;border-radius:4px">never alongside [Beggar](/Tarnholm/ris-wiki/wiki/ancillaries-b#beggar), [Silent Guide](/Tarnholm/ris-wiki/wiki/ancillaries-s#silent-guide), [Potter's Apprentice](/Tarnholm/ris-wiki/wiki/ancillaries-p#potter-s-apprentice).

**Effects:** +1 Subterfuge

> Not your average healer, this herbalist’s remedies have the power to gently calm a guard or silence a sentinel permanently.

Acquisition is tied to the trait: [Sneaky](/Tarnholm/ris-wiki/wiki/traits-agents#sneaky).

<details>
<summary>How it is gained — 1 trigger, ending a turn in a settlement</summary>

| When | Chance | Conditions |
|---|---:|---|
| ending a turn in a settlement | 1% | `SettlementBuildingExists >= market and RemainingMPPercentage = 100 and Trait GoodSpy > 2 and AgentType = spy` |

</details>

---

### Diviciacus

<img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/ancillary-icons/mystic_ancillary.png" alt="" width="44" style="float:right;margin:0 0 .3rem .6rem;border-radius:4px">**unique** — one in the world at a time · never alongside [Druid](/Tarnholm/ris-wiki/wiki/ancillaries-d#druid), [Druid](/Tarnholm/ris-wiki/wiki/ancillaries-d#druid-druid2) · never for 12 of the cultures.

**Effects:** +1 Command, -1 Combat vs Roman, +1 Influence, +1 Troop Morale, +10 Battle Surgery, +1 Health

> The only druid from Antiquity whose existence is historically attested. He was a guest of Cicero, who spoke of his knowledge of divination, astronomy and natural philosophy. He also noted in particular skills as a diplomat and friend of romans.

Acquisition is tied to the trait: [Lone Wolf](/Tarnholm/ris-wiki/wiki/traits-l#lone-wolf).

<details>
<summary>Cultures that never receive it (12)</summary>

[Greek](/Tarnholm/ris-wiki/wiki/cultures-greek) · [Western Hellenistic](/Tarnholm/ris-wiki/wiki/cultures-w_hellenistic) · [Eastern Hellenistic](/Tarnholm/ris-wiki/wiki/cultures-e_hellenistic) · [Caucasian](/Tarnholm/ris-wiki/wiki/cultures-eastern) · [Anatolian](/Tarnholm/ris-wiki/wiki/cultures-anatolian) · [Iranian](/Tarnholm/ris-wiki/wiki/cultures-iranian) · [Arab](/Tarnholm/ris-wiki/wiki/cultures-arab) · [Indian](/Tarnholm/ris-wiki/wiki/cultures-indian) · [Phoenician](/Tarnholm/ris-wiki/wiki/cultures-carthaginian) · [Libyan](/Tarnholm/ris-wiki/wiki/cultures-libyan) · [Egyptian](/Tarnholm/ris-wiki/wiki/cultures-egyptian) · [Ethiopian](/Tarnholm/ris-wiki/wiki/cultures-ethiopian)

</details>

<details>
<summary>How it is gained — 1 trigger, ending a turn in a settlement</summary>

| When | Chance | Conditions |
|---|---:|---|
| ending a turn in a settlement | 40% | `IsGeneral and RemainingMPPercentage = 100 and not FactionType suebi and not FactionType getae and not FactionType arevaci and not FactionType siraces and SettlementBuildingExists = proconsuls_palace and I_TurnNumber >=  …` |

</details>

---

### Doctor

<img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/ancillary-icons/doctor.png" alt="" width="44" style="float:right;margin:0 0 .3rem .6rem;border-radius:4px">never alongside [Chirugeon](/Tarnholm/ris-wiki/wiki/ancillaries-c#chirugeon).

**Effects:** +1 Fertility, +10 Battle Surgery

> Medical care is always a sound investment, at least until the patient dies...

Acquisition is tied to traits: [Likes Sciences](/Tarnholm/ris-wiki/wiki/traits-l#likes-sciences), NaturalIntelligence, [Cultured](/Tarnholm/ris-wiki/wiki/traits-c#cultured), [Lightly Wounded](/Tarnholm/ris-wiki/wiki/traits-l#lightly-wounded).

<details>
<summary>How it is gained — 9 triggers, ending a turn in a settlement</summary>

| When | Chance | Conditions |
|---|---:|---|
| ending a turn in a settlement | 1% | `Trait NaturalIntelligence >= 4 and RemainingMPPercentage = 100 and SettlementBuildingExists >= academy and RandomPercent < 10` |
| ending a turn in a settlement | 1% | `Trait Wounded >= 3 and RemainingMPPercentage = 100 and SettlementBuildingExists >= academy and RandomPercent < 10` |
| ending a turn in a settlement | 1% | `Trait Interested_Sciences >= 2 and RemainingMPPercentage = 100 and SettlementBuildingExists >= academy and RandomPercent < 10` |
| ending a turn in a settlement | 1% | `Trait Interested_Sciences >= 2 and RemainingMPPercentage = 100 and SettlementBuildingExists >= hospital_3 and RandomPercent < 10` |
| ending a turn in a settlement | 1% | `Trait NaturalIntelligence >= 4 and RemainingMPPercentage = 100 and SettlementBuildingExists >= hospital_3 and RandomPercent < 10` |
| ending a turn in a settlement | 1% | `Trait Wounded >= 3` |
| ending a turn in a settlement | 2% | `IsGeneral and RemainingMPPercentage = 100 and SettlementBuildingExists >= hospital_1 and RandomPercent < 10` |
| ending a turn in a settlement | 1% | `RemainingMPPercentage = 100 and SettlementBuildingExists = scriptorium_sp1 and RandomPercent < 10 and IsGeneral` |
| ending a turn in a settlement | 2% | `RemainingMPPercentage = 100 and SettlementBuildingExists >= academy and Trait Scholarly >= 1 and RandomPercent < 10 and IsGeneral` |

</details>

---

### Drillmaster

<img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/ancillary-icons/beard_officer.png" alt="" width="44" style="float:right;margin:0 0 .3rem .6rem;border-radius:4px">never for 7 of the cultures.

**Effects:** +4 Movement Points, +2 Training Units, +1 Command

> Battles are less frightening for new soldiers if they have been cowed by learning drill from a fierce taskmaster.

Acquisition is tied to traits: [Dedicated Trainer](/Tarnholm/ris-wiki/wiki/traits-d#dedicated-trainer), Selflessness.

<details>
<summary>Cultures that never receive it (7)</summary>

[Gallic](/Tarnholm/ris-wiki/wiki/cultures-barbarian) · [Germanic](/Tarnholm/ris-wiki/wiki/cultures-germanic) · [Dacian](/Tarnholm/ris-wiki/wiki/cultures-dacian) · [Celtiberian](/Tarnholm/ris-wiki/wiki/cultures-celtiberian) · [Brittonic](/Tarnholm/ris-wiki/wiki/cultures-brittonic) · [Scythian](/Tarnholm/ris-wiki/wiki/cultures-scythian) · [Illyrian](/Tarnholm/ris-wiki/wiki/cultures-illyrian)

</details>

<details>
<summary>How it is gained — 2 triggers, when a unit is trained in the governed city, ending a turn in a settlement</summary>

| When | Chance | Conditions |
|---|---:|---|
| when a unit is trained in the governed city | 1% | `TrainedUnitCategory infantry and Attribute Command >= 3` |
| ending a turn in a settlement | 2% | `Attribute Command >= 3 and Trait Disciplinarian >= 1 and Trait Selflessness < 5` |

</details>

---

### Drinking Companion

<img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/ancillary-icons/drunkard_ancillary.png" alt="" width="44" style="float:right;margin:0 0 .3rem .6rem;border-radius:4px">never alongside [Slubberdegullion](/Tarnholm/ris-wiki/wiki/ancillaries-s#slubberdegullion), [Drunken "Uncle"](/Tarnholm/ris-wiki/wiki/ancillaries-d#drunken-uncle).

**Effects:** -1 Influence, -1 Command

> Every great general needs a good drinking buddy. He may not offer much in the way of wisdom, but he’ll raise morale with every cup.

Acquisition is tied to the trait: [Social Drinker](/Tarnholm/ris-wiki/wiki/traits-s#social-drinker).

<details>
<summary>How it is gained — 2 triggers, ending a turn in a settlement</summary>

| When | Chance | Conditions |
|---|---:|---|
| ending a turn in a settlement | 3% | `Trait Drink >= 2 and SettlementBuildingExists = brewery` |
| ending a turn in a settlement | 3% | `Trait Drink >= 2 and SettlementBuildingExists >= tavern` |

</details>

---

### Druid

<img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/ancillary-icons/mystic_ancillary.png" alt="" width="44" style="float:right;margin:0 0 .3rem .6rem;border-radius:4px">never alongside [Druid](/Tarnholm/ris-wiki/wiki/ancillaries-d#druid-druid2) · never for 15 of the cultures.

**Effects:** +1 Influence, +10 Battle Surgery

> The gods must be appeased or the sky will fall on our heads!

Acquisition is tied to traits: [Reverent](/Tarnholm/ris-wiki/wiki/traits-r#reverent), [Devout](/Tarnholm/ris-wiki/wiki/traits-d#devout).

<details>
<summary>Cultures that never receive it (15)</summary>

[Phoenician](/Tarnholm/ris-wiki/wiki/cultures-carthaginian) · [Libyan](/Tarnholm/ris-wiki/wiki/cultures-libyan) · [Caucasian](/Tarnholm/ris-wiki/wiki/cultures-eastern) · [Anatolian](/Tarnholm/ris-wiki/wiki/cultures-anatolian) · [Iranian](/Tarnholm/ris-wiki/wiki/cultures-iranian) · [Arab](/Tarnholm/ris-wiki/wiki/cultures-arab) · [Indian](/Tarnholm/ris-wiki/wiki/cultures-indian) · [Scythian](/Tarnholm/ris-wiki/wiki/cultures-scythian) · [Egyptian](/Tarnholm/ris-wiki/wiki/cultures-egyptian) · [Ethiopian](/Tarnholm/ris-wiki/wiki/cultures-ethiopian) · [Greek](/Tarnholm/ris-wiki/wiki/cultures-greek) · [Western Hellenistic](/Tarnholm/ris-wiki/wiki/cultures-w_hellenistic) · [Eastern Hellenistic](/Tarnholm/ris-wiki/wiki/cultures-e_hellenistic) · [Roman](/Tarnholm/ris-wiki/wiki/cultures-roman) · [Illyrian](/Tarnholm/ris-wiki/wiki/cultures-illyrian)

</details>

<details>
<summary>How it is gained — 3 triggers, ending a turn in a settlement, at the end of the character's turn</summary>

| When | Chance | Conditions |
|---|---:|---|
| ending a turn in a settlement | 3% | `Trait PublicFaith >= 1 and RemainingMPPercentage = 100 and SettlementBuildingExists >= hospital_1` |
| at the end of the character's turn | 7% | `EndedInSettlement and RemainingMPPercentage = 100 and SettlementBuildingExists >= awesome_temple and not FactionType getae and not FactionType siraces and not FactionType suebi and not FactionType arevaci and Trait Pious…` |
| at the end of the character's turn | 2% | `EndedInSettlement and RemainingMPPercentage = 100 and SettlementBuildingExists >= awesome_temple and not FactionType getae and not FactionType siraces and not FactionType suebi and not FactionType arevaci and Trait Pious…` |

</details>

---

### Druid (druid2)

<img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/ancillary-icons/mystic_ancillary.png" alt="" width="44" style="float:right;margin:0 0 .3rem .6rem;border-radius:4px">never alongside [Druid](/Tarnholm/ris-wiki/wiki/ancillaries-d#druid) · never for 14 of the cultures.

**Effects:** +1 Troop Morale, +1 Attack

> The gods must be appeased or the sky will fall on our heads!

Acquisition is tied to the trait: [Reverent](/Tarnholm/ris-wiki/wiki/traits-r#reverent).

<details>
<summary>Cultures that never receive it (14)</summary>

[Phoenician](/Tarnholm/ris-wiki/wiki/cultures-carthaginian) · [Libyan](/Tarnholm/ris-wiki/wiki/cultures-libyan) · [Caucasian](/Tarnholm/ris-wiki/wiki/cultures-eastern) · [Anatolian](/Tarnholm/ris-wiki/wiki/cultures-anatolian) · [Iranian](/Tarnholm/ris-wiki/wiki/cultures-iranian) · [Arab](/Tarnholm/ris-wiki/wiki/cultures-arab) · [Indian](/Tarnholm/ris-wiki/wiki/cultures-indian) · [Egyptian](/Tarnholm/ris-wiki/wiki/cultures-egyptian) · [Ethiopian](/Tarnholm/ris-wiki/wiki/cultures-ethiopian) · [Greek](/Tarnholm/ris-wiki/wiki/cultures-greek) · [Western Hellenistic](/Tarnholm/ris-wiki/wiki/cultures-w_hellenistic) · [Eastern Hellenistic](/Tarnholm/ris-wiki/wiki/cultures-e_hellenistic) · [Roman](/Tarnholm/ris-wiki/wiki/cultures-roman) · [Illyrian](/Tarnholm/ris-wiki/wiki/cultures-illyrian)

</details>

<details>
<summary>How it is gained — 2 triggers, at the end of the character's turn</summary>

| When | Chance | Conditions |
|---|---:|---|
| at the end of the character's turn | 7% | `EndedInSettlement and RemainingMPPercentage = 100 and SettlementBuildingExists >= awesome_temple and not FactionType getae and not FactionType siraces and not FactionType suebi and not FactionType arevaci and Trait Pious…` |
| at the end of the character's turn | 2% | `EndedInSettlement and RemainingMPPercentage = 100 and SettlementBuildingExists >= awesome_temple and not FactionType getae and not FactionType siraces and not FactionType suebi and not FactionType arevaci and Trait Pious…` |

</details>

---

### Druidic Doctor

<img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/ancillary-icons/mystic_ancillary.png" alt="" width="44" style="float:right;margin:0 0 .3rem .6rem;border-radius:4px">never alongside [Druid](/Tarnholm/ris-wiki/wiki/ancillaries-d#druid), [Druid](/Tarnholm/ris-wiki/wiki/ancillaries-d#druid-druid2), [Carnute](/Tarnholm/ris-wiki/wiki/ancillaries-c#carnute) · never for 13 of the cultures.

**Effects:** +10 Battle Surgery

> Don't count him as a mere savage! His use of a combination of pain killers and skill that allows such capable of feats like brain surgery makes him one of most skilled medicine man of this era.

Acquisition is tied to the trait: [Feeling Poorly](/Tarnholm/ris-wiki/wiki/traits-f#feeling-poorly).

<details>
<summary>Cultures that never receive it (13)</summary>

[Egyptian](/Tarnholm/ris-wiki/wiki/cultures-egyptian) · [Ethiopian](/Tarnholm/ris-wiki/wiki/cultures-ethiopian) · [Phoenician](/Tarnholm/ris-wiki/wiki/cultures-carthaginian) · [Libyan](/Tarnholm/ris-wiki/wiki/cultures-libyan) · [Caucasian](/Tarnholm/ris-wiki/wiki/cultures-eastern) · [Anatolian](/Tarnholm/ris-wiki/wiki/cultures-anatolian) · [Iranian](/Tarnholm/ris-wiki/wiki/cultures-iranian) · [Arab](/Tarnholm/ris-wiki/wiki/cultures-arab) · [Indian](/Tarnholm/ris-wiki/wiki/cultures-indian) · [Greek](/Tarnholm/ris-wiki/wiki/cultures-greek) · [Western Hellenistic](/Tarnholm/ris-wiki/wiki/cultures-w_hellenistic) · [Eastern Hellenistic](/Tarnholm/ris-wiki/wiki/cultures-e_hellenistic) · [Roman](/Tarnholm/ris-wiki/wiki/cultures-roman)

</details>

<details>
<summary>How it is gained — 1 trigger, ending a turn in a settlement</summary>

| When | Chance | Conditions |
|---|---:|---|
| ending a turn in a settlement | 1% | `Trait Hypochondriac >= 1 and RemainingMPPercentage = 100 and CultureType barbarian and not FactionType suebi and not FactionType arevaci and not FactionType getae and not FactionType siraces and SettlementBuildingExists …` |

</details>

---

### Drunken "Uncle"

<img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/ancillary-icons/drunkard_ancillary.png" alt="" width="44" style="float:right;margin:0 0 .3rem .6rem;border-radius:4px">never alongside [Slubberdegullion](/Tarnholm/ris-wiki/wiki/ancillaries-s#slubberdegullion), [Drinking Companion](/Tarnholm/ris-wiki/wiki/ancillaries-d#drinking-companion) · never for 7 of the cultures.

**Effects:** -1 Influence

> Ah yes, every family has one. He’s not really your uncle, but he sure drinks like one! His advice is questionable, his behaviour even more so, but somehow, he’s always around at family feasts, usually passed out under the table.

Acquisition is tied to the trait: [Social Drinker](/Tarnholm/ris-wiki/wiki/traits-s#social-drinker).

<details>
<summary>Cultures that never receive it (7)</summary>

[Scythian](/Tarnholm/ris-wiki/wiki/cultures-scythian) · [Gallic](/Tarnholm/ris-wiki/wiki/cultures-barbarian) · [Germanic](/Tarnholm/ris-wiki/wiki/cultures-germanic) · [Dacian](/Tarnholm/ris-wiki/wiki/cultures-dacian) · [Celtiberian](/Tarnholm/ris-wiki/wiki/cultures-celtiberian) · [Brittonic](/Tarnholm/ris-wiki/wiki/cultures-brittonic) · [Thracian](/Tarnholm/ris-wiki/wiki/cultures-thracian)

</details>

<details>
<summary>How it is gained — 1 trigger, ending a turn in a settlement</summary>

| When | Chance | Conditions |
|---|---:|---|
| ending a turn in a settlement | 1% | `Trait Drink >= 4 and RemainingMPPercentage = 100` |

</details>

---

### Dubious Judge

<img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/ancillary-icons/older_man_ancillary.png" alt="" width="44" style="float:right;margin:0 0 .3rem .6rem;border-radius:4px">never alongside [Judge](/Tarnholm/ris-wiki/wiki/ancillaries-j#judge), [Honest Man](/Tarnholm/ris-wiki/wiki/ancillaries-h#honest-man), [Corrupt Judge](/Tarnholm/ris-wiki/wiki/ancillaries-c#corrupt-judge) · never for 9 of the cultures.

**Effects:** +4 Training Agents, +1 Unrest, +2 Law

> Justice, like a well-baked pie, can sometimes have a few questionable ingredients. With the right connections and a bit of coin, this magistrate ensures that the scales of justice tip ever so slightly in his favor.

<details>
<summary>Cultures that never receive it (9)</summary>

[Gallic](/Tarnholm/ris-wiki/wiki/cultures-barbarian) · [Germanic](/Tarnholm/ris-wiki/wiki/cultures-germanic) · [Dacian](/Tarnholm/ris-wiki/wiki/cultures-dacian) · [Celtiberian](/Tarnholm/ris-wiki/wiki/cultures-celtiberian) · [Brittonic](/Tarnholm/ris-wiki/wiki/cultures-brittonic) · [Thracian](/Tarnholm/ris-wiki/wiki/cultures-thracian) · [Scythian](/Tarnholm/ris-wiki/wiki/cultures-scythian) · [Roman](/Tarnholm/ris-wiki/wiki/cultures-roman) · [Illyrian](/Tarnholm/ris-wiki/wiki/cultures-illyrian)

</details>

<details>
<summary>How it is gained — 1 trigger, governor city riots</summary>

| When | Chance | Conditions |
|---|---:|---|
| governor city riots | 4% | `SettlementBuildingExists >= law_court and IsGeneral` |

</details>

---

### Ducarius

<img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/ancillary-icons/barbarian_beardy_ancillary.png" alt="" width="44" style="float:right;margin:0 0 .3rem .6rem;border-radius:4px">**unique** — one in the world at a time · never alongside [Famous Warrior](/Tarnholm/ris-wiki/wiki/ancillaries-f#famous-warrior), [Veteran Warrior](/Tarnholm/ris-wiki/wiki/ancillaries-v#veteran-warrior) · never for 11 of the cultures.

**Effects:** +1 Combat vs Roman, +5 Looting, +1 Bodyguard Valour, -2 Naval Command

> A Gallic nobleman that fought for Hannibal at the Battle of Lake Trasimene who Livy said slew the Roman commander Gaius Flaminius.

<details>
<summary>Cultures that never receive it (11)</summary>

[Roman](/Tarnholm/ris-wiki/wiki/cultures-roman) · [Greek](/Tarnholm/ris-wiki/wiki/cultures-greek) · [Western Hellenistic](/Tarnholm/ris-wiki/wiki/cultures-w_hellenistic) · [Eastern Hellenistic](/Tarnholm/ris-wiki/wiki/cultures-e_hellenistic) · [Caucasian](/Tarnholm/ris-wiki/wiki/cultures-eastern) · [Anatolian](/Tarnholm/ris-wiki/wiki/cultures-anatolian) · [Iranian](/Tarnholm/ris-wiki/wiki/cultures-iranian) · [Arab](/Tarnholm/ris-wiki/wiki/cultures-arab) · [Indian](/Tarnholm/ris-wiki/wiki/cultures-indian) · [Egyptian](/Tarnholm/ris-wiki/wiki/cultures-egyptian) · [Ethiopian](/Tarnholm/ris-wiki/wiki/cultures-ethiopian)

</details>

<details>
<summary>How it is gained — 1 trigger, hire mercenaries</summary>

| When | Chance | Conditions |
|---|---:|---|
| hire mercenaries | 20% | `InBarbarianLands and not FactionType getae and not FactionType siraces and IsGeneral and I_TurnNumber >=  160 and I_TurnNumber <=  210` |

</details>

---

### Dye Merchant

<img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/ancillary-icons/intrepid_explorer.png" alt="" width="44" style="float:right;margin:0 0 .3rem .6rem;border-radius:4px">never for 18 of the cultures.

**Effects:** +10 Trading, +1 Influence

> Phoenicia and Carthage are famous for their Royal Purple dye. And profit always follows fame.

Acquisition is tied to the trait: [Apprentice Trader](/Tarnholm/ris-wiki/wiki/traits-a#apprentice-trader).

<details>
<summary>Cultures that never receive it (18)</summary>

[Gallic](/Tarnholm/ris-wiki/wiki/cultures-barbarian) · [Germanic](/Tarnholm/ris-wiki/wiki/cultures-germanic) · [Dacian](/Tarnholm/ris-wiki/wiki/cultures-dacian) · [Celtiberian](/Tarnholm/ris-wiki/wiki/cultures-celtiberian) · [Brittonic](/Tarnholm/ris-wiki/wiki/cultures-brittonic) · [Thracian](/Tarnholm/ris-wiki/wiki/cultures-thracian) · [Greek](/Tarnholm/ris-wiki/wiki/cultures-greek) · [Western Hellenistic](/Tarnholm/ris-wiki/wiki/cultures-w_hellenistic) · [Eastern Hellenistic](/Tarnholm/ris-wiki/wiki/cultures-e_hellenistic) · [Caucasian](/Tarnholm/ris-wiki/wiki/cultures-eastern) · [Anatolian](/Tarnholm/ris-wiki/wiki/cultures-anatolian) · [Iranian](/Tarnholm/ris-wiki/wiki/cultures-iranian) · [Arab](/Tarnholm/ris-wiki/wiki/cultures-arab) · [Indian](/Tarnholm/ris-wiki/wiki/cultures-indian) · [Egyptian](/Tarnholm/ris-wiki/wiki/cultures-egyptian) · [Ethiopian](/Tarnholm/ris-wiki/wiki/cultures-ethiopian) · [Roman](/Tarnholm/ris-wiki/wiki/cultures-roman) · [Illyrian](/Tarnholm/ris-wiki/wiki/cultures-illyrian)

</details>

<details>
<summary>How it is gained — 1 trigger, ending a turn in a settlement</summary>

| When | Chance | Conditions |
|---|---:|---|
| ending a turn in a settlement | 1% | `Trait GoodTrader >= 1 and RemainingMPPercentage = 100 and SettlementBuildingExists >= dyes_1 and CultureType carthaginian` |

</details>

---

### Dyshomilos

<img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/ancillary-icons/slave_ancillary.png" alt="" width="44" style="float:right;margin:0 0 .3rem .6rem;border-radius:4px">never alongside [Idiot Savant](/Tarnholm/ris-wiki/wiki/ancillaries-i#idiot-savant), [Pet Idiot](/Tarnholm/ris-wiki/wiki/ancillaries-p#pet-idiot), [Pet Lion](/Tarnholm/ris-wiki/wiki/ancillaries-p#pet-lion).

**Effects:** -1 Influence, -2 Personal Security

> Terrible Companion - Your best friend from an early age, and a constant companion, but you seem incapable of realizing how awful he really is. It is difficult to narrow the exact problem down: He is always in trouble with his wife, he isn't happy with his mount (which you gave him as a present), he may or may not have badly beaten an dock-warden in Delos last spring, and his children are indescribably wretched. But he makes you laugh and is loyal to you, which is more than you can say for some of your other 'friends'.

Acquisition is tied to traits: [Extroverted](/Tarnholm/ris-wiki/wiki/traits-e#extroverted), NaturalCharisma.

<details>
<summary>How it is gained — 2 triggers, ending a turn in a settlement</summary>

| When | Chance | Conditions |
|---|---:|---|
| ending a turn in a settlement | 1% | `IsGeneral and SettlementBuildingExists >= governors_house and RemainingMPPercentage = 100 and RandomPercent < 6 and Trait NaturalCharisma >= 4 and ( CultureType e_hellenistic or CultureType w_hellenistic or CultureType g…` |
| ending a turn in a settlement | 1% | `IsGeneral and SettlementBuildingExists >= governors_house and RemainingMPPercentage = 100 and RandomPercent < 6 and Trait Gregarious >= 1 and ( CultureType e_hellenistic or CultureType w_hellenistic or CultureType greek …` |

</details>

---

<!-- TEAM-NOTES -- everything below this line is kept when the wiki is re-imported -->

## Team notes

*Nothing yet. Click **Edit** above and write below the line -- it will survive the next import.*
