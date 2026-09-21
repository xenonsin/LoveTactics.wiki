<!-- GENERATED from data/ by `. wiki-gen` (tools/wiki_gen.lua). Edit the blueprint, not this page. Class: warden -->

# Warden items

An **earned crossing**, opened by Hunter 8 and Knight 8.

> Marks a zone and holds it. Crossing the line inflicts Root or Halt on whoever walked in.

**9 items** — [Utility](#utility) 5 · [Abilities](#abilities) 4

Rank is the 1–9 ladder a piece sits on: how deep in the rift it falls, or how far up the class it is sold. Stats read *forge 0 → fully forged*. See [Items](Items) for the whole catalogue.

## Utility

| Item | Stats | Use | Traits | Tags | Rank | Source | Notes |
| --- | --- | --- | --- | --- | :--: | --- | --- |
| **Marchstone**<br>Inflicts Halt on adjacent foes.<br>*The old stones marked the parish edge. This one was pried up and has been walking ever since.*<br>`utility_marchstone` | Defense 2 | — | — | `charm` `control` | 8 | Found | — |
| **The Bound Mile**<br>Inflicts Root and Halt again on every foe already held, and damages each.<br>*The line was always there. He is simply the first person to insist on it.*<br>`utility_bound_mile` | Defense 2 | Yourself · 12 stamina · speed 6 | — | `signature` `primal` | 8 | Signature relic | — |
| **The Rooted Oath**<br>You cannot move. Every ability reaches 3 tiles further, and deals 50% more damage.<br>*An iron picket, driven once and left. The company that set it did not come back for it.*<br>`utility_rooted_oath` | — | — | — | `trinket` | 8 | Found | rewrites a rule: noMove, abilityRange, damageMultiplier |
| **The Surveyor's Chain**<br>Allies crossing a tile beside you pay open-field cost for it, whatever the ground is.<br>*The road was not built. It was measured, loudly, by a man who refused to move until it existed.*<br>`utility_surveyors_chain` | Movement 1 | — | — | `charm` | 8 | Found | — |
| **Warden's Writ**<br>Every hazard you place also inflicts Halt on the foes that enter it.<br>*The border is wherever she last set something down. It has been moving all week.*<br>`utility_wardens_writ` | Defense 2 | — | **Warden's Writ** — Every hazard you lay down also Halts the foes that walk into it. | `charm` `control` | 8 | Found | — |

## Abilities

| Item | Stats | Use | Tags | Rank | Source |
| --- | --- | --- | --- | :--: | --- |
| **Beat the Bounds**<br>Inflicts Root on every enemy standing in a hazard.<br>*Once a year the parish walks its own edges, striking them, so that everyone remembers where they are.*<br>`ability_beat_the_bounds` | Damage 10 → 20 | Yourself · 9 stamina · speed 5 | `control` `physical` | 8 | 245g |
| **March-Warden's Standard**<br>Plants a standard whose 3x3 of ground inflicts Halt on any foe that crosses it. Cut it down to lift the zone.<br>*The March does not hold the line with bodies. It teaches a patch of ground to say no.*<br>`ability_march_wardens_standard` | — | Tile · reach 3 · 12 stamina · speed 5 | `summon` | 9 | 740g |
| **The Grasping Hollow**<br>Leaves Grasping Hollow in area.<br>*The Bastion's engineers call it a delay. Everyone who has crossed one calls it something else.*<br>`ability_grasping_hollow` | — | Tile · reach 4 · square 1 · 8 mana · 6 stamina · speed 4 | `earth` | 8 | 245g |
| **Warding Line**<br>Drives a snare stake into a tile; it inflicts Root on the foe that crosses it. Needs an adjacent bow.<br>*The March does not build a wall. It teaches the ground to hold.*<br>`ability_warding_line` | — | Tile · reach 4 · 7 stamina · speed 4 | `utility` | 8 | 165g |

