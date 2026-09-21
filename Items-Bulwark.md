<!-- GENERATED from data/ by `. wiki-gen` (tools/wiki_gen.lua). Edit the blueprint, not this page. Class: bulwark -->

# Bulwark items

An **earned subclass**, opened by Knight 3.

> Moves foes and holds ground. Knockback pushes a foe back and inflicts Halt where it lands, and your own stance makes you immovable.

**11 items** — [Armor](#armor) 3 · [Utility](#utility) 3 · [Abilities](#abilities) 5

Rank is the 1–9 ladder a piece sits on: how deep in the rift it falls, or how far up the class it is sold. Stats read *forge 0 → fully forged*. See [Items](Items) for the whole catalogue.

## Armor

| Item | Stats | Use | Traits | Tags | Rank | Source |
| --- | --- | --- | --- | --- | :--: | --- |
| **The Braced Stance**<br>Raises defense by 4. Lowers movement by 1.<br>*Sabatons with a wide, flat tread, made for a line that is not expected to give.*<br>`armor_braced_stance` | Defense 4<br>Movement -1 | — | — | `plate` | 6 | Found |
| **The Halting Rank**<br>Inflicts Halt on adjacent foes.<br>*The Bastion beats the rim once. The drill is that nothing on the far side of it has anything to say.*<br>`armor_halting_rank` | Defense 3 → 13<br>Movement -2<br>Resist impact 2<br>Resist physical 3 | Tile · reach 1 · square 1 · 8 stamina · 6 mana · speed 5 | — | `heavy` `plate` | 3 | Found |
| **Unyielding Harness**<br>Consume mana to shrug off any debuff the moment it lands. No cooldown.<br>*The Bastion's drill for it is a single word, repeated, until the recruit stops treating it as an answer.*<br>`armor_unyielding_harness` | Defense 7 → 17<br>Magic Defense 3 → 13<br>Movement -2<br>Resist physical 3 | — | **Unyielding** — Spend mana to shrug off any debuff the moment it lands. No cooldown. Only the pool. | `heavy` `plate` | 7 | Found |

## Utility

| Item | Stats | Use | Tags | Rank | Source | Notes |
| --- | --- | --- | --- | :--: | --- | --- |
| **Doorstone**<br>Raises a wall across three tiles, and inflicts Halt on whoever it displaces.<br>*A door is not a weapon. It is the argument you no longer have to have.*<br>`utility_doorstone` | Defense 3 | Tile · reach 1 · 14 stamina · speed 6 | `signature` `impact` | 3 | Signature relic | — |
| **Held Ground**<br>Replaces Wait with Overwatch, and the ground beside you costs 2 more to enter.<br>*The gate did not hold because the man in it was unkillable. It held because going round took all afternoon.*<br>`utility_held_ground` | Defense 1 → 11<br>Overwatch Stamina 4 | — | `charm` | 5 | Found | — |
| **Rooted Stance**<br>Immune to Stun.<br>*Not a trick and not an enchantment. Several years, mostly spent standing still on purpose.*<br>`utility_rooted_stance` | Defense 1 → 11 | — | `charm` | 3 | Found | immune to 1 |

## Abilities

| Item | Stats | Use | Tags | Rank | Source |
| --- | --- | --- | --- | :--: | --- |
| **Pull**<br>Hauls a body, barrel or trap you can see to an adjacent tile; a dragged body triggers all it crosses.<br>*Pulls an archer out of its dead zone, or a healer out of the back line and into the noise.*<br>`ability_pull` | — | Tile · reach 4 · 6 stamina · speed 3 | `impact` `physical` | 7 | 575g |
| **Push**<br>Knockback 3 on an adjacent body, barrel or trap; a collision hurts both sides.<br>*No damage of its own. The wall, the fire and the spikes do all of the talking.*<br>`ability_push` | Damage 12 → 22 | Tile · reach 1 · 5 stamina · speed 3 | `impact` `physical` | 7 | 575g |
| **Shout**<br>Inflicts Taunt on nearby foes.<br>*The knight's answer to Sloth: draw the blows onto the one built to take them.*<br>`ability_shout` | — | Tile · reach 1 · diamond 1 · 8 stamina · speed 3 | `impact` | 8 | 660g |
| **Stand Down**<br>Inflicts Halt.<br>*The order does not care whether it is obeyed. It only cares that it was given.*<br>`ability_stand_down` | — | unit · reach 2 · 6 stamina · 6 mana · speed 4 | `impact` | 3 | 245g |
| **The Closed Ring**<br>Raises a wall on all eight tiles around one tile, boxing in whatever stands there.<br>*The Bastion's oldest sentence, carved over the cells: we shall hold. It was never only about gates.*<br>`ability_closed_ring` | — | Tile · reach 4 · 18 mana · 6 stamina · speed 5 · wind-up 3 | `earth` | 4 | 330g |

