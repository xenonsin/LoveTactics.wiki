<!-- GENERATED from data/ by `. wiki-gen` (tools/wiki_gen.lua). Edit the blueprint, not this page. Class: druid -->

# Druid items

An **earned subclass**, opened by Hunter 5.

> Changes shape mid-fight. Wild Shape trades your whole grid for a beast form for a few turns. Bear holds ground, wolf covers it.

**22 items** — [Weapons](#weapons) 1 · [Armor](#armor) 1 · [Utility](#utility) 5 · [Abilities](#abilities) 15

Rank is the 0–15 ladder a piece sits on: how deep in the rift it falls, or how far up the class it is sold. Stats read *forge 0 → fully forged*. **Dropped by** names the body you can go and take one off — follow it to that body's own entry for the rest of what it carries; blank means no body is known for it and it comes out of the rift's depth-banded draw instead. **Statuses** names every status the piece applies, ends, wards or plays off — follow one to [Statuses](Statuses) for what it does and everything else that touches it. See [Items](Items) for the whole catalogue and [Bestiary](Bestiary) for the bodies.

## Weapons

| Item | Stats | Use | Traits | Tags | Rank | Source | Dropped by |
| --- | --- | --- | --- | --- | :--: | --- | --- |
| <a name="weapon_spruce_staff" id="weapon_spruce_staff"></a>**Spruce Staff**<br>Replaces Wait with Focus. Each turn you attack nothing, a root rises beside you. Foes cannot cross Roots.<br>`weapon_spruce_staff` | Damage 11 → 21<br>Focus Mana 9 → 19 | Enemy · reach 1 · 6 stamina · speed 4 | **Spruce Staff** — Each turn you attack nothing, a root rises on an empty tile beside you. Foes cannot cross Roots. | `staff` `magical` `melee` | 10 | Rift only | [The Old Spruce](Bestiary-Elemental#the-old-spruce) |

## Armor

| Item | Stats | Traits | Tags | Rank | Source | Dropped by |
| --- | --- | --- | --- | :--: | --- | --- |
| <a name="armor_stalkers_pelt" id="armor_stalkers_pelt"></a>**Stalker's Pelt**<br>On being attacked: strike first; a kill stops the blow before it lands.<br>`armor_stalkers_pelt` | Defense 4 → 14<br>Movement -1<br>Resist physical 1 | **Keen Senses** — You feel the attack coming and strike first, spending a swing's stamina. Kill them and the blow never lands. | `hide` | 9 | Found | • [Elf Druid](Adventurers#druid) *(carried)*<br>• [Skeleton Archer](Bestiary-Undead#skeleton-archer) |

## Utility

| Item | Stats | Use | Traits | Statuses | Tags | Rank | Source | Dropped by |
| --- | --- | --- | --- | --- | --- | :--: | --- | --- |
| <a name="utility_heartwood" id="utility_heartwood"></a>**Heartwood**<br>Plants a sapling beside you. While it stands, the next killing blow leaves you at 1, beside it.<br>`utility_heartwood` | — | Yourself · 12 mana · speed 4 | — | [Heartbound](Statuses#status_heartbound) | `nature` | 15 | Found | [Hamadryad](Bestiary-Demon#hamadryad) |
| <a name="utility_swailing_brand" id="utility_swailing_brand"></a>**Swailing Brand**<br>Sets off the ground on a tile: whatever it does, it does to everything beside it, once.<br>`utility_swailing_brand` | Damage 10 → 20 | Tile · reach 4 · square 1 · 12 mana · speed 6 | — | — | `charm` `nature` `zone` | 13 | Rift only | [Meandering Stag](Bestiary-Beast#meandering-stag) |
| <a name="utility_borrowed_pelt" id="utility_borrowed_pelt"></a>**The Borrowed Pelt**<br>Turns you into a wyrm, gaining Wyrm Shape. Reserves mana while worn.<br>`utility_borrowed_pelt` | Damage 2 | Yourself · speed 5 | — | [Wyrm Shape](Statuses#status_wild_shape_wyrm) | `signature` `primal` `illusion` | 5 | Signature relic | — |
| <a name="utility_the_pit_grows" id="utility_the_pit_grows"></a>**The Pit Grows**<br>When a foe dies within 2 tiles of you, a Mandrake of yours sprouts where it fell.<br>`utility_the_pit_grows` | — | — | **The Pit Grows** — When a body dies near the bearer, a Mandrake sprouts where it fell. | — | `nature` | 9 | Rift only | [Alraune Anchoress](Bestiary-Demon#alraune-anchoress) |
| <a name="utility_trackless_boots" id="utility_trackless_boots"></a>**Trackless Boots**<br>Crosses forest, sand, snow and rubble at the cost of open field.<br>`utility_trackless_boots` | Movement 1 | — | — | — | `boots` | 5 | Found | — |

## Abilities

| Item | Stats | Use | Statuses | Tags | Rank | Source | Dropped by |
| --- | --- | --- | --- | --- | :--: | --- | --- |
| <a name="ability_briarfloor" id="ability_briarfloor"></a>**Briarfloor**<br>Grows thorn ground around a foe: foes take damage for every tile of it they cross.<br>`ability_briarfloor` | — | Enemy · reach 4 · diamond 1 · 10 mana · speed 4 | — | `nature` | 7 | 390g | — |
| <a name="ability_draw_breath" id="ability_draw_breath"></a>**Draw Breath**<br>Winds up, then drags every foe in a band toward you. A foe at 25% health or less that reaches you is swallowed whole.<br>`ability_draw_breath` | Damage 7 → 17 | Tile · reach 3 · area · 10 stamina · speed 4 · wind-up 3 | — | `wind` `physical` | 5 | Rift only | **[Gula, the Unsated](Bestiary-Beast#gula-the-unsated)**<br>Gluttony general, #2 in the queue |
| <a name="ability_gallows_seed" id="ability_gallows_seed"></a>**Gallows Seed**<br>Plants a seed in a foe: every heal it receives comes to you instead.<br>`ability_gallows_seed` | Damage 9 → 19 | Enemy · reach 4 · 10 mana · speed 4 | [Gallows Seed](Statuses#status_gallows_seed) | `nature` `magical` | 5 | Rift only | • [Alraune](Bestiary-Demon#alraune)<br>• [Alraune Anchoress](Bestiary-Demon#alraune-anchoress) |
| <a name="ability_greenstep" id="ability_greenstep"></a>**Greenstep**<br>Teleport to a free tile beside one of your plants, up to 6 tiles away.<br>`ability_greenstep` | — | Tile · reach 6 · 8 mana · speed 3 | — | `nature` `movement` | 5 | 300g | — |
| <a name="ability_mandrake_sprout" id="ability_mandrake_sprout"></a>**Mandrake Sprout**<br>Plants a Mandrake of yours. It inflicts Root, and Stuns everything within 2 tiles when it dies.<br>`ability_mandrake_sprout` | — | Tile · reach 2 · 14 mana · speed 5 | — | `nature` `summon` | 15 | Rift only | • [Alraune](Bestiary-Demon#alraune)<br>• [Mandrake](Bestiary-Demon#mandrake) |
| <a name="ability_marids_tide" id="ability_marids_tide"></a>**Marid's Tide**<br>Flood a 3x3 area: every body inside is Wet, and you heal for each Wet foe.<br>`ability_marids_tide` | Damage 15 → 25 | Tile · reach 3 · square 1 · 12 mana · speed 4 | [Wet](Statuses#status_wet) | `water` `magical` | 13 | Rift only | [Marid](Bestiary-Elemental#marid) |
| <a name="ability_mistlight" id="ability_mistlight"></a>**Mistlight**<br>Lights a foe: it cannot hide, and the next shove throws it one tile further.<br>`ability_mistlight` | — | Enemy · reach 4 · 6 mana · speed 3 | [Mistlit](Statuses#status_mistlit) | `nature` `utility` | 5 | 210g | — |
| <a name="ability_quickset" id="ability_quickset"></a>**Quickset**<br>Grows a three-tile hedge across the lane behind a foe.<br>`ability_quickset` | — | Enemy · reach 4 · 10 mana · speed 3 | — | `nature` `earth` | 11 | 565g | — |
| <a name="ability_seedfall" id="ability_seedfall"></a>**Seedfall**<br>Plants a sapling on an empty tile: a small blocking plant.<br>`ability_seedfall` | — | Tile · reach 3 · 6 mana · speed 3 | — | `nature` `summon` | 5 | 255g | — |
| <a name="ability_thicketing" id="ability_thicketing"></a>**Thicketing**<br>Grows a ring of thorn around one tile: whatever is inside must cut its way out.<br>`ability_thicketing` | — | Tile · reach 5 · 10 stamina · speed 3 | — | `earth` | 12 | 610g | — |
| <a name="ability_thorn_whip" id="ability_thorn_whip"></a>**Thorn Whip**<br>Lashes a foe up to 3 tiles away and hauls it to your side.<br>`ability_thorn_whip` | Damage 12 → 22 | Enemy · reach 3 · 8 mana · speed 4 | — | `nature` `pierce` `magical` | 9 | 475g | — |
| <a name="ability_through_the_grain" id="ability_through_the_grain"></a>**Through the Grain**<br>Moves a foe beside one of your plants out beside another, as far from its allies as it can.<br>`ability_through_the_grain` | Damage 11 → 21 | Enemy · reach 5 · 14 mana · speed 5 | — | `nature` `magical` | 8 | 430g | — |
| <a name="ability_wild_shape_bear" id="ability_wild_shape_bear"></a>**Wild Shape: Bear**<br>Turns you into a bear, gaining Bear Shape. Reserves mana while worn.<br>`ability_wild_shape_bear` | — | Yourself · speed 6 | [Bear Shape](Statuses#status_wild_shape_bear) | `primal` `illusion` `utility` | 13 | 650g | — |
| <a name="ability_wild_shape_raven" id="ability_wild_shape_raven"></a>**Wild Shape: Raven**<br>Turns you into a raven, gaining Raven Shape. Reserves mana while worn.<br>`ability_wild_shape_raven` | — | Yourself · speed 5 | [Raven Shape](Statuses#status_wild_shape_raven) | `primal` `illusion` `utility` | 13 | 650g | — |
| <a name="ability_wild_shape_wolf" id="ability_wild_shape_wolf"></a>**Wild Shape: Wolf**<br>Turns you into a wolf, gaining Wolf Shape. Reserves mana while worn.<br>`ability_wild_shape_wolf` | — | Yourself · speed 5 | [Wolf Shape](Statuses#status_wild_shape_wolf) | `primal` `illusion` `utility` | 14 | 695g | — |

