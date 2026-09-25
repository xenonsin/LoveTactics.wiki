<!-- GENERATED from data/ by `. wiki-gen` (tools/wiki_gen.lua). Edit the blueprint, not this page. Class: mammonite -->

# Mammonite items

An **earned subclass**, opened by Rogue 7.

> Spends gold as a combat resource. Coin buys damage, tempo and your own survival, and every blow you land banks more of it.

**12 items** — [Armor](#armor) 1 · [Utility](#utility) 4 · [Abilities](#abilities) 7

Rank is the 0–15 ladder a piece sits on: how deep in the rift it falls, or how far up the class it is sold. Stats read *forge 0 → fully forged*. **Dropped by** names the body you can go and take one off — follow it to that body's own entry for the rest of what it carries; blank means no body is known for it and it comes out of the rift's depth-banded draw instead. **Statuses** names every status the piece applies, ends, wards or plays off — follow one to [Statuses](Statuses) for what it does and everything else that touches it. See [Items](Items) for the whole catalogue and [Bestiary](Bestiary) for the bodies.

## Armor

| Item | Stats | Traits | Tags | Rank | Source |
| --- | --- | --- | --- | :--: | --- |
| <a name="armor_cutpurse_coat" id="armor_cutpurse_coat"></a>**Cutpurse's Coat**<br>On damage dealt: gain gold.<br>`armor_cutpurse_coat` | Defense 3 → 13<br>Movement -1 | **Skimmer's Cut** — Every blow the bearer lands on a living foe lifts a little coin, paid out with the spoils. | `leather` | 7 | Found |

## Utility

| Item | Stats | Use | Traits | Tags | Rank | Source | Dropped by | Notes |
| --- | --- | --- | --- | --- | :--: | --- | --- | --- |
| <a name="utility_gluttons_purse" id="utility_gluttons_purse"></a>**Glutton's Purse**<br>Doubles the gold from every fight you clear on an expedition, and pays at least 6.<br>`utility_gluttons_purse` | Max Stamina -4 | — | — | `pack` | 9 | Found | [Shoalkin](Bestiary-Humanoid#shoalkin) | acts between fights |
| <a name="utility_skimmers_cut" id="utility_skimmers_cut"></a>**Skimmer's Cut**<br>On damage dealt: gain gold.<br>`utility_skimmers_cut` | Luck 2 | — | **Skimmer's Cut** — Every blow the bearer lands on a living foe lifts a little coin, paid out with the spoils. | `charm` | 7 | Found | [Shoalkin](Bestiary-Humanoid#shoalkin) | — |
| <a name="utility_still_hungry" id="utility_still_hungry"></a>**Still Hungry**<br>Bites an adjacent foe for more the more your company is carrying, and holds six finds more.<br>`utility_still_hungry` | — | Enemy · reach 1 · 8 stamina · speed 4 | — | `charm` | 7 | Rift only | [Shoalkin](Bestiary-Humanoid#shoalkin) | — |
| <a name="utility_with_interest" id="utility_with_interest"></a>**With Interest**<br>One blow for every coin you have spent this fight. The gold does not come back.<br>`utility_with_interest` | Damage 2 | Enemy · reach 4 · 8 stamina · speed 5 | — | `signature` `impact` | 7 | Signature relic | — | — |

## Abilities

| Item | Stats | Use | Statuses | Tags | Rank | Source | Dropped by |
| --- | --- | --- | --- | --- | :--: | --- | --- |
| <a name="ability_price_on_the_head" id="ability_price_on_the_head"></a>**A Price on the Head**<br>Inflicts Struck Ledger.<br>`ability_price_on_the_head` | — | Enemy · reach 6 · 5 stamina · speed 2 | [Struck Ledger](Statuses#status_struck_ledger) | `dark` | 7 | 170g | — |
| <a name="ability_blood_money" id="ability_blood_money"></a>**Blood Money**<br>Consume gold from your purse for the blow: increase damage by 1 per 5 gold spent.<br>`ability_blood_money` | Damage 12 → 22 | Enemy · reach 1 · 5 stamina · speed 4 | — | `physical` `guile` | 8 | 430g | — |
| <a name="ability_gilders_leaf" id="ability_gilders_leaf"></a>**Gilder's Leaf**<br>Gilds a body: increase defense, reduce movement and speed. A foe that falls gilded pays 20 gold.<br>`ability_gilders_leaf` | — | unit · reach 3 · 6 mana · speed 3 | [Gilded](Statuses#status_gilded) | `guile` | 7 | Rift only | • [Dwarf Goldsmith](Bestiary-Humanoid#dwarf-goldsmith)<br>• [The Hoard-Thane](Bestiary-Humanoid#the-hoard-thane) |
| <a name="ability_grease_palms" id="ability_grease_palms"></a>**Grease Palms**<br>Grants Haste, consuming gold from your purse: 1 extra tick per 3 gold spent.<br>`ability_grease_palms` | — | Ally · reach 2 · 3 stamina · speed 3 | [Hasted](Statuses#status_hasted) | `guile` | 13 | 650g | — |
| <a name="ability_gilded_wound" id="ability_gilded_wound"></a>**The Gilded Wound**<br>Pay gold to carve a wound. Ten gold per point of damage, dialed at the swing.<br>`ability_gilded_wound` | Damage 0 | Enemy · reach 3 · 4 stamina · speed 5 | — | `physical` `guile` | 10 | 520g | — |
| <a name="ability_ledgers_due" id="ability_ledgers_due"></a>**The Ledger's Due**<br>Consume a corpse for gold; nothing can raise or revive it afterwards.<br>`ability_ledgers_due` | — | Tile · reach 1 · 6 stamina · speed 4 | — | `dark` | 7 | 170g | — |
| <a name="ability_open_account" id="ability_open_account"></a>**The Open Account**<br>Toggle: wounds are paid out of your purse at 5 gold a point, up to a cap per blow.<br>`ability_open_account` | — | Yourself · 3 stamina · speed 2 | [On Account](Statuses#status_open_account) | `guile` | 11 | 565g | — |

