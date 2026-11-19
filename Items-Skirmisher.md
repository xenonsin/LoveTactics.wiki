<!-- GENERATED from data/ by `. wiki-gen` (tools/wiki_gen.lua). Edit the blueprint, not this page. Class: skirmisher -->

# Skirmisher items

An **earned crossing**, opened by Fighter 11 and Hunter 11.

> Strikes and moves on. Attacking frees a move afterwards, so you never end a turn standing where you swung.

**26 items** — [Weapons](#weapons) 2 · [Armor](#armor) 3 · [Utility](#utility) 11 · [Abilities](#abilities) 10

Rank is the 0–15 ladder a piece sits on: how deep in the rift it falls, or how far up the class it is sold. Stats read *forge 0 → fully forged*. **Dropped by** names the body you can go and take one off — follow it to that body's own entry for the rest of what it carries; blank means no body is known for it and it comes out of the rift's depth-banded draw instead. **Statuses** names every status the piece applies, ends, wards or plays off — follow one to [Statuses](Statuses) for what it does and everything else that touches it. See [Items](Items) for the whole catalogue and [Bestiary](Bestiary) for the bodies.

## Weapons

| Item | Stats | Use | Hands | Tags | Rank | Source | Dropped by |
| --- | --- | --- | :--: | --- | :--: | --- | --- |
| <a name="weapon_harriers_bow" id="weapon_harriers_bow"></a>**Harrier's Bow**<br>Fires without ending your turn, leaving your move to spend.<br>`weapon_harriers_bow` | Damage 13 → 23 | Enemy · reach 4 · 6 stamina · speed 3 | 2 | `bow` `pierce` `physical` `ranged` | 14 | Found | [Kobold Skirmisher](Adventurers#skirmisher) *(carried)* |
| <a name="weapon_wheel_of_eyes" id="weapon_wheel_of_eyes"></a>**Wheel of Eyes**<br>Hits every adjacent foe. Can't be avoided.<br>`weapon_wheel_of_eyes` | Damage 14 → 24 | Tile · reach 1 · area · 8 stamina · speed 4 | 2 | `mace` `impact` `physical` `melee` | 11 | Rift only | [Ophan](Bestiary-Humanoid#ophan) |

## Armor

| Item | Stats | Traits | Statuses | Tags | Rank | Source | Dropped by | Notes |
| --- | --- | --- | --- | --- | :--: | --- | --- | --- |
| <a name="armor_eel_skin_boots" id="armor_eel_skin_boots"></a>**Eel-Skin Boots**<br>Quicksand does not Mire you.<br>`armor_eel_skin_boots` | Defense 3 → 13<br>Movement -1 | — | [Mired](Statuses#status_mired) | `leather` | 11 | Rift only | [Sand-Eel](Bestiary-Beast#sand-eel) | immune to [Mired](Statuses#status_mired) |
| <a name="armor_outriders_harness" id="armor_outriders_harness"></a>**Outrider's Harness**<br>If you have moved two tiles or more this turn, your attacks cannot be countered.<br>`armor_outriders_harness` | Defense 3 → 13<br>Movement -1 | **Outrider's Harness** — A blow you throw after covering two tiles or more cannot be answered. | — | `leather` | 11 | Found | — | — |
| <a name="armor_plummet_cloak" id="armor_plummet_cloak"></a>**Plummet Cloak**<br>A blow thrown after covering three tiles or more this turn deals a quarter of your Damage more.<br>`armor_plummet_cloak` | Defense 1 → 11<br>Resist wind 1 → 11<br>Movement -1 | **Plummet** — A blow thrown after covering three tiles or more this turn deals a quarter of your Damage more. | — | `cloth` | 11 | Rift only | [Wyvern](Bestiary-Beast#wyvern) | — |

## Utility

| Item | Stats | Use | Traits | Statuses | Tags | Rank | Source | Dropped by |
| --- | --- | --- | --- | --- | --- | :--: | --- | --- |
| <a name="utility_flowwalkers_soles" id="utility_flowwalkers_soles"></a>**Flowwalker's Soles**<br>You walk lava as if it were ground, and may stand in it.<br>`utility_flowwalkers_soles` | — | — | — | — | `lavawalk` | 11 | Rift only | [Blaze](Bestiary-Elemental#blaze) |
| <a name="utility_ground_given" id="utility_ground_given"></a>**Ground Given**<br>Strike, take your whole movement, and strike again.<br>`utility_ground_given` | Damage 1<br>Movement 1 | Enemy · reach 1 · 8 stamina · speed 4 | — | — | `signature` `physical` | 11 | Signature relic | — |
| <a name="utility_in_and_out" id="utility_in_and_out"></a>**In and Out**<br>After a melee blow lands, step back one tile. Answers a blow the same way.<br>`utility_in_and_out` | — | — | **In and Out** — After a melee blow, step back one tile. | — | `beast` | 11 | Rift only | [Alpha Wolf](Bestiary-Beast#alpha-wolf) |
| <a name="utility_scurry" id="utility_scurry"></a>**Scurry**<br>After a melee blow lands, step back one tile, and inflict Harried on the foe you struck.<br>`utility_scurry` | — | — | **Scurry** — After a melee blow, step back one tile, and the foe you struck is Harried. | [Harried](Statuses#status_harried) | `trinket` | 11 | Rift only | • [Kobold Skeleton](Bestiary-Undead#kobold-skeleton) *(carried)*<br>• [Kobold Skulker](Bestiary-Humanoid#kobold-skulker)<br>• [The Godling](Bestiary-Beast#the-godling) |
| <a name="utility_skirmishers_momentum" id="utility_skirmishers_momentum"></a>**Skirmisher's Momentum**<br>Increase damage by 5 on your first strike after moving.<br>`utility_skirmishers_momentum` | Damage 1<br>Movement 1 | — | **Skirmisher's Momentum** — Your first strike after moving deals extra damage. | — | `charm` | 11 | Found | [Kobold Skirmisher](Adventurers#skirmisher) *(carried)* |
| <a name="utility_tailwind_charm" id="utility_tailwind_charm"></a>**Tailwind Charm**<br>+15 Avoid while no foe is adjacent.<br>`utility_tailwind_charm` | — | — | **Tailwind** — +25 Avoid while no foe is adjacent. | [Aloft](Statuses#status_aloft) | `wind` | 11 | Rift only | [Alpha Wyvern](Bestiary-Beast#alpha-wyvern) |
| <a name="utility_the_second_hound" id="utility_the_second_hound"></a>**The Second Hound**<br>Struck while two or more foes are on you, you give a step of ground.<br>`utility_the_second_hound` | — | — | **The Second Hound** — Struck while two or more foes are on you, you give a step of ground. | — | `charm` `nature` | 11 | Rift only | [Meandering Stag](Bestiary-Beast#meandering-stag) |
| <a name="utility_the_updraught" id="utility_the_updraught"></a>**The Updraught**<br>Your melee blows drive what they hit back a tile.<br>`utility_the_updraught` | — | — | **Stooping Blow** — Your melee blows drive what they hit back a tile. | — | `charm` `wind` | 11 | Found | • [Harpy](Bestiary-Demon#harpy)<br>• [Harpy Matriarch](Bestiary-Demon#harpy-matriarch) |
| <a name="utility_thorned_staff" id="utility_thorned_staff"></a>**Thorned Staff**<br>Once a round, when a foe within 3 is healed or blessed, leap beside it and strike.<br>`utility_thorned_staff` | — | — | **Grief at Your Fortune** — Once a round, when a foe it can see is healed or blessed, it leaps beside that foe and strikes. | — | `charm` | 11 | Rift only | [The Pale Crone](Bestiary-Demon#the-pale-crone) |
| <a name="utility_wights_shroud" id="utility_wights_shroud"></a>**Wight's Shroud**<br>Increase Avoid.<br>`utility_wights_shroud` | Avoid 10 → 20 | — | — | — | `cloak` `dark` | 11 | Rift only | [Barrow-Wight](Bestiary-Undead#barrow-wight) |
| <a name="utility_wingbeat_mantle" id="utility_wingbeat_mantle"></a>**Wingbeat Mantle**<br>At the start of your turn, every foe beside you is knocked back 1.<br>`utility_wingbeat_mantle` | — | — | **Wingbeat** — At the start of your turn, every foe beside you is knocked back 1. | [Wing Buffet](Statuses#status_wing_buffet) | `wind` | 11 | Rift only | **[Avaritia, the Unspent](Bestiary-Beast#avaritia-the-unspent)**<br>Greed general, #3 in the queue |

## Abilities

| Item | Stats | Use | Traits | Statuses | Tags | Rank | Source | Dropped by |
| --- | --- | --- | --- | --- | --- | :--: | --- | --- |
| <a name="ability_bear_away" id="ability_bear_away"></a>**Bear Away**<br>Carry an adjacent ally or foe up to three tiles: a foe away from its side, an ally back toward yours.<br>`ability_bear_away` | — | unit · reach 1 · 8 stamina · speed 4 | — | — | `wind` `movement` | 11 | Rift only | [The Highwing](Bestiary-Beast#the-highwing) |
| <a name="ability_break_off" id="ability_break_off"></a>**Break Off**<br>Deals damage, then steps you one tile back from the target. Requires an adjacent bow.<br>`ability_break_off` | Damage 13 → 23 | Enemy · reach 4 · 6 stamina · speed 4 | — | — | `pierce` `physical` | 14 | 695g | — |
| <a name="ability_changing_partners" id="ability_changing_partners"></a>**Changing Partners**<br>Trade places with an ally up to 5 tiles away.<br>`ability_changing_partners` | — | Ally · reach 5 · 6 stamina · speed 5 | — | — | `utility` | 13 | Rift only | **[Luxuria, Queen of the Succubi](Bestiary-Demon#luxuria-queen-of-the-succubi)**<br>Lust general, #2 in the queue |
| <a name="ability_dragline" id="ability_dragline"></a>**Dragline**<br>Leap to open ground beside a Rooted or Marked foe.<br>`ability_dragline` | — | Enemy · reach 6 · 6 stamina · speed 3 | — | [Mark](Statuses#status_mark)<br>[Root](Statuses#status_root) | `silk` `movement` | 11 | Rift only | [Giant Spider](Bestiary-Beast#giant-spider) |
| <a name="ability_harrying_strike" id="ability_harrying_strike"></a>**Harrying Strike**<br>Strikes a foe, then slips back a tile out of reach. Walking does not reset your Tempo.<br>`ability_harrying_strike` | Damage 10 → 20 | Enemy · reach 1 · 6 stamina · speed 3 | **Tempo on the Move** — Walking does not reset your Tempo. | — | `slash` `physical` | 11 | 345g | — |
| <a name="ability_running_shot" id="ability_running_shot"></a>**Running Shot**<br>Fires a shot. Increase damage by 3 per tile you covered this turn.<br>`ability_running_shot` | Damage 13 → 23 | Enemy · reach 4 · 7 stamina · speed 4 | — | — | `ranged` `physical` `pierce` | 11 | 565g | — |
| <a name="ability_skyward" id="ability_skyward"></a>**Skyward**<br>Blows back adjacent foes and goes aloft, out of reach. Next turn, lands beside the marked foe and strikes it.<br>`ability_skyward` | Damage 10 → 20 | Enemy · reach 4 · 10 stamina · speed 4 · wind-up 5 | — | [Aloft](Statuses#status_aloft) | `wind` `impact` `physical` `movement` | 11 | Rift only | [The Highwing](Bestiary-Beast#the-highwing) |
| <a name="ability_swarm_form" id="ability_swarm_form"></a>**Swarm Form**<br>Come apart into bats and fly up to 6 tiles, through bodies, to a free tile. Every foe you pass over Bleeds.<br>`ability_swarm_form` | — | Tile · reach 6 · area · 8 stamina · speed 3 | — | [Bleed](Statuses#status_bleed) | `movement` `flying` | 11 | Rift only | [Swarm Familiar](Bestiary-Beast#swarm-familiar) |
| <a name="ability_through_the_rock" id="ability_through_the_rock"></a>**Through the Rock**<br>Move to an empty tile up to 3 away, through walls and bodies.<br>`ability_through_the_rock` | — | Tile · reach 3 · 6 stamina · speed 3 | — | [Surfaced](Statuses#status_surfaced) | `dark` | 11 | Rift only | [Barrow-Wight](Bestiary-Undead#barrow-wight) |
| <a name="ability_toss" id="ability_toss"></a>**Toss**<br>Throws the weapon beside it at a foe for that weapon's damage. It lands by the foe; walk over it to take it back.<br>`ability_toss` | — | Enemy · reach 4 · 6 stamina · speed 4 | — | — | `physical` `ranged` | 11 | Rift only | [Goblin Cutter](Bestiary-Humanoid#goblin-cutter) |

