<!-- GENERATED from data/ by `. wiki-gen` (tools/wiki_gen.lua). Edit the blueprint, not this page. Class: saboteur -->

# Saboteur items

An **earned crossing**, opened by Alchemist 14 and Rogue 14.

> Plants charges and picks the moment. Explosives are placed on tiles unseen and set off on your own signal rather than on a timer.

**11 items** — [Weapons](#weapons) 1 · [Utility](#utility) 4 · [Abilities](#abilities) 5 · [Consumables](#consumables) 1

Rank is the 0–15 ladder a piece sits on: how deep in the rift it falls, or how far up the class it is sold. Stats read *forge 0 → fully forged*. **Dropped by** names the body you can go and take one off — follow it to that body's own entry for the rest of what it carries; blank means no body is known for it and it comes out of the rift's depth-banded draw instead. **Statuses** names every status the piece applies, ends, wards or plays off — follow one to [Statuses](Statuses) for what it does and everything else that touches it. See [Items](Items) for the whole catalogue and [Bestiary](Bestiary) for the bodies.

## Weapons

| Item | Stats | Use | Traits | Tags | Rank | Source | Dropped by |
| --- | --- | --- | --- | --- | :--: | --- | --- |
| <a name="weapon_deep_delvers_pick" id="weapon_deep_delvers_pick"></a>**Deep-Delver's Pick**<br>The first blow you land after surfacing from a Delve or Through the Rock is a critical.<br>`weapon_deep_delvers_pick` | Damage 16 → 26 | Enemy · reach 1 · 8 stamina · speed 5 | **Up From Below** — The first blow you land after surfacing from a Delve or Through the Rock is a critical. | `hammer` `impact` `physical` `melee` | 14 | Rift only | [Dwarf Skeleton](Bestiary-Undead#dwarf-skeleton) |

## Utility

| Item | Stats | Use | Traits | Tags | Rank | Source | Dropped by | Notes |
| --- | --- | --- | --- | --- | :--: | --- | --- | --- |
| <a name="utility_skull_lantern" id="utility_skull_lantern"></a>**Delver's Skull-Lantern**<br>Foes within 2 of you are Limned.<br>`utility_skull_lantern` | — | — | **Skull-Lantern** — Foes within 2 of you are Limned. | `light` | 14 | Rift only | [Dwarf Skeleton](Bestiary-Undead#dwarf-skeleton) | — |
| <a name="utility_never_alone" id="utility_never_alone"></a>**Never Alone**<br>Your hidden charges count as goblins, so you do not Cower beside one.<br>`utility_never_alone` | — | — | **Never Alone** — Your hidden charges count as goblins, so you do not Cower beside one. | `trinket` | 14 | Found | [Goblin Saboteur](Adventurers#saboteur) *(carried)* | — |
| <a name="utility_long_wait" id="utility_long_wait"></a>**The Long Wait**<br>Take 2 actions on your turn. Every turn costs twice the initiative.<br>`utility_long_wait` | — | — | — | `charm` | 14 | Found | — | rewrites a rule: burstActions, initiativeCost |
| <a name="utility_the_signal" id="utility_the_signal"></a>**The Signal**<br>Detonates every charge you planted and leaves Quicksand where each stood.<br>`utility_the_signal` | Damage 2 | Yourself · 8 stamina · speed 5 | — | `signature` `impact` | 14 | Signature relic | — | — |

## Abilities

| Item | Stats | Use | Statuses | Tags | Rank | Source | Dropped by |
| --- | --- | --- | --- | --- | :--: | --- | --- |
| <a name="ability_bring_it_down" id="ability_bring_it_down"></a>**Bring It Down**<br>Destroys a wall or object and leaves the rubble as treacherous ground.<br>`ability_bring_it_down` | — | Tile · reach 3 · 9 mana · speed 4 | — | `impact` | 14 | 255g | — |
| <a name="ability_delve" id="ability_delve"></a>**Delve**<br>Surfaces a turn later on a tile up to 5 away, striking adjacent foes. Each Delve adds 1 Damage, to 3.<br>`ability_delve` | Damage 9 → 19 | Tile · reach 5 · 6 stamina · speed 4 · wind-up 5 | [Cave-In](Statuses#status_cave_in)<br>[Deeper](Statuses#status_deeper)<br>[Surfaced](Statuses#status_surfaced)<br>[Underground](Statuses#status_underground) | `earth` `impact` `physical` | 14 | Rift only | • [Dwarf Delver](Bestiary-Humanoid#dwarf-delver)<br>• [Dwarf Skeleton](Bestiary-Undead#dwarf-skeleton) *(carried)*<br>• [The Hoard-Thane](Bestiary-Humanoid#the-hoard-thane) |
| <a name="ability_detonator" id="ability_detonator"></a>**Detonator**<br>Sets off every charge you have planted, wherever they are.<br>`ability_detonator` | — | Yourself · 4 stamina · speed 2 | — | `utility` | 14 | 430g | — |
| <a name="ability_ghost_kit" id="ability_ghost_kit"></a>**Ghost Kit**<br>Leaves Fire in area.<br>`ability_ghost_kit` | Damage 13 → 23 | Tile · reach 4 · square 1 · 8 stamina · speed 4 | — | `fire` `utility` | 14 | 650g | — |
| <a name="ability_set_charge" id="ability_set_charge"></a>**Set Charge**<br>Plants a blast charge on a tile: it detonates on the foe that crosses it.<br>`ability_set_charge` | — | Tile · reach 2 · 6 stamina · speed 4 | — | `utility` | 14 | 565g | — |

## Consumables

| Item | Use | Stack | Tags | Rank | Source |
| --- | --- | :--: | --- | :--: | --- |
| <a name="consumable_sappers_line" id="consumable_sappers_line"></a>**Sapper's Line**<br>Buries three charges in a line, fused for two of your turns.<br>`consumable_sappers_line` | Tile · reach 3 · speed 4 | 3 | `explosive` | 14 | 120g |

