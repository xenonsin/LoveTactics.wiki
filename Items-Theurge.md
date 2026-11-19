<!-- GENERATED from data/ by `. wiki-gen` (tools/wiki_gen.lua). Edit the blueprint, not this page. Class: theurge -->

# Theurge items

An **earned crossing**, opened by Mage 15 and Priest 15.

> Holds a holy spell and lets it grow. A wind-up gains power for every turn you keep channelling, and leaves blessed ground where it lands.

**16 items** — [Weapons](#weapons) 1 · [Utility](#utility) 10 · [Abilities](#abilities) 5

Rank is the 0–15 ladder a piece sits on: how deep in the rift it falls, or how far up the class it is sold. Stats read *forge 0 → fully forged*. **Dropped by** names the body you can go and take one off — follow it to that body's own entry for the rest of what it carries; blank means no body is known for it and it comes out of the rift's depth-banded draw instead. **Statuses** names every status the piece applies, ends, wards or plays off — follow one to [Statuses](Statuses) for what it does and everything else that touches it. See [Items](Items) for the whole catalogue and [Bestiary](Bestiary) for the bodies.

## Weapons

| Item | Stats | Use | Tags | Rank | Source | Dropped by |
| --- | --- | --- | --- | :--: | --- | --- |
| <a name="weapon_litany_staff" id="weapon_litany_staff"></a>**Litany Staff**<br>Replaces Wait with Focus to recover mana; its holy strike is a feeble afterthought.<br>`weapon_litany_staff` | Damage 11 → 21<br>Focus Mana 9 → 19 | Enemy · reach 1 · 6 stamina · speed 4 | `staff` `magical` `holy` `melee` | 15 | Found | • [Human Theurge](Adventurers#theurge) *(carried)*<br>• [Priest](Bestiary-Humanoid#priest) |

## Utility

| Item | Stats | Use | Traits | Statuses | Tags | Rank | Source | Dropped by | Notes |
| --- | --- | --- | --- | --- | --- | :--: | --- | --- | --- |
| <a name="utility_heralds_trumpet" id="utility_heralds_trumpet"></a>**Herald's Trumpet**<br>At the end of your turn, allies within 2 are Blessed.<br>`utility_heralds_trumpet` | — | — | **The Hymn** — At the end of your turn, allies within 2 are Blessed. | [Blessing](Statuses#status_blessing) | `charm` `holy` | 15 | Rift only | [Herald](Bestiary-Humanoid#herald) | — |
| <a name="utility_omen" id="utility_omen"></a>**Omen**<br>Each time a foe winds up, every ally gains Haste for a turn. Once per foe each round.<br>`utility_omen` | — | — | **Omen** — Each time a foe winds up, every ally gains Haste for a turn. Once per foe each round. | [Channeling](Statuses#status_channeling)<br>[Hasted](Statuses#status_hasted) | `charm` | 15 | Rift only | — | — |
| <a name="utility_pilgrims_sandals" id="utility_pilgrims_sandals"></a>**Pilgrim's Sandals**<br>Leaves Sanctuary on every tile you step off, and the walking heals you.<br>`utility_pilgrims_sandals` | Movement 1 | — | — | [Regeneration](Statuses#status_regen) | `boots` `holy` | 15 | Found | — | — |
| <a name="utility_second_utterance" id="utility_second_utterance"></a>**Second Utterance**<br>When one of your channels resolves, your next channeled spell needs no wind-up.<br>`utility_second_utterance` | Magic Damage 1<br>Speed 1 | — | **Second Utterance** — When a channel of yours resolves, your next channeled spell needs no wind-up. | — | `charm` | 15 | Found | [Human Theurge](Adventurers#theurge) *(carried)* | — |
| <a name="utility_kept_vigil" id="utility_kept_vigil"></a>**The Kept Vigil**<br>Start each battle Blessed. Recover 4 mana after every fight you clear on an expedition.<br>`utility_kept_vigil` | — | — | — | [Blessing](Statuses#status_blessing) | `charm` | 15 | Found | — | opens the fight with a boon<br>acts between fights |
| <a name="utility_poured_measure" id="utility_poured_measure"></a>**The Poured Measure**<br>Adjacent abilities heal you for half the mana they cost.<br>`utility_poured_measure` | Magic Defense 1<br>Mana Drawn Back 0.5 | — | — | — | `charm` `holy` | 15 | Found | — | — |
| <a name="utility_unbroken_vigil" id="utility_unbroken_vigil"></a>**The Unbroken Vigil**<br>Channeled: heals your side and burns theirs, scaled by how long you hold it.<br>`utility_unbroken_vigil` | Damage 8 → 20<br>Luck 2 | Centred on you · square 3 · 14 mana · speed 6 · wind-up 1–6 | — | — | `signature` `holy` | 15 | Signature relic | — | — |
| <a name="utility_vigil_beads" id="utility_vigil_beads"></a>**Vigil Beads**<br>Channelled spells cannot be interrupted, by anything.<br>`utility_vigil_beads` | Magic Defense 2 | — | **Vigil Beads** — Your channels cannot be interrupted, by anything. | — | `charm` `holy` | 15 | Found | — | — |
| <a name="utility_votive_flame" id="utility_votive_flame"></a>**Votive Flame**<br>When your channel resolves, consume all Radiance: it counts 1 more tick held per 2 Radiance.<br>`utility_votive_flame` | Magic Defense 1 | — | **Votive Flame** — When your channel resolves, consume all Radiance: it counts 1 more tick held per 2 Radiance. | — | `holy` | 15 | Found | — | — |
| <a name="utility_weavers_shuttle" id="utility_weavers_shuttle"></a>**Weaver's Shuttle**<br>When a foe casts the same ability a second time, you may cast it once.<br>`utility_weavers_shuttle` | — | — | **Weaver's Shuttle** — When a foe casts the same ability a second time, you get a copy of it to cast once. | — | `charm` | 15 | Rift only | [Arachne](Bestiary-Beast#arachne) | — |

## Abilities

| Item | Stats | Use | Traits | Tags | Rank | Source | Dropped by |
| --- | --- | --- | --- | --- | :--: | --- | --- |
| <a name="ability_benediction" id="ability_benediction"></a>**Benediction**<br>Channeled: heals every ally. Increase healing for each tick held.<br>`ability_benediction` | Healing 10 → 23 | Yourself · 18 mana · speed 6 · wind-up 3 | — | `holy` | 15 | 300g | — |
| <a name="ability_invocation" id="ability_invocation"></a>**Invocation**<br>Channeled: sears enemies in area, 2 more for each tick held.<br>`ability_invocation` | Damage 15 → 25 | Tile · reach 4 · diamond 1 · 14 mana · speed 5 · wind-up 4 | — | `holy` `magical` | 15 | 695g | — |
| <a name="ability_the_long_prayer" id="ability_the_long_prayer"></a>**The Long Prayer**<br>Channeled: leaves Sacred Ground in area, wider for each tick held.<br>`ability_the_long_prayer` | — | Tile · reach 4 · 16 mana · speed 6 · wind-up 4 | — | `holy` | 15 | 475g | — |
| <a name="ability_time_was" id="ability_time_was"></a>**Time Was**<br>An ally within 3 returns to the health it had at the start of your last turn.<br>`ability_time_was` | — | Ally · reach 3 · 10 mana · speed 4 | **Time Was** — Remembers where each ally stood at the start of your last turn. | `holy` `magical` | 15 | Rift only | [Brazen Head](Bestiary-Construct#brazen-head) |
| <a name="ability_vital_points" id="ability_vital_points"></a>**Vital Points**<br>Grants an ally two actions on their next turn, and brings it sooner.<br>`ability_vital_points` | — | Ally · reach 2 · 8 mana · speed 6 | — | `holy` | 15 | 610g | — |

