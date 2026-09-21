<!-- GENERATED from data/ by `. wiki-gen` (tools/wiki_gen.lua). Edit the blueprint, not this page. Class: shaman -->

# Shaman items

An **earned crossing**, opened by Hunter 6 and Mage 6.

> Binds spirits into things and makes them stay. Into the ground, where each one fights on its own -- or into a body's gear, where it becomes a curse.

**19 items** — [Weapons](#weapons) 2 · [Utility](#utility) 9 · [Abilities](#abilities) 8

Rank is the 1–9 ladder a piece sits on: how deep in the rift it falls, or how far up the class it is sold. Stats read *forge 0 → fully forged*. See [Items](Items) for the whole catalogue.

## Weapons

| Item | Stats | Use | Tags | Rank | Source |
| --- | --- | --- | --- | :--: | --- |
| **The Hexbrand**<br>Replaces Wait with Focus, and every blow curses a piece of what it strikes.<br>*Charred at one end from the first thing it was asked to bind, which did not want to go.*<br>`weapon_hexbrand` | Damage 3 → 14<br>Focus Mana 7 → 18 | Enemy · reach 1 · 5 stamina · speed 6 | `staff` `magical` `dark` `melee` | 7 | Found |
| **The Reckoning**<br>Replaces Wait with Focus. Increase damage by 25% per hex the bearer carries.<br>*Light in a clean hand. Nobody who has held it says so twice.*<br>`weapon_the_reckoning` | Damage 4 → 14<br>Focus Mana 6 → 17 | Enemy · reach 1 · 5 stamina · speed 6 | `staff` `magical` `dark` `melee` | 6 | Found |

## Utility

| Item | Stats | Use | Traits | Tags | Rank | Source | Notes |
| --- | --- | --- | --- | --- | :--: | --- | --- |
| **Ancestor Mask**<br>Summoned creatures take no damage from hazards.<br>*The dead of this field do not mind the weather on it. It has been theirs a long time.*<br>`utility_ancestor_mask` | Magic Defense 2 | — | **Ancestor Mask** — Hazards deal no damage to anything you summon. Their statuses still land. | `charm` `spirit` | 6 | Found | — |
| **Ghost-Wind**<br>Grants Haste to everything you summon.<br>*It does not carry them, exactly. It agrees with them about where they were going.*<br>`utility_ghost_wind` | Speed 2 | — | **Ghost-Wind** — Everything you summon arrives already Hasted. | `charm` `spirit` | 6 | Found | — |
| **Let It Spread**<br>After each fight, one of the bearer's hexes may creep into a neighbouring cell.<br>*He stopped pulling them out somewhere around the third floor. It goes faster now.*<br>`utility_let_it_spread` | — | — | — | `charm` `dark` | 7 | Found | acts between fights |
| **Spirit Fetish**<br>Grants Inspiration to adjacent allies.<br>*The wind does more when it remembers who called it.*<br>`utility_spirit_fetish` | Incense 2 → 12<br>Magic Defense 2 | — | — | `charm` `morale` | 6 | Found | — |
| **The Common Burden**<br>+1 defense and +1 magic defense to the whole line per hex the company carries.<br>*Shared out, it is bearable. That is not the same as light.*<br>`utility_common_burden` | — | — | **Common Burden** — Hardens the whole line for every hex the company is carrying. | `charm` `dark` `morale` | 6 | Found | — |
| **The Gathered Weight**<br>+2 attack and +2 magic damage for every hex the bearer is carrying.<br>*The trick is not bearing it. The trick is finding out you would rather.*<br>`utility_gathered_weight` | — | — | **Gathered Weight** — Gains attack and magic damage for every hex the bearer is carrying. | `charm` `dark` | 6 | Found | — |
| **The Hexbinder's Cord**<br>+3 magic damage and +2 magic defense, and it can never be taken off.<br>*He tied it on once. Whatever he tied on with it agreed to the once and not to the off.*<br>`utility_hexbinders_cord` | Magic Defense 2<br>Magic Damage 3 | — | — | `charm` `dark` | 6 | Found | born cursed (`curse_the_clinging_hand`) |
| **The Old Wind**<br>Every hazard on the field stands up as a spirit under your command.<br>*None of it was ever weather. It was simply not being spoken to.*<br>`utility_old_wind` | Magic Damage 2 | Yourself · 16 mana · speed 7 | — | `signature` `primal` | 6 | Signature relic | — |
| **The Yoked Company**<br>The whole company fights from one shared health pool, 15% larger than their maximums summed.<br>*A collar built for a team of four, and it has never been taken apart since it was made.*<br>`utility_yoked_company` | — | — | — | `charm` | 8 | Found | rewrites a rule: sharedPool |

## Abilities

| Item | Stats | Use | Tags | Rank | Source |
| --- | --- | --- | --- | :--: | --- |
| **Bind Spirit**<br>Summons a wind spirit carrying a Gagging Storm that follows it.<br>*It asked the wind to come along. The wind has never really understood the difference between yes and here.*<br>`ability_bind_spirit` | — | Tile · reach 2 · speed 6 | `summon` `lightning` | 9 | 740g |
| **Call Spirit**<br>Summons a wind spirit that fights on its own. Reserves a fifth of your max mana.<br>*The Arcanum summons. The Lodge asks. The wind, it turns out, prefers being asked.*<br>`ability_call_spirit` | — | Tile · reach 2 · speed 5 | `summon` | 8 | 660g |
| **Lay the Hex**<br>Curses one piece of a foe's kit, and deals dark damage.<br>*Something small and patient goes into the grip, gets comfortable, and starts to complain.*<br>`ability_lay_the_hex` | Damage 11 → 21 | Enemy · reach 4 · 7 mana · speed 5 | `dark` `magical` | 6 | 410g |
| **Let It Walk**<br>Consumes a hex to summon a spirit. If it survives the fight, the hex returns.<br>*Whatever was in the blade is out of the blade now. It is looking around.*<br>`ability_let_it_walk` | — | Tile · reach 2 · 10 mana · speed 7 | `summon` `dark` | 7 | 575g |
| **Rebind**<br>Moves the caster's deepest hex onto an adjacent ally's kit.<br>*It does not mind whose hand it is in. That was never the part it cared about.*<br>`ability_rebind` | — | Ally · reach 1 · 6 mana · speed 4 | `dark` `magical` | 6 | 330g |
| **Rouse the Binding**<br>Wakes the caster's worst hex to strike: increase damage by 15% per point of depth.<br>*It has been down there a long time and it is not pleased to be reminded where.*<br>`ability_rouse_the_binding` | Damage 11 → 21 | Enemy · reach 3 · 8 mana · speed 5 | `dark` `magical` | 6 | 410g |
| **Sink the Anchor**<br>Binds The Anchor into a foe's kit: that body cannot move at all.<br>*Older than the rift, and it has never once been talked out of anything.*<br>`ability_sink_the_anchor` | — | Enemy · reach 2 · 16 mana · speed 10 | `dark` `magical` | 9 | 740g |
| **Speak for Them**<br>Silences every adjacent enemy for one turn per hex the caster carries.<br>*Not words. The shapes a room makes when too many things are listening.*<br>`ability_speak_for_them` | — | Centred on you · square 1 · 9 mana · speed 6 | `dark` `magical` | 6 | 495g |

