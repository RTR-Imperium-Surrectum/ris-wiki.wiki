# Cultural homelands

[← reference tables](/Tarnholm/ris-wiki/wiki/tags) · [all regions](/Tarnholm/ris-wiki/wiki/regions) · [wiki index](/Tarnholm/ris-wiki/wiki/README)

A homeland tag marks the region a faction comes from. **222** of them exist, one per
faction with a homeland, and between them they cover **555** of the
1,312 regions on the map.

<details>
<summary>Where these answers come from, and what an unestablished effect means</summary>

What each value **does** is read off the clauses the mod conditions on it — a requirement on a building level, on a recruitment line, or on a numeric effect, including the ones reached through the building file's own aliases. Negated clauses count: blocking something is an effect. Where nothing in the mod conditions on a value, the entry says **no effect established** rather than describing what the word suggests.

</details>

**They all do the same thing, and the effect is not per-tag.** Each one exists so the mod can
write a paired condition — `requires factions { massalia, } and hidden_resource
homeland_massaliote` — and all 222 of those pairs are or-ed together into one
`homeland` condition. That condition is what has consequences:

- **It is required by [Homeland](/Tarnholm/ris-wiki/wiki/buildings-governmentd).** A faction can only install that government in its own homeland, and that level carries 2,925 recruit lines of its own.
- **It blocks 7 other levels**: [Abandon Settlement](/Tarnholm/ris-wiki/wiki/buildings-liberation), [Dependency](/Tarnholm/ris-wiki/wiki/buildings-governmenta), [Indirect Rule](/Tarnholm/ris-wiki/wiki/buildings-governmentb), [Direct Rule](/Tarnholm/ris-wiki/wiki/buildings-governmentc), [Small Colony](/Tarnholm/ris-wiki/wiki/buildings-colony), [Large Colony](/Tarnholm/ris-wiki/wiki/buildings-colony), [Local Mint (Civic)](/Tarnholm/ris-wiki/wiki/buildings-autonomous_mint). Your own homeland cannot be given a lesser government, made a colony, or given a local mint.
- The tag only counts **for the faction it belongs to**. Anyone else holding the region gets nothing from it — the condition tests the owner as well as the tag.

