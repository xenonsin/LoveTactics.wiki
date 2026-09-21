<!-- GENERATED from data/ by `. wiki-gen` (tools/wiki_gen.lua). Edit the blueprint, not this page. Class: crusader -->

# Crusader items

An **earned crossing**, opened by Fighter 5 and Priest 5.

> Strikes with holy damage. Blows land for extra damage against demons and undead, and a killing blow heals the one who dealt it.

**10 items** — [Armor](#armor) 2 · [Utility](#utility) 5 · [Abilities](#abilities) 3

Rank is the 1–9 ladder a piece sits on: how deep in the rift it falls, or how far up the class it is sold. Stats read *forge 0 → fully forged*. See [Items](Items) for the whole catalogue.

## Armor

| Item | Stats | Use | Traits | Tags | Rank | Source |
| --- | --- | --- | --- | --- | :--: | --- |
| **Crusader's Tabard**<br>On kill: heal, more for the Zeal held. Banks Zeal on every kill and heal.<br>*Two hands' work, the same colours on both. One of them closes wounds and one of them opens them.*<br>`armor_crusaders_tabard` | Defense 4 → 14<br>Movement -1 | — | **Zealot's Mercy** — When a foe falls within 3 tiles, heal 4 plus 1 per point of Zeal held. | `medium` `holy` | 5 | Found |
| **The Marching Vow**<br>Consume Zeal to leave Sacred Ground around you, healing your side and burning theirs.<br>*The vow was never to win. It was to keep going, and to bring the ground with him.*<br>`armor_marching_vow` | Defense 2 → 12<br>Movement -1 | Centred on you · square 2 · 10 stamina · speed 6 | — | `signature` `holy` | 5 | Signature relic |

## Utility

| Item | Stats | Traits | Tags | Rank | Source | Notes |
| --- | --- | --- | --- | :--: | --- | --- |
| **Dawn Chrism**<br>Adjacent weapons and abilities gain holy.<br>*The Cathedral insists it purifies. It never explains why it must be carried at all times, nor what the oil keeps at arm's length.*<br>`utility_dawn_chrism` | Magic Damage 2 | — | `holy` | 5 | Found | — |
| **The Burning Halo**<br>Enemies beside its bearer burn, and cannot see far enough to shoot.<br>*The Cathedral consecrated one, once, and then spent a century explaining that it had not.*<br>`utility_burning_halo` | Incense 4 → 14<br>Magic Damage 2 | — | `fire` | 5 | Found | — |
| **The Savior's Watch**<br>Increase damage by 2 and movement by 1 per wounded ally within 3 tiles, up to 3.<br>*He never learned to run. He learned that some distances shorten themselves if you look at them right.*<br>`utility_saviors_watch` | Magic Defense 1 → 11 | **Savior's Watch** — Increase damage by 2 and movement by 1 per wounded ally within 3 tiles, up to 3. | `charm` `holy` | 5 | Found | — |
| **The Whetted Vow**<br>Deal double damage. Halves your maximum health.<br>*A vow scratched into the flat of something and then scratched out, twice, in a different hand.*<br>`utility_whetted_vow` | — | — | `charm` | 8 | Found | rewrites a rule: damageMultiplier, halveMaxHealth |
| **Vow of the March**<br>Increase magic defense by 1 per 2 Zeal held. Zeal also banks when any enemy falls, or anyone on your side is healed.<br>*He took the vow at the gate and has not looked at his own hands since.*<br>`utility_vow_of_the_march` | Defense 2 | **Kept Faith** — Gains magic defense for every two points of Zeal held. | `charm` `holy` | 5 | Found | — |

## Abilities

| Item | Stats | Use | Tags | Rank | Source |
| --- | --- | --- | --- | :--: | --- |
| **Reckoning**<br>Consume all Zeal: +3 damage per point, healing adjacent allies as much as it dealt.<br>*The account had been open a long while. She closed it in one motion, for everyone at once.*<br>`ability_reckoning` | Damage 10 → 20 | Enemy · reach 1 · 8 stamina · speed 5 | `holy` `impact` | 5 | 410g |
| **Smite**<br>Leaves Sanctuary where it lands.<br>*The blow is for them. The ground it blesses is for you.*<br>`ability_smite` | Damage 13 → 23 | Enemy · reach 1 · 10 mana · speed 4 | `holy` `impact` | 8 | 660g |
| **Zealous Charge**<br>On damage dealt: heal, more for each adjacent enemy.<br>*The saints did not retreat to pray. They prayed with their backs to nothing.*<br>`ability_zealous_charge` | Damage 12 → 22<br>Healing 4 → 14 | Enemy · reach 1 · 9 stamina · speed 4 | `holy` `slash` | 7 | 575g |

