> 📖 This wiki is an editable mirror. The **[styled site](https://tarnholm.github.io/ris-wiki/)** has search and full formatting.
>
> ⚠️ These pages are generated from the RIS data files — edits here are overwritten on the next import.

# RIS vs Vanilla — what is different

<img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/art/ris-logo.png" alt="Rome: Total Realism — Imperium Surrectum" width="128" style="float:none;margin:.2rem 0 1rem">

A player's guide to how **RTR: Imperium Surrectum** differs from vanilla *Rome: Total
War Remastered*. Every number here is counted from the game's own data files; anything
that could not be established says **not determined** rather than a guess.

## At a glance

| | Vanilla | RIS | Change | |
|---|---:|---:|---:|---:|
| Playable factions | 19 | 230 | +211 | 12.1x |
| Factions in the game | 21 | 239 | +218 | 11.4x |
| Regions on the map | 103 | 1,311 | +1,208 | 12.7x |
| Settlements at campaign start | 96 | 1,305 | +1,209 | 13.6x |
| Unit types in the roster | 261 | 1,697 | +1,436 | 6.5x |
| Cultures | 6 | 22 | +16 | 3.7x |
| Building chains | 39 | 82 | +43 | 2.1x |
| Building levels (total) | 157 | 156 | -1 | 0.99x |

The short version: **RIS is roughly an order of magnitude larger than vanilla in almost
every direction a player notices — but not uniformly.** The map and the unit roster grow
enormously. The building tree does not: it grows *sideways* rather than deeper. Those two
facts shape most of what plays differently.

## Viewing this locally

GitHub renders these pages if you browse the repository. To read them on your own machine
with the icons, cards and maps showing, **double-click `view-wiki.bat`** (or run
`./view-wiki.sh` on macOS/Linux). It needs Node.js and nothing else — no install step, no
internet, no account. Your browser opens on its own.

A viewer is needed because a browser shows a `.md` file as raw text, and these pages are
mostly tables. It also gives you the things a folder of files cannot: a search box over every
page (press `/` to jump to it), a sidebar to move between
sections, and a light/dark switch. The sortable tables below are ordinary HTML and work on
their own if you would rather not run anything.

There are **4,317** pages in total: one per faction, region,
unit and building chain, plus these overviews.

## Sortable tables

For anything you want to sort or search rather than read, these work on GitHub Pages with
no server:

- [Unit roster](/Tarnholm/ris-wiki/wiki/units) — all 1,172 units, sortable by any stat
- [Regions](/Tarnholm/ris-wiki/wiki/regions) — all 1,311, sortable and searchable
- [Factions](/Tarnholm/ris-wiki/wiki/factions) — sortable by what each starts with

### The world

| | Pages | What is on them |
|---|---:|---|
| [**All regions**](/Tarnholm/ris-wiki/wiki/regions) | 1,311 | The land: terrain, climate, fertility, water, port, and the trade goods placed inside its borders |
| [**All settlements**](/Tarnholm/ris-wiki/wiki/settlements) | 1,311 | The cities: size, population, who holds them, what is built, what can be raised |
| [**Settlement sizes**](/Tarnholm/ris-wiki/wiki/sizes) | 6 | Each rung of the ladder: the population it takes, what it first lets you build, how many start there |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/resource-icons/marble.png" alt="" width="24"><br>[**Trade goods**](/Tarnholm/ris-wiki/wiki/trade-goods) | 46 | What each good is worth, where on the map it is, who holds it, what it unlocks |
| [**Region tag reference**](/Tarnholm/ris-wiki/wiki/tags) | 9 | What a region's terrain, climate, water, port, recruitment zone, homeland and fertility each decide |
| [The map](/Tarnholm/ris-wiki/wiki/map-and-regions) | — | How the density compares with vanilla |

### Who plays it

| | Pages | What is on them |
|---|---:|---|
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/symbols/illyrian_kingdom.png" alt="" width="26"><br>[**All factions**](/Tarnholm/ris-wiki/wiki/factions) | 231 | Grouped by culture: what each starts with, its roster, its characters, its territory |
| [**Cultures**](/Tarnholm/ris-wiki/wiki/cultures) | 22 | Who is in each, what its settlements are drawn with, and what the mod gates on being it |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/belief-icons/indian.png" alt="" width="22"><br>[**Beliefs**](/Tarnholm/ris-wiki/wiki/religions) | 53 | Where each is on the map and at what strength, whose people it is, who follows it |
| [**Character traits**](/Tarnholm/ris-wiki/wiki/traits) | 30 | Every visible trait: its levels, effects, how it is gained, and the traits that pull against it |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/ancillary-icons/intrepid_explorer.png" alt="" width="24"><br>[**Retinue**](/Tarnholm/ris-wiki/wiki/ancillaries) | 27 | The followers, keepsakes and offices a character gathers, and the traits that attract them |
| [Factions overview](/Tarnholm/ris-wiki/wiki/factions-overview) | — | How crowded the world is beside vanilla |

### What they build and field

| | Pages | What is on them |
|---|---:|---|
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/cards/merc_bithynian_hoplites.png" alt="" width="34"><br>[**All units**](/Tarnholm/ris-wiki/wiki/units) | 1,172 | Stats, cards, who can recruit each one and what they need to build first |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/roman__city_plumbing.png" alt="" width="26"><br>[**All buildings**](/Tarnholm/ris-wiki/wiki/buildings) | 82 | Every chain: what each level does, what it costs, what it upgrades into |
| [Units overview](/Tarnholm/ris-wiki/wiki/units-overview) | — | How the roster compares with vanilla |
| [Buildings and economy](/Tarnholm/ris-wiki/wiki/buildings-and-economy) | — | A wider, shallower tree than vanilla's |

## About these pages

Generated by `scripts/gen-ris-wiki.js` in the Provincia repository, which reads the RIS
data files and the vanilla install and counts what it finds. Re-run it after a release to
refresh them. Figures marked **not determined** are ones the generator declined to publish —
usually because two independent counts of the same thing disagreed, which is a reason to
fix the generator rather than to trust a number.
