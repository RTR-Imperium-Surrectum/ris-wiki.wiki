# Beliefs

[← all cultures](/Tarnholm/ris-wiki/wiki/cultures) · [all regions](/Tarnholm/ris-wiki/wiki/regions) · [all settlements](/Tarnholm/ris-wiki/wiki/settlements) · [wiki index](/Tarnholm/ris-wiki/wiki/README)

RIS replaces the base game's handful of religions with **53** local beliefs — one per people, near
enough — and spreads them across the map as a **strength tier** rather than a share. Every one
has its own page: where it is, who its people are, who follows it, and what the mod does with it.

**51** of the 53 are on the map at the campaign start, carried between them by 1,922
region tags across 1,311 regions. The other 2 — **Anatolian** and **Greek** — are declared but on no region: they are the umbrella entries the finer-grained beliefs sit under.

<details>
<summary>Where these answers come from, and the trap in reading the file</summary>

descr_beliefs.txt declares all 53, but not at the same indent: twelve of them, the Anatolian set,
are written one tab deeper than the rest. A pattern anchored on a single tab finds 41 — and
every one of the twelve it misses is a people the map uses, so the loss would have fallen
exactly where it matters. A block is recognised here by the `"religion icon"` line it carries
instead, which gives 53, and a flat pattern over the file text finds 53 of those lines and
53 `"name"` lines. All three numbers are printed on every run.

Where a belief is comes from the `rel_<belief>_<tier>` tags in descr_regions.txt — **the digit
is a 1-4 strength tier, not a percentage**. Who follows it is stated by two files that do not
always agree, and both are shown.

</details>

## What a belief does, and what it does not

- **It is a number, not a key.** No building level and no recruitment line in the mod is
  conditioned on a belief. All 273 building level blocks and all 29,894 `recruit` lines were
  checked against every `rel_<belief>_<tier>` token: **0** levels and **0** recruit lines
  came back. Nothing is unlocked by what a province believes.
- **No belief creates unrest against another.** All 53 declare a heretic multiplier of
  0 and a heathen multiplier of 0. The base game's religious
  friction is switched off across the board.
- **What the tier does decide** is how much `religious_belief` a settlement's own buildings
  generate: the same level grants a different amount at each of the four tiers, and each page
  prints that mapping for its own belief.
- **Culture and belief are separate axes.** 9 of the 22 cultures have factions on more than one belief. The cultures are on [their own pages](/Tarnholm/ris-wiki/wiki/cultures).

## The 53 beliefs, by group

**Majority** and **Minority** are provinces: the ones where this is the largest belief, and the
ones where it is held alongside a larger one. Together they are every province that holds it.
**Factions** is not a count of provinces — it is how many factions have this as their state
belief, so a faction with forty provinces counts once.

A group has no name of its own in the mod: descr_beliefs.txt declares a token and no text file
localises it. 21 of the 22 group tokens are also belief tokens and take that belief's own
declared name; the one that is not — `hellenic` — is printed as it stands, in lower case, rather than
given a name this wiki made up.

### Anatolian group · 13 beliefs · 104 regions

| Belief | Majority | Minority | Factions |
|---|---:|---:|---:|
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/cappadocian.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [Cappadocian](/Tarnholm/ris-wiki/wiki/religions-cappadocian) | 16 | 4 | — |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/phrygian.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [Phrygian](/Tarnholm/ris-wiki/wiki/religions-phrygian) | 12 | 5 | — |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/paphlagonian.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [Paphlagonian](/Tarnholm/ris-wiki/wiki/religions-paphlagonian) | 4 | 7 | 1 |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/cilician.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [Cilician](/Tarnholm/ris-wiki/wiki/religions-cilician) | 9 | 1 | 1 |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/lydian.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [Lydian](/Tarnholm/ris-wiki/wiki/religions-lydian) | 4 | 4 | — |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/mysian.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [Mysian](/Tarnholm/ris-wiki/wiki/religions-mysian) | 3 | 5 | — |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/pisidian.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [Pisidian](/Tarnholm/ris-wiki/wiki/religions-pisidian) | 8 | — | 1 |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/carian.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [Carian](/Tarnholm/ris-wiki/wiki/religions-carian) | 5 | 2 | 1 |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/lycian.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [Lycian](/Tarnholm/ris-wiki/wiki/religions-lycian) | 6 | 1 | 1 |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/lycaonian.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [Lycaonian](/Tarnholm/ris-wiki/wiki/religions-lycaonian) | 3 | — | — |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/pamphylian.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [Pamphylian](/Tarnholm/ris-wiki/wiki/religions-pamphylian) | 1 | 2 | — |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/isaurian.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [Isaurian](/Tarnholm/ris-wiki/wiki/religions-isaurian) | 2 | — | — |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/anatolian.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [Anatolian](/Tarnholm/ris-wiki/wiki/religions-anatolian) | — | — | — |

### hellenic group · 13 beliefs · 434 regions