| Homeland | Faction | Regions |
|---|---|---:|
| [Achaian](#achaian) | Achaean League | 3 |
| [Aeduian](#aeduian) | Aedui | 2 |
| [Aitolian](#aitolian) | Aetolian League | 1 |
| [Akarnanian](#akarnanian) | Acarnanian League | 2 |
| [Akragantine](#akragantine) | Acragas | 1 |
| [Albanian](#albanian) | Albanians | 2 |
| [Allobrogian](#allobrogian) | Allobroges | 2 |
| [Ambronian](#ambronian) | Ambrones | 1 |
| [Anartian](#anartian) | Anartes | 3 |
| [Aorsian](#aorsian) | Aorsi | 2 |
| [Apuanian](#apuanian) | Apuani | 1 |
| [Aradian](#aradian) | Arados | 1 |
| [Ardiaian](#ardiaian) | Ardiaei | 2 |
| [Arevacian](#arevacian) | Arevaci | 5 |
| [Argive](#argive) | Argos | 1 |
| [Armenian](#armenian) | Armenia | 8 |
| [Arsetan](#arsetan) | Arse | 1 |
| [Arshian](#arshian) | Arshi | 1 |
| [Arvernian](#arvernian) | Arverni | 2 |
| [Astan](#astan) | Asta | 1 |
| [Astian](#astian) | Asti | 1 |
| [Asturian](#asturian) | Astures | 3 |
| [Athenian](#athenian) | Athens | 4 |
| [Atropatenian](#atropatenian) | Atropatene | 2 |
| [Aulercian](#aulercian) | Aulerci | 2 |
| [Axumite](#axumite) | Axum | 1 |
| [Bactrian](#bactrian) | Bactria | 5 |
| [Bastarnian](#bastarnian) | Bastarnae | 1 |
| [Bastetanian](#bastetanian) | Basti | 1 |
| [Belgic](#belgic) | Belgae | 5 |
| [Bellian](#bellian) | Belli | 3 |
| [Bessian](#bessian) | Bessi | 2 |
| [Bithynian](#bithynian) | Bithynia | 3 |
| [Biturigian](#biturigian) | Bituriges | 3 |
| [Boian](#boian) | Boii, Cisalpine Boii | 6 |
| [Boiotian](#boiotian) | Boeotians | 3 |
| [Bosporan](#bosporan) | Bosporans | 5 |
| [Breunian](#breunian) | Breuni | 1 |
| [Brigantian](#brigantian) | Brigantes | 4 |
| [Bruttian](#bruttian) | Bruttians | 2 |
| [Burian](#burian) | Buri | 2 |
| [Byzantine](#byzantine) | Byzantium | 1 |
| [Cadurcian](#cadurcian) | Cadurci | 1 |
| [Caledonian](#caledonian) | Caledonii | 1 |
| [Cantabrian](#cantabrian) | Cantabri | 2 |
| [Cantiacian](#cantiacian) | Cantiaci | 2 |
| [Cappadocian](#cappadocian) | Cappadocia | 6 |
| [Capuan](#capuan) | Capua | 1 |
| [Carmonian](#carmonian) | Carmo | 1 |
| [Carpetanian](#carpetanian) | Carpetani | 3 |
| [Carthaginian](#carthaginian) | Carthage | 1 |
| [Catuvellaunian](#catuvellaunian) | Catuvellauni | 3 |
| [Celtician](#celtician) | Celtici | 5 |
| [Cenomanian](#cenomanian) | Cenomani | 3 |
| [Characenian](#characenian) | Characene | 2 |
| [Chattian](#chattian) | Chatti | 3 |
| [Chaucian](#chaucian) | Chauci | 2 |
| [Chersonesian](#chersonesian) | Chersonesus | 1 |
| [Cheruscian](#cheruscian) | Cherusci | 1 |
| [Chian](#chian) | Chios | 1 |
| [Chorasmian](#chorasmian) | Chorasmia | 4 |
| [Chrysaorian](#chrysaorian) | Chrysaorian League | 3 |
| [Cilician](#cilician) | Cilician Pirates | 2 |
| [Cimbrian](#cimbrian) | Cimbri | 1 |
| [Colchian](#colchian) | Colchians | 2 |
| [Commagenian](#commagenian) | Commagene | 2 |
| [Corsican](#corsican) | Corsi | 2 |
| [Costobocian](#costobocian) | Costoboci | 3 |
| [Crobyzian](#crobyzian) | Crobyzi | 1 |
| [Daesitiate](#daesitiate) | Daesitiates | 1 |
| [Dalmatian](#dalmatian) | Delmatae | 1 |
| [Dardanian](#dardanian) | Dardania | 3 |
| [Dentheletan](#dentheletan) | Dentheletae | 1 |
| [Dumnonian](#dumnonian) | Dumnonii | 3 |
| [Durotrigian](#durotrigian) | Durotriges | 4 |
| [Eburonian](#eburonian) | Eburones | 2 |
| [Edetanian](#edetanian) | Edeta | 1 |
| [Egyptian](#egyptian) | Egyptians | 18 |
| [Elean](#elean) | Elis | 1 |
| [Emporitan](#emporitan) | Emporion | 1 |
| [Epirote](#epirote) | Epirus | 7 |
| [Eraviscian](#eraviscian) | Eravisci | 4 |
| [Frisian](#frisian) | Frisii | 1 |
| [Gaditanian](#gaditanian) | Gades | 1 |
| [Galatian](#galatian) | Galatians | 4 |
| [Gallaecian](#gallaecian) | Gallaeci | 3 |
| [Gallic venetic](#gallic-venetic) | Veneti (Gauls) | 1 |
| [Garamantian](#garamantian) | Garamantes | 3 |
| [Gerrhaean](#gerrhaean) | Gerrha | 3 |
| [Getic](#getic) | Getae | 2 |
| [Gortynian](#gortynian) | Gortyn | 1 |
| [Gothonic](#gothonic) | Gauts | 3 |
| [Hadhramite](#hadhramite) | Hadhramaut | 5 |
| [Hasmonean](#hasmonean) | Hasmonean Kingdom | 1 |
| [Helvetian](#helvetian) | Helvetii | 1 |
| [Heniochian](#heniochian) | Heniochi | 1 |
| [Herakleiote](#herakleiote) | Heraclea Pontica | 1 |
| [Hermundurian](#hermundurian) | Hermunduri | 1 |
| [Himyarite](#himyarite) | Himyar | 3 |
| [Histrian](#histrian) | Histri | 2 |
| [Iapodian](#iapodian) | Iapodes | 1 |
| [Iazygian](#iazygian) | Iazyges | 1 |
| [Iberian](#iberian) | Iberians | 2 |
| [Ilergetian](#ilergetian) | Ilergetes | 2 |
| [Ilician](#ilician) | Ilici | 1 |
| [Illyrian kingdom](#illyrian-kingdom) | Illyrian Kingdom | 1 |
| [Indian](#indian) | Indians | 26 |
| [Ingaunian](#ingaunian) | Ingauni | 1 |
| [Insubrian](#insubrian) | Insubres | 2 |
| [Issaian](#issaian) | Issa | 1 |
| [Istrian](#istrian) | Histria | 1 |
| [Italic](#italic) | Italics | 1 |
| [Ivernian](#ivernian) | Iverni | 1 |
| [Kabylean](#kabylean) | Cabyle | 1 |
| [Kian](#kian) | Cius | 1 |
| [Knossian](#knossian) | Knossos | 1 |
| [Kuchean](#kuchean) | Kucha | 1 |
| [Kushite](#kushite) | Kush | 8 |
| [Kydonian](#kydonian) | Kydonia | 1 |
| [Kyrenaean](#kyrenaean) | Cyrene | 4 |
| [Kyzikan](#kyzikan) | Cyzicus | 1 |
| [Labeataean](#labeataean) | Labeatae | 2 |
| [Lacetanian](#lacetanian) | Lacetani | 1 |
| [Langobardian](#langobardian) | Langobardi | 1 |
| [Lesser armenian](#lesser-armenian) | Armenia Minor | 3 |
| [Liburnian](#liburnian) | Liburni | 5 |
| [Libyan](#libyan) | Libyans | — |
| [Lihyanite](#lihyanite) | Lihyan | 2 |
| [Lucanian](#lucanian) | Lucanians | 3 |
| [Lugian](#lugian) | Lugii | 5 |
| [Lusitanian](#lusitanian) | Lusitanians | 5 |
| [Lycian](#lycian) | Lycian League | 6 |
| [Lysiad](#lysiad) | Lysiad Kingdom | 1 |
| [Lyttian](#lyttian) | Lyttos | 1 |
| [Macedonian](#macedonian) | Antigonid Kingdom, Seleucid Empire, Seleucid Rebels, Seleucid Rebels, Ptolemaic Empire, Ptolemaic Rebels | 17 |
| [Maedian](#maedian) | Maedi | 1 |
| [Mamertine](#mamertine) | Mamertines | 1 |
| [Marcomannian](#marcomannian) | Marcomanni | 1 |
| [Masaesylian](#masaesylian) | Masaesyli | 2 |
| [Massaliote](#massaliote) | Massalia | 3 |
| [Massylian](#massylian) | Massylii | 2 |
| [Maurian](#maurian) | Mauri | 4 |
| [Mauryan](#mauryan) | Maurya Empire | 2 |
| [Megalopolitan](#megalopolitan) | Megalopolis | 1 |
| [Messapian](#messapian) | Messapians | 2 |
| [Messenian](#messenian) | Messene | 1 |
| [Milesian](#milesian) | Miletus | 1 |
| [Minaean](#minaean) | Minaeans | 6 |
| [Mossynoecian](#mossynoecian) | Mossynoeci | 1 |
| [Musulamian](#musulamian) | Musulamii | 5 |
| [Nabataean](#nabataean) | Nabataea | 2 |
| [Nasamonian](#nasamonian) | Nasamones | 1 |
| [Nervian](#nervian) | Nervii | 1 |
| [Norician](#norician) | Norici | 3 |
| [Odrysian](#odrysian) | Odrysian Kingdom | 6 |
| [Olbian](#olbian) | Olbia | 1 |
| [Ordovician](#ordovician) | Ordovices | 3 |
| [Oretanian](#oretanian) | Oretani | 4 |
| [Osismian](#osismian) | Osismii | 1 |
| [Osrhoenian](#osrhoenian) | Osrhoene | 3 |
| [Paionian](#paionian) | Paeonia | 5 |
| [Palmyrene](#palmyrene) | Palmyra | 1 |
| [Paphlagonian](#paphlagonian) | Paphlagonia | 3 |
| [Parnian](#parnian) | Parni | 9 |
| [Pentapolitan](#pentapolitan) | Pontic Pentapolis | 5 |
| [Pergamene](#pergamene) | Pergamon | 1 |
| [Persian](#persian) | Persis | 2 |
| [Picentine](#picentine) | Picentes | 1 |
| [Pontic](#pontic) | Pontus | 3 |
| [Prienian](#prienian) | Priene | 1 |
| [Qatabanian](#qatabanian) | Qataban | 3 |
| [Quadian](#quadian) | Quadi | 1 |
| [Rhodian](#rhodian) | Rhodes | 2 |
| [Rhoxolanian](#rhoxolanian) | Rhoxolani | 1 |
| [Roman](#roman) | Rome, Roman Rebels, Roman Rebels, The Roman Senate | 1 |
| [Royal sarmatian](#royal-sarmatian) | Royal Sarmatians | 2 |
| [Royal scythian](#royal-scythian) | Royal Scythians | 4 |
| [Sabaean](#sabaean) | Saba | 3 |
| [Saka](#saka) | Saka | 2 |
| [Salassian](#salassian) | Salassi | 2 |
| [Salluvian](#salluvian) | Salluvii | 2 |
| [Samnite](#samnite) | Samnites | 3 |
| [Sardinian](#sardinian) | Sardinians | 2 |
| [Sarsinate](#sarsinate) | Sarsinates | 1 |
| [Scordiscian](#scordiscian) | Scordisci | 2 |
| [Selgian](#selgian) | Selge | 1 |
| [Senonian](#senonian) | Senones | 3 |
| [Sequanian](#sequanian) | Sequani | 3 |
| [Sidonian](#sidonian) | Sidon | 1 |
| [Silurian](#silurian) | Silures | 2 |
| [Sinopian](#sinopian) | Sinope | 1 |
| [Siracian](#siracian) | Siraces | 2 |
| [Sophenian](#sophenian) | Sophene | 2 |
| [Sotiate](#sotiate) | Sotiates | 1 |
| [Spartan](#spartan) | Sparta | 2 |
| [Suebian](#suebian) | Semnones | 1 |
| [Sugambrian](#sugambrian) | Sugambri | 1 |
| [Syracusan](#syracusan) | Syracuse | 1 |
| [Tarentine](#tarentine) | Taras | 1 |
| [Tauriscian](#tauriscian) | Taurisci | 6 |
| [Tencterian](#tencterian) | Tencteri | 1 |
| [Teuriscian](#teuriscian) | Teurisci | 2 |
| [Thamudean](#thamudean) | Thamud | 1 |
| [Thessalian](#thessalian) | Thessalian League | 4 |
| [Timbuktuan](#timbuktuan) | Timbuktu | 1 |
| [Trapezountine](#trapezountine) | Trapezus | 1 |
| [Treverian](#treverian) | Treveri | 2 |
| [Triballian](#triballian) | Triballi | 2 |
| [Trinovantian](#trinovantian) | Trinovantes | 2 |
| [Tylisian](#tylisian) | Tylis | 1 |
| [Tyragetic](#tyragetic) | Tyragetae | 1 |
| [Tyrian](#tyrian) | Tyre | 1 |
| [Ubian](#ubian) | Ubii | 1 |
| [Usipetan](#usipetan) | Usipetes | 1 |
| [Vaccaean](#vaccaean) | Vaccaei | 5 |
| [Vasconian](#vasconian) | Vascones | 3 |
| [Venedic](#venedic) | Venedae | 1 |
| [Venetic](#venetic) | Veneti | 3 |
| [Vettonian](#vettonian) | Vettones | 5 |
| [Vindelician](#vindelician) | Vindelici | 6 |
| [Volcaean](#volcaean) | Volcae, Volcae (Gaul) | 6 |
| [Volsinian](#volsinian) | Volsinii | 1 |

## Achaian

The homeland of **Achaean League**.
Regions: [Achaia](/Tarnholm/ris-wiki/wiki/regions-Achaia) · [Anatolike Achaia](/Tarnholm/ris-wiki/wiki/regions-Anatolike_Achaia) · [Hesperos Achaia](/Tarnholm/ris-wiki/wiki/regions-Hesperos_Achaia)

## Aeduian

The homeland of **Aedui**.
Regions: [Aeduia](/Tarnholm/ris-wiki/wiki/regions-Aeduia) · [Aeduia Occidentalis](/Tarnholm/ris-wiki/wiki/regions-Aeduia_Occidentalis)

## Aitolian

The homeland of **Aetolian League**.
Region: [Aitolia](/Tarnholm/ris-wiki/wiki/regions-Aitolia)

## Akarnanian

The homeland of **Acarnanian League**.
Regions: [Acheloos](/Tarnholm/ris-wiki/wiki/regions-Acheloos) · [Akarnania](/Tarnholm/ris-wiki/wiki/regions-Akarnania)

## Akragantine

The homeland of **Acragas**.
Region: [Akragas](/Tarnholm/ris-wiki/wiki/regions-Akragas)

## Albanian

The homeland of **Albanians**.
Regions: [Albania](/Tarnholm/ris-wiki/wiki/regions-Albania) · [Anatolike Albania](/Tarnholm/ris-wiki/wiki/regions-Anatolike_Albania)

## Allobrogian

The homeland of **Allobroges**.
Regions: [Allobrogia](/Tarnholm/ris-wiki/wiki/regions-Allobrogia) · [Lemannus Inferior](/Tarnholm/ris-wiki/wiki/regions-Lemannus_Inferior)

## Ambronian

The homeland of **Ambrones**.
Region: [Ambronia](/Tarnholm/ris-wiki/wiki/regions-Ambronia)

## Anartian

The homeland of **Anartes**.
Regions: [Anartia](/Tarnholm/ris-wiki/wiki/regions-Anartia) · [Anartia Orientalis](/Tarnholm/ris-wiki/wiki/regions-Anartia_Orientalis) · [Anartia Septentrionalis](/Tarnholm/ris-wiki/wiki/regions-Anartia_Septentrionalis)

## Aorsian

The homeland of **Aorsi**.
Regions: [Ano Aorsia](/Tarnholm/ris-wiki/wiki/regions-Ano_Aorsia) · [Aorsia](/Tarnholm/ris-wiki/wiki/regions-Aorsia)

## Apuanian

The homeland of **Apuani**.
Region: [Apuania](/Tarnholm/ris-wiki/wiki/regions-Apuania)

## Aradian

The homeland of **Arados**.
Region: [Arwad-Marat](/Tarnholm/ris-wiki/wiki/regions-Arwad-Marat)

## Ardiaian

The homeland of **Ardiaei**.
Regions: [Ardiaia](/Tarnholm/ris-wiki/wiki/regions-Ardiaia) · [Narensia](/Tarnholm/ris-wiki/wiki/regions-Narensia)

## Arevacian

The homeland of **Arevaci**.
Regions: [Arevacia](/Tarnholm/ris-wiki/wiki/regions-Arevacia) · [Arevacia Centralis](/Tarnholm/ris-wiki/wiki/regions-Arevacia_Centralis) · [Arevacia Meridionalis](/Tarnholm/ris-wiki/wiki/regions-Arevacia_Meridionalis) · [Arevacia Occidentalis](/Tarnholm/ris-wiki/wiki/regions-Arevacia_Occidentalis) · [Arevacia Septentrionalis](/Tarnholm/ris-wiki/wiki/regions-Arevacia_Septentrionalis)

## Argive

The homeland of **Argos**.
Region: [Argolis](/Tarnholm/ris-wiki/wiki/regions-Argolis)

## Armenian

The homeland of **Armenia**.
Regions: [Ano Araxes](/Tarnholm/ris-wiki/wiki/regions-Ano_Araxes) · [Ano Euphrates](/Tarnholm/ris-wiki/wiki/regions-Ano_Euphrates) · [Basoropeda](/Tarnholm/ris-wiki/wiki/regions-Basoropeda) · [Boreia Lychnitis](/Tarnholm/ris-wiki/wiki/regions-Boreia_Lychnitis) · [Lychnitis](/Tarnholm/ris-wiki/wiki/regions-Lychnitis) · [Megale Armenia](/Tarnholm/ris-wiki/wiki/regions-Megale_Armenia) · [Sakasene](/Tarnholm/ris-wiki/wiki/regions-Sakasene) · [Taronitis](/Tarnholm/ris-wiki/wiki/regions-Taronitis)

## Arsetan

The homeland of **Arse**.
Region: [Saguntia](/Tarnholm/ris-wiki/wiki/regions-Saguntia)

## Arshian

The homeland of **Arshi**.
Region: [Agni](/Tarnholm/ris-wiki/wiki/regions-Agni)

## Arvernian

The homeland of **Arverni**.
Regions: [Arvernia](/Tarnholm/ris-wiki/wiki/regions-Arvernia) · [Arvernia Septentrionalis](/Tarnholm/ris-wiki/wiki/regions-Arvernia_Septentrionalis)

## Astan

The homeland of **Asta**.
Region: [Hasta](/Tarnholm/ris-wiki/wiki/regions-Hasta)

## Astian

The homeland of **Asti**.
Region: [Astia](/Tarnholm/ris-wiki/wiki/regions-Astia)

## Asturian

The homeland of **Astures**.
Regions: [Asturia](/Tarnholm/ris-wiki/wiki/regions-Asturia) · [Asturia Septentrionalis](/Tarnholm/ris-wiki/wiki/regions-Asturia_Septentrionalis) · [Zoelaea](/Tarnholm/ris-wiki/wiki/regions-Zoelaea)

## Athenian

The homeland of **Athens**.
Regions: [Attike](/Tarnholm/ris-wiki/wiki/regions-Attike) · [Lemnos](/Tarnholm/ris-wiki/wiki/regions-Lemnos) · [Peiraieus](/Tarnholm/ris-wiki/wiki/regions-Peiraieus) · [Skyros](/Tarnholm/ris-wiki/wiki/regions-Skyros)

## Atropatenian

The homeland of **Atropatene**.
Regions: [Pedias Atropatene](/Tarnholm/ris-wiki/wiki/regions-Pedias_Atropatene) · [Tracheia Atropatene](/Tarnholm/ris-wiki/wiki/regions-Tracheia_Atropatene)

## Aulercian

The homeland of **Aulerci**.
Regions: [Cenomania-Eburovicia](/Tarnholm/ris-wiki/wiki/regions-Cenomania-Eburovicia) · [Diablintia](/Tarnholm/ris-wiki/wiki/regions-Diablintia)

## Axumite

The homeland of **Axum**.
Region: [Axoumitis](/Tarnholm/ris-wiki/wiki/regions-Axoumitis)

## Bactrian

The homeland of **Bactria**.
Regions: [Anatolike Baktriane](/Tarnholm/ris-wiki/wiki/regions-Anatolike_Baktriane) · [Boreia Baktriane](/Tarnholm/ris-wiki/wiki/regions-Boreia_Baktriane) · [Mardyenia](/Tarnholm/ris-wiki/wiki/regions-Mardyenia) · [Oxeiane](/Tarnholm/ris-wiki/wiki/regions-Oxeiane) · [Oxos](/Tarnholm/ris-wiki/wiki/regions-Oxos)

## Bastarnian

The homeland of **Bastarnae**.
Region: [Bastarnia Vetus](/Tarnholm/ris-wiki/wiki/regions-Bastarnia_Vetus)

## Bastetanian

The homeland of **Basti**.
Region: [Bastetania](/Tarnholm/ris-wiki/wiki/regions-Bastetania)

## Belgic

The homeland of **Belgae**.
Regions: [Ambiana](/Tarnholm/ris-wiki/wiki/regions-Ambiana) · [Atrebatia](/Tarnholm/ris-wiki/wiki/regions-Atrebatia) · [Bellovacia](/Tarnholm/ris-wiki/wiki/regions-Bellovacia) · [Suessionia](/Tarnholm/ris-wiki/wiki/regions-Suessionia) · [Viromandua](/Tarnholm/ris-wiki/wiki/regions-Viromandua)

## Bellian

The homeland of **Belli**.
Regions: [Bellia](/Tarnholm/ris-wiki/wiki/regions-Bellia) · [Bellia Orientalis](/Tarnholm/ris-wiki/wiki/regions-Bellia_Orientalis) · [Bellia Septentrionalis](/Tarnholm/ris-wiki/wiki/regions-Bellia_Septentrionalis)

## Bessian

The homeland of **Bessi**.
Regions: [Bessike](/Tarnholm/ris-wiki/wiki/regions-Bessike) · [Diotike](/Tarnholm/ris-wiki/wiki/regions-Diotike)

## Bithynian

The homeland of **Bithynia**.
Regions: [Bithynia](/Tarnholm/ris-wiki/wiki/regions-Bithynia) · [Notia Bithynia](/Tarnholm/ris-wiki/wiki/regions-Notia_Bithynia) · [Salone](/Tarnholm/ris-wiki/wiki/regions-Salone)

## Biturigian

The homeland of **Bituriges**.
Regions: [Biturigia](/Tarnholm/ris-wiki/wiki/regions-Biturigia) · [Biturigia Meridionalis](/Tarnholm/ris-wiki/wiki/regions-Biturigia_Meridionalis) · [Biturigia Occidentalis](/Tarnholm/ris-wiki/wiki/regions-Biturigia_Occidentalis)

## Boian

The homeland of **Boii, Cisalpine Boii**.
Regions: [Boia](/Tarnholm/ris-wiki/wiki/regions-Boia) · [Boia Occidentalis](/Tarnholm/ris-wiki/wiki/regions-Boia_Occidentalis) · [Boihaemum](/Tarnholm/ris-wiki/wiki/regions-Boihaemum) · [Boihaemum Meridionale](/Tarnholm/ris-wiki/wiki/regions-Boihaemum_Meridionale) · [Boihaemum Occidentale](/Tarnholm/ris-wiki/wiki/regions-Boihaemum_Occidentale) · [Boihaemum Orientale](/Tarnholm/ris-wiki/wiki/regions-Boihaemum_Orientale)

## Boiotian

The homeland of **Boeotians**.
Regions: [Boiotia](/Tarnholm/ris-wiki/wiki/regions-Boiotia) · [Poimandris](/Tarnholm/ris-wiki/wiki/regions-Poimandris) · [Thebai](/Tarnholm/ris-wiki/wiki/regions-Thebai)

## Bosporan

The homeland of **Bosporans**.
Regions: [Kimmerikos Bosporos](/Tarnholm/ris-wiki/wiki/regions-Kimmerikos_Bosporos) · [Korokondamitis](/Tarnholm/ris-wiki/wiki/regions-Korokondamitis) · [Phanagoreion](/Tarnholm/ris-wiki/wiki/regions-Phanagoreion) · [Sindike](/Tarnholm/ris-wiki/wiki/regions-Sindike) · [Stenopos](/Tarnholm/ris-wiki/wiki/regions-Stenopos)

## Breunian

The homeland of **Breuni**.
Region: [Breunia](/Tarnholm/ris-wiki/wiki/regions-Breunia)

## Brigantian

The homeland of **Brigantes**.
Regions: [Brigantia](/Tarnholm/ris-wiki/wiki/regions-Brigantia) · [Brigantia Centralis](/Tarnholm/ris-wiki/wiki/regions-Brigantia_Centralis) · [Brigantia Orientalis](/Tarnholm/ris-wiki/wiki/regions-Brigantia_Orientalis) · [Ituna Aestuarium](/Tarnholm/ris-wiki/wiki/regions-Ituna_Aestuarium)

## Bruttian

The homeland of **Bruttians**.
Regions: [Bruttium](/Tarnholm/ris-wiki/wiki/regions-Bruttium) · [Chonia](/Tarnholm/ris-wiki/wiki/regions-Chonia)

## Burian

The homeland of **Buri**.
Regions: [Buridavensia](/Tarnholm/ris-wiki/wiki/regions-Buridavensia) · [Buridavensia Meridionalis](/Tarnholm/ris-wiki/wiki/regions-Buridavensia_Meridionalis)

## Byzantine

The homeland of **Byzantium**.
Region: [Bosporos](/Tarnholm/ris-wiki/wiki/regions-Bosporos)

## Cadurcian

The homeland of **Cadurci**.
Region: [Cadurcia](/Tarnholm/ris-wiki/wiki/regions-Cadurcia)

## Caledonian

The homeland of **Caledonii**.
Region: [Caledonia](/Tarnholm/ris-wiki/wiki/regions-Caledonia)

## Cantabrian

The homeland of **Cantabri**.
Regions: [Cantabria](/Tarnholm/ris-wiki/wiki/regions-Cantabria) · [Cantabria Meridionalis](/Tarnholm/ris-wiki/wiki/regions-Cantabria_Meridionalis)

## Cantiacian

The homeland of **Cantiaci**.
Regions: [Cantiacia](/Tarnholm/ris-wiki/wiki/regions-Cantiacia) · [Cantiacia Orientalis](/Tarnholm/ris-wiki/wiki/regions-Cantiacia_Orientalis)

## Cappadocian

The homeland of **Cappadocia**.
Regions: [Garsaouritis](/Tarnholm/ris-wiki/wiki/regions-Garsaouritis) · [Kappadokia](/Tarnholm/ris-wiki/wiki/regions-Kappadokia) · [Kappadokike Kilikia](/Tarnholm/ris-wiki/wiki/regions-Kappadokike_Kilikia) · [Melitene](/Tarnholm/ris-wiki/wiki/regions-Melitene) · [Saraouene-Laouiniasene](/Tarnholm/ris-wiki/wiki/regions-Saraouene-Laouiniasene) · [Tyanitis](/Tarnholm/ris-wiki/wiki/regions-Tyanitis)

## Capuan

The homeland of **Capua**.
Region: [Campania](/Tarnholm/ris-wiki/wiki/regions-Campania)

## Carmonian

The homeland of **Carmo**.
Region: [Turdetania Centralis](/Tarnholm/ris-wiki/wiki/regions-Turdetania_Centralis)

## Carpetanian

The homeland of **Carpetani**.
Regions: [Carpetania](/Tarnholm/ris-wiki/wiki/regions-Carpetania) · [Carpetania Meridionalis](/Tarnholm/ris-wiki/wiki/regions-Carpetania_Meridionalis) · [Carpetania Septentrionalis](/Tarnholm/ris-wiki/wiki/regions-Carpetania_Septentrionalis)

## Carthaginian

The homeland of **Carthage**.
Region: [Qart-Khadasht](/Tarnholm/ris-wiki/wiki/regions-Qart-Khadasht)

## Catuvellaunian

The homeland of **Catuvellauni**.
Regions: [Catuvellaunia](/Tarnholm/ris-wiki/wiki/regions-Catuvellaunia) · [Catuvellaunia Occidentalis](/Tarnholm/ris-wiki/wiki/regions-Catuvellaunia_Occidentalis) · [Catuvellaunia Orientalis](/Tarnholm/ris-wiki/wiki/regions-Catuvellaunia_Orientalis)

## Celtician

The homeland of **Celtici**.
Regions: [Celticia](/Tarnholm/ris-wiki/wiki/regions-Celticia) · [Celticia Maritima](/Tarnholm/ris-wiki/wiki/regions-Celticia_Maritima) · [Celticia Meridionalis](/Tarnholm/ris-wiki/wiki/regions-Celticia_Meridionalis) · [Celticia Occidentalis](/Tarnholm/ris-wiki/wiki/regions-Celticia_Occidentalis) · [Celticia Orientalis](/Tarnholm/ris-wiki/wiki/regions-Celticia_Orientalis)

## Cenomanian

The homeland of **Cenomani**.
Regions: [Athesia](/Tarnholm/ris-wiki/wiki/regions-Athesia) · [Cenomania](/Tarnholm/ris-wiki/wiki/regions-Cenomania) · [Cenomania Meridionalis](/Tarnholm/ris-wiki/wiki/regions-Cenomania_Meridionalis)

## Characenian

The homeland of **Characene**.
Regions: [Charakene](/Tarnholm/ris-wiki/wiki/regions-Charakene) · [Notia Charakene](/Tarnholm/ris-wiki/wiki/regions-Notia_Charakene)

## Chattian

The homeland of **Chatti**.
Regions: [Canninefatia Vetus](/Tarnholm/ris-wiki/wiki/regions-Canninefatia_Vetus) · [Chattia](/Tarnholm/ris-wiki/wiki/regions-Chattia) · [Marvingia Vetus](/Tarnholm/ris-wiki/wiki/regions-Marvingia_Vetus)

## Chaucian

The homeland of **Chauci**.
Regions: [Chaucia Maior](/Tarnholm/ris-wiki/wiki/regions-Chaucia_Maior) · [Chaucia Minor](/Tarnholm/ris-wiki/wiki/regions-Chaucia_Minor)

## Chersonesian

The homeland of **Chersonesus**.
Region: [Mikra Chersonesos](/Tarnholm/ris-wiki/wiki/regions-Mikra_Chersonesos)

## Cheruscian

The homeland of **Cherusci**.
Region: [Cheruscia](/Tarnholm/ris-wiki/wiki/regions-Cheruscia)

## Chian

The homeland of **Chios**.
Region: [Chios](/Tarnholm/ris-wiki/wiki/regions-Chios)

## Chorasmian

The homeland of **Chorasmia**.
Regions: [Anatolike Chorasmene](/Tarnholm/ris-wiki/wiki/regions-Anatolike_Chorasmene) · [Boreia Chorasmene](/Tarnholm/ris-wiki/wiki/regions-Boreia_Chorasmene) · [Chorasmene](/Tarnholm/ris-wiki/wiki/regions-Chorasmene) · [Hesperos Chorasmene](/Tarnholm/ris-wiki/wiki/regions-Hesperos_Chorasmene)

## Chrysaorian

The homeland of **Chrysaorian League**.
Regions: [Idrias](/Tarnholm/ris-wiki/wiki/regions-Idrias) · [Kalbia](/Tarnholm/ris-wiki/wiki/regions-Kalbia) · [Marsyas](/Tarnholm/ris-wiki/wiki/regions-Marsyas)

## Cilician

The homeland of **Cilician Pirates**.
Regions: [Hesperos Tracheiotis](/Tarnholm/ris-wiki/wiki/regions-Hesperos_Tracheiotis) · [Notia Tracheiotis](/Tarnholm/ris-wiki/wiki/regions-Notia_Tracheiotis)

## Cimbrian

The homeland of **Cimbri**.
Region: [Cimbria](/Tarnholm/ris-wiki/wiki/regions-Cimbria)

## Colchian

The homeland of **Colchians**.
Regions: [Kolchis](/Tarnholm/ris-wiki/wiki/regions-Kolchis) · [Notia Kolchis](/Tarnholm/ris-wiki/wiki/regions-Notia_Kolchis)

## Commagenian

The homeland of **Commagene**.
Regions: [Kato Kommagene](/Tarnholm/ris-wiki/wiki/regions-Kato_Kommagene) · [Kommagene](/Tarnholm/ris-wiki/wiki/regions-Kommagene)

## Corsican

The homeland of **Corsi**.
Regions: [Corsica](/Tarnholm/ris-wiki/wiki/regions-Corsica) · [Corsicosardinia](/Tarnholm/ris-wiki/wiki/regions-Corsicosardinia)

## Costobocian

The homeland of **Costoboci**.
Regions: [Coisstobocia](/Tarnholm/ris-wiki/wiki/regions-Coisstobocia) · [Coisstobocia Meridionalis](/Tarnholm/ris-wiki/wiki/regions-Coisstobocia_Meridionalis) · [Coisstobocia Transmontana](/Tarnholm/ris-wiki/wiki/regions-Coisstobocia_Transmontana)

## Crobyzian

The homeland of **Crobyzi**.
Region: [Krobyzia](/Tarnholm/ris-wiki/wiki/regions-Krobyzia)

## Daesitiate

The homeland of **Daesitiates**.
Region: [Daesitiatia](/Tarnholm/ris-wiki/wiki/regions-Daesitiatia)

## Dalmatian

The homeland of **Delmatae**.
Region: [Delmatia](/Tarnholm/ris-wiki/wiki/regions-Delmatia)

## Dardanian

The homeland of **Dardania**.
Regions: [Anatolike Dardania](/Tarnholm/ris-wiki/wiki/regions-Anatolike_Dardania) · [Dardania](/Tarnholm/ris-wiki/wiki/regions-Dardania) · [Galabria](/Tarnholm/ris-wiki/wiki/regions-Galabria)

## Dentheletan

The homeland of **Dentheletae**.
Region: [Denthelentike](/Tarnholm/ris-wiki/wiki/regions-Denthelentike)

## Dumnonian

The homeland of **Dumnonii**.
Regions: [Dumnonia](/Tarnholm/ris-wiki/wiki/regions-Dumnonia) · [Dumnonia Meridionalis](/Tarnholm/ris-wiki/wiki/regions-Dumnonia_Meridionalis) · [Dumnonia Occidentalis](/Tarnholm/ris-wiki/wiki/regions-Dumnonia_Occidentalis)

## Durotrigian

The homeland of **Durotriges**.
Regions: [Durotrigia](/Tarnholm/ris-wiki/wiki/regions-Durotrigia) · [Durotrigia Centralis](/Tarnholm/ris-wiki/wiki/regions-Durotrigia_Centralis) · [Durotrigia Occidentalis](/Tarnholm/ris-wiki/wiki/regions-Durotrigia_Occidentalis) · [Durotrigia Orientalis](/Tarnholm/ris-wiki/wiki/regions-Durotrigia_Orientalis)

## Eburonian

The homeland of **Eburones**.
Regions: [Eburonia](/Tarnholm/ris-wiki/wiki/regions-Eburonia) · [Eburonia Orientalis](/Tarnholm/ris-wiki/wiki/regions-Eburonia_Orientalis)

## Edetanian

The homeland of **Edeta**.
Region: [Edetania](/Tarnholm/ris-wiki/wiki/regions-Edetania)

## Egyptian

The homeland of **Egyptians**.
Regions: [Aidaia](/Tarnholm/ris-wiki/wiki/regions-Aidaia) · [Apollonopolites-Latopolites Nomoi](/Tarnholm/ris-wiki/wiki/regions-Apollonopolites-Latopolites_Nomoi) · [Athribites-Leontopolites Nomoi](/Tarnholm/ris-wiki/wiki/regions-Athribites-Leontopolites_Nomoi) · [Boubastites-Arabia Nomoi](/Tarnholm/ris-wiki/wiki/regions-Boubastites-Arabia_Nomoi) · [Hermopolites-Kynopolites Nomoi](/Tarnholm/ris-wiki/wiki/regions-Hermopolites-Kynopolites_Nomoi) · [Heroopolites-Heliopolites Nomoi](/Tarnholm/ris-wiki/wiki/regions-Heroopolites-Heliopolites_Nomoi) · [Koptites-Tentyrites Nomoi](/Tarnholm/ris-wiki/wiki/regions-Koptites-Tentyrites_Nomoi) · [Lykopolites-Hypselites Nomoi](/Tarnholm/ris-wiki/wiki/regions-Lykopolites-Hypselites_Nomoi) · [Memphites-Letopolites Nomoi](/Tarnholm/ris-wiki/wiki/regions-Memphites-Letopolites_Nomoi) · [Mendesios-Diospolites Kato Nomoi](/Tarnholm/ris-wiki/wiki/regions-Mendesios-Diospolites_Kato_Nomoi) · [Ombites Nomos](/Tarnholm/ris-wiki/wiki/regions-Ombites_Nomos) · [Oxyrhynchites-Herakleopolites Nomoi](/Tarnholm/ris-wiki/wiki/regions-Oxyrhynchites-Herakleopolites_Nomoi) · [Panopolites-Antaiopolites Nomoi](/Tarnholm/ris-wiki/wiki/regions-Panopolites-Antaiopolites_Nomoi) · [Pelousiake](/Tarnholm/ris-wiki/wiki/regions-Pelousiake) · [Peri Thebas-Pathyrites Nomos](/Tarnholm/ris-wiki/wiki/regions-Peri_Thebas-Pathyrites_Nomos) · [Saites-Xoites Nomoi](/Tarnholm/ris-wiki/wiki/regions-Saites-Xoites_Nomoi) · [Sebennytes-Bousirites Nomoi](/Tarnholm/ris-wiki/wiki/regions-Sebennytes-Bousirites_Nomoi) · [Tanites-Sethroites Nomoi](/Tarnholm/ris-wiki/wiki/regions-Tanites-Sethroites_Nomoi)

## Elean

The homeland of **Elis**.
Region: [Elis](/Tarnholm/ris-wiki/wiki/regions-Elis)

## Emporitan

The homeland of **Emporion**.
Region: [Emporitia](/Tarnholm/ris-wiki/wiki/regions-Emporitia)

## Epirote

The homeland of **Epirus**.
Regions: [Ambrakikos Kolpos](/Tarnholm/ris-wiki/wiki/regions-Ambrakikos_Kolpos) · [Ano Chaonia](/Tarnholm/ris-wiki/wiki/regions-Ano_Chaonia) · [Chaonia](/Tarnholm/ris-wiki/wiki/regions-Chaonia) · [Hellas](/Tarnholm/ris-wiki/wiki/regions-Hellas) · [Molossia](/Tarnholm/ris-wiki/wiki/regions-Molossia) · [Thesprotia](/Tarnholm/ris-wiki/wiki/regions-Thesprotia) · [Tymphaia](/Tarnholm/ris-wiki/wiki/regions-Tymphaia)

## Eraviscian

The homeland of **Eravisci**.
Regions: [Eraviscia](/Tarnholm/ris-wiki/wiki/regions-Eraviscia) · [Eraviscia Occidentalis](/Tarnholm/ris-wiki/wiki/regions-Eraviscia_Occidentalis) · [Eraviscia Orientalis](/Tarnholm/ris-wiki/wiki/regions-Eraviscia_Orientalis) · [Eraviscia Septentrionalis](/Tarnholm/ris-wiki/wiki/regions-Eraviscia_Septentrionalis)

## Frisian

The homeland of **Frisii**.
Region: [Frisia](/Tarnholm/ris-wiki/wiki/regions-Frisia)

## Gaditanian

The homeland of **Gades**.
Region: [Agadir](/Tarnholm/ris-wiki/wiki/regions-Agadir)

## Galatian

The homeland of **Galatians**.
Regions: [Anatolike Tolistobogia](/Tarnholm/ris-wiki/wiki/regions-Anatolike_Tolistobogia) · [Tektosagia](/Tarnholm/ris-wiki/wiki/regions-Tektosagia) · [Tolistobogia](/Tarnholm/ris-wiki/wiki/regions-Tolistobogia) · [Trokmia](/Tarnholm/ris-wiki/wiki/regions-Trokmia)

## Gallaecian

The homeland of **Gallaeci**.
Regions: [Bracarensia](/Tarnholm/ris-wiki/wiki/regions-Bracarensia) · [Bracarensia Septentrionalis](/Tarnholm/ris-wiki/wiki/regions-Bracarensia_Septentrionalis) · [Lucensia Meridionalis](/Tarnholm/ris-wiki/wiki/regions-Lucensia_Meridionalis)

## Gallic venetic

The homeland of **Veneti (Gauls)**.
Region: [Venetia-Aremorica](/Tarnholm/ris-wiki/wiki/regions-Venetia-Aremorica)

## Garamantian

The homeland of **Garamantes**.
Regions: [Garamantia](/Tarnholm/ris-wiki/wiki/regions-Garamantia) · [Garamantia Occidentalis](/Tarnholm/ris-wiki/wiki/regions-Garamantia_Occidentalis) · [Garamantia Orientalis](/Tarnholm/ris-wiki/wiki/regions-Garamantia_Orientalis)

## Gerrhaean

The homeland of **Gerrha**.
Regions: [Chattenia](/Tarnholm/ris-wiki/wiki/regions-Chattenia) · [Gerrhaia](/Tarnholm/ris-wiki/wiki/regions-Gerrhaia) · [Hesperos Chattenia](/Tarnholm/ris-wiki/wiki/regions-Hesperos_Chattenia)

## Getic

The homeland of **Getae**.
Regions: [Getaia](/Tarnholm/ris-wiki/wiki/regions-Getaia) · [Hesperos Getaia](/Tarnholm/ris-wiki/wiki/regions-Hesperos_Getaia)

## Gortynian

The homeland of **Gortyn**.
Region: [Gortynia](/Tarnholm/ris-wiki/wiki/regions-Gortynia)

## Gothonic

The homeland of **Gauts**.
Regions: [Gutia](/Tarnholm/ris-wiki/wiki/regions-Gutia) · [Gutia Orientalis](/Tarnholm/ris-wiki/wiki/regions-Gutia_Orientalis) · [Insula Gutarum](/Tarnholm/ris-wiki/wiki/regions-Insula_Gutarum)

## Hadhramite

The homeland of **Hadhramaut**.
Regions: [Adramitia](/Tarnholm/ris-wiki/wiki/regions-Adramitia) · [Anatolike Chatramonitaia](/Tarnholm/ris-wiki/wiki/regions-Anatolike_Chatramonitaia) · [Lhabwat](/Tarnholm/ris-wiki/wiki/regions-Lhabwat) · [Omana Kolpos](/Tarnholm/ris-wiki/wiki/regions-Omana_Kolpos) · [Raybun](/Tarnholm/ris-wiki/wiki/regions-Raybun)

## Hasmonean

The homeland of **Hasmonean Kingdom**.
Region: [Ioudaia](/Tarnholm/ris-wiki/wiki/regions-Ioudaia)

## Helvetian

The homeland of **Helvetii**.
Region: [Helvetia Vetus](/Tarnholm/ris-wiki/wiki/regions-Helvetia_Vetus)

## Heniochian

The homeland of **Heniochi**.
Region: [Heniochia](/Tarnholm/ris-wiki/wiki/regions-Heniochia)

## Herakleiote

The homeland of **Heraclea Pontica**.
Region: [Hellenike Mariandynia](/Tarnholm/ris-wiki/wiki/regions-Hellenike_Mariandynia)

## Hermundurian

The homeland of **Hermunduri**.
Region: [Hermunduria](/Tarnholm/ris-wiki/wiki/regions-Hermunduria)

## Himyarite

The homeland of **Himyar**.
Regions: [Anatolike Homeritis](/Tarnholm/ris-wiki/wiki/regions-Anatolike_Homeritis) · [Eudaimon Arabia](/Tarnholm/ris-wiki/wiki/regions-Eudaimon_Arabia) · [Homeritis](/Tarnholm/ris-wiki/wiki/regions-Homeritis)

## Histrian

The homeland of **Histri**.
Regions: [Histria](/Tarnholm/ris-wiki/wiki/regions-Histria) · [Histria Septentrionalis](/Tarnholm/ris-wiki/wiki/regions-Histria_Septentrionalis)

## Iapodian

The homeland of **Iapodes**.
Region: [Iapodia](/Tarnholm/ris-wiki/wiki/regions-Iapodia)

## Iazygian

The homeland of **Iazyges**.
Region: [Iazygia](/Tarnholm/ris-wiki/wiki/regions-Iazygia)

## Iberian

The homeland of **Iberians**.
Regions: [Hesperos Iberia](/Tarnholm/ris-wiki/wiki/regions-Hesperos_Iberia) · [Iberia](/Tarnholm/ris-wiki/wiki/regions-Iberia)

## Ilergetian

The homeland of **Ilergetes**.
Regions: [Ilergetia](/Tarnholm/ris-wiki/wiki/regions-Ilergetia) · [Ilergetia Orientalis](/Tarnholm/ris-wiki/wiki/regions-Ilergetia_Orientalis)

## Ilician

The homeland of **Ilici**.
Region: [Contestania Meridionalis](/Tarnholm/ris-wiki/wiki/regions-Contestania_Meridionalis)

## Illyrian kingdom

The homeland of **Illyrian Kingdom**.
Region: [Taulantia](/Tarnholm/ris-wiki/wiki/regions-Taulantia)

## Indian

The homeland of **Indians**.
Regions: [Abastania](/Tarnholm/ris-wiki/wiki/regions-Abastania) · [Adraistaia](/Tarnholm/ris-wiki/wiki/regions-Adraistaia) · [Agalassia](/Tarnholm/ris-wiki/wiki/regions-Agalassia) · [Arbia](/Tarnholm/ris-wiki/wiki/regions-Arbia) · [Arsa](/Tarnholm/ris-wiki/wiki/regions-Arsa) · [Audoumbaria](/Tarnholm/ris-wiki/wiki/regions-Audoumbaria) · [Chatriaia](/Tarnholm/ris-wiki/wiki/regions-Chatriaia) · [Gandaritis](/Tarnholm/ris-wiki/wiki/regions-Gandaritis) · [Glausaia](/Tarnholm/ris-wiki/wiki/regions-Glausaia) · [Hydaspes](/Tarnholm/ris-wiki/wiki/regions-Hydaspes) · [Indos](/Tarnholm/ris-wiki/wiki/regions-Indos) · [Kaspeiraia](/Tarnholm/ris-wiki/wiki/regions-Kaspeiraia) · [Kathaia](/Tarnholm/ris-wiki/wiki/regions-Kathaia) · [Kounindia](/Tarnholm/ris-wiki/wiki/regions-Kounindia) · [Mallia](/Tarnholm/ris-wiki/wiki/regions-Mallia) · [Mousikania](/Tarnholm/ris-wiki/wiki/regions-Mousikania) · [Oreitaia](/Tarnholm/ris-wiki/wiki/regions-Oreitaia) · [Pandoouia](/Tarnholm/ris-wiki/wiki/regions-Pandoouia) · [Patalene](/Tarnholm/ris-wiki/wiki/regions-Patalene) · [Portikania](/Tarnholm/ris-wiki/wiki/regions-Portikania) · [Samboia](/Tarnholm/ris-wiki/wiki/regions-Samboia) · [Sibia](/Tarnholm/ris-wiki/wiki/regions-Sibia) · [Sogdia-Indos](/Tarnholm/ris-wiki/wiki/regions-Sogdia-Indos) · [Sopeitheia](/Tarnholm/ris-wiki/wiki/regions-Sopeitheia) · [Sydrakaia](/Tarnholm/ris-wiki/wiki/regions-Sydrakaia) · [Syrastrene](/Tarnholm/ris-wiki/wiki/regions-Syrastrene)

## Ingaunian

The homeland of **Ingauni**.
Region: [Ingaunia](/Tarnholm/ris-wiki/wiki/regions-Ingaunia)

## Insubrian

The homeland of **Insubres**.
Regions: [Insubria](/Tarnholm/ris-wiki/wiki/regions-Insubria) · [Insubria Meridionalis](/Tarnholm/ris-wiki/wiki/regions-Insubria_Meridionalis)

## Issaian

The homeland of **Issa**.
Region: [Issa](/Tarnholm/ris-wiki/wiki/regions-Issa)

## Istrian

The homeland of **Histria**.
Region: [Halmyris](/Tarnholm/ris-wiki/wiki/regions-Halmyris)

## Italic

The homeland of **Italics**.
Region: [Paelignia-Marsica](/Tarnholm/ris-wiki/wiki/regions-Paelignia-Marsica)

## Ivernian

The homeland of **Iverni**.
Region: [Ivernia Meridionalis](/Tarnholm/ris-wiki/wiki/regions-Ivernia_Meridionalis)

## Kabylean

The homeland of **Cabyle**.
Region: [Kabylia](/Tarnholm/ris-wiki/wiki/regions-Kabylia)

## Kian

The homeland of **Cius**.
Region: [Kianos Kolpos](/Tarnholm/ris-wiki/wiki/regions-Kianos_Kolpos)

## Knossian

The homeland of **Knossos**.
Region: [Minoa](/Tarnholm/ris-wiki/wiki/regions-Minoa)

## Kuchean

The homeland of **Kucha**.
Region: [Gusan](/Tarnholm/ris-wiki/wiki/regions-Gusan)

## Kushite

The homeland of **Kush**.
Regions: [Aborepi](/Tarnholm/ris-wiki/wiki/regions-Aborepi) · [Euonymitaia](/Tarnholm/ris-wiki/wiki/regions-Euonymitaia) · [Medwi](/Tarnholm/ris-wiki/wiki/regions-Medwi) · [Napa](/Tarnholm/ris-wiki/wiki/regions-Napa) · [Notia Euonymitaia](/Tarnholm/ris-wiki/wiki/regions-Notia_Euonymitaia) · [Notia Meroitis](/Tarnholm/ris-wiki/wiki/regions-Notia_Meroitis) · [Pedeme](/Tarnholm/ris-wiki/wiki/regions-Pedeme) · [Sirtibis](/Tarnholm/ris-wiki/wiki/regions-Sirtibis)

## Kydonian

The homeland of **Kydonia**.
Region: [Kydoniatis](/Tarnholm/ris-wiki/wiki/regions-Kydoniatis)

## Kyrenaean

The homeland of **Cyrene**.
Regions: [Barke](/Tarnholm/ris-wiki/wiki/regions-Barke) · [Euesperidai](/Tarnholm/ris-wiki/wiki/regions-Euesperidai) · [Kyrenaike](/Tarnholm/ris-wiki/wiki/regions-Kyrenaike) · [Taucheira](/Tarnholm/ris-wiki/wiki/regions-Taucheira)

## Kyzikan

The homeland of **Cyzicus**.
Region: [Arktonnesos](/Tarnholm/ris-wiki/wiki/regions-Arktonnesos)

## Labeataean

The homeland of **Labeatae**.
Regions: [Boreia Labeataia](/Tarnholm/ris-wiki/wiki/regions-Boreios_Labeataia) · [Labeataia](/Tarnholm/ris-wiki/wiki/regions-Labeataia)

## Lacetanian

The homeland of **Lacetani**.
Region: [Lacetania](/Tarnholm/ris-wiki/wiki/regions-Lacetania)

## Langobardian

The homeland of **Langobardi**.
Region: [Langobardia](/Tarnholm/ris-wiki/wiki/regions-Langobardia)

## Lesser armenian

The homeland of **Armenia Minor**.
Regions: [Akilisene](/Tarnholm/ris-wiki/wiki/regions-Akilisene) · [Karanitis](/Tarnholm/ris-wiki/wiki/regions-Karanitis) · [Mikra Armenia](/Tarnholm/ris-wiki/wiki/regions-Mikra_Armenia)

## Liburnian

The homeland of **Liburni**.
Regions: [Liburnia](/Tarnholm/ris-wiki/wiki/regions-Liburnia) · [Liburnia Orientalis](/Tarnholm/ris-wiki/wiki/regions-Liburnia_Orientalis) · [Liburnia Septentrionalis](/Tarnholm/ris-wiki/wiki/regions-Liburnia_Septentrionalis) · [Seniensia](/Tarnholm/ris-wiki/wiki/regions-Seniensia) · [Sinus Liburnicus](/Tarnholm/ris-wiki/wiki/regions-Sinus_Liburnicus)

## Libyan

The homeland of **Libyans**.
**No region carries this tag**, so it can never be satisfied as the mod ships.

## Lihyanite

The homeland of **Lihyan**.
Regions: [Lechienia](/Tarnholm/ris-wiki/wiki/regions-Lechienia) · [Notia Lechienia](/Tarnholm/ris-wiki/wiki/regions-Notia_Lechienia)

## Lucanian

The homeland of **Lucanians**.
Regions: [Lucania](/Tarnholm/ris-wiki/wiki/regions-Lucania) · [Lucania Vetus](/Tarnholm/ris-wiki/wiki/regions-Lucania_Vetus) · [Poseidonia](/Tarnholm/ris-wiki/wiki/regions-Poseidonia)

## Lugian

The homeland of **Lugii**.
Regions: [Haria](/Tarnholm/ris-wiki/wiki/regions-Haria) · [Helisia](/Tarnholm/ris-wiki/wiki/regions-Helisia) · [Helveconia](/Tarnholm/ris-wiki/wiki/regions-Helveconia) · [Manimia](/Tarnholm/ris-wiki/wiki/regions-Manimia) · [Naharvalia](/Tarnholm/ris-wiki/wiki/regions-Naharvalia)

## Lusitanian

The homeland of **Lusitanians**.
Regions: [Lusitania](/Tarnholm/ris-wiki/wiki/regions-Lusitania) · [Lusitania Occidentalis](/Tarnholm/ris-wiki/wiki/regions-Lusitania_Occidentalis) · [Lusitania Orientalis](/Tarnholm/ris-wiki/wiki/regions-Lusitania_Orientalis) · [Tagia](/Tarnholm/ris-wiki/wiki/regions-Tagia) · [Turdulorum Oppida](/Tarnholm/ris-wiki/wiki/regions-Turdulorum_Oppida)

## Lycian

The homeland of **Lycian League**.
Regions: [Arinna](/Tarnholm/ris-wiki/wiki/regions-Arinna) · [Lykia](/Tarnholm/ris-wiki/wiki/regions-Lykia) · [Myros](/Tarnholm/ris-wiki/wiki/regions-Myros) · [Telmessis](/Tarnholm/ris-wiki/wiki/regions-Telmessis) · [Tlawa](/Tarnholm/ris-wiki/wiki/regions-Tlawa) · [Tsenmure](/Tarnholm/ris-wiki/wiki/regions-Tsenmure)

## Lysiad

The homeland of **Lysiad Kingdom**.
Region: [Synnadia](/Tarnholm/ris-wiki/wiki/regions-Synnadia)

## Lyttian

The homeland of **Lyttos**.
Region: [Lyttos](/Tarnholm/ris-wiki/wiki/regions-Lyttos)

## Macedonian

The homeland of **Antigonid Kingdom, Seleucid Empire, Seleucid Rebels, Seleucid Rebels, Ptolemaic Empire, Ptolemaic Rebels**.
Regions: [Amphaxitis](/Tarnholm/ris-wiki/wiki/regions-Amphaxitis) · [Apamene](/Tarnholm/ris-wiki/wiki/regions-Apamene) · [Arsinoites-Aphroditopolites Nomoi](/Tarnholm/ris-wiki/wiki/regions-Arsinoites-Aphroditopolites_Nomoi) · [Bottiaia](/Tarnholm/ris-wiki/wiki/regions-Bottiaia) · [Chalkidike](/Tarnholm/ris-wiki/wiki/regions-Chalkidike) · [Datos](/Tarnholm/ris-wiki/wiki/regions-Datos) · [Emathia](/Tarnholm/ris-wiki/wiki/regions-Emathia) · [Gynaikopolites Nomos](/Tarnholm/ris-wiki/wiki/regions-Gynaikopolites_Nomos) · [Leuke Akte](/Tarnholm/ris-wiki/wiki/regions-Leuke_Akte) · [Magnesia](/Tarnholm/ris-wiki/wiki/regions-Magnesia) · [Mesopotamia](/Tarnholm/ris-wiki/wiki/regions-Mesopotamia) · [Mygdonia](/Tarnholm/ris-wiki/wiki/regions-Mygdonia) · [Notia Bottiaia](/Tarnholm/ris-wiki/wiki/regions-Notia_Bottiaia) · [Pieria](/Tarnholm/ris-wiki/wiki/regions-Pieria) · [Pieria-Syria](/Tarnholm/ris-wiki/wiki/regions-Pieria-Syria) · [Syria](/Tarnholm/ris-wiki/wiki/regions-Syria) · [Thinites-Diospolites Mikros Nomoi](/Tarnholm/ris-wiki/wiki/regions-Thinites-Diospolites_Mikros_Nomoi)

## Maedian

The homeland of **Maedi**.
Region: [Maidia](/Tarnholm/ris-wiki/wiki/regions-Maidia)

## Mamertine

The homeland of **Mamertines**.
Region: [Mamertina](/Tarnholm/ris-wiki/wiki/regions-Mamertina)

## Marcomannian

The homeland of **Marcomanni**.
Region: [Marcomannia Vetus](/Tarnholm/ris-wiki/wiki/regions-Marcomannia_Vetus)

## Masaesylian

The homeland of **Masaesyli**.
Regions: [Masaesylia Septentrionalis](/Tarnholm/ris-wiki/wiki/regions-Masaesylia_Septentrionalis) · [Shigan](/Tarnholm/ris-wiki/wiki/regions-Shigan)

## Massaliote

The homeland of **Massalia**.
Regions: [Hellenike Arekomikia](/Tarnholm/ris-wiki/wiki/regions-Hellenike_Arekomikia) · [Hellenike Dekiataia](/Tarnholm/ris-wiki/wiki/regions-Hellenike_Dekiataia) · [Segobrigia](/Tarnholm/ris-wiki/wiki/regions-Segobrigia)

## Massylian

The homeland of **Massylii**.
Regions: [Tobgaxag](/Tarnholm/ris-wiki/wiki/regions-Tobgaxag) · [Zama Meizon](/Tarnholm/ris-wiki/wiki/regions-Zama_Meizon)

## Maurian

The homeland of **Mauri**.
Regions: [Mauretania](/Tarnholm/ris-wiki/wiki/regions-Mauretania) · [Mauretania Meridionalis](/Tarnholm/ris-wiki/wiki/regions-Mauretania_Meridionalis) · [Mauretania Orientalis](/Tarnholm/ris-wiki/wiki/regions-Mauretania_Orientalis) · [Mauretania Septentrionalis](/Tarnholm/ris-wiki/wiki/regions-Mauretania_Septentrionalis)

## Mauryan

The homeland of **Maurya Empire**.
Regions: [The Road to Methora](/Tarnholm/ris-wiki/wiki/regions-The_Road_to_Methora) · [The Road to Palibothra](/Tarnholm/ris-wiki/wiki/regions-The_Road_to_Palibothra)

## Megalopolitan

The homeland of **Megalopolis**.
Region: [Arkadia](/Tarnholm/ris-wiki/wiki/regions-Arkadia)

## Messapian

The homeland of **Messapians**.
Regions: [Calabria](/Tarnholm/ris-wiki/wiki/regions-Calabria) · [Salentinia](/Tarnholm/ris-wiki/wiki/regions-Salentinia)

## Messenian

The homeland of **Messene**.
Region: [Messenia](/Tarnholm/ris-wiki/wiki/regions-Messenia)

## Milesian

The homeland of **Miletus**.
Region: [Latmikos Kolpos](/Tarnholm/ris-wiki/wiki/regions-Latmikos_Kolpos)

## Minaean

The homeland of **Minaeans**.
Regions: [Boreia Minaia](/Tarnholm/ris-wiki/wiki/regions-Boreia_Minaia) · [Nagran](/Tarnholm/ris-wiki/wiki/regions-Nagran) · [Nalhan](/Tarnholm/ris-wiki/wiki/regions-Nalhan) · [Nashaq](/Tarnholm/ris-wiki/wiki/regions-Nashaq) · [Qarnawu](/Tarnholm/ris-wiki/wiki/regions-Qarnawu) · [Yathil](/Tarnholm/ris-wiki/wiki/regions-Yathil)

## Mossynoecian

The homeland of **Mossynoeci**.
Region: [Mossynoikia](/Tarnholm/ris-wiki/wiki/regions-Mossynoikia)

## Musulamian

The homeland of **Musulamii**.
Regions: [Gaetulia](/Tarnholm/ris-wiki/wiki/regions-Gaetulia) · [Gaetulia Septentrionalis](/Tarnholm/ris-wiki/wiki/regions-Gaetulia_Septentrionalis) · [Melanogaetulia](/Tarnholm/ris-wiki/wiki/regions-Melanogaetulia) · [Musulamia](/Tarnholm/ris-wiki/wiki/regions-Musulamia) · [Nicivia-Suburburia](/Tarnholm/ris-wiki/wiki/regions-Nicivia-Suburburia)

## Nabataean

The homeland of **Nabataea**.
Regions: [Hesperos Arabia](/Tarnholm/ris-wiki/wiki/regions-Hesperos_Arabia) · [Raqemo](/Tarnholm/ris-wiki/wiki/regions-Raqemo)

## Nasamonian

The homeland of **Nasamones**.
Region: [Nasamonia](/Tarnholm/ris-wiki/wiki/regions-Nasamonia)

## Nervian

The homeland of **Nervii**.
Region: [Nervia](/Tarnholm/ris-wiki/wiki/regions-Nervia)

## Norician

The homeland of **Norici**.
Regions: [Noricum](/Tarnholm/ris-wiki/wiki/regions-Noricum) · [Noricum Occidentale](/Tarnholm/ris-wiki/wiki/regions-Noricum_Occidentale) · [Noricum Septentrionale](/Tarnholm/ris-wiki/wiki/regions-Noricum_Septentrionale)

## Odrysian

The homeland of **Odrysian Kingdom**.
Regions: [Brenaia](/Tarnholm/ris-wiki/wiki/regions-Brenaia) · [Eumolpia](/Tarnholm/ris-wiki/wiki/regions-Eumolpia) · [Kabylia](/Tarnholm/ris-wiki/wiki/regions-Kabylia) · [Koilaletia](/Tarnholm/ris-wiki/wiki/regions-Koilaletia) · [Basilike Brenaia](/Tarnholm/ris-wiki/wiki/regions-Odrysia) · [Pyrogeria](/Tarnholm/ris-wiki/wiki/regions-Pyrogeria)

## Olbian

The homeland of **Olbia**.
Region: [Olbiana](/Tarnholm/ris-wiki/wiki/regions-Olbiana)

## Ordovician

The homeland of **Ordovices**.
Regions: [Mona](/Tarnholm/ris-wiki/wiki/regions-Mona) · [Ordovicia](/Tarnholm/ris-wiki/wiki/regions-Ordovicia) · [Ordovicia Meridionalis](/Tarnholm/ris-wiki/wiki/regions-Ordovicia_Meridionalis)

## Oretanian

The homeland of **Oretani**.
Regions: [Oretania](/Tarnholm/ris-wiki/wiki/regions-Oretania) · [Oretania Meridionalis](/Tarnholm/ris-wiki/wiki/regions-Oretania_Meridionalis) · [Oretania Orientalis](/Tarnholm/ris-wiki/wiki/regions-Oretania_Orientalis) · [Turdulia Orientalis](/Tarnholm/ris-wiki/wiki/regions-Turdulia_Orientalis)

## Osismian

The homeland of **Osismii**.
Region: [Osismia](/Tarnholm/ris-wiki/wiki/regions-Osismia)

## Osrhoenian

The homeland of **Osrhoene**.
Regions: [Anthemousia](/Tarnholm/ris-wiki/wiki/regions-Anthemousia) · [Kharranu](/Tarnholm/ris-wiki/wiki/regions-Kharranu) · [Osrhoene](/Tarnholm/ris-wiki/wiki/regions-Osrhoene)

## Paionian

The homeland of **Paeonia**.
Regions: [Agriania](/Tarnholm/ris-wiki/wiki/regions-Agriania) · [Axios](/Tarnholm/ris-wiki/wiki/regions-Axios) · [Deuriopos-Pelagonia](/Tarnholm/ris-wiki/wiki/regions-Deuriopos-Pelagonia) · [Erigonia](/Tarnholm/ris-wiki/wiki/regions-Erigonia) · [Paionia](/Tarnholm/ris-wiki/wiki/regions-Paionia)

## Palmyrene

The homeland of **Palmyra**.
Region: [Palmyrene](/Tarnholm/ris-wiki/wiki/regions-Palmyrene)

## Paphlagonian

The homeland of **Paphlagonia**.
Regions: [Boreia Paphlagonia](/Tarnholm/ris-wiki/wiki/regions-Boreia_Paphlagonia) · [Kimiatene](/Tarnholm/ris-wiki/wiki/regions-Kimiatene) · [Paphlagonia](/Tarnholm/ris-wiki/wiki/regions-Paphlagonia)

## Parnian

The homeland of **Parni**.
Regions: [Apauarktikene](/Tarnholm/ris-wiki/wiki/regions-Apauarktikene) · [Komisene](/Tarnholm/ris-wiki/wiki/regions-Komisene) · [Nisaia](/Tarnholm/ris-wiki/wiki/regions-Nisaia) · [Notia Parthia](/Tarnholm/ris-wiki/wiki/regions-Notia_Parthia) · [Parnia](/Tarnholm/ris-wiki/wiki/regions-Parnia) · [Parthia](/Tarnholm/ris-wiki/wiki/regions-Parthia) · [Rhagiane](/Tarnholm/ris-wiki/wiki/regions-Rhagiane) · [Tapyria-Kyrtia](/Tarnholm/ris-wiki/wiki/regions-Tapyria-Kyrtia) · [Xandia-Paria](/Tarnholm/ris-wiki/wiki/regions-Xandia-Paria)

## Pentapolitan

The homeland of **Pontic Pentapolis**.
Regions: [Antheia](/Tarnholm/ris-wiki/wiki/regions-Antheia) · [Kallatia](/Tarnholm/ris-wiki/wiki/regions-Kallatia) · [Mesambria](/Tarnholm/ris-wiki/wiki/regions-Mesambria) · [Odessia](/Tarnholm/ris-wiki/wiki/regions-Odessia) · [Tomea](/Tarnholm/ris-wiki/wiki/regions-Tomea)

## Pergamene

The homeland of **Pergamon**.
Region: [Kaikia](/Tarnholm/ris-wiki/wiki/regions-Kaikia)

## Persian

The homeland of **Persis**.
Regions: [Pasargadaia-Kyrtia](/Tarnholm/ris-wiki/wiki/regions-Pasargadaia-Kyrtia) · [Persia](/Tarnholm/ris-wiki/wiki/regions-Persia)

## Picentine

The homeland of **Picentes**.
Region: [Picenum](/Tarnholm/ris-wiki/wiki/regions-Picenum)

## Pontic

The homeland of **Pontus**.
Regions: [Phanaroia](/Tarnholm/ris-wiki/wiki/regions-Phanaroia) · [Pimolisene](/Tarnholm/ris-wiki/wiki/regions-Pimolisene) · [Pontos](/Tarnholm/ris-wiki/wiki/regions-Pontos)

## Prienian

The homeland of **Priene**.
Region: [Mykale](/Tarnholm/ris-wiki/wiki/regions-Mykale)

## Qatabanian

The homeland of **Qataban**.
Regions: [Haribut](/Tarnholm/ris-wiki/wiki/regions-Haribut) · [Kattabaneia](/Tarnholm/ris-wiki/wiki/regions-Kattabaneia) · [Marda](/Tarnholm/ris-wiki/wiki/regions-Marda)

## Quadian

The homeland of **Quadi**.
Region: [Quadia Vetus](/Tarnholm/ris-wiki/wiki/regions-Quadia_Vetus)

## Rhodian

The homeland of **Rhodes**.
Regions: [Notios Rhodos](/Tarnholm/ris-wiki/wiki/regions-Notios_Rhodos) · [Rhodos](/Tarnholm/ris-wiki/wiki/regions-Rhodos)

## Rhoxolanian

The homeland of **Rhoxolani**.
Region: [Rhoxolania](/Tarnholm/ris-wiki/wiki/regions-Rhoxolania)

## Roman

The homeland of **Rome, Roman Rebels, Roman Rebels, The Roman Senate**.
Region: [Roma](/Tarnholm/ris-wiki/wiki/regions-Roma)

## Royal sarmatian

The homeland of **Royal Sarmatians**.
Regions: [Basilike Sauromataia](/Tarnholm/ris-wiki/wiki/regions-Basilike_Sauromataia) · [Sauromataia](/Tarnholm/ris-wiki/wiki/regions-Sauromataia)

## Royal scythian

The homeland of **Royal Scythians**.
Regions: [Basilike Skythia](/Tarnholm/ris-wiki/wiki/regions-Basilike_Skythia) · [Megale Chersonesos](/Tarnholm/ris-wiki/wiki/regions-Megale_Chersonesos) · [Nomadike Skythia](/Tarnholm/ris-wiki/wiki/regions-Nomadike_Skythia) · [Notia Basilike Skythia](/Tarnholm/ris-wiki/wiki/regions-Notia_Basilike_Skythia)

## Sabaean

The homeland of **Saba**.
Regions: [Manahiytim](/Tarnholm/ris-wiki/wiki/regions-Manahiytim) · [Sabaia](/Tarnholm/ris-wiki/wiki/regions-Sabaia) · [Swirwakh](/Tarnholm/ris-wiki/wiki/regions-Swirwakh)

## Saka

The homeland of **Saka**.
Regions: [Sakaia](/Tarnholm/ris-wiki/wiki/regions-Sakaia) · [Sakaraulia](/Tarnholm/ris-wiki/wiki/regions-Sakaraulia)

## Salassian

The homeland of **Salassi**.
Regions: [Salassia](/Tarnholm/ris-wiki/wiki/regions-Salassia) · [Salassia Meridionalis](/Tarnholm/ris-wiki/wiki/regions-Salassia_Meridionalis)

## Salluvian

The homeland of **Salluvii**.
Regions: [Avaticia](/Tarnholm/ris-wiki/wiki/regions-Avaticia) · [Salluvia](/Tarnholm/ris-wiki/wiki/regions-Salluvia)

## Samnite

The homeland of **Samnites**.
Regions: [Hirpinia](/Tarnholm/ris-wiki/wiki/regions-Hirpinia) · [Pentria-Carricinia](/Tarnholm/ris-wiki/wiki/regions-Pentria-Carricinia) · [Samnium](/Tarnholm/ris-wiki/wiki/regions-Samnium)

## Sardinian

The homeland of **Sardinians**.
Regions: [Balaria](/Tarnholm/ris-wiki/wiki/regions-Balaria) · [Iliensia](/Tarnholm/ris-wiki/wiki/regions-Iliensia)

## Sarsinate

The homeland of **Sarsinates**.
Region: [Sassinia](/Tarnholm/ris-wiki/wiki/regions-Sassinia)

## Scordiscian

The homeland of **Scordisci**.
Regions: [Boreia Skordiskia](/Tarnholm/ris-wiki/wiki/regions-Boreia_Skordiskia) · [Skordiskia](/Tarnholm/ris-wiki/wiki/regions-Skordiskia)

## Selgian

The homeland of **Selge**.
Region: [Eurymedoneia](/Tarnholm/ris-wiki/wiki/regions-Eurymedoneia)

## Senonian

The homeland of **Senones**.
Regions: [Senonia](/Tarnholm/ris-wiki/wiki/regions-Senonia) · [Senonia Orientalis](/Tarnholm/ris-wiki/wiki/regions-Senonia_Orientalis) · [Senonia Septentrionalis](/Tarnholm/ris-wiki/wiki/regions-Senonia_Septentrionalis)

## Sequanian

The homeland of **Sequani**.
Regions: [Sequania](/Tarnholm/ris-wiki/wiki/regions-Sequania) · [Sequania Meridionalis](/Tarnholm/ris-wiki/wiki/regions-Sequania_Meridionalis) · [Sequania Orientalis](/Tarnholm/ris-wiki/wiki/regions-Sequania_Orientalis)

## Sidonian

The homeland of **Sidon**.
Region: [Zidun](/Tarnholm/ris-wiki/wiki/regions-Zidun)

## Silurian

The homeland of **Silures**.
Regions: [Siluria](/Tarnholm/ris-wiki/wiki/regions-Siluria) · [Siluria Orientalis](/Tarnholm/ris-wiki/wiki/regions-Siluria_Orientalis)

## Sinopian

The homeland of **Sinope**.
Region: [Sinopeia](/Tarnholm/ris-wiki/wiki/regions-Sinopeia)

## Siracian

The homeland of **Siraces**.
Regions: [Pandaia](/Tarnholm/ris-wiki/wiki/regions-Pandaia) · [Sirakene](/Tarnholm/ris-wiki/wiki/regions-Sirakene)

## Sophenian

The homeland of **Sophene**.
Regions: [Hesperos Sophene](/Tarnholm/ris-wiki/wiki/regions-Hesperos_Sophene) · [Sophene](/Tarnholm/ris-wiki/wiki/regions-Sophene)

## Sotiate

The homeland of **Sotiates**.
Region: [Sotiatia](/Tarnholm/ris-wiki/wiki/regions-Sotiatia)

## Spartan

The homeland of **Sparta**.
Regions: [Lakonia](/Tarnholm/ris-wiki/wiki/regions-Lakonia) · [Lakonikos Kolpos](/Tarnholm/ris-wiki/wiki/regions-Lakonikos_Kolpos)

## Suebian

The homeland of **Semnones**.
Region: [Semnonia](/Tarnholm/ris-wiki/wiki/regions-Semnonia)

## Sugambrian

The homeland of **Sugambri**.
Region: [Sugambria](/Tarnholm/ris-wiki/wiki/regions-Sugambria)

## Syracusan

The homeland of **Syracuse**.
Region: [Trinakria](/Tarnholm/ris-wiki/wiki/regions-Trinakria)

## Tarentine

The homeland of **Taras**.
Region: [Taras](/Tarnholm/ris-wiki/wiki/regions-Taras)

## Tauriscian

The homeland of **Taurisci**.
Regions: [Hercuniatia](/Tarnholm/ris-wiki/wiki/regions-Hercuniatia) · [Tauriscia](/Tarnholm/ris-wiki/wiki/regions-Tauriscia) · [Tauriscia Centralis](/Tarnholm/ris-wiki/wiki/regions-Tauriscia_Centralis) · [Tauriscia Meridionalis](/Tarnholm/ris-wiki/wiki/regions-Tauriscia_Meridionalis) · [Tauriscia Occidentalis](/Tarnholm/ris-wiki/wiki/regions-Tauriscia_Occidentalis) · [Tauriscia Orientalis](/Tarnholm/ris-wiki/wiki/regions-Tauriscia_Orientalis)

## Tencterian

The homeland of **Tencteri**.
Region: [Tencteria Vetus](/Tarnholm/ris-wiki/wiki/regions-Tencteria_Vetus)

## Teuriscian

The homeland of **Teurisci**.
Regions: [Teuriscia](/Tarnholm/ris-wiki/wiki/regions-Teuriscia) · [Teuriscia Occidentalis](/Tarnholm/ris-wiki/wiki/regions-Teuriscia_Occidentalis)

## Thamudean

The homeland of **Thamud**.
Region: [Thamoudaia](/Tarnholm/ris-wiki/wiki/regions-Thamoudaia)

## Thessalian

The homeland of **Thessalian League**.
Regions: [Histiaiotis](/Tarnholm/ris-wiki/wiki/regions-Histiaiotis) · [Pelasgiotis](/Tarnholm/ris-wiki/wiki/regions-Pelasgiotis) · [Thessalia](/Tarnholm/ris-wiki/wiki/regions-Thessalia) · [Thessaliotis](/Tarnholm/ris-wiki/wiki/regions-Thessaliotis)

## Timbuktuan

The homeland of **Timbuktu**.
Region: [Nigiria Septentrionalis](/Tarnholm/ris-wiki/wiki/regions-Nigiria_Septentrionalis)

## Trapezountine

The homeland of **Trapezus**.
Region: [Hellenike Makronia](/Tarnholm/ris-wiki/wiki/regions-Hellenike_Makronia)

## Treverian

The homeland of **Treveri**.
Regions: [Treveria](/Tarnholm/ris-wiki/wiki/regions-Treveria) · [Treveria Orientalis](/Tarnholm/ris-wiki/wiki/regions-Treveria_Orientalis)

## Triballian

The homeland of **Triballi**.
Regions: [Hesperos Triballia](/Tarnholm/ris-wiki/wiki/regions-Hesperos_Triballia) · [Triballia](/Tarnholm/ris-wiki/wiki/regions-Triballia)

## Trinovantian

The homeland of **Trinovantes**.
Regions: [Trinobantia](/Tarnholm/ris-wiki/wiki/regions-Trinobantia) · [Trinobantia Orientalis](/Tarnholm/ris-wiki/wiki/regions-Trinobantia_Orientalis)

## Tylisian

The homeland of **Tylis**.
Region: [Tyle](/Tarnholm/ris-wiki/wiki/regions-Tyle)

## Tyragetic

The homeland of **Tyragetae**.
Region: [Tyragetia](/Tarnholm/ris-wiki/wiki/regions-Tyragetia)

## Tyrian

The homeland of **Tyre**.
Region: [Zur](/Tarnholm/ris-wiki/wiki/regions-Zur)

## Ubian

The homeland of **Ubii**.
Region: [Ubia Vetus](/Tarnholm/ris-wiki/wiki/regions-Ubia_Vetus)

## Usipetan

The homeland of **Usipetes**.
Region: [Usipetia Vetus](/Tarnholm/ris-wiki/wiki/regions-Usipetia_Vetus)

## Vaccaean

The homeland of **Vaccaei**.
Regions: [Helmantike](/Tarnholm/ris-wiki/wiki/regions-Helmantike) · [Vaccaea](/Tarnholm/ris-wiki/wiki/regions-Vaccaea) · [Vaccaea Durica](/Tarnholm/ris-wiki/wiki/regions-Vaccaea_Durica) · [Vaccaea Meridionalis](/Tarnholm/ris-wiki/wiki/regions-Vaccaea_Meridionalis) · [Vaccaea Occidentalis](/Tarnholm/ris-wiki/wiki/regions-Vaccaea_Occidentalis)

## Vasconian

The homeland of **Vascones**.
Regions: [Vasconia](/Tarnholm/ris-wiki/wiki/regions-Vasconia) · [Vasconia Maritima](/Tarnholm/ris-wiki/wiki/regions-Vasconia_Maritima) · [Vasconia Meridionalis](/Tarnholm/ris-wiki/wiki/regions-Vasconia_Meridionalis)

## Venedic

The homeland of **Venedae**.
Region: [Venedia](/Tarnholm/ris-wiki/wiki/regions-Venedia)

## Venetic

The homeland of **Veneti**.
Regions: [Venetia](/Tarnholm/ris-wiki/wiki/regions-Venetia) · [Venetia Occidentalis](/Tarnholm/ris-wiki/wiki/regions-Venetia_Occidentalis) · [Venetia Orientalis](/Tarnholm/ris-wiki/wiki/regions-Venetia_Orientalis)

## Vettonian

The homeland of **Vettones**.
Regions: [Helmantike](/Tarnholm/ris-wiki/wiki/regions-Helmantike) · [Vettonia](/Tarnholm/ris-wiki/wiki/regions-Vettonia) · [Vettonia Meridionalis](/Tarnholm/ris-wiki/wiki/regions-Vettonia_Meridionalis) · [Vettonia Montana](/Tarnholm/ris-wiki/wiki/regions-Vettonia_Montana) · [Vettonia Septentrionalis](/Tarnholm/ris-wiki/wiki/regions-Vettonia_Septentrionalis)

## Vindelician

The homeland of **Vindelici**.
Regions: [Brigantia-Alpes](/Tarnholm/ris-wiki/wiki/regions-Brigantia-Alpes) · [Catenatia](/Tarnholm/ris-wiki/wiki/regions-Catenatia) · [Cosuanetia](/Tarnholm/ris-wiki/wiki/regions-Cosuanetia) · [Estionia](/Tarnholm/ris-wiki/wiki/regions-Estionia) · [Licatia-Focunatia](/Tarnholm/ris-wiki/wiki/regions-Licatia-Focunatia) · [Rucinatia](/Tarnholm/ris-wiki/wiki/regions-Rucinatia)

## Volcaean

The homeland of **Volcae, Volcae (Gaul)**.
Regions: [Arecomicia](/Tarnholm/ris-wiki/wiki/regions-Arecomicia) · [Hercynia](/Tarnholm/ris-wiki/wiki/regions-Hercynia) · [Tectosagia](/Tarnholm/ris-wiki/wiki/regions-Tectosagia) · [Volcaea](/Tarnholm/ris-wiki/wiki/regions-Volcaea) · [Volcaea Orientalis](/Tarnholm/ris-wiki/wiki/regions-Volcaea_Orientalis) · [Volcaea Septentrionalis](/Tarnholm/ris-wiki/wiki/regions-Volcaea_Septentrionalis)

## Volsinian

The homeland of **Volsinii**.
Region: [Velzna](/Tarnholm/ris-wiki/wiki/regions-Velzna)

<!-- TEAM-NOTES -- everything below this line is kept when the wiki is re-imported -->
