<!-- GENERATED from data/ by `. wiki-gen` (tools/wiki_gen.lua). Edit the blueprint, not this page. Class: shaman -->

# Shaman items

An **earned crossing**, opened by Hunter 9 and Mage 9.

> Binds spirits into things and makes them stay. Into the ground, where each one fights on its own -- or into a body's gear, where it becomes a curse.

**25 items** — [Weapons](#weapons) 2 · [Utility](#utility) 9 · [Abilities](#abilities) 14

Rank is the 0–15 ladder a piece sits on: how deep in the rift it falls, or how far up the class it is sold. Stats read *forge 0 → fully forged*. **Dropped by** names the body you can go and take one off — follow it to that body's own entry for the rest of what it carries; blank means no body is known for it and it comes out of the rift's depth-banded draw instead. **Statuses** names every status the piece applies, ends, wards or plays off — follow one to [Statuses](Statuses) for what it does and everything else that touches it. See [Items](Items) for the whole catalogue and [Bestiary](Bestiary) for the bodies.

## Weapons

| Item | Stats | Use | Tags | Rank | Source | Dropped by |
| --- | --- | --- | --- | :--: | --- | --- |
| <a name="weapon_hexbrand" id="weapon_hexbrand"></a>**The Hexbrand**<br>Replaces Wait with Focus, and every blow curses a piece of what it strikes.<br>`weapon_hexbrand` | Damage 9 → 20<br>Focus Mana 7 → 18 | Enemy · reach 1 · 5 stamina · speed 6 | `staff` `magical` `dark` `melee` | 9 | Found | [Skeleton Archer](Bestiary-Undead#skeleton-archer) |
| <a name="weapon_the_reckoning" id="weapon_the_reckoning"></a>**The Reckoning**<br>Replaces Wait with Focus. Increase damage by 25% per hex the bearer carries.<br>`weapon_the_reckoning` | Damage 8 → 18<br>Focus Mana 6 → 17 | Enemy · reach 1 · 5 stamina · speed 6 | `staff` `magical` `dark` `melee` | 9 | Found | — |

## Utility

| Item | Stats | Use | Traits | Tags | Rank | Source | Dropped by | Notes |
| --- | --- | --- | --- | --- | :--: | --- | --- | --- |
| <a name="utility_ancestor_mask" id="utility_ancestor_mask"></a>**Ancestor Mask**<br>Summoned creatures take no damage from hazards.<br>`utility_ancestor_mask` | Magic Defense 2 | — | **Ancestor Mask** — Hazards deal no damage to anything you summon. Their statuses still land. | `charm` `spirit` | 9 | Found | — | — |
| <a name="utility_ghost_wind" id="utility_ghost_wind"></a>**Ghost-Wind**<br>Grants Haste to everything you summon.<br>`utility_ghost_wind` | Speed 2 | — | **Ghost-Wind** — Everything you summon arrives already Hasted. | `charm` `spirit` | 9 | Found | [Naga Shaman](Adventurers#shaman) *(carried)* | — |
| <a name="utility_let_it_spread" id="utility_let_it_spread"></a>**Let It Spread**<br>After each fight, one of the bearer's hexes may creep into a neighbouring cell.<br>`utility_let_it_spread` | — | — | — | `charm` `dark` | 9 | Found | — | acts between fights |
| <a name="utility_spirit_fetish" id="utility_spirit_fetish"></a>**Spirit Fetish**<br>Grants Inspiration to adjacent allies.<br>`utility_spirit_fetish` | Incense 2 → 12<br>Magic Defense 2 | — | — | `charm` `morale` | 9 | Found | [Naga Shaman](Adventurers#shaman) *(carried)* | — |
| <a name="utility_common_burden" id="utility_common_burden"></a>**The Common Burden**<br>+1 defense and +1 magic defense to the whole line per hex the company carries.<br>`utility_common_burden` | — | — | **Common Burden** — Hardens the whole line for every hex the company is carrying. | `charm` `dark` `morale` | 9 | Found | — | — |
| <a name="utility_gathered_weight" id="utility_gathered_weight"></a>**The Gathered Weight**<br>+2 attack and +2 magic damage for every hex the bearer is carrying.<br>`utility_gathered_weight` | — | — | **Gathered Weight** — Gains attack and magic damage for every hex the bearer is carrying. | `charm` `dark` | 10 | Found | — | — |
| <a name="utility_hexbinders_cord" id="utility_hexbinders_cord"></a>**The Hexbinder's Cord**<br>+3 magic damage and +2 magic defense, and it can never be taken off.<br>`utility_hexbinders_cord` | Magic Defense 2<br>Magic Damage 3 | — | — | `charm` `dark` | 9 | Found | — | born cursed (`curse_the_clinging_hand`) |
| <a name="utility_old_wind" id="utility_old_wind"></a>**The Old Wind**<br>Every hazard on the field stands up as a spirit under your command.<br>`utility_old_wind` | Magic Damage 2 | Yourself · 16 mana · speed 7 | — | `signature` `primal` | 9 | Signature relic | — | — |
| <a name="utility_yoked_company" id="utility_yoked_company"></a>**The Yoked Company**<br>The whole company fights from one shared health pool, 15% larger than their maximums summed.<br>`utility_yoked_company` | — | — | — | `charm` | 14 | Found | [Skeleton Archer](Bestiary-Undead#skeleton-archer) | rewrites a rule: sharedPool |

## Abilities

| Item | Stats | Use | Statuses | Tags | Rank | Source | Dropped by |
| --- | --- | --- | --- | --- | :--: | --- | --- |
| <a name="ability_barrow_touch" id="ability_barrow_touch"></a>**Barrow Touch**<br>A cold touch that deals dark damage and puts an adjacent foe to Sleep.<br>`ability_barrow_touch` | Damage 9 → 19 | Enemy · reach 1 · 8 mana · speed 4 | [Sleep](Statuses#status_sleep) | `dark` `magical` | 9 | Rift only | [Barrow-Wight](Bestiary-Undead#barrow-wight) |
| <a name="ability_bind_spirit" id="ability_bind_spirit"></a>**Bind Spirit**<br>Summons a wind spirit carrying a Gagging Storm that follows it.<br>`ability_bind_spirit` | — | Tile · reach 2 · speed 6 | — | `summon` `lightning` | 15 | 740g | — |
| <a name="ability_blood_offering" id="ability_blood_offering"></a>**Blood Offering**<br>Pay 15% of your max health. The target heals that much and is Proven.<br>`ability_blood_offering` | — | Ally · reach 4 · 8 mana · speed 3 | [Proven](Statuses#status_proven) | `blood` `magical` | 9 | Rift only | [Orc Blood-Caller](Bestiary-Humanoid#orc-blood-caller) |
| <a name="ability_borrowed_breath" id="ability_borrowed_breath"></a>**Borrowed Breath**<br>Breathes a cone of fire. Increase its damage by 3 for each ally standing beside you.<br>`ability_borrowed_breath` | Damage 9 → 19 | Tile · reach 2 · cone 3 · 10 mana · speed 5 | — | `fire` `magical` `breath` | 9 | Rift only | • [Kobold Scale-Priest](Bestiary-Humanoid#kobold-scale-priest)<br>• [The Godling](Bestiary-Beast#the-godling) |
| <a name="ability_call_spirit" id="ability_call_spirit"></a>**Call Spirit**<br>Summons a wind spirit that fights on its own. Reserves a fifth of your max mana.<br>`ability_call_spirit` | — | Tile · reach 2 · speed 5 | — | `summon` | 13 | 650g | — |
| <a name="ability_gorgons_gaze" id="ability_gorgons_gaze"></a>**Gorgon's Gaze**<br>Foes in a line of 4 gain Stone. At 3 Stone a body is petrified for 2 turns.<br>`ability_gorgons_gaze` | — | Tile · reach 1 · line 4 · 8 mana · speed 4 | [Stone](Statuses#status_stone) | `earth` `magical` | 11 | Rift only | [Medusa, the Gorgon](Bestiary-Humanoid#medusa-the-gorgon) |
| <a name="ability_lay_the_hex" id="ability_lay_the_hex"></a>**Lay the Hex**<br>Curses one piece of a foe's kit, and deals dark damage.<br>`ability_lay_the_hex` | Damage 13 → 23 | Enemy · reach 4 · 7 mana · speed 5 | — | `dark` `magical` | 11 | 565g | — |
| <a name="ability_let_it_walk" id="ability_let_it_walk"></a>**Let It Walk**<br>Consumes a hex to summon a spirit. If it survives the fight, the hex returns.<br>`ability_let_it_walk` | — | Tile · reach 2 · 10 mana · speed 7 | — | `summon` `dark` | 9 | 390g | — |
| <a name="ability_rebind" id="ability_rebind"></a>**Rebind**<br>Moves the caster's deepest hex onto an adjacent ally's kit.<br>`ability_rebind` | — | Ally · reach 1 · 6 mana · speed 4 | — | `dark` `magical` | 9 | 330g | — |
| <a name="ability_red_mist" id="ability_red_mist"></a>**Red Mist**<br>Lays a 3x3 cloud for two turns. Anyone inside is Seeing Red.<br>`ability_red_mist` | — | Tile · reach 4 · square 1 · 12 mana · speed 5 | — | `curse` `magical` | 9 | Rift only | [Goblin Hexer](Bestiary-Humanoid#goblin-hexer) |
| <a name="ability_rouse_the_binding" id="ability_rouse_the_binding"></a>**Rouse the Binding**<br>Wakes the caster's worst hex to strike: increase damage by 15% per point of depth.<br>`ability_rouse_the_binding` | Damage 12 → 22 | Enemy · reach 3 · 8 mana · speed 5 | — | `dark` `magical` | 10 | 520g | — |
| <a name="ability_sink_the_anchor" id="ability_sink_the_anchor"></a>**Sink the Anchor**<br>Binds The Anchor into a foe's kit: that body cannot move at all.<br>`ability_sink_the_anchor` | — | Enemy · reach 2 · 16 mana · speed 10 | — | `dark` `magical` | 9 | 255g | — |
| <a name="ability_speak_for_them" id="ability_speak_for_them"></a>**Speak for Them**<br>Silences every adjacent enemy for one turn per hex the caster carries.<br>`ability_speak_for_them` | — | Centred on you · square 1 · 9 mana · speed 6 | [Silenced](Statuses#status_silenced) | `dark` `magical` | 9 | 495g | — |
| <a name="ability_worms_trill" id="ability_worms_trill"></a>**Worm's Trill**<br>Channeled: every foe in area falls Asleep.<br>`ability_worms_trill` | — | Centred on you · diamond 3 · 14 mana · speed 5 · wind-up 5 | [Sleep](Statuses#status_sleep) | `ice` `magical` | 9 | Rift only | [Frost Worm](Bestiary-Beast#frost-worm) |

