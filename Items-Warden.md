<!-- GENERATED from data/ by `. wiki-gen` (tools/wiki_gen.lua). Edit the blueprint, not this page. Class: warden -->

# Warden items

An **earned crossing**, opened by Hunter 15 and Knight 15.

> Marks a zone and holds it. Crossing the line inflicts Root or Halt on whoever walked in.

**14 items** — [Armor](#armor) 1 · [Utility](#utility) 8 · [Abilities](#abilities) 5

Rank is the 0–15 ladder a piece sits on: how deep in the rift it falls, or how far up the class it is sold. Stats read *forge 0 → fully forged*. **Dropped by** names the body you can go and take one off — follow it to that body's own entry for the rest of what it carries; blank means no body is known for it and it comes out of the rift's depth-banded draw instead. **Statuses** names every status the piece applies, ends, wards or plays off — follow one to [Statuses](Statuses) for what it does and everything else that touches it. See [Items](Items) for the whole catalogue and [Bestiary](Bestiary) for the bodies.

## Armor

| Item | Stats | Traits | Tags | Rank | Source | Dropped by |
| --- | --- | --- | --- | :--: | --- | --- |
| <a name="armor_hibernal_hide" id="armor_hibernal_hide"></a>**Hibernal Hide**<br>Blows that wake you from Sleep deal half. Your first blow after waking deals 50% more.<br>`armor_hibernal_hide` | Defense 4 → 14<br>Movement -1 | **Hibernal Hide** — Blows that wake you from Sleep deal half. Your first blow after waking deals 50% more. | `hide` | 15 | Rift only | [The Old Sloth](Bestiary-Beast#the-old-sloth) |

## Utility

| Item | Stats | Use | Traits | Statuses | Tags | Rank | Source | Dropped by | Notes |
| --- | --- | --- | --- | --- | --- | :--: | --- | --- | --- |
| <a name="utility_constrictors_due" id="utility_constrictors_due"></a>**Constrictor's Due**<br>Increase damage against anything that cannot leave.<br>`utility_constrictors_due` | — | — | **Constrictor's Due** — Increase damage against anything that cannot leave. | [Coiled](Statuses#status_coiled)<br>[Mired](Statuses#status_mired)<br>[Root](Statuses#status_root) | `charm` `dark` | 15 | Found | [Elder Lamia](Bestiary-Demon#elder-lamia) | — |
| <a name="utility_cup_of_lethe" id="utility_cup_of_lethe"></a>**Cup of Lethe**<br>Foes within 2 of you can't use the same ability two turns running.<br>`utility_cup_of_lethe` | — | — | **Cup of Lethe** — Foes within 2 of you can't use the same ability two turns running. | — | `charm` | 15 | Rift only | — | — |
| <a name="utility_eruption_stone" id="utility_eruption_stone"></a>**Eruption Stone**<br>The first time you drop to a third of your health, every tile beside you turns to lava.<br>`utility_eruption_stone` | — | — | **Eruption Stone** — The first time you drop to a third of your health, every tile beside you turns to lava. | — | `fire` | 15 | Rift only | — | — |
| <a name="utility_marchstone" id="utility_marchstone"></a>**Marchstone**<br>Inflicts Halt on adjacent foes.<br>`utility_marchstone` | Defense 2 | — | — | — | `charm` `control` | 15 | Found | [Orc Warden](Adventurers#warden) *(carried)* | — |
| <a name="utility_bound_mile" id="utility_bound_mile"></a>**The Bound Mile**<br>Inflicts Root and Halt again on every foe already held, and damages each.<br>`utility_bound_mile` | Defense 2 | Yourself · 12 stamina · speed 6 | — | [Halted](Statuses#status_halted)<br>[Root](Statuses#status_root) | `signature` `primal` | 15 | Signature relic | — | — |
| <a name="utility_rooted_oath" id="utility_rooted_oath"></a>**The Rooted Oath**<br>You cannot move. Every ability reaches 3 tiles further, and deals 50% more damage.<br>`utility_rooted_oath` | — | — | — | — | `trinket` | 15 | Found | — | rewrites a rule: noMove, abilityRange, damageMultiplier |
| <a name="utility_surveyors_chain" id="utility_surveyors_chain"></a>**The Surveyor's Chain**<br>Allies crossing a tile beside you pay open-field cost for it, whatever the ground is.<br>`utility_surveyors_chain` | Movement 1 | — | — | — | `charm` | 15 | Found | — | — |
| <a name="utility_wardens_writ" id="utility_wardens_writ"></a>**Warden's Writ**<br>Every hazard you place also inflicts Halt on the foes that enter it.<br>`utility_wardens_writ` | Defense 2 | — | **Warden's Writ** — Every hazard you lay down also Halts the foes that walk into it. | — | `charm` `control` | 15 | Found | — | — |

## Abilities

| Item | Stats | Use | Statuses | Tags | Rank | Source | Dropped by | Notes |
| --- | --- | --- | --- | --- | :--: | --- | --- | --- |
| <a name="ability_beat_the_bounds" id="ability_beat_the_bounds"></a>**Beat the Bounds**<br>Inflicts Root on every enemy standing in a hazard.<br>`ability_beat_the_bounds` | Damage 13 → 23 | Yourself · 9 stamina · speed 5 | [Root](Statuses#status_root) | `control` `physical` | 15 | 475g | — | — |
| <a name="ability_lull" id="ability_lull"></a>**Lull**<br>At the end of the round, every foe that did not move falls Asleep.<br>`ability_lull` | — | Yourself · 14 mana · speed 5 | [Lull](Statuses#status_lull) | `arcane` `magical` | 15 | Rift only | **[Desidia, the Dreamer](Bestiary-Humanoid#desidia-the-dreamer)**<br>Sloth general, #2 in the queue | cannot be stolen |
| <a name="ability_march_wardens_standard" id="ability_march_wardens_standard"></a>**March-Warden's Standard**<br>Plants a standard whose 3x3 of ground inflicts Halt on any foe that crosses it. Cut it down to lift the zone.<br>`ability_march_wardens_standard` | — | Tile · reach 3 · 12 stamina · speed 5 | — | `summon` | 15 | 695g | — | — |
| <a name="ability_grasping_hollow" id="ability_grasping_hollow"></a>**The Grasping Hollow**<br>Leaves Grasping Hollow in area.<br>`ability_grasping_hollow` | — | Tile · reach 4 · square 1 · 8 mana · 6 stamina · speed 4 | — | `earth` | 15 | 610g | — | — |
| <a name="ability_warding_line" id="ability_warding_line"></a>**Warding Line**<br>Drives a snare stake into a tile; it inflicts Root on the foe that crosses it. Needs an adjacent bow.<br>`ability_warding_line` | — | Tile · reach 4 · 7 stamina · speed 4 | — | `utility` | 15 | 300g | — | — |