| Belief | Majority | Minority | Factions |
|---|---:|---:|---:|
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/macedonian.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [Macedonian](/Tarnholm/ris-wiki/wiki/religions-macedonian) | 35 | 102 | 10 |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/dorian.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [Dorian](/Tarnholm/ris-wiki/wiki/religions-dorian) | 78 | 27 | 17 |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/ionian.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [Ionian](/Tarnholm/ris-wiki/wiki/religions-ionian) | 66 | 18 | 16 |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/indo_greek.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [Indo-Greek](/Tarnholm/ris-wiki/wiki/religions-indo_greek) | — | 28 | — |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/aeolian.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [Aeolian](/Tarnholm/ris-wiki/wiki/religions-aeolian) | 16 | 5 | 2 |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/greco_bactrian.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [Greco-Bactrian](/Tarnholm/ris-wiki/wiki/religions-greco_bactrian) | 2 | 16 | 1 |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/northwest_greek.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [Northwest Greek](/Tarnholm/ris-wiki/wiki/religions-northwest_greek) | 10 | — | 2 |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/epirote.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [Epirote](/Tarnholm/ris-wiki/wiki/religions-epirote) | 7 | 2 | 1 |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/bosporan.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [Bosporan](/Tarnholm/ris-wiki/wiki/religions-bosporan) | 5 | 3 | 1 |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/arcadian.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [Arcadian](/Tarnholm/ris-wiki/wiki/religions-arcadian) | 5 | 1 | 1 |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/cypriot_greek.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [Cypriot Greek](/Tarnholm/ris-wiki/wiki/religions-cypriot_greek) | 4 | 1 | — |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/pamphylian_greek.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [Pamphylian Greek](/Tarnholm/ris-wiki/wiki/religions-pamphylian_greek) | 2 | 1 | — |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/greek.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [Greek](/Tarnholm/ris-wiki/wiki/religions-greek) | — | — | — |

### Illyrian group · 5 beliefs · 55 regions

| Belief | Majority | Minority | Factions |
|---|---:|---:|---:|
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/illyrian.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [Illyrian](/Tarnholm/ris-wiki/wiki/religions-illyrian) | 16 | 5 | 3 |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/delmato_pannonian.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [Delmato-Pannonian](/Tarnholm/ris-wiki/wiki/religions-delmato_pannonian) | 11 | 7 | 3 |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/venetic.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [Venetic](/Tarnholm/ris-wiki/wiki/religions-venetic) | 5 | 1 | 2 |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/dardanian.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [Dardanian](/Tarnholm/ris-wiki/wiki/religions-dardanian) | 4 | 1 | 1 |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/liburnian.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [Liburnian](/Tarnholm/ris-wiki/wiki/religions-liburnian) | 5 | — | 1 |

### Thracian group · 4 beliefs · 85 regions

| Belief | Majority | Minority | Factions |
|---|---:|---:|---:|
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/thracian.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [Thracian](/Tarnholm/ris-wiki/wiki/religions-thracian) | 53 | 19 | 11 |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/bithynian.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [Bithynian](/Tarnholm/ris-wiki/wiki/religions-bithynian) | 2 | 3 | 1 |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/paeonian.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [Paeonian](/Tarnholm/ris-wiki/wiki/religions-paeonian) | 4 | — | 1 |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/triballian.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [Triballian](/Tarnholm/ris-wiki/wiki/religions-triballian) | 2 | 2 | 1 |

### Arab group · 1 belief · 83 regions

| Belief | Majority | Minority | Factions |
|---|---:|---:|---:|
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/arab.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [Arab](/Tarnholm/ris-wiki/wiki/religions-arab) | 70 | 13 | 10 |

### Armenian group · 1 belief · 19 regions

| Belief | Majority | Minority | Factions |
|---|---:|---:|---:|
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/armenian.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [Armenian](/Tarnholm/ris-wiki/wiki/religions-armenian) | 11 | 8 | 9 |

### Assyrian group · 1 belief · 43 regions

| Belief | Majority | Minority | Factions |
|---|---:|---:|---:|
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/assyrian.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [Assyrian](/Tarnholm/ris-wiki/wiki/religions-assyrian) | 20 | 23 | 1 |

### Baltic group · 1 belief · 14 regions

| Belief | Majority | Minority | Factions |
|---|---:|---:|---:|
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/baltic.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [Baltic](/Tarnholm/ris-wiki/wiki/religions-baltic) | 12 | 2 | — |

### Caucasian group · 1 belief · 35 regions

| Belief | Majority | Minority | Factions |
|---|---:|---:|---:|
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/caucasian.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [Caucasian](/Tarnholm/ris-wiki/wiki/religions-caucasian) | 27 | 8 | — |

### Celtic group · 1 belief · 354 regions

| Belief | Majority | Minority | Factions |
|---|---:|---:|---:|
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/celtic.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [Celtic](/Tarnholm/ris-wiki/wiki/religions-celtic) | 301 | 53 | 64 |

### Egyptian group · 1 belief · 29 regions

