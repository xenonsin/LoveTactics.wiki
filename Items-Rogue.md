<!-- GENERATED from data/ by `. wiki-gen` (tools/wiki_gen.lua). Edit the blueprint, not this page. Class: rogue -->

# Rogue items

A **root** class: every body holds it from the first morning.

> Takes the opening and the purse. A strike that meets its condition hits for a multiple, blinks return you to where you stood, and blows bleed, disarm or steal.

**40 items** — [Weapons](#weapons) 11 · [Armor](#armor) 6 · [Utility](#utility) 9 · [Abilities](#abilities) 10 · [Consumables](#consumables) 4

Rank is the 1–9 ladder a piece sits on: how deep in the rift it falls, or how far up the class it is sold. Stats read *forge 0 → fully forged*. See [Items](Items) for the whole catalogue.

## Weapons

| Item | Stats | Use | Traits | Hands | Tags | Rank | Source | Notes |
| --- | --- | --- | --- | :--: | --- | :--: | --- | --- |
| **Borrowed Time**<br>Increase damage by 0.6% per 1% of the foe's missing health. At three kills collected, grants the party Haste.<br>*Time is money, and she is the one debtor in the city who gives it away. She keeps none of it.*<br>`weapon_borrowed_time` | Damage 5 → 16 | Enemy · reach 1 · 8 stamina · speed 2 | — | — | `dagger` `pierce` `physical` `melee` `signature` | 1 | Signature relic | bound to its bearer |
| **Cutpurse Knife**<br>Inflicts Bleed and drains the target's stamina into your own.<br>*Everyone watches the blade. Nobody watches the other hand.*<br>`weapon_cutpurse_knife` | Damage 15 → 25 | Enemy · reach 1 · 4 stamina · speed 2 | — | — | `dagger` `pierce` `physical` `guile` `melee` | 7 | Found | — |
| **Iron Dagger**<br>Inflicts Bleed.<br>*The Undercroft's first blade. It does not need to kill you; it only needs you to keep moving.*<br>`weapon_iron_dagger` | Damage 5 → 15 | Enemy · reach 1 · 5 stamina · speed 2 | — | — | `dagger` `pierce` `physical` `melee` | 1 | 80g | — |
| **Kingsblood Dagger**<br>Inflicts a Bleed of 5. Deal 50% more damage to a foe that already carries Bleed.<br>*The Undercroft never says whose blood named it, only what the name is worth. It does not make the opening; it takes what is already open.*<br>`weapon_kingsblood_dagger` | Damage 13 → 23 | Enemy · reach 1 · 4 stamina · speed 1 | — | — | `dagger` `pierce` `physical` `melee` | 7 | Found | — |
| **Nightjar**<br>Inflicts Bleed. A kill leaves you Invisible until your next turn.<br>*The bird is named for the noise it makes, which is nothing, and for when it makes it.*<br>`weapon_nightjar` | Damage 4 → 14 | Enemy · reach 1 · 5 stamina · speed 2 | — | — | `dagger` `pierce` `physical` `melee` | 7 | Found | — |
| **Silt Knife**<br>Bleeds. Deals 4 extra damage to a Wet target.<br>*Something's jawbone, ground down on a stone. The fen provides, if you are not fussy.*<br>`weapon_silt_knife` | Damage 8 → 18 | Enemy · reach 1 · 4 stamina · speed 2 | — | — | `dagger` `pierce` `physical` `melee` | 3 | Found | never in a starting kit |
| **Slipknife**<br>Inflicts Bleed. On hit taken: appear beside the attacker and cut.<br>*You do not block a knife like this one. You turn around.*<br>`weapon_slipknife` | Damage 4 → 14 | Enemy · reach 1 · 6 stamina · speed 2 | **Slipstep** — When struck from any range, appear beside the attacker for a swing's stamina and cut. | — | `dagger` `pierce` `physical` `melee` | 7 | Found | — |
| **The Mired Kris**<br>Inflicts Bleed and Mired.<br>*The Undercroft does not sell it to people who want someone dead. It sells it to people who want someone stuck.*<br>`weapon_mired_kris` | Damage 5 → 15 | Enemy · reach 1 · 5 stamina · speed 2 | — | — | `dagger` `pierce` `physical` `melee` | 8 | Found | — |
| **The Second Bite**<br>Strikes twice when your Speed exceeds the target's by 2 or more. Inflicts Bleed.<br>*The smith had never seen the animal. She had seen what it left, twice, in the same person.*<br>`weapon_the_second_bite` | Damage 5 → 15 | Enemy · reach 1 · 5 stamina · speed 2 | — | 1 | `dagger` `pierce` `physical` `melee` | 8 | Rift only | — |
| **The Thin Place**<br>Inflicts Bleed. The stab is turned by wards, the wound by nothing.<br>*The Undercroft's fences will not handle it. They say the blade is thinner than the space it goes into.*<br>`weapon_thin_place` | Damage 5 → 15 | Enemy · reach 1 · 5 stamina · speed 2 | — | — | `dagger` `pierce` `magical` `melee` | 7 | Found | — |
| **The Throughline**<br>Deals 40% damage and inflicts Bleed on the tile behind, +20% per adjacent dagger.<br>*The Undercroft teaches the angle, not the blade. The angle is the part that costs money.*<br>`weapon_throughline` | Damage 5 → 15 | Enemy · reach 1 · 5 stamina · speed 2 | — | — | `dagger` `pierce` `physical` `melee` | 8 | Found | — |

## Armor

| Item | Stats | Traits | Tags | Rank | Source |
| --- | --- | --- | --- | :--: | --- |
| **Leather Armor**<br>Medium armor. Turns aside a glancing blade.<br>*Boiled hide, cut by someone who has seen what happens without it.*<br>`armor_leather_armor` | Defense 2 → 12<br>Movement -1<br>Resist physical 2<br>Resist slash 3 | — | — | 4 | Found |
| **Opportunist's Harness**<br>On inflicting a debuff: gain Haste, then go on cooldown.<br>*Undercroft tailoring: the buckles are placed for someone who intends to be elsewhere shortly.*<br>`armor_opportunists_harness` | Defense 3 → 13<br>Movement -1 | **Opportunist** — When you afflict a foe with a debuff, seize the moment. You gain Haste. Then it goes on cooldown. | `leather` | 4 | Found |
| **Second-Chance Vest**<br>On a physical attack: deflect it, then go on cooldown.<br>*The Undercroft sells it to first-timers. Nobody there has ever called it generosity.*<br>`armor_second_chance_vest` | Defense 3 → 13<br>Movement -1<br>Resist physical 1 | **Dodge** — Automatically evade a physical attack, then go on cooldown before evading again. | `leather` | 5 | Found |
| **Slipstep Leathers**<br>On hit taken: appear beside the attacker and cut, for a swing's stamina.<br>*The Undercroft's answer to archers, which for a long time was to employ them instead.*<br>`armor_slipstep_leathers` | Defense 3 → 13<br>Movement -1<br>Resist physical 1 | **Slipstep** — When struck from any range, appear beside the attacker for a swing's stamina and cut. | `leather` | 5 | Found |
| **Smokecloth Wrap**<br>Deflects the first attack that would hit you, and blinks you two tiles clear.<br>*Woven with the stuff the Undercroft burns when it would rather not be asked anything.*<br>`armor_smokecloth_wrap` | Defense 2 → 12<br>Movement -1 | **Smoke Screen** — An attack that would hit you is lost in smoke, and you blink two tiles clear. | `cloth` | 2 | Found |
| **The Unlit Hood**<br>On surviving a hit: turn Invisible until your next turn.<br>*The Undercroft's oldest joke is that it was never dyed black. Nothing was ever done to it at all.*<br>`armor_unlit_hood` | Defense 2 → 12<br>Movement -1 | **Vanishing Act** — Struck and still standing, the bearer slips out of sight until its next turn. | `cloth` | 5 | Found |

## Utility

| Item | Stats | Traits | Tags | Rank | Source | Notes |
| --- | --- | --- | --- | :--: | --- | --- |
| **Boots of Speed**<br>Grants bonus Movement.<br>*Every road needs a faster boot, and no guild ever managed to keep them to itself.*<br>`utility_boots_of_speed` | Movement 1 → 3 | — | `boots` | 1 | Found | — |
| **Deadhand Grip**<br>Immune to Disarm.<br>*The Undercroft teaches you to take a blade off a man. It charges extra to teach the reverse.*<br>`utility_deadhand_grip` | Defense 1<br>Damage 1 | — | `charm` | 3 | Found | immune to 1 |
| **Feather Boots**<br>Traps never spring underfoot. Yours or the enemy's.<br>*They dodge blades, not the ground itself. Quicksand remains unimpressed.*<br>`utility_feather_boots` | Movement 1 | — | `boots` `ignore traps` | 2 | Found | — |
| **Gillscale Wrap**<br>Water costs one tile to cross and deep water can be entered. You cannot drown.<br>*The scales still lie the right way. Whoever bound them knew which way was down.*<br>`utility_gillscale_wrap` | — | — | `swim` | 4 | Found | never in a starting kit |
| **Guttering Lamp**<br>Struck and still standing, the bearer slips out of sight until its next turn.<br>*The Undercroft's first lesson is that the dark is a tool. The second is where to stand in it.*<br>`utility_vanishing_act` | Movement 0 → 1 | **Vanishing Act** — Struck and still standing, the bearer slips out of sight until its next turn. | `charm` | 3 | Found | — |
| **Opportunist's Charm**<br>When you afflict a foe with a debuff, you gain Hasted. Then it goes on cooldown.<br>*The Undercroft's whole philosophy: someone else's bad turn is your good one.*<br>`utility_opportunists_charm` | Luck 3 | **Opportunist** — When you afflict a foe with a debuff, seize the moment. You gain Haste. Then it goes on cooldown. | `charm` | 3 | Found | — |
| **Sidelong Greaves**<br>Its wearer walks straight through enemy bodies, though never stops on one.<br>*The Undercroft's cobbler asks no questions and offers no fittings. They fit anyone.*<br>`utility_sidelong_greaves` | Movement 0 → 3 | — | `boots` | 2 | Found | — |
| **Slipchain Charm**<br>Immune to Root and Mired.<br>*The Undercroft's first rule is to never be where the blow lands. Its second is to never be held there.*<br>`utility_slipchain_charm` | Luck 1<br>Movement 1 | — | `charm` | 2 | Found | immune to 1, 2 |
| **Zephyr Striders**<br>Every tile costs one to cross, and no ground is impassable -- mountains included. Walls still stop you.<br>*Terrain is the arena's argument. These decline it, politely, a handspan off the ground.*<br>`utility_zephyr_striders` | Movement 1 | — | `boots` `flying` | 3 | Found | — |

## Abilities

| Item | Stats | Use | Tags | Rank | Source |
| --- | --- | --- | --- | :--: | --- |
| **Disarm**<br>Inflicts Disarm.<br>*The first thing you learn down here: a man holding a sword is only holding it.*<br>`ability_disarm` | — | Enemy · reach 2 · 6 stamina · speed 4 | `guile` `utility` | 3 | 245g |
| **Drain Mana**<br>Siphons a foe's mana into your own reserves.<br>*The Undercroft steals what the Arcanum insists cannot be stolen.*<br>`ability_drain_mana` | Restore 8 → 20 | Enemy · reach 3 · 4 stamina · speed 4 | `guile` `utility` | 1 | 80g |
| **Exploit Weakness**<br>Doubles damage against an afflicted foe, +50% per further debuff. Needs a melee weapon adjacent.<br>*The reward for a party that sets the table before it sits down to eat.*<br>`ability_exploit` | Damage 8 → 18 | Enemy · reach 1 · 6 stamina · speed 4 | `guile` `physical` | 3 | 245g |
| **Immunity: Acid**<br>Wards yourself or an ally with Immune: Acid.<br>*It reaches for the flesh and closes on the memory of it.*<br>`ability_seal_acid` | — | Ally · reach 2 · 14 mana · speed 3 | `protective` | 5 | 410g |
| **Immunity: Dark**<br>Wards yourself or an ally with Immune: Dark.<br>*The Undercroft does not fear the dark. It has been further into it.*<br>`ability_seal_dark` | — | Ally · reach 2 · 14 mana · speed 3 | `protective` | 5 | 410g |
| **Resistant: Acid**<br>Wards yourself or an ally with Resistant: Acid.<br>*A guild that opens locks with it knows exactly how long the burning takes.*<br>`ability_ward_acid` | — | Ally · reach 3 · 8 mana · speed 3 | `protective` | 2 | 165g |
| **Resistant: Dark**<br>Wards yourself or an ally with Resistant: Dark.<br>*Everyone down here works by touch. The ward is only the touch made certain.*<br>`ability_ward_dark` | — | Ally · reach 3 · 8 mana · speed 3 | `protective` | 2 | 165g |
| **Shadow Step**<br>Blinks to the target's side and strikes it.<br>*The Undercroft's preferred introduction.*<br>`ability_shadow_step` | Damage 12 → 22 | Enemy · reach 4 · 4 stamina · speed 4 | `guile` `physical` | 7 | 575g |
| **Splitglass**<br>Deflects the next 2 hits of any kind, +1 per item beside it.<br>*The Undercroft's first lesson: never be where they are looking. The second is for when you are.*<br>`ability_splitglass` | — | Yourself · 10 mana · speed 2 | `arcane` | 2 | 165g |
| **Swap**<br>Trades places with a foe within range. Both spring whatever waits on the tile.<br>*An escape and a disruption at once, and the Undercroft charges for only one of them.*<br>`ability_swap` | — | Enemy · reach 3 · 4 stamina · speed 3 | `guile` `utility` | 1 | 80g |

## Consumables

| Item | Use | Traits | Stack | Tags | Rank | Source |
| --- | --- | --- | :--: | --- | :--: | --- |
| **Ball Bearings**<br>Inflicts Cripple in area.<br>*The Undercroft sells dignity by the handful. This is what it costs a charging line of it.*<br>`consumable_ball_bearings` | Tile · reach 3 · square 1 · 4 stamina · speed 4 | — | 9 | `snare` | 1 | 30g |
| **Flash Bomb**<br>Inflicts Blind in area.<br>*A rogue's apology to a line of archers: they never do see who was leaving.*<br>`consumable_flash_bomb` | Tile · reach 3 · square 1 · 4 stamina · speed 4 | — | 9 | `flash` | 4 | 130g |
| **Smoke Bomb**<br>Deflects the next attack that would hit you and slips you two tiles clear.<br>*The Undercroft does not teach fighting. It teaches leaving.*<br>`consumable_smoke_bomb` | — | **Smoke Screen** — An attack that would hit you is lost in smoke, and you blink two tiles clear. | 9 | `smoke` | 2 | 65g |
| **Spiteful Caltrops**<br>Inflicts Bleed in area.<br>*A caltrop only trips a man. The Undercroft asked what it would take to make one hold a grudge.*<br>`consumable_spiteful_caltrops` | Tile · reach 3 · square 1 · 5 stamina · speed 4 | — | 9 | `caltrop` | 6 | 195g |

