<!-- GENERATED from data/ by `. wiki-gen` (tools/wiki_gen.lua). Edit the blueprint, not this page. Class: vanguard -->

# Vanguard items

An **earned crossing**, opened by Knight 12 and Rogue 12.

> Opens a hole in the enemy line. Knockback strips guard and armor from the foe it pushes, leaving the gap for the rest of the party.

**12 items** — [Weapons](#weapons) 1 · [Armor](#armor) 2 · [Utility](#utility) 6 · [Abilities](#abilities) 3

Rank is the 0–15 ladder a piece sits on: how deep in the rift it falls, or how far up the class it is sold. Stats read *forge 0 → fully forged*. **Dropped by** names the body you can go and take one off — follow it to that body's own entry for the rest of what it carries; blank means no body is known for it and it comes out of the rift's depth-banded draw instead. **Statuses** names every status the piece applies, ends, wards or plays off — follow one to [Statuses](Statuses) for what it does and everything else that touches it. See [Items](Items) for the whole catalogue and [Bestiary](Bestiary) for the bodies.

## Weapons

| Item | Stats | Use | Hands | Tags | Rank | Source | Dropped by |
| --- | --- | --- | :--: | --- | :--: | --- | --- |
| <a name="weapon_passing_lance" id="weapon_passing_lance"></a>**Passing Lance**<br>Charge up to 4 tiles in a line through foes, striking each, and end beyond them.<br>`weapon_passing_lance` | Damage 13 → 23 | Tile · reach 1 · line 4 · 10 stamina · speed 4 | 2 | `spear` `pierce` `physical` `melee` | 12 | Rift only | [Outrider](Bestiary-Demon#outrider) |

## Armor

| Item | Stats | Traits | Tags | Rank | Source | Dropped by | Notes |
| --- | --- | --- | --- | :--: | --- | --- | --- |
| <a name="armor_breakers_harness" id="armor_breakers_harness"></a>**Breaker's Harness**<br>Stuns any foe your shove slams into a wall or another body.<br>`armor_breakers_harness` | Defense 6 → 16<br>Movement -2 | **Breaker's Harness** — A shove that slams its victim into something Stuns them. | `heavy` | 12 | Found | [Shoalkin](Bestiary-Humanoid#shoalkin) | — |
| <a name="armor_leviathans_wake" id="armor_leviathans_wake"></a>**Leviathan's Wake**<br>Tiles you leave become quicksand until your next turn.<br>`armor_leviathans_wake` | Defense 5 → 15<br>Movement -1 | — | `hide` | 12 | Rift only | **[Leviathan](Bestiary-Demon#leviathan)**<br>Envy lieutenant, #2 in the queue | cannot be stolen |

## Utility

| Item | Stats | Use | Traits | Statuses | Tags | Rank | Source | Dropped by | Notes |
| --- | --- | --- | --- | --- | --- | :--: | --- | --- | --- |
| <a name="utility_breakers_wedge" id="utility_breakers_wedge"></a>**Breaker's Wedge**<br>Every knockback you throw also inflicts Sunder on the body it moved.<br>`utility_breakers_wedge` | Damage 2 | — | **Breaker's Wedge** — Every shove you throw also Sunders the body it moved. | — | `charm` | 12 | Found | [Dwarf Vanguard](Adventurers#vanguard) *(carried)* | — |
| <a name="utility_bulls_brow" id="utility_bulls_brow"></a>**Bull's Brow**<br>Move 2+ tiles in a straight line, then strike: the foe is driven back 1 tile for every 2 run, up to 3.<br>`utility_bulls_brow` | — | — | **The Run** — Move 2+ tiles in a straight line, then strike: the foe is driven back 1 tile for every 2 run, up to 3. | — | `physical` | 12 | Rift only | [Minotaur](Bestiary-Humanoid#minotaur) | — |
| <a name="utility_honed_edge" id="utility_honed_edge"></a>**Honed Edge**<br>Start each battle Emboldened.<br>`utility_honed_edge` | — | — | — | [Heroism](Statuses#status_heroism) | `trinket` | 12 | Found | — | opens the fight with a boon |
| <a name="utility_stripped_plate" id="utility_stripped_plate"></a>**Stripped Plate**<br>Every foe you Sunder leaves armour behind; you wear it this battle.<br>`utility_stripped_plate` | Defense 2 | — | **Stripped Plate** — Every body you Sunder leaves you wearing its plate: defense kept for the battle. | [Sundered](Statuses#status_sundered) | `charm` | 12 | Found | — | — |
| <a name="utility_lowered_crown" id="utility_lowered_crown"></a>**The Lowered Crown**<br>Struck in melee, you throw the attacker back a tile. A collision hurts them.<br>`utility_lowered_crown` | — | — | **Antler Toss** — Melee attackers are thrown back a tile. A collision hurts them. | — | `charm` `nature` | 12 | Rift only | [Ancient Stag](Bestiary-Beast#ancient-stag) | — |
| <a name="utility_the_wedge" id="utility_the_wedge"></a>**The Wedge**<br>Knockback 2 and inflicts Sunder down the lane ahead of you.<br>`utility_the_wedge` | Damage 2 | Tile · reach 1 · 12 stamina · speed 6 | — | [Sundered](Statuses#status_sundered) | `signature` `impact` `physical` | 12 | Signature relic | — | — |

## Abilities

| Item | Stats | Use | Traits | Statuses | Tags | Rank | Source |
| --- | --- | --- | --- | --- | --- | :--: | --- |
| <a name="ability_pry_open" id="ability_pry_open"></a>**Pry Open**<br>Strikes a foe and inflicts Sundered.<br>`ability_pry_open` | Damage 10 → 20 | Enemy · reach 1 · 6 stamina · speed 3 | — | [Sundered](Statuses#status_sundered) | `pierce` `physical` `guile` | 12 | 390g |
| <a name="ability_shieldbreak" id="ability_shieldbreak"></a>**Shieldbreak**<br>Knockback 2 and inflicts Sundered.<br>`ability_shieldbreak` | Damage 15 → 25 | Enemy · reach 1 · 9 stamina · speed 4 | — | [Sundered](Statuses#status_sundered) | `impact` `physical` | 13 | 650g |
| <a name="ability_three_heads" id="ability_three_heads"></a>**Three Heads**<br>Range 0. This turn, your attack strikes up to three different adjacent foes.<br>`ability_three_heads` | — | Yourself · 8 stamina · speed 0 | **Three Heads** — While Three Heads is worn, your next melee blow strikes up to two more foes beside you. | [Three Heads](Statuses#status_three_heads) | `physical` | 15 | Rift only |