| Belief | Majority | Minority | Factions |
|---|---:|---:|---:|
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/egyptian.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [Egyptian](/Tarnholm/ris-wiki/wiki/religions-egyptian) | 20 | 9 | 1 |

### Ethiopian group · 1 belief · 36 regions

| Belief | Majority | Minority | Factions |
|---|---:|---:|---:|
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/ethiopian.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [Ethiopian](/Tarnholm/ris-wiki/wiki/religions-ethiopian) | 35 | 1 | 3 |

### Germanic group · 1 belief · 83 regions

| Belief | Majority | Minority | Factions |
|---|---:|---:|---:|
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/germanic.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [Germanic](/Tarnholm/ris-wiki/wiki/religions-germanic) | 55 | 28 | 15 |

### Iberian group · 1 belief · 109 regions

| Belief | Majority | Minority | Factions |
|---|---:|---:|---:|
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/iberian.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [Iberian](/Tarnholm/ris-wiki/wiki/religions-iberian) | 45 | 64 | 10 |

### Indian group · 1 belief · 34 regions

| Belief | Majority | Minority | Factions |
|---|---:|---:|---:|
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/indian.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [Indian](/Tarnholm/ris-wiki/wiki/religions-indian) | 32 | 2 | 2 |

### Iranian group · 1 belief · 71 regions

| Belief | Majority | Minority | Factions |
|---|---:|---:|---:|
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/iranian.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [Iranian](/Tarnholm/ris-wiki/wiki/religions-iranian) | 57 | 14 | 5 |

### Italic group · 1 belief · 59 regions

| Belief | Majority | Minority | Factions |
|---|---:|---:|---:|
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/italic.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [Italic](/Tarnholm/ris-wiki/wiki/religions-italic) | 37 | 22 | 14 |

### Judaean group · 1 belief · 10 regions

| Belief | Majority | Minority | Factions |
|---|---:|---:|---:|
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/judaean.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [Judaean](/Tarnholm/ris-wiki/wiki/religions-judaean) | 3 | 7 | 1 |

### Libyan group · 1 belief · 72 regions

| Belief | Majority | Minority | Factions |
|---|---:|---:|---:|
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/libyan.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [Libyan](/Tarnholm/ris-wiki/wiki/religions-libyan) | 44 | 28 | 7 |

### Mesopotamian group · 1 belief · 17 regions

| Belief | Majority | Minority | Factions |
|---|---:|---:|---:|
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/mesopotamian.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [Mesopotamian](/Tarnholm/ris-wiki/wiki/religions-mesopotamian) | 12 | 5 | 1 |

### Phoenician group · 1 belief · 88 regions

| Belief | Majority | Minority | Factions |
|---|---:|---:|---:|
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/phoenician.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [Phoenician](/Tarnholm/ris-wiki/wiki/religions-phoenician) | 56 | 32 | 5 |

### Scythian group · 1 belief · 88 regions

| Belief | Majority | Minority | Factions |
|---|---:|---:|---:|
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/scythian.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [Scythian](/Tarnholm/ris-wiki/wiki/religions-scythian) | 60 | 28 | 11 |

## Beliefs no faction defaults to

**14** of the 53 are the default religion of no faction in descr_sm_factions.txt: <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/baltic.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [Baltic](/Tarnholm/ris-wiki/wiki/religions-baltic), <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/anatolian.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [Anatolian](/Tarnholm/ris-wiki/wiki/religions-anatolian), <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/mysian.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [Mysian](/Tarnholm/ris-wiki/wiki/religions-mysian), <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/lydian.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [Lydian](/Tarnholm/ris-wiki/wiki/religions-lydian), <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/pamphylian.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [Pamphylian](/Tarnholm/ris-wiki/wiki/religions-pamphylian), <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/phrygian.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [Phrygian](/Tarnholm/ris-wiki/wiki/religions-phrygian), <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/lycaonian.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [Lycaonian](/Tarnholm/ris-wiki/wiki/religions-lycaonian), <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/isaurian.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [Isaurian](/Tarnholm/ris-wiki/wiki/religions-isaurian), <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/cappadocian.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [Cappadocian](/Tarnholm/ris-wiki/wiki/religions-cappadocian), <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/caucasian.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [Caucasian](/Tarnholm/ris-wiki/wiki/religions-caucasian), <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/greek.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [Greek](/Tarnholm/ris-wiki/wiki/religions-greek), <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/indo_greek.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [Indo-Greek](/Tarnholm/ris-wiki/wiki/religions-indo_greek), <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/cypriot_greek.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [Cypriot Greek](/Tarnholm/ris-wiki/wiki/religions-cypriot_greek), <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/pamphylian_greek.png" alt="" width="16" height="16" style="vertical-align:text-bottom"> [Pamphylian Greek](/Tarnholm/ris-wiki/wiki/religions-pamphylian_greek). 12 of those are still on the map, held by provinces rather than by a state.

---

<!-- TEAM-NOTES -- everything below this line is kept when the wiki is re-imported -->

## Team notes

*Nothing yet. Click **Edit** above and write below the line -- it will survive the next import.*
