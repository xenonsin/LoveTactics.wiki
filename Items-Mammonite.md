<!-- GENERATED from data/ by `. wiki-gen` (tools/wiki_gen.lua). Edit the blueprint, not this page. Class: mammonite -->

# Mammonite items

An **earned subclass**, opened by Rogue 6.

> Spends gold as a combat resource. Coin buys damage, tempo and your own survival, and every blow you land banks more of it.

**11 items** — [Armor](#armor) 1 · [Utility](#utility) 4 · [Abilities](#abilities) 6

Rank is the 1–9 ladder a piece sits on: how deep in the rift it falls, or how far up the class it is sold. Stats read *forge 0 → fully forged*. See [Items](Items) for the whole catalogue.

## Armor

| Item | Stats | Traits | Tags | Rank | Source |
| --- | --- | --- | --- | :--: | --- |
| **Cutpurse's Coat**<br>On damage dealt: gain gold.<br>*The lining is all pockets. The Undercroft charges apprentices for the tailoring and nothing for the lesson.*<br>`armor_cutpurse_coat` | Defense 3 → 13<br>Movement -1 | **Skimmer's Cut** — Every blow the bearer lands on a living foe lifts a little coin, paid out with the spoils. | `leather` | 6 | Found |

## Utility

| Item | Stats | Use | Traits | Tags | Rank | Source | Notes |
| --- | --- | --- | --- | --- | :--: | --- | --- |
| **Glutton's Purse**<br>Doubles the gold from every fight you clear on an expedition, and pays at least 6.<br>*Sewn from something with a grain to it, and it has never once been full.*<br>`utility_gluttons_purse` | Max Stamina -4 | — | — | `pack` | 6 | Found | acts between fights |
| **Skimmer's Cut**<br>On damage dealt: gain gold.<br>*The Undercroft's term of art, and not a metaphor: the share the man who thins the coins keeps.*<br>`utility_skimmers_cut` | Luck 2 | — | **Skimmer's Cut** — Every blow the bearer lands on a living foe lifts a little coin, paid out with the spoils. | `charm` | 6 | Found | — |
| **Still Hungry**<br>Bites an adjacent foe for more the more your company is carrying, and holds six finds more.<br>*You fed it a company and it swallowed the chest around itself. It is still hungry.*<br>`utility_still_hungry` | — | Enemy · reach 1 · 8 stamina · speed 4 | — | `charm` | 6 | Rift only | — |
| **With Interest**<br>One blow for every coin you have spent this fight. The gold does not come back.<br>*The work was the cheap part. She itemises the rest afterwards.*<br>`utility_with_interest` | Damage 2 | Enemy · reach 4 · 8 stamina · speed 5 | — | `signature` `impact` | 6 | Signature relic | — |

## Abilities

| Item | Stats | Use | Tags | Rank | Source |
| --- | --- | --- | --- | :--: | --- |
| **A Price on the Head**<br>Inflicts Struck Ledger.<br>*The Undercroft does not want it dead. The Undercroft wants the receipt.*<br>`ability_price_on_the_head` | — | Enemy · reach 6 · 5 stamina · speed 2 | `dark` | 6 | 245g |
| **Blood Money**<br>Consume gold from your purse for the blow: increase damage by 1 per 5 gold spent.<br>*He counted it out onto the table between them. Then he collected the table.*<br>`ability_blood_money` | Damage 15 → 25 | Enemy · reach 1 · 5 stamina · speed 4 | `physical` `guile` | 8 | 660g |
| **Grease Palms**<br>Grants Haste, consuming gold from your purse: 1 extra tick per 3 gold spent.<br>*A door is only locked to those who have not paid the doorman.*<br>`ability_grease_palms` | — | Ally · reach 2 · 3 stamina · speed 3 | `guile` | 8 | 660g |
| **The Gilded Wound**<br>Pay gold to carve a wound. Ten gold per point of damage, dialed at the swing.<br>*She never lifted a blade. She simply named what it would cost you, and you paid.*<br>`ability_gilded_wound` | Damage 0 | Enemy · reach 3 · 4 stamina · speed 5 | `physical` `guile` | 8 | 660g |
| **The Ledger's Due**<br>Consume a corpse for gold; nothing can raise or revive it afterwards.<br>*Every name in the book has a number beside it. The book does not ask how the name got there.*<br>`ability_ledgers_due` | — | Tile · reach 1 · 6 stamina · speed 4 | `dark` | 6 | 245g |
| **The Open Account**<br>Toggle: wounds are paid out of your purse at 5 gold a point, up to a cap per blow.<br>*She was never brave. She was solvent, which had always worked out to the same thing.*<br>`ability_open_account` | — | Yourself · 3 stamina · speed 2 | `guile` | 8 | 660g |

